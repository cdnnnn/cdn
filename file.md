import { Fragment, useEffect, useMemo, useState } from 'react';
import { Award, Check, CheckCircle2, ChevronDown, ChevronRight, Clock, Coins, Footprints, Loader2, Repeat, Timer, X, XCircle } from 'lucide-react';
import { harnessResultsApi } from '../../api/endpoints/harnessResults';
import type {
  HarnessTraceStep,
  HarnessCell,
  HarnessErrorType,
  HarnessResultsResponse,
} from '../../api/endpoints/harnessResults';
import styles from './HarnessScorecard.module.scss';

// ---------------------------------------------------------------------------
// HarnessScorecard — the detail view for a Document-agent harness run
// (eval_type 'agent_harness'), rendered by History.tsx in place of the
// per-model results table. Four parts, matching the Workstream 2 outputs:
//   1. Agent scorecard   — one column per agent (Hermes vs SEMCo-Work), task
//                          success rate as the headline metric
//   2. By use case       — success rate per agent x model x suite
//   3. Error analysis    — failed tasks by error type, per agent
//   4. Trace store       — stored runs, expandable to their tool calls
//
// Self-contained on purpose: it fetches its own data through
// harnessResultsApi (GET /harbor/runs/{id}) into local state, so the evaluations
// slice and the existing results flow stay untouched.
// ---------------------------------------------------------------------------

const ERROR_LABEL: Record<HarnessErrorType, string> = {
  wrong_tool: 'Wrong tool',
  wrong_argument: 'Wrong argument',
  gave_up: 'Gave up',
  loop: 'Loop',
  file_broken: 'File broken',
};
const ERROR_TYPES = Object.keys(ERROR_LABEL) as HarnessErrorType[];
// Unknown/missing error types from the API fall back to a generic label.
const errorLabel = (t: string | null | undefined) => (t ? ERROR_LABEL[t as HarnessErrorType] ?? t : 'Failed');

// Plain-language reading of each error type, shown in an opened trace.
const ERROR_HELP: Record<HarnessErrorType, string> = {
  wrong_tool: 'The agent picked a tool that could not do what the step needed.',
  wrong_argument: 'The agent picked the right tool but passed it a wrong value.',
  gave_up: 'The agent stopped before the task was finished.',
  loop: 'The agent kept repeating the same call without making progress.',
  file_broken: 'The agent produced a file, but the checker could not open it.',
};

interface AgentSummary {
  id: string;
  title: string;
  tasks: number;
  passed: number;
  rate: number;
  toolAcc: number;
  steps: number;
  wasted: number;
  faithfulness: number | null;
  cost: number;
  time: number;
  errors: Record<HarnessErrorType, number>;
}

// Task-weighted roll-up of a set of cells.
function summarize(cells: HarnessCell[]) {
  const list = (cells ?? []).filter(Boolean);
  const tasks = list.reduce((n, c) => n + (c?.tasks ?? 0), 0);
  const w = (pick: (c: HarnessCell) => number | null | undefined) =>
    tasks > 0 ? list.reduce((n, c) => n + (pick(c) ?? 0) * (c?.tasks ?? 0), 0) / tasks : 0;
  const faithCells = list.filter((c) => c?.faithfulness != null);
  const faithTasks = faithCells.reduce((n, c) => n + (c?.tasks ?? 0), 0);
  const errors = { wrong_tool: 0, wrong_argument: 0, gave_up: 0, loop: 0, file_broken: 0 };
  list.forEach((c) => ERROR_TYPES.forEach((t) => (errors[t] += c?.errors?.[t] ?? 0)));
  const passed = list.reduce((n, c) => n + (c?.passed ?? 0), 0);
  return {
    tasks,
    passed,
    rate: tasks > 0 ? passed / tasks : 0,
    toolAcc: w((c) => c?.tool_call_accuracy),
    steps: w((c) => c?.avg_steps),
    wasted: w((c) => c?.wasted_steps),
    faithfulness:
      faithTasks > 0
        ? faithCells.reduce((n, c) => n + (c?.faithfulness ?? 0) * (c?.tasks ?? 0), 0) / faithTasks
        : null,
    cost: w((c) => c?.cost_per_task),
    time: w((c) => c?.time_per_task),
    errors,
  };
}

