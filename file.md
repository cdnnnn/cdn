import { Fragment, useEffect, useMemo, useRef, useState } from 'react';
import { Activity, Cpu, Layers, ListChecks, Loader2, RotateCcw, Rows3, Workflow, Wrench } from 'lucide-react';
import { harnessResultsApi } from '../../api/endpoints/harnessResults';
import type { HarborRunsResponse } from '../../api/endpoints/harnessResults';
import { formatDate, isDateField } from '../../utils/formatDate';
import styles from './HarnessScorecard.module.scss';

// ---------------------------------------------------------------------------
// HarnessScorecard — the detail view for a harness evaluation (eval_type
// 'harness'), rendered by History.tsx in place of the per-model results
// table. It shows GET /harbor/runs/{eval_id} exactly as received:
//   1. runs               — every run field, one column per run
//   2. dimension_results  — master-detail: the trials of the selected run
//                           as a list; the selected trial's dimensions,
//                           timing, other fields, dimension_details and
//                           dimension_details.recovery on the right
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

// ---- presentation helpers (layout only; values are never changed) --------
// Runs table: fields grouped into labelled bands. Unknown fields go to Other.
const RUN_GROUPS: { title: string; fields: string[] }[] = [
  { title: 'Run', fields: ['id', 'model_id', 'agent_name', 'job_name'] },
  { title: 'Dataset', fields: ['dataset_source', 'registry_dataset'] },
  { title: 'Trials', fields: ['n_total_trials', 'n_completed_trials', 'n_errored_trials'] },
  { title: 'Scores', fields: ['mean_reward', 'pass_rate'] },
  { title: 'Timing', fields: ['created_at'] },
];
// Dimension Results (master-detail): the three dimensions shown as sections
// for the selected trial, each with its score field and its counters.
const DIMENSIONS: { key: string; title: string; counters: string[] }[] = [
  { key: 'tool_integration_score', title: 'Tool Integration', counters: ['tool_call_count', 'tool_error_count'] },
  {
    key: 'context_management_score',
    title: 'Context Management',
    counters: ['context_truncation_events', 'max_context_tokens'],
  },
  { key: 'orchestration_score', title: 'Orchestration', counters: ['orchestration_steps', 'orchestration_replans'] },
];
// Small icon per dimension card (decoration only).
const DIM_ICONS: Record<string, typeof Wrench> = {
  tool_integration_score: Wrench,
  context_management_score: Layers,
  orchestration_score: Workflow,
};
// Fields shown with a thin bar: score-like values between 0 and 1, drawn at
// exactly that width.
const BAR_FIELDS = new Set(['mean_reward', 'pass_rate', 'reward', 'tool_integration_score', 'context_management_score', 'orchestration_score']);
const unit = (v: unknown): number | null => (typeof v === 'number' && v >= 0 && v <= 1 ? v : null);
const isNum = (v: unknown) => typeof v === 'number';

