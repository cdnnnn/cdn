/* Model Eval frontend, round 3: full content of every file added or changed to bring in the reference (New-Changes-Model-Eval)
   features in our own design (paths relative to frontend\frontend). Copy each file over the one at the same path.
   New files: src/components/common/GpuTiles.tsx, src/components/common/ServerLog.tsx. No files deleted this round. */

/* ===== SUMMARY OF THIS ROUND =====
   ADDED
   src/components/common/ServerLog.tsx    LIVE line for a running trial (step strip, "updated 8 s ago", stale warning) and the server log panel
   src/components/common/GpuTiles.tsx     Dashboard GPU list: what holds each GPU (our job / other program / idle / free), click for details

   UPDATED
   src/api/jobs.ts                        new fields: live_stage, live_text, live_at, log_tail, accuracy_mode, thinking, validation.env, found_by, agent_source
   src/api/types.ts                       GpuProc, GpuReading, RunningTrial, Server.running_trials
   src/utils/format.ts                    pp keeps 2 decimals when needed and never "-0.0"; new ppCheck ("(quick)") and accPct
   src/components/agent/modelCard.tsx     new testThinking()
   src/components/common/BestSoFarChart.tsx  x-axis labels fit the room each tick has
   src/pages/Trials/TrialDetailPage.tsx   refresh every 10 s while running, LIVE line, server log panel, thinking detection, accPct, "Not available" launch text
   src/pages/Jobs/JobDetailPage.tsx       LIVE line of the running trial, Hold best card wording, ppCheck/accPct
   src/pages/Jobs/JobsPage.tsx            "none passed" for Hold jobs
   src/pages/Dashboard/DashboardPage.tsx  GpuTiles replaces the utilization bars, ppCheck, "none passed" in recent results
   src/pages/Explorer/ExplorerPage.tsx    agent idea source under Source (link, quote on hover), ppCheck
   src/pages/Jobs/AgentTab.tsx            SGLANG_* env in flags, "(found by…)", "(mentions speed)", new no-card message, ppCheck
   src/pages/Jobs/AgentHighlights.tsx     ppCheck in the tooltip
   src/pages/Jobs/AccuracySampling.tsx    advice picked by how the test actually ran (thinking), accPct
   src/pages/Jobs/BatchUpload.tsx         "Not given" for a missing model path
   src/pages/Settings/sections.ts         hints on default goal / concurrency / workload
   src/pages/Settings/ServersPanel.tsx    "Use for model family" caption
   src/styles/app.css                     styles for the LIVE line, server log, GPU list, Hold value in the jobs list
*/


/* ===== FILE: src/api/jobs.ts ===== */
// Types for jobs, trials, metrics, reports and recipes (match the backend schemas).

export type JobStatus = "queued" | "preparing" | "running" | "done" | "partial" | "failed" | "alerted" | "cancelled";
export type Verdict = "release" | "conditional" | "hold" | null;

export interface Best {
  trial_number: number;
  tps_per_gpu: number | null;
  ttft_p95_ms: number | null;
  tpot_p95_ms: number | null;
  accuracy_delta_pp: number | null;
  accuracy_mode?: "full" | "quick" | null;
  config: Record<string, unknown>;
}

export interface Job {
  id: number;
  model_name: string;
  model_path: string;
  base_accuracy: number;
  status: JobStatus;
  phase: string | null;
  priority: number;
  verdict: Verdict;
  goal: { metric: string; concurrency: number; ttft_p95_ms?: number | null; tpot_p95_ms?: number | null } | null;
  workload: string | null;
  image: string | null;
  server_name: string | null;
  stop_reason: string | null;
  failure_kind?: "input" | "system" | null;   // failed jobs: input = what was submitted is wrong (fix and resubmit)
  created_at: string | null;
  started_at: string | null;
  finished_at: string | null;
  best: Best | null;
  start_tps_per_gpu: number | null;
  trial_count: number;
  heartbeat_at: string | null;
  stale_after_seconds: number;
  stability_minutes: number;
  left_seconds?: number | null;        // running: rough time still needed (none until enough jobs finished)
  starts_in_seconds?: number | null;   // queued: rough wait (0 = next, its server is free)
}

export interface Trial {
  id: number;
  number: number;
  phase: string;
  search_group: string | null;
  source: string;
  status: string;
  planner_reason: string | null;
  failure_reason: string | null;
  config: Record<string, unknown>;
  diff_from_previous: Record<string, [unknown, unknown]> | null;
  accuracy: number | null;
  accuracy_delta_pp: number | null;
  accuracy_mode?: "full" | "quick" | null;
  tps_per_gpu: number | null;
  ttft_p95_ms: number | null;
  tpot_p95_ms: number | null;
  started_at: string | null;
  finished_at: string | null;
  live_stage?: string | null;   // starting / weights / graphs / ready / error / gsm8k / bench
  live_text?: string | null;    // what the server is doing now, in plain words
  live_at?: string | null;      // when that was last read
}

export interface JobDetail extends Job {
  user_docker_command: string | null;
  eval_settings: Record<string, unknown> | null;
  extra_paths: Record<string, string> | null;
  pins: { pin?: string | null; exclude?: string | null } | null;
  history_mode: string | null;
  hf_model_id: string | null;
  cancel_requested: boolean;
  trials: Trial[];
  profile_name?: string | null;      // model profile used (rules/profiles/)
  profile_version?: number | null;
  profile_status?: string | null;    // approved / researched
  accuracy_by_sampling?: SamplingRun[];   // this model's GSM8K at each sampling setting it was tested with
}

// Batch submit (YAML file): result of /jobs/batch/check
export interface BatchIssue { message: string; field: string | null; line: number | null }

export interface BatchRow {
  index: number;                 // 1-based job number in the file
  line: number | null;
  model_name: string | null;
  model_path: string | null;
  has_docker_command: boolean;
  base_accuracy: number | null;
  errors: BatchIssue[];
  warnings: string[];
}

export interface BatchCheck { ok: boolean; file_errors: BatchIssue[]; jobs: BatchRow[] }

export interface Stats { mean?: number; p50?: number; p95?: number; p99?: number }

export interface TrialDetail extends Trial {
  job_id: number;
  job_model_name: string;
  command: string | null;
  log_path: string | null;
  log_tail?: string | null;     // last server log lines (live while it runs, kept after)
  evals: { dataset: string; mode: string; harness: string | null; num_examples: number | null; accuracy: number | null;
    delta_pp: number | null; invalid_rate: number | null; truncation_rate: number | null; passed: boolean | null;
    limit_pp?: number | null;                        // allowed drop below the base (older results: not stored)
    settings?: Record<string, unknown> | null }[];   // sampling / thinking settings the check ran with
  benches: { concurrency: number; num_gpus: number | null; tps_total: number | null; tps_per_gpu: number | null;
    ttft_ms: Stats | null; tpot_ms: Stats | null; itl_ms: Stats | null; e2e_ms: Stats | null;
    accept_length: number | null; mfu: number | null; workload: Record<string, unknown> }[];
  series: { metric: string; concurrency: number | null; interval_s: number; points: [number, number][] }[];
  base_accuracy?: number | null;
  truncation_limit?: number | null;                  // share of cut-off answers that gets flagged
  stability?: Record<string, unknown> | null;        // the report's stability record (stability trials)
}

export interface Curves {
  trials: { trial_id: number; number: number;
    points: { concurrency: number; tps_per_gpu: number | null; ttft_p95_ms: number | null; tpot_p95_ms: number | null }[] }[];
}

export interface AgentSource { kind?: string; url?: string; title?: string; error?: string; note?: string }

/** The maker's sampling advice for one mode, read from the model card ("Non-thinking mode for text tasks"). */
export interface SamplingAdvice {
  mode: string; temperature?: number; top_p?: number; top_k?: number; min_p?: number;
  presence_penalty?: number; repetition_penalty?: number;
}

/** What the model card gave: read / gated / not_found / no_name / error. */
export interface CardInfo { repo?: string | null; url?: string | null; card_status?: string; sampling?: SamplingAdvice[] }

/** This model's full GSM8K at one sampling setting (first full check of a job). */
export interface SamplingRun {
  temperature: number | null; presence_penalty: number | null; top_k: number | null;
  thinking?: "on" | "off" | null;   // as the test ran (null = not known)
  accuracy: number; job_id: number; trial_number: number; this_job: boolean;
}

export interface AgentRun {
  id: number;
  model_family: string | null;
  status: string;
  sources: (string | AgentSource)[] | null;
  llm_model: string | null;
  error: string | null;
  created_at: string | null;
  finished_at: string | null;
  candidates: AgentCandidate[];
  events: AgentStep[];                // step-by-step log; old runs are rebuilt from `sources` (no times)
}

export interface AgentCandidate {
  id: number; flags: Record<string, unknown>; source_url: string | null; sglang_version: string | null;
  validation: { ok: boolean; reasons: string[]; notes?: string[]; result?: string; raw?: string;
    reported_result?: string | null; title?: string; gpu?: string | null; why?: string | null;
    quote?: string | null; cached_from?: number;
    env?: Record<string, string> } | null;   // SGLANG_* variables the source page sets for this idea
  tried_trial_id: number | null;
}

/** A failure in plain words; action = which setting fixes it. */
export interface AgentError { message: string; hint?: string | null; detail?: string; action?: "github_token" | "github_token_change" | "llm" | null }

export interface AgentStep {
  t: number | null;                   // seconds since the agent started
  kind: "model" | "cache" | "search" | "page" | "done" | "failed" | "note";
  // model
  architecture?: string; moe?: boolean; size_gb?: number; gpus?: number;
  gpu?: string; gpu_known?: boolean;  // the GPU searched for (from the server's last Test connection)
  // cache
  from_run?: number; from_job?: number | null; days?: number | null; passed?: number;
  pages?: number; copied?: number;    // pages the reused search read; its suggestions copied to this job
  card?: CardInfo | null;             // the reused search's model card
  // model card search step (source "Model card")
  repo?: string | null; card_status?: string; sampling?: SamplingAdvice[];
  found_by?: string | null;   // how the card was found without a name given: "matched by config.json" / the folder's README
  // search
  source?: string; terms?: string[]; found?: number; query?: string | null;
  queries?: { query: string; found: number }[]; issue_pages?: number; pr_pages?: number; perf_pages?: number;
  warning?: AgentError | null;        // e.g. GitHub refused the token, so the search ran without it
  // page
  n?: number; total?: number; url?: string; title?: string; updated?: string | null;
  matched?: string | null; match?: "model" | "family";   // the search term that found the page
  perf?: boolean;                     // found by the performance-report search
  issues_ignored?: { error_text: string; why: string }[];  // errors too vague to explain a failure
  status?: "reading" | "done" | "error"; seconds?: number; tokens?: number | null;
  candidate_ids?: number[]; issues?: { error_text: string; fix: string }[];
  // done / note
  queued?: number; note?: string; text?: string;
  error?: AgentError;
}

export interface ValidationReport {
  id: number;
  job_id: number;
  version: number;
  sections: Record<string, unknown>;
  final_command: string | null;
  verdict: Verdict;
  verdict_reasons: string[] | null;
  created_at: string | null;
}

export interface ExplorerRow {
  trial_id: number;
  job_id: number;
  trial_number: number;
  model_name: string;
  phase: string;
  source: string;
  status: string;
  config: Record<string, unknown>;
  tps_per_gpu: number | null;
  accuracy_delta_pp: number | null;
  accuracy_mode?: "full" | "quick" | null;
  finished_at: string | null;
  agent_source?: { kind: string; title: string | null; url: string | null; quote: string | null } | null;
}

export interface MetricsSummary {
  week_start: string;
  gpu_util_pct: number | null;
  gpu_util_target: number;
  mfu_pct: number | null;
  daily_tokens_m: number | null;
  models_validated: number;
  models_conditional: number;
  models_validated_target: number;
  job_completion_pct: number | null;
  job_completion_target: number;
  input_mistakes?: number;           // failed because what was submitted was wrong — not counted in completion
}

export interface MetricsTrends {
  weekly: { week_start: string; label: string; gpu_util_pct: number | null; job_completion_pct: number | null;
    mfu_pct: number | null; daily_tokens_m: number | null; input_mistakes?: number }[];
  daily_tokens: { day: string; tokens_m: number | null }[];
  heatmap: { gpu: number; server?: string | null; label?: string; hours: (number | null)[] }[];
  validated_this_month: { release: number; conditional: number;
    models: { job_id: number; model_name: string; verdict: string; finished_at: string | null }[] };
  targets: { gpu_util_pct: number; job_completion_pct: number; models_validated: number; busy_threshold_pct: number };
}

export interface Report {
  id: number;
  type: "daily" | "weekly";
  period_start: string;
  period_end: string;
  summary: { metrics?: { name: string; value: string | number; target?: string }[]; jobs?: Record<string, unknown>[];
    notes?: string[] } | null;
}

export interface Recipe {
  id: number;
  model_family: string;
  source: string;
  source_ref: string | null;
  cells: { match: Record<string, string>; verified: boolean }[] | null;
  docker_images: Record<string, string> | null;
  status: "active" | "draft" | "rejected";
  fetched_at: string | null;
}



/* ===== FILE: src/api/types.ts ===== */
export interface User {
  id: number;
  username: string;
  display_name: string | null;
  role: "admin" | "submitter" | "viewer";
}

/** A process holding a GPU, traced to its container and start command by the server check. */
export interface GpuProc {
  pid: number | null; mem_gb: number | null; container: string | null; image: string | null;
  model: string | null; port: number | null; ours: boolean;
}

export interface GpuReading {
  index: number; name: string; util_pct: number | null; memory_used_gb: number; memory_total_gb?: number;
  temp_c: number | null;
  procs?: GpuProc[];               // older checks: not read
  idle_since?: string | null;      // holds memory but does no work, since then
}

/** One of our trials whose SGLang server is up now (live from the database). */
export interface RunningTrial {
  trial_id: number; trial_number: number; job_id: number; model_name: string; phase: string; gpus: number[];
  started_at: string | null;
}

export interface ServerCheck {
  ok: boolean;
  checked_at: string;
  gpu_count: number;
  gpu_names: string[];
  gpu_memory_gb: number | null;
  driver: string | null;
  cuda: string | null;
  docker_version: string | null;
  disk: { total_tb: number; free_tb: number } | null;
  busy_gpus: number[];
  gpus: GpuReading[];
  images: { tag: string; size: string; sglang: boolean }[];
  errors: string[];
}

export interface ServerFields {
  name: string;
  host: string;
  ssh_port: number;
  ssh_user: string;
  ssh_key_name: string;
  role: "test" | "production" | "disabled";
  allowed_gpus: string;
  port_range: string;
  metrics_port: number;
  work_folder: string;
  grafana_url: string | null;
  default_image: string | null;
  image_map: Record<string, string> | null;
  enabled: boolean;
}

export interface Server extends ServerFields {
  id: number;
  last_check: ServerCheck | null;
  last_check_at: string | null;
  running_trials?: RunningTrial[];
  busy_today?: (number | null)[];   // 24 local hours of today: average GPU busy % (null = no reading)
}

export interface Task {
  id: number;
  type: string;
  status: "queued" | "running" | "done" | "failed";
  result: Record<string, unknown> | null;
  error: string | null;
}

export type SettingsSection = Record<string, unknown>;
export type AllSettings = Record<string, SettingsSection>;



/* ===== FILE: src/components/agent/modelCard.tsx ===== */
// The maker's model card (read by the recipe agent) and the small animated pieces the Agent tab, the Overview
// and the Trial page share: count-up numbers, bars that grow in once, and the card's sampling advice.
import { useEffect, useState } from "react";
import { Link, Tooltip } from "../../ui";
import { useQuery } from "@tanstack/react-query";
import { get } from "../../api/client";
import type { AgentCandidate, AgentRun, CardInfo, SamplingAdvice, Trial } from "../../api/jobs";

const HF = "https://huggingface.co/";

/** The agent runs of a job (same query as the Agent tab, so it is fetched once). */
export function useAgentRuns(jobId: number | undefined) {
  return useQuery({
    queryKey: ["agent", jobId], queryFn: () => get<AgentRun[]>(`/jobs/${jobId}/agent`), enabled: !!jobId,
    staleTime: 30_000,
  });
}

/** The model card the latest agent run read (or reused from an earlier search), or null. */
export function cardOf(runs: AgentRun[] | undefined): CardInfo | null {
  for (const run of [...(runs ?? [])].reverse()) {
    for (const e of run.events) {
      if (e.kind === "search" && e.source === "Model card") return { repo: e.repo, url: e.url, card_status: e.card_status, sampling: e.sampling ?? [] };
      if (e.kind === "cache" && e.card) return e.card;
    }
  }
  return null;
}

export const fromCard = (c: AgentCandidate) => (c.source_url ?? "").startsWith(HF);

/** An agent idea is kept when its settings are in the final (best) config: its own trial won, or a later trial
 *  that won was built on top of it (e.g. MTP tried in trial 4, the job picked trial 13 which still has MTP). */
export function isKept(c: AgentCandidate, trial: Trial | undefined, best: { trial_number: number; config: Record<string, unknown> } | null | undefined): boolean {
  if (!trial || !best || trial.status !== "pass") return false;
  if (trial.number === best.trial_number) return true;
  const flags = Object.entries(c.flags ?? {});
  return c.validation?.ok === true && flags.length > 0
    && flags.every(([k, v]) => best.config[k] !== undefined && String(best.config[k]) === String(v));
}

/** Whether a test ran with thinking, from what was sent (same rule as the backend's thinking_of): the form's
 *  switch, the template's enable_thinking / thinking_mode, or a reasoning effort (only a thinking run sends one).
 *  null when nothing says. */
export function testThinking(settings: Record<string, unknown> | null | undefined): "on" | "off" | null {
  const st = settings ?? {};
  const ctk = (st.chat_template_kwargs ?? {}) as Record<string, unknown>;
  const effort = st.reasoning_effort ?? ctk.reasoning_effort;
  if (st.thinking === "off" || ctk.enable_thinking === false || ctk.thinking_mode === "chat" || (typeof effort === "string" && effort.toLowerCase() === "none")) return "off";
  if (st.thinking === "on" || ctk.enable_thinking === true || (effort !== undefined && effort !== null && effort !== "")) return "on";
  return null;
}

/** The card's advice that matches how the test ran: the text mode for thinking on / off, else the first one. */
export function pickAdvice(sampling: SamplingAdvice[] | undefined, thinking: string | null): SamplingAdvice | null {
  const list = sampling ?? [];
  if (!list.length) return null;
  const text = (m: string) => /text|general|chat/i.test(m) || !/vl|vision|video|coding|webdev/i.test(m);
  const nonThinking = (m: string) => /non[- ]?thinking|instruct/i.test(m);
  const want = list.find((a) => text(a.mode) && (thinking === "on" ? /thinking/i.test(a.mode) && !nonThinking(a.mode) : nonThinking(a.mode)));
  return want ?? list[0];
}

export const ADVICE_KEYS: [keyof SamplingAdvice, string][] = [["temperature", "temperature"], ["top_p", "top_p"],
  ["top_k", "top_k"], ["min_p", "min_p"], ["presence_penalty", "presence penalty"], ["repetition_penalty", "repetition penalty"]];

/** Settings where the test differs from the card's advice: [label, card value, test value]. */
export function adviceDiff(advice: SamplingAdvice | null, used: Record<string, unknown> | null | undefined): [string, number, unknown][] {
  if (!advice) return [];
  return ADVICE_KEYS.flatMap(([k, label]) => {
    const card = advice[k];
    if (typeof card !== "number") return [];
    const mine = used?.[k as string];
    return mine === undefined || mine === null || Number(mine) !== card ? [[label, card, mine ?? "server default"]] : [];
  });
}

/** A number that counts up once when it first appears. */
export function useCountUp(target: number, ms = 1100): number {
  const [v, setV] = useState(0);
  useEffect(() => {
    let raf = 0;
    const t0 = performance.now();
    const step = (t: number) => {
      const p = Math.min(1, (t - t0) / ms);
      setV(target * (1 - Math.pow(1 - p, 3)));
      if (p < 1) raf = requestAnimationFrame(step);
    };
    raf = requestAnimationFrame(step);
    return () => cancelAnimationFrame(raf);
  }, [target, ms]);
  return v;
}

/** A horizontal bar that grows to `pct` once, with an explaining tooltip. */
export function GrowBar({ pct, color, tip, height = 14, marker }: { pct: number; color: string; tip: React.ReactNode; height?: number; marker?: number | null }) {
  const [w, setW] = useState(0);
  useEffect(() => { const id = setTimeout(() => setW(Math.max(0, Math.min(100, pct))), 80); return () => clearTimeout(id); }, [pct]);
  return (
    <Tooltip title={tip} block>
      <div className="growbar" style={{ height }}>
        <div className="growbar-fill" style={{ width: `${w}%`, background: color }} />
        {marker !== undefined && marker !== null && (
          <div className="growbar-marker" style={{ left: `${Math.max(0, Math.min(100, marker))}%` }} />
        )}
      </div>
    </Tooltip>
  );
}

/** The card's sampling advice next to what the test used: reference only, differences in amber. */
export function AdviceLine({ advice, used, url }: { advice: SamplingAdvice; used: Record<string, unknown> | null | undefined; url?: string | null }) {
  const diff = new Set(adviceDiff(advice, used).map(([label]) => label));
  return (
    <p className="text-sm muted mt-4">
      Model card ({advice.mode}):{" "}
      {ADVICE_KEYS.filter(([k]) => typeof advice[k] === "number").map(([k, label], i) => (
        <span key={k} className={diff.has(label) ? "c-warning fw-600" : undefined}>
          {i ? " · " : ""}{label} {String(advice[k])}
        </span>
      ))}
      {" "}— reference only, never applied.{url && <> <Link href={url}>Open card ↗</Link></>}
    </p>
  );
}



/* ===== FILE: src/components/common/BestSoFarChart.tsx ===== */
// Best-so-far curve (agreed design): each dot is one speed trial, labelled with what it tried; re-tests of the top
// configs are grey diamonds; the orange stepped line is the record. One plain sentence says what happened.
import { CartesianGrid, LabelList, Line, LineChart, ResponsiveContainer, Tooltip, XAxis, YAxis } from "recharts";
import type { Trial } from "../../api/jobs";
import { C, ChartLegend, TipBox, pctChange, signed, useAxis, useFirstAnimation, type LegendItem } from "./chartKit";
import { num } from "../../utils/format";

type Kind = "search" | "retest" | "failed";
export interface Point {
  n: number; label: string; full: string; value: number; kind: Kind;
  record: number; recordSet: boolean; recordTrial: number; prevRecord: number | null; of: number | null; gsm8k: number | null;
}

const METRIC = {
  tps_per_gpu: { unit: "tok/s per GPU", higher: true, get: (t: Trial) => t.tps_per_gpu },
  ttft: { unit: "ms TTFT p95", higher: false, get: (t: Trial) => t.ttft_p95_ms },
  tpot: { unit: "ms TPOT p95", higher: false, get: (t: Trial) => t.tpot_p95_ms },
} as const;
type MetricKey = keyof typeof METRIC;

/** What a trial tried, in a few words (the full reason is in the tooltip). */
export function shortLabel(t: Trial): string {
  if (t.phase === "retest") {
    const m = /trial (\d+)/.exec(t.planner_reason ?? "");
    return m ? `re-test #${m[1]}` : "re-test";
  }
  if (t.search_group === "start") return "start";
  const r = (t.planner_reason ?? "").replace(/\s*\([^)]*\)/g, "").replace(/\s+—.*$/, "").trim();
  if (/^recipe agent/i.test(r)) return "agent idea";
  return r || (t.search_group ?? `trial ${t.number}`);
}

export function retestOf(t: Trial): number | null {
  const m = t.phase === "retest" ? /trial (\d+)/.exec(t.planner_reason ?? "") : null;
  return m ? Number(m[1]) : null;
}

export function bestSoFarPoints(trials: Trial[], metric: string): Point[] {
  const M = METRIC[(metric in METRIC ? metric : "tps_per_gpu") as MetricKey];
  const better = (a: number, b: number) => (M.higher ? a > b : a < b);
  let record: number | null = null, recordTrial = 0;
  const out: Point[] = [];
  for (const t of trials) {
    if (t.phase !== "B" && t.phase !== "retest") continue;
    const v = M.get(t);
    if (v === null || v === undefined) continue;
    const kind: Kind = t.phase === "retest" ? "retest" : t.status === "fail" ? "failed" : "search";
    const prev = record;
    let set = false;
    if (kind === "search" && (record === null || better(v, record))) {
      record = v; recordTrial = t.number; set = true;
    }
    out.push({ n: t.number, label: shortLabel(t), full: t.planner_reason ?? "", value: v, kind,
               record: record ?? v, recordSet: set, recordTrial, prevRecord: prev, of: retestOf(t),
               gsm8k: t.accuracy_delta_pp });
  }
  return out;
}

/** One plain sentence: did anything beat the start, how many ideas were tried, did the re-tests agree. */
export function summary(points: Point[], metric: string, chosen?: number | null): string {
  const M = METRIC[(metric in METRIC ? metric : "tps_per_gpu") as MetricKey];
  const search = points.filter((p) => p.kind !== "retest");
  if (!search.length) return "";
  const start = search[0];
  const ideas = search.length - 1;
  const best = search.filter((p) => p.recordSet).slice(-1)[0] ?? start;
  const word = M.higher ? "fastest" : "best";
  let s = best.n === start.n
    ? `The start config stayed the ${word}: ${ideas} idea${ideas === 1 ? "" : "s"} tried, none ${M.higher ? "faster" : "better"}.`
    : `Best: trial ${best.n} (${best.label}) at ${num(best.value)} — ${signed(pctChange(best.value, start.value), 0)}% vs the start, `
      + `after ${ideas} idea${ideas === 1 ? "" : "s"}; ${search.filter((p) => p.recordSet).length - 1} set a new record.`;
  const pick = chosen !== undefined && chosen !== null ? points.find((p) => p.n === chosen && p.kind !== "retest") : undefined;
  if (pick && pick.n !== best.n) {
    // the final pick averages each top config over its two launches (search run + re-test)
    const twoRuns = (n: number) => {
      const first = points.find((p) => p.n === n && p.kind !== "retest");
      const again = points.find((p) => p.kind === "retest" && p.of === n);
      return first && again ? (first.value + again.value) / 2 : null;
    };
    const a = twoRuns(pick.n), r = twoRuns(best.n);
    const why = a !== null && r !== null
      ? (M.higher ? a >= r : a <= r)
        ? `it was ${M.higher ? "faster" : "better"} on average over its two launches (${num(a)} vs ${num(r)})`
        : `averaged over two launches it was within ${Math.abs(pctChange(a, r)).toFixed(1)}% of trial ${best.n} and is the simpler config`
      : "see the report checklist for why";
    s += ` The job picked trial ${pick.n} (${pick.label}) as the final config: ${why}.`;
  }
  const re = points.filter((p) => p.kind === "retest" && p.of !== null);
  const diffs = re.map((p) => {
    const orig = points.find((q) => q.n === p.of);
    return orig ? Math.abs(pctChange(p.value, orig.value)) : null;
  }).filter((x): x is number => x !== null);
  if (diffs.length)
    s += ` Re-tests matched their first run within ${Math.max(...diffs).toFixed(1)}%.`;
  return s;
}

function Dot(props: { cx?: number; cy?: number; payload?: Point; r?: number; surface: string; chosen?: number | null }) {
  const { cx, cy, payload: p, surface, chosen } = props;
  if (cx === undefined || cy === undefined || !p) return <g />;
  if (chosen === p.n && p.kind !== "retest")
    return (
      <g>
        <circle cx={cx} cy={cy} r={10} fill="none" stroke={C.orange} strokeWidth={2} />
        <circle cx={cx} cy={cy} r={5} fill={C.blue} stroke={surface} strokeWidth={2} />
      </g>
    );
  if (p.kind === "retest")
    return <rect x={cx - 5} y={cy - 5} width={10} height={10} fill={C.grey} stroke={surface} strokeWidth={1.5}
                 transform={`rotate(45 ${cx} ${cy})`} />;
  if (p.kind === "failed")
    return <circle cx={cx} cy={cy} r={5} fill={surface} stroke={C.red} strokeWidth={2} />;
  return <circle cx={cx} cy={cy} r={p.recordSet ? 6 : 5} fill={C.blue} stroke={surface} strokeWidth={2} />;
}

function Tick({ x, y, payload, points, maxChars: cap, ink, muted, width, visibleTicksCount }: {
  x?: number; y?: number; payload?: { value: number }; points: Point[]; maxChars: number; ink: string; muted: string;
  width?: number; visibleTicksCount?: number;
}) {
  const p = points.find((q) => q.n === payload?.value);
  if (x === undefined || y === undefined || !p) return <g />;
  // fit the label to the room each tick really has (about 6 px a character), not a guess from the point count
  const room = width && visibleTicksCount ? Math.floor(width / visibleTicksCount / 6.2) : cap;
  const maxChars = cap === 0 ? 0 : Math.min(22, room);
  const lab = p.label.length > maxChars ? `${p.label.slice(0, Math.max(1, maxChars - 1))}…` : p.label;
  return (
    <g transform={`translate(${x},${y + 4})`}>
      <text textAnchor="middle" fontSize={11} fill={ink} dy={8}>#{p.n}</text>
      {maxChars > 2 && <text textAnchor="middle" fontSize={10.5} fill={muted} dy={22}>{lab}</text>}
    </g>
  );
}

export default function BestSoFarChart({ trials, metric = "tps_per_gpu", height = 300, compact = false, chosen = null }: {
  trials: Trial[]; metric?: string; height?: number; compact?: boolean;
  chosen?: number | null;              // the trial the job picked as its final config (ringed)
}) {
  const ax = useAxis();
  const animate = useFirstAnimation();
  const M = METRIC[(metric in METRIC ? metric : "tps_per_gpu") as MetricKey];
  const points = bestSoFarPoints(trials, metric);
  if (!points.length) return null;
  const vals = points.flatMap((p) => [p.value, p.record]);
  const lo = Math.min(...vals), hi = Math.max(...vals), pad = Math.max((hi - lo) * 0.12, hi * 0.02);
  const domain = [Math.max(0, Math.floor((lo - pad) / 10) * 10), Math.ceil((hi + pad) / 10) * 10];
  const maxChars = compact ? 0 : 16;   // the tick narrows it to the room it has
  const legend: LegendItem[] = [
    { label: "Best so far (the record)", color: C.orange, shape: "line" },
    { label: "Speed trial", color: C.blue, shape: "dot" },
  ];
  if (chosen !== null && points.some((p) => p.n === chosen)) legend.push({ label: "Chosen config", color: C.orange, shape: "ring" });
  if (points.some((p) => p.kind === "retest")) legend.push({ label: "Re-test of a top config", color: C.grey, shape: "diamond" });
  if (points.some((p) => p.kind === "failed")) legend.push({ label: "Failed its GSM8K check", color: C.red, shape: "dot" });

  return (
    <div>
      {!compact && <ChartLegend items={legend} />}
      <ResponsiveContainer width="100%" height={height}>
        <LineChart data={points} margin={{ top: compact ? 8 : 22, right: 16, bottom: compact ? 0 : 18, left: 4 }}>
          <CartesianGrid {...ax.grid} />
          <XAxis dataKey="n" type="category" interval={0} axisLine={false} tickLine={false} height={compact ? 24 : 40}
                 tick={(p: object) => <Tick {...p} points={points} maxChars={maxChars} ink={ax.c.ink} muted={ax.c.muted} />} />
          <YAxis domain={domain} tick={ax.tick} axisLine={false} tickLine={false} width={56}
                 tickFormatter={(v: number) => num(v)} />
          <Tooltip cursor={{ stroke: ax.c.grid }} content={({ active, payload }) => {
            const p = active && payload?.length ? (payload[0].payload as Point) : null;
            if (!p) return null;
            const lines: string[] = [`${num(p.value)} ${M.unit}`];
            if (p.kind === "retest" && p.of !== null) {
              const orig = points.find((q) => q.n === p.of);
              if (orig) lines.push(`Second launch of #${p.of}: ${signed(pctChange(p.value, orig.value))}% vs its first run`);
            } else if (p.kind === "failed") {
              lines.push("Failed its GSM8K check — not counted for the record");
            } else if (p.prevRecord === null) {
              lines.push("Starting point — sets the first record");
            } else if (p.recordSet) {
              lines.push(`New record: ${signed(pctChange(p.value, p.prevRecord))}% vs the old one`);
            } else {
              const d = pctChange(p.value, p.record);
              lines.push(`${(M.higher ? d < 0 : d > 0) ? "Worse" : "Not better"}: ${signed(d)}% vs the record (#${p.recordTrial})`);
            }
            if (chosen === p.n && p.kind !== "retest") lines.push("The job's chosen config");
            if (p.gsm8k !== null && p.kind !== "retest") lines.push(`GSM8K ${signed(p.gsm8k)}%p vs base`);
            return <TipBox title={`#${p.n} · ${p.full || p.label}`} lines={lines} />;
          }} />
          <Line type="stepAfter" dataKey="record" stroke={C.orange} strokeWidth={2} dot={false} activeDot={false}
                isAnimationActive={animate} animationDuration={700} />
          <Line dataKey="value" stroke="none" isAnimationActive={animate} animationDuration={700}
                dot={(p: object) => {
                  const { key, ...rest } = p as { key?: string | number };   // React wants the key passed directly
                  return <Dot key={key} {...rest} surface={ax.c.surface} chosen={chosen} />;
                }}
                activeDot={{ r: 7, fill: C.blue, stroke: ax.c.surface, strokeWidth: 2 }}>
            {!compact && points.length <= 14 && (
              <LabelList dataKey="value" position="top" offset={10} fontSize={11} fill={ax.c.ink}
                         formatter={(v: number) => num(v)} />
            )}
          </Line>
        </LineChart>
      </ResponsiveContainer>
      {!compact && <p className="text-sm mt-8">{summary(points, metric, chosen)}</p>}
    </div>
  );
}



/* ===== FILE: src/components/common/GpuTiles.tsx ===== */
// The GPUs of a server, in words: what holds each one. "ours" comes live from the database; the rest from the
// server's last automatic check (processes traced to their container and start command).
import { useState } from "react";
import { Link, cx } from "../../ui";
import type { GpuReading, RunningTrial, Server } from "../../api/types";
import { phaseLabel } from "../../utils/format";

