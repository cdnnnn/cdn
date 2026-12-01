import { Fragment, useEffect, useMemo, useState } from 'react';
import {
  Award,
  Check,
  CheckCircle2,
  ChevronDown,
  ChevronRight,
  Clock,
  Footprints,
  Layers,
  Loader2,
  Repeat,
  Wrench,
  X,
  XCircle,
} from 'lucide-react';
import { harnessResultsApi } from '../../api/endpoints/harnessResults';
import type { HarborDimensionResult, HarborRun, HarborRunsResponse } from '../../api/endpoints/harnessResults';
import styles from './HarnessScorecard.module.scss';

// ---------------------------------------------------------------------------
// HarnessScorecard — the detail view for a harness evaluation (eval_type
// 'harness'), rendered by History.tsx in place of the per-model results
// table. Data: GET /harbor/runs/{eval_id} -> { runs: [...] }, one run per
// model, each with its trials in `dimension_results`. Three parts:
//   1. Run scorecard   — one card per run (model): pass rate as the headline,
//                        then mean reward and the dimension scores side by side
//   2. By task         — reward per task for every run
//   3. Trials          — every trial, expandable to its dimension details
//
// Self-contained on purpose: it fetches its own data through
// harnessResultsApi into local state, so the evaluations slice and the
// existing results flow stay untouched. Every field is read null-safely.
// ---------------------------------------------------------------------------

const isNum = (n: unknown): n is number => typeof n === 'number' && Number.isFinite(n);
const safeNum = (n: number | null | undefined) => (isNum(n) ? n : 0);
// Rates/scores may arrive as 0–1 or 0–100; show both as a percentage.
const asRatio = (n: number | null | undefined) => (isNum(n) ? (n > 1 ? n / 100 : n) : 0);
const pct = (n: number | null | undefined) => `${Math.round(asRatio(n) * 100)}%`;
const pctOrDash = (n: number | null | undefined) => (isNum(n) ? pct(n) : '—');
const dec = (n: number | null | undefined, digits = 2) => (isNum(n) ? n.toFixed(digits) : '—');
const int = (n: number | null | undefined) => (isNum(n) ? Math.round(n).toLocaleString() : '—');
const tier = (n: number | null | undefined) => (asRatio(n) >= 0.8 ? 'high' : asRatio(n) >= 0.6 ? 'mid' : 'low');
const avg = (values: (number | null | undefined)[]) => {
  const nums = (values ?? []).filter(isNum);
  return nums.length > 0 ? nums.reduce((a, b) => a + b, 0) / nums.length : null;
};
const toTime = (s?: string | null) => {
  const t = s ? Date.parse(s) : NaN;
  return Number.isNaN(t) ? null : t;
};
const durationSec = (d?: HarborDimensionResult | null) => {
  const a = toTime(d?.started_at);
  const b = toTime(d?.finished_at);
  return a !== null && b !== null && b >= a ? (b - a) / 1000 : null;
};
const fmtSec = (n: number | null | undefined) =>
  isNum(n) ? (n >= 60 ? `${Math.floor(n / 60)}m ${Math.round(n % 60)}s` : `${n.toFixed(1)}s`) : '—';
const fmtDate = (s?: string | null) => {
  const t = toTime(s);
  return t === null ? '—' : new Date(t).toLocaleString();
};

// A trial counts as passed when it earned the full reward; anything above 0
// but below 1 is partial.
type Verdict = 'pass' | 'partial' | 'fail';
const verdictOf = (d?: HarborDimensionResult | null): Verdict => {
  const r = d?.reward;
  if (!isNum(r)) return 'fail';
  return r >= 1 ? 'pass' : r > 0 ? 'partial' : 'fail';
};
const VERDICT_LABEL: Record<Verdict, string> = { pass: 'Passed', partial: 'Partial', fail: 'Failed' };

// Per-run roll-up of its trials (the run's own summary fields win where given).
interface RunSummary {
  id: string;
  title: string;
  agent: string;
  run: HarborRun;
  trials: HarborDimensionResult[];
  passRate: number | null;
  meanReward: number | null;
  toolIntegration: number | null;
  contextManagement: number | null;
  orchestration: number | null;
  toolMatchRate: number | null;
  toolCalls: number | null;
  toolErrors: number | null;
  steps: number | null;
  replans: number | null;
  truncations: number | null;
  time: number | null;
}