const safeNum = (n: number | null | undefined) => (typeof n === 'number' && Number.isFinite(n) ? n : 0);
const pct = (n: number | null | undefined) => `${Math.round(safeNum(n) * 100)}%`;
const tier = (n: number | null | undefined) => (safeNum(n) >= 0.8 ? 'high' : safeNum(n) >= 0.6 ? 'mid' : 'low');

interface Props {
  evaluationId: string;
  // History's own id -> display-name lookup, so model names match the rest
  // of the page.
  modelName: (id: string) => string;
}

export default function HarnessScorecard({ evaluationId, modelName }: Props) {
  const [data, setData] = useState<HarnessResultsResponse | null>(null);
  const [error, setError] = useState<string | null>(null);
  const [loading, setLoading] = useState(true);
  const [traceFilter, setTraceFilter] = useState<'all' | 'failed'>('all');
  const [traceAgent, setTraceAgent] = useState<string>('all');
  const [openTraceId, setOpenTraceId] = useState<string | null>(null);

  useEffect(() => {
    let cancelled = false;
    setLoading(true);
    setError(null);
    setData(null);
    setOpenTraceId(null);
    setTraceAgent('all');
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

  const agents: AgentSummary[] = useMemo(
    () =>
      (data?.agents ?? []).filter(Boolean).map((a) => ({
        id: a?.id ?? '',
        title: a?.title ?? a?.id ?? '—',
        ...summarize((data?.cells ?? []).filter((c) => c?.agent === a?.id)),
      })),
    [data]
  );

  // Same roll-up, grouped by the model behind the agents instead.
  const modelSums: AgentSummary[] = (data?.model_ids ?? []).filter(Boolean).map((id) => ({
    id,
    title: modelName(id),
    ...summarize((data?.cells ?? []).filter((c) => c?.model_id === id)),
  }));

  if (loading) {
    return (
      <div className={styles.hs__state}>
        <Loader2 size={16} className={styles.hs__spin} /> Loading the agent scorecard…
      </div>
    );
  }
  if (error || !data) {
    return <div className={styles.hs__state}>{error || 'No scorecard available.'}</div>;
  }

  const bestRate = Math.max(0, ...agents.map((a) => a?.rate));
  const dataAgents = (data?.agents ?? []).filter(Boolean);
  const dataSuites = (data?.suites ?? []).filter(Boolean);
  const dataModelIds = (data?.model_ids ?? []).filter(Boolean);
  const dataCells = (data?.cells ?? []).filter(Boolean);
  const settings = {
    save_traces: data?.settings?.save_traces ?? (data?.traces?.length ?? 0) > 0,
    max_steps: data?.settings?.max_steps ?? 0,
    task_timeout: data?.settings?.task_timeout ?? 0,
  };
  const agentTitle = (id?: string | null) => dataAgents.find((a) => a?.id === id)?.title ?? id ?? '—';
  const suiteName = (id?: string | null) => dataSuites.find((s) => s?.id === id)?.name ?? id ?? '—';

  // Comparison rows: label, formatted value per agent, and which direction
  // is better (so the best cell can be marked).
  const metricRows: {
    label: string;
    hint?: string;
    value: (a: AgentSummary) => number | null;
    format: (n: number) => string;
    better: 'high' | 'low';
  }[] = [
    { label: 'Tool-call accuracy', hint: 'Right tool, right arguments, no extra calls', value: (a) => a?.toolAcc ?? null, format: pct, better: 'high' },
    { label: 'Answer faithfulness', hint: 'To the source document', value: (a) => a?.faithfulness ?? null, format: pct, better: 'high' },
    { label: 'Steps per task', value: (a) => a?.steps ?? null, format: (n) => safeNum(n).toFixed(1), better: 'low' },
    { label: 'Wasted steps', hint: 'Per task', value: (a) => a?.wasted ?? null, format: (n) => safeNum(n).toFixed(1), better: 'low' },
    { label: 'Cost per task', value: (a) => a?.cost ?? null, format: (n) => `$${safeNum(n).toFixed(3)}`, better: 'low' },
    { label: 'Time per task', value: (a) => a?.time ?? null, format: (n) => `${safeNum(n).toFixed(1)}s`, better: 'low' },
  ];
  const isBest = (row: (typeof metricRows)[number], a: AgentSummary, group: AgentSummary[] = agents) => {
    if (group.length < 2) return false;
    const own = row.value(a);
    if (own == null) return false;
    const all = group.map((x) => row.value(x)).filter((v): v is number => v != null);
    return row.better === 'high' ? own >= Math.max(...all) : own <= Math.min(...all);
  };

  const bestModelRate = Math.max(0, ...modelSums.map((m) => m?.rate));

  const maxErrorCount = Math.max(1, ...agents.flatMap((a) => ERROR_TYPES.map((t) => a?.errors?.[t] ?? 0)));
  const totalFailed = agents.reduce((n, a) => n + Math.max(0, (a?.tasks ?? 0) - (a?.passed ?? 0)), 0);

  const visibleTraces = (data?.traces ?? []).filter(
    (t) => Boolean(t) && (traceFilter === 'all' || !t?.passed) && (traceAgent === 'all' || t?.agent === traceAgent)
  );

  return (
    <div className={styles.hs}>
      {/* ---------- 1. Agent scorecard ---------- */}
      <section className={styles.hs__sec}>
        <div className={styles['hs__sec-head']}>
          <h3>Agent scorecard</h3>
          <span>
            Same {dataSuites.length} suite{dataSuites.length === 1 ? '' : 's'}, same harness, averaged over{' '}
            {dataModelIds.length} model{dataModelIds.length === 1 ? '' : 's'}
          </span>
        </div>

        <div className={styles.hs__agents} style={{ gridTemplateColumns: `repeat(${Math.max(1, agents.length)}, minmax(0, 1fr))` }}>
          {agents.map((a) => {
            const best = agents.length > 1 && a?.rate === bestRate;
            return (
              <div key={a?.id} className={`${styles.hs__agent} ${best ? styles['hs__agent--best'] : ''}`}>
                <div className={styles['hs__agent-top']}>
                  <span className={styles['hs__agent-name']}>{a?.title}</span>
                  {best && (
                    <span className={styles.hs__badge}>
                      <Award size={11} /> Best success rate
                    </span>
                  )}
                </div>
                <div className={styles['hs__agent-rate']}>{pct(a?.rate)}</div>
                <div className={styles['hs__agent-label']}>
                  Task success rate · {(a?.passed ?? 0).toLocaleString()} of {(a?.tasks ?? 0).toLocaleString()} tasks
                </div>
                <div className={styles.hs__bar}>
                  <div className={styles['hs__bar-fill']} style={{ width: pct(a?.rate) }} />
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
                {agents.map((a) => (
                  <th key={a?.id} className={styles.hs__num}>
                    {a?.title}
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
                  {agents.map((a) => {
                    const v = row.value(a);
                    return (
                      <td key={a?.id} className={`${styles.hs__num} ${isBest(row, a) ? styles['hs__num--best'] : ''}`}>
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

      {/* ---------- Model comparison — same numbers, grouped by model ---------- */}
      {modelSums.length > 1 && (
        <section className={styles.hs__sec}>
          <div className={styles['hs__sec-head']}>
            <h3>Model comparison</h3>
            <span>
              {modelSums.map((m) => m?.title).join(' vs ')}, averaged over {agents.length} agent
              {agents.length === 1 ? '' : 's'}
            </span>
          </div>

          <div
            className={styles.hs__agents}
            style={{ gridTemplateColumns: `repeat(${modelSums.length}, minmax(0, 1fr))` }}
          >
            {modelSums.map((m) => {
              const best = m?.rate === bestModelRate;
              return (
                <div key={m?.id} className={`${styles.hs__agent} ${best ? styles['hs__agent--best'] : ''}`}>
                  <div className={styles['hs__agent-top']}>
                    <span className={styles['hs__agent-name']}>{m?.title}</span>
                    {best && (
                      <span className={styles.hs__badge}>
                        <Award size={11} /> Best success rate
                      </span>
                    )}
                  </div>
                  <div className={styles['hs__agent-rate']}>{pct(m?.rate)}</div>
                  <div className={styles['hs__agent-label']}>
                    Task success rate · {(m?.passed ?? 0).toLocaleString()} of {(m?.tasks ?? 0).toLocaleString()} tasks
                  </div>
                  <div className={styles.hs__bar}>
                    <div className={styles['hs__bar-fill']} style={{ width: pct(m?.rate) }} />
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
                  {modelSums.map((m) => (
                    <th key={m?.id} className={styles.hs__num}>
                      {m?.title}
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
                    {modelSums.map((m) => {
                      const v = row.value(m);
                      return (
                        <td
                          key={m?.id}
                          className={`${styles.hs__num} ${isBest(row, m, modelSums) ? styles['hs__num--best'] : ''}`}
                        >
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
      )}

      {/* ---------- 2. By use case, per agent and model ---------- */}
      <section className={styles.hs__sec}>
        <div className={styles['hs__sec-head']}>
          <h3>Success rate by use case</h3>
          <span>Per agent and the model behind it</span>
        </div>
        <div className={styles['hs__table-wrap']}>
          <table className={styles.hs__table}>
            <thead>
              <tr>
                <th>Agent</th>
                <th>Model</th>
                {dataSuites.map((s) => (
                  <th key={s?.id} className={styles.hs__num} title={s?.name ?? ''}>
                    {s?.use_case || s?.name || s?.id || '—'}
                    <small>{s?.name ?? ''}</small>
                  </th>
                ))}
                <th className={styles.hs__num}>Overall</th>
              </tr>
            </thead>
            <tbody>
              {dataAgents.map((a) =>
                dataModelIds.map((modelId, mi) => {
                  const own = dataCells.filter((c) => c?.agent === a?.id && c?.model_id === modelId);
                  const overall = summarize(own);
                  return (
                    <tr key={`${a?.id}-${modelId}`}>
                      {mi === 0 && (
                        <td rowSpan={dataModelIds.length} className={styles['hs__cell-agent']}>
                          <b>{a?.title ?? a?.id ?? '—'}</b>
                        </td>
                      )}
                      <td>{modelName(modelId)}</td>
                      {dataSuites.map((s) => {
                        const cell = own.find((c) => c?.suite_id === s?.id);
                        const cellTasks = cell?.tasks ?? 0;
                        const cellPassed = cell?.passed ?? 0;
                        if (!cell || cellTasks === 0) {
                          return (
                            <td key={s?.id} className={styles.hs__num}>
                              —
                            </td>
                          );
                        }
                        const rate = cellPassed / cellTasks;
                        return (
                          <td key={s?.id} className={styles.hs__num} title={`${cellPassed} of ${cellTasks} tasks passed`}>
                            <span className={`${styles.hs__rate} ${styles[`hs__rate--${tier(rate)}`]}`}>{pct(rate)}</span>
                          </td>
                        );
                      })}
                      <td className={`${styles.hs__num} ${styles['hs__num--strong']}`}>{pct(overall?.rate)}</td>
                    </tr>
                  );
                })
              )}
            </tbody>
          </table>
        </div>
        <p className={styles.hs__legend}>
          <span className={`${styles.hs__rate} ${styles['hs__rate--high']}`}>80%+</span>
          <span className={`${styles.hs__rate} ${styles['hs__rate--mid']}`}>60–79%</span>
          <span className={`${styles.hs__rate} ${styles['hs__rate--low']}`}>Below 60%</span>
        </p>
      </section>

      {/* ---------- 3. Error analysis ---------- */}
      <section className={styles.hs__sec}>
        <div className={styles['hs__sec-head']}>
          <h3>Error analysis</h3>
          <span>
            {totalFailed.toLocaleString()} failed task{totalFailed === 1 ? '' : 's'}, by what went wrong
          </span>
        </div>
        <div className={styles['hs__table-wrap']}>
          <table className={styles.hs__table}>
            <thead>
              <tr>
                <th>Error type</th>
                {agents.map((a) => (
                  <th key={a?.id}>{a?.title}</th>
                ))}
              </tr>
            </thead>
            <tbody>
              {ERROR_TYPES.map((t) => (
                <tr key={t}>
                  <td>
                    <b>{ERROR_LABEL[t]}</b>
                  </td>
                  {agents.map((a) => (
                    <td key={a?.id}>
                      <span className={styles.hs__errbar}>
                        <span className={styles['hs__errbar-track']}>
                          <span
                            className={styles['hs__errbar-fill']}
                            style={{ width: `${((a?.errors?.[t] ?? 0) / maxErrorCount) * 100}%` }}
                          />
                        </span>
                        <span className={styles['hs__errbar-n']}>{a?.errors?.[t] ?? 0}</span>
                      </span>
                    </td>
                  ))}
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      </section>

      {/* ---------- 4. Trace store ---------- */}
      <section className={styles.hs__sec}>
        <div className={styles['hs__sec-head']}>
          <h3>Trace store</h3>
          <span>
            {settings.save_traces
              ? `Sample of stored runs · limits ${settings.max_steps || '—'} steps, ${settings.task_timeout || '—'}s per task`
              : 'Traces were not saved for this run'}
          </span>
        </div>

        {settings.save_traces && (
          <>
            <div className={styles.hs__filters}>
              {(['all', 'failed'] as const).map((f) => (
                <button
                  key={f}
                  type="button"
                  className={`${styles.hs__chip} ${traceFilter === f ? styles['hs__chip--on'] : ''}`}
                  onClick={() => setTraceFilter(f)}
                >
                  {f === 'all' ? 'All runs' : 'Failed only'}
                </button>
              ))}
              <span className={styles['hs__filters-sep']} />
              <button
                type="button"
                className={`${styles.hs__chip} ${traceAgent === 'all' ? styles['hs__chip--on'] : ''}`}
                onClick={() => setTraceAgent('all')}
              >
                All agents
              </button>
              {dataAgents.map((a) => (
                <button
                  key={a?.id}
                  type="button"
                  className={`${styles.hs__chip} ${traceAgent === a?.id ? styles['hs__chip--on'] : ''}`}
                  onClick={() => setTraceAgent(a?.id ?? 'all')}
                >
                  {a?.title ?? a?.id ?? '—'}
                </button>
              ))}
            </div>

            <div className={styles['hs__table-wrap']}>
              <table className={`${styles.hs__table} ${styles['hs__table--rows']}`}>
                <thead>
                  <tr>
                    <th />
                    <th>Task</th>
                    <th>Agent · Model</th>
                    <th>Result</th>
                    <th className={styles.hs__num}>Steps</th>
                    <th className={styles.hs__num}>Tokens</th>
                    <th className={styles.hs__num}>Time</th>
                  </tr>
                </thead>
                <tbody>
                  {visibleTraces.map((t, ti) => {
                    const traceId = t?.id ?? `trace-${ti}`;
                    const open = openTraceId === traceId;
                    const steps = (t?.steps ?? []).filter(Boolean);
                    const tokens = t?.tokens ?? 0;
                    const timeSec = t?.time_sec ?? 0;
                    const passed = Boolean(t?.passed);
                    const errType = t?.error_type ?? null;
                    return (
                      <Fragment key={traceId}>
                        <tr
                          className={open ? styles['hs__row--open'] : ''}
                          onClick={() => setOpenTraceId(open ? null : traceId)}
                        >
                          <td className={styles.hs__toggle}>
                            <button
                              type="button"
                              aria-expanded={open}
                              aria-label={open ? 'Hide trace' : 'Show trace'}
                              onClick={(e) => {
                                e.stopPropagation();
                                setOpenTraceId(open ? null : traceId);
                              }}
                            >
                              {open ? <ChevronDown size={14} /> : <ChevronRight size={14} />}
                            </button>
                          </td>
                          <td>
                            <b>{t?.task ?? '—'}</b>
                            <small>{suiteName(t?.suite_id)}</small>
                          </td>
                          <td>
                            {agentTitle(t?.agent)}
                            <small>{modelName(t?.model_id)}</small>
                          </td>
                          <td>
                            <span className={`${styles.hs__result} ${passed ? styles['hs__result--pass'] : styles['hs__result--fail']}`}>
                              {passed ? <CheckCircle2 size={12} /> : <XCircle size={12} />}
                              {passed ? 'Passed' : errorLabel(errType)}
                            </span>
                          </td>
                          <td className={styles.hs__num}>{steps.length}</td>
                          <td className={styles.hs__num}>{tokens.toLocaleString()}</td>
                          <td className={styles.hs__num}>{timeSec}s</td>
                        </tr>
                        {open &&
                          (() => {
                            const maxMs = Math.max(1, ...steps.map((st) => (st?.ms ?? 0)));
                            const slowest = steps.reduce<HarnessTraceStep | undefined>(
                              (x, st) => (!x || (st?.ms ?? 0) > (x?.ms ?? 0) ? st : x),
                              undefined
                            );
                            const repeats = steps.filter((st, i) => i > 0 && st?.tool === steps[i - 1]?.tool).length;
                            const stepShare = Math.min(1, steps.length / Math.max(1, settings.max_steps));
                            const timeShare = Math.min(1, timeSec / Math.max(1, settings.task_timeout));
                            return (
                              <tr className={styles['hs__row--trace']}>
                                <td colSpan={7}>
                                  <div className={styles.hs__trace}>
                                    {/* verdict: what happened, in one sentence */}
                                    <div
                                      className={`${styles['hs__trace-verdict']} ${
                                        passed ? '' : styles['hs__trace-verdict--fail']
                                      }`}
                                    >
                                      <span className={styles['hs__trace-verdict-icon']}>
                                        {passed ? <Check size={15} strokeWidth={3} /> : <X size={15} strokeWidth={3} />}
                                      </span>
                                      <div>
                                        <b>
                                          {passed
                                            ? 'Task completed'
                                            : `Task failed${errType ? `: ${errorLabel(errType).toLowerCase()}` : ''}`}
                                        </b>
                                        <p>
                                          {passed
                                            ? `${agentTitle(t?.agent)} finished in ${steps.length} steps and the checker accepted the result.`
                                            : (errType && ERROR_HELP[errType as HarnessErrorType]) ||
                                              'The checker did not accept the result.'}
                                        </p>
                                      </div>
                                    </div>

                                    {/* how much of the budget this run used */}
                                    <div className={styles['hs__trace-stats']}>
                                      <div className={styles['hs__trace-stat']}>
                                        <span><Footprints size={12} /> Steps</span>
                                        <b>
                                          {steps.length} <small>of {settings.max_steps} allowed</small>
                                        </b>
                                        <i><em style={{ width: pct(stepShare) }} /></i>
                                      </div>
                                      <div className={styles['hs__trace-stat']}>
                                        <span><Clock size={12} /> Time</span>
                                        <b>
                                          {timeSec}s <small>of {settings.task_timeout}s allowed</small>
                                        </b>
                                        <i><em style={{ width: pct(timeShare) }} /></i>
                                      </div>
                                      <div className={styles['hs__trace-stat']}>
                                        <span><Coins size={12} /> Tokens</span>
                                        <b>{tokens.toLocaleString()}</b>
                                      </div>
                                      <div className={styles['hs__trace-stat']}>
                                        <span><Timer size={12} /> Slowest step</span>
                                        <b>
                                          {((slowest?.ms ?? 0) / 1000).toFixed(1)}s <small>{slowest?.tool ?? '—'}</small>
                                        </b>
                                      </div>
                                    </div>

                                    {/* the steps, in order */}
                                    <div className={styles['hs__trace-head']}>
                                      <span>What the agent did, step by step</span>
                                      {repeats > 0 && (
                                        <span className={styles['hs__trace-repeat']}>
                                          <Repeat size={11} /> {repeats} repeated call{repeats === 1 ? '' : 's'}
                                        </span>
                                      )}
                                    </div>
                                    <ol className={styles.hs__steps}>
                                      {steps.map((st, i) => {
                                        const repeat = i > 0 && st?.tool === steps[i - 1]?.tool;
                                        return (
                                          <li key={i} className={st?.ok ? '' : styles['hs__step--fail']}>
                                            <span className={styles['hs__step-dot']}>
                                              {st?.ok ? i + 1 : <X size={11} strokeWidth={3} />}
                                            </span>
                                            <div className={styles['hs__step-card']}>
                                              <div className={styles['hs__step-main']}>
                                                <code>{st?.tool}</code>
                                                {repeat && (
                                                  <span className={styles['hs__step-tag']}>
                                                    <Repeat size={10} /> Same as previous
                                                  </span>
                                                )}
                                                <span className={styles['hs__step-sum']}>{st?.summary}</span>
                                              </div>
                                              <div className={styles['hs__step-time']}>
                                                <i><em style={{ width: pct((st?.ms ?? 0) / maxMs) }} /></i>
                                                <span className={styles['hs__step-ms']}>{((st?.ms ?? 0) / 1000).toFixed(1)}s</span>
                                              </div>
                                            </div>
                                          </li>
                                        );
                                      })}
                                    </ol>
                                  </div>
                                </td>
                              </tr>
                            );
                          })()}
                      </Fragment>
                    );
                  })}
                  {visibleTraces.length === 0 && (
                    <tr>
                      <td colSpan={7} className={styles.hs__none}>
                        No stored runs match this filter.
                      </td>
                    </tr>
                  )}
                </tbody>
              </table>
            </div>
          </>
        )}
      </section>
    </div>
  );
}









































// api/endpoints/harnessResults.ts
//
// Results for a Document-agent harness run (Workstream 2) — what History's
// detail panel shows for eval_type 'harness': the agent scorecard
// (Hermes vs SEMCo-Work), per-model / per-suite breakdown, error analysis and
// the stored traces.
//
// Any evaluation from GET /evaluations with eval_type 'harness' calls:
//   GET /harbor/runs/{evaluation_id} -> HarnessResultsResponse
import api from '../axiosInstance';

// Error taxonomy from the spec: wrong tool, wrong argument, gave up, loop,
// file broken.
export type HarnessErrorType = 'wrong_tool' | 'wrong_argument' | 'gave_up' | 'loop' | 'file_broken';

// One scorecard cell = one agent running one model on one suite.
export interface HarnessCell {
  agent: string;
  model_id: string;
  suite_id: string;
  tasks: number;
  passed: number; // task success rate = passed / tasks (main metric)
  tool_call_accuracy: number; // 0–1: right tool, right arguments, no extra calls
  avg_steps: number; // steps per task
  wasted_steps: number; // steps per task that didn't move the task forward
  faithfulness: number | null; // 0–1, null where the suite has no source document
  tokens_per_task: number;
  cost_per_task: number; // USD
  time_per_task: number; // seconds
  errors: Record<HarnessErrorType, number>; // counts over the failed tasks
}

export interface HarnessTraceStep {
  tool: string;
  summary: string;
  ms: number;
  ok: boolean;
}

// One stored run of one task (trace store) — kept for replay and error study.
export interface HarnessTrace {
  id: string;
  agent: string;
  model_id: string;
  suite_id: string;
  task: string;
  passed: boolean;
  tokens: number;
  time_sec: number;
  error_type: HarnessErrorType | null;
  steps: HarnessTraceStep[];
}

export interface HarnessResultsResponse {
  evaluation_id: string;
  name: string;
  agents: { id: string; title: string }[];
  model_ids: string[];
  suites: { id: string; name: string; use_case: string }[];
  selected_metrics: string[];
  settings: { max_steps: number; task_timeout: number; save_traces: boolean };
  cells: HarnessCell[];
  // A sample of the trace store (empty when save_traces was off).
  traces: HarnessTrace[];
}

// The real /harbor/runs response may leave out fields or send null. Fill
// every nested list/object with a safe default so the scorecard never
// dereferences undefined.
const arr = <T,>(v: T[] | null | undefined): T[] => (Array.isArray(v) ? v.filter((x) => x != null) : []);
const num = (v: unknown, fallback = 0): number => (typeof v === 'number' && Number.isFinite(v) ? v : fallback);

export function normalizeHarnessResults(raw: Partial<HarnessResultsResponse> | null | undefined, evaluationId = ''): HarnessResultsResponse {
  const r = raw ?? {};
  return {
    evaluation_id: r?.evaluation_id ?? evaluationId,
    name: r?.name ?? '',
    agents: arr(r?.agents).map((a) => ({ id: a?.id ?? '', title: a?.title ?? a?.id ?? '' })),
    model_ids: arr(r?.model_ids),
    suites: arr(r?.suites).map((x) => ({ id: x?.id ?? '', name: x?.name ?? x?.id ?? '', use_case: x?.use_case ?? '' })),
    selected_metrics: arr(r?.selected_metrics),
    settings: {
      max_steps: num(r?.settings?.max_steps),
      task_timeout: num(r?.settings?.task_timeout),
      save_traces: r?.settings?.save_traces ?? arr(r?.traces).length > 0,
    },
    cells: arr(r?.cells).map((c) => ({
      agent: c?.agent ?? '',
      model_id: c?.model_id ?? '',
      suite_id: c?.suite_id ?? '',
      tasks: num(c?.tasks),
      passed: num(c?.passed),
      tool_call_accuracy: num(c?.tool_call_accuracy),
      avg_steps: num(c?.avg_steps),
      wasted_steps: num(c?.wasted_steps),
      faithfulness: c?.faithfulness == null ? null : num(c?.faithfulness),
      tokens_per_task: num(c?.tokens_per_task),
      cost_per_task: num(c?.cost_per_task),
      time_per_task: num(c?.time_per_task),
      errors: {
        wrong_tool: num(c?.errors?.wrong_tool),
        wrong_argument: num(c?.errors?.wrong_argument),
        gave_up: num(c?.errors?.gave_up),
        loop: num(c?.errors?.loop),
        file_broken: num(c?.errors?.file_broken),
      },
    })),
    traces: arr(r?.traces).map((t, i) => ({
      id: t?.id ?? `trace-${i}`,
      agent: t?.agent ?? '',
      model_id: t?.model_id ?? '',
      suite_id: t?.suite_id ?? '',
      task: t?.task ?? '',
      passed: Boolean(t?.passed),
      tokens: num(t?.tokens),
      time_sec: num(t?.time_sec),
      error_type: t?.error_type ?? null,
      steps: arr(t?.steps).map((st) => ({
        tool: st?.tool ?? '',
        summary: st?.summary ?? '',
        ms: num(st?.ms),
        ok: Boolean(st?.ok),
      })),
    })),
  };
}

export const harnessResultsApi = {
  // GET /harbor/runs/{eval_id}, normalised (see normalizeHarnessResults).
  get: (evaluationId: string): Promise<HarnessResultsResponse> =>
    api
      .get<HarnessResultsResponse>(`/harbor/runs/${encodeURIComponent(evaluationId)}`)
      .then((r) => normalizeHarnessResults(r?.data, evaluationId)),
};
