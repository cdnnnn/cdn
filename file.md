// utils/formatDate.ts
//
// One place to turn API timestamps into readable local dates.
//
// The backend sends ISO strings, sometimes without a timezone suffix
// (e.g. "2026-12-01T08:02:06.49"). Those are treated as UTC, because the
// server stores UTC. A string that already has "Z" or an offset like
// "+05:30" is used as-is. Fractional seconds of any length are accepted.

const HAS_TZ = /(Z|[+-]\d{2}:?\d{2})$/i;
const ISO_NO_TZ = /^\d{4}-\d{2}-\d{2}[T ]\d{2}:\d{2}(:\d{2}(\.\d+)?)?$/;

export function parseApiDate(value: string | number | Date | null | undefined): Date | null {
  if (value === null || value === undefined || value === '') return null;
  if (value instanceof Date) return Number.isNaN(value.getTime()) ? null : value;
  if (typeof value === 'number') {
    const d = new Date(value);
    return Number.isNaN(d.getTime()) ? null : d;
  }
  let s = String(value).trim();
  if (ISO_NO_TZ.test(s) && !HAS_TZ.test(s)) {
    // Trim fractional seconds to milliseconds so every browser parses it.
    s = s.replace(' ', 'T').replace(/(\.\d{3})\d+$/, '$1') + 'Z';
  }
  const d = new Date(s);
  return Number.isNaN(d.getTime()) ? null : d;
}

// "1 Dec 2026, 1:32 pm" (date and time) or "1 Dec 2026" (date only), in the
// browser's locale and timezone. Missing or unparseable values give "—".
export function formatDate(value: string | number | Date | null | undefined, withTime = true): string {
  const d = parseApiDate(value);
  if (!d) return '—';
  return d.toLocaleString(undefined, {
    day: 'numeric',
    month: 'short',
    year: 'numeric',
    ...(withTime ? { hour: 'numeric', minute: '2-digit' } : {}),
  });
}

// True for field names that hold a timestamp (created_at, started_at, ...).
export const isDateField = (key: string) => /(_at|_date|_time)$/i.test(key);


























import { useEffect, useMemo, useRef, useState } from 'react';
import { useSearchParams, useNavigate } from 'react-router-dom';
import {
  Search, Sparkles, Bot, Layers, Loader2, Download, ListTree, CheckCircle2, XCircle,
  Award, ListChecks, Clock, History as HistoryIcon, SlidersHorizontal, CalendarDays, X, PlaySquare,
  StopCircle, AlertTriangle, Trash2, ChevronLeft, ChevronRight,
} from 'lucide-react';
import { useAppDispatch, useAppSelector } from '../../hooks/redux';
import {
  fetchEvaluations, fetchEvaluationResults, cancelEvaluation, deleteEvaluation, fetchEvaluationProgress,
} from '../../store/slices/evaluationsSlice';
import { downloadReport } from '../../store/slices/reportsSlice';
import type { ReportDownloadFormat } from '../../api/endpoints/reports';
import type { EvaluationListItem, EvaluationStatusValue, ModelResult, TestDetail } from '../../types';
import { SkeletonListRows } from '../common/Skeleton';
// Harness evaluations (eval_type 'harness'): HarnessScorecard renders their
// detail view from GET /harbor/runs/{id}.
import HarnessScorecard from './HarnessScorecard';
import { formatDate, parseApiDate } from '../../utils/formatDate';
import styles from './History.module.scss';

const TYPE_ICON: Record<string, typeof Sparkles> = { model: Sparkles, agent: Bot, rag: Layers, agent_harness: Bot, harness: Bot };
const TYPE_LABEL: Record<string, string> = {
  model: 'AI Model',
  agent: 'Agent',
  rag: 'RAG',
  agent_harness: 'Agent harness',
  harness: 'Agent harness',
};

// Document-agent harness runs get their own detail view (HarnessScorecard)
// instead of the per-model results table, and never go through
// GET /evaluations/{id}/results. GET /evaluations returns them with
// eval_type 'harness' (the scorecard is loaded from GET /harbor/runs/{id},
// see api/endpoints/harnessResults.ts); 'agent_harness' is accepted too.
const HARNESS_EVAL_TYPES = ['harness', 'agent_harness'];
const isHarnessEval = (e: { eval_type: string } | null | undefined) =>
  Boolean(e && HARNESS_EVAL_TYPES.includes(e.eval_type));

// Shown in place of the per-model results table whenever there's nothing to
// show there yet — either because the evaluation hasn't finished (results
// fetched for every status now, not just 'completed'), or because a fetch
// for a not-yet-completed run came back empty/errored.
const RESULTS_PLACEHOLDER: Partial<Record<EvaluationStatusValue, string>> = {
  running: 'This evaluation is still running — results will appear once it completes.',
  pending: "This evaluation hasn't started yet.",
  failed: 'This evaluation failed to complete.',
  canceled: 'This evaluation was canceled.',
  completed: 'No results available.',
};

// Mirrors Reports.tsx — same base four formats, same download endpoint.
// HTML is agent-only (appended at render time — see the detail header
// download buttons below) since it's not a meaningful export for
// model/RAG evaluations.
const DOWNLOAD_OPTIONS: { format: ReportDownloadFormat; label: string }[] = [
  { format: 'json', label: 'JSON' },
  { format: 'csv', label: 'CSV' },
  { format: 'csv_detailed', label: 'CSV (Detailed)' },
  { format: 'pdf', label: 'PDF' },
];
const HTML_DOWNLOAD_OPTION: { format: ReportDownloadFormat; label: string } = { format: 'html', label: 'HTML' };

const PAGE_SIZE_OPTIONS = [20, 30, 40, 50];

// Maps a raw status to the module status-pill variant suffix.
function statusVariant(status: EvaluationStatusValue): string {
  switch (status) {
    case 'completed': return 'completed';
    case 'running': return 'running';
    case 'pending': return 'pending';
    case 'failed': return 'failed';
    case 'canceled': return 'canceled';
    default: return 'pending';
  }
}

function withinDateRange(iso: string | null | undefined, range: string): boolean {
  if (range === 'all') return true;
  if (!iso) return false;
  const parsed = parseApiDate(iso);
  if (!parsed) return false;
  const time = parsed.getTime();
  const days = range === '7' ? 7 : 30;
  const cutoff = Date.now() - days * 86400000;
  return time >= cutoff;
}

// Dates are formatted by the shared helper in utils/formatDate.ts
// (timestamps without a timezone are read as UTC).