function summarizeRun(run: HarborRun, title: string): RunSummary {
  const trials = (run?.dimension_results ?? []).filter(Boolean);
  const matchKnown = trials.filter((d) => typeof d?.tool_match === 'boolean');
  const passedTrials = trials.filter((d) => verdictOf(d) === 'pass').length;
  return {
    id: run?.id ?? '',
    title,
    agent: run?.agent_name || '—',
    run,
    trials,
    passRate: isNum(run?.pass_rate) ? asRatio(run?.pass_rate) : trials.length > 0 ? passedTrials / trials.length : null,
    meanReward: isNum(run?.mean_reward) ? run.mean_reward : avg(trials.map((d) => d?.reward)),
    toolIntegration: avg(trials.map((d) => d?.tool_integration_score)),
    contextManagement: avg(trials.map((d) => d?.context_management_score)),
    orchestration: avg(trials.map((d) => d?.orchestration_score)),
    toolMatchRate: matchKnown.length > 0 ? matchKnown.filter((d) => d?.tool_match).length / matchKnown.length : null,
    toolCalls: avg(trials.map((d) => d?.tool_call_count)),
    toolErrors: avg(trials.map((d) => d?.tool_error_count)),
    steps: avg(trials.map((d) => d?.orchestration_steps)),
    replans: avg(trials.map((d) => d?.orchestration_replans)),
    truncations: avg(trials.map((d) => d?.context_truncation_events)),
    time: avg(trials.map((d) => durationSec(d))),
  };
}

interface Props {
  evaluationId: string;
  // History's own id -> display-name lookup, so model names match the rest
  // of the page.
  modelName: (id: string) => string;
}