export type GpuState = "ours" | "other" | "idle" | "free";
const IDLE_AFTER_MIN = 5;          // a GPU holding a model with no work for this long counts as idle
const HOLD_GB = 1;                 // less memory than this in use: free

export interface GpuView {
  g: GpuReading;
  state: GpuState;
  forJobs: boolean;
  title: string;                   // model (or what we know)
  sub: string;                     // job · trial, container · port, idle for …
  trial?: RunningTrial;
  totalGb: number | null;
}

const minutesSince = (iso: string | null | undefined, now: number) =>
  iso ? Math.max(0, (now - Date.parse(iso)) / 60000) : 0;
export const ago = (min: number) =>
  min < 1 ? "just now" : min < 60 ? `${Math.round(min)} min` : `${Math.floor(min / 60)} h${min % 60 >= 1 && min < 600 ? ` ${Math.round(min % 60)} min` : ""}`;

/** One GPU in words and a state. Pure, so the rules can be tested apart from the drawing. */
export function viewOf(g: GpuReading, trials: RunningTrial[], allowed: Set<number> | null, fallbackTotal: number | null,
                       now: number): GpuView {
  const forJobs = allowed?.has(g.index) ?? true;
  const totalGb = g.memory_total_gb ?? fallbackTotal;
  const base = { g, forJobs, totalGb };
  const trial = trials.find((t) => t.gpus.includes(g.index));
  if (trial) {
    return { ...base, state: "ours", trial, title: trial.model_name, sub: `our job #${trial.job_id}` };
  }
  const procs = g.procs ?? [];
  const named = procs.find((p) => p.model) ?? procs.find((p) => p.container) ?? procs[0];
  if (procs.some((p) => p.ours)) {      // our container, but its trial is not running (a leftover being cleaned up)
    return { ...base, state: "ours", title: named?.model ?? "Our test server", sub: "our test, finishing" };
  }
  if (procs.length === 0 && (g.memory_used_gb ?? 0) < HOLD_GB) {
    return { ...base, state: "free", title: "Free", sub: "" };
  }
  const idleMin = minutesSince(g.idle_since, now);
  const title = named?.model ?? named?.container ?? "Unnamed program";
  const where = named?.container ? `${named.container}${named.port ? ` :${named.port}` : ""}` : named?.port ? `port ${named.port}` : "";
  if (g.idle_since && idleMin >= IDLE_AFTER_MIN) {
    return { ...base, state: "idle", title, sub: `idle ${ago(idleMin)}` };
  }
  return { ...base, state: "other", title, sub: where };
}

/** "0-3,6" → {0,1,2,3,6}; null when every GPU may be used (or the text cannot be read). */
export function allowedSet(text: string | undefined): Set<number> | null {
  const out = new Set<number>();
  for (const part of (text ?? "").replace(/\s/g, "").split(",")) {
    const m = /^(\d+)(?:-(\d+))?$/.exec(part);
    if (!m) { if (part) return null; continue; }
    for (let i = Number(m[1]); i <= Number(m[2] ?? m[1]); i++) out.add(i);
  }
  return out.size ? out : null;
}

/** One line of the list: a model (or program) and the GPUs it holds. */
export interface GpuGroup { key: string; state: GpuState; title: string; sub: string; trial?: RunningTrial; views: GpuView[] }

/** GPUs running the same thing become one line, in GPU order. Free GPUs are left out (they go in the footer). */
export function groupViews(views: GpuView[]): GpuGroup[] {
  const groups: GpuGroup[] = [];
  for (const v of views) {
    if (v.state === "free") continue;
    const key = v.trial ? `trial:${v.trial.trial_id}` : `${v.state}:${v.title}:${v.sub}`;
    const hit = groups.find((x) => x.key === key);
    if (hit) hit.views.push(v);
    else groups.push({ key, state: v.state, title: v.title, sub: v.sub, trial: v.trial, views: [v] });
  }
  return groups;
}

const list = (ns: number[]) => ns.join(", ");

export default function GpuTiles({ server, now = Date.now() }: { server: Server; now?: number }) {
  const c = server.last_check!;
  const [sel, setSel] = useState<string | null>(null);
  const allowed = allowedSet(server.allowed_gpus);
  const views = c.gpus.map((g) => viewOf(g, server.running_trials ?? [], allowed, c.gpu_memory_gb, now));
  const groups = groupViews(views);
  const all = views.map((v) => v.g.index);
  const free = views.filter((v) => v.state === "free" && v.forJobs).map((v) => v.g.index);
  const locked = views.filter((v) => !v.forJobs).map((v) => v.g.index);
  const footer = [
    free.length && (free.length === views.length ? `All ${views.length} GPUs free` : `GPU ${list(free)} free`),
    locked.length && `GPU ${list(locked)} not for jobs`,
  ].filter(Boolean).join(" · ");

  return (
    <div className="gpu-list">
      {groups.map((gr) => {
        const mine = new Set(gr.views.map((v) => v.g.index));
        const open = sel === gr.key;
        return (
          <div key={gr.key} className="gpu-row">
            <button type="button" className="gpu-row-btn" onClick={() => setSel(open ? null : gr.key)}
              aria-expanded={open} aria-label={`${gr.title} on GPU ${list([...mine])}`}>
              <span className="gpu-squares" aria-hidden>
                {all.map((i) => <span key={i} className={cx("gpu-sq", mine.has(i) && gr.state)} />)}
              </span>
              <span className="grow minw0" style={{ overflowWrap: "anywhere" }}>
                <span className="text-sm fw-700" style={{ display: "block", lineHeight: 1.35 }}>{gr.title}</span>
                {gr.sub && <span className={cx("text-xs gpu-sub", gr.state)} style={{ display: "block" }}>{gr.sub}</span>}
              </span>
              <span className="text-xs muted nowrap">GPU {list([...mine])}</span>
            </button>
            {open && <GroupDetail gr={gr} />}
          </div>
        );
      })}
      {footer && <div className={cx("text-xs muted gpu-foot", groups.length > 0 && "has-rule")}>{footer}</div>}
    </div>
  );
}

function GroupDetail({ gr }: { gr: GpuGroup }) {
  const seen = new Set<string>();
  const procs = gr.views.flatMap((v) => v.g.procs ?? []).filter((p) => {
    const k = `${p.pid}:${p.container}`;
    if (seen.has(k)) return false;
    seen.add(k);
    return true;
  });
  return (
    <div className="gpu-detail">
      {gr.trial && (
        <p className="text-sm muted">
          Job #{gr.trial.job_id}, trial {gr.trial.trial_number} ({phaseLabel(gr.trial.phase)}) ·{" "}
          <Link to={`/trials/${gr.trial.trial_id}`}>Open trial</Link>
        </p>
      )}
      {!gr.trial && procs.map((p, i) => (
        <p key={i} className="text-sm muted">
          {p.container ? `Container ${p.container}` : "Process outside Docker"}{p.port ? ` · port ${p.port}` : ""}
          {p.pid ? ` · process ${p.pid}` : ""}{p.image ? ` · ${p.image}` : ""}
        </p>
      ))}
      {!gr.trial && procs.length === 0 && (
        <p className="text-sm muted">Memory is in use by a process we cannot see (another user's, or outside Docker without access).</p>
      )}
      {gr.views.map((v) => (
        <div key={v.g.index} className="text-xs faint num">
          GPU {v.g.index} · {v.g.util_pct != null ? `${v.g.util_pct}% busy` : "busy % not read"} ·{" "}
          {v.totalGb ? `${Math.round(v.g.memory_used_gb ?? 0)} of ${Math.round(v.totalGb)} GB` : `${Math.round(v.g.memory_used_gb ?? 0)} GB used`}
          {v.g.temp_c != null ? ` · ${v.g.temp_c} °C` : ""}{v.forJobs ? "" : " · not for jobs"}
        </div>
      ))}
    </div>
  );
}



/* ===== FILE: src/components/common/ServerLog.tsx ===== */
// Live progress of a trial's server: one plain sentence ("Preparing CUDA graphs (12 of 52)") and the last lines
// of its log. Before this the page said only "running": a 20-minute start looked the same as a hang.
import { useEffect, useRef, useState } from "react";
import { Badge, Button, Card, CardBody, CardHeader, cx } from "../../ui";
import { CheckIcon, CopyIcon } from "../../ui/icons";
import type { Trial } from "../../api/jobs";

const STALE_S = 60;   // the worker reads the log every 10 s; much older means no news

function ago(iso: string | null | undefined, now: number): number | null {
  return iso ? Math.max(0, Math.round((now - new Date(iso).getTime()) / 1000)) : null;
}

function agoText(s: number): string {
  return s < 90 ? `${s} s ago` : `${Math.round(s / 60)} min ago`;
}

function useNow(everyMs = 5000): number {
  const [now, setNow] = useState(Date.now());
  useEffect(() => {
    const id = setInterval(() => setNow(Date.now()), everyMs);
    return () => clearInterval(id);
  }, [everyMs]);
  return now;
}

// The steps a trial goes through, in order. "ready" sits between CUDA graphs and GSM8K.
const STEPS: [string, string[]][] = [
  ["Start", ["starting"]], ["Weights", ["weights"]], ["CUDA graphs", ["graphs"]],
  ["GSM8K", ["ready", "gsm8k"]], ["Speed test", ["bench"]],
];

/** Start · Weights · CUDA graphs · GSM8K · Speed test, with the current step marked. Not shown on an error. */
function StageStrip({ stage }: { stage: string | null | undefined }) {
  const at = STEPS.findIndex(([, keys]) => keys.includes(stage ?? ""));
  if (at < 0) return null;
  return (
    <div className="live-steps">
      {STEPS.map(([label], i) => (
        <span key={label} className={cx("live-step", i === at && "is-now", i < at && "is-done")}>{label}</span>
      ))}
    </div>
  );
}

/** "Trial 3: Preparing CUDA graphs (12 of 52) · updated 8 s ago" for a running trial. */
export function LiveLine({ trial, showTrial = false, className }: { trial: Trial; showTrial?: boolean; className?: string }) {
  const now = useNow();
  if (trial.status !== "running" || !trial.live_text) return null;
  const s = ago(trial.live_at, now);
  const stale = s !== null && s > STALE_S;
  const error = trial.live_stage === "error";
  return (
    <div className={cx("live-line", className)}>
      <div className="row wrap" style={{ gap: 8, rowGap: 4, alignItems: "center" }}>
        <Badge tone={error ? "error" : "success"} size="sm" variant="solid">LIVE</Badge>
        <span className="text-sm fw-600">{showTrial ? `Trial ${trial.number}: ` : ""}{trial.live_text}</span>
        {s !== null && (
          <span className={cx("text-xs", stale ? "c-warning" : "muted")}>
            {stale ? `no news for ${agoText(s)}` : `updated ${agoText(s)}`}
          </span>
        )}
      </div>
      {!error && <StageStrip stage={trial.live_stage} />}
      {!error && <div className="live-bar" aria-hidden><span /></div>}
    </div>
  );
}

const ERROR = /Traceback|Error\b|Error:|OutOfMemory|out of memory|FAILED|\bfatal\b/i;
const WARN = /\bWARNING\b|\bWarning\b/;

/** The last server log lines: errors red, warnings amber; follows the end unless you scroll up. */
export function ServerLog({ text, logPath, live, className }: {
  text: string | null | undefined; logPath: string | null; live: boolean; className?: string;
}) {
  const box = useRef<HTMLPreElement>(null);
  const [follow, setFollow] = useState(true);
  const [copied, setCopied] = useState(false);
  useEffect(() => {
    if (follow && box.current) box.current.scrollTop = box.current.scrollHeight;
  }, [text, follow]);
  if (!text) return null;
  const lines = text.split("\n");
  return (
    <Card className={className}><CardBody>
      <CardHeader title={<span className="row" style={{ gap: 8, alignItems: "center" }}>Server log{live && <Badge tone="success" size="sm" variant="solid">LIVE</Badge>}</span>}
        right={<div className="row" style={{ gap: 6 }}>
          {!follow && <Button size="sm" onClick={() => setFollow(true)}>↓ Jump to latest</Button>}
          <Button size="sm" variant="outline" startIcon={copied ? <CheckIcon size={14} /> : <CopyIcon size={14} />} onClick={() => {
            navigator.clipboard?.writeText(text).then(() => { setCopied(true); setTimeout(() => setCopied(false), 1500); });
          }}>{copied ? "Copied" : "Copy"}</Button>
        </div>} />
      <pre ref={box} className="codebox dark server-log"
        onScroll={(e) => {
          const el = e.currentTarget;
          setFollow(el.scrollHeight - el.scrollTop - el.clientHeight < 24);
        }}>
        {lines.map((ln, i) => (
          <span key={i} className={ERROR.test(ln) ? "log-err" : WARN.test(ln) ? "log-warn" : undefined}>{ln}</span>
        ))}
      </pre>
      <p className="text-xs muted mt-8">
        Last {lines.length} lines{live ? ", refreshed while the trial runs" : ""}
        {logPath ? <>. Full log on the GPU server: <span className="mono">{logPath}</span></> : ""}
      </p>
    </CardBody></Card>
  );
}



/* ===== FILE: src/pages/Dashboard/DashboardPage.tsx ===== */
import { useNavigate } from "react-router-dom";
import { useQuery } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, CardBody, CardHeader, Col, Empty, Grid, Link, Row, Stack, Table } from "../../ui";
import { AddCircleIcon, ArrowRightIcon, BoltIcon, CheckCircleIcon, ClockIcon, ExternalIcon, GaugeIcon, ListIcon, PlayCircleIcon, ServerIcon, TrophyIcon, VerifiedIcon } from "../../ui/icons";
import { useMe } from "../../hooks/useAuth";
import { get } from "../../api/client";
import type { Job, JobDetail, MetricsSummary } from "../../api/jobs";
import type { Server, SettingsSection } from "../../api/types";
import { StatusChip, VerdictChip } from "../../components/common/Chips";
import JobStepper from "../../components/common/JobStepper";
import StaleJobWarning from "../../components/common/StaleJobWarning";
import BestSoFarChart, { bestSoFarPoints } from "../../components/common/BestSoFarChart";
import { StatRow, StatTile, type Tone } from "../../components/common/chartKit";
import { duration, num, ppCheck, serverLabel } from "../../utils/format";
import GpuTiles from "../../components/common/GpuTiles";

const tone = (v: number | null | undefined, target: number, below: Tone = "warn"): Tone =>
  v === null || v === undefined ? "neutral" : v >= target ? "good" : below;
const vsTarget = (v: number | null | undefined, target: number, unit = "") =>
  `target ${target}${unit}${v === null || v === undefined ? "" : v >= target ? " · on target" : " · below"}`;

function RunningJob({ job }: { job: Job }) {
  const { data } = useQuery({ queryKey: ["job", job.id], queryFn: () => get<JobDetail>(`/jobs/${job.id}`), refetchInterval: 10_000 });
  const curve = bestSoFarPoints(data?.trials ?? [], data?.goal?.metric ?? "tps_per_gpu");
  const gain = job.best?.tps_per_gpu && job.start_tps_per_gpu ? Math.round((job.best.tps_per_gpu / job.start_tps_per_gpu - 1) * 100) : null;
  return (
    <Card className="h100"><CardBody>
      <CardHeader title="Running job" icon={<PlayCircleIcon size={19} />} sub="Live progress and the best result so far"
        right={<Link to={`/jobs/${job.id}`} className="row text-sm" style={{ gap: 4 }}>Open <ArrowRightIcon size={14} /></Link>} />
      <Row gap={8} wrap>
        <span className="text-sm fw-600">#{job.id} · {job.model_name}</span>
        <StatusChip status={job.status} />
        <span className="text-xs muted">{job.server_name} · {duration(job.started_at)}</span>
      </Row>
      <JobStepper job={job} compact />
      <StaleJobWarning job={job} />
      <p className="text-sm muted">
        Best so far: <b className="num" style={{ color: "var(--text)" }}>{num(job.best?.tps_per_gpu)} tok/s/GPU</b>{job.best ? ` (trial ${job.best.trial_number})` : ""}
        {gain !== null ? <> · <span className="c-success fw-600">+{gain}%</span> vs start</> : ""}{job.best ? ` · GSM8K ${ppCheck(job.best.accuracy_delta_pp, job.best.accuracy_mode)}` : ""}
      </p>
      {curve.length > 1 && data && (
        <div className="mt-12">
          <BestSoFarChart trials={data.trials} metric={data.goal?.metric ?? "tps_per_gpu"} height={170} compact />
        </div>
      )}
    </CardBody></Card>
  );
}

