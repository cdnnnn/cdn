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
// Field names are shown as readable labels (raw key on hover). Values are not rounded, rescaled or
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

// Readable label for an API key: snake_case -> Title Case, with a few
// nicer names (n_total_trials -> "Total Trials", id -> "ID"). Only the
// label changes; the raw key stays available as a tooltip, and values are
// still shown exactly as received.
const LABELS: Record<string, string> = {
  id: 'ID',
  n_total_trials: 'Total Trials',
  n_completed_trials: 'Completed Trials',
  n_errored_trials: 'Errored Trials',
  n_steps: 'Steps',
  dimension_results: 'Dimension Results',
  dimension_details: 'Dimension Details',
};
const label = (key: string): string =>
  LABELS[key] ??
  key
    .replace(/^n_/, '')
    .split(/[_\s.]+/)
    .filter(Boolean)
    .map((w) => w.charAt(0).toUpperCase() + w.slice(1))
    .join(' ');
// Field name cell / tile label: readable label, raw key on hover.
const Key = ({ k }: { k: string }) => (
  <span className={styles.hs__key} title={k}>
    {label(k)}
  </span>
);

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
          <h3>Runs</h3>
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
                    <Key k={f} />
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
                  <Key k="dimension_results" />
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
          <h3>Dimension Results</h3>
          <span>
            {runLabel(Math.min(runIndex, runs.length - 1))} · {trials.length} item{trials.length === 1 ? '' : 's'}. Open a row
            for its details.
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
                    <Key k={f} />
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
                          aria-label={open ? 'Hide details' : 'Show details'}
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
                                <span className={styles['hs__trace-title']} title="dimension_details">Dimension Details</span>
                                {detObj ? '' : `: ${raw(det)}`}
                              </span>
                            </div>
                            {detObj && (
                              <div className={styles['hs__trace-stats']}>
                                {detailFields.map((f) => (
                                  <div key={f} className={styles['hs__trace-stat']}>
                                    <span>
                                      <Key k={f} />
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
                                    <span className={styles['hs__trace-title']} title="dimension_details.recovery">Recovery</span>
                                    {recObj ? '' : `: ${raw(rec)}`}
                                  </span>
                                </div>
                                {recObj && (
                                  <div className={styles['hs__trace-stats']}>
                                    {recoveryFields.map((f) => (
                                      <div key={f} className={styles['hs__trace-stat']}>
                                        <span>
                                          <Key k={f} />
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

























@use '../../styles/_variables' as *;

// ===========================================================================
// HarnessScorecard — detail view for a Document-agent harness run, shown in
// History's detail panel. Same "ink" tokens and em-based type scale as the
// New run wizard (NewEvaluation.module.scss); nothing is redeclared here.
// ===========================================================================

$mono:    $font-mono;
$sans:    $font-body;
$display: $font-display;

.hs {
  font-size: 0.8125rem; // base every em below is relative to
  display: flex;
  flex-direction: column;
  gap: 26px;
  margin-top: 20px;

  @media (min-width: 1800px) {
    font-size: 1rem;
  }

  &__state {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-top: 20px;
    padding: 18px;
    border: 1px dashed $line;
    border-radius: 12px;
    background: $paper;
    color: $ink-2;
    font-size: 0.875rem;
  }

  &__spin { animation: hs-spin 0.8s linear infinite; }

  // ---- section ------------------------------------------------------------
  &__sec { display: flex; flex-direction: column; gap: 12px; }

  &__sec-head {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 6px 16px;

    h3 { font-family: $display; font-size: 1.1538em; font-weight: 800; letter-spacing: -0.01em; color: $ink; }
    span { font-size: 0.9615em; color: $ink-2; }
  }

  // ---- agent cards --------------------------------------------------------
  &__agents { display: grid; gap: 12px; }

  &__agent {
    padding: 16px 18px;
    border: 1px solid $line;
    border-radius: 12px;
    background: $card;

    &--best { border-color: $signal; background: $wash; }
  }

  &__agent-top { display: flex; align-items: center; justify-content: space-between; gap: 10px; }
  &__agent-name { font-family: $display; font-size: 1.1538em; font-weight: 700; color: $ink; }

  &__badge {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    padding: 3px 9px;
    border-radius: 999px;
    background: $signal;
    color: #fff;
    font-size: 0.8462em;
    font-weight: 650;
    white-space: nowrap;
  }

  &__agent-rate {
    margin-top: 10px;
    font-family: $display;
    font-size: 2.4615em;
    font-weight: 800;
    letter-spacing: -0.03em;
    line-height: 1;
    color: $ink;
  }
  &__agent-label { margin-top: 6px; font-size: 0.9615em; color: $ink-2; }

  &__bar { margin-top: 12px; height: 6px; border-radius: 999px; background: $line; overflow: hidden; }
  &__bar-fill { height: 100%; border-radius: 999px; background: $signal; }

  // ---- tables -------------------------------------------------------------
  &__table-wrap { overflow-x: auto; border: 1px solid $line; border-radius: 12px; }

  &__table {
    width: 100%;
    border-collapse: collapse;
    font-size: 1em;

    th {
      padding: 10px 14px;
      background: $paper;
      border-bottom: 1px solid $line;
      text-align: left;
      font-family: $sans;
      font-size: 0.9231em;
      font-weight: 650;
      color: $ink-2;
      white-space: nowrap;
      vertical-align: bottom;

      small { display: block; font-weight: 500; color: $ink-3; }
    }

    td {
      padding: 11px 14px;
      border-bottom: 1px solid $line-2;
      color: $ink;
      vertical-align: middle;

      b { display: block; font-weight: 700; }
      small { display: block; font-size: 0.9231em; color: $ink-2; }
    }
    tbody tr:last-child td { border-bottom: 0; }

    th.hs__num,
    td.hs__num { text-align: right; white-space: nowrap; }
    td.hs__num { font-family: $mono; font-size: 0.9615em; }
    td.hs__num--best { font-weight: 700; color: $signal; }
    td.hs__num--strong { font-weight: 700; }
    td.hs__cell-agent { vertical-align: top; border-right: 1px solid $line-2; }
    td.hs__none { text-align: center; color: $ink-2; }

    // clickable rows (trace store)
    &--rows tbody tr { cursor: pointer; transition: background 0.12s ease; }
    &--rows tbody tr:hover td { background: $paper; }
    &--rows tbody tr.hs__row--open td { background: $wash; border-bottom-color: transparent; }
    &--rows tbody tr.hs__row--trace { cursor: default; }
    &--rows tbody tr.hs__row--trace td,
    &--rows tbody tr.hs__row--trace:hover td { background: $wash; padding-top: 0; }
    &--rows tbody tr.hs__row--trace b,
    &--rows tbody tr.hs__row--trace small { display: revert; }
  }

  // success-rate pill, three tiers (legend under the table)
  &__rate {
    display: inline-block;
    min-width: 46px;
    padding: 3px 8px;
    border-radius: 6px;
    text-align: center;
    font-family: $mono;
    font-size: 0.9615em;
    font-weight: 700;

    &--high { color: $ok; background: $ok-wash; }
    &--mid { color: $ink-2; background: $paper; }
    &--low { color: $danger; background: $danger-wash; }
  }

  &__legend { display: flex; flex-wrap: wrap; gap: 8px; }

  // ---- error bars ---------------------------------------------------------
  &__errbar { display: flex; align-items: center; gap: 10px; }
  &__errbar-track { flex: 1; min-width: 60px; height: 8px; border-radius: 999px; background: $line-2; overflow: hidden; }
  &__errbar-fill { display: block; height: 100%; border-radius: 999px; background: $danger; }
  &__errbar-n { min-width: 22px; text-align: right; font-family: $mono; font-size: 0.9615em; font-weight: 700; color: $ink; }

  // ---- trace store --------------------------------------------------------
  &__filters { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; }
  &__filters-sep { width: 1px; height: 18px; background: $line; }

  &__chip {
    padding: 6px 12px;
    border: 1.5px solid $line;
    border-radius: 999px;
    background: $card;
    font-family: $sans;
    font-size: 0.9615em;
    font-weight: 650;
    color: $ink-2;
    cursor: pointer;
    transition: border-color 0.15s ease, color 0.15s ease, background 0.15s ease;

    &:hover { border-color: $ink-3; color: $ink; }
    &--on { border-color: $signal; background: $wash; color: $signal; }
  }

  &__toggle {
    width: 34px;

    button {
      display: inline-flex;
      padding: 2px;
      border: 0;
      background: transparent;
      color: $ink-2;
      cursor: pointer;
    }
  }

  &__result {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    padding: 3px 9px;
    border-radius: 999px;
    font-size: 0.9231em;
    font-weight: 650;
    white-space: nowrap;

    &--pass { color: $ok; background: $ok-wash; }
    &--fail { color: $danger; background: $danger-wash; }
  }

  // ---- opened trace: verdict, budget tiles, step timeline -----------------
  &__trace {
    display: flex;
    flex-direction: column;
    gap: 14px;
    margin: 4px 0 14px;
    padding: 16px;
    border: 1px solid $line;
    border-radius: 12px;
    background: $card;
    animation: hs-open 0.2s ease;
  }

  &__trace-verdict {
    display: flex;
    align-items: flex-start;
    gap: 12px;
    padding: 12px 14px;
    border-radius: 10px;
    background: $ok-wash;

    b { display: block; font-family: $display; font-size: 1.0769em; font-weight: 700; color: $ink; }
    p { margin-top: 2px; font-size: 0.9615em; color: $ink-2; line-height: 1.45; }

    &--fail { background: $danger-wash; }
    &--fail .hs__trace-verdict-icon { background: $danger; }
  }
  &__trace-verdict-icon {
    flex-shrink: 0;
    width: 28px;
    height: 28px;
    border-radius: 50%;
    display: grid;
    place-items: center;
    background: $ok;
    color: #fff;
  }

  &__trace-stats { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 10px; }
  &__trace-stat {
    display: flex;
    flex-direction: column;
    gap: 6px;
    padding: 10px 12px;
    border: 1px solid $line;
    border-radius: 10px;
    background: $paper;

    > span { display: inline-flex; align-items: center; gap: 6px; font-size: 0.8846em; font-weight: 650; color: $ink-2; }
    > b {
      display: block;
      font-family: $mono;
      font-size: 1.1538em;
      font-weight: 700;
      color: $ink;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    small { display: inline; font-family: $sans; font-size: 0.7333em; font-weight: 500; color: $ink-2; }
    // budget meter
    > i { display: block; height: 4px; border-radius: 999px; background: $line; overflow: hidden; }
    > i em { display: block; height: 100%; border-radius: 999px; background: $signal; }
  }

  &__trace-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    font-size: 0.9615em;
    font-weight: 700;
    color: $ink;
  }
  &__trace-repeat,
  &__step-tag {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    padding: 2px 8px;
    border-radius: 999px;
    background: $danger-wash;
    font-family: $sans;
    font-size: 0.8462em;
    font-weight: 650;
    color: $danger;
    white-space: nowrap;
  }

  &__steps {
    display: flex;
    flex-direction: column;
    list-style: none;

    li {
      position: relative;
      display: grid;
      grid-template-columns: 24px minmax(0, 1fr);
      gap: 12px;
      padding-bottom: 8px;
      font-size: 0.9615em;
      color: $ink;

      &:last-child { padding-bottom: 0; }
      // rail joining one step to the next
      &:not(:last-child)::before {
        content: '';
        position: absolute;
        left: 11px;
        top: 26px;
        bottom: -4px;
        width: 2px;
        background: $line;
      }
    }

    code { font-family: $mono; font-weight: 700; white-space: nowrap; }
  }
  &__step-dot {
    position: relative;
    z-index: 1;
    width: 24px;
    height: 24px;
    margin-top: 5px;
    border-radius: 50%;
    display: grid;
    place-items: center;
    border: 1.5px solid $line;
    background: $card;
    font-family: $mono;
    font-size: 0.8462em;
    font-weight: 700;
    color: $ink-2;
  }
  &__step-card {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 14px;
    min-width: 0;
    padding: 8px 12px;
    border: 1px solid $line;
    border-radius: 8px;
    background: $paper;
  }
  &__step-main { display: flex; align-items: center; flex-wrap: wrap; gap: 4px 10px; min-width: 0; }
  &__step-sum { color: $ink-2; }
  &__step-time {
    flex-shrink: 0;
    display: flex;
    align-items: center;
    gap: 8px;

    // how long this step took, relative to the slowest step
    i { display: block; width: 72px; height: 4px; border-radius: 999px; background: $line; overflow: hidden; }
    em { display: block; height: 100%; border-radius: 999px; background: $ink-3; }
  }
  &__step-ms { min-width: 34px; text-align: right; font-family: $mono; font-size: 0.9231em; color: $ink-2; }

  &__steps li.hs__step--fail {
    .hs__step-dot { border-color: $danger; background: $danger; color: #fff; }
    .hs__step-card { border-color: rgba($danger, 0.35); background: $danger-wash; }
    .hs__step-sum { color: $danger; font-weight: 650; }
  }
}

@keyframes hs-spin { to { transform: rotate(360deg); } }
@keyframes hs-open { from { opacity: 0; transform: translateY(-4px); } }

@media (max-width: 900px) {
  .hs__agents { grid-template-columns: 1fr !important; }
  .hs__trace-stats { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}

@media (prefers-reduced-motion: reduce) {
  .hs * { animation: none !important; transition: none !important; }
}

// ---- Readable field labels (Model Id, Job Name, Total Trials, ...) --------
// The label replaces the raw API key on screen; the key stays as a tooltip.
.hs {
  &__key {
    font-family: $sans;
    font-weight: 600;
    color: $ink;
    white-space: nowrap;
    cursor: help;
  }
  // field-name column of the runs table, and the trials table header
  &__table td:first-child &__key { color: $ink-2; }
  &__table th &__key { font-weight: 650; color: $ink-2; }
  // section titles inside an opened row (Dimension Details, Recovery)
  &__trace-title { font-family: $sans; font-weight: 700; color: $ink; }
  &__trace-stat > span &__key { font-weight: 600; color: $ink-2; }
  &__trace-stat { background: $card; }
}
