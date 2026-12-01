import { Fragment, useEffect, useMemo, useState } from 'react';
import { ChevronDown, ChevronRight, Loader2 } from 'lucide-react';
import { harnessResultsApi } from '../../api/endpoints/harnessResults';
import type { HarborRunsResponse } from '../../api/endpoints/harnessResults';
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
}

export default function HarnessScorecard({ evaluationId }: Props) {
  const [data, setData] = useState<HarborRunsResponse | null>(null);
  const [error, setError] = useState<string | null>(null);
  const [loading, setLoading] = useState(true);
  const [runIndex, setRunIndex] = useState(0);
  const [openRow, setOpenRow] = useState<number | null>(null);

  useEffect(() => {
    let cancelled = false;
    setLoading(true);
    setError(null);
    setData(null);
    setRunIndex(0);
    setOpenRow(null);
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
            'Failed to load the harness results.'
        );
      })
      .finally(() => {
        if (!cancelled) setLoading(false);
      });
    return () => {
      cancelled = true;
    };
  }, [evaluationId]);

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
                    <td key={i}>{raw(r?.[f])}</td>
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
                        <td key={f}>{raw(d?.[f])}</td>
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


























// api/endpoints/harnessResults.ts
//
// Results for a harness evaluation: what History's detail panel shows for
// eval_type 'harness'. Clicking a harness card calls:
//   GET /harbor/runs/{evaluation_id} -> HarborRunsResponse
// One entry in `runs` per model run; `dimension_results` holds one entry
// per trial (task attempt) with its dimension scores and details.
import api from '../axiosInstance';

// Field types as documented; every field may also be missing or null, and
// any extra fields the backend adds are kept and shown too.
export interface HarborRecovery {
  errors?: number | null;
  recovered?: number | null;
  recovery_rate?: number | null;
  [key: string]: unknown;
}

export interface HarborDimensionDetails {
  n_steps?: number | null;
  malformed_calls?: number | null;
  context_window?: number | null;
  replan_keywords?: number | null;
  loops?: number | null;
  longest_loop?: number | null;
  recovery?: HarborRecovery | null;
  [key: string]: unknown;
}

// One trial (one task attempt) of a run.
export interface HarborDimensionResult {
  trial_name?: string | null;
  task_name?: string | null;
  reward?: number | null;
  tool_integration_score?: number | null;
  tool_call_count?: number | null;
  tool_error_count?: number | null;
  context_management_score?: number | null;
  context_truncation_events?: number | null;
  max_context_tokens?: number | null;
  orchestration_score?: number | null;
  orchestration_steps?: number | null;
  orchestration_replans?: number | null;
  started_at?: string | null;
  finished_at?: string | null;
  tool_match?: boolean | null;
  dimension_details?: HarborDimensionDetails | null;
  [key: string]: unknown;
}

// One run.
export interface HarborRun {
  id?: string | null;
  model_id?: string | null;
  job_name?: string | null;
  dataset_source?: string | null;
  registry_dataset?: string | null;
  agent_name?: string | null;
  n_total_trials?: number | null;
  n_completed_trials?: number | null;
  n_errored_trials?: number | null;
  mean_reward?: number | null;
  pass_rate?: number | null;
  created_at?: string | null;
  dimension_results: HarborDimensionResult[];
  [key: string]: unknown;
}

export interface HarborRunsResponse {
  runs: HarborRun[];
}

// Only the structure is made safe: `runs` and each `dimension_results`
// become arrays (null entries dropped). Every value is passed through exactly
// as received, so the UI shows the response as-is.
const isObj = (v: unknown): v is Record<string, unknown> => typeof v === 'object' && v !== null && !Array.isArray(v);
const objects = <T,>(v: unknown): T[] => (Array.isArray(v) ? (v.filter(isObj) as T[]) : []);

export function normalizeHarborRuns(raw: unknown): HarborRunsResponse {
  const runs = objects<HarborRun>(isObj(raw) ? raw.runs : undefined);
  return {
    runs: runs.map((r) => ({ ...r, dimension_results: objects<HarborDimensionResult>(r?.dimension_results) })),
  };
}

export const harnessResultsApi = {
  // GET /harbor/runs/{eval_id}; see normalizeHarborRuns.
  get: (evaluationId: string): Promise<HarborRunsResponse> =>
    api
      .get<HarborRunsResponse>(`/harbor/runs/${encodeURIComponent(evaluationId)}`)
      .then((r) => normalizeHarborRuns(r?.data)),
};