export default function History() {
  const dispatch = useAppDispatch();
  const navigate = useNavigate();
  const [searchParams, setSearchParams] = useSearchParams();
  const selectedId = searchParams.get('id');

  const { list: rawList, total, listStatus, listError, resultsByEvalId, resultsStatusByEvalId, resultsErrorByEvalId } = useAppSelector((s) => s.evaluations);
  const serverList = rawList || [];
  const models = useAppSelector((s) => s.models.items) || [];
  const providers = useAppSelector((s) => s.providers.items) || [];
  const downloadingId = useAppSelector((s) => s.reports.downloadingId);
  const cancelingId = useAppSelector((s) => s.evaluations.cancelingId);
  const deletingId = useAppSelector((s) => s.evaluations.deletingId);
  const progressByEvalId = useAppSelector((s) => s.evaluations.progressByEvalId);

  const [search, setSearch] = useState('');
  const [typeFilter, setTypeFilter] = useState('All');
  const [dateFilter, setDateFilter] = useState('all');
  const [statusFilter, setStatusFilter] = useState('All');
  const [activeFilter, setActiveFilter] = useState<'search' | 'type' | 'date' | 'status' | null>(null);
  const [detailsModel, setDetailsModel] = useState<ModelResult | null>(null);
  // Which metric the drawer's test list is scoped to — null means "no
  // metric breakdown for this model, show every test case" (the fallback
  // row). Set alongside detailsModel by openDrawer below.
  const [detailsMetric, setDetailsMetric] = useState<string | null>(null);
  // Row + action awaiting "are you sure?" confirmation before calling the
  // cancel/delete API — one dialog handles both.
  const [confirmTarget, setConfirmTarget] = useState<{ evaluation: EvaluationListItem; action: 'cancel' | 'delete' } | null>(null);
  const searchInputRef = useRef<HTMLInputElement>(null);

  // typeFilter/statusFilter are now server-side (query params on GET
  // /evaluations), so changing either means a genuinely different result
  // set — jump back to page 1 rather than potentially landing on an
  // out-of-range page for the new filter.
  const changeTypeFilter = (value: string) => {
    setTypeFilter(value);
    setPage(1);
  };
  const changeStatusFilter = (value: string) => {
    setStatusFilter(value);
    setPage(1);
  };

  const toggleFilter = (key: 'search' | 'type' | 'date' | 'status') => {
    setActiveFilter((prev) => (prev === key ? null : key));
  };

  useEffect(() => {
    if (activeFilter === 'search') searchInputRef.current?.focus();
  }, [activeFilter]);

  const DATE_LABEL: Record<string, string> = { all: 'All time', '30': 'Last 30 days', '7': 'Last 7 days' };
  const STATUS_LABEL: Record<string, string> = {
    All: 'All',
    completed: 'Completed',
    running: 'Running',
    pending: 'Pending',
    failed: 'Failed',
  };

  // Local page/page-size state drives the server request — Redux's `page`/
  // `pageSize` (set above) just echo back whatever the most recent fetch
  // actually requested, once it resolves.
  const [pageState, setPage] = useState(1);
  const [pageSizeState, setPageSizeState] = useState(20);
  const changePageSize = (value: number) => {
    setPageSizeState(value);
    setPage(1);
  };

  // Harness runs arrive from GET /evaluations like any other row.
  const list = serverList;

  // Initial load + refetch on page/page-size/filter change, plus a silent
  // 10s background poll of whatever's currently being viewed (spec §2.4) —
  // the poll never disrupts the loading/error UI over data already on
  // screen (see fetchEvaluations.pending in the slice).
  //
  // After each fetch resolves, kick off a progress poll (GET
  // /evaluations/{id}/status) for every row that came back 'running' —
  // that's the only status this endpoint is meaningful for, so it's never
  // called for anything else.
  useEffect(() => {
    const loadList = async (silent: boolean) => {
      const result = await dispatch(
        fetchEvaluations({ page: pageState, pageSize: pageSizeState, status: statusFilter, evalType: typeFilter, silent })
      );
      if (fetchEvaluations.fulfilled.match(result)) {
        result.payload.evaluations
          .filter((e) => e.status === 'running')
          .forEach((e) => dispatch(fetchEvaluationProgress(e.id)));
      }
    };
    loadList(false);
    const interval = setInterval(() => loadList(true), 10000);
    return () => clearInterval(interval);
  }, [dispatch, pageState, pageSizeState, statusFilter, typeFilter]);

  const totalPages = Math.max(1, Math.ceil(total / pageSizeState));
  const rangeStart = total === 0 ? 0 : (pageState - 1) * pageSizeState + 1;
  const rangeEnd = Math.min(pageState * pageSizeState, total);

  // search/date remain client-side, applied only to the current page's rows
  // — the API doesn't take a search or date-range param yet. type/status
  // are now handled server-side (see the fetch effect above) rather than
  // filtered here.
  const filtered = useMemo(() => {
    return list.filter((e) => {
      if (search && !(e.name || '').toLowerCase().includes(search.toLowerCase())) return false;
      if (!withinDateRange(e.created_at, dateFilter)) return false;
      return true;
    });
  }, [list, search, dateFilter]);

  const selected = list.find((e) => e.id === selectedId) || filtered[0] || null;

  // Handles the initial/default selection (mount, or URL navigation to an
  // id we haven't fetched yet). Explicit row clicks trigger their own fetch
  // in selectRow below regardless of cache, so this only needs to cover the
  // "selection changed without a click" case — hence the cache guard stays
  // here, but not in selectRow.
  //
  // Fetched for every status now, not just 'completed' — a pending/failed/
  // canceled evaluation still has a run configuration (dataset, benchmark,
  // metrics tested, metrics_config) worth showing even with no per-model
  // results yet. The render below falls back gracefully when `results` is
  // empty/absent for a given status.
  useEffect(() => {
    if (selected && !isHarnessEval(selected) && !resultsByEvalId[selected.id]) {
      dispatch(fetchEvaluationResults(selected.id));
    }
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [selected?.id]);

  // When the selected evaluation's status changes while it stays selected
  // (e.g. running -> completed or failed, picked up by the 10s list poll),
  // reload its details so the panel shows the final result or the failure
  // without a re-click. Harness runs reload their scorecard via reloadKey.
  const [harnessReloadKey, setHarnessReloadKey] = useState(0);
  const lastSelectedRef = useRef<{ id: string | null; status: string | null }>({ id: null, status: null });
  useEffect(() => {
    const prev = lastSelectedRef.current;
    const id = selected?.id ?? null;
    const status = selected?.status ?? null;
    lastSelectedRef.current = { id, status };
    if (!selected || prev.id !== id || prev.status === null || prev.status === status) return;
    if (isHarnessEval(selected)) setHarnessReloadKey((k) => k + 1);
    else dispatch(fetchEvaluationResults(selected.id));
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [selected?.id, selected?.status]);

  // Re-fetches on every click, including re-clicking the already-selected
  // row — results can change server-side (e.g. a report finishing after the
  // eval completed), so cached data shouldn't block a manual refresh.
  const selectRow = (id: string) => {
    const clicked = list.find((e) => e.id === id);
    // Running evaluations aren't selectable — there's nothing to show yet
    // (no results, no report), and the "Stop evaluation" button is the only
    // interactive element on that card. Same for a card mid-delete.
    if (clicked && (clicked.status === 'running' || deletingId === clicked.id)) return;
    setSearchParams({ id });
    setDetailsModel(null);
    // Harness runs load their own scorecard (HarnessScorecard) instead.
    if (clicked && !isHarnessEval(clicked)) {
      dispatch(fetchEvaluationResults(id));
    }
  };

  // Drives the delete animation: the row pulses (red border + sheen) while
  // the API call is in flight, then — once it actually succeeds — collapses
  // and fades out over ~320ms instead of disappearing the instant Redux
  // removes it from `list`. We keep a stashed copy of the row (plus its
  // original position) so it can keep rendering through both phases even
  // after the real data is already gone from the store.
  const [deleteAnim, setDeleteAnim] = useState<{ item: EvaluationListItem; index: number; exiting: boolean } | null>(null);
  const DELETE_EXIT_MS = 320;

  // Confirm-and-act flow shared by the "Stop" (running cards) and "Delete"
  // (non-running cards) buttons.
  const requestConfirm = (e: React.MouseEvent, evaluation: EvaluationListItem, action: 'cancel' | 'delete') => {
    e.stopPropagation(); // don't let this bubble into selectRow
    setConfirmTarget({ evaluation, action });
  };
  const runConfirmedAction = async () => {
    if (!confirmTarget) return;
    const { evaluation, action } = confirmTarget;
    setConfirmTarget(null);

    if (action === 'cancel') {
      dispatch(cancelEvaluation(evaluation.id));
      return;
    }

    const index = filtered.findIndex((e) => e.id === evaluation.id);
    setDeleteAnim({ item: evaluation, index: index === -1 ? filtered.length : index, exiting: false });

    const result = await dispatch(deleteEvaluation(evaluation.id));
    if (deleteEvaluation.fulfilled.match(result)) {
      // If the row being deleted is currently selected/showing in the
      // detail panel, clear the selection so it doesn't linger on screen.
      if (selectedId === evaluation.id) setSearchParams({});
      // Flip to the collapse/fade-out phase, then drop the stashed row
      // once the CSS transition has had time to finish.
      setDeleteAnim((prev) => (prev && prev.item.id === evaluation.id ? { ...prev, exiting: true } : prev));
      window.setTimeout(() => {
        setDeleteAnim((prev) => (prev && prev.item.id === evaluation.id ? null : prev));
      }, DELETE_EXIT_MS);
    } else {
      // Delete failed — the row is still in the store, so just drop the
      // stashed copy and let it re-render normally.
      setDeleteAnim(null);
    }
  };

  // Merges the stashed row back into the rendered list for as long as
  // deleteAnim is active — covers both the brief window where the API call
  // has already succeeded and Redux has removed it from `list`/`filtered`,
  // and the exit-animation phase that follows.
  const displayList = useMemo(() => {
    if (!deleteAnim || filtered.some((e) => e.id === deleteAnim.item.id)) return filtered;
    const merged = [...filtered];
    merged.splice(Math.min(deleteAnim.index, merged.length), 0, deleteAnim.item);
    return merged;
  }, [filtered, deleteAnim]);

  // Opens the test-details drawer for a model, scoped to one metric row's
  // worth of test cases when opened from a metric-specific row in the
  // results table (metric === null for the no-breakdown fallback row,
  // which shows every test case for that model).
  const openDrawer = (model: ModelResult, metric: string | null) => {
    setDetailsModel(model);
    setDetailsMetric(metric);
    setTestFilter('all');
  };

  // ---- drawer width, drag-to-resize from the left edge -------------------
  const DRAWER_MIN_WIDTH = 380;
  // Matches the CSS max-width below (calc(100vw - 256px)) — 256px is the
  // app's global sidebar width, so the drawer can never be dragged wide
  // enough to sit underneath/behind it.
  const getDrawerMaxWidth = () => window.innerWidth - 256;
  const [drawerWidth, setDrawerWidth] = useState(480);
  const [isResizingDrawer, setIsResizingDrawer] = useState(false);
  const resizeStartRef = useRef<{ x: number; width: number } | null>(null);

  const startDrawerResize = (e: React.MouseEvent) => {
    e.preventDefault();
    resizeStartRef.current = { x: e.clientX, width: drawerWidth };
    setIsResizingDrawer(true);
  };

  useEffect(() => {
    if (!isResizingDrawer) return;
    const onMove = (e: MouseEvent) => {
      if (!resizeStartRef.current) return;
      // Drawer is anchored to the right edge and the handle sits on its
      // left edge, so dragging left (clientX decreasing) should widen it.
      const delta = resizeStartRef.current.x - e.clientX;
      const next = Math.min(getDrawerMaxWidth(), Math.max(DRAWER_MIN_WIDTH, resizeStartRef.current.width + delta));
      setDrawerWidth(next);
    };
    const onUp = () => setIsResizingDrawer(false);
    window.addEventListener('mousemove', onMove);
    window.addEventListener('mouseup', onUp);
    // Keep the resize cursor and prevent text selection for the whole page
    // while dragging, not just while the pointer is exactly over the handle.
    document.body.style.cursor = 'ew-resize';
    document.body.style.userSelect = 'none';
    return () => {
      window.removeEventListener('mousemove', onMove);
      window.removeEventListener('mouseup', onUp);
      document.body.style.cursor = '';
      document.body.style.userSelect = '';
    };
  }, [isResizingDrawer]);

  // ---- test-details pass/fail filter --------------------------------------
  const [testFilter, setTestFilter] = useState<'all' | 'passed' | 'failed'>('all');

  // Close the details drawer with Escape.
  useEffect(() => {
    if (!detailsModel) return;
    const onKey = (e: KeyboardEvent) => {
      if (e.key === 'Escape') setDetailsModel(null);
    };
    window.addEventListener('keydown', onKey);
    return () => window.removeEventListener('keydown', onKey);
  }, [detailsModel]);

  // Close the stop/delete confirm dialog with Escape.
  useEffect(() => {
    if (!confirmTarget) return;
    const onKey = (e: KeyboardEvent) => {
      if (e.key === 'Escape') setConfirmTarget(null);
    };
    window.addEventListener('keydown', onKey);
    return () => window.removeEventListener('keydown', onKey);
  }, [confirmTarget]);

  const modelName = (id: string) => models.find((m) => m.id === id)?.name || id;
  const providerName = (id: string) => {
    const model = models.find((m) => m.id === id);
    return providers.find((p) => p.id === model?.provider_id)?.name || model?.provider_id || '—';
  };

  const results = selected ? resultsByEvalId[selected.id] : undefined;
  const resultsStatus = selected ? resultsStatusByEvalId[selected.id] : undefined;
  const resultsError = selected ? resultsErrorByEvalId[selected.id] : undefined;

  // Whether the Run Configuration panel has anything worth showing —
  // top-level max_retries/timeout are deliberately excluded from display,
  // so their presence alone shouldn't be enough to render an otherwise-
  // empty panel (just a title with nothing under it).
  const mc = results?.metrics_config;
  const hasConfigToShow = !!(
    mc &&
    (mc.retest_on_wrong != null ||
      mc.retest_verify_metric ||
      (mc.model_retry_config && Object.keys(mc.model_retry_config).length > 0))
  );

  const StatusBadge = ({ status }: { status: EvaluationStatusValue }) => (
    <span className={`${styles.status} ${styles[`status--${statusVariant(status)}`]}`}>
      {status === 'running' && <span className={styles['live-dot']} />}
      {status}
    </span>
  );

  return (
    <div className={`page-enter pg-shell ${styles.history}`}>
      <div className={styles['history__header']}>
        <div>
          <p className={styles['history__header-eyebrow']}>Activity</p>
          <h1>History</h1>
          <p className={styles['history__header-sub']}>All past and in-progress evaluations</p>
        </div>
        <div className={styles['history__header-meta']}>
          <HistoryIcon size={13} />
          {list.length} evaluation{list.length === 1 ? '' : 's'} tracked
        </div>
      </div>

      {/* List + detail panels scroll independently, so pg-body itself doesn't
          scroll here — .shell fills it instead. */}
      <div className={`pg-body ${styles['pg-body-fixed']}`}>
        <div className={styles.shell}>
          {/* ---------- Sidebar list ---------- */}
          <div className={styles.sidebar}>
            <div className={styles.filters}>
              <div className={styles['filter-toolbar']}>
                <span className={styles['filter-toolbar__label']}>Filters</span>
                <div className={styles['filter-toolbar__divider']} />
                <button
                  type="button"
                  className={`${styles['filter-toolbar__btn']} ${activeFilter === 'search' ? styles.on : ''}`}
                  onClick={() => toggleFilter('search')}
                  title="Search"
                >
                  <Search size={15} />
                  {search && <span className={styles['filter-toolbar__dot']} />}
                </button>
                <button
                  type="button"
                  className={`${styles['filter-toolbar__btn']} ${activeFilter === 'type' ? styles.on : ''}`}
                  onClick={() => toggleFilter('type')}
                  title="Filter by type"
                >
                  <SlidersHorizontal size={15} />
                  {typeFilter !== 'All' && <span className={styles['filter-toolbar__dot']} />}
                </button>
                <button
                  type="button"
                  className={`${styles['filter-toolbar__btn']} ${activeFilter === 'date' ? styles.on : ''}`}
                  onClick={() => toggleFilter('date')}
                  title="Filter by date"
                >
                  <CalendarDays size={15} />
                  {dateFilter !== 'all' && <span className={styles['filter-toolbar__dot']} />}
                </button>
                <button
                  type="button"
                  className={`${styles['filter-toolbar__btn']} ${activeFilter === 'status' ? styles.on : ''}`}
                  onClick={() => toggleFilter('status')}
                  title="Filter by status"
                >
                  <ListChecks size={15} />
                  {statusFilter !== 'All' && <span className={styles['filter-toolbar__dot']} />}
                </button>

                <div className={styles['filter-toolbar__summary']}>
                  {search && (
                    <span className={styles['filter-chip']}>
                      <span>“{search}”</span>
                      <X size={11} onClick={() => setSearch('')} />
                    </span>
                  )}
                  {typeFilter !== 'All' && (
                    <span className={styles['filter-chip']}>
                      <span>{TYPE_LABEL[typeFilter]}</span>
                      <X size={11} onClick={() => changeTypeFilter('All')} />
                    </span>
                  )}
                  {dateFilter !== 'all' && (
                    <span className={styles['filter-chip']}>
                      <span>{DATE_LABEL[dateFilter]}</span>
                      <X size={11} onClick={() => setDateFilter('all')} />
                    </span>
                  )}
                  {statusFilter !== 'All' && (
                    <span className={styles['filter-chip']}>
                      <span>{STATUS_LABEL[statusFilter]}</span>
                      <X size={11} onClick={() => changeStatusFilter('All')} />
                    </span>
                  )}
                </div>
              </div>

              <div className={`${styles['filter-panel']} ${activeFilter ? styles['filter-panel--open'] : ''}`}>
                {activeFilter === 'search' && (
                  <div>
                    <div className={styles['panel-search']}>
                      <Search size={16} />
                      <input
                        ref={searchInputRef}
                        placeholder="Search evaluations…"
                        value={search}
                        onChange={(e) => setSearch(e.target.value)}
                      />
                    </div>
                  </div>
                )}
                {activeFilter === 'type' && (
                  <div>
                    <div className={styles['panel-pills']}>
                      {['All', 'model', 'agent', 'rag'].map((t) => (
                        <button
                          key={t}
                          className={`${styles['panel-pill']} ${typeFilter === t ? styles.on : ''}`}
                          onClick={() => {
                            changeTypeFilter(t);
                            setActiveFilter(null);
                          }}
                        >
                          {t === 'All' ? 'All' : TYPE_LABEL[t]}
                        </button>
                      ))}
                    </div>
                  </div>
                )}
                {activeFilter === 'date' && (
                  <div>
                    <div className={styles['panel-pills']}>
                      {Object.entries(DATE_LABEL).map(([value, label]) => (
                        <button
                          key={value}
                          className={`${styles['panel-pill']} ${dateFilter === value ? styles.on : ''}`}
                          onClick={() => {
                            setDateFilter(value);
                            setActiveFilter(null);
                          }}
                        >
                          {label}
                        </button>
                      ))}
                    </div>
                  </div>
                )}
                {activeFilter === 'status' && (
                  <div>
                    <div className={styles['panel-pills']}>
                      {Object.entries(STATUS_LABEL).map(([value, label]) => (
                        <button
                          key={value}
                          className={`${styles['panel-pill']} ${statusFilter === value ? styles.on : ''}`}
                          onClick={() => {
                            changeStatusFilter(value);
                            setActiveFilter(null);
                          }}
                        >
                          {label}
                        </button>
                      ))}
                    </div>
                  </div>
                )}
              </div>

              {listStatus === 'failed' && list.length === 0 && (
                <div className={styles.empty}>{listError || 'Failed to load evaluations.'}</div>
              )}
              {listStatus !== 'loading' && total > 0 && (list.length === 0 || filtered.length === 0) && (
                <div className={styles.empty}>No evaluations match your filters.</div>
              )}
            </div>

            <div className={styles.rows}>
              {listStatus === 'loading' && list.length === 0 && <SkeletonListRows count={5} />}

              {/* True empty state — the account has no evaluations at all yet
                  (total === 0), as opposed to "no evaluations match your
                  current page/filters" (handled above via styles.empty),
                  which can now happen even with list.length === 0 if a
                  server-side status/type filter or a later page just has no
                  rows while other pages/filters still do. */}
              {listStatus === 'succeeded' && total === 0 && list.length === 0 && (
                <div className={styles['sidebar-empty']}>
                  <div className={styles['sidebar-empty__icon']}>
                    <HistoryIcon size={22} />
                  </div>
                  <h3 className={styles['sidebar-empty__title']}>No evaluations yet</h3>
                  <p className={styles['sidebar-empty__sub']}>
                    Once you launch an evaluation, it'll show up here so you can track progress and review results.
                  </p>
                  <button type="button" className={styles['sidebar-empty__cta']} onClick={() => navigate('/evaluations/new')}>
                    <PlaySquare size={14} />
                    Start your first evaluation
                  </button>
                </div>
              )}

              {displayList.map((e) => {
                const Icon = TYPE_ICON[e.eval_type] || Sparkles;
                const isSelected = selected?.id === e.id;
                const isRunning = e.status === 'running';
                const isDeletingRow = deleteAnim?.item.id === e.id;
                const isExitingRow = isDeletingRow && deleteAnim.exiting;
                return (
                  <div
                    key={e.id}
                    className={`${styles.row} ${isSelected ? styles.selected : ''} ${isRunning ? `${styles['row--running']} ${styles['row--unselectable']}` : ''} ${isDeletingRow && !isExitingRow ? `${styles['row--deleting']} ${styles['row--unselectable']}` : ''} ${isExitingRow ? styles['row--exiting'] : ''}`}
                    onClick={() => selectRow(e.id)}
                  >
                    <div className={styles.row__top}>
                      <div className={styles.row__icon}>
                        <Icon size={16} />
                      </div>
                      <div className={styles.row__name}>{e.name}</div>
                    </div>
                    <div className={styles.row__badges}>
                      <span className={styles['type-tag']}>{TYPE_LABEL[e.eval_type] || e.eval_type}</span>
                      <StatusBadge status={e.status} />
                      {isRunning ? (
                        <button
                          type="button"
                          className={styles['row__stop-btn']}
                          onClick={(evt) => requestConfirm(evt, e, 'cancel')}
                          disabled={cancelingId === e.id}
                          title="Stop this evaluation"
                        >
                          {cancelingId === e.id ? <Loader2 size={11} className={styles.spin} /> : <StopCircle size={11} />}
                          {cancelingId === e.id ? 'Stopping…' : 'Stop'}
                        </button>
                      ) : (
                        <button
                          type="button"
                          className={styles['row__delete-btn']}
                          onClick={(evt) => requestConfirm(evt, e, 'delete')}
                          disabled={deletingId === e.id}
                          title="Delete this evaluation"
                        >
                          {deletingId === e.id ? <Loader2 size={12} className={styles.spin} /> : <Trash2 size={12} />}
                        </button>
                      )}
                    </div>
                    <div className={styles.row__meta}>{formatDate(e.created_at, false)}</div>
                    {isRunning &&
                      (() => {
                        const p = progressByEvalId[e.id];
                        const current = p?.celeryState?.current ?? 0;
                        const total = p?.celeryState?.total ?? 0;
                        const pct = total > 0 ? Math.min(100, Math.round((current / total) * 100)) : 0;
                        return (
                          <div className={styles['row__progress']}>
                            <div className={styles['row__progress-top']}>
                              <span className={styles['row__progress-caption']}>Progress</span>
                              <span className={styles['row__progress-pct']}>{pct}%</span>
                            </div>
                            <div className={styles['row__progress-track']}>
                              <div className={styles['row__progress-fill']} style={{ width: `${pct}%` }} />
                            </div>
                            {total > 0 && (
                              <div className={styles['row__progress-count']}>
                                {current} / {total} completed
                              </div>
                            )}
                          </div>
                        );
                      })()}
                    <div className={styles.row__stats}>
                      <span>{e.top_model ? `🏆 ${e.top_model}` : '—'}</span>
                      <span>{e.top_score != null ? `${e.top_score}%` : '—'}</span>
                      <span>{(e.model_ids || []).length} models</span>
                    </div>
                  </div>
                );
              })}
            </div>

            {/* Pagination bar — only worth showing once there's more than
                one page, or the page-size control is worth exposing even at
                exactly one page so it's discoverable before it's needed. */}
            {total > 0 && (
              <div className={styles.pagination}>
                <div className={styles['pagination__info']}>
                  {rangeStart}–{rangeEnd} of {total}
                </div>
                <div className={styles['pagination__controls']}>
                  <select
                    className={styles['pagination__size-select']}
                    value={pageSizeState}
                    onChange={(e) => changePageSize(Number(e.target.value))}
                    title="Rows per page"
                  >
                    {PAGE_SIZE_OPTIONS.map((n) => (
                      <option key={n} value={n}>
                        {n} / page
                      </option>
                    ))}
                  </select>
                  <button
                    type="button"
                    className={styles['pagination__nav-btn']}
                    onClick={() => setPage((p) => Math.max(1, p - 1))}
                    disabled={pageState <= 1 || listStatus === 'loading'}
                    title="Previous page"
                  >
                    <ChevronLeft size={14} />
                  </button>
                  <span className={styles['pagination__page-label']}>
                    {pageState} / {totalPages}
                  </span>
                  <button
                    type="button"
                    className={styles['pagination__nav-btn']}
                    onClick={() => setPage((p) => Math.min(totalPages, p + 1))}
                    disabled={pageState >= totalPages || listStatus === 'loading'}
                    title="Next page"
                  >
                    <ChevronRight size={14} />
                  </button>
                </div>
              </div>
            )}
          </div>

          {/* ---------- Detail panel ---------- */}
          <div className={styles.detail}>
            {!selected ? (
              <div className={styles['detail-empty']}>Select an evaluation to see its details.</div>
            ) : (
              <>
                <div className={styles['detail-hdr']}>
                  <div>
                    <div className={styles['detail-hdr__badges']}>
                      <span className={styles['type-tag']}>{TYPE_LABEL[selected.eval_type] || selected.eval_type}</span>
                      <StatusBadge status={selected.status} />
                    </div>
                    <h2 className={styles['detail-hdr__name']}>{selected.name || 'Untitled evaluation'}</h2>
                    <div className={styles['detail-hdr__date']}>Created {formatDate(selected.created_at, true)}</div>
                  </div>
                  {/* Only offered once the backend has generated a report row
                      for this evaluation (selected.report.report_id present) —
                      same options/behavior as the Reports page. HTML is only
                      offered when the results fetch reports has_html_report
                      === true (not available until that fetch resolves, so
                      the HTML button can pop in a moment after the others). */}
                  {selected.report?.report_id && (
                    <div className={styles['detail-hdr__actions']}>
                      {[...DOWNLOAD_OPTIONS, ...(results?.has_html_report ? [HTML_DOWNLOAD_OPTION] : [])].map((opt) => (
                        <button
                          key={opt.format}
                          className={styles['dl-btn']}
                          disabled={downloadingId === selected.report?.report_id}
                          onClick={() => {
                            if (!selected.report?.report_id) return;
                            dispatch(
                              downloadReport({
                                reportId: selected.report.report_id,
                                format: opt.format,
                                filenameHint: selected.report.title || selected.name,
                              })
                            );
                          }}
                        >
                          {downloadingId === selected.report?.report_id ? (
                            <Loader2 size={12} className={styles.spin} />
                          ) : (
                            <Download size={12} />
                          )}
                          {opt.label}
                        </button>
                      ))}
                    </div>
                  )}
                </div>

                <div className={styles['summary-cards']}>
                  <div className={styles['summary-card']}>
                    <span className={`${styles['summary-card__icon']} ${styles['summary-card__icon--win']}`}>
                      <Award size={16} />
                    </span>
                    <div>
                      <div className={styles['summary-card__label']}>Winner</div>
                      <div className={styles['summary-card__val']}>
                        {selected.top_model || '—'}
                        {selected.top_score != null ? ` · ${selected.top_score}%` : ''}
                      </div>
                    </div>
                  </div>
                  <div className={styles['summary-card']}>
                    <span className={`${styles['summary-card__icon']} ${styles['summary-card__icon--info']}`}>
                      <ListChecks size={16} />
                    </span>
                    <div>
                      <div className={styles['summary-card__label']}>
                        {isHarnessEval(selected) ? 'Tasks / Models' : 'Questions / Models'}
                      </div>
                      <div className={styles['summary-card__val']}>
                        {(selected.total_questions ?? 0).toLocaleString()} &middot; {(selected.model_ids || []).length} models
                      </div>
                    </div>
                  </div>
                  <div className={styles['summary-card']}>
                    <span className={`${styles['summary-card__icon']} ${styles['summary-card__icon--status']}`}>
                      <Clock size={16} />
                    </span>
                    <div>
                      <div className={styles['summary-card__label']}>Status</div>
                      <div className={styles['summary-card__val']}>
                        {selected.status || '—'}
                        {selected.completed_at ? ` · ${formatDate(selected.completed_at, false)}` : ''}
                      </div>
                    </div>
                  </div>
                </div>

                {/* Results — fetched for every status now (not just
                    'completed'), so pending/running/failed/canceled runs
                    still surface benchmark/dataset/metrics-tested/started
                    via the meta-strip even with no per-model rows yet. */}
                {/* Document-agent harness runs: agent scorecard, per-use-case
                    breakdown, error analysis and trace store — see
                    HarnessScorecard.tsx. Everything else keeps the existing
                    results flow below, unchanged. */}
                {isHarnessEval(selected) ? (
                  <HarnessScorecard evaluationId={selected.id} modelName={modelName} reloadKey={harnessReloadKey} />
                ) : (
                <>
                {resultsStatus === 'loading' && !results && (
                  <div className={styles.empty}>
                    <Loader2 size={16} className={styles.spin} /> Loading evaluation details…
                  </div>
                )}
                {resultsStatus === 'failed' && !results && (
                  <div className={styles['status-message']}>
                    {selected.status === 'completed'
                      ? resultsError || 'Failed to load results.'
                      : RESULTS_PLACEHOLDER[selected.status] || 'No results available yet.'}
                  </div>
                )}
                {results && (
                  <>
                    {/* Run configuration (metrics_config) — comes from the
                        results fetch (GET /evaluations/{id}/results), not
                        the list item. Genuinely dynamic on the wire (can be
                        {}, a subset, or the full shape), so every piece
                        below renders only if that specific field is
                        actually present rather than assuming a fixed shape. */}
                    {hasConfigToShow && (
                      <div className={styles['config-panel']}>
                        <div className={styles['config-panel__title']}>Run configuration</div>
                        <div className={styles['config-panel__grid']}>
                          {/* Top-level max_retries/timeout deliberately not shown —
                              only the per-model overrides below are relevant here. */}
                          {results.metrics_config.retest_on_wrong != null && (
                            <div className={styles['config-panel__item']}>
                              <span className={styles['config-panel__label']}>Retest on wrong</span>
                              <span className={styles['config-panel__val']}>{results.metrics_config.retest_on_wrong ? 'Yes' : 'No'}</span>
                            </div>
                          )}
                          {results.metrics_config.retest_on_wrong && results.metrics_config.retest_max_rounds != null && (
                            <div className={styles['config-panel__item']}>
                              <span className={styles['config-panel__label']}>Retest max rounds</span>
                              <span className={styles['config-panel__val']}>{results.metrics_config.retest_max_rounds}</span>
                            </div>
                          )}
                          {results.metrics_config.retest_verify_metric && (
                            <div className={styles['config-panel__item']}>
                              <span className={styles['config-panel__label']}>Retest verify metric</span>
                              <span className={styles['config-panel__val']}>{results.metrics_config.retest_verify_metric}</span>
                            </div>
                          )}
                        </div>

                        {results.metrics_config.model_retry_config &&
                          Object.keys(results.metrics_config.model_retry_config).length > 0 && (
                            <div className={styles['config-panel__models']}>
                              <span className={styles['config-panel__label']}>Per-model retry overrides</span>
                              <div className={styles['config-panel__model-list']}>
                                {Object.entries(results.metrics_config.model_retry_config).map(([modelId, cfg]) => (
                                  <div key={modelId} className={styles['config-panel__model-row']}>
                                    <span className={styles['config-panel__model-name']}>{modelName(modelId)}</span>
                                    <span className={styles['config-panel__model-vals']}>
                                      {cfg?.max_retries != null && <span>Retries: {cfg.max_retries}</span>}
                                      {cfg?.timeout != null && <span>Timeout: {cfg.timeout}s</span>}
                                    </span>
                                  </div>
                                ))}
                              </div>
                            </div>
                          )}
                      </div>
                    )}

                    {/* Extra fields from GET /evaluations/{id}/results — benchmark,
                        dataset, metrics tested, and when the run actually started. */}
                    <div className={styles['meta-strip']}>
                      {results.benchmark && (
                        <div className={styles['meta-strip__item']}>
                          <span className={styles['meta-strip__label']}>Benchmark</span>
                          <span className={styles['meta-strip__val']}>{results.benchmark}</span>
                        </div>
                      )}
                      {results.dataset_id && (
                        <div className={styles['meta-strip__item']}>
                          <span className={styles['meta-strip__label']}>Dataset</span>
                          <span className={styles['meta-strip__val']}>{results.dataset_id}</span>
                        </div>
                      )}
                      {results.started_at && (
                        <div className={styles['meta-strip__item']}>
                          <span className={styles['meta-strip__label']}>Started</span>
                          <span className={styles['meta-strip__val']}>{formatDate(results.started_at, true)}</span>
                        </div>
                      )}
                      {(results.selected_metrics || []).length > 0 && (
                        <div className={styles['meta-strip__item']}>
                          <span className={styles['meta-strip__label']}>Metrics tested</span>
                          <span className={styles['meta-strip__chips']}>
                            {(results.selected_metrics || []).map((m) => (
                              <span key={m} className={styles['type-tag']}>{m}</span>
                            ))}
                          </span>
                        </div>
                      )}
                    </div>

                    {(results.results || []).length > 0 ? (
                      <div className={styles.results}>
                        <table className={styles['results-table']}>
                          <thead>
                            <tr>
                              <th>Rank</th>
                              <th>Model</th>
                              <th>Provider</th>
                              <th>Metric</th>
                              <th>Score</th>
                              <th>Passed</th>
                              <th>Failed</th>
                              <th />
                            </tr>
                          </thead>
                          <tbody>
                            {(results.results || []).map((r) => {
                              const breakdown = Object.entries(r.metric_breakdown || {});
                              const rowSpan = breakdown.length || 1;
                              const winnerClass = r.rank === 1 ? styles.winner : '';

                              // One row per metric when the model has a
                              // breakdown — Rank/Model/Provider are merged
                              // across those rows via rowSpan rather than
                              // repeated on each line.
                              if (breakdown.length > 0) {
                                return breakdown.map(([metricLabel, m], idx) => (
                                  <tr key={`${r.model_id}-${metricLabel}`} className={winnerClass}>
                                    {idx === 0 && (
                                      <>
                                        <td className={styles['cell-rank']} rowSpan={rowSpan}>
                                          {r.rank === 1 ? '🏆 ' : ''}
                                          {r.rank ?? '—'}
                                        </td>
                                        <td className={styles['cell-model']} rowSpan={rowSpan}>{modelName(r.model_id)}</td>
                                        <td className={styles['cell-provider']} rowSpan={rowSpan}>{r.provider || providerName(r.model_id)}</td>
                                      </>
                                    )}
                                    <td className={styles['cell-metric']}>{metricLabel}</td>
                                    <td className={styles['cell-num']}>{Math.round(Math.max(0, Math.min(1, m.score ?? 0)) * 100)}%</td>
                                    <td className={styles['cell-pass']}>{m.passed ?? 0}</td>
                                    <td className={styles['cell-fail']}>{m.failed ?? 0}</td>
                                    <td className={styles['cell-details']}>
                                      {(r.details?.some((d) => d.metric_passed && metricLabel in d.metric_passed) ?? false) && (
                                        <button
                                          type="button"
                                          className={styles['details-btn']}
                                          title={`View test-by-test details for ${metricLabel}`}
                                          onClick={() => openDrawer(r, metricLabel)}
                                        >
                                          <ListTree size={14} />
                                        </button>
                                      )}
                                    </td>
                                  </tr>
                                ));
                              }

                              // No metric breakdown for this model — a
                              // single plain row, details icon (if any)
                              // shows every test case unscoped.
                              return (
                                <tr key={r.model_id} className={winnerClass}>
                                  <td className={styles['cell-rank']}>
                                    {r.rank === 1 ? '🏆 ' : ''}
                                    {r.rank ?? '—'}
                                  </td>
                                  <td className={styles['cell-model']}>{modelName(r.model_id)}</td>
                                  <td className={styles['cell-provider']}>{r.provider || providerName(r.model_id)}</td>
                                  <td className={styles['cell-metric']}>—</td>
                                  <td className={styles['cell-num']}>{r.score ?? 0}%</td>
                                  <td className={styles['cell-pass']}>{r.passed_tests ?? 0}</td>
                                  <td className={styles['cell-fail']}>{r.failed_tests ?? 0}</td>
                                  <td className={styles['cell-details']}>
                                    {(r.details?.length ?? 0) > 0 && (
                                      <button
                                        type="button"
                                        className={styles['details-btn']}
                                        title="View test-by-test details"
                                        onClick={() => openDrawer(r, null)}
                                      >
                                        <ListTree size={14} />
                                      </button>
                                    )}
                                  </td>
                                </tr>
                              );
                            })}
                          </tbody>
                        </table>
                      </div>
                    ) : (
                      <div className={styles['status-message']}>
                        {RESULTS_PLACEHOLDER[selected.status] || 'No results available.'}
                      </div>
                    )}
                  </>
                )}
                </>
                )}
              </>
            )}
          </div>
        </div>
      </div>

      {/* ---------- Test-detail / metric-score slide-over ---------- */}
      <div className={`${styles['drawer-overlay']} ${detailsModel ? styles['drawer-overlay--open'] : ''}`} onClick={() => setDetailsModel(null)} />
      <div
        className={`${styles.drawer} ${detailsModel ? styles['drawer--open'] : ''} ${isResizingDrawer ? styles['drawer--resizing'] : ''}`}
        style={{ width: drawerWidth }}
        role="dialog"
        aria-hidden={!detailsModel}
      >
        {/* Drag left/right from here to resize. Only meaningful once the
            drawer is actually open, but kept mounted (not conditionally
            rendered) so a drag in progress doesn't get cut off mid-gesture
            if detailsModel changes. */}
        <div
          className={styles['drawer__resize-handle']}
          onMouseDown={startDrawerResize}
          role="separator"
          aria-orientation="vertical"
          title="Drag to resize"
        />
        {detailsModel && (
          <>
            {(() => {
              // Scoped to one metric's test cases when opened from a metric
              // row (detailsMetric set) — a test case belongs to that scope
              // when it has an entry for this metric in metric_passed, since
              // one test case can be scored against several metrics at once.
              // Otherwise every test case for the model (no-breakdown
              // fallback row).
              const scopedDetails = (detailsModel.details || []).filter(
                (d) => !detailsMetric || (d.metric_passed && detailsMetric in d.metric_passed)
              );
              // Pass/fail state for a given test case, resolved for the
              // current scope — the metric-specific verdict when scoped to
              // one metric (a test case can pass overall but fail a
              // particular metric, or vice versa), otherwise its overall
              // passed flag.
              const isPassed = (d: TestDetail) =>
                detailsMetric ? d.metric_passed?.[detailsMetric] ?? d.passed : d.passed;

              const metricEntry = detailsMetric ? detailsModel.metric_breakdown?.[detailsMetric] : undefined;
              const headerScorePct = metricEntry
                ? Math.round(Math.max(0, Math.min(1, metricEntry.score ?? 0)) * 100)
                : detailsModel.score ?? 0;
              const total = scopedDetails.length;
              const passedCount = scopedDetails.filter(isPassed).length;
              const failedCount = total - passedCount;
              const visible = scopedDetails.filter((d) =>
                testFilter === 'all' ? true : testFilter === 'passed' ? isPassed(d) : !isPassed(d)
              );
              const filters: { key: 'all' | 'passed' | 'failed'; label: string; count: number }[] = [
                { key: 'all', label: 'All', count: total },
                { key: 'passed', label: 'Passed', count: passedCount },
                { key: 'failed', label: 'Failed', count: failedCount },
              ];

              return (
                <>
                  <div className={styles['drawer__header']}>
                    <div>
                      <div className={styles['drawer__eyebrow']}>
                        Test-by-test details{detailsMetric ? ` · ${detailsMetric}` : ''}
                      </div>
                      <h3 className={styles['drawer__title']}>{modelName(detailsModel.model_id)}</h3>
                      <div className={styles['drawer__sub']}>
                        {(detailsModel.provider || providerName(detailsModel.model_id))} · {headerScorePct}% score
                      </div>
                    </div>
                    <button type="button" className={styles['drawer__close']} onClick={() => setDetailsModel(null)} title="Close">
                      <X size={16} />
                    </button>
                  </div>

                  <div className={styles['drawer__filterbar']}>
                    {filters.map((f) => (
                      <button
                        key={f.key}
                        type="button"
                        className={`${styles['test-filter']} ${styles[`test-filter--${f.key}`]} ${testFilter === f.key ? styles.on : ''}`}
                        onClick={() => setTestFilter(f.key)}
                      >
                        {f.key === 'passed' && <CheckCircle2 size={12} />}
                        {f.key === 'failed' && <XCircle size={12} />}
                        {f.label}
                        <span className={styles['test-filter__count']}>{f.count}</span>
                      </button>
                    ))}
                  </div>

                  <div className={styles['drawer__body']}>
                    {visible.length === 0 ? (
                      <div className={styles['drawer__empty']}>
                        {testFilter === 'passed' && 'No passed tests to show.'}
                        {testFilter === 'failed' && 'No failed tests to show.'}
                        {testFilter === 'all' && 'No test details available.'}
                      </div>
                    ) : (
                      visible.map((d, i) => {
                        const passedHere = isPassed(d);
                        const metricScorePct =
                          detailsMetric && d.metric_scores?.[detailsMetric] != null
                            ? Math.round(Math.max(0, Math.min(1, d.metric_scores[detailsMetric])) * 100)
                            : null;
                        return (
                          <div key={i} className={`${styles['detail-card']} ${passedHere ? styles['detail-card--pass'] : styles['detail-card--fail']}`}>
                            <div className={styles['detail-card__hdr']}>
                              <span className={styles['detail-card__task']}>{d.task || `Test ${i + 1}`}</span>
                              <span className={`${styles['detail-card__badge']} ${passedHere ? styles['detail-card__badge--pass'] : styles['detail-card__badge--fail']}`}>
                                {passedHere ? <CheckCircle2 size={12} /> : <XCircle size={12} />}
                                {passedHere ? 'Passed' : 'Failed'}
                                {metricScorePct != null && ` · ${metricScorePct}%`}
                              </span>
                            </div>
                            <div className={styles['detail-card__field']}>
                              <span className={styles['detail-card__label']}>Input</span>
                              <div className={styles['detail-card__text']}>{d.input || '—'}</div>
                            </div>
                            <div className={styles['detail-card__row']}>
                              <div className={styles['detail-card__field']}>
                                <span className={styles['detail-card__label']}>Expected</span>
                                <div className={styles['detail-card__text']}>{d.expected_output || '—'}</div>
                              </div>
                              <div className={styles['detail-card__field']}>
                                <span className={styles['detail-card__label']}>Actual</span>
                                <div className={`${styles['detail-card__text']} ${!passedHere ? styles['detail-card__text--fail'] : ''}`}>
                                  {d.actual_output || '—'}
                                </div>
                              </div>
                            </div>
                          </div>
                        );
                      })
                    )}
                  </div>
                </>
              );
            })()}
          </>
        )}
      </div>

      {/* ---------- Stop / delete confirm dialog ---------- */}
      {confirmTarget && (
        <div className={styles['confirm-overlay']} onClick={() => setConfirmTarget(null)}>
          <div className={styles['confirm-dialog']} role="alertdialog" aria-modal="true" onClick={(evt) => evt.stopPropagation()}>
            <div className={styles['confirm-dialog__icon']}>
              <AlertTriangle size={20} />
            </div>
            {confirmTarget.action === 'cancel' ? (
              <>
                <h3 className={styles['confirm-dialog__title']}>Stop this evaluation?</h3>
                <p className={styles['confirm-dialog__body']}>
                  <strong>{confirmTarget.evaluation.name || 'This evaluation'}</strong> is still running. Stopping it
                  now will end the run early — progress made so far won't be recoverable.
                </p>
                <div className={styles['confirm-dialog__actions']}>
                  <button type="button" className={styles['confirm-dialog__btn--ghost']} onClick={() => setConfirmTarget(null)}>
                    Keep running
                  </button>
                  <button type="button" className={styles['confirm-dialog__btn--danger']} onClick={runConfirmedAction}>
                    <StopCircle size={14} />
                    Stop evaluation
                  </button>
                </div>
              </>
            ) : (
              <>
                <h3 className={styles['confirm-dialog__title']}>Delete this evaluation?</h3>
                <p className={styles['confirm-dialog__body']}>
                  <strong>{confirmTarget.evaluation.name || 'This evaluation'}</strong> and its results will be
                  permanently deleted. This can't be undone.
                </p>
                <div className={styles['confirm-dialog__actions']}>
                  <button type="button" className={styles['confirm-dialog__btn--ghost']} onClick={() => setConfirmTarget(null)}>
                    Cancel
                  </button>
                  <button type="button" className={styles['confirm-dialog__btn--danger']} onClick={runConfirmedAction}>
                    <Trash2 size={14} />
                    Delete evaluation
                  </button>
                </div>
              </>
            )}
          </div>
        </div>
      )}
    </div>
  );
}






































import { Fragment, useEffect, useMemo, useRef, useState } from 'react';
import { ChevronDown, ChevronRight, Loader2 } from 'lucide-react';
import { harnessResultsApi } from '../../api/endpoints/harnessResults';
import type { HarborRunsResponse } from '../../api/endpoints/harnessResults';
import { formatDate, isDateField } from '../../utils/formatDate';
import styles from './HarnessScorecard.module.scss';

// ---------------------------------------------------------------------------
// HarnessScorecard — the detail view for a harness evaluation (eval_type
// 'harness'), rendered by History.tsx in place of the per-model results
// table. It shows GET /harbor/runs/{eval_id} exactly as received:
//   1. runs               — every run field, one column per run
//   2. dimension_results  — every trial of the selected run, one column per
//                           field; open a row for its dimension_details and
//                           dimension_details.recovery
// Field names are the API's own. Values are not rounded, rescaled or
// derived: null shows as "null", a missing field as "—", booleans as
// true/false. Fields the backend adds later appear automatically after the
// documented ones.
// ---------------------------------------------------------------------------

const RUN_FIELDS = [
  'id',
  'model_id',
  'job_name',
  'dataset_source',
  'registry_dataset',
  'agent_name',
  'n_total_trials',
  'n_completed_trials',
  'n_errored_trials',
  'mean_reward',
  'pass_rate',
  'created_at',
];
const TRIAL_FIELDS = [
  'trial_name',
  'task_name',
  'reward',
  'tool_integration_score',
  'tool_call_count',
  'tool_error_count',
  'context_management_score',
  'context_truncation_events',
  'max_context_tokens',
  'orchestration_score',
  'orchestration_steps',
  'orchestration_replans',
  'started_at',
  'finished_at',
  'tool_match',
];
const DETAIL_FIELDS = ['n_steps', 'malformed_calls', 'context_window', 'replan_keywords', 'loops', 'longest_loop'];
const RECOVERY_FIELDS = ['errors', 'recovered', 'recovery_rate'];

type Obj = Record<string, unknown>;
const isObj = (v: unknown): v is Obj => typeof v === 'object' && v !== null && !Array.isArray(v);

// Documented fields first (in API order), then any other keys present.
const fieldsOf = (rows: (Obj | null | undefined)[], known: string[], skip: string[]) => {
  const extra = new Set<string>();
  (rows ?? []).forEach((r) => {
    if (isObj(r)) Object.keys(r).forEach((k) => !known.includes(k) && !skip.includes(k) && extra.add(k));
  });
  return [...known, ...Array.from(extra)];
};

// Date fields (created_at, started_at, finished_at, ...) are shown as a
// readable local date and time; the original string is kept as a tooltip.
// Every other value is shown exactly as received.
const show = (key: string, v: unknown): string =>
  isDateField(key) && typeof v === 'string' && v ? (formatDate(v) === '—' ? v : formatDate(v)) : raw(v);
const tip = (key: string, v: unknown): string | undefined =>
  isDateField(key) && typeof v === 'string' && v ? v : undefined;

// The value exactly as received.
const raw = (v: unknown): string => {
  if (v === undefined) return '—';
  if (v === null) return 'null';
  if (typeof v === 'string') return v;
  if (typeof v === 'number' || typeof v === 'boolean') return String(v);
  try {
    return JSON.stringify(v);
  } catch {
    return String(v);
  }
};

interface Props {
  evaluationId: string;
  // Kept for History.tsx's call signature; values are shown as received.
  modelName?: (id: string) => string;
  // Bumped by History when the evaluation's status changes (e.g. running ->
  // completed): reloads the data in place, without clearing the view.
  reloadKey?: number;
}

export default function HarnessScorecard({ evaluationId, reloadKey = 0 }: Props) {
  const [data, setData] = useState<HarborRunsResponse | null>(null);
  const [error, setError] = useState<string | null>(null);
  const [loading, setLoading] = useState(true);
  const [runIndex, setRunIndex] = useState(0);
  const [openRow, setOpenRow] = useState<number | null>(null);

  const loadedIdRef = useRef<string | null>(null);
  useEffect(() => {
    let cancelled = false;
    // Same evaluation, reloadKey bumped: refresh quietly, keep what's shown.
    const silent = loadedIdRef.current === evaluationId;
    loadedIdRef.current = evaluationId;
    if (!silent) {
      setLoading(true);
      setData(null);
      setRunIndex(0);
      setOpenRow(null);
    }
    setError(null);
    harnessResultsApi
      .get(evaluationId)
      .then((res) => {
        if (!cancelled) setData(res);
      })
      .catch((err) => {
        // A failed quiet refresh keeps the data already on screen.
        if (cancelled || silent) return;
        setError(
          (err as { response?: { data?: { detail?: string } } })?.response?.data?.detail ||
            (err as Error)?.message ||
            'Failed to load the harness results.'
        );
      })
      .finally(() => {
        if (!cancelled) setLoading(false);
      });
    return () => {
      cancelled = true;
    };
  }, [evaluationId, reloadKey]);

  const runs = useMemo(() => (data?.runs ?? []).filter(isObj), [data]);
  const runFields = useMemo(() => fieldsOf(runs, RUN_FIELDS, ['dimension_results']), [runs]);

  if (loading) {
    return (
      <div className={styles.hs__state}>
        <Loader2 size={16} className={styles.hs__spin} /> Loading the harness results…
      </div>
    );
  }
  if (error || !data) {
    return <div className={styles.hs__state}>{error || 'No results available.'}</div>;
  }
  if (runs.length === 0) {
    return <div className={styles.hs__state}>runs: [] (the response has no runs)</div>;
  }

  const runLabel = (i: number) => raw(runs[i]?.model_id ?? runs[i]?.id ?? `run ${i + 1}`);
  const current = runs[Math.min(runIndex, runs.length - 1)];
  const trials = (current?.dimension_results ?? []).filter(isObj);
  const trialFields = fieldsOf(trials, TRIAL_FIELDS, ['dimension_details']);

  return (
    <div className={styles.hs}>
      {/* ---------- 1. runs ---------- */}
      <section className={styles.hs__sec}>
        <div className={styles['hs__sec-head']}>
          <h3>runs</h3>
          <span>
            {runs.length} run{runs.length === 1 ? '' : 's'}
          </span>
        </div>
        <div className={styles['hs__table-wrap']}>
          <table className={styles.hs__table}>
            <thead>
              <tr>
                <th>Field</th>
                {runs.map((_, i) => (
                  <th key={i}>{runLabel(i)}</th>
                ))}
              </tr>
            </thead>
            <tbody>
              {runFields.map((f) => (
                <tr key={f}>
                  <td>
                    <code>{f}</code>
                  </td>
                  {runs.map((r, i) => (
                    <td key={i} title={tip(f, r?.[f])}>
                      {show(f, r?.[f])}
                    </td>
                  ))}
                </tr>
              ))}
              <tr>
                <td>
                  <code>dimension_results</code>
                </td>
                {runs.map((r, i) => (
                  <td key={i}>
                    {(r?.dimension_results ?? []).length} item{(r?.dimension_results ?? []).length === 1 ? '' : 's'}
                  </td>
                ))}
              </tr>
            </tbody>
          </table>
        </div>
      </section>

      {/* ---------- 2. dimension_results ---------- */}
      <section className={styles.hs__sec}>
        <div className={styles['hs__sec-head']}>
          <h3>dimension_results</h3>
          <span>
            {runLabel(Math.min(runIndex, runs.length - 1))} · {trials.length} item{trials.length === 1 ? '' : 's'}. Open a row
            for its dimension_details.
          </span>
        </div>

        {runs.length > 1 && (
          <div className={styles.hs__filters}>
            {runs.map((_, i) => (
              <button
                key={i}
                type="button"
                className={`${styles.hs__chip} ${runIndex === i ? styles['hs__chip--on'] : ''}`}
                onClick={() => {
                  setRunIndex(i);
                  setOpenRow(null);
                }}
              >
                {runLabel(i)}
              </button>
            ))}
          </div>
        )}

        <div className={styles['hs__table-wrap']}>
          <table className={`${styles.hs__table} ${styles['hs__table--rows']}`}>
            <thead>
              <tr>
                <th />
                {trialFields.map((f) => (
                  <th key={f}>
                    <code>{f}</code>
                  </th>
                ))}
              </tr>
            </thead>
            <tbody>
              {trials.map((d, i) => {
                const open = openRow === i;
                const det = d?.dimension_details;
                const detObj = isObj(det) ? det : null;
                const rec = detObj?.recovery;
                const recObj = isObj(rec) ? rec : null;
                const detailFields = detObj ? fieldsOf([detObj], DETAIL_FIELDS, ['recovery']) : [];
                const recoveryFields = recObj ? fieldsOf([recObj], RECOVERY_FIELDS, []) : [];
                const toggle = () => setOpenRow(open ? null : i);
                return (
                  <Fragment key={i}>
                    <tr className={open ? styles['hs__row--open'] : ''} onClick={toggle}>
                      <td className={styles.hs__toggle}>
                        <button
                          type="button"
                          aria-expanded={open}
                          aria-label={open ? 'Hide dimension_details' : 'Show dimension_details'}
                          onClick={(e) => {
                            e.stopPropagation();
                            toggle();
                          }}
                        >
                          {open ? <ChevronDown size={14} /> : <ChevronRight size={14} />}
                        </button>
                      </td>
                      {trialFields.map((f) => (
                        <td key={f} title={tip(f, d?.[f])}>
                          {show(f, d?.[f])}
                        </td>
                      ))}
                    </tr>
                    {open && (
                      <tr className={styles['hs__row--trace']}>
                        <td colSpan={trialFields.length + 1}>
                          <div className={styles.hs__trace}>
                            <div className={styles['hs__trace-head']}>
                              <span>
                                <code>dimension_details</code>
                                {detObj ? '' : `: ${raw(det)}`}
                              </span>
                            </div>
                            {detObj && (
                              <div className={styles['hs__trace-stats']}>
                                {detailFields.map((f) => (
                                  <div key={f} className={styles['hs__trace-stat']}>
                                    <span>
                                      <code>{f}</code>
                                    </span>
                                    <b>{raw(detObj?.[f])}</b>
                                  </div>
                                ))}
                              </div>
                            )}
                            {detObj && (
                              <>
                                <div className={styles['hs__trace-head']}>
                                  <span>
                                    <code>dimension_details.recovery</code>
                                    {recObj ? '' : `: ${raw(rec)}`}
                                  </span>
                                </div>
                                {recObj && (
                                  <div className={styles['hs__trace-stats']}>
                                    {recoveryFields.map((f) => (
                                      <div key={f} className={styles['hs__trace-stat']}>
                                        <span>
                                          <code>{f}</code>
                                        </span>
                                        <b>{raw(recObj?.[f])}</b>
                                      </div>
                                    ))}
                                  </div>
                                )}
                              </>
                            )}
                          </div>
                        </td>
                      </tr>
                    )}
                  </Fragment>
                );
              })}
              {trials.length === 0 && (
                <tr>
                  <td colSpan={trialFields.length + 1} className={styles.hs__none}>
                    dimension_results: [] (no items for this run)
                  </td>
                </tr>
              )}
            </tbody>
          </table>
        </div>
      </section>
    </div>
  );
}