export default function HarnessScorecard({ evaluationId, modelName }: Props) {
  const [data, setData] = useState<HarborRunsResponse | null>(null);
  const [error, setError] = useState<string | null>(null);
  const [loading, setLoading] = useState(true);
  const [trialFilter, setTrialFilter] = useState<'all' | 'failed'>('all');
  const [trialRun, setTrialRun] = useState<string>('all');
  const [openTrialKey, setOpenTrialKey] = useState<string | null>(null);

  useEffect(() => {
    let cancelled = false;
    setLoading(true);
    setError(null);
    setData(null);
    setOpenTrialKey(null);
    setTrialRun('all');
    harnessResultsApi
      .get(evaluationId)
      .then((res) => {
        if (!cancelled) setData(res);
      })
      .catch((err) => {
        if (cancelled) return;
        setError(
          (err as { response?: { data?: { detail?: string } } })?.response?.data?.detail ||
            (err as Error)?.message ||
            'Failed to load the scorecard.'
        );
      })
      .finally(() => {
        if (!cancelled) setLoading(false);
      });
    return () => {
      cancelled = true;
    };
  }, [evaluationId]);

  const runs: RunSummary[] = useMemo(() => {
    const list = (data?.runs ?? []).filter(Boolean);
    return list.map((r) => {
      const base = r?.model_id ? modelName(r.model_id) : r?.job_name || r?.id || 'Run';
      // Two runs of the same model: add the agent so the cards stay distinct.
      const dup = list.filter((x) => x?.model_id === r?.model_id).length > 1;
      return summarizeRun(r, dup && r?.agent_name ? `${base} · ${r.agent_name}` : base);
    });
  }, [data, modelName]);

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
    return <div className={styles.hs__state}>This evaluation has no runs yet.</div>;
  }

  const bestPass = Math.max(0, ...runs.map((r) => safeNum(r?.passRate)));
  const totalTrials = runs.reduce((n, r) => n + safeNum(r?.run?.n_total_trials || r?.trials?.length), 0);
  const first = runs[0]?.run;
  const datasetLabel = [first?.dataset_source, first?.registry_dataset].filter(Boolean).join(' · ') || '—';

  // Comparison rows: formatted value per run, and which direction is better
  // (so the best cell can be marked when there are several runs).
  const metricRows: {
    label: string;
    hint?: string;
    value: (r: RunSummary) => number | null;
    format: (n: number | null) => string;
    better: 'high' | 'low';
  }[] = [
    { label: 'Mean reward', value: (r) => r?.meanReward ?? null, format: (n) => dec(n), better: 'high' },
    { label: 'Tool integration', hint: 'Average score per trial', value: (r) => r?.toolIntegration ?? null, format: pctOrDash, better: 'high' },
    { label: 'Context management', hint: 'Average score per trial', value: (r) => r?.contextManagement ?? null, format: pctOrDash, better: 'high' },
    { label: 'Orchestration', hint: 'Average score per trial', value: (r) => r?.orchestration ?? null, format: pctOrDash, better: 'high' },
    { label: 'Tool match', hint: 'Trials that called the expected tool', value: (r) => r?.toolMatchRate ?? null, format: pctOrDash, better: 'high' },
    { label: 'Tool calls', hint: 'Per trial', value: (r) => r?.toolCalls ?? null, format: (n) => dec(n, 1), better: 'low' },
    { label: 'Tool errors', hint: 'Per trial', value: (r) => r?.toolErrors ?? null, format: (n) => dec(n, 1), better: 'low' },
    { label: 'Orchestration steps', hint: 'Per trial', value: (r) => r?.steps ?? null, format: (n) => dec(n, 1), better: 'low' },
    { label: 'Replans', hint: 'Per trial', value: (r) => r?.replans ?? null, format: (n) => dec(n, 1), better: 'low' },
    { label: 'Context truncations', hint: 'Per trial', value: (r) => r?.truncations ?? null, format: (n) => dec(n, 1), better: 'low' },
    { label: 'Time per trial', value: (r) => r?.time ?? null, format: fmtSec, better: 'low' },
  ];
  const isBest = (row: (typeof metricRows)[number], r: RunSummary) => {
    if (runs.length < 2) return false;
    const own = row.value(r);
    if (own == null) return false;
    const all = runs.map((x) => row.value(x)).filter((v): v is number => v != null);
    return row.better === 'high' ? own >= Math.max(...all) : own <= Math.min(...all);
  };

  // By task: every task name seen in any run, with each run's reward on it.
  const taskNames = Array.from(
    new Set(runs.flatMap((r) => (r?.trials ?? []).map((d) => d?.task_name || d?.trial_name || '—')))
  );
  const taskReward = (r: RunSummary, task: string) =>
    avg((r?.trials ?? []).filter((d) => (d?.task_name || d?.trial_name || '—') === task).map((d) => d?.reward));

  const visibleTrials = runs
    .filter((r) => trialRun === 'all' || r?.id === trialRun)
    .flatMap((r) =>
      (r?.trials ?? []).map((d, i) => ({ key: `${r?.id}-${d?.trial_name || i}-${i}`, run: r, d }))
    )
    .filter(({ d }) => trialFilter === 'all' || verdictOf(d) !== 'pass');

  return (
    <div className={styles.hs}>
      {/* ---------- 1. Run scorecard ---------- */}
      <section className={styles.hs__sec}>
        <div className={styles['hs__sec-head']}>
          <h3>Run scorecard</h3>
          <span>
            {runs.length} run{runs.length === 1 ? '' : 's'} on {datasetLabel}, {totalTrials.toLocaleString()} trial
            {totalTrials === 1 ? '' : 's'}
          </span>
        </div>

        <div
          className={styles.hs__agents}
          style={{ gridTemplateColumns: `repeat(${Math.max(1, Math.min(runs.length, 4))}, minmax(0, 1fr))` }}
        >
          {runs.map((r) => {
            const best = runs.length > 1 && bestPass > 0 && isNum(r?.passRate) && r.passRate === bestPass;
            const run = r?.run;
            return (
              <div key={r?.id} className={`${styles.hs__agent} ${best ? styles['hs__agent--best'] : ''}`}>
                <div className={styles['hs__agent-top']}>
                  <span className={styles['hs__agent-name']}>{r?.title}</span>
                  {best && (
                    <span className={styles.hs__badge}>
                      <Award size={11} /> Best pass rate
                    </span>
                  )}
                </div>
                <div className={styles['hs__agent-rate']}>{pctOrDash(r?.passRate)}</div>
                <div className={styles['hs__agent-label']}>
                  Pass rate · {int(run?.n_completed_trials)} of {int(run?.n_total_trials)} trials completed
                  {safeNum(run?.n_errored_trials) > 0 ? `, ${int(run?.n_errored_trials)} errored` : ''}
                </div>
                <div className={styles.hs__bar}>
                  <div className={styles['hs__bar-fill']} style={{ width: pct(r?.passRate) }} />
                </div>
                <div className={styles['hs__agent-label']}>
                  Agent {r?.agent} · mean reward {dec(r?.meanReward)}
                  {run?.job_name ? ` · job ${run.job_name}` : ''} · {fmtDate(run?.created_at)}
                </div>
              </div>
            );
          })}
        </div>

        <div className={styles['hs__table-wrap']}>
          <table className={styles.hs__table}>
            <thead>
              <tr>
                <th>Metric</th>
                {runs.map((r) => (
                  <th key={r?.id} className={styles.hs__num}>
                    {r?.title}
                  </th>
                ))}
              </tr>
            </thead>
            <tbody>
              {metricRows.map((row) => (
                <tr key={row.label}>
                  <td>
                    <b>{row.label}</b>
                    {row.hint && <small>{row.hint}</small>}
                  </td>
                  {runs.map((r) => {
                    const v = row.value(r);
                    return (
                      <td key={r?.id} className={`${styles.hs__num} ${isBest(row, r) ? styles['hs__num--best'] : ''}`}>
                        {v == null ? '—' : row.format(v)}
                      </td>
                    );
                  })}
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      </section>

      {/* ---------- 2. Reward by task ---------- */}
      {taskNames.length > 0 && (
        <section className={styles.hs__sec}>
          <div className={styles['hs__sec-head']}>
            <h3>Reward by task</h3>
            <span>Average reward over each task's trials, per run</span>
          </div>
          <div className={styles['hs__table-wrap']}>
            <table className={styles.hs__table}>
              <thead>
                <tr>
                  <th>Task</th>
                  {runs.map((r) => (
                    <th key={r?.id} className={styles.hs__num}>
                      {r?.title}
                    </th>
                  ))}
                </tr>
              </thead>
              <tbody>
                {taskNames.map((task) => (
                  <tr key={task}>
                    <td>
                      <b>{task}</b>
                    </td>
                    {runs.map((r) => {
                      const v = taskReward(r, task);
                      return (
                        <td key={r?.id} className={styles.hs__num}>
                          {v == null ? (
                            '—'
                          ) : (
                            <span className={`${styles.hs__rate} ${styles[`hs__rate--${tier(v)}`]}`}>{dec(v)}</span>
                          )}
                        </td>
                      );
                    })}
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
          <p className={styles.hs__legend}>
            <span className={`${styles.hs__rate} ${styles['hs__rate--high']}`}>0.80+</span>
            <span className={`${styles.hs__rate} ${styles['hs__rate--mid']}`}>0.60–0.79</span>
            <span className={`${styles.hs__rate} ${styles['hs__rate--low']}`}>Below 0.60</span>
          </p>
        </section>
      )}

      {/* ---------- 3. Trials ---------- */}
      <section className={styles.hs__sec}>
        <div className={styles['hs__sec-head']}>
          <h3>Trials</h3>
          <span>Every task attempt. Open one to see its dimension details.</span>
        </div>

        <div className={styles.hs__filters}>
          {(['all', 'failed'] as const).map((f) => (
            <button
              key={f}
              type="button"
              className={`${styles.hs__chip} ${trialFilter === f ? styles['hs__chip--on'] : ''}`}
              onClick={() => setTrialFilter(f)}
            >
              {f === 'all' ? 'All trials' : 'Not passed'}
            </button>
          ))}
          {runs.length > 1 && (
            <>
              <span className={styles['hs__filters-sep']} />
              <button
                type="button"
                className={`${styles.hs__chip} ${trialRun === 'all' ? styles['hs__chip--on'] : ''}`}
                onClick={() => setTrialRun('all')}
              >
                All runs
              </button>
              {runs.map((r) => (
                <button
                  key={r?.id}
                  type="button"
                  className={`${styles.hs__chip} ${trialRun === r?.id ? styles['hs__chip--on'] : ''}`}
                  onClick={() => setTrialRun(r?.id ?? 'all')}
                >
                  {r?.title}
                </button>
              ))}
            </>
          )}
        </div>

        <div className={styles['hs__table-wrap']}>
          <table className={`${styles.hs__table} ${styles['hs__table--rows']}`}>
            <thead>
              <tr>
                <th />
                <th>Task</th>
                <th>Run</th>
                <th>Result</th>
                <th className={styles.hs__num}>Reward</th>
                <th className={styles.hs__num}>Tool calls</th>
                <th className={styles.hs__num}>Time</th>
              </tr>
            </thead>
            <tbody>
              {visibleTrials.map(({ key, run, d }) => {
                const open = openTrialKey === key;
                const verdict = verdictOf(d);
                const det = d?.dimension_details;
                const rec = det?.recovery;
                const secs = durationSec(d);
                const toggle = () => setOpenTrialKey(open ? null : key);
                return (
                  <Fragment key={key}>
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
                      <td>
                        <b>{d?.task_name || '—'}</b>
                        <small>{d?.trial_name || ''}</small>
                      </td>
                      <td>
                        {run?.title ?? '—'}
                        <small>{run?.agent ?? ''}</small>
                      </td>
                      <td>
                        <span
                          className={`${styles.hs__result} ${
                            verdict === 'pass' ? styles['hs__result--pass'] : styles['hs__result--fail']
                          }`}
                        >
                          {verdict === 'pass' ? <CheckCircle2 size={12} /> : <XCircle size={12} />}
                          {VERDICT_LABEL[verdict]}
                        </span>
                      </td>
                      <td className={styles.hs__num}>{dec(d?.reward)}</td>
                      <td className={styles.hs__num}>
                        {int(d?.tool_call_count)}
                        {safeNum(d?.tool_error_count) > 0 && <small>{int(d?.tool_error_count)} errors</small>}
                      </td>
                      <td className={styles.hs__num}>{fmtSec(secs)}</td>
                    </tr>
                    {open && (
                      <tr className={styles['hs__row--trace']}>
                        <td colSpan={7}>
                          <div className={styles.hs__trace}>
                            {/* verdict: what happened, in one sentence */}
                            <div
                              className={`${styles['hs__trace-verdict']} ${
                                verdict === 'pass' ? '' : styles['hs__trace-verdict--fail']
                              }`}
                            >
                              <span className={styles['hs__trace-verdict-icon']}>
                                {verdict === 'pass' ? <Check size={15} strokeWidth={3} /> : <X size={15} strokeWidth={3} />}
                              </span>
                              <div>
                                <b>
                                  {VERDICT_LABEL[verdict]} · reward {dec(d?.reward)}
                                </b>
                                <p>
                                  {d?.tool_match === true
                                    ? 'The agent called the expected tool.'
                                    : d?.tool_match === false
                                      ? 'The agent did not call the expected tool.'
                                      : 'No tool match result for this trial.'}{' '}
                                  Started {fmtDate(d?.started_at)}, finished {fmtDate(d?.finished_at)}.
                                </p>
                              </div>
                            </div>

                            {/* dimension scores */}
                            <div className={styles['hs__trace-head']}>
                              <span>Dimension scores</span>
                            </div>
                            <div className={styles['hs__trace-stats']}>
                              <div className={styles['hs__trace-stat']}>
                                <span><Wrench size={12} /> Tool integration</span>
                                <b>{pctOrDash(d?.tool_integration_score)}</b>
                                <i><em style={{ width: pct(d?.tool_integration_score) }} /></i>
                              </div>
                              <div className={styles['hs__trace-stat']}>
                                <span><Layers size={12} /> Context management</span>
                                <b>{pctOrDash(d?.context_management_score)}</b>
                                <i><em style={{ width: pct(d?.context_management_score) }} /></i>
                              </div>
                              <div className={styles['hs__trace-stat']}>
                                <span><Footprints size={12} /> Orchestration</span>
                                <b>{pctOrDash(d?.orchestration_score)}</b>
                                <i><em style={{ width: pct(d?.orchestration_score) }} /></i>
                              </div>
                              <div className={styles['hs__trace-stat']}>
                                <span><Clock size={12} /> Time</span>
                                <b>{fmtSec(secs)}</b>
                              </div>
                            </div>

                            {/* raw counts behind the scores */}
                            <div className={styles['hs__trace-head']}>
                              <span>Details</span>
                              {safeNum(det?.loops) > 0 && (
                                <span className={styles['hs__trace-repeat']}>
                                  <Repeat size={11} /> {int(det?.loops)} loop{safeNum(det?.loops) === 1 ? '' : 's'}, longest{' '}
                                  {int(det?.longest_loop)}
                                </span>
                              )}
                            </div>
                            <div className={styles['hs__trace-stats']}>
                              <div className={styles['hs__trace-stat']}>
                                <span>Tool calls</span>
                                <b>
                                  {int(d?.tool_call_count)} <small>{int(d?.tool_error_count)} errors</small>
                                </b>
                              </div>
                              <div className={styles['hs__trace-stat']}>
                                <span>Malformed calls</span>
                                <b>{int(det?.malformed_calls)}</b>
                              </div>
                              <div className={styles['hs__trace-stat']}>
                                <span>Steps</span>
                                <b>
                                  {int(det?.n_steps)} <small>{int(d?.orchestration_steps)} orchestration</small>
                                </b>
                              </div>
                              <div className={styles['hs__trace-stat']}>
                                <span>Replans</span>
                                <b>
                                  {int(d?.orchestration_replans)} <small>{int(det?.replan_keywords)} replan keywords</small>
                                </b>
                              </div>
                              <div className={styles['hs__trace-stat']}>
                                <span>Context</span>
                                <b>
                                  {int(d?.max_context_tokens)} <small>of {int(det?.context_window)} tokens</small>
                                </b>
                                {safeNum(det?.context_window) > 0 && (
                                  <i>
                                    <em
                                      style={{
                                        width: pct(Math.min(1, safeNum(d?.max_context_tokens) / safeNum(det?.context_window))),
                                      }}
                                    />
                                  </i>
                                )}
                              </div>
                              <div className={styles['hs__trace-stat']}>
                                <span>Truncations</span>
                                <b>{int(d?.context_truncation_events)}</b>
                              </div>
                              <div className={styles['hs__trace-stat']}>
                                <span>Loops</span>
                                <b>
                                  {int(det?.loops)} <small>longest {int(det?.longest_loop)}</small>
                                </b>
                              </div>
                              <div className={styles['hs__trace-stat']}>
                                <span>Error recovery</span>
                                <b>
                                  {int(rec?.recovered)} of {int(rec?.errors)}{' '}
                                  <small>{isNum(rec?.recovery_rate) ? pct(rec?.recovery_rate) : 'no rate'}</small>
                                </b>
                              </div>
                            </div>
                          </div>
                        </td>
                      </tr>
                    )}
                  </Fragment>
                );
              })}
              {visibleTrials.length === 0 && (
                <tr>
                  <td colSpan={7} className={styles.hs__none}>
                    No trials match this filter.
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







































// api/endpoints/harnessResults.ts
//
// Results for a harness evaluation: what History's detail panel shows for
// eval_type 'harness'. Clicking a harness card calls:
//   GET /harbor/runs/{evaluation_id} -> HarborRunsResponse
// One entry in `runs` per model run; `dimension_results` holds one entry
// per trial (task attempt) with its dimension scores and details.
import api from '../axiosInstance';

export interface HarborRecovery {
  errors: number;
  recovered: number;
  recovery_rate: number | null;
}

export interface HarborDimensionDetails {
  n_steps: number;
  malformed_calls: number;
  context_window: number;
  replan_keywords: number;
  loops: number;
  longest_loop: number;
  recovery: HarborRecovery;
}

// One trial (one task attempt) of a run.
export interface HarborDimensionResult {
  trial_name: string;
  task_name: string;
  reward: number | null;
  tool_integration_score: number | null;
  tool_call_count: number;
  tool_error_count: number;
  context_management_score: number | null;
  context_truncation_events: number;
  max_context_tokens: number;
  orchestration_score: number | null;
  orchestration_steps: number;
  orchestration_replans: number;
  started_at: string | null;
  finished_at: string | null;
  tool_match: boolean | null;
  dimension_details: HarborDimensionDetails;
}

// One model's run.
export interface HarborRun {
  id: string;
  model_id: string;
  job_name: string;
  dataset_source: string;
  registry_dataset: string;
  agent_name: string;
  n_total_trials: number;
  n_completed_trials: number;
  n_errored_trials: number;
  mean_reward: number | null;
  pass_rate: number | null;
  created_at: string | null;
  dimension_results: HarborDimensionResult[];
}

export interface HarborRunsResponse {
  runs: HarborRun[];
}

// The response may leave out fields or send null. Every list becomes an
// array, every count a finite number (default 0), every score a number or
// null, so the scorecard never dereferences undefined.
const arr = <T,>(v: T[] | null | undefined): T[] => (Array.isArray(v) ? v.filter((x) => x != null) : []);
const num = (v: unknown, fallback = 0): number => (typeof v === 'number' && Number.isFinite(v) ? v : fallback);
const numOrNull = (v: unknown): number | null => (typeof v === 'number' && Number.isFinite(v) ? v : null);
const str = (v: unknown): string => (typeof v === 'string' ? v : v == null ? '' : String(v));

export function normalizeHarborRuns(raw: Partial<HarborRunsResponse> | null | undefined): HarborRunsResponse {
  return {
    runs: arr(raw?.runs).map((r, ri) => ({
      id: str(r?.id) || `run-${ri}`,
      model_id: str(r?.model_id),
      job_name: str(r?.job_name),
      dataset_source: str(r?.dataset_source),
      registry_dataset: str(r?.registry_dataset),
      agent_name: str(r?.agent_name),
      n_total_trials: num(r?.n_total_trials),
      n_completed_trials: num(r?.n_completed_trials),
      n_errored_trials: num(r?.n_errored_trials),
      mean_reward: numOrNull(r?.mean_reward),
      pass_rate: numOrNull(r?.pass_rate),
      created_at: r?.created_at ?? null,
      dimension_results: arr(r?.dimension_results).map((d) => ({
        trial_name: str(d?.trial_name),
        task_name: str(d?.task_name),
        reward: numOrNull(d?.reward),
        tool_integration_score: numOrNull(d?.tool_integration_score),
        tool_call_count: num(d?.tool_call_count),
        tool_error_count: num(d?.tool_error_count),
        context_management_score: numOrNull(d?.context_management_score),
        context_truncation_events: num(d?.context_truncation_events),
        max_context_tokens: num(d?.max_context_tokens),
        orchestration_score: numOrNull(d?.orchestration_score),
        orchestration_steps: num(d?.orchestration_steps),
        orchestration_replans: num(d?.orchestration_replans),
        started_at: d?.started_at ?? null,
        finished_at: d?.finished_at ?? null,
        tool_match: typeof d?.tool_match === 'boolean' ? d.tool_match : null,
        dimension_details: {
          n_steps: num(d?.dimension_details?.n_steps),
          malformed_calls: num(d?.dimension_details?.malformed_calls),
          context_window: num(d?.dimension_details?.context_window),
          replan_keywords: num(d?.dimension_details?.replan_keywords),
          loops: num(d?.dimension_details?.loops),
          longest_loop: num(d?.dimension_details?.longest_loop),
          recovery: {
            errors: num(d?.dimension_details?.recovery?.errors),
            recovered: num(d?.dimension_details?.recovery?.recovered),
            recovery_rate: numOrNull(d?.dimension_details?.recovery?.recovery_rate),
          },
        },
      })),
    })),
  };
}

export const harnessResultsApi = {
  // GET /harbor/runs/{eval_id}, normalised (see normalizeHarborRuns).
  get: (evaluationId: string): Promise<HarborRunsResponse> =>
    api
      .get<HarborRunsResponse>(`/harbor/runs/${encodeURIComponent(evaluationId)}`)
      .then((r) => normalizeHarborRuns(r?.data)),
};