export default function DashboardPage() {
  const navigate = useNavigate();
  const { data: m } = useQuery({ queryKey: ["summary"], queryFn: () => get<MetricsSummary>("/metrics/summary"), refetchInterval: 60_000 });
  const { data: jobs } = useQuery({ queryKey: ["jobs", "all"], queryFn: () => get<Job[]>("/jobs?status=all"), refetchInterval: 10_000 });
  // the worker re-checks every server every 2–10 min (Settings → GPU servers); reading the result is cheap
  const { data: servers, error } = useQuery({ queryKey: ["servers"], queryFn: () => get<Server[]>("/settings/servers"), refetchInterval: 30_000 });
  const { data: checks } = useQuery({ queryKey: ["settings", "server_checks"], queryFn: () => get<SettingsSection>("/settings/server_checks") });
  const every = Number(checks?.check_every_minutes ?? 2);
  const running = jobs?.find((j) => j.status === "running" || j.status === "preparing");
  const queued = (jobs ?? []).filter((j) => j.status === "queued");
  const recent = (jobs ?? []).filter((j) => ["done", "partial", "alerted", "failed"].includes(j.status)).slice(0, 5);

  const { data: me } = useMe();
  const hour = new Date().getHours();
  const greeting = hour < 12 ? "Good morning" : hour < 18 ? "Good afternoon" : "Good evening";
  const name = (me?.display_name || me?.username || "").split(" ")[0];

  return (
    <div>
      <section className="welcome">
        <div className="welcome-text">
          <div className="eyebrow">Overview</div>
          <h2>{greeting}{name ? `, ${name}` : ""}</h2>
          <p>
            {running ? <>Job <b>#{running.id} · {running.model_name}</b> is {running.status}.</> : "No job is running right now."}
            {" "}{queued.length > 0 ? `${queued.length} waiting in the queue.` : "The queue is empty."}
          </p>
        </div>
        <Row gap={10} wrap>
          <Button variant="solid" size="lg" to="/submit" startIcon={<AddCircleIcon size={17} />}>Submit job</Button>
          <Button variant="outline" size="lg" to="/jobs" startIcon={<ListIcon size={17} />}>View jobs</Button>
        </Row>
      </section>

      <StatRow>
        <StatTile icon={<GaugeIcon size={17} />} label="GPU utilization · this week" value={m?.gpu_util_pct != null ? `${m.gpu_util_pct}%` : "—"}
          tone={tone(m?.gpu_util_pct, m?.gpu_util_target ?? 70, "bad")} note={vsTarget(m?.gpu_util_pct, m?.gpu_util_target ?? 70, "%")} />
        <StatTile icon={<BoltIcon size={17} />} label="MFU · this week" value={m?.mfu_pct != null ? `${m.mfu_pct}%` : "—"}
          note={m?.mfu_pct != null ? "of peak compute, while serving" : "needs the GPU peak (Settings → Utilization)"} />
        <StatTile icon={<ClockIcon size={17} />} label="Tokens a day · this week" value={m?.daily_tokens_m != null ? `${m.daily_tokens_m} M` : "—"}
          note="average of the days with jobs" />
        <StatTile icon={<VerifiedIcon size={17} />} label="Models validated · this month" value={m ? String(m.models_validated) : "—"}
          tone={tone(m?.models_validated, m?.models_validated_target ?? 2)}
          note={`target ≥ ${m?.models_validated_target ?? 2}${m?.models_conditional ? ` · ${m.models_conditional} conditional not counted` : ""}`} />
        <StatTile icon={<CheckCircleIcon size={17} />} label="Job completion · this week" value={m?.job_completion_pct != null ? `${m.job_completion_pct}%` : "—"}
          tone={tone(m?.job_completion_pct, m?.job_completion_target ?? 90)}
          note={`${vsTarget(m?.job_completion_pct, m?.job_completion_target ?? 90, "%")}${m?.input_mistakes ? ` · ${m.input_mistakes} input mistake${m.input_mistakes === 1 ? "" : "s"} not counted` : ""}`} />
      </StatRow>

      <Grid>
        <Col xs={12} md={7}>
          {running ? <RunningJob job={running} /> : (
            <Card className="h100"><CardBody>
              <CardHeader title="Running job" icon={<PlayCircleIcon size={19} />} sub="Live progress and the best result so far" />
              <Empty style={{ padding: "40px 16px" }}>
                <div className="stack" style={{ alignItems: "center", gap: 12 }}>
                  <span>No job is running.</span>
                  <Button variant="solid" to="/submit" startIcon={<AddCircleIcon size={16} />}>Submit job</Button>
                </div>
              </Empty>
            </CardBody></Card>
          )}
        </Col>
        <Col xs={12} md={5}>
          <Stack gap={16}>
            {error && <Alert tone="error">{(error as Error).message}</Alert>}
            {(servers ?? []).map((s) => {
              const c = s.last_check;
              return (
                <Card key={s.id}><CardBody>
                  <Row gap={10} wrap className="mb-12">
                    <span className="server-ico"><ServerIcon size={18} /></span>
                    <div className="title grow">{serverLabel(s)}</div>
                    <Badge variant="outline" label={s.role} />
                    {c && <Badge tone={c.ok ? "success" : "warning"} label={c.ok ? "Healthy" : "Needs attention"} />}
                  </Row>
                  {c ? (
                    <>
                      {c.gpu_count > 0 && <p className="text-sm muted">{c.gpu_count} GPUs{c.gpu_memory_gb ? ` · ${c.gpu_memory_gb} GB each` : ""} · driver {c.driver} · CUDA {c.cuda}{c.disk ? ` · ${c.disk.free_tb} TB free` : ""}</p>}
                      {!c.ok && (c.errors ?? []).map((e) => <p key={e} className="text-sm c-warning">{e}</p>)}
                      {s.last_check_at && <p className="text-xs faint">Updated {duration(s.last_check_at)} ago</p>}
                      {c.gpus.length > 0 && <GpuTiles server={s} />}
                    </>
                  ) : <p className="text-sm muted">
                    {s.role === "disabled" ? "Disabled — not checked." : `Waiting for the first automatic check (every ${every} min).`}
                  </p>}
                  <Row gap={4} className="mt-12" style={{ marginLeft: -10 }}>
                    <Button size="sm" to="/settings">Settings</Button>
                    {s.grafana_url && <Button size="sm" href={s.grafana_url} target="_blank" rel="noopener" endIcon={<ExternalIcon size={13} />}>Open Grafana</Button>}
                  </Row>
                </CardBody></Card>
              );
            })}
          </Stack>
        </Col>

        <Col xs={12} md={5}>
          <Card className="h100"><CardBody>
            <CardHeader title="Queue" icon={<ClockIcon size={19} />} iconTone="sky" sub="Jobs waiting for a GPU server" right={queued.length > 0 ? <Badge label={`${queued.length} waiting`} /> : undefined} />
            {queued.length === 0 ? <p className="text-sm muted">Nothing waiting.</p> : (
              <Table dense hover>
                <thead><tr><th>#</th><th>Model</th><th>Waiting</th></tr></thead>
                <tbody>{queued.map((j) => (
                  <tr key={j.id} onClick={() => navigate(`/jobs/${j.id}`)}>
                    <td className="muted num">{j.id}</td><td className="fw-500">{j.model_name}</td><td className="muted nowrap">{duration(j.created_at)}</td>
                  </tr>
                ))}</tbody>
              </Table>
            )}
          </CardBody></Card>
        </Col>
        <Col xs={12} md={7}>
          <Card className="h100"><CardBody>
            <CardHeader title="Recent results" icon={<TrophyIcon size={19} />} iconTone="gold" sub="The latest finished evaluations" right={<Link to="/jobs" className="text-sm">All jobs</Link>} />
            {recent.length === 0 ? <p className="text-sm muted">No finished jobs yet.</p> : (
              <Table dense hover>
                <thead><tr><th>#</th><th>Model</th><th className="right">Best tok/s/GPU</th><th>Verdict</th></tr></thead>
                <tbody>{recent.map((j) => (
                  <tr key={j.id} onClick={() => navigate(`/jobs/${j.id}`)}>
                    <td className="muted num">{j.id}</td><td className="fw-500">{j.model_name}</td><td className="right num fw-600">{j.verdict === "hold" ? <span className="muted fw-500" title="The job ended on Hold: its fastest config did not pass the checks">none passed</span> : num(j.best?.tps_per_gpu)}</td>
                    <td>{j.verdict ? <VerdictChip verdict={j.verdict} /> : <StatusChip status={j.status} />}</td>
                  </tr>
                ))}</tbody>
              </Table>
            )}
          </CardBody></Card>
        </Col>
      </Grid>
    </div>
  );
}



/* ===== FILE: src/pages/Explorer/ExplorerPage.tsx ===== */
import { useState } from "react";
import { useNavigate } from "react-router-dom";
import { useQuery } from "@tanstack/react-query";
import { Alert, Button, Card, CardBody, Col, Grid, Link, Loading, Select, Table, TextField, Tooltip } from "../../ui";
import { ExploreIcon, SearchIcon } from "../../ui/icons";
import { get } from "../../api/client";
import type { ExplorerRow } from "../../api/jobs";
import { SourceChip, StatusChip } from "../../components/common/Chips";
import { dateTime, num, phaseLabel, ppCheck } from "../../utils/format";

/** Up to two letters for the model badge: "Llama-3.1-70B" → "LL", "Qwen2.5-32B" → "QW". */
const initials = (name: string) => {
  const words = name.replace(/[^A-Za-z0-9]+/g, " ").trim().split(" ");
  const two = words.length > 1 && /^[A-Za-z]/.test(words[1]) ? words[0][0] + words[1][0] : name.replace(/[^A-Za-z]/g, "").slice(0, 2);
  return two.toUpperCase() || "?";
};

const SHOWN = 6;   // tags per row; the full list shows on hover

function settingsText(config: Record<string, unknown>) {
  return Object.entries(config).map(([k, v]) => `${k}=${typeof v === "object" ? JSON.stringify(v) : v}`).join("\n");
}

/** A trial's settings as small tags: "tp 4", "kv_cache_dtype fp8_e4m3", "enable_dp_attention" (true). */
function SettingTags({ config }: { config: Record<string, unknown> }) {
  const items = Object.entries(config).filter(([, v]) => v !== null && v !== false && v !== undefined);
  return (
    <div className="rt-chips">
      {items.slice(0, SHOWN).map(([k, v]) => (
        <span key={k} className="rt-chip mono">{v === true ? k : <>{k} <b>{typeof v === "object" ? JSON.stringify(v) : String(v)}</b></>}</span>
      ))}
      {items.length > SHOWN && <span className="rt-chip more">+{items.length - SHOWN}</span>}
    </div>
  );
}

const PARAMS = ["", "tp", "dp", "ep", "speculative_algorithm", "speculative_num_steps", "kv_cache_dtype", "weights",
  "mem_fraction_static", "cuda_graph_max_bs", "attention_backend", "enable_dp_attention"];

export default function ExplorerPage() {
  const [form, setForm] = useState({ model: "", param: "", value: "", source: "" });
  const [query, setQuery] = useState(form);
  const navigate = useNavigate();
  const qs = new URLSearchParams(Object.entries(query).filter(([, v]) => v)).toString();
  const { data, isLoading, error } = useQuery({ queryKey: ["explorer", qs], queryFn: () => get<ExplorerRow[]>(`/trials/search?${qs}`) });
  const set = (k: keyof typeof form) => (e: { target: { value: string } }) => setForm((f) => ({ ...f, [k]: e.target.value }));

  return (
    <div>
      <Card className="mb-16">
        <CardBody as="form" onSubmit={(e) => { e.preventDefault(); setQuery(form); }}>
          <Grid gap={14} style={{ alignItems: "end" }}>
            <Col xs={12} sm={6} md={3}><TextField label="Model contains" placeholder="e.g. qwen" value={form.model} onChange={set("model")} /></Col>
            <Col xs={12} sm={6} md={3}>
              <Select label="Parameter" value={form.param} onChange={set("param")}
                options={PARAMS.map((p) => ({ value: p, label: p || "Any" }))} />
            </Col>
            <Col xs={12} sm={6} md={2}><TextField label="Value" value={form.value} onChange={set("value")} disabled={!form.param} /></Col>
            <Col xs={12} sm={6} md={2}>
              <Select label="Source" value={form.source} onChange={set("source")}
                options={["", "cookbook", "agent", "planner", "profile", "user", "reused"].map((s) => ({ value: s, label: s || "Any" }))} />
            </Col>
            <Col xs={12} md={2}><Button type="submit" variant="solid" fullWidth startIcon={<SearchIcon size={16} />}>Search</Button></Col>
          </Grid>
        </CardBody>
      </Card>
      {isLoading && <Loading />}
      {error && <Alert tone="error">{(error as Error).message}</Alert>}
      {data && (
        <Card className="rt-card">
          <div className="rt-head">
            <span className="card-ico"><ExploreIcon size={18} /></span>
            <div className="grow minw0">
              <div className="rt-title">Trials</div>
              <div className="text-xs muted">{data.length} {data.length === 1 ? "trial" : "trials"} match · click a row to open the trial</div>
            </div>
          </div>
          <Table hover className="rt">
            <thead><tr><th>Model</th><th>Phase</th><th>Key settings</th><th>Source</th><th className="right">tok/s/GPU</th><th className="right">GSM8K vs base</th><th>Status</th><th className="right">Finished</th></tr></thead>
            <tbody>
              {data.map((r, i) => {
                const [date, time] = dateTime(r.finished_at).split(", ");
                return (
                  <tr key={r.trial_id} onClick={() => navigate(`/trials/${r.trial_id}`)} style={{ animationDelay: `${Math.min(i, 12) * 0.03}s` }}>
                    <td>
                      <div className="rt-fam">
                        <span className="rt-mono">{initials(r.model_name)}</span>
                        <div className="minw0">
                          <div className="rt-name truncate" title={r.model_name} style={{ maxWidth: 200 }}>{r.model_name}</div>
                          <div className="rt-sub num">Job #{r.job_id} · trial {r.trial_number}</div>
                        </div>
                      </div>
                    </td>
                    <td><span className="rt-chip">{phaseLabel(r.phase)}</span></td>
                    <td style={{ maxWidth: 440 }} title={settingsText(r.config)}><SettingTags config={r.config} /></td>
                    <td style={{ maxWidth: 240 }}><SourceChip source={r.source} /><AgentSource s={r.agent_source} /></td>
                    <td className="right"><span className="rt-big num">{num(r.tps_per_gpu)}</span></td>
                    <td className="right nowrap num fw-600">{ppCheck(r.accuracy_delta_pp, r.accuracy_mode)}</td>
                    <td><StatusChip status={r.status} /></td>
                    <td className="right"><div className="rt-date">{date}</div>{time && <div className="rt-sub">{time}</div>}</td>
                  </tr>
                );
              })}
              {data.length === 0 && <tr><td colSpan={8} className="tc muted" style={{ padding: 32 }}>No trials match.</td></tr>}
            </tbody>
          </Table>
        </Card>
      )}
      <p className="text-sm muted mt-12">
        Every trial of every job is kept. The Parameter Planner uses the same history to start new jobs from values that worked before.
      </p>
    </div>
  );
}

/** A recipe-agent idea: where it came from (page kind and title, a link to open it), the quote on hover. */
function AgentSource({ s }: { s: ExplorerRow["agent_source"] }) {
  if (!s) return null;
  const text = `${s.kind}${s.title ? `: ${s.title}` : ""}`;
  const body = s.url
    ? <Link href={s.url} external onClick={(e) => e.stopPropagation()}>{text} ↗</Link>
    : text;
  const line = <div className="text-xs muted truncate mt-4" style={{ maxWidth: 220 }}>{body}</div>;
  return s.quote ? <Tooltip title={`“${s.quote}”`} block>{line}</Tooltip> : line;
}



/* ===== FILE: src/pages/Jobs/AccuracySampling.tsx ===== */
// Overview: this job's GSM8K next to the same model's GSM8K at other sampling settings (earlier jobs), against
// the target, with the maker's sampling advice from the model card for reference. It answers "did the sampling
// settings cost accuracy?" — e.g. the card's chat settings (temperature 1.0, presence penalty 2.0) vs ours (0, 0).
import { Badge, Card, CardBody, Link, useUp } from "../../ui";
import { InfoIcon } from "../../ui/icons";
import type { JobDetail, SamplingRun } from "../../api/jobs";
import { C, ChartTitle } from "../../components/common/chartKit";
import { GrowBar, adviceDiff, cardOf, pickAdvice, useAgentRuns, useCountUp } from "../../components/agent/modelCard";
import { accPct } from "../../utils/format";

const fmt = (v: number | null) => (v === null ? "default" : String(+v.toFixed(2)));
const settingsText = (r: SamplingRun) => `temp ${fmt(r.temperature)} · presence ${fmt(r.presence_penalty)}${r.top_k !== null ? ` · top-k ${r.top_k}` : ""}`;

export default function AccuracySampling({ job }: { job: JobDetail }) {
  const { data: runs } = useAgentRuns(job.id);
  const rows = job.accuracy_by_sampling ?? [];
  const mine = rows.find((r) => r.this_job) ?? null;
  const card = cardOf(runs);
  const ev = job.eval_settings ?? {};
  // how this job's test actually ran (a profile can turn thinking on while the form says "model default")
  const advice = pickAdvice(card?.sampling, mine?.thinking ?? (ev.thinking === "on" ? "on" : "off"));
  const shown = useCountUp(mine?.accuracy ?? 0);
  const wide = useUp("md");
  if (!mine) return null;

  const base = job.base_accuracy;
  const trial = job.trials.find((t) => t.number === mine.trial_number);
  const passed = trial?.status === "pass";
  const used = { temperature: mine.temperature, presence_penalty: mine.presence_penalty, ...(mine.top_k !== null ? { top_k: mine.top_k } : {}) };
  const diff = adviceDiff(advice, used).filter(([label]) => ["temperature", "presence penalty", "top_k"].includes(label)
    && (label !== "top_k" || mine.top_k !== null));
  const cardRun = advice ? rows.find((r) => !r.this_job && r.temperature === (advice.temperature ?? null)
    && r.presence_penalty === (advice.presence_penalty ?? null)) : undefined;
  const values = [...rows.map((r) => r.accuracy), base];
  const lo = Math.max(0, Math.floor(Math.min(...values) - 8)), hi = Math.min(100, Math.ceil(Math.max(...values) + 4));
  const at = (v: number) => ((v - lo) / (hi - lo || 1)) * 100;

  return (
    <Card><CardBody>
      <ChartTitle title="Accuracy and sampling settings"
        sub="This job's first full GSM8K next to the same model at other sampling settings (earlier jobs). Dashed line = the target." />
      <div style={{ display: "grid", gridTemplateColumns: wide ? "220px minmax(0,1fr)" : "1fr", gap: 24, alignItems: "center", marginTop: 8 }}>
        <div>
          <div className="row" style={{ gap: 10, alignItems: "baseline" }}>
            <span className="num" style={{ fontFamily: "var(--font-display)", fontSize: 38, fontWeight: 650, letterSpacing: "-0.03em", lineHeight: 1.1 }}>{shown.toFixed(1)}%</span>
            {trial && <Badge label={passed ? "Pass" : trial.status === "fail" ? "Below target" : trial.status}
              tone={passed ? "success" : trial.status === "fail" ? "error" : "neutral"} />}
          </div>
          <p className="text-sm muted mt-4">
            GSM8K · target {base}% · {mine.accuracy >= base ? "+" : "−"}{Math.abs(mine.accuracy - base).toFixed(1)}%p
          </p>
          <p className="text-sm muted">{settingsText(mine)}</p>
        </div>
        <div style={{ display: "grid", gridTemplateColumns: "minmax(110px,170px) minmax(0,1fr) 56px", gap: "12px 14px", alignItems: "center" }}>
          {rows.map((r) => {
            const good = r.this_job ? passed : r.accuracy >= base;
            const isCard = cardRun && r.job_id === cardRun.job_id;
            return (
              <div key={r.job_id} className="contents">
                <div className="minw0">
                  <div className={`text-sm truncate ${r.this_job ? "fw-700" : ""}`}>
                    {r.this_job ? "This test" : <Link to={`/jobs/${r.job_id}`}>Job #{r.job_id}</Link>}
                    {isCard && <Badge size="sm" variant="outline" label="card's settings" className="ml-8" />}
                  </div>
                  <div className="text-xs muted truncate">{settingsText(r)}</div>
                </div>
                <GrowBar pct={at(r.accuracy)} color={good ? C.aqua : C.orange} marker={at(base)} height={10}
                  tip={`${r.this_job ? "This job" : `Job #${r.job_id}`}, trial ${r.trial_number} · GSM8K ${accPct(r.accuracy)} · ${settingsText(r)}`} />
                <div className={`text-sm right num ${r.this_job ? "fw-700" : ""}`}>{accPct(r.accuracy)}</div>
              </div>
            );
          })}
        </div>
      </div>
      {advice && (diff.length ? (
        <div className="alert alert-warning mt-16">
          <InfoIcon size={18} className="alert-icon" />
          <div className="alert-body">
            The model card suggests {diff.map(([label, v]) => `${label} ${v}`).join(", ")} ({advice.mode.toLowerCase()}).
            {cardRun ? ` With those settings this model scored ${accPct(cardRun.accuracy)} on GSM8K (job #${cardRun.job_id}).` : ""}
            {" "}This test keeps its own settings; the card's advice is shown for reference, never applied.
            {card?.url && <> <Link href={card.url}>Open card ↗</Link></>}
          </div>
        </div>
      ) : (
        <p className="text-sm muted mt-12">
          This test's temperature and presence penalty match the model card's advice ({advice.mode.toLowerCase()}).
        </p>
      ))}
    </CardBody></Card>
  );
}



/* ===== FILE: src/pages/Jobs/AgentHighlights.tsx ===== */
// Agent tab, top of the newest run: what the agent's ideas did, in one glance — the headline with the speed gain
// and two bars, one card per command from the maker's model card, and where the ideas came from. The step-by-step
// log below stays exactly as it was.
import { Badge, Link, cx, useUp, type Tone as BadgeTone } from "../../ui";
import {
  ArticleIcon, BuildIcon, ChevronRightIcon, ColumnsIcon, GitHubIcon, LightbulbIcon, MemoryIcon, RocketIcon, TuneIcon,
  VerifiedIcon,
} from "../../ui/icons";
import type { AgentCandidate, AgentRun, JobDetail, Trial } from "../../api/jobs";
import { C } from "../../components/common/chartKit";
import { GrowBar, cardOf, fromCard, isKept, useCountUp } from "../../components/agent/modelCard";
import { num, ppCheck } from "../../utils/format";

const ACTIVE = ["queued", "preparing", "running"];
type Tone = "ok" | "bad" | "neutral" | "live";
const TONE_BADGE: Record<Tone, BadgeTone> = { ok: "success", bad: "error", neutral: "neutral", live: "info" };

/** What kind of idea a flag set is: a name and an icon for its card. */
export function ideaKind(c: AgentCandidate): { name: string; icon: JSX.Element } {
  const f = c.validation?.ok ? c.flags : {};
  const raw = String(c.validation?.raw ?? "");
  const keys = Object.keys(f);
  const algo = String(f.speculative_algorithm ?? "").toUpperCase();
  if (algo) return { name: ["NEXTN", "MTP", "EAGLE"].includes(algo) ? "MTP speculative" : `${algo} speculative`, icon: <RocketIcon size={17} /> };
  if (/tool-call-parser|tool_call_parser/.test(raw)) return { name: "Tool use", icon: <BuildIcon size={17} /> };
  if (keys.length && keys.every((k) => ["tp", "dp", "ep", "pp", "mem_fraction_static"].includes(k)))
    return { name: "Basic launch", icon: <ColumnsIcon size={17} /> };
  if (keys.some((k) => /mem_fraction|max_running|chunked_prefill|max_total/.test(k))) return { name: "Memory and batching", icon: <MemoryIcon size={17} /> };
  if (keys.some((k) => /^(tp|dp|ep|pp)$|dp_attention/.test(k))) return { name: "Parallelism", icon: <ColumnsIcon size={17} /> };
  return { name: keys.length ? "Server setting" : "Suggestion", icon: <TuneIcon size={17} /> };
}

const pctGain = (score: number | null, base: number | null | undefined) => (score !== null && base ? ((score - base) / base) * 100 : null);

/** One command's fate: the chip on its card. */
function fate(c: AgentCandidate, trial: Trial | undefined, kept: boolean, base: number | null, finished: boolean,
  verified: boolean): [Tone, string] {
  const v = c.validation;
  if (!v?.ok) {
    const why = (v?.reasons ?? []).join(" ");
    return ["neutral", /nothing left|changes what the server does/.test(why) ? "Not a speed setting" : "Rejected"];
  }
  if (trial) {
    if (trial.status === "fail") return ["bad", "Failed"];
    if (["pending", "running"].includes(trial.status)) return ["live", "Running"];
    const g = pctGain(trial.tps_per_gpu, base);
    const gTxt = g !== null ? `${g >= 0 ? "+" : "−"}${Math.abs(g).toFixed(0)}%` : "";
    return kept ? ["ok", `${gTxt} · ${finished ? "kept" : "best so far"}`] : ["neutral", `${gTxt} · not kept`.replace(/^ · /, "")];
  }
  if (v.result) return ["neutral", /same as a configuration/.test(v.result) ? "Same as tried" : "Skipped"];
  if (verified) return ["neutral", "Not tried · verify only"];
  return finished ? ["neutral", "Not tried"] : ["live", "Queued"];
}

function short(flags: string, n = 70) {
  return flags.length > n ? `${flags.slice(0, n - 1)}…` : flags;
}

export default function AgentHighlights({ run, job, flagText, fallback }: { run: AgentRun; job: JobDetail;
  flagText: (f: Record<string, unknown>) => string; fallback: React.ReactNode }) {
  const finished = !ACTIVE.includes(job.status);
  const trialById = new Map(job.trials.map((t) => [t.id, t]));
  const bestNumber = job.best?.trial_number ?? null;
  const base = job.start_tps_per_gpu ?? null;
  const card = cardOf([run]);
  const verify = job.trials.find((t) => t.phase === "verify");
  const verified = !!verify && !job.trials.some((t) => t.phase === "B");
  const verifiedJob = verified ? /job #(\d+)/.exec(verify!.planner_reason ?? "")?.[1] : undefined;

  const cardCands = run.candidates.filter(fromCard);
  const tried = run.candidates.filter((c) => c.tried_trial_id && trialById.has(c.tried_trial_id));
  // kept = in the final config; the card's idea first, then the biggest gain
  const keptAll = tried.filter((c) => isKept(c, trialById.get(c.tried_trial_id!), job.best))
    .sort((a, b) => Number(fromCard(b)) - Number(fromCard(a))
      || (trialById.get(b.tried_trial_id!)!.tps_per_gpu ?? 0) - (trialById.get(a.tried_trial_id!)!.tps_per_gpu ?? 0));
  const kept = keptAll[0];
  const triedCard = tried.filter(fromCard);
  const okCard = cardCands.filter((c) => c.validation?.ok);

  // the headline story, most important first
  let story: { title: string; sub: React.ReactNode; cand?: AgentCandidate; trial?: Trial; tone: Tone } | null = null;
  const source = (c: AgentCandidate) => fromCard(c) ? <>from the <b>{card?.repo ?? "maker's"}</b> model card</> : <>from <Link href={c.source_url ?? undefined} external>{c.validation?.title || "a public page"}</Link></>;
  if (kept) {
    const t = trialById.get(kept.tried_trial_id!)!;
    const built = bestNumber !== null && t.number !== bestNumber ? ` — the chosen trial ${bestNumber} builds on it` : "";
    story = { title: fromCard(kept) ? "The maker's tip paid off" : "An agent idea paid off", cand: kept, trial: t, tone: "ok",
      sub: <>{ideaKind(kept).name}, {source(kept)} · trial {t.number}, {finished ? "in the final config" : "in the best config so far"}{built}</> };
  } else if (triedCard.length) {
    const c = triedCard[0], t = trialById.get(c.tried_trial_id!)!;
    story = { title: "The maker's tip was tried", cand: c, trial: t, tone: "neutral",
      sub: <>{ideaKind(c).name}, {source(c)} · trial {t.number} — other settings were faster</> };
  } else if (tried.length) {
    const c = tried[0], t = trialById.get(c.tried_trial_id!)!;
    story = { title: "An agent idea was tried", cand: c, trial: t, tone: "neutral",
      sub: <>{ideaKind(c).name}, {source(c)} · trial {t.number} — other settings were faster</> };
  } else if (okCard.length) {
    const n = okCard.length;
    story = { title: `The maker suggests ${n} speed setting${n > 1 ? "s" : ""}`, tone: "neutral",
      sub: verified ? <>Not tried: this job only re-checked the best config of {verifiedJob ? `job #${verifiedJob}` : "an earlier job"}. Choose Fresh search to try {n > 1 ? "them" : "it"}.</>
        : !finished ? <>Queued for the speed test (Phase B), tried first.</> : <>Not tried in this job — the speed test did not reach {n > 1 ? "them" : "it"}.</> };
  }

  const pages = run.events.filter((e) => e.kind === "page");
  const ghPages = pages.filter((p) => p.source === "issue" || p.source === "pr").length;
  const blogPages = pages.filter((p) => p.source === "blog").length;
  const nonCardTried = tried.filter((c) => !fromCard(c)).length;
  const summary = <div className="text-sm mt-12">{fallback}</div>;
  if (!story && !card) return summary;

  return (
    <div className="mt-12">
      {story ? <Hero story={story} base={base} flagText={flagText} /> : summary}
      {cardCands.length > 0 && (
        <div className="idea-grid">
          {cardCands.slice(0, 6).map((c) => {
            const t = c.tried_trial_id ? trialById.get(c.tried_trial_id) : undefined;
            const [tone, label] = fate(c, t, isKept(c, t, job.best), base, finished, verified);
            const k = ideaKind(c);
            const flags = c.validation?.ok ? flagText(c.flags) : String(c.validation?.raw ?? flagText(c.flags));
            return (
              <div key={c.id} title={flags} className={cx("idea", tone === "ok" && "is-kept")}>
                <div className="row" style={{ gap: 7 }}>
                  <span className={tone === "ok" ? "c-success" : "muted"} style={{ display: "flex" }}>{k.icon}</span>
                  <span className="text-sm fw-600 truncate grow">{k.name}</span>
                  <Badge size="sm" tone={TONE_BADGE[tone]} variant={tone === "neutral" ? "soft" : "solid"} label={label} />
                </div>
                <div className="mono muted break mt-4" style={{ fontSize: 11.5 }}>{short(flags)}</div>
              </div>
            );
          })}
        </div>
      )}
      <div className="row wrap mt-12" style={{ gap: 6, rowGap: 6 }}>
        <span className="overline" style={{ marginRight: 4 }}>Sources</span>
        <SourceChip icon={<VerifiedIcon size={14} />} accent={card?.card_status === "read"}
          label={`Model card · ${cardLabel(card?.card_status, cardCands, okCard.length, triedCard.length, !!kept && fromCard(kept))}`} />
        <ChevronRightIcon size={15} className="faint" />
        <SourceChip icon={<GitHubIcon size={13} />} label={`GitHub · ${ghPages} page${ghPages === 1 ? "" : "s"}${nonCardTried ? ` · ${nonCardTried} tried` : ""}`} />
        <ChevronRightIcon size={15} className="faint" />
        <SourceChip icon={<ArticleIcon size={14} />} label={`Blog · ${blogPages} page${blogPages === 1 ? "" : "s"}`} />
      </div>
    </div>
  );
}

function cardLabel(status: string | undefined, cands: AgentCandidate[], ok: number, tried: number, kept: boolean): string {
  if (status === "gated") return "gated, needs a login";
  if (status === "not_found") return "no card";
  if (status === "no_name") return "no public name";
  if (status === "error") return "could not be read";
  if (!status) return "not read";
  if (kept) return "1 kept";
  if (tried) return `${tried} tried`;
  if (ok) return `${ok} speed setting${ok > 1 ? "s" : ""}`;
  return cands.length ? "no speed settings" : "no SGLang commands";
}

function SourceChip({ icon, label, accent = false }: { icon: JSX.Element; label: string; accent?: boolean }) {
  return <Badge tone={accent ? "info" : "neutral"} variant={accent ? "soft" : "outline"}>{icon}{label}</Badge>;
}

function Hero({ story, base, flagText }: { story: { title: string; sub: React.ReactNode; cand?: AgentCandidate; trial?: Trial; tone: Tone };
  base: number | null; flagText: (f: Record<string, unknown>) => string }) {
  const score = story.trial?.tps_per_gpu ?? null;
  const g = pctGain(score, base);
  const shown = useCountUp(Math.abs(g ?? 0));
  const wide = useUp("sm");
  const max = Math.max(base ?? 0, score ?? 0) * 1.15 || 1;
  const kept = story.tone === "ok";
  return (
    <div className={cx("hero", kept && "is-kept")}>
      <div style={{ display: "grid", gridTemplateColumns: wide ? "minmax(0,1fr) auto" : "1fr", gap: 14, alignItems: "center" }}>
        <div className="row minw0" style={{ gap: 14 }}>
          <span className={cx("hero-icon", kept && "is-kept")}>
            {story.cand && fromCard(story.cand) ? <VerifiedIcon size={22} /> : <LightbulbIcon size={22} />}
          </span>
          <div className="minw0">
            <div className="title">{story.title}</div>
            <div className="text-sm muted">{story.sub}</div>
          </div>
        </div>
        {g !== null && (
          <div style={{ textAlign: wide ? "right" : "left" }}>
            <div className={cx("num", g >= 0 ? (kept ? "c-success" : undefined) : "c-error")}
              style={{ fontFamily: "var(--font-display)", fontSize: 34, fontWeight: 650, letterSpacing: "-0.03em", lineHeight: 1.1 }}>
              {g >= 0 ? "+" : "−"}{shown.toFixed(0)}%
            </div>
            <div className="text-xs muted">tok/s per GPU vs the start config</div>
          </div>
        )}
      </div>
      {score !== null && base !== null && (
        <div style={{ marginTop: 16, display: "grid", gridTemplateColumns: "130px minmax(0,1fr) 64px", gap: 10, alignItems: "center" }}>
          <span className="text-sm muted">Start config</span>
          <GrowBar pct={(base / max) * 100} color={C.grey} tip={`Start config · ${num(base)} tok/s per GPU`} height={12} />
          <span className="text-sm right num">{num(base)}</span>
          <span className="text-sm fw-600 truncate">+ {story.cand ? ideaKind(story.cand).name : "idea"}</span>
          <GrowBar pct={(score / max) * 100} color={kept ? C.aqua : C.blue} height={12}
            tip={<>Trial {story.trial!.number} · {num(score)} tok/s per GPU{story.trial!.accuracy_delta_pp !== null ? ` · GSM8K ${ppCheck(story.trial!.accuracy_delta_pp, story.trial!.accuracy_mode)}` : ""}<br />{story.cand ? flagText(story.cand.flags) : ""}</>} />
          <span className="text-sm right num fw-600">{num(score)}</span>
        </div>
      )}
    </div>
  );
}



/* ===== FILE: src/pages/Jobs/AgentTab.tsx ===== */
// Agent tab: a live, step-by-step feed of the recipe agent (search → read each page → check → speed test).
import { useEffect, useMemo, useState } from "react";
import { useQuery } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, CardBody, Collapse, Link, Loading, Row, Spacer, Spinner, Stack, Text, Tooltip, cx, type Tone as BadgeTone } from "../../ui";
import {
  CancelIcon, CheckCircleIcon, ChevronRightIcon, ExpandLessIcon, ExpandMoreIcon, FlagIcon, HistoryIcon, InfoIcon, PlayCircleIcon,
  RemoveCircleIcon, RobotIcon, SearchIcon, TrophyIcon, VerifiedIcon, WarningIcon,
} from "../../ui/icons";
import { get } from "../../api/client";
import type { AgentCandidate, AgentError, AgentRun, AgentStep, JobDetail, Trial } from "../../api/jobs";
import { dateTime, num, ppCheck } from "../../utils/format";
import AgentHighlights from "./AgentHighlights";
import { isKept } from "../../components/agent/modelCard";

type Tone = "ok" | "bad" | "warn" | "neutral" | "live";
type Filter = "all" | "suggestions" | "rejected" | "problems" | "trials";
interface Row {
  key: string; t: number | null; icon: JSX.Element; text: React.ReactNode; result: [Tone, string];
  detail?: React.ReactNode; tags: Filter[]; openByDefault?: boolean;
}

const ACTIVE = ["queued", "preparing", "running"];
const SETTINGS_LINK = "/settings?tab=agent";

/** {cuda_graph_max_bs: 256, enable_x: true} → "--cuda-graph-max-bs 256 --enable-x" */
export function flagText(flags: Record<string, unknown>, env?: Record<string, string> | null): string {
  if (typeof flags.raw === "string") return flags.raw;
  const vars = Object.entries(env ?? {}).map(([k, v]) => `${k}=${v}`);
  return [...vars, ...Object.entries(flags)
    .filter(([, v]) => v !== false && v !== null && v !== undefined)
    .map(([k, v]) => k.startsWith("env:") ? `${k.slice(4)}=${v}`
      : `--${k.replace(/_/g, "-")}${v === true ? "" : ` ${typeof v === "object" ? JSON.stringify(v) : v}`}`)]
    .join(" ");
}

/** 75.4 → "1:15" */
export function clock(t: number | null | undefined): string {
  if (t === null || t === undefined) return "—";
  const s = Math.max(0, Math.floor(t));
  return `${Math.floor(s / 60)}:${String(s % 60).padStart(2, "0")}`;
}

function gain(score: number | null, base: number | null | undefined): number | null {
  return score !== null && base ? ((score - base) / base) * 100 : null;
}
const signed = (v: number) => `${v > 0 ? "+" : ""}${v.toFixed(0)}%`;

const TONE_BADGE: Record<Tone, BadgeTone> = { ok: "success", bad: "error", warn: "warning", neutral: "neutral", live: "info" };
function ResultChip({ tone, label }: { tone: Tone; label: string }) {
  return <Badge tone={TONE_BADGE[tone]} label={label} className="result-chip" />;
}

const ICON = {
  ok: <CheckCircleIcon size={17} className="c-success" />, bad: <CancelIcon size={17} className="c-error" />,
  warn: <WarningIcon size={17} className="c-warning" />, info: <InfoIcon size={17} className="c-info" />,
  search: <SearchIcon size={17} className="c-info" />, none: <RemoveCircleIcon size={17} className="faint" />,
  live: <Spinner size={15} />, play: <PlayCircleIcon size={17} className="c-info" />,
  won: <TrophyIcon size={17} className="c-success" />, flag: <FlagIcon size={17} className="c-info" />,
  cache: <HistoryIcon size={17} className="c-info" />, card: <VerifiedIcon size={17} className="c-info" />,
};

function Mono({ children }: { children: React.ReactNode }) {
  return <span className="mono" style={{ fontSize: 12.5, wordBreak: "break-word" }}>{children}</span>;
}

function CopyButton({ text }: { text: string }) {
  const [done, setDone] = useState(false);
  return (
    <button type="button" className="copy-mini"
      onClick={(e) => {
        e.stopPropagation();
        navigator.clipboard?.writeText(text).then(() => { setDone(true); setTimeout(() => setDone(false), 1200); }).catch(() => undefined);
      }}>
      {done ? "Copied" : "Copy"}
    </button>
  );
}

function SettingsButton({ action }: { action?: AgentError["action"] }) {
  if (!action) return null;
  return (
    <Button size="sm" variant="outline" to={SETTINGS_LINK}>
      {action === "github_token" ? "Add GitHub token" : action === "github_token_change" ? "Change GitHub token" : "Open Settings"}
    </Button>
  );
}

function ErrorDetail({ error }: { error: AgentError }) {
  return (
    <div>
      <Text size="sm">{error.message}{error.hint ? `. ${error.hint}` : ""}</Text>
      {error.detail && error.detail !== error.message && (
        <Text size="xs" tone="muted" className="mono" style={{ wordBreak: "break-word" }}>{error.detail}</Text>
      )}
      {error.action && <div className="mt-4"><SettingsButton action={error.action} /></div>}
    </div>
  );
}

// ---------------------------------------------------------------- the tab

export default function AgentTab({ job }: { job: JobDetail }) {
  const active = ACTIVE.includes(job.status);
  const { data, isLoading, error } = useQuery({
    queryKey: ["agent", job.id], queryFn: () => get<AgentRun[]>(`/jobs/${job.id}/agent`),
    // every 2 s while the agent works, every 10 s while the job tries its suggestions, then stop
    refetchInterval: (q) => (q.state.data?.some((r) => r.status === "running") ? 2000 : active ? 10_000 : false),
  });
  if (isLoading) return <Loading />;
  if (error) return <Alert tone="error">{(error as Error).message}</Alert>;
  if (!data?.length) {
    return <Alert tone="info">The recipe agent has not run for this job. It starts when a job is submitted, if it is turned on in Settings → Recipe agent.</Alert>;
  }
  const runs = [...data].reverse();                 // newest first
  return <Stack gap={16}>{runs.map((r, i) => <RunCard key={r.id} run={r} job={job} older={i > 0} />)}</Stack>;
}

function useNow(enabled: boolean) {
  const [now, setNow] = useState(Date.now());
  useEffect(() => {
    if (!enabled) return undefined;
    const id = setInterval(() => setNow(Date.now()), 1000);
    return () => clearInterval(id);
  }, [enabled]);
  return now;
}

function RunCard({ run, job, older }: { run: AgentRun; job: JobDetail; older: boolean }) {
  const running = run.status === "running";
  const now = useNow(running);
  const [filter, setFilter] = useState<Filter>("all");
  const [open, setOpen] = useState<Record<string, boolean>>({});
  const [expanded, setExpanded] = useState(!older);

  const model = useMemo(() => buildModel(run, job), [run, job]);
  const startedMs = run.created_at ? new Date(run.created_at).getTime() : null;
  const elapsed = startedMs ? ((run.finished_at ? new Date(run.finished_at).getTime() : now) - startedMs) / 1000 : null;

  const header = (
    <Row gap={10} wrap style={{ rowGap: 6 }}>
      <span className="feature-icon"><RobotIcon size={19} /></span>
      <span className="card-title">Recipe agent</span>
      <RunStatus run={run} model={model} />
      <Spacer />
      <Text size="sm" tone="muted" className="num">
        {[run.llm_model, model.pagesTotal ? `${model.pagesTotal} pages` : null,
          model.tokens ? `${num(model.tokens / 1000, 1)}k tokens` : null,
          elapsed !== null ? clock(elapsed) : null].filter(Boolean).join(" · ")}
      </Text>
      {older && <Button size="sm" onClick={() => setExpanded((v) => !v)}>{expanded ? "Hide" : "Show"} earlier run</Button>}
    </Row>
  );

  // off / skipped / failed before any step: one clear card
  if (["off", "skipped"].includes(run.status) || (run.status === "failed" && !run.events.length)) {
    const text = run.status === "off" ? "The recipe agent is turned off, so this job runs without it."
      : run.status === "skipped" ? "No LLM is set up for the recipe agent, so this job runs without it."
        : `The recipe agent failed: ${run.error ?? "unknown error"}. The job runs without it.`;
    return (
      <Card><CardBody>
        {header}
        <Alert tone={run.status === "failed" ? "error" : "info"} className="mt-12">
          <Row gap={12} wrap justify="space-between">
            <span>{text}</span>
            <Button size="sm" variant="outline" to={SETTINGS_LINK}>{run.status === "skipped" ? "Set up LLM" : "Open Settings"}</Button>
          </Row>
        </Alert>
      </CardBody></Card>
    );
  }

  const rows = model.rows.filter((r) => filter === "all" || r.tags.includes(filter));
  const isOpen = (r: Row) => open[r.key] ?? !!r.openByDefault;
  return (
    <Card><CardBody>
      {header}
      <Collapse open={expanded}>
        {model.attention.length > 0 && (
          <Alert tone="warning" className="mt-12">
            <Row gap={12} wrap justify="space-between" align="flex-start">
              <div>{model.attention.map((a) => <div key={a.message}>{a.message}{a.hint ? `. ${a.hint}` : ""}</div>)}</div>
              <SettingsButton action={model.attention.find((a) => a.action)?.action} />
            </Row>
          </Alert>
        )}
        {older || running ? <Text size="sm" className="mt-12">{model.outcome}</Text>
          : <AgentHighlights run={run} job={job} flagText={flagText} fallback={model.outcome} />}
        <Funnel model={model} />
        <Text size="xs" tone="muted" className="mt-8">
          The agent only adds speed-test candidates; it never changes accuracy settings.
          {model.passed > 0 && <> · <Link to="/recipes">Draft recipe saved, review it on the Recipes page</Link></>}
        </Text>

        <Row gap={6} wrap className="mt-16" style={{ rowGap: 6 }}>
          {(["all", "suggestions", "rejected", "problems", "trials"] as Filter[]).map((f) => {
            const n = f === "all" ? model.rows.length : model.rows.filter((r) => r.tags.includes(f)).length;
            if (f !== "all" && !n) return null;
            return (
              <button key={f} type="button" className={cx("pill", filter === f && "is-active")} onClick={() => setFilter(f)}>
                {FILTER_LABEL[f]} <span className="pill-n">{n}</span>
              </button>
            );
          })}
        </Row>

        <div className="feed mt-12">
          <div className="feed-row feed-head">
            <span>Time</span><span /><span>Step</span><span className="right">Result</span><span />
          </div>
          {rows.map((r) => {
            const sep = filter === "all" ? model.separators[r.key] : undefined;
            return (
              <div key={r.key}>
                {sep && <div className="feed-sep">{sep}</div>}
                <div className="feed-item">
                  <div className={cx("feed-row", !!r.detail && "is-clickable")}
                    onClick={() => r.detail && setOpen((o) => ({ ...o, [r.key]: !isOpen(r) }))}>
                    <Tooltip title={r.t !== null && startedMs ? dateTime(new Date(startedMs + r.t * 1000).toISOString()) : ""}>
                      <span className="mono muted" style={{ fontSize: 12 }}>{clock(r.t)}</span>
                    </Tooltip>
                    <span style={{ display: "flex" }}>{r.icon}</span>
                    <span className="truncate" style={{ fontSize: 13.5 }}>{r.text}</span>
                    <span className="right minw0"><ResultChip tone={r.result[0]} label={r.result[1]} /></span>
                    <span className="muted" style={{ display: "flex" }}>{r.detail ? (isOpen(r) ? <ExpandLessIcon size={16} /> : <ExpandMoreIcon size={16} />) : null}</span>
                  </div>
                  {r.detail && <Collapse open={isOpen(r)}>
                    <div className="feed-detail">{r.detail}</div>
                  </Collapse>}
                </div>
              </div>
            );
          })}
          {!rows.length && <Text size="sm" tone="muted" style={{ padding: 12 }}>Nothing to show for this filter.</Text>}
        </div>
        <Text size="xs" tone="muted" className="mt-8">
          Time is minutes:seconds since the agent started; hover a time for the date.{running ? " Updates every 2 seconds." : ""}
        </Text>
      </Collapse>
    </CardBody></Card>
  );
}

const FILTER_LABEL: Record<Filter, string> = { all: "All", suggestions: "Suggestions", rejected: "Rejected", problems: "Problems", trials: "Trials" };

function RunStatus({ run, model }: { run: AgentRun; model: Model }) {
  if (run.status === "running") {
    return (
      <Badge tone="info">
        <Spinner size={11} style={{ borderWidth: 1.5 }} />
        {model.reading ? `Running · page ${model.reading.n} of ${model.reading.total}` : "Running"}
      </Badge>
    );
  }
  const map: Record<string, [BadgeTone, string]> = {
    done: ["success", "Finished"], failed: ["error", "Failed"], off: ["neutral", "Off"], skipped: ["neutral", "Skipped"],
  };
  const [color, label] = map[run.status] ?? ["neutral", run.status];
  return <Badge tone={color} label={model.cached ? `${label} · reused` : label} />;
}

function Funnel({ model }: { model: Model }) {
  const steps: [number, string, boolean][] = [
    [model.pagesRead, `${model.pagesRead === 1 ? "page" : "pages"} read${model.cached ? " (reused)" : ""}`, false],
    [model.suggestions, model.suggestions === 1 ? "suggestion" : "suggestions", false], [model.passed, "passed", false],
    [model.tried, "tried", false],
  ];
  if (model.tried) steps.push([model.kept, model.keptGain !== null && model.kept ? `kept, ${signed(model.keptGain)}` : "kept", model.kept > 0]);
  return (
    <div className="row wrap mt-12" style={{ rowGap: 6, gap: 2 }}>
      {steps.map(([n, label, good], i) => (
        <span key={label} className="row" style={{ gap: 2 }}>
          {i > 0 && <ChevronRightIcon size={15} className="faint" />}
          <Badge tone={good ? "success" : "neutral"} variant={good ? "soft" : "outline"}>
            <b className="num" style={{ color: good ? undefined : "var(--text)" }}>{n}</b> {label}
          </Badge>
        </span>
      ))}
    </div>
  );
}

// ---------------------------------------------------------------- data → rows

interface Model {
  rows: Row[]; separators: Record<string, string>; attention: AgentError[]; outcome: React.ReactNode;
  pagesTotal: number; pagesRead: number; suggestions: number; passed: number; tried: number; kept: number;
  keptGain: number | null; tokens: number; reading: AgentStep | null; cached: boolean;
}

function buildModel(run: AgentRun, job: JobDetail): Model {
  const byId = new Map(run.candidates.map((c) => [c.id, c]));
  const trialById = new Map(job.trials.map((t) => [t.id, t]));
  const base = job.start_tps_per_gpu ?? null;
  const finished = !ACTIVE.includes(job.status);
  const firstB = job.trials.filter((t) => t.phase === "B" && t.started_at).map((t) => new Date(t.started_at!).getTime());
  const phaseBStart = firstB.length ? Math.min(...firstB) : null;
  // "verify only": the job re-checked an earlier job's best config instead of searching, so nothing is tried
  const verify = job.trials.find((t) => t.phase === "verify");
  const verifiedJob = verify && phaseBStart === null ? (/job #(\d+)/.exec(verify.planner_reason ?? "")?.[1] ?? "") : null;

  const ok = run.candidates.filter((c) => c.validation?.ok);
  const triedCands = run.candidates.filter((c) => c.tried_trial_id && trialById.has(c.tried_trial_id));
  const keptCands = triedCands.filter((c) => isKept(c, trialById.get(c.tried_trial_id!), job.best));
  const keptIds = new Set(keptCands.map((c) => c.id));
  const keptTrial = keptCands.length ? trialById.get(keptCands[0].tried_trial_id!)! : null;
  const keptGain = keptTrial ? gain(keptTrial.tps_per_gpu, base) : null;

  const rows: Row[] = [];
  const separators: Record<string, string> = {};
  const attention: AgentError[] = [];
  const note = (e?: AgentError) => {
    if (e && e.action && !attention.some((a) => a.message === e.message)) attention.push(e);
  };
  const pages = run.events.filter((e) => e.kind === "page");
  let tokens = 0;

  run.events.forEach((e, i) => {
    const key = `s${i}`;
    if (e.kind === "model") {
      const unknownGpu = e.gpu_known === false;
      rows.push({ key, t: e.t, icon: unknownGpu ? ICON.warn : ICON.info, tags: unknownGpu ? ["problems"] : [],
        text: `Model: ${e.architecture}, ${e.moe ? "MoE" : "dense"}${e.size_gb ? `, ${num(e.size_gb, 1)} GB` : ""}`,
        result: unknownGpu ? ["warn", `${e.gpus ?? "?"} GPUs · ${e.gpu} assumed`]
          : ["neutral", e.gpu ? `${e.gpus ?? "?"}× ${e.gpu} allowed` : `${e.gpus ?? "?"} GPUs allowed`],
        openByDefault: unknownGpu,
        detail: unknownGpu ? <Text size="sm">This server's GPU type is not known yet, so the agent searched
          for {e.gpu} settings. Run <b>Test connection</b> for this server in Settings → GPU servers, and the next
          search uses its real GPU.</Text> : undefined });
    } else if (e.kind === "cache") {
      rows.push({ key, t: e.t, icon: ICON.cache, tags: ["suggestions"], openByDefault: true,
        text: `${reusedText(e)}${e.pages ? ` · ${e.pages} page${e.pages === 1 ? "" : "s"} read` : ""}`,
        result: e.passed ? ["ok", `${e.passed} passed`] : ["neutral", "Nothing usable"],
        detail: run.candidates.length ? <CandidateList cands={run.candidates} trialById={trialById} keptIds={keptIds} base={base} finished={finished} /> : undefined });
    } else if (e.kind === "search" && e.source === "Model card") {
      note(e.error);
      const [tone, label] = CARD_RESULT[e.card_status ?? ""] ?? ["neutral", "Not read"];
      rows.push({ key, t: e.t, icon: e.error ? ICON.warn : ICON.card, tags: e.error ? ["problems"] : [],
        text: `${e.repo ? `Model card: ${e.repo}` : "Model card"}${e.found_by ? ` (${e.found_by})` : ""}`,
        result: e.card_status === "read" ? ["neutral", `${e.found} page${e.found === 1 ? "" : "s"} found`] : [tone, label],
        detail: <CardDetail step={e} /> });
    } else if (e.kind === "search") {
      note(e.error);
      note(e.warning ?? undefined);
      const problem = !!e.error || !!e.warning;
      rows.push({ key, t: e.t, icon: problem ? ICON.warn : ICON.search, tags: problem ? ["problems"] : [],
        text: `Search ${e.source}${e.gpu && e.source !== "LMSYS blog" ? ` (${e.gpu} reports)` : ""}${e.terms?.length ? `: ${e.terms.map((t) => `"${t}"`).join(", ")}` : ""}`,
        result: e.error ? ["warn", "Skipped"] : ["neutral", foundText(e)],
        detail: <SearchDetail step={e} /> });
    } else if (e.kind === "page") {
      tokens += e.tokens ?? 0;
      note(e.error);
      const cands = (e.candidate_ids ?? []).map((id) => byId.get(id)).filter((c): c is AgentCandidate => !!c);
      const passed = cands.filter((c) => c.validation?.ok).length;
      const rejected = cands.length - passed;
      const issues = e.issues ?? [];
      const label = `[${e.n}/${e.total}] ${KIND_SHORT[e.source ?? ""] ?? "Page"}${e.perf ? " (mentions speed)" : ""} · ${e.title ?? e.url}`;
      let icon = ICON.none, result: [Tone, string] = ["neutral", "Nothing found"];
      if (e.status === "reading") { icon = ICON.live; result = ["live", "Reading…"]; }
      else if (e.status === "error") { icon = ICON.warn; result = ["warn", pageErrorLabel(e.error)]; }
      else if (passed) { icon = ICON.ok; result = ["ok", `${passed} passed${issues.length ? ` · ${issues.length} issue${issues.length > 1 ? "s" : ""}` : ""}`]; }
      else if (rejected) { icon = ICON.bad; result = ["bad", `${rejected} rejected`]; }
      else if (issues.length) { icon = ICON.info; result = ["neutral", `${issues.length} known issue${issues.length > 1 ? "s" : ""}`]; }
      const tags: Filter[] = [];
      if (passed || issues.length) tags.push("suggestions");
      if (rejected) tags.push("rejected");
      if (e.status === "error") tags.push("problems");
      rows.push({ key, t: e.t, icon, tags, text: label, result, openByDefault: passed > 0,
        detail: <PageDetail step={e} cands={cands} trialById={trialById} keptIds={keptIds} base={base} finished={finished} /> });
    } else if (e.kind === "done") {
      const doneAt = run.finished_at ? new Date(run.finished_at).getTime() : null;
      let timing: [Tone, string] = ["neutral", "Speed test not started"];
      if (e.queued) {
        if (phaseBStart !== null && doneAt !== null) timing = doneAt <= phaseBStart ? ["ok", "In time"] : ["neutral", "Late, tried at the end"];
        else if (finished) timing = ["neutral", "No speed test"];
      } else timing = ["neutral", "Nothing to try"];
      rows.push({ key, t: e.t, icon: ICON.flag, tags: [],
        text: e.note ? `Agent done: ${e.note}` : `Agent done: ${e.queued} setting${e.queued === 1 ? "" : "s"} queued for the speed test`,
        result: timing });
    } else if (e.kind === "failed") {
      note(e.error);
      rows.push({ key, t: e.t, icon: ICON.bad, tags: ["problems"], text: `Agent stopped: ${e.error?.message ?? "error"}`,
        result: ["bad", "Failed"], detail: e.error ? <ErrorDetail error={e.error} /> : undefined, openByDefault: true });
    } else if (e.kind === "note") {
      rows.push({ key, t: e.t, icon: ICON.info, tags: [], text: e.text ?? e.note ?? "", result: ["neutral", "Note"] });
    }
  });

  // speed-test rows: every agent suggestion that ran as a trial
  const trialRows = triedCands
    .map((c) => ({ c, t: trialById.get(c.tried_trial_id!)! }))
    .sort((a, b) => a.t.number - b.t.number);
  trialRows.forEach(({ c, t }, i) => {
    const won = keptIds.has(c.id);
    const g = gain(t.tps_per_gpu, base);
    const at = t.started_at && run.created_at ? (new Date(t.started_at).getTime() - new Date(run.created_at).getTime()) / 1000 : null;
    const result = trialResult(t, won, g, finished);
    const key = `trial${t.id}`;
    if (i === 0) separators[key] = "Speed test (Phase B)";
    rows.push({ key, t: at, icon: won ? ICON.won : t.status === "fail" ? ICON.bad : ICON.play, tags: ["trials"], openByDefault: won,
      text: <>Trial {t.number} · <Mono>{flagText(c.flags)}</Mono></>, result,
      detail: <TrialDetail trial={t} won={won} base={base} finished={finished} /> });
  });

  const reading = pages.find((p) => p.status === "reading") ?? null;
  const cacheStep = run.events.find((e) => e.kind === "cache");
  const pagesFailed = pages.filter((p) => p.status === "error").length;
  const pagesRead = cacheStep ? cacheStep.pages ?? 0 : pages.filter((p) => p.status === "done").length;
  return {
    rows, separators, attention, tokens, reading, cached: run.events.some((e) => e.kind === "cache"),
    pagesTotal: pages.length ? Math.max(...pages.map((p) => p.total ?? 0)) : 0, pagesRead,
    suggestions: run.candidates.length, passed: ok.length, tried: triedCands.length, kept: keptCands.length, keptGain,
    outcome: outcome({ run, ok, triedCands, keptTrial, keptGain, phaseBStart, finished, pagesRead, pagesFailed, cacheStep, verifiedJob }),
  };
}

function trialResult(t: Trial, won: boolean, g: number | null, finished: boolean): [Tone, string] {
  if (t.status === "fail") return ["bad", "Failed"];
  if (["pending", "running"].includes(t.status)) return ["live", "Running…"];
  if (t.status !== "pass" || t.tps_per_gpu === null) return ["neutral", t.status === "skipped" ? "Skipped" : "No speed result"];
  const pctTxt = g !== null ? `${signed(g)}, ` : "";
  if (won) return ["ok", `${pctTxt}${finished ? "kept" : "best so far"}`];
  return ["neutral", `${pctTxt}not kept`];
}

function outcome(args: {
  run: AgentRun; ok: AgentCandidate[]; triedCands: AgentCandidate[]; keptTrial: Trial | null;
  keptGain: number | null; phaseBStart: number | null; finished: boolean; pagesRead: number; pagesFailed: number;
  cacheStep: AgentStep | undefined; verifiedJob: string | null;
}): React.ReactNode {
  const { run, ok, cacheStep } = args;
  if (!cacheStep || run.status === "running" || run.status === "failed") return searchOutcome(args);
  const reused = `${reusedText(cacheStep)}${cacheStep.pages ? ` (${cacheStep.pages} page${cacheStep.pages === 1 ? "" : "s"} read)` : ""}. `;
  const again = " To search again now, set Recipe cache age to 0 in Settings → Recipe agent.";
  if (!run.candidates.length) return `${reused}It found no usable server settings for this model.${again}`;
  if (!ok.length) return `${reused}None of its ${run.candidates.length} suggestion${run.candidates.length > 1 ? "s" : ""} fit this job; the reasons are below.${again}`;
  return <>{reused}{searchOutcome(args)}</>;
}

function searchOutcome({ run, ok, triedCands, keptTrial, keptGain, phaseBStart, finished, pagesRead, pagesFailed, verifiedJob }: {
  run: AgentRun; ok: AgentCandidate[]; triedCands: AgentCandidate[]; keptTrial: Trial | null;
  keptGain: number | null; phaseBStart: number | null; finished: boolean; pagesRead: number; pagesFailed: number;
  verifiedJob: string | null;
}): React.ReactNode {
  if (run.status === "running") return "The agent is reading pages. Settings that pass our checks are tried in the speed test.";
  if (run.status === "failed") return "The agent stopped early. The job runs without it.";
  if (keptTrial) {
    const c = triedCands.find((x) => x.tried_trial_id === keptTrial.id)!;
    return <>An agent suggestion is in the {finished ? "final config" : "best config so far"}: <Mono>{flagText(c.flags)}</Mono>{keptGain !== null ? `, ${signed(keptGain)} vs the start config` : ""}.</>;
  }
  if (triedCands.length) return `${triedCands.length} agent suggestion${triedCands.length > 1 ? "s were" : " was"} tried; none beat the other settings.`;
  if (ok.length) {
    if (!finished) return `${ok.length} setting${ok.length > 1 ? "s" : ""} passed our checks and ${ok.length > 1 ? "are" : "is"} queued for the speed test.`;
    if (verifiedJob !== null) {
      const n = ok.length, they = n > 1 ? "they were" : "it was";
      return `${n} setting${n > 1 ? "s" : ""} passed our checks, but ${they} not tried: this job only re-checked the best config of ${verifiedJob ? `job #${verifiedJob}` : "an earlier job"} (the model and setup were unchanged), so no speed search ran. To try ${n > 1 ? "them" : "it"}, submit the job with "If this model was tested before" set to Fresh search.`;
    }
    if (phaseBStart === null) return `${ok.length} setting${ok.length > 1 ? "s" : ""} passed our checks, but the job stopped before the speed test, so ${ok.length > 1 ? "they were" : "it was"} not tried.`;
    return `${ok.length} setting${ok.length > 1 ? "s" : ""} passed our checks but ${ok.length > 1 ? "were" : "was"} not tried (limit per job, or the search stopped early).`;
  }
  if (run.candidates.length) return `All ${run.candidates.length} suggestions were rejected by our checks.`;
  if (!pagesRead) {
    const searches = run.events.filter((e) => e.kind === "search");
    const failed = searches.filter((e) => e.error);
    const pageErrors = run.events.filter((e) => e.kind === "page" && e.status === "error");
    if (pageErrors.length) return "No page could be read, so nothing was found. Open the rows below to see why.";
    if (searches.length && failed.length === searches.length) return `The search could not run (${failed[0].error!.message}), so nothing was found.`;
    return "The search found no pages about this model.";
  }
  return `No usable server settings for this model on the ${pagesRead} page${pagesRead === 1 ? "" : "s"} read.${pagesFailed
    ? ` ${pagesFailed} more page${pagesFailed === 1 ? "" : "s"} could not be read: see Problems below.` : ""}`;
}

/** "Reused the search from job #15, 2 days ago" */
function reusedText(e: AgentStep): string {
  const age = e.days !== null && e.days !== undefined ? `, ${e.days === 0 ? "today" : `${e.days} day${e.days === 1 ? "" : "s"} ago`}` : "";
  return `Reused the search from ${e.from_job ? `job #${e.from_job}` : `agent run #${e.from_run}`}${age}`;
}

/** Short result chip for a page the LLM could not handle. */
function pageErrorLabel(e?: AgentError | null): string {
  const m = e?.message ?? "";
  if (m.includes("answer length while thinking")) return "Thought too long";
  if (m.includes("could not be read")) return "No JSON answer";
  if (m.includes("took too long")) return "LLM timed out";
  return m.startsWith("The LLM") || m.startsWith("Couldn't reach the LLM") ? "LLM error" : "Error";
}

const KIND_SHORT: Record<string, string> = { issue: "Issue", pr: "Pull request", blog: "Blog", card: "Model card" };
const KIND_LONG: Record<string, string> = { issue: "GitHub issue", pr: "GitHub pull request", blog: "LMSYS blog",
  card: "The maker's model card (Hugging Face)" };

const CARD_RESULT: Record<string, [Tone, string]> = {
  gated: ["neutral", "Gated model"], not_found: ["neutral", "No model card"], no_name: ["neutral", "Not read"],
  error: ["warn", "Could not read"],
};

function CardDetail({ step }: { step: AgentStep }) {
  const why: Record<string, string> = {
    read: "The maker's own page is read first: its SGLang commands are official and go through the same checks as every other suggestion.",
    gated: "This model's page needs a Hugging Face login (a gated model), so the card could not be read.",
    not_found: "This model has no model card on Hugging Face.",
    no_name: "No card was found: the job gave no Hugging Face name, no model profile names one, the model folder has no README.md, and its config.json matched no public repo. Add the Hugging Face ID on the Submit page to use it.",
  };
  return (
    <div>
      {step.error && <div className="mb-8"><ErrorDetail error={step.error} /></div>}
      <Text size="sm" tone="muted">{why[step.card_status ?? ""] ?? ""}</Text>
      {(step.sampling ?? []).length > 0 && (
        <Text size="sm" tone="muted" className="mt-4">
          Sampling advice on the card: {(step.sampling ?? []).map((a) => a.mode).join(" · ")} — shown with the accuracy results for reference, never applied.
        </Text>
      )}
      {step.url && step.card_status !== "no_name" && <Link href={step.url} external className="text-sm" onClick={(ev) => ev.stopPropagation()}>Open the model card ↗</Link>}
    </div>
  );
}

function foundText(e: AgentStep): string {
  const n = e.found ?? 0;
  return n ? `${n} page${n === 1 ? "" : "s"} found` : "Nothing found";
}

/** "1 speed report, 2 issues, 1 PR" (null when there is no breakdown) */
function breakdown(e: AgentStep): string | null {
  if (e.issue_pages !== undefined && (e.pr_pages || e.perf_pages)) {
    const perf = e.perf_pages ?? 0, other = e.issue_pages - perf, prs = e.pr_pages ?? 0;
    return [perf ? `${perf} speed report${perf === 1 ? "" : "s"}` : null, other ? `${other} issue${other === 1 ? "" : "s"}` : null,
      prs ? `${prs} pull request${prs === 1 ? "" : "s"}` : null].filter(Boolean).join(", ");
  }
  return null;
}

function SearchDetail({ step }: { step: AgentStep }) {
  const queries = step.queries?.length ? step.queries : step.query ? [{ query: step.query, found: -1 }] : [];
  return (
    <div>
      {step.error && <div className="mb-8"><ErrorDetail error={step.error} /></div>}
      {step.warning && <div className="mb-8"><ErrorDetail error={step.warning} /></div>}
      {breakdown(step) && <Text size="sm" className="mb-4">Found: {breakdown(step)}.</Text>}
      {step.source === "GitHub issues" && !step.error && (
        <Text size="sm" tone="muted" className="mb-4">
          {step.gpu ? `First issues that report speed (throughput, benchmark, tok/s) on ${step.gpu}, then other issues that mention ${step.gpu} or a GPU of the same generation, then pull requests.`
            : "Issues come first (people reporting how they ran a model); pull requests only fill the remaining places."}
        </Text>
      )}
      {queries.map((q, i) => (
        <Text size="sm" tone="muted" key={i}>
          <Mono>{q.query}</Mono>{q.found >= 0 ? ` → ${q.found === 0 ? "nothing new" : `${q.found} new page${q.found === 1 ? "" : "s"}`}` : ""}
        </Text>
      ))}
    </div>
  );
}

// ---------------------------------------------------------------- details

function CandidateLine({ c, trialById, keptIds, base, finished }: {
  c: AgentCandidate; trialById: Map<number, Trial>; keptIds: Set<number>; base: number | null; finished: boolean;
}) {
  const v = c.validation;
  const flags = flagText(c.flags, v?.env);
  const trial = c.tried_trial_id ? trialById.get(c.tried_trial_id) : undefined;
  let status: React.ReactNode;
  if (!v?.ok) status = <Text as="span" size="sm" tone="error"> · {(v?.reasons ?? []).join("; ") || "rejected"}</Text>;
  else if (trial) {
    const [tone, label] = trialResult(trial, keptIds.has(c.id), gain(trial.tps_per_gpu, base), finished);
    status = <> · <Link to={`/trials/${trial.id}`} onClick={(e) => e.stopPropagation()}>trial {trial.number}</Link>: <Text as="span" size="sm" color={tone === "ok" ? "success.main" : tone === "bad" ? "error.main" : "text.secondary"}>{label}</Text></>;
  } else if (v.result) status = <Text as="span" size="sm" tone="muted"> · not tried: {v.result}</Text>;
  else status = finished
    ? <Text as="span" size="sm" tone="muted"> · passed our checks, not tried in this job</Text>
    : <Text as="span" size="sm" tone="success"> · queued for the speed test</Text>;
  const meta = [v?.gpu === "any" ? "official, for any GPU" : v?.gpu ? `reported on ${v.gpu}` : "GPU not stated", c.sglang_version ? `SGLang ${c.sglang_version}` : null,
    v?.reported_result ? `reported: ${v.reported_result}` : null].filter(Boolean).join(" · ");
  return (
    <div className="mb-8">
      <div>
        {v?.ok ? <CheckCircleIcon size={15} className="c-success" style={{ verticalAlign: "-3px", marginRight: 5 }} />
          : <CancelIcon size={15} className="c-error" style={{ verticalAlign: "-3px", marginRight: 5 }} />}
        {(c.source_url ?? "").startsWith("https://huggingface.co/") && <Badge size="sm" tone="info" variant="outline" label="Official" style={{ marginRight: 6 }} />}
        <Mono>{flags}</Mono><CopyButton text={flags} />{status}
      </div>
      {v?.quote && <div className="quote text-sm">“{v.quote}”</div>}
      {!v?.quote && v?.why && <Text size="sm" tone="muted" style={{ marginBlock: 2 }}>Why: {v.why}</Text>}
      <Text size="xs" tone="muted">{meta}</Text>
    </div>
  );
}

function CandidateList(props: { cands: AgentCandidate[]; trialById: Map<number, Trial>; keptIds: Set<number>; base: number | null; finished: boolean }) {
  const sorted = [...props.cands].sort((a, b) => Number(!!b.validation?.ok) - Number(!!a.validation?.ok));
  return <div>{sorted.map((c) => <CandidateLine key={c.id} c={c} {...props} />)}</div>;
}

function PageDetail({ step, cands, ...rest }: {
  step: AgentStep; cands: AgentCandidate[]; trialById: Map<number, Trial>; keptIds: Set<number>; base: number | null; finished: boolean;
}) {
  const meta = [KIND_LONG[step.source ?? ""] ?? "GitHub issue",
    step.matched ? `found by "${step.matched}"${step.perf ? " with speed words" : ""}${step.match === "family" ? " (model family, may be about a related model)" : ""}` : null,
    step.updated ? `updated ${dateTime(step.updated)}` : null,
    step.seconds !== undefined ? `LLM took ${step.seconds < 1 ? "under 1" : num(step.seconds, 0)} s` : null,
    step.tokens ? `${num(step.tokens / 1000, 1)}k tokens` : null].filter(Boolean).join(" · ");
  return (
    <div>
      {step.status === "error" && step.error && <div className="mb-8"><ErrorDetail error={step.error} /></div>}
      {step.status === "reading" && <Text size="sm" tone="muted" className="mb-8">Waiting for the LLM…</Text>}
      {cands.length > 0 && <CandidateList cands={cands} {...rest} />}
      {(step.issues ?? []).map((k) => (
        <div key={k.error_text} className="mb-8">
          <Badge size="sm" tone="warning" variant="outline" label="Known issue" style={{ marginRight: 8 }} />
          <Mono>{k.error_text}</Mono>
          {k.fix && <Text size="sm" tone="muted">Fix: {k.fix} · used to explain failed trials</Text>}
        </div>
      ))}
      {(step.issues_ignored ?? []).map((k) => (
        <div key={k.error_text} className="mb-8">
          <Badge size="sm" variant="outline" label="Ignored" style={{ marginRight: 8 }} />
          <Mono>{k.error_text}</Mono>
          <Text size="sm" tone="muted">Not kept as a known issue: {k.why}, so it could explain the wrong failure.</Text>
        </div>
      ))}
      {step.status === "done" && !cands.length && !(step.issues ?? []).length && !(step.issues_ignored ?? []).length && (
        <Text size="sm" tone="muted" className="mb-8">Nothing about this model's server settings on this page.</Text>
      )}
      <Text size="xs" tone="muted">
        {meta}{step.url && <> · <Link href={step.url} external onClick={(e) => e.stopPropagation()}>open page ↗</Link></>}
      </Text>
    </div>
  );
}

function TrialDetail({ trial, won, base, finished }: { trial: Trial; won: boolean; base: number | null; finished: boolean }) {
  return (
    <Row gap={8} wrap style={{ rowGap: 4 }}>
      <Text size="sm">
        {trial.tps_per_gpu !== null ? `${num(trial.tps_per_gpu)} tok/s/GPU vs ${num(base)} for the start config` : trial.failure_reason ?? "No speed result yet"}
        {trial.accuracy_delta_pp !== null ? ` · GSM8K ${ppCheck(trial.accuracy_delta_pp, trial.accuracy_mode)}` : ""}
      </Text>
      {won && <Badge tone="primary" label={finished ? "In final config" : "Best so far"} />}
      <Link to={`/trials/${trial.id}`} className="text-sm" onClick={(e) => e.stopPropagation()}>open trial {trial.number} ↗</Link>
    </Row>
  );
}



/* ===== FILE: src/pages/Jobs/BatchUpload.tsx ===== */
// "Upload YAML" tab of the Submit job page: check a jobs file, fill in missing base accuracy, submit all or none.
import { useRef, useState } from "react";
import { useNavigate } from "react-router-dom";
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { Alert, Button, Row, Table, TextField, cx } from "../../ui";
import { CheckCircleIcon, DocumentIcon, DownloadIcon, ErrorIcon, UploadIcon } from "../../ui/icons";
import { ApiError, post } from "../../api/client";
import type { BatchCheck, BatchIssue, BatchRow, Job } from "../../api/jobs";

const MAX_BYTES = 256 * 1024;

const accError = (v: string) => {
  if (!v.trim()) return "Enter the GSM8K base accuracy";
  const n = Number(v);
  return Number.isNaN(n) || n <= 0 || n > 100 ? "A number greater than 0 and up to 100" : null;
};
const at = (i: BatchIssue) => (i.line ? `Line ${i.line}: ` : "");

export default function BatchUpload() {
  const [fileName, setFileName] = useState<string | null>(null);
  const [text, setText] = useState<string | null>(null);
  const [check, setCheck] = useState<BatchCheck | null>(null);
  const [acc, setAcc] = useState<Record<number, string>>({});
  const [message, setMessage] = useState<string | null>(null);
  const [dragging, setDragging] = useState(false);
  const input = useRef<HTMLInputElement>(null);
  const navigate = useNavigate();
  const qc = useQueryClient();

  const runCheck = useMutation({
    mutationFn: (yaml: string) => post<BatchCheck>("/jobs/batch/check", { yaml }),
    onSuccess: (c) => {
      setCheck(c);
      setAcc(Object.fromEntries(c.jobs.map((r) => [r.index, r.base_accuracy == null ? "" : String(r.base_accuracy)])));
    },
  });

  const submit = useMutation({
    mutationFn: () => post<Job[]>("/jobs/batch", {
      yaml: text,
      base_accuracy: Object.fromEntries(Object.entries(acc).filter(([, v]) => !accError(v)).map(([k, v]) => [k, Number(v)])),
    }),
    onSuccess: () => { qc.invalidateQueries({ queryKey: ["jobs"] }); navigate("/jobs"); },
    onError: (e) => {
      const d = e instanceof ApiError ? (e.detail as { message?: string; check?: BatchCheck } | undefined) : undefined;
      if (d?.check) setCheck(d.check);
      setMessage(d?.message ? `${d.message[0].toUpperCase()}${d.message.slice(1)}.` : (e as Error).message);
    },
  });

  const load = async (file: File | undefined) => {
    if (!file) return;
    setMessage(null); setCheck(null); runCheck.reset(); submit.reset();
    setFileName(file.name);
    if (!/\.ya?ml$/i.test(file.name)) { setText(null); setMessage("Choose a .yaml or .yml file."); return; }
    if (file.size > MAX_BYTES) { setText(null); setMessage("The file is larger than 256 KB."); return; }
    const t = await file.text();
    setText(t);
    runCheck.mutate(t);
  };

  const clear = () => {
    setFileName(null); setText(null); setCheck(null); setAcc({}); setMessage(null);
    runCheck.reset(); submit.reset();
    if (input.current) input.current.value = "";
  };

  // base-accuracy errors are fixed in the table; every other error must be fixed in the file
  const otherErrors = (r: BatchRow) => r.errors.filter((e) => e.field !== "base_accuracy");
  const rowProblems = (r: BatchRow) => {
    const a = accError(acc[r.index] ?? "");
    return [...(a ? [{ message: a, field: "base_accuracy", line: null }] : []), ...otherErrors(r)];
  };
  const rows = check?.jobs ?? [];
  const ready = rows.filter((r) => rowProblems(r).length === 0).length;
  const fileOk = !!check && check.file_errors.length === 0;
  const allReady = fileOk && rows.length > 0 && ready === rows.length;

  const onSubmit = () => {
    setMessage(null);
    if (!allReady) { setMessage("Fix the errors first. No jobs were created."); return; }
    submit.mutate();
  };

  return (
    <div>
      <div
        onDragOver={(e) => { e.preventDefault(); setDragging(true); }}
        onDragLeave={() => setDragging(false)}
        onDrop={(e) => { e.preventDefault(); setDragging(false); load(e.dataTransfer.files[0]); }}
        className={cx("dropzone", dragging && "is-over")}>
        <span className={cx("dropzone-icon", fileName && "is-set")}><DocumentIcon size={22} /></span>
        <div className="grow">
          <div className="fw-600 truncate">{fileName ?? "Drop a jobs file here"}</div>
          <div className="text-sm muted">
            {check ? `${rows.length} job${rows.length === 1 ? "" : "s"} · drop another file to replace it`
              : "YAML file with one entry per model, up to 20 jobs"}
          </div>
        </div>
        <input ref={input} type="file" accept=".yaml,.yml" hidden onChange={(e) => load(e.target.files?.[0])} />
        <Button variant="outline" startIcon={<UploadIcon size={16} />} onClick={() => input.current?.click()}>Choose file</Button>
      </div>
      <Button size="sm" startIcon={<DownloadIcon size={15} />} href="/api/jobs/batch/sample" download className="mt-8">
        Download sample YAML
      </Button>

      {runCheck.isPending && <Alert tone="info" className="mt-16">Checking the file…</Alert>}
      {runCheck.isError && <Alert tone="error" className="mt-16">{(runCheck.error as Error).message}</Alert>}

      {check && check.file_errors.length > 0 && (
        <Alert tone="error" className="mt-16" title="The file can't be used yet. Fix it and upload it again.">
          <ul>
            {check.file_errors.map((e, i) => <li key={i}>{at(e)}{e.message}</li>)}
          </ul>
        </Alert>
      )}

      {fileOk && rows.length > 0 && (
        <Alert tone={allReady ? "success" : "warning"} className="mt-16">
          {allReady ? `All ${rows.length} jobs are ready to submit.`
            : `${ready} of ${rows.length} jobs ready. Enter missing base accuracy in the table; fix other errors in the file and upload it again.`}
        </Alert>
      )}

      {rows.length > 0 && (
        <div className="panel mt-16" style={{ overflow: "hidden", background: "var(--surface)" }}>
          <Table dense>
            <thead>
              <tr>
                <th style={{ width: 36 }}>#</th>
                <th>Model name</th>
                <th>Model path</th>
                <th style={{ width: 90 }}>Docker cmd</th>
                <th style={{ width: 130 }}>Base acc. (%)</th>
                <th style={{ width: 110 }}>Check</th>
              </tr>
            </thead>
            <tbody>
              {rows.map((r) => {
                const problems = rowProblems(r);
                return (
                  <tr key={r.index}>
                    <td className="top muted">{r.index}</td>
                    <td className="top">
                      {r.model_name ?? <span className="faint">missing</span>}
                      {problems.length > 0 && (
                        <ul className="c-error text-xs" style={{ margin: "4px 0 0", paddingLeft: 16 }}>
                          {problems.map((e, i) => <li key={i}>{at(e)}{e.message}</li>)}
                        </ul>
                      )}
                      {r.warnings.map((w, i) => (
                        <div key={i} className="c-warning text-xs mt-4">{w}</div>
                      ))}
                    </td>
                    <td className="top mono break">{r.model_path ?? "Not given"}</td>
                    <td className="top">{r.has_docker_command ? "Yes" : "No"}</td>
                    <td className="top">
                      <TextField size="sm" value={acc[r.index] ?? ""} placeholder="Required" fullWidth={false}
                        error={!!accError(acc[r.index] ?? "")}
                        onChange={(e) => { setAcc((s) => ({ ...s, [r.index]: e.target.value })); setMessage(null); }}
                        inputMode="decimal" aria-label={`Base accuracy for job ${r.index}`}
                        style={{ width: 100 }} />
                    </td>
                    <td className="top">
                      {problems.length === 0
                        ? <Row gap={4} className="c-success text-sm fw-600"><CheckCircleIcon size={16} /><span>Ready</span></Row>
                        : <Row gap={4} className="c-error text-sm fw-600"><ErrorIcon size={16} /><span>{problems.length} error{problems.length === 1 ? "" : "s"}</span></Row>}
                    </td>
                  </tr>
                );
              })}
            </tbody>
          </Table>
        </div>
      )}

      {message && <Alert tone="error" className="mt-16">{message}</Alert>}
      <Row gap={8} wrap className="mt-16">
        <p className="text-sm muted grow">
          {rows.length > 0 ? "All jobs are created together, or none are. They wait in the queue in file order; a higher priority runs first." : ""}
        </p>
        {fileName && <Button onClick={clear}>Clear</Button>}
        {rows.length > 0 && (
          <Button variant="solid" onClick={onSubmit} disabled={submit.isPending}>
            {submit.isPending ? "Submitting…" : `Submit all (${rows.length} job${rows.length === 1 ? "" : "s"})`}
          </Button>
        )}
      </Row>
    </div>
  );
}



/* ===== FILE: src/pages/Jobs/JobDetailPage.tsx ===== */
import { useState } from "react";
import { Link as RouterLink, useParams } from "react-router-dom";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import {
  Alert, Badge, Button, Card, CardBody, CardHeader, Checkbox, Col, Grid, Link, LinkButton, Loading, Row, Segmented, Spacer,
  Stack, Table, Tabs, Tooltip as UiTooltip, cx,
} from "../../ui";
import { CheckIcon, ChevronLeftIcon, CopyIcon, DownloadIcon } from "../../ui/icons";
import {
  CartesianGrid, Line, LineChart, ResponsiveContainer, Tooltip, XAxis, YAxis,
} from "recharts";
import { ApiError, get, post } from "../../api/client";
import type { Curves, JobDetail, Trial, ValidationReport } from "../../api/jobs";
import AgentTab from "./AgentTab";
import { SourceChip, StatusChip, VerdictChip } from "../../components/common/Chips";
import JobStepper from "../../components/common/JobStepper";
import StaleJobWarning from "../../components/common/StaleJobWarning";
import { LiveLine } from "../../components/common/ServerLog";
import BestSoFarChart, { bestSoFarPoints, retestOf, shortLabel } from "../../components/common/BestSoFarChart";
import {
  CATEGORICAL, ChartLegend, ChartTitle, NoData, TipBox, useAxis, useFirstAnimation,
} from "../../components/common/chartKit";
import { accPct, dateTime, goalText, GROUP_LABEL, ms, num, phaseLabel, ppCheck } from "../../utils/format";
import { cardOf, useAgentRuns } from "../../components/agent/modelCard";
import AccuracySampling from "./AccuracySampling";
import { verifiedJobOf } from "../../components/common/JobStepper";

const TABS = [["overview", "Overview"], ["trials", "Trials"], ["compare", "Compare"], ["agent", "Agent candidates"],
  ["log", "Log"], ["report", "Validation report"]] as const;

export default function JobDetailPage() {
  const id = Number(useParams().id);
  const [tab, setTab] = useState<string>("overview");
  const [selected, setSelected] = useState<number[]>([]);
  const qc = useQueryClient();
  const { data: job, isLoading, error } = useQuery({
    queryKey: ["job", id], queryFn: () => get<JobDetail>(`/jobs/${id}`),
    refetchInterval: (q) => (q.state.data && ["queued", "preparing", "running"].includes(q.state.data.status) ? 5000 : false),
  });
  const cancel = useMutation({
    mutationFn: () => post(`/jobs/${id}/cancel`),
    onSuccess: () => { qc.invalidateQueries({ queryKey: ["job", id] }); qc.invalidateQueries({ queryKey: ["jobs"] }); },
  });

  if (isLoading) return <Loading />;
  if (error || !job) return <Alert tone="error">{(error as Error)?.message ?? "Job not found"}</Alert>;
  const benchTrials = job.trials.filter((t) => t.tps_per_gpu !== null);
  const sel = selected.length ? selected : defaultSelection(job);
  const active = ["queued", "preparing", "running"].includes(job.status);

  return (
    <div>
      <Link to="/jobs" className="row text-sm" style={{ gap: 2, display: "inline-flex" }}><ChevronLeftIcon size={16} /> Jobs</Link>
      <Card className="mt-12">
        <CardBody>
          <div className="job-head">
            <div className="grow">
              <h2 className="title-lg">#{job.id} · {job.model_name}</h2>
              <p className="text-sm muted mt-4" style={{ wordBreak: "break-all" }}>
                <span className="mono">{job.model_path}</span> · base GSM8K {job.base_accuracy}% · goal {goalText(job.goal)} · {job.server_name} · image {job.image ?? "default"}
              </p>
              <ProfileTag job={job} />
            </div>
            <Row gap={8} wrap>
              <StatusChip status={job.status} />
              {job.verdict && <VerdictChip verdict={job.verdict} />}
              {active && (
                <Button size="sm" variant="outline" className="c-error" onClick={() => cancel.mutate()} disabled={cancel.isPending || job.cancel_requested}>
                  {job.cancel_requested ? "Cancelling…" : "Cancel job"}
                </Button>
              )}
            </Row>
          </div>
          <div className="divider" style={{ margin: "16px 0 4px" }} />
          <JobStepper job={job} trials={job.trials} />
          {active && (() => {
            const now = [...job.trials].reverse().find((t) => t.status === "running");
            return now ? (
              <RouterLink to={`/trials/${now.id}`} style={{ color: "inherit", textDecoration: "none", display: "block" }}>
                <LiveLine trial={now} showTrial />
              </RouterLink>
            ) : null;
          })()}
          <StaleJobWarning job={job} />
          <VerifyNotice job={job} />
          {job.stop_reason && !job.stop_reason.startsWith("Verify only") && (
            <Alert tone={job.status === "alerted" || job.status === "failed" ? "error" : "info"} className="mt-8">
              {job.failure_kind === "input" && <b>Input problem — fix the job and submit it again. </b>}
              {job.stop_reason}
            </Alert>
          )}
          {cancel.isError && <Alert tone="error" className="mt-8">{(cancel.error as Error).message}</Alert>}
        </CardBody>
      </Card>

      <Tabs value={tab} onChange={setTab} className="mt-24" items={TABS.map(([k, l]) => ({ value: k as string, label: l }))} />

      {tab === "overview" && <Overview job={job} />}
      {tab === "trials" && <Trials job={job} selected={sel} onToggle={(n) => setSelected((s) => {
        const base = s.length ? s : sel;
        return base.includes(n) ? base.filter((x) => x !== n) : [...base, n];
      })} onCompare={() => setTab("compare")} />}
      {tab === "compare" && <Compare jobId={job.id} trials={benchTrials} selected={sel} onPick={() => setTab("trials")} />}
      {tab === "agent" && <AgentTab job={job} />}
      {tab === "log" && <Log job={job} />}
      {tab === "report" && <Report jobId={job.id} />}
    </div>
  );
}

function defaultSelection(job: JobDetail): number[] {
  const b = job.trials.filter((t) => t.tps_per_gpu !== null);
  const best = job.best?.trial_number;
  const picks = [b[0]?.number, b[Math.floor(b.length / 3)]?.number, b[Math.floor((2 * b.length) / 3)]?.number, best];
  return [...new Set(picks.filter((x): x is number => typeof x === "number"))];
}

function Overview({ job }: { job: JobDetail }) {
  const metric = job.goal?.metric ?? "tps_per_gpu";
  const hasCurve = bestSoFarPoints(job.trials, metric).length > 0;
  const label = metric === "tps_per_gpu" ? "tok/s per GPU" : `${metric.toUpperCase()} p95 (ms)`;
  const accuracy = job.trials.filter((t) => t.phase === "A" || t.phase === "baseline");
  const b = job.best;
  const gain = b?.tps_per_gpu && job.start_tps_per_gpu ? ((b.tps_per_gpu / job.start_tps_per_gpu - 1) * 100).toFixed(0) : null;
  return (
    <Grid>
      <Col xs={12} md={8}>
        <Card className="h100">
          <CardBody>
            <ChartTitle title={`Best-so-far curve · ${label} @ ${job.goal?.concurrency ?? 64} users`}
              sub="Each dot is one speed trial; the orange line is the record. Hover a dot for what it tried." />
            {!hasCurve ? <NoData height={280} text={verifiedJobOf(job.trials) !== null
                ? "Verify only — no speed search: this job re-measured an earlier job's best config (its speed is under Current best)."
                : ["queued", "preparing", "running"].includes(job.status)
                ? "No speed trials yet — they start after the accuracy phase."
                : "No speed trials — the job ended before the speed search."} />
              : <BestSoFarChart trials={job.trials} metric={metric} chosen={["done", "partial", "alerted"].includes(job.status) ? job.best?.trial_number ?? null : null} />}
            <p className="text-xs muted mt-8">
              The search stops when the record improves less than the plateau threshold over the last trials (Settings → Performance & stopping).
            </p>
          </CardBody>
        </Card>
      </Col>
      <Col xs={12} md={4}>
        <Card className="h100 best-card">
          <CardBody>
            <CardHeader title={!b ? "Current best" : job.verdict === "hold" ? `Fastest measured — trial ${b.trial_number} (did not pass the checks)` : `Current best — trial ${b.trial_number}`}
              sub={startSource(job) ? <span className="text-xs">Started from {startSource(job)}</span> : undefined} />
            {!b ? <p className="muted">Not yet — no trial passed the benchmark.</p> : (
              <>
                <div className="best-figure">
                  <span className="num">{num(b.tps_per_gpu)}</span>
                  <span className="text-sm muted"> tok/s/GPU</span>
                  {gain && <Badge tone="success" size="sm" label={`+${gain}% vs start`} className="ml-8" />}
                </div>
                <dl className="kv mt-16" style={{ margin: "16px 0 0" }}>
                  {Object.entries(b.config).map(([k, v]) => (
                    <div key={k} className="contents"><dt className="mono">{k}</dt><dd>{String(v)}</dd></div>
                  ))}
                  <dt>GSM8K</dt><dd>{ppCheck(b.accuracy_delta_pp, b.accuracy_mode)}</dd>
                  <dt>TTFT p95</dt><dd className="num">{ms(b.ttft_p95_ms)}</dd>
                  <dt>TPOT p95</dt><dd className="num">{ms(b.tpot_p95_ms)}</dd>
                </dl>
              </>
            )}
          </CardBody>
        </Card>
      </Col>
      {(job.accuracy_by_sampling ?? []).some((r) => r.this_job) && <Col xs={12}><AccuracySampling job={job} /></Col>}
      <Col xs={12}>
        <Card>
          <CardBody>
            <CardHeader title="Accuracy loop (Phase A)" />
            {accuracy.length === 0 ? <p className="muted">{["queued", "preparing", "running"].includes(job.status) ? "Not started yet." : "Did not run — the job ended before the accuracy checks."}</p> : (
              <Table dense>
                <thead><tr><th>#</th><th>Change and reason</th><th className="right">GSM8K</th><th className="right">vs base</th><th>Result</th></tr></thead>
                <tbody>
                  {accuracy.map((t) => (
                    <tr key={t.id}>
                      <td className="muted num">{t.number}</td><td>{t.planner_reason}</td>
                      <td className="right nowrap num fw-600">{accPct(t.accuracy)}</td>
                      <td className="right nowrap num">{ppCheck(t.accuracy_delta_pp, t.accuracy_mode)}</td><td><StatusChip status={t.status} /></td>
                    </tr>
                  ))}
                </tbody>
              </Table>
            )}
          </CardBody>
        </Card>
      </Col>
    </Grid>
  );
}

const ACCURACY_PHASES = ["baseline", "A", "verify", "fallback"];

/** Which filter a trial belongs to: accuracy steps, one filter per speed-search group, re-tests and stability. */
function filterOf(t: Trial): string {
  if (ACCURACY_PHASES.includes(t.phase)) return "accuracy";
  if (t.phase === "retest" || t.phase === "stability") return "final";
  const g = t.search_group ?? "";
  return g.startsWith("speculative") ? "speculative" : g || "other";
}

const FILTER_LABEL: Record<string, string> = { all: "All", accuracy: "Accuracy", final: "Re-tests & stability",
  agent: "Agent ideas", other: "Other", ...GROUP_LABEL };

function Trials({ job, selected, onToggle, onCompare }: { job: JobDetail; selected: number[]; onToggle: (n: number) => void; onCompare: () => void }) {
  const [group, setGroup] = useState("all");
  // only the filters this job has trials for, in the order the job runs them
  const present = [...new Set(job.trials.map(filterOf))];
  const filters = ["all", ...present.filter((f) => f !== "final"), ...(job.trials.some((t) => t.source === "agent") ? ["agent"] : []),
    ...(present.includes("final") ? ["final"] : [])];
  const rows = job.trials.filter((t) => group === "all" || (group === "agent" ? t.source === "agent" : filterOf(t) === group));
  return (
    <div>
      <Row gap={10} wrap className="mb-12" style={{ rowGap: 10 }}>
        <Segmented size="sm" value={group} onChange={setGroup} items={filters.map((g) => ({ value: g, label: FILTER_LABEL[g] ?? g }))} />
        <Spacer />
        <span className="text-sm muted">{selected.length} selected</span>
        <Button size="sm" variant="solid" onClick={onCompare} disabled={selected.length < 1}>Compare selected</Button>
      </Row>
      <Card>
        <Table dense>
          <thead>
            <tr>
              <th style={{ width: 40 }} /><th>#</th><th>Phase</th><th>Change and reason</th>
              <th>Source</th><th className="right">GSM8K vs base</th><th className="right">tok/s/GPU</th>
              <th className="right">TTFT p95</th><th className="right">TPOT p95</th><th>Status</th>
            </tr>
          </thead>
          <tbody>
            {rows.map((t) => {
              const isBest = job.best?.trial_number === t.number;
              return (
                <tr key={t.id} className={cx(isBest && "is-selected")}>
                  <td>
                    <Checkbox checked={selected.includes(t.number)} disabled={t.tps_per_gpu === null}
                      onChange={() => onToggle(t.number)} aria-label={`select trial ${t.number}`} />
                  </td>
                  <td><Link to={`/trials/${t.id}`} className="num">{t.number}</Link></td>
                  <td className="nowrap">{phaseLabel(t.phase)}{isBest && <Badge size="sm" tone="primary" label="best" className="ml-8" />}</td>
                  <td style={{ minWidth: 260 }}>{t.planner_reason}</td>
                  <td><SourceChip source={t.source} /></td>
                  <td className="right nowrap num">{ppCheck(t.accuracy_delta_pp, t.accuracy_mode)}</td>
                  <td className="right num fw-600">{num(t.tps_per_gpu)}</td>
                  <td className="right nowrap num">{ms(t.ttft_p95_ms)}</td>
                  <td className="right nowrap num">{t.tpot_p95_ms !== null ? `${t.tpot_p95_ms} ms` : "—"}</td>
                  <td><StatusChip status={t.status} /></td>
                </tr>
              );
            })}
          </tbody>
        </Table>
      </Card>
    </div>
  );
}

function Compare({ jobId, trials, selected, onPick }: { jobId: number; trials: Trial[]; selected: number[]; onPick: () => void }) {
  const { data } = useQuery({ queryKey: ["curves", jobId], queryFn: () => get<Curves>(`/jobs/${jobId}/curves`) });
  const chosen = (data?.trials ?? []).filter((c) => selected.includes(c.number));
  const concs = [1, 16, 64, 256];
  const rows = (key: "tps_per_gpu" | "ttft_p95_ms") => concs.map((c) => ({
    c: `c${c}`, ...Object.fromEntries(chosen.map((t) => [`#${t.number}`, t.points.find((p) => p.concurrency === c)?.[key] ?? null])),
  }));
  const cfgs = trials.filter((t) => selected.includes(t.number));
  const keys = [...new Set(cfgs.flatMap((t) => Object.keys(t.config)))].sort();
  const differs = keys.filter((k) => new Set(cfgs.map((t) => JSON.stringify(t.config[k] ?? null))).size > 1);
  const ax = useAxis();
  const animate = useFirstAnimation();
  /** "re-test of #2" for confirm re-runs (same settings as the original), else what the trial tried */
  const what = (n: number) => {
    const t = trials.find((x) => x.number === n);
    if (!t) return "";
    const of = retestOf(t);
    return of !== null ? `re-test of #${of}` : shortLabel(t);
  };

  return (
    <div>
      <Alert tone="info" className="mb-16">
        Comparing {chosen.length} trial(s). Tick trials in the <LinkButton onClick={onPick}>Trials</LinkButton> tab to change the selection.
        {cfgs.some((t) => retestOf(t) !== null) && " A re-test is the same config launched a second time, so its settings match the original."}
      </Alert>
      <Grid>
        {([["tps_per_gpu", "Throughput", "tok/s per GPU — higher is better"], ["ttft_p95_ms", "Time to first token (p95)", "ms — lower is better"]] as const).map(([k, title, sub]) => (
          <Col xs={12} md={6} key={k}>
            <Card className="h100"><CardBody>
              <ChartTitle title={title} sub={`${sub}, by number of users`} />
              <ChartLegend items={chosen.map((t, i) => ({ label: `#${t.number} ${what(t.number)}`, color: CATEGORICAL[i % CATEGORICAL.length] }))} />
              <ResponsiveContainer width="100%" height={240}>
                <LineChart data={rows(k)} margin={{ top: 8, right: 16, bottom: 0, left: 0 }}>
                  <CartesianGrid {...ax.grid} />
                  <XAxis dataKey="c" tick={ax.tick} axisLine={false} tickLine={false} />
                  <YAxis tick={ax.tick} axisLine={false} tickLine={false} width={56} tickFormatter={(v: number) => num(v)} />
                  <Tooltip cursor={{ stroke: ax.c.grid }} content={({ active, payload, label }) => (active && payload?.length ? (
                    <TipBox title={`${String(label).slice(1)} users at once`} lines={payload.map((p) =>
                      `${p.dataKey} ${what(Number(String(p.dataKey).slice(1)))}: ${num(p.value as number)}${k === "ttft_p95_ms" ? " ms" : " tok/s per GPU"}`)} />
                  ) : null)} />
                  {chosen.map((t, i) => <Line isAnimationActive={animate} animationDuration={700} key={t.trial_id} type="monotone"
                    dataKey={`#${t.number}`} stroke={CATEGORICAL[i % CATEGORICAL.length]} strokeWidth={2} connectNulls
                    dot={{ r: 4, fill: CATEGORICAL[i % CATEGORICAL.length], stroke: ax.c.surface, strokeWidth: 2 }} />)}
                </LineChart>
              </ResponsiveContainer>
            </CardBody></Card>
          </Col>
        ))}
        <Col xs={12}>
          <Card><CardBody>
            <CardHeader title="What differs" />
            <Table dense>
              <thead><tr><th>Setting</th>{cfgs.map((t) => <th key={t.id}>#{t.number}</th>)}</tr></thead>
              <tbody>
                <tr><td className="fw-600">What it was</td>{cfgs.map((t) => <td key={t.id}>{what(t.number)}</td>)}</tr>
                {differs.map((k) => (
                  <tr key={k}><td className="mono">{k}</td>{cfgs.map((t) => <td key={t.id}>{t.config[k] === undefined ? "—" : String(t.config[k])}</td>)}</tr>
                ))}
                <tr><td className="fw-600">tok/s/GPU</td>{cfgs.map((t) => <td key={t.id} className="fw-700 num">{num(t.tps_per_gpu)}</td>)}</tr>
                <tr><td>GSM8K</td>{cfgs.map((t) => <td key={t.id} className="num">{ppCheck(t.accuracy_delta_pp, t.accuracy_mode)}</td>)}</tr>
              </tbody>
            </Table>
          </CardBody></Card>
        </Col>
      </Grid>
    </div>
  );
}

function Log({ job }: { job: JobDetail }) {
  const lines = job.trials.map((t) =>
    `${t.started_at ? dateTime(t.started_at) : "—"}  trial ${String(t.number).padStart(2)}  [${t.phase}${t.search_group ? `/${t.search_group}` : ""}]  ${t.status.toUpperCase().padEnd(7)}  ${t.planner_reason ?? ""}${t.tps_per_gpu ? `  → ${num(t.tps_per_gpu)} tok/s/GPU` : ""}${t.accuracy_delta_pp !== null ? `  ${t.phase === "stability" ? "final full GSM8K" : "GSM8K"} ${ppCheck(t.accuracy_delta_pp, t.accuracy_mode)}` : ""}${t.status === "fail" && t.failure_reason ? `\n${" ".repeat(20)}why: ${t.failure_reason}` : ""}`);
  return (
    <Card><CardBody>
      <CardHeader title="Planner log" />
      <pre className="codebox dark" style={{ whiteSpace: "pre", overflowX: "auto" }}>
        {lines.length ? lines.join("\n") : "No trials yet."}
        {job.stop_reason ? `\n\nStop: ${job.stop_reason}` : ""}
      </pre>
      <p className="text-sm muted mt-8">Full server logs per trial are on the trial pages.</p>
    </CardBody></Card>
  );
}

const SECTION_TITLES: Record<string, string> = {
  model_overview: "1. Model overview", serving_recipe: "2. Serving recipe", performance: "3. Performance",
  accuracy: "4. Accuracy", tooling: "5. Tooling", stability: "6. Stability record", verdict: "7. Verdict",
};

/** pairs: show table rows as label / value lines (narrow cards, e.g. the accuracy section) instead of a wide table */
function SectionBody({ value, pairs = false }: { value: unknown; pairs?: boolean }) {
  if (Array.isArray(value)) {
    if (pairs && value.length && typeof value[0] === "object") {
      return (
        <Stack gap={10}>
          {value.map((r, i) => <SectionBody key={i} value={r} />)}
        </Stack>
      );
    }
    if (value.length && typeof value[0] === "object") {
      const keys = Object.keys(value[0] as object);
      return (
        <Table dense>
          <thead><tr>{keys.map((k) => <th key={k}>{k}</th>)}</tr></thead>
          <tbody>{value.map((r, i) => <tr key={i}>{keys.map((k) => <td key={k}>{String((r as Record<string, unknown>)[k] ?? "")}</td>)}</tr>)}</tbody>
        </Table>
      );
    }
    return <ul className="text-sm">{value.map((x, i) => <li key={i}>{String(x)}</li>)}</ul>;
  }
  if (value && typeof value === "object") {
    return (
      <dl className="kv" style={{ margin: 0, gridTemplateColumns: "minmax(110px, max-content) minmax(0, 1fr)" }}>
        {Object.entries(value as Record<string, unknown>).map(([k, v]) => (
          <div key={k} className="contents">
            <dt>{k}</dt>
            <dd>{typeof v === "object" && v !== null ? <SectionBody value={v} pairs={pairs} /> : String(v)}</dd>
          </div>
        ))}
      </dl>
    );
  }
  return <p className="text-sm">{String(value)}</p>;
}

// Verdict reasons that only say something went well: listed after the problems, in a quieter colour.
const GOOD_REASONS = new Set(["Accuracy within the tolerance", "Stability test passed", "All tooling checks passed"]);

function VerdictReasons({ reasons, verdict }: { reasons: string[]; verdict: string | null }) {
  const ordered = [...reasons.filter((r) => !GOOD_REASONS.has(r)), ...reasons.filter((r) => GOOD_REASONS.has(r))];
  return (
    <Alert tone={verdict === "release" ? "success" : verdict === "hold" ? "error" : "warning"} className="mb-16">
      <ul>
        {ordered.map((r, i) => (
          <li key={i} className={GOOD_REASONS.has(r) ? "muted" : undefined}>{r}</li>
        ))}
      </ul>
    </Alert>
  );
}

const PROFILE_HELP: Record<string, string> = {
  approved: "Settings for this exact model, verified on this server.",
  researched: "Settings for this exact model from public sources; not yet verified on this server.",
  family: "Same model family, different model: only the family-wide parts (parsers, required flags, never-change list) are used.",
};

/** A job that only re-checks an earlier job's best config says so plainly, with what was skipped and how to
 *  run a full search instead. */
function VerifyNotice({ job }: { job: JobDetail }) {
  const n = verifiedJobOf(job.trials);
  if (n === null) return null;
  const earlier = n ? <Link to={`/jobs/${n}`}>job #{n}</Link> : "an earlier job";
  const done = ["done", "partial"].includes(job.status);
  return (
    <Alert tone="info" className="mt-8">
      <b>Verify only.</b> This model and setup were already tested in {earlier}, so this job {done ? "re-checked" : "re-checks"} that
      job's best config — one full GSM8K and speed test, then the stability test — instead of searching again.
      Phase A, Phase B and the re-tests are skipped, and the recipe agent's ideas are not tried.
      To search again, submit the job with <i>If this model was tested before</i> set to <b>Fresh search</b>.
    </Alert>
  );
}

/** Where the job's starting config came from: the baseline trial's reason, or the verified job. */
function startSource(job: JobDetail): string | null {
  const n = verifiedJobOf(job.trials);
  if (n !== null) return `the best config of ${n ? `job #${n}` : "an earlier job"} (verify only)`;
  // the first trial on the starting config names where it came from ("Starting config — SGLang cookbook: …")
  for (const t of job.trials) {
    const r = t.planner_reason ?? "";
    const m = /^Starting config — (.*?)(?: — |$)/.exec(r) ?? /— starting config: (.*?)(?: — |$)/.exec(r);
    if (m) return m[1];
  }
  return null;
}

/** "Model card ↗" next to the profile, when the recipe agent found the maker's page for this model. */
function ModelCardLink({ jobId }: { jobId: number }) {
  const card = cardOf(useAgentRuns(jobId).data);
  if (!card?.url || !["read", "gated"].includes(card.card_status ?? "")) return null;
  return (
    <UiTooltip title={card.card_status === "gated" ? "The maker's page on Hugging Face (needs a login to read)" : "The maker's page on Hugging Face, read by the recipe agent"}>
      <Link href={card.url} external className="text-sm">Model card ↗</Link>
    </UiTooltip>
  );
}

function ProfileTag({ job }: { job: JobDetail }) {
  const status = job.profile_status ?? "";
  const label = !job.profile_name
    ? job.status === "queued" ? "chosen when the job starts" : "none — generic settings"
    : status === "family" ? `${job.profile_name} — family only`
    : `${job.profile_name} v${job.profile_version ?? 1} — ${status === "approved" ? "verified" : "not yet verified"}`;
  const color = !job.profile_name ? "neutral" : status === "approved" ? "success" : status === "family" ? "info" : "warning";
  const help = !job.profile_name
    ? job.status === "queued" ? "The model profile is picked when the job starts." : "No profile fits this model: generic settings are used."
    : PROFILE_HELP[status] ?? "";
  return (
    <Row gap={8} wrap className="mt-8">
      <span className="text-sm muted">Model profile</span>
      <UiTooltip title={help}>
        <Badge variant="outline" tone={color} label={label} />
      </UiTooltip>
      <ModelCardLink jobId={job.id} />
    </Row>
  );
}

function Report({ jobId }: { jobId: number }) {
  const { data, isLoading, error } = useQuery({
    queryKey: ["vreport", jobId], queryFn: () => get<ValidationReport>(`/jobs/${jobId}/validation-report`), retry: false,
  });
  if (isLoading) return <Loading />;
  if (error) return <Alert tone="info">{error instanceof ApiError && error.status === 404 ? error.message : (error as Error).message}</Alert>;
  if (!data) return null;
  const dl = (f: string) => `/api/jobs/${jobId}/validation-report/download?format=${f}`;
  return (
    <div>
      <Row gap={10} wrap className="mb-16" style={{ rowGap: 10 }}>
        <VerdictChip verdict={data.verdict} />
        <span className="text-sm muted">Validation report v{data.version} · {dateTime(data.created_at)}</span>
        <Spacer />
        {["md", "xlsx", "json"].map((f, i) => <Button key={f} size="sm" variant="outline" href={dl(f)}
          startIcon={i === 0 ? <DownloadIcon size={14} /> : undefined}>{f === "md" ? "Markdown" : f === "xlsx" ? "Excel" : "JSON"}</Button>)}
      </Row>
      {data.verdict_reasons?.length ? <VerdictReasons reasons={data.verdict_reasons} verdict={data.verdict} /> : null}
      <Grid>
        {Object.entries(SECTION_TITLES).filter(([k]) => k in data.sections).map(([k, title]) => (
          <Col xs={12} md={k === "serving_recipe" ? 12 : 6} key={k}>
            <Card className="h100"><CardBody>
              <CardHeader title={title} />
              <SectionBody value={data.sections[k]} pairs={k === "accuracy"} />
            </CardBody></Card>
          </Col>
        ))}
        {data.final_command && (
          <Col xs={12}>
            <Card><CardBody>
              <CardHeader title="Proposed deployment command" right={<CopyButton text={data.final_command} />} />
              <pre className="codebox dark" style={{ wordBreak: "break-all" }}>{data.final_command}</pre>
              <p className="text-xs muted mt-8">
                The validated configuration, exactly as tested, without the test-only parts (trial folder, datasets, labels).
                Check the container name, port and GPU numbers for the server you deploy on.
              </p>
            </CardBody></Card>
          </Col>
        )}
      </Grid>
    </div>
  );
}


function CopyButton({ text }: { text: string }) {
  const [copied, setCopied] = useState(false);
  return (
    <Button size="sm" variant="outline" startIcon={copied ? <CheckIcon size={14} /> : <CopyIcon size={14} />} onClick={() => {
      navigator.clipboard?.writeText(text).then(() => { setCopied(true); setTimeout(() => setCopied(false), 1500); });
    }}>{copied ? "Copied" : "Copy"}</Button>
  );
}



/* ===== FILE: src/pages/Jobs/JobsPage.tsx ===== */
import {
  AddCircleIcon, BoltIcon, CancelIcon, CheckCircleIcon, ChevronRightIcon, ClockIcon, ErrorIcon, GaugeIcon, HistoryIcon, ListIcon,
  PlayCircleIcon, SearchIcon, ServerIcon, WarningIcon,
} from "../../ui/icons";
import { useMemo, useState, type ReactNode } from "react";
import { useNavigate } from "react-router-dom";
import { useQuery } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, cx, Empty, Loading, Spacer } from "../../ui";
import { get } from "../../api/client";
import type { Job } from "../../api/jobs";
import { StatusChip, VerdictChip } from "../../components/common/Chips";
import { isStale } from "../../components/common/StaleJobWarning";
import { dateTime, duration, goalText, num } from "../../utils/format";

// Same groups as the server's ?status= filter (backend: jobs.py list_jobs).
const GROUPS: Record<string, string[] | null> = {
  all: null, active: ["queued", "preparing", "running"], done: ["done", "partial"], attention: ["failed", "alerted"],
};
const FILTERS: { key: string; label: string; cls: string; icon: ReactNode }[] = [
  { key: "all", label: "All jobs", cls: "", icon: <ListIcon size={19} /> },
  { key: "active", label: "Running & queued", cls: "run", icon: <PlayCircleIcon size={19} /> },
  { key: "done", label: "Done", cls: "ok", icon: <CheckCircleIcon size={19} /> },
  { key: "attention", label: "Needs attention", cls: "bad", icon: <WarningIcon size={19} /> },
];

/** Row colour and icon for each job status. */
const LOOK: Record<string, [string, ReactNode]> = {
  running: ["run", <BoltIcon size={18} />], preparing: ["run", <BoltIcon size={18} />], queued: ["wait", <ClockIcon size={18} />],
  done: ["ok", <CheckCircleIcon size={18} />], partial: ["warn", <WarningIcon size={18} />],
  failed: ["bad", <ErrorIcon size={18} />], alerted: ["bad", <ErrorIcon size={18} />], cancelled: ["off", <CancelIcon size={18} />],
};

export default function JobsPage() {
  const [filter, setFilter] = useState<string>("all");
  const [q, setQ] = useState("");
  const navigate = useNavigate();
  const { data, isLoading, error } = useQuery({
    queryKey: ["jobs", filter], queryFn: () => get<Job[]>(`/jobs?status=${filter}`), refetchInterval: 10_000,
  });
  // counts for the tiles come from the full list (the same cached query the dashboard and menu use)
  const { data: all } = useQuery({ queryKey: ["jobs", "all"], queryFn: () => get<Job[]>("/jobs?status=all"), refetchInterval: 10_000 });
  const count = (k: string) => (all ? all.filter((j) => !GROUPS[k] || GROUPS[k]!.includes(j.status)).length : null);

  const shown = useMemo(() => {
    const t = q.trim().toLowerCase();
    if (!data || !t) return data;
    return data.filter((j) => [String(j.id), j.model_name, j.model_path, j.server_name ?? "", j.status]
      .some((v) => (v ?? "").toLowerCase().includes(t)));
  }, [data, q]);

  return (
    <div>
      <div className="jt-stats" role="radiogroup" aria-label="Filter jobs">
        {FILTERS.map((f) => (
          <button key={f.key} type="button" role="radio" aria-checked={filter === f.key}
            className={cx("jt-stat", f.cls, filter === f.key && "on")} onClick={() => setFilter(f.key)}>
            <span className="jt-stat-ico">{f.icon}</span>
            <span><b>{count(f.key) ?? "—"}</b><small>{f.label}</small></span>
          </button>
        ))}
      </div>

      <Card className="jl-card">
        <div className="jl-bar">
          <label className="jl-search">
            <SearchIcon size={16} />
            <input className="input input-sm" placeholder="Search model, path, server or #id" value={q}
              onChange={(e) => setQ(e.target.value)} aria-label="Search jobs" />
          </label>
          {shown && <span className="jl-count"><b>{shown.length}</b> {shown.length === 1 ? "job" : "jobs"}</span>}
          <Spacer />
          <Button variant="solid" to="/submit" startIcon={<AddCircleIcon size={16} />}>Submit job</Button>
        </div>
        {isLoading && <Loading />}
        {error && <div className="p-16"><Alert tone="error">{(error as Error).message}</Alert></div>}
        {shown && shown.length === 0 && (
          <div className="p-16"><Empty>{q ? "No jobs match your search." : "No jobs here yet."}</Empty></div>
        )}
        {shown && shown.length > 0 && (
          <ul className="jl-list">
            {shown.map((j, i) => {
              const [cls, icon] = LOOK[j.status] ?? ["off", <HistoryIcon size={18} />];
              const open = () => navigate(`/jobs/${j.id}`);
              return (
                <li key={j.id} className={cx("jl-row", cls)} style={{ animationDelay: `${Math.min(i, 12) * 0.03}s` }}
                  role="link" tabIndex={0} onClick={open} onKeyDown={(e) => { if (e.key === "Enter") open(); }}>
                  <span className="jl-ico">{icon}</span>
                  <div className="jl-main">
                    <div className="jl-top">
                      <span className="jl-name" title={j.model_name}>{j.model_name}</span>
                      <span className="jl-id">#{j.id}</span>
                      {isStale(j) && <Badge tone="warning" variant="outline" size="sm" label="no sign of life" />}
                      {j.failure_kind === "input" && <Badge tone="error" variant="outline" size="sm" label="input problem"
                        title="What was submitted is wrong (e.g. the model folder) — fix the job and submit it again" />}
                    </div>
                    <div className="jl-path" title={j.model_path}>{j.model_path}</div>
                    <div className="jl-meta">
                      <span><GaugeIcon size={14} />Goal <b>{goalText(j.goal)}</b></span>
                      <span><ServerIcon size={14} />{j.server_name ?? "—"}</span>
                      <span><ClockIcon size={14} />{dateTime(j.created_at)}</span>
                      {j.started_at && <span><HistoryIcon size={14} />{duration(j.started_at, j.finished_at)}</span>}
                      {j.phase && <span className="jl-phase" title={j.stop_reason ? `${j.phase} — ${j.stop_reason}` : j.phase}>{j.phase}</span>}
                    </div>
                  </div>
                  <div className="jl-side">
                    <div className={cx("jl-best", j.best && j.verdict !== "hold" && "has", j.verdict === "hold" && "is-hold")}
                      title={j.verdict === "hold" ? "The job ended on Hold: its fastest config did not pass the checks" : undefined}>
                      <b>{j.verdict === "hold" ? "none passed" : j.best ? num(j.best.tps_per_gpu) : "—"}</b>
                      <small>best tok/s/GPU</small>
                    </div>
                    <div className="jl-chips">
                      <StatusChip status={j.status} />
                      {j.verdict && <VerdictChip verdict={j.verdict} />}
                    </div>
                    <ChevronRightIcon size={18} className="jl-go" />
                  </div>
                </li>
              );
            })}
          </ul>
        )}
      </Card>
    </div>
  );
}



/* ===== FILE: src/pages/Settings/ServersPanel.tsx ===== */
import { useEffect, useState } from "react";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, CardBody, Col, Grid, Loading, Radio, Row, Select, Spacer, Spinner, Table, TextField } from "../../ui";
import { ServerIcon } from "../../ui/icons";
import { get, post, put } from "../../api/client";
import type { AllSettings, Server, ServerFields, SettingsSection, Task } from "../../api/types";
import { dateTime, serverLabel } from "../../utils/format";

const EMPTY: ServerFields = {
  name: "", host: "", ssh_port: 22, ssh_user: "evalsvc", ssh_key_name: "id_ed25519", role: "test",
  allowed_gpus: "0-7", port_range: "30000-30100", metrics_port: 9400, work_folder: "/data/model-eval",
  grafana_url: "", default_image: null, image_map: {}, enabled: true,
};

function pick(s: Server): ServerFields {
  const { id: _id, last_check: _lc, last_check_at: _la, ...fields } = s;
  return { ...fields, grafana_url: fields.grafana_url ?? "", image_map: fields.image_map ?? {} };
}

const sleep = (ms: number) => new Promise((r) => setTimeout(r, ms));

function CheckSummary({ server }: { server: Server }) {
  const c = server.last_check;
  if (!c) return <Alert tone="info">Not checked yet — click “Test connection”.</Alert>;
  return (
    <Alert tone={c.ok ? "success" : "warning"}>
      <div>
        Last check {server.last_check_at ? dateTime(server.last_check_at) : ""} ·{" "}
        {c.gpu_count} GPUs{c.gpu_memory_gb ? ` (${c.gpu_memory_gb} GB each)` : ""} · driver {c.driver ?? "?"} · CUDA {c.cuda ?? "?"} ·
        Docker {c.docker_version ?? "not available"}
        {c.disk ? ` · disk ${c.disk.free_tb} TB free of ${c.disk.total_tb} TB` : ""} · {c.busy_gpus.length} GPUs busy
      </div>
      {c.errors.map((e) => <div key={e}>⚠ {e}</div>)}
    </Alert>
  );
}

function ServerCard({ server, onSaved }: { server?: Server; onSaved: () => void }) {
  const qc = useQueryClient();
  const [form, setForm] = useState<ServerFields>(server ? pick(server) : EMPTY);
  useEffect(() => { if (server) setForm(pick(server)); }, [server]);
  const set = <K extends keyof ServerFields>(k: K, v: ServerFields[K]) => setForm((f) => ({ ...f, [k]: v }));

  const save = useMutation({
    mutationFn: () => {
      const body = { ...form, grafana_url: form.grafana_url || null, ssh_port: Number(form.ssh_port), metrics_port: Number(form.metrics_port) };
      return server ? put<Server>(`/settings/servers/${server.id}`, body) : post<Server>("/settings/servers", body);
    },
    onSuccess: () => { qc.invalidateQueries({ queryKey: ["servers"] }); onSaved(); },
  });

  const test = useMutation({
    mutationFn: async () => {
      let task = await post<Task>(`/settings/servers/${server!.id}/test`);
      for (let i = 0; i < 60 && (task.status === "queued" || task.status === "running"); i++) {
        await sleep(1500);
        task = await get<Task>(`/tasks/${task.id}`);
      }
      if (task.status === "failed") throw new Error(task.error ?? "check failed");
      if (task.status !== "done") throw new Error("No answer from the worker — is the worker container running?");
      return task;
    },
    onSettled: () => qc.invalidateQueries({ queryKey: ["servers"] }),
  });

  const images = (server?.last_check?.images ?? []).filter((i) => i.sglang);
  const fields: [keyof ServerFields, string, string?][] = [
    ["name", "Name"], ["host", "Host / IP"], ["ssh_port", "SSH port"], ["ssh_user", "SSH user"],
    ["ssh_key_name", "SSH key file name", "File inside the worker's key folder"], ["allowed_gpus", "Allowed GPUs", "GPUs jobs may use, e.g. 0-7 or 0,1 — the utilization metric counts only these"],
    ["port_range", "SGLang port range", "Ports Prometheus already scrapes"], ["metrics_port", "Metrics port"],
    ["work_folder", "Work folder", "Only place cleanup may touch"], ["grafana_url", "Grafana dashboard link"],
  ];

  return (
    <Card className="mb-16">
      <CardBody>
        <Row gap={10} wrap className="mb-16">
          <span className="feature-icon"><ServerIcon size={18} /></span>
          <div className="title">{server ? serverLabel(server) : "New GPU server"}</div>
          {server && <Badge variant="outline" label={server.role} />}
          {server?.last_check && <Badge tone={server.last_check.ok ? "success" : "warning"} label={server.last_check.ok ? "Healthy" : "Needs attention"} />}
          <Spacer />
          {server && (
            <Button variant="outline" onClick={() => test.mutate()} disabled={test.isPending}
              startIcon={test.isPending ? <Spinner size={14} /> : undefined}>
              {test.isPending ? "Testing…" : "Test connection"}
            </Button>
          )}
        </Row>
        {server && <div className="mb-16"><CheckSummary server={server} /></div>}
        {test.isError && <Alert tone="error" className="mb-16">{(test.error as Error).message}</Alert>}

        <Grid gap={18}>
          {fields.map(([k, label, hint]) => (
            <Col xs={12} sm={6} md={4} key={k}>
              <TextField label={label} value={String((form[k] as string | number | null) ?? "")} helperText={hint}
                onChange={(e) => set(k, e.target.value as never)} />
            </Col>
          ))}
          <Col xs={12} sm={6} md={4}>
            <Select label="Role" value={form.role} onChange={(e) => set("role", e.target.value as ServerFields["role"])}
              options={[
                { value: "test", label: "Test (jobs may run)" },
                { value: "production", label: "Production (never deploy)" },
                { value: "disabled", label: "Disabled" },
              ]} />
          </Col>
        </Grid>

        {server && (
          <>
            <div className="subtitle mt-24 mb-8">SGLang images on this server</div>
            {images.length === 0 ? (
              <p className="text-sm muted">Run “Test connection” to list the images.</p>
            ) : (
              <div className="panel" style={{ overflow: "hidden" }}>
                <Table dense>
                  <thead><tr><th style={{ width: 70 }}>Default</th><th>Image</th><th>Size</th><th>Use for model family</th></tr></thead>
                  <tbody>
                    {images.map((img) => {
                      const family = Object.entries(form.image_map ?? {}).find(([, t]) => t === img.tag)?.[0] ?? "";
                      return (
                        <tr key={img.tag}>
                          <td><Radio checked={form.default_image === img.tag} onChange={() => set("default_image", img.tag)} aria-label={`default image ${img.tag}`} /></td>
                          <td className="mono">{img.tag}</td>
                          <td className="muted">{img.size}</td>
                          <td style={{ minWidth: 160 }}>
                            <TextField size="sm" placeholder="e.g. glm" value={family} onChange={(e) => {
                              const map = Object.fromEntries(Object.entries(form.image_map ?? {}).filter(([, t]) => t !== img.tag));
                              if (e.target.value.trim()) map[e.target.value.trim().toLowerCase()] = img.tag;
                              set("image_map", map);
                            }} />
                          </td>
                        </tr>
                      );
                    })}
                  </tbody>
                </Table>
              </div>
            )}
            {images.length > 0 && (
              <p className="text-xs muted mt-8">
                “Use for model family”: a job whose model type or architecture contains this name (e.g. glm) runs on
                this image, unless the job picks an image or its Docker command names one.
              </p>
            )}
          </>
        )}

        {save.isError && <Alert tone="error" className="mt-16">{(save.error as Error).message}</Alert>}
        <div className="divider" style={{ marginTop: 24 }} />
        <Button variant="solid" onClick={() => save.mutate()} disabled={save.isPending}>{save.isPending ? "Saving…" : server ? "Save changes" : "Add server"}</Button>
      </CardBody>
    </Card>
  );
}

const CHECK_MINUTES = [2, 4, 6, 8, 10];

function AutoCheckInterval() {
  const qc = useQueryClient();
  const { data } = useQuery({ queryKey: ["settings"], queryFn: () => get<AllSettings>("/settings") });
  const current = Number(data?.server_checks?.check_every_minutes ?? 2);
  const save = useMutation({
    mutationFn: (minutes: number) => put<SettingsSection>("/settings/server_checks", { check_every_minutes: minutes }),
    onSuccess: () => qc.invalidateQueries({ queryKey: ["settings"] }),
  });
  return (
    <Card className="mb-16"><CardBody>
      <Row gap={20} wrap align="flex-end">
        <Select label="Check servers automatically every" value={String(current)} style={{ width: 260 }} fullWidth={false}
          disabled={save.isPending} onChange={(e) => save.mutate(Number(e.target.value))}
          options={CHECK_MINUTES.map((m) => ({ value: m, label: `${m} minutes` }))} />
        <p className="text-sm muted grow" style={{ flexBasis: 280, paddingBottom: 8 }}>
          Runs the same check as Test connection on every enabled server; the dashboard's GPU utilization updates by itself.
        </p>
      </Row>
      {save.isError && <Alert tone="error" className="mt-12">{(save.error as Error).message}</Alert>}
    </CardBody></Card>
  );
}

export default function ServersPanel() {
  const { data, isLoading, error } = useQuery({ queryKey: ["servers"], queryFn: () => get<Server[]>("/settings/servers") });
  const [adding, setAdding] = useState(false);
  if (isLoading) return <Loading />;
  if (error) return <Alert tone="error">{(error as Error).message}</Alert>;
  return (
    <div>
      <AutoCheckInterval />
      {(data ?? []).map((s) => <ServerCard key={s.id} server={s} onSaved={() => undefined} />)}
      {adding ? <ServerCard onSaved={() => setAdding(false)} /> : <Button variant="outline" onClick={() => setAdding(true)}>+ Add GPU server</Button>}
    </div>
  );
}



/* ===== FILE: src/pages/Settings/sections.ts ===== */
// Field definitions for the generic settings forms (names match the backend schemas).

export type FieldType = "number" | "text" | "bool" | "select" | "intlist" | "secret" | "tflops";

export interface FieldDef {
  key: string;
  label: string;
  type: FieldType;
  hint?: string;
  options?: { value: string; label: string }[];
}

export interface SectionDef {
  key: string;
  label: string;
  intro: string;
  fields: FieldDef[];
}

export const SECTIONS: SectionDef[] = [
  {
    key: "accuracy", label: "Accuracy loop",
    intro: "Phase A: precision ladders until GSM8K is within the tolerance of the base accuracy.",
    fields: [
      { key: "max_iterations", label: "Max accuracy iterations", type: "number" },
      { key: "pass_tolerance_pp", label: "Pass tolerance (%p)", type: "number", hint: "Pass = base accuracy − this value or better" },
      { key: "quick_check_size", label: "Quick check size (questions)", type: "number", hint: "Full check always uses all 1,319" },
      { key: "borderline_rerun_pp", label: "Borderline re-run (%p)", type: "number" },
      { key: "baseline_mismatch_warn_pp", label: "Baseline mismatch warning (%p)", type: "number" },
    ],
  },
  {
    key: "performance", label: "Performance & stopping",
    intro: "Phase B: step-by-step search with dynamic stopping, then the stability test.",
    fields: [
      { key: "plateau_min_gain_pct", label: "Plateau: minimum gain (%)", type: "number" },
      { key: "plateau_window_trials", label: "Plateau window (trials)", type: "number" },
      { key: "trial_skip_below_pct_of_best", label: "Skip trial below (% of best)", type: "number" },
      { key: "max_hours", label: "Safety cap (hours)", type: "number" },
      { key: "max_trials", label: "Safety cap (trials)", type: "number" },
      { key: "stability_minutes", label: "Stability test (minutes)", type: "number" },
      { key: "default_goal", label: "Default goal", type: "select", options: [
        { value: "tps_per_gpu", label: "Throughput — tok/s per GPU" }, { value: "ttft", label: "Lowest TTFT" }, { value: "tpot", label: "Lowest TPOT" }], hint: "Starting value on the Submit page; also used by jobs files and API calls that leave it out" },
      { key: "default_concurrency", label: "Default target concurrency", type: "number", hint: "Starting value on the Submit page; also used by jobs files and API calls that leave it out" },
      { key: "concurrencies", label: "Benchmark concurrencies", type: "intlist", hint: "Comma separated, e.g. 1, 16, 64, 256" },
      { key: "default_workload", label: "Default workload", type: "select", options: [
        { value: "random-8k-1k", label: "random 8k in / 1k out (cookbook)" }, { value: "chat-1k-1k", label: "Chat 1k / 1k" }, { value: "reasoning-1k-8k", label: "Reasoning 1k / 8k" }], hint: "Starting value on the Submit page; also used by jobs files and API calls that leave it out" },
      { key: "max_agent_candidates", label: "Max recipe-agent candidates per job", type: "number" },
    ],
  },
  {
    key: "agent", label: "Recipe agent",
    intro: "Searches GitHub and lmsys.org for serving recipes. Uses a self-hosted, OpenAI-compatible model.",
    fields: [
      { key: "enabled", label: "Recipe agent enabled", type: "bool" },
      { key: "llm_model_name", label: "Model name", type: "text" },
      { key: "llm_url", label: "Model URL", type: "text", hint: "e.g. http://llm-host:8000/v1" },
      { key: "llm_api_key", label: "API key", type: "secret", hint: "Stored encrypted." },
      { key: "recipe_cache_days", label: "Recipe cache age (days)", type: "number",
        hint: "A search is reused for this many days for the same model family and GPU type. 0 = search for every job." },
      { key: "github_token", label: "GitHub token (optional)", type: "secret",
        hint: "Raises GitHub's search limit. Use a classic token with no scopes ticked, or a fine-grained one with \"Public repositories (read-only)\". Stored encrypted." },
    ],
  },
  {
    key: "utilization", label: "Utilization metrics",
    intro: "Weekly report metrics and their targets.",
    fields: [
      { key: "gpu_busy_threshold_pct", label: "GPU busy threshold (%)", type: "number" },
      { key: "gpu_util_target_pct", label: "GPU utilization target (%)", type: "number" },
      { key: "models_validated_target_per_month", label: "Models validated target (per month)", type: "number" },
      { key: "job_completion_target_pct", label: "Job completion target (%)", type: "number" },
      { key: "peak_tflops", label: "GPU peak TFLOPS per GPU (for MFU)", type: "tflops", hint: "Dense (not sparse) tensor TFLOPS from NVIDIA's data sheet. MFU uses the BF16 value; H100, H200 and A100 are known automatically — for B200 / B300 enter it here." },
      { key: "daily_report_time", label: "Daily report time (KST)", type: "text" },
      { key: "weekly_report_day", label: "Weekly report day", type: "select", options: [
        { value: "monday", label: "Monday" }, { value: "friday", label: "Friday" }] },
    ],
  },
  {
    key: "eval_defaults", label: "Eval defaults",
    intro: "The last fallback: used only when neither the job form nor the model's profile sets a value.",
    fields: [
      { key: "thinking", label: "Thinking", type: "select", options: [
        { value: "recipe", label: "Model default" }, { value: "on", label: "On" }, { value: "off", label: "Off" }] },
      { key: "max_tokens", label: "Max tokens", type: "number", hint: "Empty = the model profile's value, else the server's limit" },
      { key: "temperature", label: "Temperature", type: "number" },
      { key: "seed", label: "Seed", type: "number" },
      { key: "few_shot_base_models", label: "Few-shot examples (base models)", type: "number" },
      { key: "deterministic_inference", label: "Deterministic inference during evals", type: "bool" },
    ],
  },
];



/* ===== FILE: src/pages/Trials/TrialDetailPage.tsx ===== */
// Trial page (agreed plan): a plain header, summary tiles, only the charts this trial actually measured, the
// accuracy table with what each check needed, then the configuration and launch command.
import { useState } from "react";
import { useParams } from "react-router-dom";
import { useQuery } from "@tanstack/react-query";
import { Alert, Button, Card, CardBody, CardHeader, Col, Grid, Link, Loading, Row, Table } from "../../ui";
import { CheckIcon, ChevronLeftIcon, CopyIcon } from "../../ui/icons";
import {
  Area, AreaChart, CartesianGrid, LabelList, Line, LineChart, ResponsiveContainer, Tooltip, XAxis, YAxis,
} from "recharts";
import { get } from "../../api/client";
import type { TrialDetail } from "../../api/jobs";
import { SourceChip, StatusChip } from "../../components/common/Chips";
import {
  C, ChartLegend, ChartTitle, StatRow, StatTile, TipBox, pctChange, signed, useAxis, useFirstAnimation, type Tone,
} from "../../components/common/chartKit";
import { accPct, ms, num } from "../../utils/format";
import { AdviceLine, cardOf, pickAdvice, testThinking, useAgentRuns } from "../../components/agent/modelCard";
import { LiveLine, ServerLog } from "../../components/common/ServerLog";

type Ev = TrialDetail["evals"][number];

export default function TrialDetailPage() {
  const id = Number(useParams().id);
  const { data: t, isLoading, error } = useQuery({
    queryKey: ["trial", id], queryFn: () => get<TrialDetail>(`/trials/${id}`),
    // while it runs: live progress line and the server log tail
    refetchInterval: (q) => (q.state.data?.status === "running" ? 10000 : false),
  });
  if (isLoading) return <Loading />;
  if (error || !t) return <Alert tone="error">{(error as Error)?.message ?? "Trial not found"}</Alert>;

  const isStability = t.phase === "stability";
  const isSpeed = t.benches.length > 0;
  const tpsSeries = t.series.find((s) => s.metric === "tps_per_gpu");
  const strip = t.series.find((s) => s.metric === "gpu_mem_used_gb") ?? t.series.find((s) => s.metric === "gpu_util_pct");

  return (
    <div>
      <Link to={`/jobs/${t.job_id}`} className="row text-sm" style={{ gap: 2, display: "inline-flex" }}>
        <ChevronLeftIcon size={16} /> Job #{t.job_id} · {t.job_model_name}
      </Link>
      <Card className="mt-12 mb-16">
        <CardBody>
          <Row gap={8} wrap style={{ rowGap: 8 }}>
            <h2 className="title-lg grow" style={{ minWidth: 200 }}>Trial {t.number} · {kindName(t)}</h2>
            <SourceChip source={t.source} /><StatusChip status={t.status} />
          </Row>
          <p className="text-sm muted mt-4">{whatItDid(t)}</p>
          <LiveLine trial={t} />
          {t.failure_reason && <Alert tone="error" className="mt-12">{t.failure_reason}</Alert>}
        </CardBody>
      </Card>

      <Tiles t={t} />

      {isStability && tpsSeries && (
        <Card className="mb-16"><CardBody>
          <SpeedOverTime title={minutesOf(t) ? `Speed during the ${minutesOf(t)} minutes` : "Speed during the run"}
            series={tpsSeries} strip={strip} averages />
        </CardBody></Card>
      )}

      {isSpeed && <SpeedCharts t={t} />}

      {!isStability && tpsSeries && (
        <Card className="mb-16"><CardBody>
          <SpeedOverTime title={`During the run (${tpsSeries.concurrency ?? 64} users, every ${tpsSeries.interval_s} s)`}
            series={tpsSeries} strip={strip} averages={false} />
        </CardBody></Card>
      )}

      {t.evals.length > 0 && <AccuracyCard t={t} />}

      {!isSpeed && !isStability && t.evals.length === 0 && (
        <Alert tone="info" className="mb-16">{nothingMeasured(t)}</Alert>
      )}

      <Grid>
        <Col xs={12} md={5}>
          <Card className="h100"><CardBody>
            <CardHeader title="Configuration" />
            <dl className="kv" style={{ margin: 0 }}>
              {Object.entries(t.config).map(([k, v]) => {
                // the first trial has nothing to compare with: no "(was —)" on every line
                const changed = t.number > 1 && !!t.diff_from_previous && k in t.diff_from_previous;
                const was = changed ? t.diff_from_previous![k][0] : undefined;
                return (
                  <div key={k} className="contents">
                    <dt className="mono">{k}</dt>
                    <dd className={changed ? "fw-700" : undefined} style={{ wordBreak: "break-all" }}>
                      {String(v)}{changed && <span className="c-primary text-xs fw-500">{was === null || was === undefined ? "  (added)" : `  (was ${String(was)})`}</span>}
                    </dd>
                  </div>
                );
              })}
            </dl>
          </CardBody></Card>
        </Col>
        <Col xs={12} md={7}>
          <LaunchCommand command={t.command} logPath={t.log_path} />
        </Col>
      </Grid>

      <ServerLog text={t.log_tail} logPath={t.log_path} live={t.status === "running"} className="mt-16" />
    </div>
  );
}

// ---------------------------------------------------------------- words

function kindName(t: TrialDetail): string {
  if (t.phase === "baseline") return "accuracy baseline";
  if (t.phase === "A") return "accuracy check";
  if (t.phase === "stability") return "stability test";
  if (t.phase === "retest") return "re-test";
  if (t.phase === "fallback") return "fallback check";
  if (t.phase === "B") return t.search_group === "start" ? "speed test · starting point" : `speed test · ${t.search_group ?? "search"}`;
  return t.phase;
}

function minutesOf(t: TrialDetail): number | null {
  const m = /(\d+)-min/.exec(t.planner_reason ?? "") ?? /(\d+) min/.exec(String(t.stability?.["Duration"] ?? ""));
  return m ? Number(m[1]) : null;
}

function whatItDid(t: TrialDetail): string {
  const r = t.planner_reason ?? "";
  if (t.phase === "stability") {
    const m = /(\d+)-min stability test of trial (\d+)/.exec(r);
    const users = /@ c(\d+)/.exec(String(t.stability?.["Duration"] ?? ""))?.[1] ?? t.series[0]?.concurrency ?? 64;
    if (m) return `${m[1]} minutes at ${users} users on the winning config (trial ${m[2]}), then the final full GSM8K.`;
  }
  if (t.phase === "retest") return `${r} — the same config launched again, to check its speed number is real.`;
  if (t.phase === "baseline") return `${r} — the reference accuracy every faster config is compared with.`;
  return r;
}

function nothingMeasured(t: TrialDetail): string {
  if (["pending", "running"].includes(t.status)) return "Nothing measured yet; this trial is still running.";
  if (t.status === "fail") return "Nothing was measured: this trial failed before its tests ran (see the reason above).";
  return "This trial did not record any measurements.";
}

// ---------------------------------------------------------------- tiles

function evalNeeds(e: Ev, base: number | null): number | null {
  return e.limit_pp !== null && e.limit_pp !== undefined && base !== null ? base - e.limit_pp : null;
}

function evalTone(e: Ev): Tone {
  if (e.mode === "quick" && (e.limit_pp === null || e.limit_pp === undefined)) return "neutral";   // older result: rule unknown
  return e.passed === null ? "neutral" : e.passed ? "good" : "bad";
}

function cutTone(rate: number | null, limit: number | null): Tone {
  if (rate === null || limit === null) return "neutral";
  return rate > limit ? "bad" : rate >= 0.8 * limit ? "warn" : "good";
}

function Tiles({ t }: { t: TrialDetail }) {
  const base = t.base_accuracy ?? null;
  const full = t.evals.find((e) => e.mode === "full");
  const main = full ?? t.evals[0];
  const cut = t.evals.map((e) => e.truncation_rate).filter((x): x is number => x !== null);
  const worstCut = cut.length ? Math.max(...cut) : null;
  const lim = t.truncation_limit ?? null;
  const tiles: JSX.Element[] = [];
  const st = t.stability;

  if (st) {
    const drift = parseFloat(String(st["TPS drift"]));
    const mem = parseFloat(String(st["GPU memory growth"]));
    const errors = Number(st["Errors / crashes"]);
    const ratio = Number(st["TTFT p95 ratio (end / start)"]);
    tiles.push(<StatTile key="res" label="Result" value={String(st["Result"]) === "pass" ? "Pass" : "Fail"}
      valueTone={String(st["Result"]) === "pass" ? "good" : "bad"} note={String(st["Duration"] ?? "")} />);
    tiles.push(<StatTile key="drift" label="Speed drift" value={String(st["TPS drift"])}
      tone={Math.abs(drift) > 10 ? "bad" : "good"} note={Math.abs(drift) > 10 ? "limit ±10%" : "steady (limit ±10%)"} />);
    tiles.push(<StatTile key="err" label="Errors / crashes" value={String(errors)} tone={errors ? "bad" : "good"}
      note={errors ? "must be 0" : "none"} />);
    tiles.push(<StatTile key="mem" label="GPU memory growth" value={String(st["GPU memory growth"])}
      tone={mem >= 4 ? "bad" : "good"} note={mem >= 4 ? "limit under 4 GB" : "no leak (limit 4 GB)"} />);
    if (!Number.isNaN(ratio))
      tiles.push(<StatTile key="ttft" label="TTFT p95 end ÷ start" value={`${ratio}×`} tone={ratio > 1.2 ? "bad" : "good"}
        note="limit 1.2×" />);
  }
  if (t.benches.length) {
    const b = t.benches.find((x) => x.concurrency === 64) ?? t.benches[t.benches.length - 1];
    tiles.push(<StatTile key="tps" label={`tok/s per GPU · ${b.concurrency} users`} value={num(b.tps_per_gpu)} />);
    tiles.push(<StatTile key="ttftb" label={`TTFT p95 · ${b.concurrency} users`} value={ms(b.ttft_ms?.p95)} />);
    tiles.push(<StatTile key="tpot" label={`TPOT p95 · ${b.concurrency} users`} value={b.tpot_ms?.p95 !== undefined ? `${b.tpot_ms.p95} ms` : "—"} />);
    if (b.accept_length !== null) tiles.push(<StatTile key="acc" label="Speculative accept length" value={String(b.accept_length)} />);
  }
  if (main && main.accuracy !== null) {
    const needs = evalNeeds(main, base);
    tiles.push(<StatTile key="gsm" label={main.mode === "full" ? (st ? "Final GSM8K" : "GSM8K · full") : "GSM8K · quick"}
      value={accPct(main.accuracy)} tone={evalTone(main)}
      note={needs !== null ? `needs ≥ ${needs.toFixed(1)}%` : main.delta_pp !== null ? `${signed(main.delta_pp)}%p vs base` : undefined} />);
  }
  if (worstCut !== null) {
    const tone = cutTone(worstCut, lim);
    tiles.push(<StatTile key="cut" label="Cut-off answers" value={`${(worstCut * 100).toFixed(1)}%`} tone={tone}
      note={lim !== null ? `limit ${(lim * 100).toFixed(0)}%${tone === "warn" ? " · close" : tone === "bad" ? " · over" : ""}` : undefined} />);
  }
  return tiles.length ? <StatRow>{tiles}</StatRow> : null;
}

// ---------------------------------------------------------------- charts

const mmssWords = (s: number) => (s >= 60 && s % 60 === 0 ? `${s / 60} min` : `${s} s`);
const mmss = (s: number) => `${Math.floor(s / 60)}:${String(Math.round(s % 60)).padStart(2, "0")}`;
const avg = (xs: number[]) => xs.reduce((a, b) => a + b, 0) / (xs.length || 1);

function SpeedOverTime({ title, series, strip, averages }: {
  title: string; series: TrialDetail["series"][number]; strip?: TrialDetail["series"][number]; averages: boolean;
}) {
  const ax = useAxis();
  const animate = useFirstAnimation();
  const raw = series.points.map(([sec, v]) => ({ sec, v }));
  const k = Math.max(1, Math.round(120 / (series.interval_s || 10)));       // readings in ~2 minutes
  const showAvg = averages && raw.length >= 2 * k + 1;
  const start = showAvg ? avg(raw.slice(0, k).map((p) => p.v)) : null;
  const end = showAvg ? avg(raw.slice(-k).map((p) => p.v)) : null;
  const winMin = Math.round((k * (series.interval_s || 10)) / 60);
  // the average lines are drawn only over the readings they average (first / last window)
  const pts = raw.map((p, i) => ({ ...p, s: showAvg && i < k + (k === 1 ? 1 : 0) ? start : null,
                                    e: showAvg && i >= raw.length - k - (k === 1 ? 1 : 0) ? end : null }));
  const vals = pts.map((p) => p.v);
  const lo = Math.min(...vals), hi = Math.max(...vals), pad = Math.max((hi - lo) * 0.25, hi * 0.03);
  const domain = [Math.max(0, Math.floor((lo - pad) / 50) * 50), Math.ceil((hi + pad) / 50) * 50];
  const isMem = strip?.metric === "gpu_mem_used_gb";
  const stripPts = (strip?.points ?? []).map(([sec, v]) => ({ sec, v }));
  const stripTop = isMem ? Math.max(1, Math.ceil(Math.max(...stripPts.map((p) => p.v), 0) * 1.15 / 10) * 10) : 100;
  const maxSec = Math.max(...pts.map((p) => p.sec), ...stripPts.map((p) => p.sec), 0);
  const xProps = { dataKey: "sec", type: "number" as const, domain: [0, maxSec], tickFormatter: mmss, tick: ax.tick,
                   axisLine: false, tickLine: false };
  const sub = showAvg
    ? <>tok/s per GPU, measured every {mmssWords(series.interval_s)}. Dashed lines = average of the first and last {winMin > 0 ? `${winMin} minute${winMin === 1 ? "" : "s"}` : "readings"}{start && end
        ? <> ({num(start)} → {num(end)}, <b>{signed(pctChange(end, start))}%</b>)</> : null}; close together means no slowdown.</>
    : <>tok/s per GPU while the benchmark ran, measured every {mmssWords(series.interval_s)}.</>;
  return (
    <div>
      <ChartTitle title={title} sub={sub} />
      <ChartLegend items={[{ label: "tok/s per GPU", color: C.blue, shape: "line" },
        ...(showAvg ? [{ label: "start / end average", color: C.grey, shape: "dash" as const }] : []),
        ...(strip ? [{ label: isMem ? "GPU memory used (GB)" : "GPUs busy (%)", color: C.aqua, shape: "square" as const }] : [])]} />
      <ResponsiveContainer width="100%" height={220}>
        <LineChart data={pts} margin={{ top: 16, right: 16, bottom: 0, left: 4 }} syncId={`t${series.metric}`}>
          <CartesianGrid {...ax.grid} />
          <XAxis {...xProps} hide={!!strip} />
          <YAxis domain={domain} tick={ax.tick} axisLine={false} tickLine={false} width={56} tickFormatter={(v: number) => num(v)} />
          <Tooltip cursor={{ stroke: ax.c.grid }} content={({ active, payload }) => {
            const p = active && payload?.length ? (payload[0].payload as { sec: number; v: number }) : null;
            return p ? <TipBox title={`at ${mmss(p.sec)}`} lines={[`${num(p.v)} tok/s per GPU`,
              start ? `${signed(pctChange(p.v, start))}% vs the start average` : ""]} /> : null;
          }} />
          {showAvg && <Line dataKey="s" stroke={C.grey} strokeWidth={1.5} strokeDasharray="5 4" dot={false} activeDot={false}
                isAnimationActive={false} connectNulls={false}>
            <LabelList dataKey="s" content={(p: { x?: number | string; y?: number | string; index?: number }) => (p.index === 0 && start !== null
              ? <text x={Number(p.x ?? 0) + 2} y={Number(p.y ?? 0) - 7} fontSize={11} fill={ax.c.ink}>start {num(start)}</text> : null)} />
          </Line>}
          {showAvg && <Line dataKey="e" stroke={C.grey} strokeWidth={1.5} strokeDasharray="5 4" dot={false} activeDot={false}
                isAnimationActive={false} connectNulls={false}>
            <LabelList dataKey="e" content={(p: { x?: number | string; y?: number | string; index?: number }) => (p.index === pts.length - 1 && end !== null
              ? <text x={Number(p.x ?? 0) - 2} y={Number(p.y ?? 0) - 7} fontSize={11} fill={ax.c.ink} textAnchor="end">end {num(end)}</text> : null)} />
          </Line>}
          <Line type="monotone" dataKey="v" stroke={C.blue} strokeWidth={2} activeDot={{ r: 5 }}
                dot={raw.length <= 30 ? { r: 3.5, fill: C.blue, stroke: ax.c.surface, strokeWidth: 1.5 } : false}
                isAnimationActive={animate} animationDuration={700} />
        </LineChart>
      </ResponsiveContainer>
      {strip && stripPts.length > 0 && (
        <ResponsiveContainer width="100%" height={80}>
          <AreaChart data={stripPts} margin={{ top: 4, right: 16, bottom: 0, left: 4 }} syncId={`t${series.metric}`}>
            <CartesianGrid {...ax.grid} />
            <XAxis {...xProps} />
            <YAxis domain={[0, stripTop]} ticks={[0, stripTop]} tick={ax.tick} axisLine={false} tickLine={false} width={56}
                   tickFormatter={(v: number) => (isMem ? `${Math.round(v)} GB` : `${v}%`)} />
            <Tooltip cursor={{ stroke: ax.c.grid }} content={({ active, payload }) => {
              const p = active && payload?.length ? (payload[0].payload as { sec: number; v: number }) : null;
              return p ? <TipBox title={`at ${mmss(p.sec)}`} lines={[isMem ? `GPU memory used ${p.v.toFixed(1)} GB` : `GPUs busy ${Math.round(p.v)}%`]} /> : null;
            }} />
            <Area type="monotone" dataKey="v" stroke={C.aqua} fill={C.aqua} fillOpacity={0.12} strokeWidth={1.5}
                  isAnimationActive={animate} animationDuration={700} />
          </AreaChart>
        </ResponsiveContainer>
      )}
    </div>
  );
}

function SpeedCharts({ t }: { t: TrialDetail }) {
  const ax = useAxis();
  const animate = useFirstAnimation();
  const rows = t.benches.map((b) => ({ users: b.concurrency, tps: b.tps_per_gpu, ttft: b.ttft_ms?.p95 ?? null, tpot: b.tpot_ms?.p95 ?? null }));
  const hasAccept = t.benches.some((b) => b.accept_length !== null && b.accept_length !== undefined);
  const charts = [
    { key: "tps", title: "Throughput", sub: "tok/s per GPU — higher is better", color: C.blue, fmt: (v: number) => num(v) },
    { key: "ttft", title: "Time to first token (p95)", sub: "ms — lower is better", color: C.orange, fmt: (v: number) => num(v) },
    { key: "tpot", title: "Time per output token (p95)", sub: "ms — lower is better", color: C.violet, fmt: (v: number) => String(v) },
  ] as const;
  return (
    <>
      <Grid className="mb-16">
        {charts.map((c) => (
          <Col xs={12} md={4} key={c.key}>
            <Card className="h100"><CardBody>
              <ChartTitle title={c.title} sub={`${c.sub}, by number of users`} />
              <ResponsiveContainer width="100%" height={200}>
                <LineChart data={rows} margin={{ top: 18, right: 14, bottom: 0, left: 0 }}>
                  <CartesianGrid {...ax.grid} />
                  <XAxis dataKey="users" tick={ax.tick} axisLine={false} tickLine={false} tickFormatter={(v) => `${v}`} />
                  <YAxis tick={ax.tick} axisLine={false} tickLine={false} width={48} tickFormatter={(v: number) => num(v)} />
                  <Tooltip cursor={{ stroke: ax.c.grid }} content={({ active, payload }) => {
                    const p = active && payload?.length ? (payload[0].payload as Record<string, number>) : null;
                    return p ? <TipBox title={`${p.users} users at once`} lines={[`throughput ${num(p.tps)} tok/s per GPU`,
                      `TTFT p95 ${num(p.ttft)} ms`, `TPOT p95 ${p.tpot ?? "—"} ms`]} /> : null;
                  }} />
                  <Line type="monotone" dataKey={c.key} stroke={c.color} strokeWidth={2} connectNulls
                        dot={{ r: 4, fill: c.color, stroke: ax.c.surface, strokeWidth: 2 }}
                        isAnimationActive={animate} animationDuration={700}>
                    <LabelList dataKey={c.key} position="top" offset={8} fontSize={11} fill={ax.c.ink}
                               formatter={(v: number | null) => (v === null ? "" : c.fmt(v))} />
                  </Line>
                </LineChart>
              </ResponsiveContainer>
              <div className="text-xs faint tc">users (requests at the same time)</div>
            </CardBody></Card>
          </Col>
        ))}
      </Grid>
      <Card className="mb-16"><CardBody>
        <CardHeader title="Benchmark numbers" />
        <Table dense>
          <thead><tr><th>Users</th><th className="right">tok/s per GPU</th><th className="right">Total tok/s</th>
            <th className="right">TTFT p50 / p95</th><th className="right">TPOT p50 / p95</th>
            {hasAccept && <th className="right">Accept length</th>}</tr></thead>
          <tbody>{t.benches.map((b) => (
            <tr key={b.concurrency}><td>{b.concurrency} <span className="muted">· {b.num_gpus} GPUs</span></td>
              <td className="right num fw-600">{num(b.tps_per_gpu)}</td><td className="right num">{num(b.tps_total)}</td>
              <td className="right num">{ms(b.ttft_ms?.p50)} / {ms(b.ttft_ms?.p95)}</td>
              <td className="right num">{b.tpot_ms?.p50 ?? "—"} / {b.tpot_ms?.p95 ?? "—"} ms</td>
              {hasAccept && <td className="right num">{b.accept_length ?? "—"}</td>}</tr>
          ))}</tbody>
        </Table>
      </CardBody></Card>
    </>
  );
}

// ---------------------------------------------------------------- accuracy

/** The settings line: every sampling / thinking setting the check ran with, never cut off. */
export function settingsLine(harness: string | null, s: Record<string, unknown> | null | undefined): string {
  const parts: string[] = [];
  const tool = (harness ?? "").split(" + ")[0].trim();
  if (tool) parts.push(tool);
  const st = s ?? {};
  const names: [string, string][] = [["temperature", "temperature"], ["top_p", "top_p"], ["top_k", "top_k"], ["min_p", "min_p"],
    ["presence_penalty", "presence penalty"], ["repetition_penalty", "repetition penalty"], ["max_tokens", "max tokens"]];
  for (const [k, label] of names)
    if (st[k] !== undefined && st[k] !== null) parts.push(`${label} ${k === "max_tokens" ? num(Number(st[k])) : String(st[k])}`);
  const ctk = (st.chat_template_kwargs ?? {}) as Record<string, unknown>;
  const thinking = st.thinking === "on" || ctk.enable_thinking === true ? "on"
    : st.thinking === "off" || ctk.enable_thinking === false ? "off" : null;
  if (thinking) parts.push(`thinking ${thinking}`);
  const effort = st.reasoning_effort ?? ctk.reasoning_effort;
  if (effort) parts.push(`reasoning effort ${String(effort)}`);
  // every other chat-template field that was sent (e.g. DeepSeek's "thinking": false), as sent
  for (const [k, v] of Object.entries(ctk))
    if (!["enable_thinking", "reasoning_effort"].includes(k)) parts.push(`${k.replace(/_/g, " ")} ${typeof v === "object" ? JSON.stringify(v) : String(v)}`);
  if ((harness ?? "").startsWith("few_shot") && st.few_shot) parts.push(`${String(st.few_shot)}-shot`);
  if (st.temperature === undefined) parts.push("temperature: server default");
  return parts.join(" · ");
}

/** The maker's sampling advice from the model card, next to what this check sent (differences in amber). */
function CardAdvice({ jobId, settings }: { jobId: number; settings: Record<string, unknown> | null | undefined }) {
  const card = cardOf(useAgentRuns(jobId).data);
  const st = settings ?? {};
  const thinking = testThinking(st) ?? "off";
  const advice = pickAdvice(card?.sampling, thinking);
  return advice ? <AdviceLine advice={advice} used={st} url={card?.url} /> : null;
}

function AccuracyCard({ t }: { t: TrialDetail }) {
  const base = t.base_accuracy ?? null;
  const lim = t.truncation_limit ?? null;
  const hasInvalid = t.evals.some((e) => e.invalid_rate !== null);
  const lines = [...new Set(t.evals.map((e) => settingsLine(e.harness, e.settings)))];
  const near = t.evals.some((e) => e.truncation_rate !== null && lim !== null && e.truncation_rate >= 0.8 * lim);
  const color = (tone: Tone) => (tone === "good" ? "c-success" : tone === "bad" ? "c-error" : tone === "warn" ? "c-warning" : "");
  return (
    <Card className="mb-16"><CardBody>
      <ChartTitle title="Accuracy" sub={lines.join("  |  ")} />
      <CardAdvice jobId={t.job_id} settings={t.evals[0]?.settings} />
      <Table dense wrapClassName="mt-12">
        <thead><tr><th>Test</th><th className="right">Score</th><th className="right">Needs</th>
          <th className="right">vs base</th><th className="right">Cut off</th>
          {hasInvalid && <th className="right">No answer</th>}</tr></thead>
        <tbody>{t.evals.map((e, i) => {
          const needs = evalNeeds(e, base);
          return (
            <tr key={i}>
              <td>{e.dataset.toUpperCase()} · {e.mode === "full" ? "full" : t.phase === "stability" ? "quick after the run" : "quick"} · {num(e.num_examples)}{e.harness?.includes("borderline") ? " (mean of 2 runs)" : ""}</td>
              <td className={`right nowrap num fw-600 ${color(evalTone(e))}`}>{accPct(e.accuracy)}</td>
              <td className="right nowrap num">{needs !== null ? `≥ ${needs.toFixed(1)}%` : "—"}</td>
              <td className="right nowrap num">{e.delta_pp !== null ? `${signed(e.delta_pp)}%p` : "—"}</td>
              <td className={`right nowrap num ${color(cutTone(e.truncation_rate, lim))}`}>{e.truncation_rate !== null ? `${(e.truncation_rate * 100).toFixed(1)}%` : "—"}</td>
              {hasInvalid && <td className="right num">{e.invalid_rate !== null ? `${(e.invalid_rate * 100).toFixed(1)}%` : "—"}</td>}
            </tr>
          );
        })}</tbody>
      </Table>
      {near && lim !== null && (
        <p className="text-sm c-warning mt-8">
          Cut-off answers are close to the {(lim * 100).toFixed(0)}% limit — answers that hit the token limit, usually the model repeating itself.
        </p>
      )}
      <p className="text-xs muted mt-8">
        Needs = the base score minus the allowed drop (full test: the tolerance; quick test: tolerance + a margin for its smaller sample).
      </p>
    </CardBody></Card>
  );
}

// ---------------------------------------------------------------- launch command

/** Only the SGLang part, one setting per line; Copy copies the whole docker command. */
export function sglangLines(command: string): string {
  const i = command.search(/python3? -m sglang\.launch_server|sglang\.launch_server/);
  const part = i >= 0 ? command.slice(i) : command;
  return part.split(/\s+(?=--)/).join("\n  ");
}

function LaunchCommand({ command, logPath }: { command: string | null; logPath: string | null }) {
  const [copied, setCopied] = useState(false);
  return (
    <Card className="h100"><CardBody>
      <CardHeader title="Launch command" right={command && (
        <Button size="sm" variant="outline" startIcon={copied ? <CheckIcon size={14} /> : <CopyIcon size={14} />} onClick={() => {
          navigator.clipboard?.writeText(command).then(() => { setCopied(true); setTimeout(() => setCopied(false), 1500); });
        }}>{copied ? "Copied" : "Copy full command"}</Button>
      )} />
      <pre className="codebox dark" style={{ wordBreak: "break-all" }}>
        {command ? sglangLines(command) : "Not available: the trial did not start a server."}
      </pre>
      {logPath && <p className="text-xs muted mt-8">Server log: <span className="mono">{logPath}</span></p>}
    </CardBody></Card>
  );
}



/* ===== FILE: src/styles/app.css ===== */
/* ==========================================================================
   Model Eval design system. Hand-written CSS over the small UI kit in src/ui.
   1. Tokens (light / dark)   2. Base   3. Layout & utilities   4. Components
   5. App shell   6. Page pieces   7. Logo
   Light mode only.
   ========================================================================== */

/* 1. Tokens ---------------------------------------------------------------- */
:root {
  color-scheme: light only;
  --font: "Segoe UI", system-ui, -apple-system, Roboto, "Helvetica Neue", Arial, sans-serif;
  --font-display: "Segoe UI", system-ui, -apple-system, Roboto, "Helvetica Neue", Arial, sans-serif;
  --mono: "JetBrains Mono Variable", "JetBrains Mono", "Cascadia Code", "SF Mono", ui-monospace, Menlo, Consolas, monospace;

  /* canvas: cool porcelain with a faint indigo wash at the top */
  --bg: #f4f5f9;
  --bg-wash: radial-gradient(1100px 420px at 70% -120px, rgba(16, 185, 129, 0.09), transparent 70%),
             radial-gradient(800px 360px at 0% -80px, rgba(14, 165, 233, 0.06), transparent 70%);
  --surface: #ffffff;
  --surface-2: #f9fafc;
  --surface-3: #f0f2f7;
  --hover: rgba(30, 36, 80, 0.04);
  --border: #e5e7ef;
  --border-strong: #d3d7e3;
  --text: #121528;
  --text-2: #586079;
  --text-3: #9198ae;

  --primary: #059669;
  --primary-hover: #047857;
  --primary-soft: #e7f8f1;
  --primary-ink: #047857;
  --on-primary: #ffffff;
  --primary-grad: linear-gradient(135deg, #10B981 0%, #0EA5E9 100%);
  --success: #15803d;   --success-soft: #ecf8ef;  --success-line: #bfe5c8;
  --warning: #b8650a;   --warning-soft: #fdf3e5;  --warning-line: #f2d2a2;
  --error: #d1393f;     --error-soft: #fdeeee;    --error-line: #f4c3c5;
  --info: #1f6fd1;      --info-soft: #ebf3fe;     --info-line: #bcd5f6;
  --accent: #0e7fa8;    --accent-soft: #e6f6fd;   --accent-line: #b5e3f6;
  --gold: #0284c7;

  --radius-xl: 20px;
  --radius-lg: 16px;
  --radius: 12px;
  --radius-sm: 9px;

  --shadow-xs: 0 1px 2px rgba(18, 21, 40, 0.05);
  --shadow-sm: 0 1px 2px rgba(18, 21, 40, 0.04), 0 4px 14px -6px rgba(18, 21, 40, 0.08);
  --shadow-md: 0 18px 44px -18px rgba(18, 21, 40, 0.28), 0 3px 8px rgba(18, 21, 40, 0.05);
  --shadow-lift: 0 2px 4px rgba(18, 21, 40, 0.04), 0 14px 32px -14px rgba(5, 120, 87, 0.22);
  --ring: 0 0 0 3.5px rgba(16, 185, 129, 0.2);
  --btn-shadow: rgba(5, 120, 87, 0.32);

  /* sidebar: light pearl with a whisper of indigo, hairline border, accent only on the active page */
  --side-bg: #ffffff;
  --side-bg-2: #f3fbf8;
  --side-text: #5a6075;
  --side-text-strong: #121528;
  --side-hover: rgba(16, 185, 129, 0.06);
  --side-active: linear-gradient(90deg, rgba(16, 185, 129, 0.11), rgba(16, 185, 129, 0.02));
  --side-active-text: #ffffff;
  --side-line: #e7e8f2;
  --side-accent: linear-gradient(180deg, #10B981, #0EA5E9);
  --side-accent-ink: #059669;

  --ease: cubic-bezier(0.2, 0.8, 0.2, 1);
}

/* 2. Base ------------------------------------------------------------------ */
*, *::before, *::after { box-sizing: border-box; }
html { -webkit-text-size-adjust: 100%; }
body {
  margin: 0;
  font-family: var(--font);
  font-size: 14px;
  line-height: 1.55;
  color: var(--text);
  background: var(--bg);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  font-feature-settings: "cv11", "ss01", "ss03";
  text-rendering: optimizeLegibility;
}
h1, h2, h3, h4, h5, h6, p { margin: 0; }
ul, ol { margin: 0; padding-left: 20px; }
button, input, select, textarea { font: inherit; color: inherit; }
b, strong { font-weight: 600; }
hr { border: 0; }
::selection { background: color-mix(in srgb, var(--primary) 22%, transparent); color: var(--text); }
:focus-visible { outline: 2px solid var(--primary); outline-offset: 2px; border-radius: 4px; }
code, pre, .mono { font-family: var(--mono); font-size: 0.85em; }
pre { margin: 0; }
svg.icon { flex: none; display: inline-block; vertical-align: middle; }

/* thin, quiet scrollbars */
* { scrollbar-width: thin; scrollbar-color: var(--border-strong) transparent; }
::-webkit-scrollbar { width: 10px; height: 10px; }
::-webkit-scrollbar-thumb { background: var(--border-strong); border-radius: 10px; border: 3px solid transparent; background-clip: content-box; }

/* 3. Layout & utilities ---------------------------------------------------- */
.row { display: flex; flex-direction: row; min-width: 0; }
.row.wrap { flex-wrap: wrap; }
.stack { display: flex; flex-direction: column; min-width: 0; }
.grow { flex: 1 1 auto; min-width: 0; }
.center { display: grid; place-items: center; }
.contents { display: contents; }
.block { display: block; }
.minw0 { min-width: 0; }
.h100 { height: 100%; }
.relative { position: relative; }

.grid12 { display: grid; grid-template-columns: repeat(12, minmax(0, 1fr)); align-items: stretch; }
.grid12 > .col { min-width: 0; }
.c-1 { grid-column: span 1; } .c-2 { grid-column: span 2; } .c-3 { grid-column: span 3; } .c-4 { grid-column: span 4; }
.c-5 { grid-column: span 5; } .c-6 { grid-column: span 6; } .c-7 { grid-column: span 7; } .c-8 { grid-column: span 8; }
.c-9 { grid-column: span 9; } .c-10 { grid-column: span 10; } .c-11 { grid-column: span 11; } .c-12 { grid-column: span 12; }
@media (min-width: 600px) {
  .sm-1 { grid-column: span 1; } .sm-2 { grid-column: span 2; } .sm-3 { grid-column: span 3; } .sm-4 { grid-column: span 4; }
  .sm-5 { grid-column: span 5; } .sm-6 { grid-column: span 6; } .sm-7 { grid-column: span 7; } .sm-8 { grid-column: span 8; }
  .sm-9 { grid-column: span 9; } .sm-10 { grid-column: span 10; } .sm-11 { grid-column: span 11; } .sm-12 { grid-column: span 12; }
}
@media (min-width: 900px) {
  .md-1 { grid-column: span 1; } .md-2 { grid-column: span 2; } .md-3 { grid-column: span 3; } .md-4 { grid-column: span 4; }
  .md-5 { grid-column: span 5; } .md-6 { grid-column: span 6; } .md-7 { grid-column: span 7; } .md-8 { grid-column: span 8; }
  .md-9 { grid-column: span 9; } .md-10 { grid-column: span 10; } .md-11 { grid-column: span 11; } .md-12 { grid-column: span 12; }
}
@media (min-width: 1200px) {
  .lg-1 { grid-column: span 1; } .lg-2 { grid-column: span 2; } .lg-3 { grid-column: span 3; } .lg-4 { grid-column: span 4; }
  .lg-5 { grid-column: span 5; } .lg-6 { grid-column: span 6; } .lg-7 { grid-column: span 7; } .lg-8 { grid-column: span 8; }
  .lg-9 { grid-column: span 9; } .lg-10 { grid-column: span 10; } .lg-11 { grid-column: span 11; } .lg-12 { grid-column: span 12; }
}

/* spacing: 4 · 8 · 12 · 16 · 24 · 32 */
.mt-4 { margin-top: 4px; } .mt-8 { margin-top: 8px; } .mt-12 { margin-top: 12px; } .mt-16 { margin-top: 16px; } .mt-24 { margin-top: 24px; } .mt-32 { margin-top: 32px; }
.mb-4 { margin-bottom: 4px; } .mb-8 { margin-bottom: 8px; } .mb-12 { margin-bottom: 12px; } .mb-16 { margin-bottom: 16px; } .mb-24 { margin-bottom: 24px; }
.my-8 { margin-block: 8px; } .ml-4 { margin-left: 4px; } .ml-8 { margin-left: 8px; }
.p-16 { padding: 16px; }

/* type */
.title-lg { font-family: var(--font-display); font-size: 24px; font-weight: 700; letter-spacing: -0.025em; line-height: 1.25; }
.title { font-family: var(--font-display); font-size: 16px; font-weight: 700; letter-spacing: -0.015em; line-height: 1.35; }
.subtitle { font-size: 13px; font-weight: 600; letter-spacing: 0.01em; }
.text { font-size: 14px; }
.text-sm { font-size: 13px; line-height: 1.55; }
.text-xs { font-size: 12px; line-height: 1.45; }
.text-2xs { font-size: 11px; line-height: 1.4; }
.overline { font-size: 11px; font-weight: 650; letter-spacing: 0.1em; text-transform: uppercase; color: var(--text-3); }
.muted { color: var(--text-2); }
.faint { color: var(--text-3); }
.fw-500 { font-weight: 500; } .fw-600 { font-weight: 600; } .fw-700 { font-weight: 700; }
.num { font-variant-numeric: tabular-nums; }
.nowrap { white-space: nowrap; }
.truncate { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; min-width: 0; }
.break { word-break: break-word; overflow-wrap: anywhere; }
.right { text-align: right; }
.tc { text-align: center; }
.pre { white-space: pre-wrap; }
.c-primary { color: var(--primary); } .c-success { color: var(--success); } .c-warning { color: var(--warning); }
.c-error { color: var(--error); } .c-info { color: var(--info); } .c-accent { color: var(--accent); }

/* 4. Components ------------------------------------------------------------ */

/* card */
.card {
  position: relative;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-sm);
  min-width: 0;
  transition: box-shadow 0.25s var(--ease), border-color 0.25s;
}
.card-flat { box-shadow: none; }
.card-body { padding: 22px 24px; }
.card-body > :last-child { margin-bottom: 0; }
@media (max-width: 599px) { .card-body { padding: 16px; } }
.card-head { margin-bottom: 16px; }
.card-title {
  font-family: var(--font-display); font-size: 15.5px; font-weight: 700; letter-spacing: -0.015em; line-height: 1.4;
  display: flex; align-items: center; gap: 9px;
}
.card-title::before {
  content: ""; width: 4px; height: 15px; border-radius: 4px; flex: none;
  background: var(--primary-grad);
}
.panel { border: 1px solid var(--border); border-radius: var(--radius); background: var(--surface-2); }

.divider { height: 1px; background: linear-gradient(90deg, var(--border), var(--border) 70%, transparent); margin: 18px 0; }

/* buttons */
.btn {
  --h: 38px;
  position: relative;
  display: inline-flex; align-items: center; justify-content: center; gap: 7px;
  height: var(--h); padding: 0 15px;
  border-radius: var(--radius-sm);
  border: 1px solid transparent;
  font-size: 13.5px; font-weight: 600; letter-spacing: 0.002em; line-height: 1;
  white-space: nowrap; text-decoration: none; cursor: pointer; user-select: none;
  transition: background-color 0.15s, border-color 0.15s, color 0.15s, box-shadow 0.2s, transform 0.08s, filter 0.15s;
}
.btn:active:not(:disabled) { transform: translateY(1px); }
.btn-sm { --h: 31px; padding: 0 11px; font-size: 12.5px; gap: 5px; border-radius: 8px; }
.btn-lg { --h: 44px; padding: 0 20px; font-size: 14.5px; border-radius: 11px; }
.btn-block { display: flex; width: 100%; }
.btn-icon { display: inline-flex; margin-inline: -2px; }
.btn-solid {
  background: var(--primary-grad); color: var(--on-primary);
  box-shadow: 0 1px 2px var(--btn-shadow), 0 6px 16px -8px var(--btn-shadow), inset 0 1px 0 rgba(255, 255, 255, 0.18);
}
.btn-solid:hover { filter: brightness(1.07) saturate(1.05); box-shadow: 0 1px 2px var(--btn-shadow), 0 10px 22px -10px var(--btn-shadow), inset 0 1px 0 rgba(255, 255, 255, 0.22); }
.btn-outline { background: var(--surface); color: var(--text); border-color: var(--border-strong); box-shadow: var(--shadow-xs); }
.btn-outline:hover { background: var(--surface-2); border-color: color-mix(in srgb, var(--primary) 45%, var(--border-strong)); color: var(--primary-ink); }
.btn-ghost { background: transparent; color: var(--primary); }
.btn-ghost:hover { background: var(--primary-soft); }
.btn-soft { background: var(--primary-soft); color: var(--primary-ink); }
.btn-soft:hover { background: color-mix(in srgb, var(--primary) 18%, transparent); }
.btn-danger { background: linear-gradient(135deg, #e05358, #c22f36); color: #fff; box-shadow: 0 6px 16px -8px rgba(200, 40, 50, 0.6); }
.btn-danger:hover { filter: brightness(1.06); }
.btn:disabled, .btn.is-disabled { opacity: 0.5; cursor: not-allowed; box-shadow: none; filter: none; }

.btn-group { display: inline-flex; }
.btn-group > .btn { border-radius: 0; margin-left: -1px; }
.btn-group > .btn:first-child { border-radius: var(--radius-sm) 0 0 var(--radius-sm); margin-left: 0; }
.btn-group > .btn:last-child { border-radius: 0 var(--radius-sm) var(--radius-sm) 0; }
.btn-group > .btn:hover { position: relative; z-index: 1; }

.icon-btn {
  display: inline-grid; place-items: center; width: 38px; height: 38px; border-radius: 10px;
  border: 0; background: transparent; color: var(--text-2); cursor: pointer; transition: background-color 0.15s, color 0.15s;
}
.icon-btn-sm { width: 30px; height: 30px; border-radius: 8px; }
.icon-btn:hover { background: var(--hover); color: var(--text); }

/* links */
.link { color: var(--primary); text-decoration: none; font-weight: 550; cursor: pointer; border-radius: 3px; }
.link:hover { text-decoration: underline; text-underline-offset: 3px; text-decoration-thickness: 1px; }
.link-btn { background: none; border: 0; padding: 0; font: inherit; }

/* badges */
.badge {
  --c: var(--text-2); --bg: var(--surface-3); --line: var(--border-strong);
  display: inline-flex; align-items: center; gap: 6px;
  height: 23px; padding: 0 10px; border-radius: 999px;
  font-family: var(--font); font-size: 12px; font-weight: 600; letter-spacing: 0; line-height: 1; white-space: nowrap; vertical-align: middle;
  color: var(--c); background: var(--bg); border: 1px solid color-mix(in srgb, var(--line) 60%, transparent);
}
.badge-sm { height: 19px; padding: 0 7px; font-size: 11px; gap: 4px; }
.badge.mono { font-family: var(--mono); font-size: 11px; font-weight: 500; letter-spacing: -0.01em; }
.badge-dot { width: 6px; height: 6px; border-radius: 50%; background: currentColor; box-shadow: 0 0 0 3px color-mix(in srgb, currentColor 18%, transparent); }
.badge-info .badge-dot { animation: pulse-dot 1.8s ease-in-out infinite; }
@keyframes pulse-dot { 50% { box-shadow: 0 0 0 4.5px color-mix(in srgb, currentColor 6%, transparent); } }
.badge-outline { background: transparent; border-color: var(--line); }
.badge-solid { background: var(--c); color: var(--surface); }
.badge-primary { --c: var(--primary-ink); --bg: var(--primary-soft); --line: color-mix(in srgb, var(--primary) 40%, transparent); }
.badge-success { --c: var(--success); --bg: var(--success-soft); --line: var(--success-line); }
.badge-warning { --c: var(--warning); --bg: var(--warning-soft); --line: var(--warning-line); }
.badge-error { --c: var(--error); --bg: var(--error-soft); --line: var(--error-line); }
.badge-info { --c: var(--info); --bg: var(--info-soft); --line: var(--info-line); }
.badge-accent { --c: var(--accent); --bg: var(--accent-soft); --line: var(--accent-line); }

/* alerts */
.alert {
  --c: var(--info); --bg: var(--info-soft); --line: var(--info-line);
  position: relative; overflow: hidden;
  display: flex; gap: 11px; align-items: flex-start;
  padding: 12px 15px 12px 17px; border-radius: var(--radius);
  background: var(--bg); border: 1px solid var(--line); color: var(--text);
  font-size: 13.5px; line-height: 1.55;
}
.alert::before { content: ""; position: absolute; left: 0; top: 0; bottom: 0; width: 3px; background: var(--c); }
.alert-icon { color: var(--c); margin-top: 1px; }
.alert-body { flex: 1; min-width: 0; }
.alert-title { font-weight: 650; margin-bottom: 2px; }
.alert-success { --c: var(--success); --bg: var(--success-soft); --line: var(--success-line); }
.alert-warning { --c: var(--warning); --bg: var(--warning-soft); --line: var(--warning-line); }
.alert-error { --c: var(--error); --bg: var(--error-soft); --line: var(--error-line); }

/* spinner */
.spinner {
  display: inline-block; flex: none; border-radius: 50%;
  border: 2.5px solid color-mix(in srgb, var(--primary) 16%, transparent);
  border-top-color: var(--primary); border-right-color: var(--accent);
  animation: spin 0.75s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }

.empty {
  display: grid; place-items: center; text-align: center; padding: 30px 16px;
  color: var(--text-2); font-size: 13.5px;
  border: 1.5px dashed var(--border-strong); border-radius: var(--radius);
  background:
    radial-gradient(400px 140px at 50% 0%, color-mix(in srgb, var(--primary) 6%, transparent), transparent 70%),
    var(--surface-2);
}

/* tabs: a soft pill rail */
.tabs {
  display: flex; gap: 2px; overflow-x: auto; scrollbar-width: none; width: fit-content; max-width: 100%;
  padding: 4px; margin-bottom: 22px;
  background: var(--surface-3); border: 1px solid var(--border); border-radius: 12px;
}
.tabs::-webkit-scrollbar { display: none; }
.tab {
  position: relative; display: inline-flex; align-items: center; gap: 7px;
  height: 34px; padding: 0 14px; border: 0; border-radius: 9px; background: none; cursor: pointer; white-space: nowrap;
  font-size: 13.5px; font-weight: 600; color: var(--text-2); transition: color 0.15s, background-color 0.15s, box-shadow 0.2s;
}
.tab:hover { color: var(--text); }
.tab.is-active { color: var(--primary-ink); background: var(--surface); box-shadow: var(--shadow-xs), 0 0 0 1px var(--border); }

/* segmented control */
.segmented {
  display: inline-flex; padding: 3px; gap: 2px; border-radius: 11px;
  background: var(--surface-3); border: 1px solid var(--border); max-width: 100%; overflow-x: auto;
}
.seg {
  border: 0; background: transparent; cursor: pointer; white-space: nowrap;
  height: 30px; padding: 0 13px; border-radius: 8px;
  font-size: 13px; font-weight: 600; color: var(--text-2); transition: background-color 0.15s, color 0.15s, box-shadow 0.15s;
}
.seg:hover { color: var(--text); }
.seg.is-active { background: var(--surface); color: var(--primary-ink); box-shadow: var(--shadow-xs), 0 0 0 1px var(--border); }
.segmented-sm .seg { height: 26px; padding: 0 10px; font-size: 12.5px; }

/* fields */
.field { display: inline-flex; flex-direction: column; gap: 7px; min-width: 0; }
.field-block { display: flex; width: 100%; }
.field-label { font-size: 12.5px; font-weight: 650; color: var(--text); letter-spacing: 0.005em; }
.field-help { font-size: 12px; color: var(--text-2); line-height: 1.45; }
.has-error .field-help { color: var(--error); }
.input {
  width: 100%; height: 40px; padding: 0 13px;
  background: var(--surface); color: var(--text);
  border: 1px solid var(--border-strong); border-radius: 10px;
  font-size: 14px; outline: none; box-shadow: var(--shadow-xs), inset 0 1px 2px rgba(18, 21, 40, 0.03);
  transition: border-color 0.15s, box-shadow 0.2s, background-color 0.15s;
}
.input-sm { height: 33px; padding: 0 10px; font-size: 13px; border-radius: 8px; }
.input::placeholder { color: var(--text-3); }
.input:hover { border-color: color-mix(in srgb, var(--primary) 30%, var(--border-strong)); }
.input:focus { border-color: var(--primary); box-shadow: var(--ring); }
.input:disabled { background: var(--surface-3); color: var(--text-3); cursor: not-allowed; }
.has-error .input, .input[aria-invalid="true"] { border-color: var(--error); }
.has-error .input:focus { box-shadow: 0 0 0 3.5px color-mix(in srgb, var(--error) 18%, transparent); }
.textarea { height: auto; min-height: 92px; padding: 11px 13px; resize: vertical; line-height: 1.55; }
.select-wrap { position: relative; }
.select { appearance: none; padding-right: 36px; cursor: pointer; }
.select-wrap::after {
  content: ""; position: absolute; right: 15px; top: 50%; width: 7px; height: 7px; pointer-events: none;
  border-right: 1.7px solid var(--text-2); border-bottom: 1.7px solid var(--text-2);
  transform: translateY(-70%) rotate(45deg);
}

/* switch */
.switch { display: inline-flex; align-items: center; gap: 10px; cursor: pointer; font-size: 14px; user-select: none; }
.switch input, .check input { position: absolute; opacity: 0; width: 1px; height: 1px; pointer-events: none; }
.switch-track {
  position: relative; width: 38px; height: 22px; border-radius: 999px; flex: none;
  background: var(--border-strong); transition: background 0.2s;
  box-shadow: inset 0 1px 2px rgba(0, 0, 0, 0.12);
}
.switch-thumb {
  position: absolute; top: 2px; left: 2px; width: 18px; height: 18px; border-radius: 50%;
  background: #fff; box-shadow: 0 1px 3px rgba(0, 0, 0, 0.3); transition: transform 0.22s var(--ease);
}
.switch input:checked + .switch-track { background: var(--primary-grad); }
.switch input:checked + .switch-track .switch-thumb { transform: translateX(16px); }
.switch input:focus-visible + .switch-track { box-shadow: var(--ring); }
.switch.is-disabled { opacity: 0.5; cursor: not-allowed; }

/* checkbox / radio */
.check { position: relative; display: inline-flex; align-items: center; gap: 9px; cursor: pointer; font-size: 13.5px; }
.check-box {
  width: 18px; height: 18px; flex: none; border-radius: 6px;
  border: 1.5px solid var(--border-strong); background: var(--surface);
  display: grid; place-items: center; transition: background 0.15s, border-color 0.15s;
}
.check:hover .check-box { border-color: var(--primary); }
.check-box::after {
  content: ""; width: 4.5px; height: 8.5px; margin-top: -2px;
  border-right: 2px solid var(--on-primary); border-bottom: 2px solid var(--on-primary);
  transform: rotate(45deg) scale(0); transition: transform 0.15s var(--ease);
}
.check input:checked + .check-box { background: var(--primary-grad); border-color: var(--primary); }
.check input:checked + .check-box::after { transform: rotate(45deg) scale(1); }
.check input:focus-visible + .check-box { box-shadow: var(--ring); }
.check input:disabled + .check-box { opacity: 0.45; }
.radio .check-box { border-radius: 50%; }
.radio .check-box::after { width: 7px; height: 7px; margin: 0; border: 0; border-radius: 50%; background: var(--on-primary); transform: scale(0); }
.radio input:checked + .check-box::after { transform: scale(1); }

/* tooltip */
.tip-anchor { display: inline-flex; max-width: 100%; }
.tip-anchor-block { display: block; }
.tooltip {
  position: fixed; z-index: 1000; max-width: 320px; pointer-events: none;
  padding: 8px 11px; border-radius: 9px;
  background: #151933; color: #eef0fb; font-size: 12px; line-height: 1.5;
  border: 1px solid rgba(255, 255, 255, 0.08);
  box-shadow: var(--shadow-md);
  animation: tip-in 0.14s ease-out;
}
@keyframes tip-in { from { opacity: 0; transform: translateY(3px); } }
.tooltip.is-below { animation-name: tip-in-below; }
@keyframes tip-in-below { from { opacity: 0; transform: translateY(-3px); } }

/* collapse */
.collapse-in { animation: collapse-in 0.24s var(--ease); }
@keyframes collapse-in { from { opacity: 0; transform: translateY(-4px); } }

/* avatar */
.avatar {
  display: inline-grid; place-items: center; flex: none; border-radius: 50%;
  background: linear-gradient(135deg, #10B981, #0EA5E9 60%, #38bdf8);
  color: #fff; font-weight: 700; letter-spacing: 0.02em;
  box-shadow: 0 0 0 2px var(--surface), 0 0 0 3px color-mix(in srgb, var(--primary) 30%, transparent);
}

/* table */
.table-wrap { overflow-x: auto; min-width: 0; }
.table { width: 100%; border-collapse: separate; border-spacing: 0; font-size: 13.5px; }
.table th {
  text-align: left; font-size: 11px; font-weight: 650; letter-spacing: 0.07em; text-transform: uppercase;
  color: var(--text-3); padding: 11px 16px; border-bottom: 1px solid var(--border); white-space: nowrap;
  background: var(--surface-2);
}
.table td { padding: 13px 16px; border-bottom: 1px solid var(--border); vertical-align: middle; }
.table tbody tr:last-child td { border-bottom: 0; }
.table-dense th { padding: 9px 12px; }
.table-dense td { padding: 10px 12px; }
.table-hover tbody tr { cursor: pointer; transition: background-color 0.12s; }
.table-hover tbody tr:hover td { background: color-mix(in srgb, var(--primary) 4%, transparent); }
.table .right, .table th.right { text-align: right; }
.table td.top { vertical-align: top; }
.card > .table-wrap .table th:first-child { border-top-left-radius: var(--radius-lg); }
.card > .table-wrap .table th:last-child { border-top-right-radius: var(--radius-lg); }
.table tr.is-selected td { background: var(--primary-soft); }

/* drawer */
.drawer { position: fixed; inset: 0; z-index: 900; pointer-events: none; }
.drawer-backdrop { position: absolute; inset: 0; background: rgba(8, 10, 24, 0.5); opacity: 0; transition: opacity 0.25s; backdrop-filter: blur(3px); }
.drawer-panel { position: absolute; top: 0; bottom: 0; left: 0; transform: translateX(-102%); transition: transform 0.32s var(--ease); box-shadow: var(--shadow-md); }
.drawer.is-open { pointer-events: auto; }
.drawer.is-open .drawer-backdrop { opacity: 1; }
.drawer.is-open .drawer-panel { transform: none; }

/* 5. App shell ------------------------------------------------------------- */
.shell { display: flex; min-height: 100vh; background: var(--bg-wash), var(--bg); background-repeat: no-repeat; }
.sidebar-slot { width: 264px; flex: none; position: sticky; top: 0; height: 100vh; align-self: flex-start; }
.sidebar {
  position: relative; isolation: isolate;
  height: 100%; display: flex; flex-direction: column; overflow-y: auto;
  background: linear-gradient(180deg, var(--side-bg-2) 0%, var(--side-bg) 40%);
  color: var(--side-text); border-right: 1px solid var(--side-line);
  box-shadow: 1px 0 0 rgba(255, 255, 255, 0.8), 8px 0 24px -20px rgba(18, 21, 40, 0.18);
}
/* a faint indigo wash behind the brand, fading out */
.sidebar::before {
  content: ""; position: absolute; z-index: -1; inset: 0 0 auto 0; height: 220px; pointer-events: none;
  background: radial-gradient(260px 160px at 20% 0%, rgba(16, 185, 129, 0.12), transparent 70%),
              radial-gradient(200px 140px at 100% 10%, rgba(14, 165, 233, 0.07), transparent 70%);
}
.brand { display: flex; align-items: center; gap: 11px; padding: 24px 22px 20px; }
.sidebar .logo-word { color: var(--side-text-strong); }
.sidebar .logo-tag { color: var(--side-text); }
.nav-group { padding: 4px 14px 6px; }
.nav-label {
  font-size: 10.5px; font-weight: 650; letter-spacing: 0.14em; text-transform: uppercase;
  color: var(--side-text); opacity: 0.6; padding: 14px 12px 7px;
}
.nav-item {
  position: relative; display: flex; align-items: center; gap: 12px;
  height: 40px; padding: 0 12px; margin-bottom: 3px; border-radius: 10px;
  color: var(--side-text); text-decoration: none; font-size: 13.5px; font-weight: 550;
  transition: background-color 0.15s, color 0.15s;
}
.nav-item:hover { background: var(--side-hover); color: var(--side-text-strong); }
.nav-item.active {
  background: var(--primary-grad); color: var(--side-active-text); font-weight: 650;
  box-shadow: 0 8px 18px -10px rgba(5, 150, 105, 0.7), inset 0 1px 0 rgba(255, 255, 255, 0.2);
}
.nav-item.active:hover { color: #fff; }
.nav-ico {
  width: 28px; height: 28px; border-radius: 8px; display: grid; place-items: center; flex: none;
  background: var(--surface); border: 1px solid var(--side-line); box-shadow: var(--shadow-xs);
  transition: background 0.15s, color 0.15s;
}
.nav-item .icon { opacity: 0.9; }
.nav-item.active .nav-ico {
  background: rgba(255, 255, 255, 0.2); border-color: rgba(255, 255, 255, 0.28); color: #fff; box-shadow: none;
}
.sidebar-foot { margin-top: auto; padding: 14px; }
.side-user {
  display: flex; align-items: center; gap: 10px; padding: 10px; border-radius: 12px;
  background: var(--surface); border: 1px solid var(--side-line); box-shadow: var(--shadow-sm);
}

.side-user-name { color: var(--side-text-strong); font-size: 13px; font-weight: 600; line-height: 1.25; }
.side-user-role { font-size: 11.5px; line-height: 1.25; text-transform: capitalize; }
.side-user .icon-btn { color: var(--side-text); width: 32px; height: 32px; }
.side-user .icon-btn:hover { background: var(--primary-soft); color: var(--primary-ink); }
.side-version { font-size: 11px; opacity: 0.7; color: var(--text-3); padding: 10px 6px 0; display: flex; justify-content: space-between; }

.main-col { flex: 1; min-width: 0; display: flex; flex-direction: column; }
.topbar {
  position: sticky; top: 0; z-index: 50;
  display: flex; align-items: center; gap: 12px;
  height: 64px; padding: 0 32px;
  background: color-mix(in srgb, var(--bg) 72%, transparent);
  backdrop-filter: saturate(1.6) blur(14px); -webkit-backdrop-filter: saturate(1.6) blur(14px);
  border-bottom: 1px solid color-mix(in srgb, var(--border) 70%, transparent);
}
.crumbs { flex: 1; min-width: 0; display: flex; align-items: center; gap: 8px; font-size: 13px; color: var(--text-3); }
.crumbs .icon { opacity: 0.7; }
.crumbs b { color: var(--text); font-weight: 600; }
.topbar-title { font-family: var(--font-display); font-size: 17px; font-weight: 700; letter-spacing: -0.02em; color: var(--text); }
.top-actions { display: flex; align-items: center; gap: 8px; }
.live-pill {
  display: inline-flex; align-items: center; gap: 8px; height: 32px; padding: 0 12px; border-radius: 999px;
  font-size: 12.5px; font-weight: 600; color: var(--text-2);
  background: var(--surface); border: 1px solid var(--border); box-shadow: var(--shadow-xs);
}
.live-pill .dot { width: 7px; height: 7px; border-radius: 50%; background: var(--success); box-shadow: 0 0 0 3px var(--success-soft); }
.user-chip { display: flex; align-items: center; gap: 10px; padding: 4px 12px 4px 4px; border-radius: 999px; background: var(--surface); border: 1px solid var(--border); box-shadow: var(--shadow-xs); }
.user-name { font-size: 13px; font-weight: 600; line-height: 1.2; }
.user-role { font-size: 11.5px; color: var(--text-2); line-height: 1.2; text-transform: capitalize; }

.page { width: 100%; max-width: 1360px; padding: 28px 32px 48px; animation: page-in 0.35s var(--ease); }
@keyframes page-in { from { opacity: 0; transform: translateY(6px); } }

/* page hero: eyebrow, big title and one line on what the page is for */
.page-hero { display: flex; align-items: flex-end; gap: 16px; flex-wrap: wrap; margin-bottom: 26px; }
.page-hero-text { flex: 1; min-width: 240px; }
.eyebrow {
  display: inline-flex; align-items: center; gap: 8px;
  font-size: 11.5px; font-weight: 700; letter-spacing: 0.14em; text-transform: uppercase; color: var(--primary);
}
.eyebrow::before { content: ""; width: 18px; height: 2px; border-radius: 2px; background: var(--primary-grad); }
.page-title {
  margin-top: 8px; font-family: var(--font-display); font-size: 30px; font-weight: 750; letter-spacing: -0.03em; line-height: 1.15;
  color: var(--text);
}
.page-sub { margin-top: 6px; font-size: 14.5px; color: var(--text-2); max-width: 680px; }

@media (max-width: 899px) {
  .topbar { padding: 0 14px; height: 58px; }
  .page { padding: 18px 16px 40px; }
  .page-title { font-size: 24px; }
  .live-pill { display: none; }
}

/* login: one calm, centred sign-in card on a soft Emerald mist wash */
.login {
  min-height: 100vh; display: grid; place-items: center; padding: 48px 20px;
  background:
    radial-gradient(900px 520px at 50% -10%, rgba(16, 185, 129, 0.10), transparent 70%),
    radial-gradient(700px 420px at 50% 110%, rgba(14, 165, 233, 0.07), transparent 70%),
    #f7f9fb;
}
.login-inner { width: 100%; max-width: 380px; display: flex; flex-direction: column; align-items: center; gap: 28px; }
.login-logo { display: flex; justify-content: center; }
.login-card {
  position: relative; width: 100%; padding: 36px 32px 32px; border-radius: 16px; overflow: hidden;
  background: var(--surface); border: 1px solid var(--border);
  box-shadow: 0 1px 2px rgba(18, 21, 40, 0.04), 0 12px 32px -12px rgba(18, 21, 40, 0.10);
}
.login-card::before { content: ""; position: absolute; inset: 0 0 auto 0; height: 3px; background: var(--primary-grad); }
.login-head { margin-bottom: 28px; }
.login-head h1 { font-family: var(--font-display); font-size: 24px; font-weight: 600; color: var(--text); line-height: 1.25; }
.login-head p { margin-top: 6px; font-size: 14px; color: var(--text-2); }
.login-fields { display: grid; gap: 18px; }
.login-fields .btn { margin-top: 4px; }
.login-foot { font-size: 12px; color: var(--text-3); text-align: center; }

/* dashboard welcome banner: pearl card washed with indigo and a touch of gold */
.welcome {
  position: relative; overflow: hidden; isolation: isolate;
  display: flex; align-items: center; gap: 24px; flex-wrap: wrap;
  padding: 28px 30px; margin-bottom: 22px; border-radius: var(--radius-xl);
  background: var(--primary-grad); color: rgba(255, 255, 255, 0.9);
  box-shadow: 0 22px 44px -26px rgba(5, 120, 87, 0.75);
}
.welcome::before {
  content: ""; position: absolute; z-index: -1; inset: 0;
  background:
    radial-gradient(420px 220px at 88% -20%, rgba(255, 255, 255, 0.28), transparent 70%),
    radial-gradient(380px 200px at 0% 130%, rgba(4, 120, 87, 0.35), transparent 70%);
}
.welcome::after {
  content: ""; position: absolute; z-index: -1; right: -60px; top: -60px; width: 320px; height: 320px; opacity: 0.8;
  background: repeating-radial-gradient(circle at center, transparent 0 22px, rgba(255, 255, 255, 0.12) 22px 23px);
}
.welcome-text { flex: 1; min-width: 260px; }
.welcome .eyebrow { color: rgba(255, 255, 255, 0.92); }
.welcome .eyebrow::before { background: rgba(255, 255, 255, 0.8); }
.welcome h2 { margin-top: 8px; font-family: var(--font-display); font-size: 28px; font-weight: 750; letter-spacing: -0.03em; color: #fff; line-height: 1.15; }
.welcome p { margin-top: 6px; font-size: 14.5px; }
.welcome p b { color: #fff; }
.welcome .btn-solid { background: #fff; color: #047857; box-shadow: 0 8px 20px -10px rgba(0, 60, 40, 0.6); }
.welcome .btn-solid:hover { filter: none; background: #f0fdf8; }
.welcome .btn-outline { background: rgba(255, 255, 255, 0.14); color: #fff; border-color: rgba(255, 255, 255, 0.4); box-shadow: none; }
.welcome .btn-outline:hover { background: rgba(255, 255, 255, 0.24); color: #fff; border-color: rgba(255, 255, 255, 0.6); }

/* 6. Page pieces ----------------------------------------------------------- */

/* stat tiles: gradient-lit number cards with an icon chip */
.stat-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 14px; margin-bottom: 22px; }
.stat {
  --tone: var(--primary);
  position: relative; overflow: hidden; min-width: 0; padding: 18px 18px 16px;
  background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius-lg);
  box-shadow: var(--shadow-sm);
  transition: transform 0.2s var(--ease), box-shadow 0.25s var(--ease), border-color 0.2s;
}
.stat::before {
  content: ""; position: absolute; inset: 0 0 auto 0; height: 3px;
  background: linear-gradient(90deg, var(--tone), color-mix(in srgb, var(--tone) 20%, transparent));
}
.stat::after {
  content: ""; position: absolute; right: -40px; top: -40px; width: 120px; height: 120px; border-radius: 50%; pointer-events: none;
  background: radial-gradient(circle, color-mix(in srgb, var(--tone) 14%, transparent), transparent 70%);
}
.stat:hover { transform: translateY(-2px); box-shadow: var(--shadow-lift); }
.stat.t-good { --tone: var(--success); } .stat.t-warn { --tone: var(--warning); } .stat.t-bad { --tone: var(--error); }
.card .stat, .stat-row.inset .stat { background: var(--surface-2); box-shadow: none; }
.card .stat:hover, .stat-row.inset .stat:hover { transform: none; }
.stat-top { display: flex; align-items: center; gap: 10px; }
.stat-ico {
  width: 32px; height: 32px; border-radius: 9px; flex: none; display: grid; place-items: center;
  color: var(--tone); background: color-mix(in srgb, var(--tone) 12%, transparent);
  border: 1px solid color-mix(in srgb, var(--tone) 18%, transparent);
}
.stat-label { font-size: 12.5px; color: var(--text-2); font-weight: 550; line-height: 1.35; }
.stat-value {
  font-family: var(--font-display); font-size: 28px; font-weight: 750; letter-spacing: -0.03em; line-height: 1.2; margin-top: 10px;
  font-variant-numeric: tabular-nums; white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
}
.stat-value:not(.tone-good):not(.tone-warn):not(.tone-bad):not(.tone-neutral) {
  background: var(--primary-grad); -webkit-background-clip: text; background-clip: text; color: transparent;
}
.stat-note { font-size: 12px; line-height: 1.4; margin-top: 6px; display: flex; align-items: center; gap: 6px; }
.stat-note::before { content: ""; width: 6px; height: 6px; border-radius: 50%; background: currentColor; flex: none; box-shadow: 0 0 0 3px color-mix(in srgb, currentColor 18%, transparent); }
.tone-good { color: var(--success); } .tone-warn { color: var(--warning); } .tone-bad { color: var(--error); } .tone-neutral { color: var(--text-2); }
.stat-note.tone-neutral::before { display: none; }

/* chart bits */
.legend { display: flex; flex-wrap: wrap; column-gap: 16px; row-gap: 4px; margin-bottom: 8px; }
.legend-item { display: inline-flex; align-items: center; gap: 6px; font-size: 12px; color: var(--text-2); }
.tipbox {
  background: color-mix(in srgb, var(--surface) 92%, transparent); border: 1px solid var(--border); border-radius: 11px;
  backdrop-filter: blur(8px); padding: 9px 12px; box-shadow: var(--shadow-md); max-width: 320px; font-size: 12px; line-height: 1.5;
}
.tipbox-title { font-weight: 650; color: var(--text); }
.tipbox-line { color: var(--text-2); }
.recharts-wrapper text { font-family: var(--font); }

/* bars that grow in */
.growbar { position: relative; background: var(--surface-3); border-radius: 999px; }
.growbar-fill { height: 100%; border-radius: 999px; background-image: linear-gradient(90deg, rgba(255,255,255,0.18), transparent); transition: width 1.1s var(--ease); }
.growbar-marker { position: absolute; top: -5px; bottom: -5px; border-left: 1.5px dashed var(--text-2); }

/* stepper */
.stepper { display: flex; align-items: flex-start; padding: 10px 0 6px; overflow-x: auto; }
.step { flex: 1 1 0; min-width: 92px; display: flex; flex-direction: column; align-items: center; text-align: center; position: relative; padding: 0 4px; }
.stepper.compact .step { min-width: 0; padding: 0 2px; }
.step::before {
  content: ""; position: absolute; top: 13px; right: calc(50% + 18px); left: calc(-50% + 18px); height: 2px; border-radius: 2px;
  background: var(--border);
}
.step:first-child::before { display: none; }
.step.is-done::before, .step.is-active::before { background: var(--primary-grad); }
.step-dot {
  position: relative; z-index: 1; width: 28px; height: 28px; border-radius: 50%;
  display: grid; place-items: center; font-size: 12px; font-weight: 650;
  background: var(--surface); color: var(--text-3); border: 1.5px solid var(--border-strong);
  transition: all 0.25s;
}
.compact .step-dot { width: 24px; height: 24px; font-size: 11px; }
.compact .step::before { top: 11px; right: calc(50% + 15px); left: calc(-50% + 15px); }
.step.is-done .step-dot { background: var(--primary-grad); border-color: transparent; box-shadow: 0 4px 10px -4px var(--btn-shadow); color: var(--on-primary); }
.step.is-active .step-dot { border-color: var(--primary); color: var(--primary); box-shadow: 0 0 0 4px var(--primary-soft); animation: step-glow 2s ease-in-out infinite; }
@keyframes step-glow { 50% { box-shadow: 0 0 0 7px color-mix(in srgb, var(--primary) 8%, transparent); } }
.step.is-error .step-dot { border-color: var(--error); background: var(--error); color: #fff; box-shadow: 0 0 0 4px var(--error-soft); }
.step-label { margin-top: 8px; font-size: 12.5px; color: var(--text-2); line-height: 1.3; }
.compact .step-label { font-size: 11.5px; margin-top: 6px; }
.step.is-active .step-label { color: var(--text); font-weight: 600; }
.step.is-done .step-label { color: var(--text); }
.step.is-error .step-label { color: var(--error); font-weight: 600; }
.step-opt { font-size: 11px; color: var(--text-3); }

/* GPU tiles */
.gpu-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 6px; margin-top: 12px; }
.gpu {
  border: 1px solid var(--border); border-radius: 10px; padding: 8px 6px 7px; text-align: center; background: var(--surface-2);
  position: relative; overflow: hidden;
}
.gpu-meter { position: absolute; left: 0; bottom: 0; height: 3px; background: var(--primary-grad); border-radius: 0 3px 3px 0; }
.gpu.is-off { opacity: 0.45; }

/* upload drop zone */
.dropzone {
  display: flex; align-items: center; gap: 16px; padding: 18px; border-radius: var(--radius);
  border: 1.5px dashed var(--border-strong); background: var(--surface-2); transition: border-color 0.15s, background-color 0.15s;
}
.dropzone.is-over { border-color: var(--primary); background: var(--primary-soft); }
.dropzone-icon { width: 42px; height: 42px; border-radius: 10px; display: grid; place-items: center; background: var(--surface); border: 1px solid var(--border); color: var(--text-3); flex: none; }
.dropzone-icon.is-set { color: var(--primary); }

/* code / logs */
.codebox {
  font-family: var(--mono); font-size: 12px; line-height: 1.6;
  background: var(--surface-3); border: 1px solid var(--border); border-radius: var(--radius-sm);
  padding: 10px 12px; overflow: auto; white-space: pre-wrap; word-break: break-word; color: var(--text);
}
.codebox.dark { background: #0b0e1c; color: #d9dcf0; border-color: #1d2240; }

/* heatmap */
.heat { height: 18px; border-radius: 4px; transition: transform 0.12s; }
.heat:hover { transform: scale(1.15); }

/* timeline (agent runs) */
.timeline { position: relative; padding-left: 26px; }
.timeline::before { content: ""; position: absolute; left: 9px; top: 6px; bottom: 6px; width: 1.5px; background: var(--border); }
.tl-item { position: relative; padding: 4px 0 10px; }
.tl-icon { position: absolute; left: -26px; top: 3px; width: 20px; height: 20px; display: grid; place-items: center; background: var(--surface); border-radius: 50%; }

/* feature tiles (agent highlights) */
.feature {
  display: flex; gap: 12px; padding: 14px; border: 1px solid var(--border); border-radius: var(--radius);
  background: var(--surface-2); min-width: 0; height: 100%;
}
.feature-icon { width: 36px; height: 36px; border-radius: 10px; display: grid; place-items: center; flex: none; background: var(--primary-soft); color: var(--primary); }

/* key / value lists */
.kv { display: grid; grid-template-columns: max-content minmax(0, 1fr); column-gap: 18px; row-gap: 7px; font-size: 13.5px; }
.kv dt { color: var(--text-2); }
.kv dd { margin: 0; min-width: 0; overflow-wrap: anywhere; }

.section-gap > * + * { margin-top: 16px; }

/* numbered list with soft counters (Submit job → What happens next) */
.steps-list { list-style: none; padding: 0; margin: 0; counter-reset: s; }
.steps-list > li {
  counter-increment: s; position: relative; padding: 0 0 14px 36px; font-size: 13.5px; line-height: 1.5;
}
.steps-list > li::before {
  content: counter(s); border: 1px solid color-mix(in srgb, var(--primary) 25%, transparent); position: absolute; left: 0; top: -1px; width: 24px; height: 24px; border-radius: 50%;
  display: grid; place-items: center; font-size: 11.5px; font-weight: 650;
  background: var(--primary-soft); color: var(--primary-ink);
}
.steps-list > li:not(:last-child)::after {
  content: ""; position: absolute; left: 11.5px; top: 26px; bottom: 2px; width: 1px; background: var(--border);
}
.steps-list > li:last-child { padding-bottom: 0; }

/* tables that sit inside a padded card body line up with its text */
.card-body .table th { background: transparent; }
.card-body .table th:first-child, .card-body .table td:first-child { padding-left: 0; }
.card-body .table th:last-child, .card-body .table td:last-child { padding-right: 0; }
.card-body .table-hover tbody tr:hover td { background: transparent; }
.card-body .table-hover tbody tr:hover td:first-child { box-shadow: inset 2px 0 0 var(--primary); padding-left: 8px; }
.card-body .table-hover tbody td:first-child { transition: padding 0.15s var(--ease), box-shadow 0.15s; }
.card-body .panel .table th:first-child, .card-body .panel .table td:first-child { padding-left: 12px; }
.card-body .panel .table th:last-child, .card-body .panel .table td:last-child { padding-right: 12px; }
.card-body .panel .table th { background: var(--surface-2); }

/* agent highlights */
.hero { border: 1px solid var(--border); border-radius: var(--radius-lg); padding: 18px; background: var(--surface-2); }
.hero.is-kept {
  border-color: var(--success-line);
  background: linear-gradient(135deg, var(--success-soft), transparent 55%), var(--surface);
}
.hero-icon { width: 46px; height: 46px; border-radius: 12px; flex: none; display: grid; place-items: center; background: var(--info-soft); color: var(--info); }
.hero-icon.is-kept { background: var(--success-soft); color: var(--success); }
.idea-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 10px; margin-top: 12px; }
@media (max-width: 599px) { .idea-grid { grid-template-columns: 1fr; } }
.idea {
  border: 1px solid var(--border); border-radius: var(--radius); padding: 11px 12px; background: var(--surface);
  transition: transform 0.15s var(--ease), border-color 0.15s, box-shadow 0.15s;
}
.idea:hover { transform: translateY(-2px); border-color: var(--border-strong); box-shadow: var(--shadow-sm); }
.idea.is-kept { border-color: var(--success-line); }

/* job header + best card */
.job-head { display: flex; gap: 16px; align-items: flex-start; }
@media (max-width: 599px) { .job-head { flex-direction: column; } }
.best-figure { font-family: var(--font-display); font-size: 32px; font-weight: 750; letter-spacing: -0.03em; line-height: 1.1; display: flex; align-items: baseline; flex-wrap: wrap; }
.best-figure .text-sm { font-family: var(--font); letter-spacing: 0; font-weight: 500; margin-left: 6px; }
.btn-outline.c-error { color: var(--error); border-color: var(--error-line); }
.btn-outline.c-error:hover { background: var(--error-soft); border-color: var(--error); }

/* agent feed */
.pill {
  display: inline-flex; align-items: center; gap: 6px; height: 28px; padding: 0 11px; border-radius: 999px; cursor: pointer;
  border: 1px solid var(--border-strong); background: var(--surface); color: var(--text-2); font-size: 12.5px; font-weight: 550;
  transition: all 0.15s;
}
.pill:hover { color: var(--text); border-color: var(--text-3); }
.pill.is-active { background: var(--primary-grad); border-color: transparent; color: #fff; box-shadow: 0 4px 12px -6px var(--btn-shadow); }
.pill-n { font-variant-numeric: tabular-nums; opacity: 0.7; font-weight: 500; }
.feed { border: 1px solid var(--border); border-radius: var(--radius); overflow: hidden; }
.feed-row {
  display: grid; align-items: center; gap: 8px; padding: 9px 12px;
  grid-template-columns: 38px 20px minmax(0, 1fr) minmax(0, 110px) 18px;
}
@media (min-width: 600px) { .feed-row { grid-template-columns: 46px 22px minmax(0, 1fr) 160px 18px; } }
.feed-head { padding-block: 8px; background: var(--surface-2); border-bottom: 1px solid var(--border); font-size: 11px; font-weight: 600; letter-spacing: 0.05em; text-transform: uppercase; color: var(--text-3); }
.feed-item { border-bottom: 1px solid var(--border); }
.feed > div:last-child .feed-item, .feed-item:last-child { border-bottom: 0; }
.feed-row.is-clickable { cursor: pointer; transition: background-color 0.12s; }
.feed-row.is-clickable:hover { background: var(--hover); }
.feed-sep { padding: 5px 12px; font-size: 11px; font-weight: 600; letter-spacing: 0.04em; color: var(--text-2); background: var(--surface-3); border-bottom: 1px solid var(--border); }
.feed-detail { padding: 2px 12px 14px; font-size: 13.5px; }
@media (min-width: 600px) { .feed-detail { padding-left: 88px; } }
.result-chip { max-width: 100%; overflow: hidden; text-overflow: ellipsis; justify-content: center; }
@media (min-width: 600px) { .result-chip { min-width: 118px; } }
.copy-mini {
  border: 1px solid var(--border); background: var(--surface); color: var(--text-2); border-radius: 5px;
  font-size: 11px; font-weight: 550; padding: 1px 7px; margin-left: 6px; cursor: pointer; vertical-align: 1px;
}
.copy-mini:hover { color: var(--primary); border-color: var(--primary); }
.quote { border-left: 2px solid var(--border-strong); padding-left: 10px; margin: 4px 0; color: var(--text-2); font-style: italic; }

.feature { transition: border-color 0.2s, box-shadow 0.2s; }
.feature:hover { border-color: color-mix(in srgb, var(--primary) 30%, var(--border)); box-shadow: var(--shadow-xs); }
.gpu { transition: transform 0.15s var(--ease), border-color 0.15s; }
.gpu:hover { transform: translateY(-1px); border-color: color-mix(in srgb, var(--primary) 35%, var(--border)); }
.dropzone:hover { border-color: color-mix(in srgb, var(--primary) 45%, var(--border-strong)); }

/* server cards on the dashboard */
.server-ico {
  width: 36px; height: 36px; border-radius: 10px; flex: none; display: grid; place-items: center;
  color: var(--primary); background: var(--primary-soft); border: 1px solid color-mix(in srgb, var(--primary) 18%, transparent);
}
.quick-link {
  display: flex; align-items: center; gap: 12px; padding: 12px 14px; border-radius: 12px; text-decoration: none; color: var(--text);
  border: 1px solid var(--border); background: var(--surface-2); transition: border-color 0.15s, transform 0.15s var(--ease), box-shadow 0.2s;
}
.quick-link:hover { border-color: color-mix(in srgb, var(--primary) 40%, var(--border)); transform: translateY(-1px); box-shadow: var(--shadow-sm); }

/* 7. Logo (Model Eval) ------------------------------------------------------ */
.logo { display: inline-flex; align-items: center; gap: 0.6em; line-height: 1; }
.logo-text { display: flex; flex-direction: column; gap: 0.32em; }
.logo-word {
  font-family: var(--font-display); font-weight: 750; letter-spacing: -0.03em; white-space: nowrap;
  color: var(--text);
}
.logo-grad {
  font-weight: 750;
  background: var(--primary-grad);
  -webkit-background-clip: text; background-clip: text; color: transparent;
}
.logo-tag { font-family: var(--font); font-size: 0.5em; font-weight: 600; letter-spacing: 0.14em; text-transform: uppercase; color: var(--text-3); white-space: nowrap; }

.logo-mark .logo-bar { transform-box: fill-box; transform-origin: bottom; }
.logo-mark.is-animated .b1 { animation: logo-bar 0.7s var(--ease) 0.05s both; }
.logo-mark.is-animated .b2 { animation: logo-bar 0.7s var(--ease) 0.15s both; }
.logo-mark.is-animated .b3 { animation: logo-bar 0.7s var(--ease) 0.25s both; }
.logo-mark .logo-spark { transform-box: fill-box; transform-origin: center; }
.logo-mark.is-animated .logo-spark { animation: logo-spark 0.6s cubic-bezier(0.3, 1.6, 0.5, 1) 0.65s both, logo-twinkle 5s ease-in-out 2s infinite; }
@keyframes logo-bar { from { transform: scaleY(0.15); } }
@keyframes logo-spark { from { transform: scale(0); } }
@keyframes logo-twinkle { 0%, 88%, 100% { transform: scale(1); } 94% { transform: scale(1.3); } }
.logo-mark { transition: filter 0.2s ease, transform 0.2s var(--ease); }
.logo:hover .logo-mark { filter: drop-shadow(0 4px 10px rgba(14, 165, 233, 0.55)); transform: rotate(-4deg); }


/* live trial status and server log */
.live-line { margin-top: 10px; }
.live-steps { display: flex; flex-wrap: wrap; align-items: center; gap: 4px 0; margin-top: 8px; font-size: 12px; }
.live-step { color: var(--text-3); }
.live-step + .live-step::before { content: ""; display: inline-block; width: 14px; height: 1px; background: var(--border-strong); vertical-align: middle; margin: 0 7px; }
.live-step.is-done { color: var(--text-2); }
.live-step.is-now { color: var(--primary-ink); font-weight: 700; }
.live-bar { position: relative; height: 3px; margin-top: 8px; border-radius: 3px; background: var(--surface-3); overflow: hidden; }
.live-bar > span { position: absolute; top: 0; bottom: 0; width: 35%; border-radius: 3px; background: var(--primary-grad); animation: live-bar 1.6s var(--ease) infinite; }
@keyframes live-bar { from { left: -35%; } to { left: 100%; } }
.server-log { max-height: 360px; margin: 0; word-break: break-all; }
.server-log > span { display: block; }
.server-log .log-err { color: #ff8b8f; }
.server-log .log-warn { color: #f5c26b; }

/* jobs list: a Hold job has no passing config */
.jl-best.is-hold b { font-size: 14px; color: var(--text-3); padding-top: 4px; }

/* GPU list (dashboard server card) */
.gpu-list { margin-top: 10px; }
.gpu-row { border-top: 1px solid var(--border); }
.gpu-row:first-child { border-top: 0; }
.gpu-row-btn { width: 100%; display: flex; align-items: center; gap: 10px; padding: 7px 6px; text-align: left; background: none; border: 0; font: inherit; color: inherit; cursor: pointer; border-radius: var(--radius-sm); }
.gpu-row-btn:hover { background: var(--hover); }
.gpu-row-btn:focus-visible { outline: none; box-shadow: var(--ring); }
.gpu-squares { display: flex; gap: 3px; flex: none; }
.gpu-sq { width: 10px; height: 10px; border-radius: 3px; background: var(--surface-3); border: 1px solid var(--border); }
.gpu-sq.ours { background: var(--info); border-color: var(--info); }
.gpu-sq.other { background: #e07b2e; border-color: #e07b2e; }
.gpu-sq.idle { background: #c9a227; border-color: #c9a227; }
.gpu-sub.ours { color: var(--info); }
.gpu-sub.idle { color: #8a6d0f; }
.gpu-sub.other { color: var(--text-2); }
.gpu-detail { margin: 0 0 8px 8px; padding: 2px 0 2px 12px; border-left: 2px solid var(--border); }
.gpu-foot { padding-top: 7px; }
.gpu-foot.has-rule { border-top: 1px solid var(--border); }

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.001ms !important; animation-iteration-count: 1 !important; transition-duration: 0.001ms !important; }
}



/* ===== FILE: src/utils/format.ts ===== */
// Shared display helpers.

export const serverLabel = (s: { name: string; host: string } | null | undefined) =>
  s ? `${s.name} (IP ${s.host})` : "—";

export const num = (v: number | null | undefined, digits = 0) =>
  v === null || v === undefined ? "—" : v.toLocaleString("en-US", { maximumFractionDigits: digits, minimumFractionDigits: digits });

/** One decimal unless that would hide a difference (-1.04 is not "-1.0" next to a 1%p tolerance); never "-0.0". */
const accNum = (v: number) => {
  const r2 = Math.round(v * 100) / 100;
  if (r2 === 0) return "0.0";
  return Math.round(r2 * 10) / 10 === r2 ? r2.toFixed(1) : r2.toFixed(2);
};

export const pp = (v: number | null | undefined) => {
  if (v === null || v === undefined || Number.isNaN(v)) return "—";
  const s = accNum(v);
  return `${s !== "0.0" && !s.startsWith("-") ? "+" : ""}${s}%p`;
};

/** A GSM8K difference that says which check it came from: a 200-question quick screen swings a few %p. */
export const ppCheck = (v: number | null | undefined, mode: string | null | undefined) =>
  v === null || v === undefined ? "—" : mode === "quick" ? `${pp(v)} (quick)` : pp(v);

/** An accuracy with the same rule: 91.5%, 87.46%. */
export const accPct = (v: number | null | undefined) =>
  v === null || v === undefined || Number.isNaN(v) ? "—" : `${accNum(v)}%`;

export const pct = (v: number | null | undefined, digits = 0) => (v === null || v === undefined ? "—" : `${v.toFixed(digits)}%`);

export const ms = (v: number | null | undefined) => (v === null || v === undefined ? "—" : `${Math.round(v).toLocaleString("en-US")} ms`);

export const dateTime = (v: string | null | undefined) =>
  v ? new Date(v).toLocaleString("en-GB", { year: "numeric", month: "2-digit", day: "2-digit", hour: "2-digit", minute: "2-digit" }) : "—";

/** dd/mm/yyyy, like dateTime. A plain "2026-11-30" is a calendar day: shown as is, never shifted by time zone. */
export const dateOnly = (v: string | null | undefined) => {
  if (!v) return "—";
  const d = /^(\d{4})-(\d{2})-(\d{2})$/.exec(v);
  return d ? `${d[3]}/${d[2]}/${d[1]}`
    : new Date(v).toLocaleDateString("en-GB", { year: "numeric", month: "2-digit", day: "2-digit" });
};

export function duration(start: string | null | undefined, end?: string | null) {
  if (!start) return "—";
  const s = new Date(start).getTime();
  const e = end ? new Date(end).getTime() : Date.now();
  const mins = Math.max(0, Math.round((e - s) / 60000));
  const h = Math.floor(mins / 60);
  return h ? `${h} h ${String(mins % 60).padStart(2, "0")} min` : `${mins} min`;
}

/** Trial phases in words (the database keeps short codes). */
export const PHASE_LABEL: Record<string, string> = {
  baseline: "Baseline", A: "Phase A", B: "Phase B", retest: "Re-test", stability: "Stability", fallback: "Fallback",
  verify: "Verify",
};
export const phaseLabel = (p: string | null | undefined) => (p ? PHASE_LABEL[p] ?? p : "—");

/** Phase B search groups in words. */
export const GROUP_LABEL: Record<string, string> = {
  start: "Starting point", candidates: "Ready-made configs", parallelism: "Parallelism", speculative: "Speculative",
  speculative_settings: "Speculative", memory: "Memory", kernels: "Kernels", small_flags: "Small flags",
};

export const GOAL_LABEL: Record<string, string> = { tps_per_gpu: "tok/s per GPU", ttft: "lowest TTFT", tpot: "lowest TPOT" };
export const goalText = (g: { metric?: string; concurrency?: number } | null | undefined) =>
  g ? `${GOAL_LABEL[g.metric ?? "tps_per_gpu"] ?? g.metric} @ c${g.concurrency ?? 64}` : "—";