// One value cell's content: the exact value, a bar for 0–1 scores, and a
// small pill for booleans (true / false as received).
const Val = ({ k, v }: { k: string; v: unknown }) => {
  if (typeof v === 'boolean') {
    return <span className={`${styles.hs__bool} ${v ? styles['hs__bool--on'] : ''}`}>{String(v)}</span>;
  }
  const u = BAR_FIELDS.has(k) ? unit(v) : null;
  return (
    <span className={styles.hs__val} title={tip(k, v)}>
      <span>{show(k, v)}</span>
      {u !== null && (
        <span className={styles['hs__val-bar']}>
          <i style={{ width: `${u * 100}%` }} />
        </span>
      )}
    </span>
  );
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
          <div className={styles['hs__sec-title']}>
            <span className={styles['hs__sec-icon']}>
              <ListChecks size={15} />
            </span>
            <div>
              <h3>Runs</h3>
              <p>Every field of each run, grouped. Hover a label for its API key.</p>
            </div>
          </div>
          <span className={styles.hs__count}>
            {runs.length} run{runs.length === 1 ? '' : 's'}
          </span>
        </div>
        <div className={styles['hs__table-wrap']}>
          <table className={`${styles.hs__table} ${styles['hs__table--runs']}`}>
            <thead>
              <tr>
                <th className={styles['hs__field-col']}>Field</th>
                {runs.map((r, i) => (
                  <th key={i} className={i === Math.min(runIndex, runs.length - 1) ? styles['hs__col--on'] : ''}>
                    <span className={styles.hs__runhead}>
                      <span className={styles['hs__runhead-icon']}>
                        <Cpu size={13} />
                      </span>
                      <span className={styles['hs__runhead-id']}>
                        <b>{runLabel(i)}</b>
                        <small>{raw(r?.agent_name)}</small>
                      </span>
                    </span>
                  </th>
                ))}
              </tr>
            </thead>
            <tbody>
              {[
                ...RUN_GROUPS.map((g) => ({ title: g.title, fields: g.fields.filter((f) => runFields.includes(f)) })),
                { title: 'Other', fields: runFields.filter((f) => !RUN_GROUPS.some((g) => g.fields.includes(f))) },
              ]
                .filter((g) => g.fields.length > 0 || g.title === 'Other')
                .map((g) => (
                  <Fragment key={g.title}>
                    <tr className={styles['hs__band-row']}>
                      <td colSpan={runs.length + 1}>{g.title}</td>
                    </tr>
                    {g.fields.map((f) => (
                      <tr key={f}>
                        <td className={styles['hs__field-col']}>
                          <Key k={f} />
                        </td>
                        {runs.map((r, i) => (
                          <td
                            key={i}
                            className={`${isNum(r?.[f]) ? styles.hs__num : ''} ${
                              i === Math.min(runIndex, runs.length - 1) ? styles['hs__col--on'] : ''
                            }`}
                          >
                            <Val k={f} v={r?.[f]} />
                          </td>
                        ))}
                      </tr>
                    ))}
                    {g.title === 'Other' && (
                      <tr>
                        <td className={styles['hs__field-col']}>
                          <Key k="dimension_results" />
                        </td>
                        {runs.map((r, i) => (
                          <td key={i} className={i === Math.min(runIndex, runs.length - 1) ? styles['hs__col--on'] : ''}>
                            {(r?.dimension_results ?? []).length} item{(r?.dimension_results ?? []).length === 1 ? '' : 's'}
                          </td>
                        ))}
                      </tr>
                    )}
                  </Fragment>
                ))}
            </tbody>
          </table>
        </div>
      </section>

      {/* ---------- 2. dimension_results ---------- */}
      <section className={styles.hs__sec}>
        <div className={styles['hs__sec-head']}>
          <div className={styles['hs__sec-title']}>
            <span className={styles['hs__sec-icon']}>
              <Rows3 size={15} />
            </span>
            <div>
              <h3>Dimension Results</h3>
              <p>One row per trial of the selected run. Pick a trial on the left to see its details.</p>
            </div>
          </div>
          <span className={styles.hs__count}>
            {trials.length} item{trials.length === 1 ? '' : 's'}
          </span>
        </div>

        {runs.length > 1 && (
          <div className={styles.hs__seg} role="tablist" aria-label="Run">
            {runs.map((_, i) => (
              <button
                key={i}
                type="button"
                role="tab"
                aria-selected={runIndex === i}
                className={`${styles['hs__seg-btn']} ${runIndex === i ? styles['hs__seg-btn--on'] : ''}`}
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

        {/* Master-detail: a list of trials on the left (task, trial, reward,
            tool_match), the selected trial on the right with its three
            dimensions as sections, timing, any other fields, then
            dimension_details and its recovery. No table, no horizontal scroll. */}
        {trials.length === 0 ? (
          <div className={styles.hs__state}>dimension_results: [] (no items for this run)</div>
        ) : (
          (() => {
            const si = Math.min(openRow ?? 0, trials.length - 1);
            const d = trials[si];
            const det = d?.dimension_details;
            const detObj = isObj(det) ? det : null;
            const rec = detObj?.recovery;
            const recObj = isObj(rec) ? rec : null;
            const detailFields = detObj ? fieldsOf([detObj], DETAIL_FIELDS, ['recovery']) : [];
            const recoveryFields = recObj ? fieldsOf([recObj], RECOVERY_FIELDS, []) : [];
            const shown = new Set(['task_name', 'trial_name', 'reward', 'tool_match', 'started_at', 'finished_at', ...DIMENSIONS.flatMap((x) => [x.key, ...x.counters])]);
            const otherFields = trialFields.filter((f) => !shown.has(f));
            const tile = (f: string, v: unknown) => (
              <div key={f} className={styles['hs__md-tile']}>
                <Key k={f} />
                <b>
                  <Val k={f} v={v} />
                </b>
              </div>
            );
            return (
              <div className={styles.hs__md}>
                {/* left: trials */}
                <nav className={styles['hs__md-list']} aria-label="Trials">
                  {trials.map((t, i) => {
                    const on = i === si;
                    const tm = t?.tool_match;
                    return (
                      <button
                        key={i}
                        type="button"
                        aria-current={on}
                        className={`${styles['hs__md-item']} ${on ? styles['hs__md-item--on'] : ''}`}
                        onClick={() => setOpenRow(i)}
                      >
                        <span className={styles['hs__md-item-main']}>
                          <b title="task_name">{raw(t?.task_name)}</b>
                          <small title="trial_name">{raw(t?.trial_name)}</small>
                        </span>
                        <span className={styles['hs__md-item-side']}>
                          <span className={styles['hs__md-item-reward']} title="reward">
                            {raw(t?.reward)}
                          </span>
                          {typeof tm === 'boolean' && (
                            <span
                              className={`${styles['hs__md-dot']} ${tm ? styles['hs__md-dot--on'] : ''}`}
                              title={`tool_match: ${String(tm)}`}
                            />
                          )}
                        </span>
                      </button>
                    );
                  })}
                </nav>

                {/* right: selected trial */}
                <article className={styles['hs__md-panel']}>
                  <header className={styles['hs__md-head']}>
                    <div style={{ minWidth: 0 }}>
                      <p className={styles['hs__md-eyebrow']}>
                        Trial {si + 1} of {trials.length}
                      </p>
                      <h4 className={styles['hs__md-title']} title="task_name">
                        {raw(d?.task_name)}
                      </h4>
                      <p className={styles['hs__md-sub']} title="trial_name">
                        {raw(d?.trial_name)}
                      </p>
                    </div>
                    <div className={styles['hs__md-reward']}>
                      <Key k="reward" />
                      <b>{raw(d?.reward)}</b>
                      {unit(d?.reward) !== null && (
                        <span className={styles['hs__val-bar']}>
                          <i style={{ width: `${(unit(d?.reward) as number) * 100}%` }} />
                        </span>
                      )}
                    </div>
                  </header>

                  <div className={styles['hs__md-tiles']}>
                    {['tool_match', 'started_at', 'finished_at'].map((f) => tile(f, d?.[f]))}
                  </div>

                  <div className={styles['hs__md-dims']}>
                    {DIMENSIONS.map((x) => (
                      <section key={x.key} className={styles['hs__md-dim']}>
                        <div className={styles['hs__md-dim-head']}>
                          <span className={styles['hs__md-icon']} aria-hidden>
                            {(() => {
                              const Icon = DIM_ICONS[x.key] ?? Activity;
                              return <Icon size={15} strokeWidth={2} />;
                            })()}
                          </span>
                          <p className={styles['hs__md-dim-title']} title={x.key}>
                            {x.title}
                          </p>
                        </div>
                        <b className={styles['hs__md-dim-score']} title={x.key}>
                          {raw(d?.[x.key])}
                        </b>
                        {unit(d?.[x.key]) !== null && (
                          <span className={styles['hs__md-bar']}>
                            <i style={{ width: `${(unit(d?.[x.key]) as number) * 100}%` }} />
                          </span>
                        )}
                        <dl className={styles['hs__md-dim-list']}>
                          {x.counters.map((c) => (
                            <div key={c}>
                              <dt>
                                <Key k={c} />
                              </dt>
                              <dd>
                                <Val k={c} v={d?.[c]} />
                              </dd>
                            </div>
                          ))}
                        </dl>
                      </section>
                    ))}
                  </div>

                  {otherFields.length > 0 && (
                    <div className={styles['hs__md-block']}>
                      <p className={styles['hs__md-block-title']}>Other</p>
                      <div className={styles['hs__md-tiles']}>{otherFields.map((f) => tile(f, d?.[f]))}</div>
                    </div>
                  )}
                  <div className={styles['hs__md-block']}>
                    <p className={styles['hs__md-block-title']} title="dimension_details">
                      <Activity size={13} strokeWidth={2.2} aria-hidden />
                      Dimension Details{detObj ? '' : `: ${raw(det)}`}
                    </p>
                    {detObj && <div className={styles['hs__md-tiles']}>{detailFields.map((f) => tile(f, detObj?.[f]))}</div>}
                  </div>
                  {detObj && (
                    <div className={styles['hs__md-block']}>
                      <p className={styles['hs__md-block-title']} title="dimension_details.recovery">
                        <RotateCcw size={13} strokeWidth={2.2} aria-hidden />
                        Recovery{recObj ? '' : `: ${raw(rec)}`}
                      </p>
                      {recObj && <div className={styles['hs__md-tiles']}>{recoveryFields.map((f) => tile(f, recObj?.[f]))}</div>}
                    </div>
                  )}
                </article>
              </div>
            );
          })()
        )}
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

// ---- Runs / Dimension Results presentation (neutral, one accent) ----------
.hs {
  // section header: icon tile + title + one-line hint, count on the right
  &__sec-head { align-items: center; }
  &__sec-title { display: flex; align-items: center; gap: 12px; min-width: 0; }
  &__sec-title p { margin-top: 2px; font-size: 0.9231em; color: $ink-2; }
  &__sec-icon {
    flex-shrink: 0;
    width: 34px;
    height: 34px;
    display: grid;
    place-items: center;
    border: 1px solid $line;
    border-radius: 10px;
    background: $card;
    color: $signal;
    box-shadow: 0 1px 2px rgba($ink, 0.05);
  }
  &__count {
    padding: 3px 10px;
    border: 1px solid $line;
    border-radius: 999px;
    background: $paper;
    font-family: $mono;
    font-size: 0.8462em !important;
    color: $ink-2;
  }

  // tables: softer frame and header
  &__table-wrap { border-radius: 14px; box-shadow: 0 1px 2px rgba($ink, 0.04), 0 10px 24px -22px rgba($ink, 0.4); background: $card; }
  &__table th { background: $card; }
  &__table thead tr:last-child th { border-bottom: 1px solid $line; }

  // runs table: run header cards, grouped bands, selected run column
  &__table--runs { table-layout: auto; }
  &__field-col { width: 220px; }
  &__table--runs td.hs__field-col { background: $paper; border-right: 1px solid $line-2; }
  &__runhead { display: inline-flex; align-items: center; gap: 9px; }
  &__runhead-icon {
    width: 26px;
    height: 26px;
    display: grid;
    place-items: center;
    border: 1px solid $line;
    border-radius: 8px;
    background: $paper;
    color: $ink-2;
  }
  &__runhead-id { display: flex; flex-direction: column; text-align: left; }
  &__runhead-id b { font-family: $display; font-size: 1.0769em; font-weight: 700; color: $ink; }
  &__runhead-id small { font-size: 0.8462em; font-weight: 500; color: $ink-3; }
  th.hs__col--on .hs__runhead-icon { border-color: rgba($signal, 0.35); background: $wash; color: $signal; }
  th.hs__col--on { box-shadow: inset 0 -2px 0 $signal; }
  td.hs__col--on { background: rgba($signal, 0.025); }
  &__band-row td {
    padding: 7px 14px !important;
    background: $paper;
    border-bottom: 1px solid $line-2;
    font-size: 0.7692em;
    font-weight: 700;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: $ink-3;
  }

  // value cell: exact value, optional 0–1 bar underneath
  &__val { display: inline-flex; flex-direction: column; gap: 5px; min-width: 64px; }
  &__val-bar {
    display: block;
    width: 100%;
    min-width: 64px;
    height: 3px;
    border-radius: 999px;
    background: $line-2;
    overflow: hidden;
    i { display: block; height: 100%; border-radius: inherit; background: $signal; }
  }
  td.hs__num { font-family: $mono; font-size: 0.9615em; }
  &__bool {
    display: inline-block;
    padding: 1px 9px;
    border: 1px solid $line;
    border-radius: 999px;
    font-family: $mono;
    font-size: 0.8846em;
    color: $ink-2;
    background: $card;
    &--on { border-color: rgba($signal, 0.35); color: $signal; }
  }

  // run switcher (segmented)
  &__seg { display: inline-flex; flex-wrap: wrap; gap: 3px; align-self: flex-start; padding: 3px; border-radius: 10px; background: $line-2; }
  &__seg-btn {
    padding: 6px 14px;
    border: 0;
    border-radius: 8px;
    background: transparent;
    font: inherit;
    font-weight: 650;
    color: $ink-2;
    cursor: pointer;
    &:hover { color: $ink; }
    &--on { background: $card; color: $ink; box-shadow: 0 1px 3px rgba($ink, 0.12); }
  }

  // Dimension Results: master-detail (trial list + selected trial panel)
  &__md {
    display: grid;
    grid-template-columns: minmax(220px, 300px) minmax(0, 1fr);
    gap: 16px;
    align-items: start;
  }
  &__md-list {
    position: sticky;
    top: 12px;
    display: flex;
    flex-direction: column;
    gap: 4px;
    max-height: 620px;
    overflow-y: auto;
    padding: 6px;
    border: 1px solid $line;
    border-radius: 14px;
    background: $paper;
  }
  &__md-item {
    display: flex;
    align-items: center;
    gap: 10px;
    width: 100%;
    padding: 9px 10px 9px 12px;
    border: 1px solid transparent;
    border-radius: 10px;
    background: transparent;
    font: inherit;
    text-align: left;
    cursor: pointer;
    transition: background 0.12s ease, border-color 0.12s ease;
    &:hover { background: $card; border-color: $line-2; }
    &--on, &--on:hover { background: $card; border-color: $line; box-shadow: inset 3px 0 0 $signal, 0 1px 2px rgba($ink, 0.06); }
  }
  &__md-item-main { flex: 1; min-width: 0; display: flex; flex-direction: column; gap: 1px; }
  &__md-item-main b { font-family: $display; font-weight: 650; color: $ink; line-height: 1.4; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  &__md-item-main small { font-family: $mono; font-size: 0.8077em; color: $ink-3; line-height: 1.5; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  &__md-item--on &__md-item-main b { color: $signal; }
  &__md-item-side { flex-shrink: 0; display: inline-flex; align-items: center; gap: 8px; }
  &__md-item-reward { font-family: $mono; font-size: 0.9231em; font-weight: 700; color: $ink; }
  &__md-dot { width: 7px; height: 7px; border-radius: 50%; background: $ink-3; &--on { background: $signal; } }

  // Detail panel: one type scale and one card style throughout.
  //   section label  0.7692em / 700 / uppercase / ink-3
  //   field label    0.8462em / 500 / ink-2
  //   value          0.9615em / 650 / ink (tabular figures)
  //   big figure     1.6154em / 750 / ink (reward, dimension scores)
  // Cards (dimensions, timing, details, recovery) share border, radius,
  // padding and a 3-column grid, so their edges line up.
  &__md-panel {
    min-width: 0;
    display: flex;
    flex-direction: column;
    gap: 18px;
    padding: 20px 22px;
    border: 1px solid $line;
    border-radius: 14px;
    background: $card;
    box-shadow: 0 1px 2px rgba($ink, 0.04), 0 10px 24px -22px rgba($ink, 0.4);
    .hs__key { font-family: $sans; font-size: 0.8462em; font-weight: 500; line-height: 1.35; color: $ink-2; white-space: normal; }
  }
  &__md-head { display: flex; align-items: flex-end; justify-content: space-between; gap: 16px; padding-bottom: 16px; border-bottom: 1px solid $line-2; }
  &__md-eyebrow,
  &__md-dim-title,
  &__md-block-title { margin: 0; font-family: $sans; font-size: 0.7692em; font-weight: 700; line-height: 1.3; letter-spacing: 0.08em; text-transform: uppercase; color: $ink-3; }
  &__md-title { margin: 4px 0 0; font-family: $display; font-size: 1.3846em; font-weight: 750; line-height: 1.25; letter-spacing: -0.01em; color: $ink; overflow-wrap: anywhere; }
  &__md-sub { margin-top: 3px; font-family: $mono; font-size: 0.8462em; line-height: 1.4; color: $ink-2; overflow-wrap: anywhere; }
  &__md-reward {
    flex-shrink: 0;
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    gap: 6px;
    min-width: 120px;
    b { font-family: $display; font-size: 1.6154em; font-weight: 750; line-height: 1; color: $ink; font-variant-numeric: tabular-nums; }
    .hs__val-bar { width: 120px; }
  }

  // shared 3-column grid for every group of cards
  &__md-dims,
  &__md-tiles { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 12px; }
  &__md-block { display: flex; flex-direction: column; gap: 10px; }

  // shared card
  &__md-dim,
  &__md-tile {
    min-width: 0;
    display: flex;
    flex-direction: column;
    padding: 14px 16px;
    border: 1px solid $line;
    border-radius: 12px;
    background: $card;
  }
  &__md-dim { gap: 10px; }
  &__md-tile {
    gap: 6px;
    min-height: 72px;
    .hs__val { min-width: 0; }
    b { font-family: $sans; font-size: 0.9615em; font-weight: 650; line-height: 1.3; color: $ink; font-variant-numeric: tabular-nums; overflow-wrap: anywhere; }
  }
  &__md-dim-score { font-family: $display; font-size: 1.6154em; font-weight: 750; line-height: 1; color: $ink; font-variant-numeric: tabular-nums; }
  &__md-bar {
    display: block;
    height: 4px;
    border-radius: 999px;
    background: $line-2;
    overflow: hidden;
    i { display: block; height: 100%; border-radius: inherit; background: $signal; }
  }
  &__md-dim-list {
    margin: auto 0 0;
    padding-top: 10px;
    border-top: 1px solid $line-2;
    display: flex;
    flex-direction: column;
    gap: 8px;
    > div { display: flex; align-items: center; justify-content: space-between; gap: 12px; min-height: 20px; }
    dt { min-width: 0; }
    dd { margin: 0; flex-shrink: 0; font-family: $sans; font-size: 0.9615em; font-weight: 650; color: $ink; font-variant-numeric: tabular-nums;
      .hs__val { min-width: 0; align-items: flex-end; text-align: right; }
    }
  }

  @media (max-width: 900px) {
    &__md { grid-template-columns: 1fr; }
    &__md-list { position: static; max-height: 260px; }
  }
  @media (max-width: 1100px) {
    &__md-dims, &__md-tiles { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  }
  @media (max-width: 640px) {
    &__md-dims, &__md-tiles { grid-template-columns: 1fr; }
  }
}
// ---- Dimension Results polish (depth, icons, reward hero, hover) --------
.hs {
  // panel: soft depth, a faint accent wash behind the header
  &__md-panel {
    padding: 0 0 22px;
    gap: 20px;
    overflow: hidden;
    box-shadow: 0 1px 2px rgba($ink, 0.04), 0 18px 40px -28px rgba($ink, 0.35);
    > *:not(.hs__md-head) { margin-left: 22px; margin-right: 22px; }
  }
  &__md-head {
    align-items: center;
    padding: 22px 22px 20px;
    border-bottom: 1px solid $line;
    background:
      radial-gradient(120% 140% at 100% 0%, rgba($signal, 0.07) 0%, rgba($signal, 0) 55%),
      linear-gradient(180deg, $paper 0%, $card 100%);
  }
  &__md-eyebrow { display: inline-flex; align-items: center; gap: 6px; }
  &__md-eyebrow::before { content: ''; width: 6px; height: 6px; border-radius: 50%; background: $signal; }

  // reward hero: a small raised card
  &__md-reward {
    align-items: stretch;
    gap: 8px;
    min-width: 168px;
    padding: 12px 16px 14px;
    border: 1px solid $line;
    border-radius: 12px;
    background: $card;
    box-shadow: 0 1px 2px rgba($ink, 0.05), 0 8px 18px -14px rgba($signal, 0.45);
    .hs__key { font-size: 0.7692em; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase; color: $ink-3; }
    b { font-size: 2em; letter-spacing: -0.02em; }
    .hs__val-bar { width: 100%; height: 5px; }
  }

  // cards: lift slightly on hover
  &__md-dim,
  &__md-tile {
    box-shadow: 0 1px 2px rgba($ink, 0.03);
    transition: border-color 0.15s ease, box-shadow 0.15s ease, transform 0.15s ease;
    &:hover {
      border-color: rgba($signal, 0.28);
      box-shadow: 0 1px 2px rgba($ink, 0.04), 0 10px 22px -16px rgba($ink, 0.35);
      transform: translateY(-1px);
    }
  }
  &__md-tile { background: linear-gradient(180deg, $card 0%, $paper 100%); }

  // dimension card head: icon tile + title
  &__md-dim { gap: 12px; padding: 16px 18px; }
  &__md-dim-head { display: flex; align-items: center; gap: 10px; }
  &__md-icon {
    flex-shrink: 0;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 30px;
    height: 30px;
    border-radius: 9px;
    background: $wash;
    color: $signal;
    box-shadow: inset 0 0 0 1px rgba($signal, 0.12);
  }
  &__md-dim-score { font-size: 1.8462em; letter-spacing: -0.02em; }
  &__md-bar { height: 5px; }
  &__md-dim-list > div {
    margin: 0 -8px;
    padding: 3px 8px;
    border-radius: 6px;
    transition: background 0.12s ease;
    &:hover { background: $paper; }
  }

  // block titles with a small icon and a hairline rule
  &__md-block-title {
    display: flex;
    align-items: center;
    gap: 7px;
    svg { color: $signal; }
    &::after { content: ''; flex: 1; height: 1px; background: $line-2; margin-left: 4px; }
  }

  // trial list: a little more air and a softer selected state
  &__md-list { padding: 8px; gap: 6px; box-shadow: inset 0 1px 2px rgba($ink, 0.03); }
  &__md-item { padding: 10px 12px 10px 14px; }
  &__md-item--on, &__md-item--on:hover { box-shadow: inset 3px 0 0 $signal, 0 6px 16px -12px rgba($ink, 0.45); }
  &__md-item-reward { padding: 2px 7px; border-radius: 6px; background: $line-2; }
  &__md-item--on &__md-item-reward { background: $wash; color: $signal; }

  @media (prefers-reduced-motion: reduce) {
    &__md-dim, &__md-tile { transition: none; &:hover { transform: none; } }
  }
}
// runs table: values read left to right next to their labels
.hs__table--runs td.hs__num { text-align: left; }
