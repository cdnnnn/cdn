Model Eval frontend — v15: COMPLETE frontend (all of src/, public/ and the build config).
Includes every change from v12 (Models port), v13 (Explorer table) and v14 (full URLs), plus every file they depend on.
Replace your whole frontend/src folder with these files, then run npm install and npm run build.
favicon*.svg and package-lock.json are in the zip only.

Files (60):
  frontend/src/App.tsx
  frontend/src/api/client.ts
  frontend/src/api/jobs.ts
  frontend/src/api/profiles.ts
  frontend/src/api/types.ts
  frontend/src/components/agent/modelCard.tsx
  frontend/src/components/common/AgentSource.tsx
  frontend/src/components/common/BestResult.tsx
  frontend/src/components/common/BestSoFarChart.tsx
  frontend/src/components/common/Chips.tsx
  frontend/src/components/common/DiffView.tsx
  frontend/src/components/common/GpuTiles.tsx
  frontend/src/components/common/JobStepper.tsx
  frontend/src/components/common/PageErrorBoundary.tsx
  frontend/src/components/common/ServerLog.tsx
  frontend/src/components/common/StaleJobWarning.tsx
  frontend/src/components/common/chartKit.tsx
  frontend/src/components/layout/AppShell.tsx
  frontend/src/components/layout/Logo.tsx
  frontend/src/components/layout/ThemeToggle.tsx
  frontend/src/hooks/useAuth.ts
  frontend/src/main.tsx
  frontend/src/pages/Dashboard/DashboardPage.tsx
  frontend/src/pages/Explorer/ExplorerPage.tsx
  frontend/src/pages/Jobs/AccuracySampling.tsx
  frontend/src/pages/Jobs/AgentHighlights.tsx
  frontend/src/pages/Jobs/AgentTab.tsx
  frontend/src/pages/Jobs/BatchUpload.tsx
  frontend/src/pages/Jobs/JobDetailPage.tsx
  frontend/src/pages/Jobs/JobsPage.tsx
  frontend/src/pages/Jobs/SubmitJobPage.tsx
  frontend/src/pages/Login/LoginPage.tsx
  frontend/src/pages/Metrics/MetricsPage.tsx
  frontend/src/pages/Models/KnownIssuesTab.tsx
  frontend/src/pages/Models/ModelsPage.tsx
  frontend/src/pages/Models/ProfilesTab.tsx
  frontend/src/pages/Models/RecipesTab.tsx
  frontend/src/pages/Models/SettingEffectsTab.tsx
  frontend/src/pages/Recipes/RecipesPage.tsx
  frontend/src/pages/Reports/ReportsPage.tsx
  frontend/src/pages/Settings/ReadingCheckPanel.tsx
  frontend/src/pages/Settings/SectionForm.tsx
  frontend/src/pages/Settings/ServersPanel.tsx
  frontend/src/pages/Settings/SettingsPage.tsx
  frontend/src/pages/Settings/sections.ts
  frontend/src/pages/Trials/TrialDetailPage.tsx
  frontend/src/styles/app.css
  frontend/src/styles/models.css
  frontend/src/styles/rich.css
  frontend/src/styles/theme-aubergine.css
  frontend/src/styles/theme-dark.css
  frontend/src/styles/theme-teal.css
  frontend/src/theme/theme.ts
  frontend/src/ui/icons.tsx
  frontend/src/ui/index.tsx
  frontend/src/utils/format.ts
  frontend/index.html
  frontend/package.json
  frontend/tsconfig.json
  frontend/vite.config.ts

================================================================================
FILE: frontend/src/App.tsx
================================================================================
import { lazy } from "react";
import { Navigate, Route, Routes } from "react-router-dom";
import { Alert, Button, Loading } from "./ui";
import AppShell from "./components/layout/AppShell";
import { useMe } from "./hooks/useAuth";
import DashboardPage from "./pages/Dashboard/DashboardPage";
import LoginPage from "./pages/Login/LoginPage";

// The dashboard and login load with the app; every other page (and its charts) loads on first visit,
// so the first screen appears sooner.
const ExplorerPage = lazy(() => import("./pages/Explorer/ExplorerPage"));
const JobDetailPage = lazy(() => import("./pages/Jobs/JobDetailPage"));
const JobsPage = lazy(() => import("./pages/Jobs/JobsPage"));
const SubmitJobPage = lazy(() => import("./pages/Jobs/SubmitJobPage"));
const MetricsPage = lazy(() => import("./pages/Metrics/MetricsPage"));
const ModelsPage = lazy(() => import("./pages/Models/ModelsPage"));
const ReportsPage = lazy(() => import("./pages/Reports/ReportsPage"));
const SettingsPage = lazy(() => import("./pages/Settings/SettingsPage"));
const TrialDetailPage = lazy(() => import("./pages/Trials/TrialDetailPage"));

function Protected() {
  const { data: me, isLoading, error, refetch, isFetching } = useMe();
  if (isLoading) return <Loading full />;
  // not signed in is a 401 (me = null); anything else (server down, 5xx) is not a reason to show the login page
  if (me === undefined && error) {
    return (
      <div className="center" style={{ minHeight: "calc(100 * var(--vh, 1vh))", padding: 16 }}>
        <Alert tone="error" style={{ maxWidth: 560 }} title="Cannot reach the Model Eval server">
          <div>{(error as Error).message}. Your session is kept; retry once it is back.</div>
          <Button size="sm" variant="outline" className="mt-8" disabled={isFetching} onClick={() => void refetch()}>
            {isFetching ? "Trying…" : "Retry"}
          </Button>
        </Alert>
      </div>
    );
  }
  if (!me) return <Navigate to="/login" replace />;
  return <AppShell />;
}

export default function App() {
  return (
    <Routes>
      <Route path="/login" element={<LoginPage />} />
      <Route element={<Protected />}>
        <Route path="/" element={<DashboardPage />} />
        <Route path="/submit" element={<SubmitJobPage />} />
        <Route path="/jobs" element={<JobsPage />} />
        <Route path="/jobs/:id" element={<JobDetailPage />} />
        <Route path="/trials/:id" element={<TrialDetailPage />} />
        <Route path="/explorer" element={<ExplorerPage />} />
        <Route path="/metrics" element={<MetricsPage />} />
        <Route path="/reports" element={<ReportsPage />} />
        <Route path="/models" element={<ModelsPage />} />
        <Route path="/recipes" element={<ModelsPage />} />
        <Route path="/known-issues" element={<ModelsPage />} />
        <Route path="/what-helped" element={<ModelsPage />} />
        <Route path="/settings" element={<SettingsPage />} />
        <Route path="*" element={<Navigate to="/" replace />} />
      </Route>
    </Routes>
  );
}

================================================================================
FILE: frontend/src/api/client.ts
================================================================================
// Small fetch wrapper: same-origin /api, session cookie, JSON in/out, readable errors.

export class ApiError extends Error {
  constructor(public status: number, message: string, public detail?: unknown) {
    super(message);
  }
}

function messageFrom(detail: unknown, fallback: string): string {
  if (typeof detail === "string") return detail;
  if (Array.isArray(detail)) {
    return detail
      // "concurrencies: each user count must be between 1 and 4,096" (pydantic's "Value error, " prefix dropped)
      .map((d) => (d && typeof d === "object" && "msg" in d
        ? `${(d as { loc?: unknown[] }).loc?.slice(-1)[0] ?? ""}: ${(d as { msg: string }).msg.replace(/^(Value|Assertion) error, /, "")}`
        : String(d)))
      .join("; ");
  }
  return fallback;
}

export async function api<T>(path: string, init: RequestInit = {}): Promise<T> {
  const res = await fetch(`/api${path}`, {
    credentials: "same-origin",
    ...init,
    headers: { "Content-Type": "application/json", ...(init.headers ?? {}) },
  });
  if (res.status === 204) return undefined as T;
  // the session ended (expired, or signed out in another tab): go to the login page, then come back here
  if (res.status === 401 && !path.startsWith("/auth/") && window.location.pathname !== "/login") {
    window.location.assign(`/login?next=${encodeURIComponent(window.location.pathname + window.location.search)}`);
  }
  const body = await res.json().catch(() => undefined);
  if (!res.ok) {
    const detail = body?.detail;
    throw new ApiError(res.status, messageFrom(detail, `${res.status} ${res.statusText}`), detail);
  }
  return body as T;
}

export const get = <T,>(path: string) => api<T>(path);
export const post = <T,>(path: string, data?: unknown) =>
  api<T>(path, { method: "POST", body: data === undefined ? undefined : JSON.stringify(data) });
export const put = <T,>(path: string, data: unknown) => api<T>(path, { method: "PUT", body: JSON.stringify(data) });

================================================================================
FILE: frontend/src/api/jobs.ts
================================================================================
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
  agent_source?: AgentSourceInfo | null;   // for a trial that tested a recipe-agent idea: where it came from
}

/** Where a recipe-agent idea came from: page kind ("GitHub issue"), its title, full address, quote. */
export interface AgentSourceInfo { kind: string; title: string | null; url: string | null; quote: string | null }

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
    env?: Record<string, string>;            // SGLANG_* variables the source page sets for this idea
    // a setup for more GPUs than this server: its other settings are tried with the job's own GPU layout
    adapted?: { from_gpus: number; removed: Record<string, unknown> } | null;
    hints?: Record<string, string>;          // settings the speed search tries itself (the MoE engine)
    // the order the job tries the ideas in: the most likely to help the job's goal first
    rank?: { place: number; of: number; goal: string; why: string } | null } | null;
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
  files?: string[];                   // a pull request's changed files read with it (its launch commands)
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
  agent_source?: AgentSourceInfo | null;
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

/** One cookbook launch setting: which hardware / precision / strategy it is for, and its server flags. */
export interface RecipeCell {
  match: Record<string, string>;
  verified: boolean;
  flags?: string[];
  [key: string]: unknown;
}

export interface Recipe {
  id: number;
  model_family: string;
  source: string;
  source_ref: string | null;
  cells: RecipeCell[] | null;
  docker_images: Record<string, string> | null;
  status: "active" | "draft" | "rejected";
  fetched_at: string | null;
}

================================================================================
FILE: frontend/src/api/profiles.ts
================================================================================
// Models → Profiles: model profiles with the automatic daily checks (Hugging Face, OpenRouter, SGLang).

export type Effect = "none" | "may" | "affects";
export type UpdateKind = "auto" | "pending" | "accepted" | "kept" | "superseded";

export interface Finding {
  source: "huggingface" | "openrouter" | "sglang";
  kind: "note" | "update" | "decision";
  effect: Effect;
  title: string;
  detail?: string;
  url?: string | null;
  diff?: string | null;
  update_id?: number;
  state?: string;
}

export interface ProfileCheck {
  id: number;
  checked_at: string;
  ok: boolean;
  errors: string[];
  findings: Finding[];
}

export interface ProfileUpdate {
  id: number;
  kind: UpdateKind;
  profile_version: number;
  effect: Effect;
  source: string;
  title: string;
  detail: string | null;
  changes: Record<string, unknown>;
  before: Record<string, unknown> | null;
  url: string | null;
  diff: string | null;
  created_at: string;
  decided_at: string | null;
}

export interface ProfileSummary {
  name: string;
  display_name: string;
  org: string | null;
  status: string;
  version: number;
  updated: string | null;
  hf_repo: string | null;
  openrouter_model: string | null;
  precision: string | null;
  last_check: ProfileCheck | null;
  pending: number;
  auto_updates: number;
  accepted: number;
  recent_auto: number;
  jobs: number;
}

export interface ProfileList {
  enabled: boolean;
  check_every_hours: number;
  last_checked_at: string | null;
  profiles: ProfileSummary[];
}

export interface ProfileJob {
  id: number;
  model_name: string;
  status: string;
  verdict: string | null;
  created_at: string;
  reference: number | null;
  accuracy: number | null;
  profile_version: number | null;
}

export interface ProfileDetail extends ProfileSummary {
  identity: Record<string, unknown>;
  template_versions: string[];
  accuracy: {
    thinking_on: boolean | null;
    default_effort: string | null;
    effort_levels: string[];
    request: Record<string, unknown> | null;
    sampling: Record<string, unknown>;
    never_send: string[];
    reasoning_parser: string | null;
    tool_call_parser: string | null;
    benchmark: string | null;
    runs: number | null;
  };
  reference: {
    model: string | null;
    assumed: Record<string, unknown>;
    providers: string | null;
    try_if_mismatch: Record<string, unknown>[];
    vendor_verifier: string | null;
    do_not_use: string[];
  };
  serving: {
    image: string | null;
    required_flags: Record<string, unknown>;
    start_flags?: Record<string, unknown>;
    keep: Record<string, unknown>;
    forced_by_sglang: Record<string, unknown>;
    avoid_for_accuracy: string[];
    speculative: string[];
    speculative_note: string | null;
    known_issues: string[];
  };
  verify: string[];
  applied: { id: number; kind: string; title: string }[];
  warnings: string[];
  updates: ProfileUpdate[];
  checks: ProfileCheck[];
  job_list: ProfileJob[];
}

/** Plain words for an update's effect on the accuracy test. */
export const EFFECT: Record<Effect, { label: string; color: "success" | "warning" | "error" }> = {
  none: { label: "no effect on test", color: "success" },
  may: { label: "may affect test", color: "warning" },
  affects: { label: "affects test", color: "error" },
};

export const SOURCE_LABEL: Record<string, string> = {
  huggingface: "Hugging Face", openrouter: "OpenRouter", sglang: "SGLang",
};

================================================================================
FILE: frontend/src/api/types.ts
================================================================================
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

================================================================================
FILE: frontend/src/components/agent/modelCard.tsx
================================================================================
// The maker's model card (read by the recipe agent) and the small animated pieces the Agent tab, the Overview
// and the Trial page share: count-up numbers, bars that grow in once, and the card's sampling advice.
import { useEffect, useState } from "react";
import { Tooltip, UrlLink } from "../../ui";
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
      {" "}— reference only, never applied.{url && <> Card: <UrlLink href={url} /></>}
    </p>
  );
}

================================================================================
FILE: frontend/src/components/common/AgentSource.tsx
================================================================================
import { Tooltip, UrlLink } from "../../ui";
import type { AgentSourceInfo } from "../../api/jobs";

/** Only real web addresses become links (never javascript: or other schemes). */
export const safeUrl = (url: string | null | undefined) => (url && /^https?:\/\//i.test(url) ? url : null);

/** Where a recipe-agent idea came from, under its "from agent" chip: page kind and title, then the full
 *  link. The quote from the page shows on hover. Nothing for trials that did not come from the agent. */
export default function AgentSource({ s, maxWidth = 230 }: { s: AgentSourceInfo | null | undefined; maxWidth?: number | "none" }) {
  if (!s) return null;
  const text = `${s.kind}${s.title ? `: ${s.title}` : ""}`;
  const url = safeUrl(s.url);
  return (
    <Tooltip title={s.quote ? `“${s.quote}”` : ""} block>
      <div className="agent-src" style={{ minWidth: url && maxWidth !== "none" ? 190 : undefined, maxWidth }}>
        <span className="text-xs muted block">{text}</span>
        {url && <UrlLink className="text-xs block" href={url} onClick={(e) => e.stopPropagation()} />}
      </div>
    </Tooltip>
  );
}

/** A trial's reason without the idea's address in brackets, when the link is already shown beside it. */
export const reasonWithoutUrl = (reason: string | null | undefined, s: AgentSourceInfo | null | undefined) =>
  s?.url && reason ? reason.replace(` (${s.url})`, "") : reason ?? "";

================================================================================
FILE: frontend/src/components/common/BestResult.tsx
================================================================================
// The "best result" of a job, said in the job's own goal metric, the same way on the Jobs list and the Dashboard.
import type { Job } from "../../api/jobs";
import { num } from "../../utils/format";
import { metricText } from "./BestSoFarChart";

/** The best trial in the job's own goal metric ("812 ms TTFT p95"), with tok/s under it when the goal is a latency. */
export default function BestResult({ job: j }: { job: Job }) {
  if (j.verdict === "hold")
    return <span className="text-sm muted" title="The job ended on Hold: its best config did not pass the checks">none passed</span>;
  const b = j.best;
  if (!b) return <span className="faint">—</span>;
  const metric = j.goal?.metric ?? "tps_per_gpu";
  const v = metric === "ttft" ? b.ttft_p95_ms : metric === "tpot" ? b.tpot_p95_ms : b.tps_per_gpu;
  const running = j.status === "running" || j.status === "preparing";
  return (
    <div title={`Trial #${b.trial_number}${running ? ", best so far" : ""}`}>
      <div className="text-sm num">{v === null || v === undefined ? "—" : metricText(metric, v)}</div>
      {metric !== "tps_per_gpu" && b.tps_per_gpu !== null &&
        <div className="text-xs muted">{num(b.tps_per_gpu)} tok/s per GPU</div>}
    </div>
  );
}

================================================================================
FILE: frontend/src/components/common/BestSoFarChart.tsx
================================================================================
// Best-so-far curve (agreed design): each dot is one speed trial, labelled with what it tried; re-tests of the top
// configs are grey diamonds; the orange stepped line is the record. One plain sentence says what happened.
import { CartesianGrid, LabelList, Line, LineChart, ResponsiveContainer, Tooltip, XAxis, YAxis } from "recharts";
import type { Trial } from "../../api/jobs";
import { C, ChartLegend, TipBox, niceRange, pctChange, tickFormat, signed, useAxis, useFirstAnimation, type LegendItem } from "./chartKit";
import { msNum, num, pp } from "../../utils/format";

type Kind = "search" | "retest" | "failed";
export interface Point {
  n: number; label: string; full: string; value: number; kind: Kind;
  record: number; recordSet: boolean; recordTrial: number; prevRecord: number | null; of: number | null; gsm8k: number | null;
}

const METRIC = {
  tps_per_gpu: { unit: "tok/s per GPU", higher: true, get: (t: Trial) => t.tps_per_gpu, fmt: (v: number) => num(v) },
  ttft: { unit: "ms TTFT p95", higher: false, get: (t: Trial) => t.ttft_p95_ms, fmt: msNum },
  tpot: { unit: "ms TPOT p95", higher: false, get: (t: Trial) => t.tpot_p95_ms, fmt: msNum },
} as const;
type MetricKey = keyof typeof METRIC;

/** A goal-metric value with its unit: "3,512 tok/s per GPU", "8.53 ms TPOT p95". */
export function metricText(metric: string, v: number): string {
  const M = METRIC[(metric in METRIC ? metric : "tps_per_gpu") as MetricKey];
  return `${M.fmt(v)} ${M.unit}`;
}

/** What a trial tried, in a few words (the full reason is in the tooltip). */
export function shortLabel(t: Trial): string {
  if (t.phase === "retest") {
    const m = /trial (\d+)/.exec(t.planner_reason ?? "");
    return m ? `re-test #${m[1]}` : "re-test";
  }
  if (t.search_group === "start") return "start";
  const r = (t.planner_reason ?? "").replace(/\s*\([^)]*\)/g, "").replace(/\s+—.*$/, "").replace(/;\s.*$/, "").trim();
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
    : `Best: trial ${best.n} (${best.label}) at ${M.fmt(best.value)} ${M.unit}, ${signed(pctChange(best.value, start.value), 0)}% vs the start, `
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
        ? `it was ${M.higher ? "faster" : "better"} on average over its two launches (${M.fmt(a)} vs ${M.fmt(r)} ${M.unit})`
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
  // 4 equal round steps around the data (3,000 / 3,500 / 4,000 …), never uneven marks; decimals only when a step needs them
  const { domain, ticks } = niceRange(Math.min(...vals), Math.max(...vals));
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
          <YAxis domain={domain} ticks={ticks} interval={0} tick={ax.tick} axisLine={false} tickLine={false} width={56}
                 tickFormatter={tickFormat(ticks)} />
          <Tooltip cursor={{ stroke: ax.c.grid }} content={({ active, payload }) => {
            const p = active && payload?.length ? (payload[0].payload as Point) : null;
            if (!p) return null;
            const lines: string[] = [`${M.fmt(p.value)} ${M.unit}`];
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
            if (p.gsm8k !== null && p.kind !== "retest") lines.push(`GSM8K ${pp(p.gsm8k)} vs base`);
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
                         formatter={(v: number) => M.fmt(v)} />
            )}
          </Line>
        </LineChart>
      </ResponsiveContainer>
      {!compact && <p className="text-sm mt-8">{summary(points, metric, chosen)}</p>}
    </div>
  );
}

================================================================================
FILE: frontend/src/components/common/Chips.tsx
================================================================================
import { Badge, type Tone } from "../../ui";

const STATUS: Record<string, [Tone, string]> = {
  queued: ["neutral", "Queued"], preparing: ["info", "Preparing"], running: ["info", "Running"],
  done: ["success", "Done"], partial: ["warning", "Partial"], failed: ["error", "Failed"],
  alerted: ["error", "Alerted"], cancelled: ["neutral", "Cancelled"],
  pass: ["success", "Pass"], fail: ["error", "Fail"], pending: ["neutral", "Pending"], skipped: ["neutral", "Skipped"],
};

export function StatusChip({ status }: { status: string }) {
  const [tone, label] = STATUS[status] ?? ["neutral", status];
  return <Badge tone={tone} variant={tone === "neutral" ? "outline" : "soft"} label={label} />;
}

const VERDICT: Record<string, [Tone, string]> = {
  release: ["success", "Release"], conditional: ["warning", "Conditional release"], hold: ["error", "Hold"],
};

export function VerdictChip({ verdict }: { verdict: string | null | undefined }) {
  if (!verdict) return <span className="faint">—</span>;
  const [tone, label] = VERDICT[verdict] ?? ["neutral", verdict];
  return <Badge tone={tone} label={label} />;
}

const SOURCE: Record<string, Tone> = { cookbook: "primary", agent: "accent", profile: "info", reused: "neutral", learned: "success" };

export function SourceChip({ source }: { source: string }) {
  return <Badge variant={source === "agent" ? "soft" : "outline"} tone={SOURCE[source] ?? "neutral"}
    label={source === "agent" ? "from agent" : source} />;
}

================================================================================
FILE: frontend/src/components/common/DiffView.tsx
================================================================================
// A unified diff shown in the app (the office network cannot open Hugging Face): added lines green, removed red.
export default function DiffView({ diff, maxHeight = 360 }: { diff: string; maxHeight?: number }) {
  const lines = diff.split("\n");
  return (
    <pre className="diffview" style={{ maxHeight }}>
      {lines.map((l, i) => {
        const add = l.startsWith("+") && !l.startsWith("+++");
        const del = l.startsWith("-") && !l.startsWith("---");
        const head = l.startsWith("@@") || l.startsWith("+++") || l.startsWith("---") || l.startsWith("… ");
        return <span key={i} className={head ? "dv-head" : add ? "dv-add" : del ? "dv-del" : undefined}>{l || " "}</span>;
      })}
    </pre>
  );
}

================================================================================
FILE: frontend/src/components/common/GpuTiles.tsx
================================================================================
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

/** GPU numbers, with runs shortened: [0,1,2,3,6] → "0–3, 6". */
export function list(ns: number[]): string {
  const s = [...new Set(ns)].sort((a, b) => a - b);
  const out: string[] = [];
  for (let i = 0; i < s.length; i++) {
    let j = i;
    while (j + 1 < s.length && s[j + 1] === s[j] + 1) j++;
    out.push(j - i >= 2 ? `${s[i]}–${s[j]}` : j > i ? `${s[i]}, ${s[j]}` : `${s[i]}`);
    i = j;
  }
  return out.join(", ");
}

// Words in nvidia-smi names that say how the card is built, not what it is ("NVIDIA H100 80GB HBM3" → "H100").
const FORM = /^(nvidia|tesla|sxm\d*|pcie|nvl|hbm\d*e?|ac|oam|\d+\s?gb)$/i;

/** A GPU's short type from its nvidia-smi name, by rule (no list of known GPUs): "NVIDIA B300 SXM6 AC" → "B300". */
export function shortGpuName(name: string | null | undefined): string {
  const words = (name ?? "").replace(/-(\d+GB)\b/i, " $1").split(/\s+/).filter((w) => w && !FORM.test(w));
  return words.join(" ") || (name ?? "").trim() || "GPU";
}

/** "8 × B300 · 288 GB each", or "6 × H100 + 2 × A100" for a mixed server; read from the last check, so new or
 *  swapped GPUs show up by themselves. */
export function gpuTypes(gpus: GpuReading[], fallbackGb: number | null = null): string {
  const named = gpus.map((g) => ({ n: shortGpuName(g.name), gb: g.memory_total_gb ?? fallbackGb }));
  if (!named.length) return "";
  const counts = new Map<string, number>();
  for (const g of named) counts.set(g.n, (counts.get(g.n) ?? 0) + 1);
  const kinds = [...counts].map(([n, c]) => `${c} × ${n}`).join(" + ");
  const gbs = new Set(named.map((g) => (g.gb ? Math.round(g.gb) : null)));
  const gb = gbs.size === 1 ? [...gbs][0] : null;
  return gb && counts.size === 1 ? `${kinds} · ${gb} GB each` : kinds;
}

/** The four GPU colours in words, shown once above the server list. */
export function GpuLegend() {
  const items: [GpuState, string][] = [["ours", "our test"], ["other", "other program"], ["idle", "idle, holding memory"], ["free", "free"]];
  return (
    <span className="gpu-legend">
      {items.map(([k, label]) => (
        <span key={k} className="gpu-legend-i"><span className={cx("gpu-sq", k !== "free" && k)} />{label}</span>
      ))}
    </span>
  );
}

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
          GPU {v.g.index} · {shortGpuName(v.g.name)} · {v.g.util_pct != null ? `${v.g.util_pct}% busy` : "busy % not read"} ·{" "}
          {v.totalGb ? `${Math.round(v.g.memory_used_gb ?? 0)} of ${Math.round(v.totalGb)} GB` : `${Math.round(v.g.memory_used_gb ?? 0)} GB used`}
          {v.g.temp_c != null ? ` · ${v.g.temp_c} °C` : ""}{v.forJobs ? "" : " · not for jobs"}
        </div>
      ))}
    </div>
  );
}

================================================================================
FILE: frontend/src/components/common/JobStepper.tsx
================================================================================
import { Tooltip, cx, useMediaQuery } from "../../ui";
import { CheckIcon, InfoIcon } from "../../ui/icons";
import type { Job, Trial } from "../../api/jobs";

export const STEPS = ["Checks", "Baseline", "Phase A · accuracy", "Phase B · performance", "Confirm top 2",
  "Stability", "Report"];

/** What each step does, shown on hover / focus of the small info icon next to the step. */
export function stepInfo(i: number, stabilityMinutes = 30): string {
  return [
    "Checks the model path, its files and the container image on the GPU server before anything runs. The recipe agent "
      + "meanwhile looks up known serving recipes (GitHub, LMSYS). The job waits here until the server is free.",
    "Runs the model once with the safest config. Its GSM8K accuracy and speed are the reference every later trial is compared with.",
    "Accuracy loop: tries settings that can change the model's answers and keeps only those whose GSM8K score stays close to the baseline.",
    "Performance search: tunes speed settings among the configs that kept their accuracy, to raise tokens/s per GPU. "
      + "It stops when the gains level off.",
    "Re-tests the two fastest configs from scratch, with the full GSM8K set, so a single lucky run cannot win.",
    `Runs the winner under steady load for ${stabilityMinutes} minutes to make sure it does not crash or slow down over time.`,
    "Writes the validation report and the proposed deployment command for the best config.",
  ][i] ?? "";
}

const VERIFY_INFO = (job: string) =>
  `Re-checks the best config of ${job ? `job #${job}` : "an earlier job"} (same model and setup) instead of searching again. `
  + "If it still passes, Phase A, Phase B and Top 2 are skipped.";

/** Small info icon with a hover / focus tooltip; also used by the "What happens next" list on Submit job. */
export function StepInfo({ text, label, size = 13 }: { text: string; label: string; size?: number }) {
  if (!text) return null;
  return (
    <Tooltip title={text} className="info-tip-anchor">
      <span className="info-tip" tabIndex={0} role="img" aria-label={`About ${label}: ${text}`}>
        <InfoIcon size={size} />
      </span>
    </Tooltip>
  );
}

const TRIAL_STEP: Record<string, number> = { baseline: 1, A: 2, verify: 1, B: 3, retest: 4, stability: 5, fallback: 5 };

/** "Verify only": the job re-checked an earlier job's best config instead of searching (same model and setup).
 *  Returns that job's number ("" when the reason does not name it), or null for a normal job. */
export function verifiedJobOf(trials: Pick<Trial, "phase" | "planner_reason">[] | undefined): string | null {
  const ts = trials ?? [];
  const v = ts.find((t) => t.phase === "verify");
  if (!v || ts.some((t) => ["baseline", "A", "B"].includes(t.phase))) return null;   // failed verify → full search
  return /job #(\d+)/.exec(v.planner_reason ?? "")?.[1] ?? "";
}

/** The step a job is on — for a stopped job, the step it stopped at: from its trials when they are known
 *  (most precise), else from the phase line ("Stopped at the checks"), else none. */
export function activeStep(job: Pick<Job, "status" | "phase">, trials?: Pick<Trial, "phase">[]): number {
  if (["done", "partial"].includes(job.status)) return STEPS.length;
  const p = (job.phase ?? "").toLowerCase();
  const ended = ["failed", "alerted", "cancelled"].includes(job.status);
  if (ended && trials) {
    const last = [...trials].reverse().find((t) => t.phase in TRIAL_STEP);
    if (last) return TRIAL_STEP[last.phase];
    if (job.status === "alerted") return 1;                   // alerted = the baseline failed GSM8K
    if (!p.startsWith("stopped at") || p.includes("check")) return 0;   // no trial ran: it stopped in the checks
  }
  if (ended && (p === "stopped" || p === "cancelled")) return -1;    // where is not known: no step is marked
  if (job.status === "queued" || p.includes("check") || p.includes("waiting")) return 0;
  if (p.includes("baseline")) return 1;
  if (p.includes("re-test")) return 4;
  if (p.includes("phase a") || p.includes("accuracy")) return 2;
  if (p.includes("phase b")) return 3;
  if (p.includes("confirm") || p.includes("re-test")) return 4;
  if (p.includes("stability")) return 5;
  if (p.includes("report")) return 6;
  return 2;
}

// Short labels for narrow places (dashboard card): same steps, fits without a scrollbar.
const SHORT = ["Checks", "Baseline", "Phase A", "Phase B", "Top 2", "Stability", "Report"];

export default function JobStepper({ job, compact = false, trials }: {
  job: Pick<Job, "status" | "phase"> & Partial<Pick<Job, "stability_minutes">>; compact?: boolean;
  trials?: Pick<Trial, "phase" | "planner_reason">[];
}) {
  const verified = verifiedJobOf(trials);
  const done = ["done", "partial"].includes(job.status);
  const running = !["failed", "alerted", "cancelled"].includes(job.status);
  // verify only: the verify trial is the baseline step; while it runs the phase line still says "Phase A"
  const active = verified !== null && running && !done && activeStep(job, trials) === 2 ? 1 : activeStep(job, trials);
  const failed = ["failed", "alerted"].includes(job.status);
  compact = useMediaQuery("(max-width: 599px)") || compact;   // phones always get the short labels
  const label = (s: string, i: number) =>
    compact ? SHORT[i] : s === "Stability" ? `Stability ${job.stability_minutes ?? 30} min` : s;
  return (
    <div className={cx("stepper", compact && "compact")} role="list">
      {STEPS.map((s, i) => {
        const isDone = active > i || active >= STEPS.length;
        const isError = failed && i === active;
        const isActive = !isError && i === active;
        return (
          <div key={s} role="listitem" aria-current={isActive ? "step" : undefined}
            className={cx("step", isDone && "is-done", isActive && "is-active", isError && "is-error")}>
            <span className="step-dot">{isDone ? <CheckIcon size={compact ? 13 : 15} /> : isError ? "!" : i + 1}</span>
            <span className="step-label">
              {verified !== null && i === 1 ? (compact ? "Verify" : `Verify ${verified ? `job #${verified}` : "earlier"} config`) : label(s, i)}
              {!compact && <StepInfo label={s}
                text={verified !== null && i === 1 ? VERIFY_INFO(verified) : stepInfo(i, job.stability_minutes ?? 30)} />}
            </span>
            {verified !== null && done && i >= 2 && i <= 4 && !compact && <span className="step-opt">skipped</span>}
          </div>
        );
      })}
    </div>
  );
}

================================================================================
FILE: frontend/src/components/common/PageErrorBoundary.tsx
================================================================================
// A page that throws while drawing shows this box instead of blanking the whole app; the menu stays usable.
// AppShell keys it by the page address, so opening another page starts clean.
import { Component, type ErrorInfo, type ReactNode } from "react";
import { Alert, Button } from "../../ui";

interface State { error: Error | null }

export default class PageErrorBoundary extends Component<{ children: ReactNode }, State> {
  state: State = { error: null };

  static getDerivedStateFromError(error: Error): State {
    return { error };
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    console.error("page failed to draw", error, info.componentStack);
  }

  render() {
    const { error } = this.state;
    if (!error) return this.props.children;
    return (
      <Alert tone="error" title="This page could not be shown.">
        <div className="text-sm">Something in its data was not what the page expected. Other pages still work. Reload to try again.</div>
        <pre className="pre text-xs mt-8 mb-8" style={{ whiteSpace: "pre-wrap", overflowWrap: "anywhere", opacity: 0.8 }}>{error.message}</pre>
        <Button size="sm" variant="outline" onClick={() => window.location.reload()}>Reload</Button>
      </Alert>
    );
  }
}

================================================================================
FILE: frontend/src/components/common/ServerLog.tsx
================================================================================
// Live progress of a trial's server: one plain sentence ("Preparing CUDA graphs (12 of 52)") and the last lines
// of its log. Before this the page said only "running": a 20-minute start looked the same as a hang.
import { useEffect, useRef, useState } from "react";
import { Badge, Button, Card, CardBody, CardHeader, cx } from "../../ui";
import { CheckIcon, CopyIcon } from "../../ui/icons";
import type { Trial } from "../../api/jobs";
import { copyText } from "../../utils/format";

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
            void copyText(text).then((ok) => { if (ok) { setCopied(true); setTimeout(() => setCopied(false), 1500); } });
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

================================================================================
FILE: frontend/src/components/common/StaleJobWarning.tsx
================================================================================
import { Alert } from "../../ui";
import type { Job } from "../../api/jobs";
import { duration } from "../../utils/format";

/** True when a running job's worker has not sent a heartbeat for longer than the worker's own recovery limit. */
export function isStale(job: Pick<Job, "status" | "heartbeat_at" | "stale_after_seconds">): boolean {
  if (!["running", "preparing"].includes(job.status) || !job.heartbeat_at) return false;
  return Date.now() - new Date(job.heartbeat_at).getTime() > job.stale_after_seconds * 1000;
}

/** "No sign of life" warning for a job that still says running but whose worker stopped responding. */
export default function StaleJobWarning({ job }: { job: Pick<Job, "status" | "heartbeat_at" | "stale_after_seconds"> }) {
  if (!isStale(job)) return null;
  return (
    <Alert tone="warning" className="my-8">
      No sign of life from the worker for {duration(job.heartbeat_at)} — this job may be stuck. A running worker
      re-queues or stops it by itself; if this stays, check the worker on the services machine (deploy/status.sh).
    </Alert>
  );
}

================================================================================
FILE: frontend/src/components/common/chartKit.tsx
================================================================================
// One look for every chart (the agreed style): number tiles on top, values on the marks, a labelled dashed target
// line, colour with a meaning, faint horizontal grid only, small square legends, explaining tooltips, and a short
// grow-in animation the first time a chart appears (not on every live refresh).
import { useEffect, useRef, type ReactNode } from "react";
import { cx, useDark } from "../../ui";
import { BRAND_COLOR } from "../../theme/theme";

/** Colours with a meaning. Blue = the main series / target met, orange = highlight (record, this week),
 *  grey = context (missed target, re-tests), aqua / violet = second and third series. */
export const C = {
  blue: BRAND_COLOR, orange: "#f08a3e", aqua: "#0ea5e9", yellow: "#e0a325", violet: "#7c6cf0", red: "#e04b52",
  grey: "#8a8fa3",
};
export const CATEGORICAL = [C.blue, C.orange, C.aqua, C.yellow, "#e87ba4", "#64748b", C.violet, C.red];

export function useChartColors() {
  const dark = useDark();
  return {
    dark,
    grid: dark ? "#252a35" : "#e9efed",
    muted: dark ? "#7c8496" : "#9198ae",
    ink: dark ? "#c9ced8" : "#474d66",
    surface: dark ? "#13161e" : "#FFFFFF",
    missed: dark ? "#4a5163" : "#b9bdcc",
  };
}

/** Recharts axis / grid props in the agreed style. */
export function useAxis() {
  const c = useChartColors();
  return {
    grid: { stroke: c.grid, vertical: false },
    tick: { fontSize: 11, fill: c.muted },
    axisLine: false as const,
    tickLine: false as const,
    c,
  };
}

/** True only for the first render of a chart: animate on open, update quietly on live refreshes. */
export function useFirstAnimation(): boolean {
  const first = useRef(true);
  useEffect(() => { first.current = false; }, []);
  return first.current;
}

/** Axis 0 → a round top with room above the highest point (so its value label stays inside the chart), in 4 equal
 *  steps: 1,302 → 0 / 400 / 800 / 1,200 / 1,600; 24.16 → 0 / 8 / 16 / 24 / 32. */
export function niceScale(max: number, headroom = 1.15): { top: number; ticks: number[] } {
  if (!(max > 0)) return { top: 1, ticks: [0, 1] };
  const raw = (max * headroom) / 4;
  const mag = 10 ** Math.floor(Math.log10(raw));
  const step = ([1, 1.5, 2, 2.5, 3, 4, 5, 6, 8, 10].find((m) => m * mag >= raw) ?? 10) * mag;
  const ticks = [0, 1, 2, 3, 4].map((i) => Number((i * step).toPrecision(12)));
  return { top: ticks[4], ticks };
}

/** An axis around lo..hi (not from 0) in 4 equal round steps, with a little room above and below. */
export function niceRange(lo: number, hi: number): { domain: [number, number]; ticks: number[] } {
  if (!Number.isFinite(lo) || !Number.isFinite(hi)) return { domain: [0, 1], ticks: [0, 1] };
  const span = Math.max(hi - lo, Math.abs(hi) * 0.05, 1e-9);
  for (const m of [1, 1.5, 2, 2.5, 3, 4, 5, 6, 8, 10, 15, 20, 25, 30, 40, 50, 60, 80, 100]) {
    const mag = 10 ** Math.floor(Math.log10((span * 1.3) / 4));
    const step = m * mag;
    const bottom = Math.max(0, Math.floor((lo - span * 0.1) / step) * step);
    if (bottom + 4 * step >= hi + span * 0.1) {
      const ticks = [0, 1, 2, 3, 4].map((i) => Number((bottom + i * step).toPrecision(12)));
      return { domain: [ticks[0], ticks[4]], ticks };
    }
  }
  return { domain: [0, hi], ticks: [0, hi] };
}

/** Axis-mark text with as many decimals as the step between marks needs (0.8 / 1.6 / 2.4, not 1 / 2 / 2),
 *  thousands separated (3,500). */
export function tickFormat(ticks: number[]): (v: number) => string {
  const step = ticks.length > 1 ? Math.abs(ticks[1] - ticks[0]) : 1;
  // fewest decimals (0-3) that show every mark exactly: step 0.25 → 2, 0.8 → 1, 500 → 0
  const digits = [0, 1, 2, 3].find((d) => Math.abs(step * 10 ** d - Math.round(step * 10 ** d)) < 1e-6) ?? 3;
  return (v: number) => v.toLocaleString("en-US", { maximumFractionDigits: digits, minimumFractionDigits: digits });
}

/** YAxis props for niceScale: domain and the 5 equal marks. */
export function yScale(max: number) {
  const { top, ticks } = niceScale(max);
  return { domain: [0, top] as [number, number], ticks, interval: 0 as const, tickFormatter: tickFormat(ticks) };
}

/** Even marks for a time axis in seconds (every 30 s, 1, 2, 5, 10, 15, 30 or 60 min): no odd last mark like 4:21. */
export function timeTicks(maxSec: number, most = 6): number[] {
  const steps = [15, 30, 60, 120, 300, 600, 900, 1800, 3600];
  const step = steps.find((s) => maxSec / s <= most) ?? 3600;
  const out: number[] = [];
  for (let t = 0; t <= maxSec + 0.001; t += step) out.push(t);
  return out;
}

/** X axis for "by number of users" charts: room at both ends so the first and last points and their labels do not
 *  touch the edges, and the axis name centred under the plot. */
export function usersAxis(tick: object) {
  return {
    dataKey: "users", tick, axisLine: false as const, tickLine: false as const, interval: 0 as const,
    padding: { left: 18, right: 26 }, height: 38,
    label: { value: "users (requests at the same time)", position: "insideBottom" as const, offset: 0,
             fontSize: 11, fill: "#9198ae" },
  };
}

export type Tone = "good" | "warn" | "bad" | "neutral";
const TONE: Record<Tone, string> = { good: "tone-good", warn: "tone-warn", bad: "tone-bad", neutral: "tone-neutral" };

/** A summary number: optional icon chip, muted label, the value, a coloured status line under it.
 *  The tile's top edge and glow take the tone's colour. */
export function StatTile({ label, value, note, tone = "neutral", valueTone, icon }: {
  label: string; value: ReactNode; note?: ReactNode; tone?: Tone; valueTone?: Tone; icon?: ReactNode;
}) {
  return (
    <div className={cx("stat", tone !== "neutral" && `t-${tone}`)}>
      <div className="stat-top">
        {icon && <span className="stat-ico">{icon}</span>}
        <div className="stat-label">{label}</div>
      </div>
      <div className={cx("stat-value", valueTone && TONE[valueTone])}>{value}</div>
      {note && <div className={cx("stat-note", TONE[tone])}>{note}</div>}
    </div>
  );
}

export function StatRow({ children, inset }: { children: ReactNode; inset?: boolean }) {
  return <div className={cx("stat-row", inset && "inset")}>{children}</div>;
}

export type LegendItem = { label: string; color: string; shape?: "square" | "line" | "dash" | "dot" | "diamond" | "ring" };

export function ChartLegend({ items }: { items: LegendItem[] }) {
  return (
    <div className="legend">
      {items.map((i) => (
        <span key={i.label} className="legend-item">
          <LegendMark color={i.color} shape={i.shape ?? "square"} />
          {i.label}
        </span>
      ))}
    </div>
  );
}

function LegendMark({ color, shape }: { color: string; shape: NonNullable<LegendItem["shape"]> }) {
  if (shape === "line" || shape === "dash")
    return <span style={{ width: 16, borderTop: `2px ${shape === "dash" ? "dashed" : "solid"} ${color}` }} />;
  if (shape === "ring") return <span style={{ width: 10, height: 10, border: `2px solid ${color}`, borderRadius: "50%" }} />;
  if (shape === "diamond") return <span style={{ width: 8, height: 8, background: color, transform: "rotate(45deg)" }} />;
  return <span style={{ width: 10, height: 10, background: color, borderRadius: shape === "dot" ? "50%" : 3 }} />;
}

/** Card heading + one plain sentence of what the chart shows. */
export function ChartTitle({ title, sub, right }: { title: string; sub?: ReactNode; right?: ReactNode }) {
  return (
    <div className="card-head">
      <div className="row" style={{ gap: 8 }}>
        <div className="card-title grow">{title}</div>
        {right}
      </div>
      {sub && <div className="text-sm muted" style={{ marginTop: 2 }}>{sub}</div>}
    </div>
  );
}

/** Tooltip box for recharts' `content`: a bold first line and plain lines under it. */
export function TipBox({ title, lines }: { title: ReactNode; lines: ReactNode[] }) {
  return (
    <div className="tipbox">
      <div className="tipbox-title">{title}</div>
      {lines.filter(Boolean).map((l, i) => <div key={i} className="tipbox-line">{l}</div>)}
    </div>
  );
}

/** Shown instead of empty axes, at the chart's height so the layout does not jump. */
export function NoData({ text, height = 200 }: { text: string; height?: number }) {
  return <div className="empty" style={{ height }}>{text}</div>;
}

export const signed = (v: number, digits = 1) => `${v > 0 ? "+" : v < 0 ? "−" : ""}${Math.abs(v).toFixed(digits)}`;
export const pctChange = (v: number, ref: number) => (ref ? (v / ref - 1) * 100 : 0);

================================================================================
FILE: frontend/src/components/layout/AppShell.tsx
================================================================================
import { Suspense, useEffect, useLayoutEffect, useRef, useState, type ReactNode } from "react";
import { Link, NavLink, Outlet, useLocation, useNavigate } from "react-router-dom";
import { useQuery } from "@tanstack/react-query";
import { Avatar, cx, Drawer, IconButton, Loading, useUp } from "../../ui";
import {
  AddCircleIcon, BookIcon, ChevronLeftIcon, ChevronRightIcon, DashboardIcon, DocumentIcon, ExpandLessIcon, ExploreIcon,
  InsightsIcon, ListIcon, LogoutIcon, MenuIcon, SettingsIcon, TuneIcon,
} from "../../ui/icons";
import Logo, { APP_NAME } from "./Logo";
import ThemeToggle from "./ThemeToggle";
import PageErrorBoundary from "../common/PageErrorBoundary";
import { timeZoneLabel } from "../../utils/format";
import { useLogout, useMe } from "../../hooks/useAuth";
import { get } from "../../api/client";
import type { Job } from "../../api/jobs";

const WIDTH = 264;
const COLLAPSED = 80;
const KEY = "me-sidebar";
const ACTIVE = ["queued", "preparing", "running"];

type NavItem = { to: string; label: string; icon: (s: number) => ReactNode; also?: string[] };
const NAV: { group: string; items: NavItem[] }[] = [
  { group: "Overview", items: [{ to: "/", label: "Dashboard", icon: (s) => <DashboardIcon size={s} /> }] },
  {
    group: "Evaluate",
    items: [
      { to: "/submit", label: "Submit job", icon: (s) => <AddCircleIcon size={s} /> },
      { to: "/jobs", label: "Jobs", icon: (s) => <ListIcon size={s} /> },
      { to: "/explorer", label: "Trial explorer", icon: (s) => <ExploreIcon size={s} /> },
    ],
  },
  {
    group: "Insights",
    items: [
      { to: "/metrics", label: "Metrics", icon: (s) => <InsightsIcon size={s} /> },
      { to: "/reports", label: "Reports", icon: (s) => <DocumentIcon size={s} /> },
      { to: "/models", label: "Models", icon: (s) => <BookIcon size={s} />, also: ["/recipes", "/known-issues", "/what-helped"] },
    ],
  },
  { group: "Admin", items: [{ to: "/settings", label: "Settings", icon: (s) => <SettingsIcon size={s} /> }] },
];

/** Title, section, icon and one line on what each page is for (shown in the page header). */
const PAGES: Record<string, { title: string; section: string; sub: string; icon: (s: number) => ReactNode }> = {
  "/": { title: "Dashboard", section: "Overview", sub: "Your fleet, running jobs and latest results at a glance.", icon: (s) => <DashboardIcon size={s} /> },
  "/submit": { title: "Submit a job", section: "Evaluate", sub: "Point Model Eval at a model and it deploys, benchmarks and tunes it for you.", icon: (s) => <AddCircleIcon size={s} /> },
  "/jobs": { title: "Jobs", section: "Evaluate", sub: "Every evaluation run, its progress and its verdict.", icon: (s) => <ListIcon size={s} /> },
  "/explorer": { title: "Trial explorer", section: "Evaluate", sub: "Compare trials side by side across jobs and configurations.", icon: (s) => <ExploreIcon size={s} /> },
  "/metrics": { title: "Utilization metrics", section: "Insights", sub: "How well the fleet is used, week over week.", icon: (s) => <InsightsIcon size={s} /> },
  "/reports": { title: "Reports", section: "Insights", sub: "Release reports for finished evaluations.", icon: (s) => <DocumentIcon size={s} /> },
  "/models": { title: "Models", section: "Insights", sub: "Model profiles, serving recipes, known issues and what helped.", icon: (s) => <BookIcon size={s} /> },
  "/recipes": { title: "Models", section: "Insights", sub: "Model profiles, serving recipes, known issues and what helped.", icon: (s) => <BookIcon size={s} /> },
  "/known-issues": { title: "Models", section: "Insights", sub: "Model profiles, serving recipes, known issues and what helped.", icon: (s) => <BookIcon size={s} /> },
  "/what-helped": { title: "Models", section: "Insights", sub: "Model profiles, serving recipes, known issues and what helped.", icon: (s) => <BookIcon size={s} /> },
  "/settings": { title: "Settings", section: "Admin", sub: "Servers, checks and evaluation defaults.", icon: (s) => <SettingsIcon size={s} /> },
};

/** Jobs in progress, for the badge in the menu and the header (shares the dashboard's cached list). */
function useActiveCount() {
  const { data } = useQuery({ queryKey: ["jobs", "all"], queryFn: () => get<Job[]>("/jobs?status=all"), refetchInterval: 15_000 });
  return (data ?? []).filter((j) => ACTIVE.includes(j.status)).length;
}

function UserCard({ collapsed }: { collapsed: boolean }) {
  const { data: me } = useMe();
  const logout = useLogout();
  const navigate = useNavigate();
  const [open, setOpen] = useState(false);
  const ref = useRef<HTMLDivElement>(null);
  useEffect(() => {
    if (!open) return undefined;
    const h = (e: MouseEvent) => { if (!ref.current?.contains(e.target as Node)) setOpen(false); };
    const k = (e: KeyboardEvent) => { if (e.key === "Escape") setOpen(false); };
    document.addEventListener("mousedown", h); document.addEventListener("keydown", k);
    return () => { document.removeEventListener("mousedown", h); document.removeEventListener("keydown", k); };
  }, [open]);
  const name = me?.display_name || me?.username || "";
  const initials = (name || "?").slice(0, 2).toUpperCase();
  return (
    <div className="sb-user" ref={ref}>
      {open && (
        <div className="sb-user-menu" role="menu">
          <div className="sb-user-menu-h">
            <Avatar size={30}>{initials}</Avatar>
            <div className="minw0"><b className="truncate block">{name}</b>{me?.role && <small>{me.role}</small>}</div>
          </div>
          <button type="button" role="menuitem" onClick={() => { setOpen(false); navigate("/settings"); }}>
            <TuneIcon size={15} />Settings
          </button>
          <div className="sb-user-sep" />
          <button type="button" role="menuitem" className="danger"
            onClick={() => { setOpen(false); logout.mutate(undefined, { onSuccess: () => navigate("/login") }); }}>
            <LogoutIcon size={15} />Log out
          </button>
        </div>
      )}
      <button type="button" className={cx("sb-user-btn", open && "on")} onClick={() => setOpen((o) => !o)}
        aria-haspopup="menu" aria-expanded={open} data-tip={collapsed && !open ? name : undefined}>
        <span className="sb-avatar"><Avatar size={34}>{initials}</Avatar><i className="sb-online" aria-label="Online" /></span>
        <span className="sb-user-t sb-label"><b className="truncate">{name}</b>{me?.role && <small>{me.role}</small>}</span>
        <span className="sb-user-chev sb-label"><ExpandLessIcon size={15} /></span>
      </button>
    </div>
  );
}

function SideNav({ onNavigate, collapsed = false }: { onNavigate?: () => void; collapsed?: boolean }) {
  const { pathname } = useLocation();
  const active = useActiveCount();
  const navRef = useRef<HTMLDivElement>(null);
  const [ind, setInd] = useState<{ top: number; h: number } | null>(null);
  // the white card behind the active page glides to it
  useLayoutEffect(() => {
    const el = navRef.current?.querySelector<HTMLElement>("a.active");
    setInd(el ? { top: el.offsetTop, h: el.offsetHeight } : null);
  }, [pathname, collapsed]);
  return (
    <nav className={cx("sidebar", collapsed && "is-collapsed")} aria-label="Main">
      <div className="sb-top">
        <Link to="/" className="sb-brand" onClick={onNavigate} title="Dashboard"><Logo size={36} tagline /></Link>
      </div>
      <div className="sb-nav" ref={navRef}>
        <span className="sb-ind" aria-hidden="true"
          style={{ transform: `translateY(${ind?.top ?? 0}px)`, height: ind?.h ?? 42, opacity: ind ? 1 : 0 }} />
        {NAV.map((g) => (
          <div key={g.group} className="sb-group">
            <div className="sb-group-l"><span className="sb-label">{g.group}</span></div>
            {g.items.map((it) => {
              const badge = it.to === "/jobs" && active > 0;
              return (
                <NavLink key={it.to} to={it.to} end={it.to === "/"} onClick={onNavigate}
                  className={({ isActive }) => cx("sb-link", (isActive || it.also?.some((p) => pathname.startsWith(p))) && "active")}
                  data-tip={badge ? `${it.label} · ${active} in progress` : it.label} aria-label={it.label}>
                  <span className="sb-nav-ico">{it.icon(17)}{badge && collapsed && <i className="sb-dot" />}</span>
                  <span className="sb-label">{it.label}</span>
                  {badge && <span className="sb-badge num sb-label" title={`${active} in progress`}>{active}</span>}
                </NavLink>
              );
            })}
          </div>
        ))}
      </div>
      <UserCard collapsed={collapsed} />
    </nav>
  );
}

export default function AppShell() {
  const wide = useUp("md");
  const [open, setOpen] = useState(false);
  const [collapsed, setCollapsed] = useState(() => localStorage.getItem(KEY) === "collapsed");
  useEffect(() => { localStorage.setItem(KEY, collapsed ? "collapsed" : "open"); }, [collapsed]);
  // Ctrl/Cmd + B folds the menu to icons and back
  useEffect(() => {
    const k = (e: KeyboardEvent) => {
      if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === "b") { e.preventDefault(); setCollapsed((c) => !c); }
    };
    window.addEventListener("keydown", k);
    return () => window.removeEventListener("keydown", k);
  }, []);
  const active = useActiveCount();
  const { pathname } = useLocation();
  const page = PAGES[pathname];
  // job / trial pages show "#id · model" in their own header, so the page header only names the kind of page
  const head = page ?? (pathname.startsWith("/jobs/")
    ? { title: "Job details", section: "Evaluate", sub: "Progress, trials and the verdict for one evaluation.", icon: (s: number) => <ListIcon size={s} /> }
    : pathname.startsWith("/trials/")
      ? { title: "Trial details", section: "Evaluate", sub: "One configuration: how it ran and what it scored.", icon: (s: number) => <ExploreIcon size={s} /> }
      : { title: APP_NAME, section: "", sub: "", icon: (s: number) => <DashboardIcon size={s} /> });
  const isCollapsed = wide && collapsed;

  return (
    <div className="shell">
      {wide ? (
        <div className={cx("sidebar-slot", isCollapsed && "is-collapsed")} style={{ width: isCollapsed ? COLLAPSED : WIDTH }}>
          <SideNav collapsed={isCollapsed} />
          <button type="button" className="sb-toggle" onClick={() => setCollapsed((c) => !c)}
            aria-label={collapsed ? "Expand menu" : "Collapse menu"} aria-expanded={!collapsed}
            data-tip={collapsed ? "Expand (Ctrl+B)" : "Collapse (Ctrl+B)"}>
            {collapsed ? <ChevronRightIcon size={14} /> : <ChevronLeftIcon size={14} />}
          </button>
        </div>
      ) : (
        <Drawer open={open} onClose={() => setOpen(false)} width={WIDTH}>
          <SideNav onNavigate={() => setOpen(false)} />
        </Drawer>
      )}
      <div className="main-col">
        <header className="ph">
          {!wide && <IconButton label="Open menu" onClick={() => setOpen(true)} style={{ marginLeft: -6 }}><MenuIcon size={20} /></IconButton>}
          <div className="ph-main" key={pathname}>
            <span className="ph-ico">{head.icon(22)}</span>
            <div className="ph-t">
              {wide && (
                <div className="ph-crumbs">
                  <Link to="/">{APP_NAME}</Link>
                  {head.section && <><ChevronRightIcon size={12} /><span>{head.section}</span></>}
                </div>
              )}
              <h1>{head.title}</h1>
              {head.sub && <p>{head.sub}</p>}
            </div>
          </div>
          <div className="ph-side">
            <Link to="/jobs" className={cx("ph-state", active > 0 && "is-busy")} title="Jobs refresh live">
              <span className="ph-state-l">Live</span>
              <span className="ph-state-dot" />
              <span className="ph-state-v">{active > 0 ? <><b className="num">{active}</b> in progress</> : "All quiet"}</span>
            </Link>
            {wide && <span className="ph-tz text-xs muted nowrap" title="Every time in the app is shown in this zone">Times: {timeZoneLabel()}</span>}
            <span className="ph-sep" aria-hidden="true" />
            <ThemeToggle />
          </div>
          <span className="ph-sheen" key={`s${pathname}`} aria-hidden="true" />
        </header>
        <main className="page">
          {/* pages load on first visit (see App.tsx); the menu and header stay while one loads */}
          <div className="page-body" key={pathname}>
            <Suspense fallback={<Loading pad={64} />}>
              <PageErrorBoundary key={pathname}><Outlet /></PageErrorBoundary>
            </Suspense>
          </div>
        </main>
      </div>
    </div>
  );
}

================================================================================
FILE: frontend/src/components/layout/Logo.tsx
================================================================================
// Model Eval logo, "Peak M": a soft squircle in the emerald-to-sky brand gradient holding an M drawn as a results
// chart, with a line rising to a white spark on the best run. Same drawing as public/favicon.svg.
// Motion (styles in rich.css), on a slow 9 s loop: the M draws itself, the line rises and the spark pops; while it
// holds, the spark breathes and a soft light glides along the M; then it erases in reverse and draws again.
// A shine crosses the tile now and then and "Eval" slowly flows between emerald and sky. Everything is slow and low-contrast, and it stops when the system asks for reduced motion.
import { useId } from "react";

export const APP_NAME = "Model Eval";
export const APP_TAGLINE = "LLM serving evaluation";

const M = "M11.5 34V17.5l8 10 8-10V34";

/** The mark alone (square). */
export function LogoMark({ size = 32, animated = true }: { size?: number; animated?: boolean }) {
  const id = useId().replace(/:/g, "");
  return (
    <svg width={size} height={size} viewBox="0 0 48 48" aria-hidden="true" className={`logo-mark pm${animated ? " is-animated" : ""}`}
      style={{ flex: "none", display: "block", overflow: "visible" }}>
      <defs>
        <linearGradient id={`${id}f`} x1="6" y1="4" x2="42" y2="44" gradientUnits="userSpaceOnUse">
          <stop offset="0" stopColor="#10B981" />
          <stop offset="1" stopColor="#0EA5E9" />
        </linearGradient>
        <linearGradient id={`${id}s`} x1="0" y1="3" x2="0" y2="28" gradientUnits="userSpaceOnUse">
          <stop offset="0" stopColor="#ffffff" stopOpacity="0.3" />
          <stop offset="1" stopColor="#ffffff" stopOpacity="0" />
        </linearGradient>
        <linearGradient id={`${id}b`} x1="0" y1="0" x2="1" y2="0">
          <stop offset="0" stopColor="#ffffff" stopOpacity="0" />
          <stop offset="0.5" stopColor="#ffffff" stopOpacity="0.35" />
          <stop offset="1" stopColor="#ffffff" stopOpacity="0" />
        </linearGradient>
        <clipPath id={`${id}c`}><rect x="3" y="3" width="42" height="42" rx="13" /></clipPath>
      </defs>
      <rect x="3" y="3" width="42" height="42" rx="13" fill={`url(#${id}f)`} />
      <rect x="3" y="3" width="42" height="42" rx="13" fill={`url(#${id}s)`} />
      <g clipPath={`url(#${id}c)`}>
        <rect className="pm-shine" x="-14" y="-6" width="12" height="60" fill={`url(#${id}b)`}/>
      </g>
      <rect x="3.5" y="3.5" width="41" height="41" rx="12.5" fill="none" stroke="#ffffff" strokeOpacity="0.2" />
      <g fill="none" stroke="#ffffff" strokeLinecap="round" strokeLinejoin="round">
        <path className="pm-m" d={M} strokeWidth="3.6" pathLength={100} />
        <path className="pm-glow" d={M} strokeWidth="3.6" pathLength={100} />
        <path className="pm-rise" d="M27.5 17.5l9-6" strokeWidth="3" strokeOpacity="0.7" pathLength={100} />
      </g>
      <circle className="pm-ring" cx="36.5" cy="11.5" r="3.4" fill="none" stroke="#ffffff" strokeWidth="1.2" />
      <circle className="pm-spark" cx="36.5" cy="11.5" r="3.4" fill="#ffffff" />
    </svg>
  );
}

/** Mark + "Model Eval" wordmark; "Eval" carries the brand gradient, which slowly flows. */
export default function Logo({ size = 32, showName = true, animated = true, className, tagline }: {
  size?: number; showName?: boolean; animated?: boolean; className?: string; tagline?: boolean;
}) {
  return (
    <span className={`logo${animated ? " is-animated" : ""}${className ? ` ${className}` : ""}`} aria-label={APP_NAME} role="img" style={{ fontSize: size * 0.56 }}>
      <LogoMark size={size} animated={animated} />
      {showName && (
        <span className="logo-text" aria-hidden="true">
          <span className="logo-word">Model <span className="logo-grad">Eval</span></span>
          {tagline && <span className="logo-tag">{APP_TAGLINE}</span>}
        </span>
      )}
    </span>
  );
}

================================================================================
FILE: frontend/src/components/layout/ThemeToggle.tsx
================================================================================
// Sun / moon switch for light and dark mode (styles in styles/theme-dark.css).
import { cx } from "../../ui";
import { MoonIcon, SunIcon } from "../../ui/icons";
import { useTheme } from "../../theme/theme";

export default function ThemeToggle({ className }: { className?: string }) {
  const [theme, toggle] = useTheme();
  const dark = theme === "dark";
  const label = dark ? "Switch to light mode" : "Switch to dark mode";
  return (
    <button type="button" className={cx("theme-toggle", dark && "is-dark", className)} onClick={toggle} title={label} aria-label={label}>
      <span className="tt-knob">
        <SunIcon size={14} className="tt-sun" />
        <MoonIcon size={14} className="tt-moon" />
      </span>
    </button>
  );
}

================================================================================
FILE: frontend/src/hooks/useAuth.ts
================================================================================
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { ApiError, get, post } from "../api/client";
import type { User } from "../api/types";

export function useMe() {
  return useQuery<User | null>({
    queryKey: ["me"],
    queryFn: async () => {
      try {
        return await get<User>("/auth/me");
      } catch (e) {
        if (e instanceof ApiError && e.status === 401) return null;
        throw e;
      }
    },
    staleTime: 60_000,
  });
}

export function useLogin() {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: (body: { username: string; password: string }) => post<User>("/auth/login", body),
    onSuccess: (user) => qc.setQueryData(["me"], user),
  });
}

export function useLogout() {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: () => post<void>("/auth/logout"),
    onSuccess: () => {
      qc.setQueryData(["me"], null);
      qc.clear();
    },
  });
}

================================================================================
FILE: frontend/src/main.tsx
================================================================================
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import App from "./App";
import { setTimeZone } from "./utils/format";
import "@fontsource-variable/jetbrains-mono";
import "./styles/app.css";
import "./styles/rich.css";
import "./styles/theme-dark.css";
import "./styles/models.css";

const queryClient = new QueryClient({
  defaultOptions: { queries: { retry: 1, refetchOnWindowFocus: false } },
});

// The look is CSS variables (src/styles/app.css light, src/styles/theme-dark.css dark), switched by
// <html data-theme> (src/theme/theme.ts), so no theme provider is needed.
// times are shown in the servers' zone: ask the backend which one before the first render (default Asia/Seoul;
// never wait more than 2 s, and render anyway if the call fails)
async function loadTimeZone() {
  const ctl = new AbortController();
  const timer = setTimeout(() => ctl.abort(), 2000);
  try {
    const r = await fetch("/api/health", { signal: ctl.signal });
    if (r.ok) setTimeZone((await r.json())?.time_zone);
  } catch { /* keep the default */ } finally {
    clearTimeout(timer);
  }
}

void loadTimeZone().then(() =>
  createRoot(document.getElementById("root")!).render(
    <StrictMode>
      <QueryClientProvider client={queryClient}>
        <BrowserRouter>
          <App />
        </BrowserRouter>
      </QueryClientProvider>
    </StrictMode>,
  ));

================================================================================
FILE: frontend/src/pages/Dashboard/DashboardPage.tsx
================================================================================
import { useState } from "react";
import { useNavigate } from "react-router-dom";
import { useQuery } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, CardBody, CardHeader, Col, Empty, Grid, Link, LinkButton, Row, Stack, Table, UrlLink } from "../../ui";
import { AddCircleIcon, ArrowRightIcon, BoltIcon, CheckCircleIcon, ClockIcon, DownloadIcon, ExternalIcon, GaugeIcon, ListIcon, PlayCircleIcon, ServerIcon, TrophyIcon, VerifiedIcon } from "../../ui/icons";
import { useMe } from "../../hooks/useAuth";
import { get } from "../../api/client";
import type { Job, JobDetail, MetricsSummary, Recipe, Report } from "../../api/jobs";
import type { ProfileList, ProfileSummary } from "../../api/profiles";
import type { Server, SettingsSection } from "../../api/types";
import { StatusChip, VerdictChip } from "../../components/common/Chips";
import JobStepper from "../../components/common/JobStepper";
import StaleJobWarning, { isStale } from "../../components/common/StaleJobWarning";
import BestSoFarChart, { bestSoFarPoints, metricText } from "../../components/common/BestSoFarChart";
import BestResult from "../../components/common/BestResult";
import { StatRow, StatTile, type Tone } from "../../components/common/chartKit";
import { clockTime, dateOnly, duration, ppCheck, secs, serverLabel } from "../../utils/format";
import GpuTiles, { GpuLegend, allowedSet, gpuTypes, viewOf } from "../../components/common/GpuTiles";

const DAY_MS = 24 * 3600_000;
const IDLE_ALERT_MIN = 60;
const LOW_DISK_TB = 0.5;

interface Attention { key: string; text: string; to: string; kind?: string; server?: string; since?: string }

// Most serious first: a broken server or a stuck job before a reminder.
const RANK = ["bad", "stale", "end", "disk", "idle", "old", "prof", "drafts"];
const SHOWN = 3;

/** Everything that needs a person, one line each. Empty when all is well. */
function attentionItems(jobs: Job[], servers: Server[], drafts: number, everyMin: number, now: number,
  profiles: ProfileSummary[] = []): Attention[] {
  const out: Attention[] = [];
  for (const j of jobs) {
    if (isStale(j)) out.push({ key: `stale${j.id}`, to: `/jobs/${j.id}`,
      kind: "stale", text: `Job #${j.id} ${j.model_name}: no sign of life for ${duration(j.heartbeat_at)}, it may be stuck` });
    if (["alerted", "failed"].includes(j.status) && j.finished_at && now - Date.parse(j.finished_at) < DAY_MS)
      out.push({ key: `end${j.id}`, to: `/jobs/${j.id}`, kind: "end",
        text: `Job #${j.id} ${j.model_name} ended ${j.status === "alerted" ? "Alerted" : "Failed"} ${duration(j.finished_at)} ago` });
  }
  for (const s of servers) {
    if (s.role === "disabled" || s.enabled === false) continue;
    const c = s.last_check;
    if (c && !c.ok) out.push({ key: `bad${s.id}`, to: "/settings", kind: "bad", text: `${s.name}: ${c.errors?.[0] ?? "needs attention"}` });
    if (s.last_check_at && now - Date.parse(s.last_check_at) > Math.max(3 * everyMin, 15) * 60_000)
      out.push({ key: `old${s.id}`, to: "/settings", kind: "old", server: s.name, since: s.last_check_at,
        text: `${s.name}: not checked for ${duration(s.last_check_at)}` });
    if (c?.disk && c.disk.free_tb < LOW_DISK_TB)
      out.push({ key: `disk${s.id}`, to: "/settings", kind: "disk", text: `${s.name}: only ${Math.round(c.disk.free_tb * 1000)} GB disk free` });
    if (c) {
      const idle = c.gpus.map((g) => viewOf(g, s.running_trials ?? [], allowedSet(s.allowed_gpus), c.gpu_memory_gb, now))
        .filter((v) => v.state === "idle" && v.g.idle_since && now - Date.parse(v.g.idle_since) >= IDLE_ALERT_MIN * 60_000);
      if (idle.length) {
        const gb = Math.round(idle.reduce((a, v) => a + (v.g.memory_used_gb ?? 0), 0));
        out.push({ key: `idle${s.id}`, to: "/", kind: "idle", text: `${s.name} GPU ${idle.map((v) => v.g.index).join(", ")}: `
          + `idle for over ${IDLE_ALERT_MIN} min while holding ${gb} GB` });
      }
    }
  }
  if (drafts) out.push({ key: "drafts", to: "/recipes", kind: "drafts", text: `${drafts} recipe${drafts === 1 ? "" : "s"} waiting for approval` });
  for (const p of profiles) {
    if (p.pending) out.push({ key: `prof${p.name}`, to: `/models?p=${encodeURIComponent(p.name)}`, kind: "prof",
      text: `${p.display_name}: ${p.pending} profile change${p.pending === 1 ? "" : "s"} waiting for Accept or Keep current` });
  }
  return tidy(out);
}

/** Same kind on several servers or profiles becomes one line; then most serious first. */
function tidy(items: Attention[]): Attention[] {
  const old = items.filter((i) => i.kind === "old");
  const prof = items.filter((i) => i.kind === "prof");
  const rest = items.filter((i) => !(old.length > 1 && i.kind === "old") && !(prof.length > 1 && i.kind === "prof"));
  if (old.length > 1) {
    const oldest = old.map((i) => i.since!).sort()[0];
    rest.push({ key: "old", kind: "old", to: "/settings",
      text: `${old.length} servers not checked recently, the longest for ${duration(oldest)} (${old.map((i) => i.server).join(", ")})` });
  }
  if (prof.length > 1) {
    rest.push({ key: "prof", kind: "prof", to: "/models", text: `${prof.length} model profiles have changes waiting for Accept or Keep current` });
  }
  const rank = (i: Attention) => { const r = RANK.indexOf(i.kind ?? ""); return r < 0 ? RANK.length : r; };
  return rest.map((i, n) => ({ i, n })).sort((a, b) => rank(a.i) - rank(b.i) || a.n - b.n).map((x) => x.i);
}

function AttentionBar({ items, loading, partial }: { items: Attention[]; loading: boolean; partial: boolean }) {
  const [all, setAll] = useState(false);
  if (loading) return null;
  if (!items.length && partial) return null;   // jobs or servers did not load: "all good" would be a guess
  if (!items.length) return <div className="attn-ok"><CheckCircleIcon size={16} />All good. Nothing needs you right now.</div>;
  return (
    <Alert className="attn" tone={items.some((i) => i.kind === "bad" || i.kind === "stale") ? "error" : "warning"}
      title={`${items.length} thing${items.length === 1 ? " needs" : "s need"} you`}>
      {(all ? items : items.slice(0, SHOWN)).map((i) => (
        <div key={i.key} className="attn-line text-sm">{i.text} · <Link to={i.to}>Open</Link></div>
      ))}
      {items.length > SHOWN && (
        <LinkButton className="text-sm fw-600 mt-4" onClick={() => setAll(!all)}>{all ? "Show fewer" : `${items.length - SHOWN} more`}</LinkButton>
      )}
    </Alert>
  );
}

const tone = (v: number | null | undefined, target: number, below: Tone = "warn"): Tone =>
  v === null || v === undefined ? "neutral" : v >= target ? "good" : below;
const vsTarget = (v: number | null | undefined, target: number, unit = "") =>
  `target ${target}${unit}${v === null || v === undefined ? "" : v >= target ? " · on target" : " · below"}`;

function RunningJob({ job }: { job: Job }) {
  const { data } = useQuery({ queryKey: ["job", job.id], queryFn: () => get<JobDetail>(`/jobs/${job.id}`), refetchInterval: 10_000 });
  const curve = bestSoFarPoints(data?.trials ?? [], data?.goal?.metric ?? "tps_per_gpu");
  const metric = job.goal?.metric ?? "tps_per_gpu";
  const bestV = !job.best ? null : metric === "ttft" ? job.best.ttft_p95_ms : metric === "tpot" ? job.best.tpot_p95_ms : job.best.tps_per_gpu;
  const gain = metric === "tps_per_gpu" && job.best?.tps_per_gpu && job.start_tps_per_gpu ? Math.round((job.best.tps_per_gpu / job.start_tps_per_gpu - 1) * 100) : null;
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
        Best so far: <b className="num" style={{ color: "var(--text)" }}>{bestV === null || bestV === undefined ? "—" : metricText(metric, bestV)}</b>{job.best ? ` (trial ${job.best.trial_number})` : ""}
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
  const { data: jobs, dataUpdatedAt, error: jobsError } = useQuery({ queryKey: ["jobs", "all"], queryFn: () => get<Job[]>("/jobs?status=all"), refetchInterval: 10_000 });
  // the worker re-checks every server every 2–10 min (Settings → GPU servers); reading the result is cheap
  const { data: servers, error } = useQuery({ queryKey: ["servers"], queryFn: () => get<Server[]>("/settings/servers"), refetchInterval: 30_000 });
  const { data: checks } = useQuery({ queryKey: ["settings", "server_checks"], queryFn: () => get<SettingsSection>("/settings/server_checks") });
  const { data: recipes } = useQuery({ queryKey: ["recipes"], queryFn: () => get<Recipe[]>("/recipes"), refetchInterval: 300_000 });
  const { data: profiles } = useQuery({ queryKey: ["profiles"], queryFn: () => get<ProfileList>("/profiles"), refetchInterval: 300_000 });
  const { data: reports } = useQuery({ queryKey: ["reports", "latest"], queryFn: () => get<Report[]>("/reports?limit=1"), refetchInterval: 300_000 });
  const every = Number(checks?.check_every_minutes ?? 2);
  const now = Date.now();
  const all = jobs ?? [];
  const runningAll = all.filter((j) => j.status === "running" || j.status === "preparing");
  const running = runningAll[0];
  const queued = all.filter((j) => j.status === "queued")
    .sort((a, b) => (a.starts_in_seconds ?? Infinity) - (b.starts_in_seconds ?? Infinity) || b.priority - a.priority || a.id - b.id);
  const recent = all.filter((j) => ["done", "partial", "alerted", "failed"].includes(j.status)).slice(0, 6);
  const runningOn = new Map(runningAll.map((j) => [j.server_name ?? "", j]));
  // servers running a job first, then other test servers, then production; disabled ones are listed apart
  const rank = (s: Server) => (runningOn.has(s.name) ? 0 : s.role === "test" ? 1 : 2);
  const active = (servers ?? []).filter((s) => s.role !== "disabled" && s.enabled !== false).sort((a, b) => rank(a) - rank(b) || a.id - b.id);
  const off = (servers ?? []).filter((s) => s.role === "disabled" || s.enabled === false);
  const jobsFailed = jobs === undefined && !!jobsError;
  const loading = (jobs === undefined && !jobsError) || (servers === undefined && !error);
  const items = attentionItems(all, servers ?? [], (recipes ?? []).filter((r) => r.status === "draft").length, every, now,
    profiles?.profiles ?? []);
  const report = reports?.[0];
  const when = (j: Job) => {
    if (j.starts_in_seconds === 0) return "next";
    if (j.starts_in_seconds != null) return `in about ${secs(j.starts_in_seconds)}`;
    const ahead = runningOn.get(j.server_name ?? "");
    return ahead ? `after #${ahead.id}` : "waiting";   // no estimate yet: say what it waits for
  };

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
            {runningAll.length > 1 ? <><b>{runningAll.length} jobs</b> are running.</>
              : running ? <>Job <b>#{running.id} · {running.model_name}</b> is {running.status}.</> : "No job is running right now."}
            {" "}{queued.length > 0 ? `${queued.length} waiting in the queue.` : "The queue is empty."}
          </p>
        </div>
        <Row gap={10} wrap>
          <Button variant="solid" size="lg" to="/submit" startIcon={<AddCircleIcon size={17} />}>Submit job</Button>
          <Button variant="outline" size="lg" to="/jobs" startIcon={<ListIcon size={17} />}>View jobs</Button>
        </Row>
      </section>

      <AttentionBar items={items} loading={loading} partial={jobsFailed || (servers === undefined && !!error)} />
      {jobsError && <Alert tone="error" className="mb-16">Jobs could not be loaded: {(jobsError as Error).message}</Alert>}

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
          {runningAll.length > 0 ? <Stack gap={16}>{runningAll.map((j) => <RunningJob key={j.id} job={j} />)}</Stack> : (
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
            {error && <Alert tone="error">GPU servers could not be loaded: {(error as Error).message}</Alert>}
            {active.length > 0 && (
              <Row gap={8} wrap justify="space-between">
                {active.some((s) => (s.last_check?.gpus ?? []).length > 0) ? <GpuLegend /> : <span />}
                {dataUpdatedAt > 0 && <span className="text-xs muted">Updated {clockTime(dataUpdatedAt)}</span>}
              </Row>
            )}
            {servers && active.length === 0 && (
              <Card><CardBody><p className="text-sm muted">No active GPU servers. <Link to="/settings">Add one in Settings</Link>.</p></CardBody></Card>
            )}
            {active.map((s) => {
              const c = s.last_check;
              const lowDisk = c?.disk && c.disk.free_tb < LOW_DISK_TB;
              const job = runningOn.get(s.name);
              const next = queued.find((q) => q.server_name === s.name);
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
                      {c.gpu_count > 0 && <p className="text-sm muted">
                        {gpuTypes(c.gpus ?? [], c.gpu_memory_gb) || `${c.gpu_count} GPUs`} · driver {c.driver} · CUDA {c.cuda}
                        {c.disk ? <> · <span className={lowDisk ? "c-warning fw-600" : undefined}>disk {c.disk.free_tb >= 1 ? `${c.disk.free_tb} TB` : `${Math.round(c.disk.free_tb * 1000)} GB`} free</span></> : ""}
                      </p>}
                      {s.role !== "production" && (
                        <p className="text-sm mt-4">
                          {job ? <>Running <Link to={`/jobs/${job.id}`}>#{job.id} {job.model_name}</Link></>
                            : <><span className="fw-600">{c.ok ? "Ready for jobs" : "No job of ours running; the last check found a problem"}</span>
                              <span className="muted"> · {next ? <>next: <Link to={`/jobs/${next.id}`}>#{next.id} {next.model_name}</Link></> : "nothing queued for this server"}</span></>}
                        </p>
                      )}
                      {!c.ok && (c.errors ?? []).map((e) => <p key={e} className="text-sm c-warning">{e}</p>)}
                      {s.last_check_at && <p className="text-xs faint">Updated {duration(s.last_check_at)} ago</p>}
                      {c.gpus.length > 0 && <GpuTiles server={s} now={now} />}
                    </>
                  ) : <p className="text-sm muted">
                    {s.role === "disabled" ? "Disabled — not checked." : `Waiting for the first automatic check (every ${every} min).`}
                  </p>}
                  <Row gap={4} className="mt-12" style={{ marginLeft: -10 }}>
                    <Button size="sm" to="/settings">Settings</Button>
                    {s.grafana_url && <Button size="sm" href={s.grafana_url} target="_blank" rel="noopener" endIcon={<ExternalIcon size={13} />}>Open Grafana</Button>}
                  </Row>
                  {s.grafana_url && <p className="text-xs muted mt-4">Grafana: <UrlLink href={s.grafana_url} /></p>}
                </CardBody></Card>
              );
            })}
            {off.length > 0 && (
              <p className="text-xs muted">{off.map((s) => `${s.name} (IP ${s.host})`).join(", ")}: disabled, not checked · <Link to="/settings">Settings</Link></p>
            )}
          </Stack>
        </Col>

        <Col xs={12} md={5}>
          <Card className="h100"><CardBody>
            <CardHeader title="Queue" icon={<ClockIcon size={19} />} iconTone="sky" sub="Jobs waiting for a GPU server" right={queued.length > 0 ? <Badge label={`${queued.length} waiting`} /> : undefined} />
            {queued.length === 0 ? <p className="text-sm muted">Nothing waiting.</p> : (
              <Table dense hover>
                <thead><tr><th>#</th><th>Model</th><th>Server</th><th>Starts</th></tr></thead>
                <tbody>{queued.map((j) => (
                  <tr key={j.id} onClick={() => navigate(`/jobs/${j.id}`)}>
                    <td className="muted num">{j.id}</td><td className="fw-500">{j.model_name}</td>
                    <td className="muted nowrap">{j.server_name ?? "—"}</td>
                    <td className="muted nowrap" title={`waiting ${duration(j.created_at)}`}>{when(j)}</td>
                  </tr>
                ))}</tbody>
              </Table>
            )}
            {report && (
              <Row gap={8} className="mt-12">
                <Button size="sm" variant="outline" href={`/api/reports/${report.id}/download?format=xlsx`} startIcon={<DownloadIcon size={14} />}>
                  Latest {report.type} report ({dateOnly(report.period_start)})
                </Button>
              </Row>
            )}
          </CardBody></Card>
        </Col>
        <Col xs={12} md={7}>
          <Card className="h100"><CardBody>
            <CardHeader title="Recent results" icon={<TrophyIcon size={19} />} iconTone="gold" sub="The latest finished evaluations" right={<Link to="/jobs" className="text-sm">All jobs</Link>} />
            {recent.length === 0 ? <p className="text-sm muted">No finished jobs yet.</p> : (
              <Table dense hover>
                <thead><tr><th>#</th><th>Model</th><th className="right" title="Best trial in the job's goal metric">Best result</th><th className="right">GSM8K</th><th className="right">Took</th><th>Verdict</th></tr></thead>
                <tbody>{recent.map((j) => (
                  <tr key={j.id} onClick={() => navigate(`/jobs/${j.id}`)}>
                    <td className="muted num">{j.id}</td><td className="fw-500">{j.model_name}</td><td className="right fw-600 nowrap"><BestResult job={j} /></td>
                    <td className="right num nowrap">{ppCheck(j.best?.accuracy_delta_pp, j.best?.accuracy_mode)}</td>
                    <td className="right muted nowrap">{j.started_at && j.finished_at ? secs((Date.parse(j.finished_at) - Date.parse(j.started_at)) / 1000) : "—"}</td>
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

================================================================================
FILE: frontend/src/pages/Explorer/ExplorerPage.tsx
================================================================================
import { Fragment, useLayoutEffect, useMemo, useRef, useState } from "react";
import { useNavigate } from "react-router-dom";
import { useQuery } from "@tanstack/react-query";
import { Alert, Button, Card, CardBody, Col, Grid, IconButton, Loading, Segmented, Select, Table, TextField, cx } from "../../ui";
import AgentSource from "../../components/common/AgentSource";
import { ArrowRightIcon, CheckIcon, CopyIcon, ExpandLessIcon, ExpandMoreIcon, ExploreIcon, SearchIcon, TrophyIcon } from "../../ui/icons";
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

function settingsText(config: Record<string, unknown>) {
  return Object.entries(config).map(([k, v]) => `${k}=${typeof v === "object" ? JSON.stringify(v) : v}`).join("\n");
}

const PARAMS = ["", "tp", "dp", "ep", "speculative_algorithm", "speculative_num_steps", "kv_cache_dtype", "weights",
  "mem_fraction_static", "cuda_graph_max_bs", "attention_backend", "enable_dp_attention"];

export default function ExplorerPage() {
  const [form, setForm] = useState({ model: "", param: "", value: "", source: "" });
  const [query, setQuery] = useState(form);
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
                options={["", "cookbook", "learned", "agent", "planner", "profile", "user", "reused"].map((s) => ({ value: s, label: s || "Any" }))} />
            </Col>
            <Col xs={12} md={2}><Button type="submit" variant="solid" fullWidth startIcon={<SearchIcon size={16} />}>Search</Button></Col>
          </Grid>
        </CardBody>
      </Card>
      {isLoading && <Loading />}
      {error && <Alert tone="error">{(error as Error).message}</Alert>}
      {data && <TrialTable rows={data} filtered={Object.values(query).some((v) => v.trim() !== "")} match={query.param} />}
      <p className="text-sm muted mt-12">
        Every trial of every job is kept. The Parameter Planner uses the same history to start new jobs from values that worked before.
      </p>
    </div>
  );
}

const LIMIT = 300;   // the API returns at most this many trials, newest first
const GOOD = new Set(["pass", "done"]);
type Sort = "newest" | "fastest";

/** Settings worth seeing first, in this order; anything else follows in the order the trial lists it. */
const PRIORITY = PARAMS.filter(Boolean);

/** A trial's settings, the searched-for parameter first, then the usual suspects (tp, dp, ep, ...). */
function orderedSettings(config: Record<string, unknown>, match: string) {
  const rank = (k: string) => (k === match ? -1 : PRIORITY.includes(k) ? PRIORITY.indexOf(k) : PRIORITY.length);
  return Object.entries(config).sort(([a], [b]) => rank(a) - rank(b));
}

const valueText = (v: unknown) => (v === true ? "on" : v === false ? "off" : v === null || v === undefined ? "—"
  : typeof v === "object" ? JSON.stringify(v) : String(v));

const GAP = 6, MORE_W = 44;   // px between chips; room kept for the "+N" button

/** One line of setting tags: as many as fit the column, then "+N" that opens the row to show the rest. */
function SettingLine({ config, match, open, onMore }: {
  config: Record<string, unknown>; match: string; open: boolean; onMore: () => void;
}) {
  const items = orderedSettings(config, match).filter(([, v]) => v !== null && v !== false && v !== undefined);
  const line = useRef<HTMLDivElement>(null);
  const box = useRef<HTMLDivElement>(null);
  const [fit, setFit] = useState(items.length);
  useLayoutEffect(() => {
    const el = line.current, clip = box.current;
    if (!el || !clip) return;
    // every chip stays in the DOM (the extra ones out of flow and invisible) so all widths can be measured
    const measure = () => {
      const widths = (Array.from(clip.children) as HTMLElement[]).map((k) => k.offsetWidth);
      const room = el.clientWidth;
      const total = widths.reduce((a, w) => a + w, 0) + GAP * Math.max(0, widths.length - 1);
      if (total <= room) { setFit(widths.length); return; }
      let used = 0, n = 0;
      for (const w of widths) { if (used + w > room - MORE_W - GAP) break; used += w + GAP; n++; }
      setFit(Math.max(1, n));
    };
    measure();
    const ro = new ResizeObserver(measure);
    ro.observe(el);
    return () => ro.disconnect();
  }, [items.length]);
  if (items.length === 0) return <span className="faint text-sm">defaults</span>;
  const hidden = items.length - Math.min(fit, items.length);
  return (
    <div ref={line} className="tx-line">
      <div ref={box} className="tx-clip">
        {items.map(([k, v], i) => (
          <span key={k} className={cx("rt-chip mono", k === match && "is-match", i >= fit && "is-out")}>
            {v === true ? k : <>{k} <b>{valueText(v)}</b></>}
          </span>
        ))}
      </div>
      {hidden > 0 && (
        <button type="button" className={cx("rt-chip more tx-more", open && "is-on")} title={open ? "Hide settings" : "Show all settings"}
          onClick={(e) => { e.stopPropagation(); onMore(); }}>+{hidden}</button>
      )}
    </div>
  );
}

function TrialTable({ rows, filtered, match }: { rows: ExplorerRow[]; filtered: boolean; match: string }) {
  const navigate = useNavigate();
  const [sort, setSort] = useState<Sort>("newest");
  const [open, setOpen] = useState<Set<number>>(() => new Set());
  const data = useMemo(() => (sort === "fastest"
    ? [...rows].sort((a, b) => (b.tps_per_gpu ?? -1) - (a.tps_per_gpu ?? -1) || b.trial_id - a.trial_id) : rows), [rows, sort]);
  // the fastest trial that passed, per job: marked "best"
  const bestOf = useMemo(() => {
    const m = new Map<number, ExplorerRow>();
    for (const r of rows) {
      if (!GOOD.has(r.status) || !((r.tps_per_gpu ?? 0) > 0)) continue;
      const b = m.get(r.job_id);
      if (!b || (r.tps_per_gpu ?? 0) > (b.tps_per_gpu ?? 0)) m.set(r.job_id, r);
    }
    return m;
  }, [rows]);
  const toggle = (id: number) => setOpen((s) => { const n = new Set(s); if (n.has(id)) n.delete(id); else n.add(id); return n; });
  const allOpen = data.length > 0 && data.every((r) => open.has(r.trial_id));
  const jobs = new Set(rows.map((r) => r.job_id)).size;
  return (
        <Card className="rt-card">
          <div className="rt-head">
            <span className="card-ico"><ExploreIcon size={18} /></span>
            <div className="grow minw0">
              <div className="rt-title">Trials</div>
              <div className="text-xs muted">
                {data.length} {data.length === 1 ? "trial" : "trials"} in {jobs} {jobs === 1 ? "job" : "jobs"}
                {data.length >= LIMIT ? ` · showing the latest ${LIMIT}, narrow the search to see older ones` : ""} · click a row to open the trial, the arrow for every setting
              </div>
            </div>
            {data.length > 0 && (
              <Button size="sm" variant="ghost" className="tx-all" startIcon={allOpen ? <ExpandLessIcon size={16} /> : <ExpandMoreIcon size={16} />}
                onClick={() => setOpen(allOpen ? new Set() : new Set(data.map((r) => r.trial_id)))}>
                {allOpen ? "Collapse all" : "Expand all"}
              </Button>
            )}
            <Segmented<Sort> size="sm" value={sort} onChange={setSort}
              items={[{ value: "newest", label: "Newest first" }, { value: "fastest", label: "Fastest first" }]} />
          </div>
          <Table hover className="rt tx">
            <colgroup>
              <col className="tx-c-trial" /><col className="tx-c-set" /><col className="tx-c-src" />
              <col className="tx-c-res" /><col className="tx-c-st" /><col className="tx-c-tog" />
            </colgroup>
            <thead><tr>
              <th>Trial</th><th className="tx-set">Key settings</th><th className="tx-src">Source</th>
              <th className="right">tok/s/GPU<span className="tx-th-sub">GSM8K vs base</span></th>
              <th className="tx-st">Status<span className="tx-th-sub">Finished</span></th><th aria-label="Details" />
            </tr></thead>
            <tbody>
              {data.map((r, i) => {
                const isOpen = open.has(r.trial_id);
                const best = bestOf.get(r.job_id)?.trial_id === r.trial_id;
                const alt = i % 2 === 1 ? "is-alt" : undefined;
                return (
                  <Fragment key={r.trial_id}>
                    <tr className={cx(alt, isOpen && "is-open")} onClick={() => navigate(`/trials/${r.trial_id}`)}
                      style={{ animationDelay: `${Math.min(i, 12) * 0.03}s` }}>
                      <td>
                        <div className="rt-fam">
                          <span className="rt-mono">{initials(r.model_name)}</span>
                          <div className="minw0">
                            <div className="rt-name truncate" title={r.model_name}>{r.model_name}</div>
                            <div className="rt-sub num truncate">Job #{r.job_id} · trial {r.trial_number} · {phaseLabel(r.phase)}</div>
                          </div>
                        </div>
                      </td>
                      <td className="tx-set" title={settingsText(r.config)}>
                        <SettingLine config={r.config} match={match} open={isOpen} onMore={() => toggle(r.trial_id)} />
                      </td>
                      <td className="tx-src">
                        <SourceChip source={r.source} />
                        {r.agent_source && <div className="rt-sub truncate mt-4" title={r.agent_source.title ?? r.agent_source.kind}>
                          {r.agent_source.kind}{r.agent_source.title ? `: ${r.agent_source.title}` : ""}</div>}
                      </td>
                      <td className="right">
                        <div className="tx-perf">
                          {best && <span className="tx-best" title={`Fastest passing trial in job #${r.job_id}`}><TrophyIcon size={14} /></span>}
                          <span className="rt-big num">{num(r.tps_per_gpu)}</span>
                        </div>
                        <div className={cx("tx-acc num", accTone(r.accuracy_delta_pp))}>{ppCheck(r.accuracy_delta_pp, r.accuracy_mode)}</div>
                      </td>
                      <td className="tx-st">
                        <StatusChip status={r.status} />
                        <div className="rt-sub num mt-4 nowrap">{dateTime(r.finished_at).replace(", ", " · ")}</div>
                      </td>
                      <td className="tx-tog">
                        <IconButton size="sm" label={isOpen ? "Hide details" : "Show details"} aria-expanded={isOpen}
                          className={cx("tx-chev", isOpen && "is-on")} onClick={(e) => { e.stopPropagation(); toggle(r.trial_id); }}>
                          <ExpandMoreIcon size={18} />
                        </IconButton>
                      </td>
                    </tr>
                    {isOpen && (
                      <tr className={cx("tx-detail", alt)}>
                        <td colSpan={6}><TrialDetails r={r} match={match} best={best} /></td>
                      </tr>
                    )}
                  </Fragment>
                );
              })}
              {data.length === 0 && <tr><td colSpan={6} className="tc muted" style={{ padding: 32 }}>
                {filtered ? "No trials match these filters." : "No trials yet. They appear here once a job has run."}</td></tr>}
            </tbody>
          </Table>
        </Card>
  );
}

/** green when accuracy held or improved, amber for a small drop, red for a large one */
const accTone = (v: number | null | undefined) => (v === null || v === undefined ? "" : v >= 0 ? "is-up" : v > -1 ? "is-dip" : "is-down");

/** The opened row: every setting as a key/value grid, then the source, the result and quick actions. */
function TrialDetails({ r, match, best }: { r: ExplorerRow; match: string; best: boolean }) {
  const [copied, setCopied] = useState(false);
  const items = orderedSettings(r.config, match);
  const copy = () => navigator.clipboard?.writeText(settingsText(r.config)).then(() => { setCopied(true); setTimeout(() => setCopied(false), 1400); });
  return (
    <div className="tx-panel">
      <section className="tx-sec">
        <div className="tx-sec-t">All settings <span className="faint">· {items.length}</span></div>
        {items.length === 0 ? <div className="text-sm muted">Server defaults, nothing changed.</div> : (
          <dl className="tx-kv">
            {items.map(([k, v]) => (
              <div key={k} className={cx("tx-kv-i", k === match && "is-match", (v === false || v === null) && "is-off")}>
                <dt>{k}</dt><dd>{valueText(v)}</dd>
              </div>
            ))}
          </dl>
        )}
        {r.agent_source && <>
          <div className="tx-sec-t mt-16">Where the idea came from</div>
          <div className="tx-agent"><AgentSource s={r.agent_source} maxWidth="none" /></div>
        </>}
      </section>
      <aside className="tx-side">
        <div className="tx-facts">
          <div><span>Source</span><SourceChip source={r.source} /></div>
          <div><span>Status</span><StatusChip status={r.status} /></div>
          <div><span>tok/s/GPU</span><b className="num">{num(r.tps_per_gpu)}{best && <em className="tx-best-l">best in job</em>}</b></div>
          <div><span>GSM8K vs base</span><b className={cx("num", accTone(r.accuracy_delta_pp))}>{ppCheck(r.accuracy_delta_pp, r.accuracy_mode)}</b></div>
          <div><span>Finished</span><b className="num">{dateTime(r.finished_at)}</b></div>
        </div>
        <div className="tx-actions">
          <Button size="sm" variant="solid" to={`/trials/${r.trial_id}`} endIcon={<ArrowRightIcon size={15} />}>Open trial</Button>
          <Button size="sm" variant="outline" to={`/jobs/${r.job_id}`}>Job #{r.job_id}</Button>
          {items.length > 0 && <IconButton size="sm" label={copied ? "Copied" : "Copy settings"} onClick={copy}>
            {copied ? <CheckIcon size={16} /> : <CopyIcon size={16} />}</IconButton>}
        </div>
      </aside>
    </div>
  );
}

================================================================================
FILE: frontend/src/pages/Jobs/AccuracySampling.tsx
================================================================================
// Overview: this job's GSM8K next to the same model's GSM8K at other sampling settings (earlier jobs), against
// the target, with the maker's sampling advice from the model card for reference. It answers "did the sampling
// settings cost accuracy?" — e.g. the card's chat settings (temperature 1.0, presence penalty 2.0) vs ours (0, 0).
import { Badge, Card, CardBody, Link, UrlLink, useUp } from "../../ui";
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
            {card?.url && <> Card: <UrlLink href={card.url} /></>}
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

================================================================================
FILE: frontend/src/pages/Jobs/AgentHighlights.tsx
================================================================================
// Agent tab, top of the newest run: what the agent's ideas did, in one glance — the headline with the speed gain
// and two bars, one card per command from the maker's model card, and where the ideas came from. The step-by-step
// log below stays exactly as it was.
import { Badge, UrlLink, cx, useUp, type Tone as BadgeTone } from "../../ui";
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
  const source = (c: AgentCandidate) => fromCard(c) ? <>from the <b>{card?.repo ?? "maker's"}</b> model card</> : c.source_url ? <>from {c.validation?.title || "a public page"} (<UrlLink href={c.source_url} />)</> : <>from {c.validation?.title || "a public page"}</>;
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

================================================================================
FILE: frontend/src/pages/Jobs/AgentTab.tsx
================================================================================
// Agent tab: a live, step-by-step feed of the recipe agent (search → read each page → check → speed test).
import { useEffect, useMemo, useState } from "react";
import { useQuery } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, CardBody, Collapse, Link, Loading, Row, Spacer, Spinner, Stack, Text, Tooltip, UrlLink, cx, type Tone as BadgeTone } from "../../ui";
import {
  CancelIcon, CheckCircleIcon, ChevronRightIcon, ExpandLessIcon, ExpandMoreIcon, FlagIcon, HistoryIcon, InfoIcon, PlayCircleIcon,
  RemoveCircleIcon, RobotIcon, SearchIcon, TrophyIcon, VerifiedIcon, WarningIcon,
} from "../../ui/icons";
import { get } from "../../api/client";
import type { AgentCandidate, AgentError, AgentRun, AgentStep, JobDetail, Trial } from "../../api/jobs";
import { copyText, dateTime, num, ppCheck } from "../../utils/format";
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

/** 1 → "1st", 2 → "2nd", 11 → "11th" */
export function ordinal(n: number): string {
  const s = n % 100 >= 11 && n % 100 <= 13 ? "th" : ({ 1: "st", 2: "nd", 3: "rd" } as Record<number, string>)[n % 10] ?? "th";
  return `${n}${s}`;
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
        void copyText(text).then((ok) => { if (ok) { setDone(true); setTimeout(() => setDone(false), 1200); } });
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
      {step.url && step.card_status !== "no_name" && <Text size="sm" tone="muted">Model card: <UrlLink href={step.url} onClick={(ev) => ev.stopPropagation()} /></Text>}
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
    status = <> · <Link to={`/trials/${trial.id}`} onClick={(e) => e.stopPropagation()}>trial {trial.number}</Link>: <Text as="span" size="sm" tone={tone === "ok" ? "success" : tone === "bad" ? "error" : "muted"}>{label}</Text></>;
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
        {v?.ok && v.rank && (
          <Tooltip title={`Ideas are tried in this order, the most likely to help the job's goal first: ${v.rank.why}`}>
            <Badge size="sm" variant="outline" label={`${ordinal(v.rank.place)} to try of ${v.rank.of}`} style={{ marginLeft: 6 }} />
          </Tooltip>
        )}
      </div>
      {v?.adapted && (
        <Text size="sm" tone="muted" style={{ marginBlock: 2 }}>
          Adapted from a {v.adapted.from_gpus}-GPU setup: <Mono>{flagText(v.adapted.removed)}</Mono> left out (this server
          allows fewer GPUs), the other settings run with this job's own GPU layout.
        </Text>
      )}
      {Object.entries(v?.hints ?? {}).map(([k, x]) => (
        <Text key={k} size="sm" tone="muted" style={{ marginBlock: 2 }}>
          <Mono>--{k.replace(/_/g, "-")} {x}</Mono> from this page is tried by the speed search's MoE engine step instead,
          with a GSM8K check, because it can change results.
        </Text>
      ))}
      {v?.quote && <div className="quote text-sm">“{v.quote}”</div>}
      {!v?.quote && v?.why && <Text size="sm" tone="muted" style={{ marginBlock: 2 }}>Why: {v.why}</Text>}
      <Text size="xs" tone="muted">{meta}</Text>
      {/^https?:\/\//.test(c.source_url ?? "") && (
        <Text size="xs" tone="muted">
          Source: <UrlLink href={c.source_url!} onClick={(e) => e.stopPropagation()} />
        </Text>
      )}
    </div>
  );
}

function CandidateList(props: { cands: AgentCandidate[]; trialById: Map<number, Trial>; keptIds: Set<number>; base: number | null; finished: boolean }) {
  const place = (c: AgentCandidate) => c.validation?.rank?.place ?? Number.MAX_SAFE_INTEGER;
  const sorted = [...props.cands].sort((a, b) => Number(!!b.validation?.ok) - Number(!!a.validation?.ok) || place(a) - place(b));
  return <div>{sorted.map((c) => <CandidateLine key={c.id} c={c} {...props} />)}</div>;
}

function PageDetail({ step, cands, ...rest }: {
  step: AgentStep; cands: AgentCandidate[]; trialById: Map<number, Trial>; keptIds: Set<number>; base: number | null; finished: boolean;
}) {
  const meta = [KIND_LONG[step.source ?? ""] ?? "GitHub issue",
    step.matched ? `found by "${step.matched}"${step.perf ? " with speed words" : ""}${step.match === "family" ? " (the model family's name)" : ""}` : null,
    step.updated ? `updated ${dateTime(step.updated)}` : null,
    step.seconds !== undefined ? `LLM took ${step.seconds < 1 ? "under 1" : num(step.seconds, 0)} s` : null,
    step.tokens ? `${num(step.tokens / 1000, 1)}k tokens` : null].filter(Boolean).join(" · ");
  return (
    <div>
      {step.status === "error" && step.error && <div className="mb-8"><ErrorDetail error={step.error} /></div>}
      {step.status === "reading" && <Text size="sm" tone="muted" className="mb-8">Waiting for the LLM…</Text>}
      {(step.files ?? []).length > 0 && (
        <Text size="sm" tone="muted" className="mb-8">
          Also read the launch commands in its changed files: {(step.files ?? []).map((f) => f.split("/").pop()).join(", ")}.
        </Text>
      )}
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
        {meta}{step.url && <> · <UrlLink href={step.url} onClick={(e) => e.stopPropagation()} /></>}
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

================================================================================
FILE: frontend/src/pages/Jobs/BatchUpload.tsx
================================================================================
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

================================================================================
FILE: frontend/src/pages/Jobs/JobDetailPage.tsx
================================================================================
import { useState } from "react";
import { Link as RouterLink, useParams } from "react-router-dom";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import {
  Alert, Badge, Button, Card, CardBody, CardHeader, Checkbox, Col, Grid, Link, LinkButton, Loading, Row, Segmented, Spacer,
  Stack, Table, Tabs, Tooltip as UiTooltip, UrlLink, cx,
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
  CATEGORICAL, ChartLegend, ChartTitle, NoData, TipBox, yScale, useAxis, useFirstAnimation, usersAxis,
} from "../../components/common/chartKit";
import AgentSource, { reasonWithoutUrl } from "../../components/common/AgentSource";
import { useMe } from "../../hooks/useAuth";
import { copyText, accPct, dateTime, goalText, GROUP_LABEL, ms, num, phaseLabel, ppCheck, workloadText } from "../../utils/format";
import { cardOf, useAgentRuns } from "../../components/agent/modelCard";
import AccuracySampling from "./AccuracySampling";
import { verifiedJobOf } from "../../components/common/JobStepper";

const TABS = [["overview", "Overview"], ["trials", "Trials"], ["compare", "Compare"], ["agent", "Agent candidates"],
  ["log", "Log"], ["report", "Validation report"]] as const;

export default function JobDetailPage() {
  const id = Number(useParams().id);
  const { data: me } = useMe();
  const canRun = me?.role === "admin" || me?.role === "submitter";     // the server refuses others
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
  // a 422 here means the address has no valid number (e.g. /jobs/abc): for the reader that is "not found"
  if (error || !job) return <Alert tone="error">{error && !(error instanceof ApiError && error.status === 422) ? (error as Error).message : "Job not found"}</Alert>;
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
              {/* labelled facts instead of one long run-on line */}
              <div className="job-facts">
                {([["Goal", goalText(job.goal)], ["Workload", workloadText(job.workload)], ["Base GSM8K", `${job.base_accuracy}%`],
                   ["Server", job.server_name ?? ""], ["Image", job.image ?? "default"], ["Model folder", job.model_path]] as const)
                  .filter(([, v]) => v).map(([k, v]) => (
                  <div key={k} className="minw0">
                    <div className="text-xs muted">{k}</div>
                    <div className={k === "Model folder" || k === "Image" ? "text-sm mono" : "text-sm"} style={{ overflowWrap: "anywhere" }}>{v}</div>
                  </div>
                ))}
              </div>
              <ProfileTag job={job} />
            </div>
            <Row gap={8} wrap>
              <StatusChip status={job.status} />
              {job.verdict && <VerdictChip verdict={job.verdict} />}
              {active && canRun && (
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
          {active && job.cancel_requested && (
            <Alert tone="info" className="mt-8">
              Cancel requested. The worker stops this job: the running trial is closed, the job's containers on the
              server are removed, and the status changes to Cancelled. Trials that already finished stay on this page.
            </Alert>
          )}
          <VerifyNotice job={job} />
          {job.stop_reason && !job.stop_reason.startsWith("Verify only") && (
            <Alert tone={job.status === "alerted" || job.status === "failed" ? "error" : "info"} className="mt-8">
              {job.failure_kind === "input" && <b>Input problem: fix the job and submit it again. </b>}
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
      {tab === "compare" && <Compare jobId={job.id} trials={benchTrials} selected={sel} users={job.goal?.concurrency || 64 /* as the backend: goal_concurrency */} onPick={() => setTab("trials")} />}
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
            <ChartTitle title={`Best-so-far curve · ${label} at ${job.goal?.concurrency ?? 64} users`}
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
                  <td style={{ minWidth: 260 }}>{reasonWithoutUrl(t.planner_reason, t.agent_source)}
                    <AgentSource s={t.agent_source} maxWidth="none" /></td>
                  <td><SourceChip source={t.source} /></td>
                  <td className="right nowrap num">{ppCheck(t.accuracy_delta_pp, t.accuracy_mode)}</td>
                  <td className="right num fw-600">{num(t.tps_per_gpu)}</td>
                  <td className="right nowrap num">{ms(t.ttft_p95_ms)}</td>
                  <td className="right nowrap num">{ms(t.tpot_p95_ms)}</td>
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

function Compare({ jobId, trials, selected, users, onPick }: { jobId: number; trials: Trial[]; selected: number[]; users: number | null; onPick: () => void }) {
  const { data } = useQuery({ queryKey: ["curves", jobId], queryFn: () => get<Curves>(`/jobs/${jobId}/curves`) });
  const chosen = (data?.trials ?? []).filter((c) => selected.includes(c.number));
  const concs = [1, 16, 64, 256];
  type CurveKey = "tps_per_gpu" | "ttft_p95_ms" | "tpot_p95_ms";
  const rows = (key: CurveKey) => concs.map((c) => ({
    users: c, ...Object.fromEntries(chosen.map((t) => [`#${t.number}`, t.points.find((p) => p.concurrency === c)?.[key] ?? null])),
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
  const at = users ? <span className="muted" style={{ fontWeight: 400 }}> at {users} users</span> : null;   // the job's goal user count
  // TPOT only when a chosen trial measured it (older runs did not)
  const curveCharts: (readonly [CurveKey, string, string])[] = [
    ["tps_per_gpu", "Throughput (tok/s per GPU)", "higher is better"],
    ["ttft_p95_ms", "Time to first token (TTFT, p95)", "ms, lower is better"],
    ...(chosen.some((t) => t.points.some((p) => p.tpot_p95_ms !== null))
      ? [["tpot_p95_ms", "Time per output token (TPOT, p95)", "ms, lower is better"] as const] : []),
  ];

  return (
    <div>
      <Alert tone="info" className="mb-16">
        Comparing {chosen.length} trial{chosen.length === 1 ? "" : "s"}. Tick trials in the <LinkButton onClick={onPick}>Trials</LinkButton> tab to change the selection.
        {cfgs.some((t) => retestOf(t) !== null) && " A re-test is the same config launched a second time, so its settings match the original."}
      </Alert>
      <Grid>
        {curveCharts.map(([k, title, sub]) => (
          <Col xs={12} md={(12 / curveCharts.length) as 4 | 6} key={k}>
            <Card className="h100"><CardBody>
              <ChartTitle title={title} sub={`${sub}, by number of users`} />
              <ChartLegend items={chosen.map((t, i) => ({ label: `#${t.number} ${what(t.number)}`, color: CATEGORICAL[i % CATEGORICAL.length] }))} />
              <ResponsiveContainer width="100%" height={240}>
                <LineChart data={rows(k)} margin={{ top: 8, right: 16, bottom: 0, left: 0 }}>
                  <CartesianGrid {...ax.grid} />
                  <XAxis {...usersAxis(ax.tick)} />
                  <YAxis tick={ax.tick} axisLine={false} tickLine={false} width={56}
                         {...yScale(Math.max(0, ...rows(k).flatMap(({ users: _u, ...v }) => Object.values(v).map(Number)
                           .filter(Number.isFinite))))} />
                  <Tooltip cursor={{ stroke: ax.c.grid }} content={({ active, payload, label }) => (active && payload?.length ? (
                    <TipBox title={`${label} users at once`} lines={payload.map((p) =>
                      `${p.dataKey} ${what(Number(String(p.dataKey).slice(1)))}: ${p.value === null || p.value === undefined ? "no data"
                        : k === "tps_per_gpu" ? `${num(p.value as number)} tok/s per GPU` : ms(p.value as number)}`)} />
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
                  <tr key={k}><td className="mono">{k}</td>{cfgs.map((t) => <td key={t.id} className="mono">{t.config[k] === undefined
                    ? <span className="muted" title="Not set in this trial, so the engine default applies">default</span> : String(t.config[k])}</td>)}</tr>
                ))}
                <tr><td className="fw-600">tok/s/GPU{at}</td>{cfgs.map((t) => <td key={t.id} className="fw-700 num">{num(t.tps_per_gpu)}</td>)}</tr>
                <tr><td>TTFT p95{at}</td>{cfgs.map((t) => <td key={t.id} className="num">{ms(t.ttft_p95_ms)}</td>)}</tr>
                {cfgs.some((t) => t.tpot_p95_ms !== null) && <tr><td>TPOT p95{at}</td>{cfgs.map((t) => <td key={t.id} className="num">{ms(t.tpot_p95_ms)}</td>)}</tr>}
                <tr><td>GSM8K</td>{cfgs.map((t) => <td key={t.id} className="num">{t.accuracy_delta_pp === null ? <span className="muted">not checked</span> : ppCheck(t.accuracy_delta_pp, t.accuracy_mode)}</td>)}</tr>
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
    `${t.started_at ? dateTime(t.started_at) : "not started"}  trial ${String(t.number).padStart(2)}  [${t.phase}${t.search_group ? `/${t.search_group}` : ""}]  ${t.status.toUpperCase().padEnd(7)}  ${t.planner_reason ?? ""}${t.tps_per_gpu ? `  → ${num(t.tps_per_gpu)} tok/s/GPU` : ""}${t.accuracy_delta_pp !== null ? `  ${t.phase === "stability" ? "final full GSM8K" : "GSM8K"} ${ppCheck(t.accuracy_delta_pp, t.accuracy_mode)}` : ""}${t.status === "fail" && t.failure_reason ? `\n${" ".repeat(20)}why: ${t.failure_reason}` : ""}`);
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

/** Report cards go two to a row; the serving recipe is full width, and so is any card that would sit alone at half width
 *  (just before the full-width one, or last). */
function sectionLayout(items: [string, string][]): [string, string, 6 | 12][] {
  const full = (k: string) => k === "serving_recipe";
  const out: [string, string, 6 | 12][] = [];
  let open = false;                      // a half-width card is waiting for a partner on its row
  items.forEach(([k, title], i) => {
    if (full(k)) { out.push([k, title, 12]); open = false; return; }
    const next = items[i + 1];
    const alone = !open && (!next || full(next[0]));
    out.push([k, title, alone ? 12 : 6]);
    open = alone ? false : !open;
  });
  return out;
}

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

/** The model card's full address next to the profile, when the recipe agent found the maker's page for this model. */
function ModelCardLink({ jobId }: { jobId: number }) {
  const card = cardOf(useAgentRuns(jobId).data);
  if (!card?.url || !["read", "gated"].includes(card.card_status ?? "")) return null;
  return (
    <UiTooltip title={card.card_status === "gated" ? "The maker's page on Hugging Face (needs a login to read)" : "The maker's page on Hugging Face, read by the recipe agent"}>
      <span className="text-sm muted">Model card: <UrlLink href={card.url} /></span>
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
        {sectionLayout(Object.entries(SECTION_TITLES).filter(([k]) => k in data.sections)).map(([k, title, md]) => (
          <Col xs={12} md={md} key={k}>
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
      void copyText(text).then((ok) => { if (ok) { setCopied(true); setTimeout(() => setCopied(false), 1500); } });
    }}>{copied ? "Copied" : "Copy"}</Button>
  );
}

================================================================================
FILE: frontend/src/pages/Jobs/JobsPage.tsx
================================================================================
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
import { dateTime, duration, goalText, msNum, num } from "../../utils/format";

/** "#80" = job 80 only; other text matches the job id, model name, model folder, server or status, case-insensitive. */
const matches = (j: Job, q: string) => {
  const t = q.trim().toLowerCase();
  if (!t) return true;
  if (/^#\d+$/.test(t)) return String(j.id) === t.slice(1);
  return [String(j.id), j.model_name, j.model_path, j.server_name ?? "", j.status].some((v) => (v ?? "").toLowerCase().includes(t));
};

/** The best trial in the job's own goal metric: [value, unit, tok/s line when the goal is a latency]. */
function bestInGoal(j: Job): [string, string, string | null] {
  const b = j.best;
  const metric = j.goal?.metric ?? "tps_per_gpu";
  if (!b) return ["—", metric === "ttft" ? "best TTFT p95" : metric === "tpot" ? "best TPOT p95" : "best tok/s/GPU", null];
  if (metric === "ttft" || metric === "tpot") {
    const v = metric === "ttft" ? b.ttft_p95_ms : b.tpot_p95_ms;
    return [v === null || v === undefined ? "—" : msNum(v), `ms ${metric === "ttft" ? "TTFT" : "TPOT"} p95`,
      b.tps_per_gpu !== null ? `${num(b.tps_per_gpu)} tok/s/GPU` : null];
  }
  return [num(b.tps_per_gpu), "best tok/s/GPU", null];
}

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
    if (!data || !q.trim()) return data;
    return data.filter((j) => matches(j, q));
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
            <input className="input input-sm" placeholder="Search #id, model, folder, server" value={q}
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
              const [bestV, bestL, bestSub] = bestInGoal(j);
              const running = j.status === "running" || j.status === "preparing";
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
                        title="What was submitted is wrong (e.g. the model folder). Fix the job and submit it again" />}
                    </div>
                    <div className="jl-path" title={j.model_path}>{j.model_path}</div>
                    <div className="jl-meta">
                      <span><GaugeIcon size={14} />Goal <b>{goalText(j.goal)}</b></span>
                      <span><ServerIcon size={14} />{j.server_name ?? "—"}</span>
                      <span><ClockIcon size={14} />{dateTime(j.created_at)}</span>
                      {j.started_at && <span title={j.finished_at ? "ran for" : "running for"}><HistoryIcon size={14} />{j.finished_at ? "ran for" : "running for"} {duration(j.started_at, j.finished_at)}</span>}
                      {j.phase && <span className="jl-phase" title={j.stop_reason ? `${j.phase}: ${j.stop_reason}` : j.phase}>{j.phase}</span>}
                    </div>
                  </div>
                  <div className="jl-side">
                    <div className={cx("jl-best", j.best && j.verdict !== "hold" && "has", j.verdict === "hold" && "is-hold")}
                      title={j.verdict === "hold" ? "The job ended on Hold: its best config did not pass the checks"
                        : j.best ? `Trial #${j.best.trial_number}${running ? ", best so far" : ""}${bestSub ? ` · ${bestSub}` : ""}` : undefined}>
                      <b>{j.verdict === "hold" ? "none passed" : bestV}</b>
                      <small>{bestL}</small>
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

================================================================================
FILE: frontend/src/pages/Jobs/SubmitJobPage.tsx
================================================================================
import { useEffect, useRef, useState, type ReactNode } from "react";
import { useNavigate, useSearchParams } from "react-router-dom";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { Alert, Button, Card, CardBody, CardHeader, Col, Grid, Row, Select, Tabs, TextArea, TextField } from "../../ui";
import {
  ArticleIcon, CheckCircleIcon, CheckIcon, ClockIcon, CopyIcon, DocumentIcon, EditIcon, FlagIcon, GaugeIcon, InsightsIcon, RocketIcon, SearchIcon, UploadIcon,
  VerifiedIcon,
} from "../../ui/icons";
import BatchUpload from "./BatchUpload";
import { StepInfo, stepInfo } from "../../components/common/JobStepper";
import { get, post } from "../../api/client";
import type { Job } from "../../api/jobs";
import type { Server, SettingsSection } from "../../api/types";
import { copyText, serverLabel } from "../../utils/format";
import { gpuTypes } from "../../components/common/GpuTiles";
import { useMe } from "../../hooks/useAuth";

interface Form {
  model_name: string; model_path: string; base_accuracy: string; docker_command: string; image: string;
  thinking: string; max_tokens: string; temperature: string; presence_penalty: string; top_k: string;
  metric: string; concurrency: string; ttft_p95_ms: string; tpot_p95_ms: string; workload: string;
  isl: string; osl: string;
  fp8: string; bf16: string; nvfp4: string; draft: string; hf_model_id: string; pin: string; exclude: string;
  history_mode: string; priority: string;
}

const EMPTY: Form = {
  model_name: "", model_path: "", base_accuracy: "", docker_command: "", image: "",
  thinking: "recipe", max_tokens: "", temperature: "", presence_penalty: "", top_k: "",
  metric: "tps_per_gpu", concurrency: "64", ttft_p95_ms: "", tpot_p95_ms: "", workload: "random-8k-1k",
  isl: "", osl: "",
  fp8: "", bf16: "", nvfp4: "", draft: "", hf_model_id: "", pin: "", exclude: "", history_mode: "", priority: "0",
};

type Errors = Partial<Record<keyof Form, string>>;
const isAbs = (p: string) => p.startsWith("/") && !p.split("/").includes("..");

function validate(f: Form): Errors {
  const e: Errors = {};
  if (!f.model_name.trim()) e.model_name = "Enter a job name";
  if (!f.model_path.trim()) e.model_path = "Enter the model folder on the GPU server";
  else if (!isAbs(f.model_path.trim())) e.model_path = "Use an absolute path, e.g. /data/models/my-model";
  const acc = Number(f.base_accuracy);
  if (!f.base_accuracy.trim()) e.base_accuracy = "Enter the GSM8K base accuracy";
  else if (Number.isNaN(acc) || acc <= 0 || acc > 100) e.base_accuracy = "A number between 0 and 100";
  for (const k of ["fp8", "bf16", "nvfp4", "draft"] as const) {
    if (f[k].trim() && !isAbs(f[k].trim())) e[k] = "Use an absolute path";
  }
  for (const k of ["max_tokens", "temperature", "concurrency", "ttft_p95_ms", "tpot_p95_ms"] as const) {
    if (f[k].trim() && (Number.isNaN(Number(f[k])) || Number(f[k]) < 0)) e[k] = "Enter a positive number";
  }
  if (f.workload === "custom") {
    for (const [k, max] of [["isl", 262144], ["osl", 65536]] as const) {
      const n = Number(f[k]);
      if (!f[k].trim() || !Number.isInteger(n) || n < 1 || n > max) e[k] = `A whole number from 1 to ${max.toLocaleString()}`;
    }
  }
  // same limits as the server checks
  const pres = Number(f.presence_penalty);
  if (f.presence_penalty.trim() && (Number.isNaN(pres) || pres < -2 || pres > 2)) e.presence_penalty = "Between -2 and 2";
  const topK = Number(f.top_k);
  if (f.top_k.trim() && (!Number.isInteger(topK) || topK === 0 || topK < -1 || topK > 1000)) e.top_k = "-1 (off) or 1 to 1000";
  return e;
}

const opt = (v: string) => (v.trim() ? v.trim() : null);
const optNum = (v: string) => (v.trim() ? Number(v) : null);

/** The job as one entry of a jobs YAML file (Upload YAML tab), leaving out what is empty or default. */
export function specYaml(f: Form): string {
  const val = (v: string | number) => {
    if (typeof v === "number") return String(v);
    const plain = /^[A-Za-z0-9_./-]+$/.test(v) && !/^(on|off|yes|no|true|false|null|~|-?\d[\d.]*)$/i.test(v);
    return plain ? v : JSON.stringify(v);
  };
  const lines: string[] = [];
  const add = (indent: number, k: string, v: string | number | null | undefined) => {
    if (v === null || v === undefined || v === "") return;
    lines.push(`${"  ".repeat(indent)}${k}: ${val(v)}`);
  };
  const group = (name: string, entries: [string, string | number | null][]) => {
    const kept = entries.filter(([, v]) => v !== null && v !== "");
    if (!kept.length) return;
    lines.push(`    ${name}:`);
    kept.forEach(([k, v]) => add(3, k, v));
  };
  lines.push("jobs:");
  lines.push(`  - model_name: ${val(f.model_name.trim() || "<model name>")}`);
  add(2, "model_path", f.model_path.trim() || "<model folder>");
  add(2, "base_accuracy", f.base_accuracy.trim() ? Number(f.base_accuracy) : "<GSM8K %>");
  add(2, "image", opt(f.image));
  add(2, "docker_command", opt(f.docker_command));
  add(2, "hf_model_id", opt(f.hf_model_id));
  add(2, "workload", f.workload === "custom" ? `custom-${f.isl || "<in>"}-${f.osl || "<out>"}` : f.workload);
  group("goal", [["metric", f.metric], ["concurrency", Number(f.concurrency || 64)],
                 ["ttft_p95_ms", optNum(f.ttft_p95_ms)], ["tpot_p95_ms", optNum(f.tpot_p95_ms)]]);
  group("eval", [["thinking", f.thinking === "recipe" ? null : f.thinking], ["max_tokens", optNum(f.max_tokens)],
                 ["temperature", optNum(f.temperature)], ["presence_penalty", optNum(f.presence_penalty)], ["top_k", optNum(f.top_k)]]);
  group("extra_paths", [["fp8", opt(f.fp8)], ["bf16", opt(f.bf16)], ["nvfp4", opt(f.nvfp4)], ["draft", opt(f.draft)]]);
  group("pins", [["pin", opt(f.pin)], ["exclude", opt(f.exclude)]]);
  add(2, "history_mode", opt(f.history_mode));
  add(2, "priority", Number(f.priority || 0) || null);
  return lines.join("\n");
}

type NextStep = { n: number; icon: ReactNode; title: string; desc: string; info: string; final?: boolean };

/** "What happens next" on Submit job: the job's steps in three stages, each with its info tooltip. */
function nextStages(server: string, stabilityMin: number): { label: string; steps: NextStep[] }[] {
  return [
    { label: "Prepare", steps: [
      { n: 1, icon: <SearchIcon size={16} />, title: "Checks", info: stepInfo(0),
        desc: `Path, files and image on ${server}; the recipe agent searches GitHub and LMSYS` },
      { n: 2, icon: <ClockIcon size={16} />, title: "Waiting", desc: "Waits until the server is free",
        info: "One job runs on a GPU server at a time. This job starts as soon as the server is free; until then it shows as queued." },
    ] },
    { label: "Search", steps: [
      { n: 3, icon: <FlagIcon size={16} />, title: "Baseline", desc: "The safest config sets the reference", info: stepInfo(1) },
      { n: 4, icon: <CheckCircleIcon size={16} />, title: "Phase A · accuracy", desc: "GSM8K accuracy loop", info: stepInfo(2) },
      { n: 5, icon: <GaugeIcon size={16} />, title: "Phase B · performance", desc: "Performance search, stops on plateau", info: stepInfo(3) },
    ] },
    { label: "Confirm and deliver", steps: [
      { n: 6, icon: <VerifiedIcon size={16} />, title: "Re-test and stability",
        desc: `Top 2 re-tested · full GSM8K · ${stabilityMin}-min stability test`,
        info: `${stepInfo(4)} ${stepInfo(5, stabilityMin)}` },
      { n: 7, icon: <ArticleIcon size={16} />, title: "Report", final: true,
        desc: "Validation report and the proposed deployment command", info: stepInfo(6) },
    ] },
  ];
}

export default function SubmitJobPage() {
  const { data: me } = useMe();
  const [f, setF] = useState<Form>(EMPTY);
  const [copied, setCopied] = useState(false);
  const [errors, setErrors] = useState<Errors>({});
  const navigate = useNavigate();
  const [params, setParams] = useSearchParams();
  const mode = params.get("mode") === "yaml" ? "yaml" : "form";
  const qc = useQueryClient();
  const { data: servers } = useQuery({ queryKey: ["servers"], queryFn: () => get<Server[]>("/settings/servers") });
  const { data: perf } = useQuery({ queryKey: ["settings", "performance"], queryFn: () => get<SettingsSection>("/settings/performance") });
  const stabilityMin = Number(perf?.stability_minutes ?? 30);
  // Goal fields start from Settings → Performance defaults, once they load, unless the user already changed them
  const touched = useRef(new Set<keyof Form>());
  useEffect(() => {
    if (!perf) return;
    const d: Partial<Form> = {};
    if (["tps_per_gpu", "ttft", "tpot"].includes(String(perf.default_goal))) d.metric = String(perf.default_goal);
    const c = Number(perf.default_concurrency);
    if (Number.isInteger(c) && c >= 1 && c <= 4096) d.concurrency = String(c);
    if (["random-8k-1k", "chat-1k-1k", "reasoning-1k-8k"].includes(String(perf.default_workload))) d.workload = String(perf.default_workload);
    setF((s) => ({ ...s, ...Object.fromEntries(Object.entries(d).filter(([k]) => !touched.current.has(k as keyof Form))) }));
  }, [perf]);
  // the user counts every job measures (Settings → Performance → Benchmark concurrencies), plus the chosen target
  // (the worker measures a target that is not in the list as well)
  const measured = (Array.isArray(perf?.concurrencies) ? (perf!.concurrencies as unknown[]) : [1, 16, 64, 256])
    .map(Number).filter((c) => Number.isInteger(c) && c >= 1).map(String);
  const concurrencies = Array.from(new Set([...measured, f.concurrency])).sort((a, b) => Number(a) - Number(b));
  const target = servers?.find((s) => s.enabled && s.role === "test");
  const gpus = target?.last_check?.gpus?.length ? gpuTypes(target.last_check.gpus, target.last_check.gpu_memory_gb) : "";
  const images = (target?.last_check?.images ?? []).filter((i) => i.sglang).map((i) => i.tag);

  const set = (k: keyof Form) => (e: { target: { value: string } }) => {
    touched.current.add(k);
    setF((s) => ({ ...s, [k]: e.target.value }));
    if (errors[k]) setErrors((x) => ({ ...x, [k]: undefined }));
  };
  type Extra = { hint?: string; placeholder?: string; inputMode?: "decimal" | "numeric"; multiline?: boolean };
  const field = (k: keyof Form, label: string, { hint, multiline, ...extra }: Extra = {}) => multiline
    ? <TextArea label={label} value={f[k]} onChange={set(k)} error={!!errors[k]} helperText={errors[k] ?? hint} rows={3}
        inputStyle={{ fontFamily: "var(--mono)", fontSize: 13 }} {...extra} />
    : <TextField label={label} value={f[k]} onChange={set(k)} error={!!errors[k]} helperText={errors[k] ?? hint} {...extra} />;
  const select = (k: keyof Form, label: string, options: { value: string; label: string }[], hint?: string) => (
    <Select label={label} value={f[k]} onChange={set(k)} helperText={hint} options={options} />
  );

  const submit = useMutation({
    mutationFn: () => post<Job>("/jobs", {
      model_name: f.model_name.trim(), model_path: f.model_path.trim(), base_accuracy: Number(f.base_accuracy),
      docker_command: opt(f.docker_command), image: opt(f.image),
      eval_settings: {
        thinking: f.thinking, max_tokens: optNum(f.max_tokens), temperature: optNum(f.temperature),
        presence_penalty: optNum(f.presence_penalty), top_k: optNum(f.top_k),
      },
      goal: { metric: f.metric, concurrency: Number(f.concurrency || 64), ttft_p95_ms: optNum(f.ttft_p95_ms),
        tpot_p95_ms: optNum(f.tpot_p95_ms) },
      workload: f.workload === "custom" ? `custom-${Number(f.isl)}-${Number(f.osl)}` : f.workload,
      extra_paths: { fp8: opt(f.fp8), bf16: opt(f.bf16), nvfp4: opt(f.nvfp4), draft: opt(f.draft) },
      hf_model_id: opt(f.hf_model_id), pins: { pin: opt(f.pin), exclude: opt(f.exclude) },
      history_mode: f.history_mode || null, priority: Number(f.priority || 0),
    }),
    onSuccess: (job) => { qc.invalidateQueries({ queryKey: ["jobs"] }); navigate(`/jobs/${job.id}`); },
  });

  const onSubmit = () => {
    const e = validate(f);
    setErrors(e);
    if (Object.keys(e).length === 0) submit.mutate();
  };

  if (me && me.role !== "admin" && me.role !== "submitter")
    return <Alert tone="info">Your account is view-only, so it cannot submit jobs. Ask an admin for submit access.</Alert>;

  const yaml = specYaml(f);
  const section = (n: number, t: string, note?: string) => (
    <div className="row" style={{ gap: 10, margin: "28px 0 14px", alignItems: "baseline" }}>
      <span className="overline" style={{ color: "var(--primary)" }}>{String(n).padStart(2, "0")}</span>
      <span className="subtitle">{t}</span>
      {note && <span className="text-xs muted">{note}</span>}
    </div>
  );
  const G = 16;

  return (
    <Grid>
      <Col xs={12} lg={8}>
        <Card>
          <CardBody>
            <Tabs value={mode} onChange={(v) => setParams(v === "yaml" ? { mode: "yaml" } : {}, { replace: true })}
              items={[
                { value: "form", label: "Single job", icon: <EditIcon size={16} /> },
                { value: "yaml", label: "Upload YAML", icon: <UploadIcon size={16} /> },
              ]} />
            {mode === "yaml" ? <BatchUpload /> : (<>
            {section(1, "Model")}
            <Grid gap={G}>
              <Col xs={12} sm={6}>{field("model_name", "Job name *")}</Col>
              <Col xs={12} sm={6}>{field("base_accuracy", "Base accuracy — GSM8K % *", { inputMode: "decimal" })}</Col>
              <Col xs={12}>{field("model_path", `Model path on ${target ? serverLabel(target) : "the GPU server"} *`, { hint: "Folder with config.json, tokenizer and safetensors weights", placeholder: "/data/models/my-model" })}</Col>
            </Grid>

            {section(2, "Launch command", "optional")}
            <Grid gap={G}>
              <Col xs={12}>{field("docker_command", "Docker command", { multiline: true, placeholder: "docker run … sglang serve …   (empty = SGLang cookbook recipe for this model)", hint: "Used as written (docker options, env, mounts, SGLang settings). Only GPUs, port, container name, restart and metrics are set by the system." })}</Col>
              <Col xs={12}>
                {select("image", "SGLang image", [
                  { value: "", label: f.docker_command.trim() ? "From your Docker command" : `Default — ${target?.default_image ?? "server default"}` },
                  ...images.filter((i) => i !== target?.default_image).map((i) => ({ value: i, label: i })),
                ])}
              </Col>
            </Grid>

            {section(3, "Evaluation settings", "optional — empty = the model profile's values, else the defaults")}
            <Grid gap={G}>
              <Col xs={12} sm={4}>
                {select("thinking", "Thinking", [{ value: "recipe", label: "Model default" }, { value: "on", label: "On" }, { value: "off", label: "Off" }])}
              </Col>
              <Col xs={12} sm={4}>{field("max_tokens", "Max tokens", { placeholder: "from profile" })}</Col>
              <Col xs={12} sm={4}>{field("temperature", "Temperature", { placeholder: "from profile" })}</Col>
              <Col xs={12} sm={4}>{field("presence_penalty", "Presence penalty", { placeholder: "from profile", hint: "-2 to 2; discourages repeating. High values can lower GSM8K (it penalises numbers too)", inputMode: "decimal" })}</Col>
              <Col xs={12} sm={4}>{field("top_k", "Top-k", { placeholder: "from profile", hint: "-1 = off", inputMode: "numeric" })}</Col>
            </Grid>

            {section(4, "Goal")}
            <Grid gap={G}>
              <Col xs={12} sm={4}>
                {select("metric", "Optimize for", [
                  { value: "tps_per_gpu", label: "Highest throughput (tok/s per GPU)" }, { value: "ttft", label: "Lowest TTFT p95" }, { value: "tpot", label: "Lowest TPOT p95" },
                ], f.metric === "tps_per_gpu" ? "Highest throughput per GPU" : "Lowest latency at the target concurrency")}
              </Col>
              <Col xs={12} sm={4}>
                {select("concurrency", "Target concurrency", concurrencies.map((c) => ({ value: c, label: `${c} users` })),
                  `Users at the same time; all ${measured.length} counts are measured`)}
              </Col>
              <Col xs={12} sm={4}>
                {select("workload", "Workload", [
                  { value: "random-8k-1k", label: "8k in / 1k out (cookbook)" }, { value: "chat-1k-1k", label: "Chat 1k / 1k" },
                  { value: "reasoning-1k-8k", label: "Reasoning 1k / 8k" }, { value: "custom", label: "Custom (your traffic)" },
                ], "Input → output tokens per request")}
              </Col>
              {f.workload === "custom" && (<>
                <Col xs={12} sm={6}>{field("isl", "Input length (ISL, tokens) *", { placeholder: "2000", hint: "Typical prompt of your traffic", inputMode: "numeric" })}</Col>
                <Col xs={12} sm={6}>{field("osl", "Output length (OSL, tokens) *", { placeholder: "300", hint: "Typical answer", inputMode: "numeric" })}</Col>
              </>)}
              <Col xs={12} sm={6}>{field("ttft_p95_ms", "Limit: TTFT p95 (ms, optional)", { placeholder: "none", hint: "Setups within your limits win; the report says how many users fit", inputMode: "numeric" })}</Col>
              <Col xs={12} sm={6}>{field("tpot_p95_ms", "Limit: TPOT p95 (ms, optional)")}</Col>
            </Grid>

            {section(5, "Extra files", "optional")}
            <Grid gap={G}>
              <Col xs={12} sm={4}>{field("fp8", "FP8 checkpoint path")}</Col>
              <Col xs={12} sm={4}>{field("bf16", "BF16 checkpoint path")}</Col>
              <Col xs={12} sm={4}>{field("nvfp4", "NVFP4 checkpoint path")}</Col>
              <Col xs={12} sm={6}>{field("draft", "Draft model path (speculative decoding)", { placeholder: "/data/models/my-model-eagle3", hint: "Mounted into the container and tried as the speculative draft" })}</Col>
              <Col xs={12} sm={6}>{field("hf_model_id", "Hugging Face model ID", { hint: "To download missing tokenizer files" })}</Col>
            </Grid>

            {section(6, "Advanced")}
            <Grid gap={G}>
              <Col xs={12} sm={6}>{field("pin", "Always use (pin)", { placeholder: "e.g. --tp 8" })}</Col>
              <Col xs={12} sm={6}>{field("exclude", "Never use (exclude)", { placeholder: "e.g. --kv-cache-dtype nvfp4" })}</Col>
              <Col xs={12} sm={6}>
                {select("history_mode", "If this model was tested before", [
                  { value: "", label: "Automatic" }, { value: "verify", label: "Verify only" },
                  { value: "reuse", label: "Search again, reuse history" }, { value: "fresh", label: "Fresh search" },
                ], "Default: verify only when model and setup are unchanged")}
              </Col>
              <Col xs={12} sm={6}>
                {select("priority", "Priority", [0, 1, 2, 3, 5, 10].map((p) => ({ value: String(p), label: p === 0 ? "Normal (0)" : String(p) })),
                  "Higher runs first among waiting jobs")}
              </Col>
            </Grid>

            <div className="divider" style={{ margin: "28px 0 20px" }} />
            {Object.keys(errors).length > 0 && <Alert tone="error" className="mb-16">Please fix the highlighted fields.</Alert>}
            {submit.isError && <Alert tone="error" className="mb-16">{(submit.error as Error).message}</Alert>}
            <Row gap={8} justify="flex-end">
              <Button onClick={() => navigate("/jobs")}>Cancel</Button>
              <Button variant="solid" onClick={onSubmit} disabled={submit.isPending}>{submit.isPending ? "Submitting…" : "Submit job"}</Button>
            </Row>
            </>)}
          </CardBody>
        </Card>
      </Col>
      <Col xs={12} lg={4}>
        <div style={{ position: "sticky", top: 84 }}>
        <Card>
          <CardBody>
            <CardHeader icon={<RocketIcon size={18} />} title="What happens next"
              sub={target ? `Runs on ${serverLabel(target)}` : "Seven steps, fully automatic"} />
            {gpus && <p className="text-xs muted" style={{ marginTop: -6, marginBottom: 10 }}>{gpus} · GPUs {target?.allowed_gpus ?? "all"}</p>}
            <div className="nx">
              {nextStages(target ? serverLabel(target) : "the GPU server", stabilityMin).map((stage) => (
                <div className="nx-stage" key={stage.label}>
                  <div className="nx-stage-label">{stage.label}</div>
                  <ol className="nx-list">
                    {stage.steps.map((s) => (
                      <li key={s.n} className={s.final ? "nx-step is-final" : "nx-step"}>
                        <span className="nx-ico" aria-hidden>{s.icon}</span>
                        <div className="nx-body">
                          <div className="nx-title">
                            <span className="nx-num">{String(s.n).padStart(2, "0")}</span>
                            {s.title}
                            <StepInfo label={s.title} text={s.info} />
                          </div>
                          <div className="nx-desc">{s.desc}</div>
                        </div>
                      </li>
                    ))}
                  </ol>
                </div>
              ))}
            </div>
            <div className="nx-foot">
              <InsightsIcon size={15} />
              <span>Follow each step live on the job page.</span>
            </div>
            {!target && servers && <Alert tone="warning" className="mt-16">No GPU server with role “test”. Add one in Settings.</Alert>}
          </CardBody>
        </Card>
        {mode === "form" && (
          <Card className="mt-16">
            <CardBody>
              <CardHeader icon={<DocumentIcon size={18} />} title="Job spec" sub="Live YAML of this form"
                right={<Button size="sm" variant="outline" startIcon={copied ? <CheckIcon size={14} /> : <CopyIcon size={14} />}
                  onClick={() => void copyText(yaml).then((ok) => { if (ok) { setCopied(true); setTimeout(() => setCopied(false), 1500); } })}>
                  {copied ? "Copied" : "Copy YAML"}</Button>} />
              <pre className="codebox" style={{ margin: 0, maxHeight: 320 }}>{yaml}</pre>
              <p className="text-xs muted mt-8">
                The same format as Upload YAML: paste several of these under one <code className="mono">jobs:</code> list to submit a batch.
              </p>
            </CardBody>
          </Card>
        )}
        </div>
      </Col>
    </Grid>
  );
}

================================================================================
FILE: frontend/src/pages/Login/LoginPage.tsx
================================================================================
import { useState, type FormEvent } from "react";
import { Navigate, useNavigate, useSearchParams } from "react-router-dom";
import { Alert, Button, TextField } from "../../ui";
import Logo, { APP_NAME } from "../../components/layout/Logo";
import ThemeToggle from "../../components/layout/ThemeToggle";
import { useLogin, useMe } from "../../hooks/useAuth";

export default function LoginPage() {
  const { data: me } = useMe();
  const login = useLogin();
  const navigate = useNavigate();
  // back to the page the user was on when the session ended; only a path inside this app
  const [params] = useSearchParams();
  const asked = params.get("next") ?? "";
  const next = asked.startsWith("/") && !asked.startsWith("//") && !asked.startsWith("/login") ? asked : "/";
  const [username, setUsername] = useState("");
  const [password, setPassword] = useState("");
  const [touched, setTouched] = useState(false);

  if (me) return <Navigate to={next} replace />;

  const missing = touched && (!username.trim() || !password);
  const submit = (e: FormEvent) => {
    e.preventDefault();
    setTouched(true);
    if (!username.trim() || !password) return;
    login.mutate({ username: username.trim(), password }, { onSuccess: () => navigate(next, { replace: true }) });
  };

  return (
    <main className="login">
      <ThemeToggle className="login-theme" />
      <div className="login-inner">
        <div className="login-logo"><Logo size={40} /></div>
        <form className="login-card" onSubmit={submit} noValidate>
          <header className="login-head">
            <h1>Sign in</h1>
            <p>Welcome back to {APP_NAME}.</p>
          </header>
          <div className="login-fields">
            <TextField label="Username" autoComplete="username" autoFocus value={username}
              onChange={(e) => setUsername(e.target.value)}
              error={touched && !username.trim()} helperText={touched && !username.trim() ? "Enter your username" : undefined} />
            <TextField label="Password" type="password" autoComplete="current-password" value={password}
              onChange={(e) => setPassword(e.target.value)}
              error={touched && !password} helperText={touched && !password ? "Enter your password" : undefined} />
            {login.isError && !missing && <Alert tone="error">{(login.error as Error).message}</Alert>}
            <Button type="submit" variant="solid" fullWidth size="lg" disabled={login.isPending}>
              {login.isPending ? "Signing in…" : "Sign in"}
            </Button>
          </div>
        </form>
        <p className="login-foot">Deploy · evaluate · tune LLM serving</p>
      </div>
    </main>
  );
}

================================================================================
FILE: frontend/src/pages/Metrics/MetricsPage.tsx
================================================================================
import { useQuery } from "@tanstack/react-query";
import { Alert, Badge, Card, CardBody, Col, Grid, Link, Loading, Table, Tooltip as UiTooltip } from "../../ui";
import { Bar, BarChart, CartesianGrid, Cell, LabelList, ReferenceLine, ResponsiveContainer, Tooltip, XAxis, YAxis } from "recharts";
import { get } from "../../api/client";
import type { MetricsTrends } from "../../api/jobs";
import { VerdictChip } from "../../components/common/Chips";
import { dateOnly, timeZoneLabel } from "../../utils/format";
import {
  C, ChartLegend, ChartTitle, NoData, StatRow, StatTile, TipBox, niceScale, tickFormat, useAxis, useFirstAnimation,
} from "../../components/common/chartKit";

/** Weekly bars (agreed style): blue = target met, grey = missed, orange = this week; dashed labelled target line,
 *  the value on every bar, a tooltip that says how far from the target. */
function WeeklyBars({ title, data, dataKey, target, unit, note }: {
  title: string; data: MetricsTrends["weekly"]; dataKey: "gpu_util_pct" | "job_completion_pct" | "mfu_pct"; target?: number;
  unit: string; note: string;
}) {
  const ax = useAxis();
  const animate = useFirstAnimation();
  const rows = data.map((d) => ({ label: d.label, v: d[dataKey] }));
  const last = [...rows].reverse().find((d) => d.v !== null)?.v ?? null;
  const ok = target === undefined || last === null ? null : last >= target;
  const lastIdx = rows.length - 1;
  const color = (v: number | null, i: number) =>
    i === lastIdx ? C.orange : target === undefined || (v !== null && v >= target) ? C.blue : ax.c.missed;
  return (
    <Card className="h100"><CardBody>
      <ChartTitle title={title} sub={note} right={last !== null && (
        <Badge tone={ok === null ? "neutral" : ok ? "success" : "warning"}
              label={`${last}${unit}${target !== undefined ? (ok ? " · on target" : " · below target") : ""}`} />)} />
      {last === null ? <NoData text="No data yet — appears once jobs have run on the GPU server." height={220} /> : (
        <>
          <ChartLegend items={[
            ...(target !== undefined ? [{ label: "target met", color: C.blue }, { label: "below target", color: ax.c.missed }] : [{ label: "week", color: C.blue }]),
            { label: "this week", color: C.orange },
            ...(target !== undefined ? [{ label: `target ${target}${unit}`, color: ax.c.muted, shape: "dash" as const }] : []),
          ]} />
          <ResponsiveContainer width="100%" height={220}>
            <BarChart data={rows} margin={{ top: 18, right: target !== undefined ? 64 : 8, bottom: 0, left: 0 }}>
              <CartesianGrid {...ax.grid} />
              <XAxis dataKey="label" tick={ax.tick} axisLine={false} tickLine={false} />
              <YAxis domain={unit === "%" ? [0, 100] : [0, "auto"]} tick={ax.tick} axisLine={false} tickLine={false} width={44}
                     tickFormatter={(v: number) => `${v}${unit}`} ticks={unit === "%" ? [0, 25, 50, 75, 100] : undefined} />
              <Tooltip cursor={{ fill: ax.c.grid, opacity: 0.4 }} content={({ active, payload }) => {
                const p = active && payload?.length ? (payload[0].payload as { label: string; v: number | null }) : null;
                if (!p) return null;
                if (p.v === null) return <TipBox title={`Week ${p.label}`} lines={["no data this week"]} />;
                const lines = [`${p.v}${unit}`];
                const im = dataKey === "job_completion_pct" ? data.find((d) => d.label === p.label)?.input_mistakes ?? 0 : 0;
                if (im) lines.push(`${im} input mistake${im === 1 ? "" : "s"} not counted`);
                if (target !== undefined) lines.push(p.v >= target ? `on target (${target}${unit})` : `${(target - p.v).toFixed(1)} points below the ${target}${unit} target`);
                return <TipBox title={`Week ${p.label}`} lines={lines} />;
              }} />
              {target !== undefined && <ReferenceLine y={target} stroke={ax.c.muted} strokeDasharray="5 4"
                label={{ value: `target ${target}${unit}`, position: "right", fontSize: 11, fill: ax.c.ink }} />}
              <Bar dataKey="v" maxBarSize={24} radius={[4, 4, 0, 0]} isAnimationActive={animate} animationDuration={700}>
                {rows.map((r, i) => <Cell key={r.label} fill={color(r.v, i)} />)}
                <LabelList dataKey="v" position="top" fontSize={11} fill={ax.c.ink}
                           formatter={(v: number | null) => (v === null ? "" : `${v}${unit}`)} />
              </Bar>
            </BarChart>
          </ResponsiveContainer>
        </>
      )}
    </CardBody></Card>
  );
}

/** Tokens per day (one bar per day): how much text the test server processed. */
function DailyTokens({ days }: { days: { day: string; tokens: number | null }[] }) {
  const ax = useAxis();
  const yTok = niceScale(Math.max(0, ...days.map((d) => d.tokens ?? 0)));
  const tokFmt = tickFormat(yTok.ticks);
  const animate = useFirstAnimation();
  return (
    <Card className="h100"><CardBody>
      <ChartTitle title="Daily tokens (millions)" sub="Tokens processed per day on the test server (prompts read + answers written). Empty days = no jobs ran." />
      {!days.some((d) => d.tokens) ? <NoData text="No data yet — appears once jobs have run on the GPU server." height={220} /> : (
        <ResponsiveContainer width="100%" height={220}>
          <BarChart data={days} margin={{ top: 18, right: 8, bottom: 0, left: 0 }}>
            <CartesianGrid {...ax.grid} />
            <XAxis dataKey="day" tick={ax.tick} axisLine={false} tickLine={false} interval={0} angle={days.length > 10 ? -40 : 0}
                   textAnchor={days.length > 10 ? "end" : "middle"} height={days.length > 10 ? 40 : 24} />
            <YAxis tick={ax.tick} axisLine={false} tickLine={false} width={52} domain={[0, yTok.top]} ticks={yTok.ticks} interval={0}
                   tickFormatter={(v: number) => `${tokFmt(v)}M`} />
            <Tooltip cursor={{ fill: ax.c.grid, opacity: 0.4 }} content={({ active, payload }) => {
              const p = active && payload?.length ? (payload[0].payload as { day: string; tokens: number | null }) : null;
              return p ? <TipBox title={p.day} lines={[p.tokens === null ? "no jobs ran" : `${p.tokens.toFixed(1)} M tokens`]} /> : null;
            }} />
            <Bar dataKey="tokens" fill={C.blue} maxBarSize={24} radius={[4, 4, 0, 0]} isAnimationActive={animate} animationDuration={700}>
              {days.length <= 14 && <LabelList dataKey="tokens" position="top" fontSize={10.5} fill={ax.c.ink}
                         formatter={(v: number | null) => (v ? (v >= 100 ? Math.round(v).toLocaleString("en-US") : v.toFixed(1)) : "")} />}
            </Bar>
          </BarChart>
        </ResponsiveContainer>
      )}
    </CardBody></Card>
  );
}

function Heatmap({ rows }: { rows: MetricsTrends["heatmap"] }) {
  if (!rows.length) return <p className="muted">No GPU data this week yet.</p>;
  return (
    <div style={{ overflowX: "auto" }}>
      <div style={{ display: "grid", gridTemplateColumns: "max-content repeat(24, minmax(14px, 1fr))", columnGap: 3, rowGap: 3, minWidth: 420 }}>
        {rows.map((r) => (
          <div key={r.label ?? r.gpu} className="contents">
            <span className="text-xs muted nowrap" style={{ alignSelf: "center", paddingRight: 6 }}>{r.label ?? `GPU ${r.gpu}`}</span>
            {r.hours.map((v, h) => (
              <UiTooltip key={h} block title={`${r.label ?? `GPU ${r.gpu}`}, ${String(h).padStart(2, "0")}:00 ${timeZoneLabel()}: ${v === null ? "no data" : `${v}% busy`}`}>
                <div className="heat" style={v === null ? { background: "var(--surface-3)" } : { background: C.blue, opacity: 0.1 + (v / 100) * 0.9 }} />
              </UiTooltip>
            ))}
          </div>
        ))}
        <div />
        {Array.from({ length: 24 }, (_, h) => <span key={h} className="text-2xs faint tc">{h % 3 === 0 ? `${h}h` : ""}</span>)}
      </div>
    </div>
  );
}

export default function MetricsPage() {
  const { data, isLoading, error } = useQuery({ queryKey: ["trends"], queryFn: () => get<MetricsTrends>("/metrics/trends") });
  if (isLoading) return <Loading />;
  if (error || !data) return <Alert tone="error">{(error as Error)?.message}</Alert>;
  const t = data.targets;
  const days = data.daily_tokens.map((d) => ({ day: d.day.slice(5), tokens: d.tokens_m }));
  const recent = [...data.weekly].reverse();
  const latest = (k: "gpu_util_pct" | "job_completion_pct") => recent.find((w) => w[k] !== null)?.[k] ?? null;
  const util = latest("gpu_util_pct"), done = latest("job_completion_pct");
  const mistakes = data.weekly[data.weekly.length - 1]?.input_mistakes ?? 0;
  const dayVals = days.map((d) => d.tokens).filter((x): x is number => x !== null);
  const avgTokens = dayVals.length ? dayVals.reduce((x, y) => x + y, 0) / dayVals.length : null;
  const rel = data.validated_this_month.release;
  return (
    <div>
      <StatRow>
        <StatTile label="GPU utilization · this week" value={util !== null ? `${util}%` : "—"}
          tone={util === null ? "neutral" : util >= t.gpu_util_pct ? "good" : "bad"}
          note={`target ${t.gpu_util_pct}%${util === null ? "" : util >= t.gpu_util_pct ? " · on target" : " · below"}`} />
        <StatTile label="Job completion · this week" value={done !== null ? `${done}%` : "—"}
          tone={done === null ? "neutral" : done >= t.job_completion_pct ? "good" : "warn"}
          note={`target ${t.job_completion_pct}%${done === null ? "" : done >= t.job_completion_pct ? " · on target" : " · below"}${mistakes ? ` · ${mistakes} input mistake${mistakes === 1 ? "" : "s"} not counted` : ""}`} />
        <StatTile label={`Daily tokens · ${dayVals.length}-day average`} value={avgTokens !== null ? `${avgTokens.toFixed(1)} M` : "—"}
          note="days with jobs" />
        <StatTile label="Models validated · this month" value={String(rel)}
          tone={rel >= t.models_validated ? "good" : "warn"} note={`target ≥ ${t.models_validated}`} />
      </StatRow>
    <Grid>
      <Col xs={12} md={6}><WeeklyBars title="GPU utilization % per week" data={data.weekly} dataKey="gpu_util_pct" target={t.gpu_util_pct} unit="%" note={`Share of GPU-hours that were busy (above ${t.busy_threshold_pct}% utilization), per week — only the GPUs jobs may use (Settings → GPU servers).`} /></Col>
      <Col xs={12} md={6}><WeeklyBars title="Job completion % per week" data={data.weekly} dataKey="job_completion_pct" target={t.job_completion_pct} unit="%" note="Jobs that produced a validation report ÷ jobs run. Not counted: cancelled jobs, and jobs stopped by an input mistake (no model folder, an image that does not exist)." /></Col>
      <Col xs={12} md={6}>
        <Card className="h100"><CardBody>
          <ChartTitle title="GPU utilization by hour, this week" sub={`Average over this week's days, hours in ${timeZoneLabel()}, the GPUs jobs may use. Darker = busier; a GPU-hour counts as used above ${t.busy_threshold_pct}%.`} />
          <Heatmap rows={data.heatmap} />
        </CardBody></Card>
      </Col>
      <Col xs={12} md={6}><DailyTokens days={days} /></Col>
      <Col xs={12} md={6}><WeeklyBars title="MFU % (weekly average)" data={data.weekly} dataKey="mfu_pct" unit="%" note="Share of the GPU's peak BF16 compute used while serving (SGLang's FLOP count ÷ the peak in Settings → Utilization metrics)." /></Col>
      <Col xs={12} md={6}>
        <Card className="h100"><CardBody>
          <ChartTitle title="Models validated — this month" right={
            <Badge tone={data.validated_this_month.release >= t.models_validated ? "success" : "warning"}
              label={`${data.validated_this_month.release} · target ≥ ${t.models_validated}`} />} />
          {data.validated_this_month.models.length === 0 ? <p className="muted">None yet this month.</p> : (
            <Table dense>
              <thead><tr><th>Model</th><th>Job</th><th>Verdict</th><th>Finished</th></tr></thead>
              <tbody>{data.validated_this_month.models.map((m) => (
                <tr key={m.job_id}><td className="fw-500">{m.model_name}</td><td><Link to={`/jobs/${m.job_id}`}>#{m.job_id}</Link></td>
                  <td><VerdictChip verdict={m.verdict} /></td><td className="muted nowrap">{dateOnly(m.finished_at)}</td></tr>
              ))}</tbody>
            </Table>
          )}
          <p className="text-sm muted mt-12">
            Counted: models with a Release verdict ({data.validated_this_month.release}). Conditional releases ({data.validated_this_month.conditional}) are listed but not counted; a model tested twice counts once.
          </p>
        </CardBody></Card>
      </Col>
    </Grid>
    </div>
  );
}

================================================================================
FILE: frontend/src/pages/Models/KnownIssuesTab.tsx
================================================================================
// Models → Known issues: server errors with the change that fixes them. Two kinds:
//  - learned: a start that failed and then started after a change (our own jobs); reused at once next time
//  - from a page: an error and fix the recipe agent read on GitHub or a blog; used to explain failed trials
import { useState } from "react";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, Dialog, Link, Loading, Table, Tooltip, UrlLink } from "../../ui";
import { api, get } from "../../api/client";
import { dateOnly, num } from "../../utils/format";
import { useMe } from "../../hooks/useAuth";

interface KnownIssue {
  id: number; model_family: string | null; error_text: string | null; fix: string | null; source: string | null;
  hits: number; learned: boolean; changes: Record<string, unknown> | null; gpu: string | null;
  flags: string | null; usable: boolean; created_at: string | null;
}

/** {"--moe-a2a-backend": "none", "SGLANG_X": "1", "--flag": null} → "--moe-a2a-backend none SGLANG_X=1 no --flag" */
function changesText(c: Record<string, unknown>): string {
  return Object.entries(c).map(([k, v]) => (k.startsWith("--") ? (v === null ? `no ${k}` : v === true ? k : `${k} ${v}`)
    : `${k}=${v}`)).join(" ");
}

function Source({ k }: { k: KnownIssue }) {
  const job = /^job #(\d+)/.exec(k.source ?? "")?.[1];
  if (job) return <Link to={`/jobs/${job}`}>job #{job}</Link>;
  if (/^https?:\/\//.test(k.source ?? "")) return <UrlLink href={k.source!} />;
  return <>{k.source ?? "—"}</>;
}

export default function KnownIssuesTab() {
  const qc = useQueryClient();
  const { data: me } = useMe();
  const { data, isLoading, error } = useQuery({ queryKey: ["known-issues"], queryFn: () => get<KnownIssue[]>("/known-issues") });
  const [confirm, setConfirm] = useState<KnownIssue | null>(null);
  const del = useMutation({
    mutationFn: (id: number) => api(`/known-issues/${id}`, { method: "DELETE" }),
    onSuccess: () => { setConfirm(null); qc.invalidateQueries({ queryKey: ["known-issues"] }); },
  });
  const admin = me?.role === "admin";
  const rows = data ?? [];
  const learned = rows.filter((k) => k.learned).length;

  return (
    <div>
      <p className="text-sm muted md-intro">
        Server errors with the change that fixes them. <b>Learned</b>: a job's server did not start, and started after a
        change the recipe agent's LLM read from the error; the next job of that model with the same error makes the same
        change at once, without asking the LLM. <b>From a page</b>: an error and fix the recipe agent read online; it
        explains a failed trial when the same error is in the server log.
      </p>
      {isLoading && <Loading />}
      {error && <Alert tone="error">{(error as Error).message}</Alert>}
      {data && !rows.length && <Alert tone="info">No known issues yet.</Alert>}
      {rows.length > 0 && (
        <Card>
          <div className="text-sm" style={{ padding: "14px 16px 4px" }}>
            {rows.length} known issue{rows.length === 1 ? "" : "s"}: {learned} learned from our jobs, {rows.length - learned} from pages.
          </div>
          <Table dense>
            <thead>
              <tr><th>Error</th><th>Fix</th><th>Found by</th><th>Model</th><th className="right">Used</th><th>Added</th>{admin && <th />}</tr>
            </thead>
            <tbody>
              {rows.map((k) => (
                <tr key={k.id} className={k.usable ? "tr-top" : "tr-top is-dim"}>
                  <td style={{ minWidth: 260, maxWidth: 420 }}>
                    <div className="mono-sm">{k.error_text}</div>
                    {!k.usable && (
                      <Tooltip title="Many unrelated failures print this text, so it is never used to explain or fix one.">
                        <Badge size="sm" variant="outline" className="mt-4" label="too generic, not used" />
                      </Tooltip>
                    )}
                  </td>
                  <td style={{ minWidth: 240, maxWidth: 380 }}>
                    {k.learned && k.changes && <div className="mono-sm mb-4">{changesText(k.changes)}</div>}
                    <div className={k.learned ? "text-sm muted" : "text-sm"}>
                      {k.learned ? (k.fix ?? "").replace(/^[^:]*:\s*/, "") : k.fix}
                    </div>
                  </td>
                  <td className="nowrap">
                    <div className="stack" style={{ gap: 4, alignItems: "flex-start" }}>
                      <Badge size="sm" tone={k.learned ? "success" : "neutral"} variant={k.learned ? "soft" : "outline"}
                        label={k.learned ? "Learned" : "From a page"} />
                      <span className="text-sm"><Source k={k} /></span>
                      {k.gpu && <span className="text-xs muted">on {k.gpu}</span>}
                    </div>
                  </td>
                  <td className="nowrap">{k.model_family ?? "any"}</td>
                  <td className="right">
                    <Tooltip title={k.learned ? "Times it was reused to start a server" : "Times it explained a failed trial"}>
                      <span className="num">{num(k.hits)}×</span>
                    </Tooltip>
                  </td>
                  <td className="nowrap">{dateOnly(k.created_at)}</td>
                  {admin && <td><Button size="sm" variant="ghost" className="c-error" onClick={() => setConfirm(k)}>Delete</Button></td>}
                </tr>
              ))}
            </tbody>
          </Table>
        </Card>
      )}
      <Dialog open={!!confirm} onClose={() => setConfirm(null)} title="Delete this known issue?"
        actions={<>
          <Button onClick={() => setConfirm(null)}>Cancel</Button>
          <Button variant="danger" disabled={del.isPending} onClick={() => confirm && del.mutate(confirm.id)}>Delete</Button>
        </>}>
        <div className="mono-sm mb-8">{confirm?.error_text}</div>
        <div className="text-sm">
          {confirm?.learned
            ? "Jobs will no longer make this change by themselves when this error appears; the recipe agent's LLM is asked again instead."
            : "Failed trials with this error will no longer show this fix."}{" "}
          This cannot be undone (the agent may find it again on the page).
        </div>
        {del.error && <Alert tone="error" className="mt-8">{(del.error as Error).message}</Alert>}
      </Dialog>
    </div>
  );
}

================================================================================
FILE: frontend/src/pages/Models/ModelsPage.tsx
================================================================================
// Models: the model profiles (how each model is tested fairly, kept current by the daily check) and the recipe
// library (cookbook launch settings) and the known issues (errors with their fix, found online or learned from our own
// jobs) and what each speed setting did in earlier jobs. /models opens Profiles, /recipes Recipes, /known-issues Known
// issues, /what-helped What helped.
import { useLocation, useNavigate } from "react-router-dom";
import { Tabs } from "../../ui";
import ProfilesTab, { CheckedLine } from "./ProfilesTab";
import RecipesTab from "./RecipesTab";
import KnownIssuesTab from "./KnownIssuesTab";
import SettingEffectsTab from "./SettingEffectsTab";

type TabKey = "profiles" | "recipes" | "issues" | "helped";
const PATHS: Record<TabKey, string> = { profiles: "/models", recipes: "/recipes", issues: "/known-issues", helped: "/what-helped" };

export default function ModelsPage() {
  const { pathname } = useLocation();
  const navigate = useNavigate();
  const tab: TabKey = pathname.startsWith("/recipes") ? "recipes" : pathname.startsWith("/known-issues") ? "issues"
    : pathname.startsWith("/what-helped") ? "helped" : "profiles";
  return (
    <div>
      <div className="md-tabs">
        <Tabs<TabKey> value={tab} onChange={(v) => navigate(PATHS[v] ?? "/models")} items={[
          { value: "profiles", label: "Profiles" }, { value: "recipes", label: "Recipes" },
          { value: "issues", label: "Known issues" }, { value: "helped", label: "What helped" },
        ]} />
        {tab === "profiles" && <CheckedLine />}
      </div>
      {tab === "profiles" ? <ProfilesTab /> : tab === "recipes" ? <RecipesTab /> : tab === "issues" ? <KnownIssuesTab />
        : <SettingEffectsTab />}
    </div>
  );
}

================================================================================
FILE: frontend/src/pages/Models/ProfilesTab.tsx
================================================================================
// Models → Profiles: each model profile, what the daily check found (with the changed text shown here, since the
// office network cannot open Hugging Face), decisions waiting for Accept / Keep current, and the profile itself.
import { useState, type ReactNode } from "react";
import { useSearchParams } from "react-router-dom";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, Link, LinkButton, Loading, Spinner, Table, cx } from "../../ui";
import {
  BugIcon, CheckCircleIcon, CheckIcon, CircleIcon, CloudOffIcon, DocumentIcon, ErrorIcon, GlobeIcon, HistoryIcon,
  RefreshIcon, ServerIcon, ShieldIcon, SparkleIcon, TargetIcon,
} from "../../ui/icons";
import { get, post } from "../../api/client";
import {
  EFFECT, SOURCE_LABEL, type Effect, type Finding, type ProfileDetail, type ProfileList, type ProfileSummary,
  type ProfileUpdate,
} from "../../api/profiles";
import { StatusChip } from "../../components/common/Chips";
import DiffView from "../../components/common/DiffView";
import { useMe } from "../../hooks/useAuth";
import { accPct, shortDateTime } from "../../utils/format";

const SHOW_ROWS = 4;
const IS = 16;   // icon size

// ------------------------------------------------------------------ small parts

const TONE = { success: "success", warning: "warning", error: "error" } as const;

function EffectTag({ effect }: { effect: Effect }) {
  const e = EFFECT[effect] ?? EFFECT.may;
  return <Badge size="sm" variant="outline" tone={TONE[e.color]} label={e.label} style={{ marginLeft: "auto", flexShrink: 0 }} />;
}

function StatusTag({ status }: { status: string }) {
  return <Badge size="sm" variant="outline" tone={status === "approved" ? "success" : "warning"} label={status} />;
}

function CardTitle({ icon, children, right }: { icon: ReactNode; children: ReactNode; right?: ReactNode }) {
  return (
    <div className="md-ctitle">
      {icon}<b>{children}</b>
      {right && <span className="md-right">{right}</span>}
    </div>
  );
}

/** Label / value rows. */
function KV({ rows }: { rows: [string, ReactNode][] }) {
  const shown = rows.filter(([, v]) => v !== null && v !== undefined && v !== "");
  return (
    <div className="md-kv">
      {shown.map(([k, v]) => <div key={k} className="contents"><div className="k">{k}</div><div className="v">{v}</div></div>)}
    </div>
  );
}

const Mono = ({ children }: { children: ReactNode }) => <span className="mono-sm">{children}</span>;

function value(v: unknown): string {
  if (v === null || v === undefined) return "not set";
  if (typeof v === "boolean") return v ? "on" : "off";          // YAML reads "off" as false
  if (typeof v === "string" && /^[0-9a-f]{64}$/.test(v)) return `${v.slice(0, 12)}…`;   // a file hash
  if (Array.isArray(v)) return v.map(value).join(", ");
  if (typeof v === "object") {
    const o = v as Record<string, unknown>;
    if ("$add" in o) return `add ${value(o.$add)}`;
    return Object.entries(o).map(([k, x]) => `${k} ${value(x)}`).join(" · ");
  }
  return String(v);
}

/** "sampling.top_p" → "top_p · accuracy test". */
function where(path: string): string {
  if (path === "identity.template_sha256") return "known template versions";
  const key = path.split(".").slice(-1)[0];
  if (path.startsWith("sampling.") || path.startsWith("thinking.")) return `${key} · accuracy test`;
  if (path.startsWith("reference.")) return `${key} · OpenRouter reference`;
  return key;
}

const flag = (k: string, v: unknown) => `--${k.replace(/_/g, "-")}${v === true ? "" : ` ${value(v)}`}`;

// ------------------------------------------------------------------ list

interface RowState { text: string; tone: "" | "is-error" | "is-primary"; icon: ReactNode; rank: number }

function rowState(p: ProfileSummary): RowState {
  const c = p.last_check;
  if (p.pending) return { rank: 0, tone: "is-error", icon: <ErrorIcon size={IS} />,
    text: `${p.pending} decision${p.pending === 1 ? "" : "s"} waiting` };
  if (c && !c.ok) {
    const src = (c.errors[0] ?? "A source").split(":")[0];
    const retry = shortDateTime(new Date(Date.parse(c.checked_at) + 3600_000).toISOString()).split(" ").pop();
    return { rank: 1, tone: "", icon: <CloudOffIcon size={IS} />, text: `${src} didn't answer, retry ${retry}` };
  }
  if (!c) return { rank: 3, tone: "", icon: <CircleIcon size={IS} />, text: "Not checked yet" };
  if (p.recent_auto) return { rank: 2, tone: "is-primary", icon: <SparkleIcon size={IS} />,
    text: `${p.recent_auto} automatic update${p.recent_auto === 1 ? "" : "s"}` };
  return { rank: 4, tone: "", icon: <CheckIcon size={IS} className="ok" />, text: "Up to date" };
}

function ProfileListCard({ data, selected, onPick }: { data: ProfileList; selected: string; onPick: (n: string) => void }) {
  const [all, setAll] = useState(false);
  const rows = data.profiles.map((p) => ({ p, s: rowState(p) }))
    .sort((a, b) => a.s.rank - b.s.rank || a.p.display_name.localeCompare(b.p.display_name));
  const needs = rows.filter((r) => r.s.rank < 3).length;
  const cut = Math.max(SHOW_ROWS, needs);
  const shown = all ? rows : rows.filter((r, i) => i < cut || r.p.name === selected);
  const rest = rows.length - shown.length;
  const restAllGood = rows.slice(cut).every((r) => r.s.rank === 4);
  return (
    <Card className="md-list">
      <div className="md-lrow md-lhead"><span>Model</span><span>Status</span><span>State</span></div>
      {shown.map(({ p, s }) => (
        <div key={p.name} onClick={() => onPick(p.name)} role="button" tabIndex={0}
          onKeyDown={(e) => { if (e.key === "Enter") onPick(p.name); }}
          className={cx("md-lrow is-btn", p.name === selected && "is-sel")}>
          <div className="truncate">
            <span className="fw-600 text-sm">{p.display_name}</span>
            {p.org && <span className="text-xs muted"> · {p.org}</span>}
          </div>
          <div><StatusTag status={p.status} /></div>
          <div className={cx("md-state", s.tone)}>{s.icon}<span className="truncate">{s.text}</span></div>
        </div>
      ))}
      {rest > 0 && (
        <div className="text-xs muted" style={{ padding: "6px 10px 4px" }}>
          {rest} more{restAllGood ? " · all up to date" : ""} · <LinkButton onClick={() => setAll(true)}>Show</LinkButton>
        </div>
      )}
    </Card>
  );
}

// ------------------------------------------------------------------ decisions

function DecisionCard({ u, admin, onDone }: { u: ProfileUpdate; admin: boolean; onDone: () => void }) {
  const [open, setOpen] = useState(false);
  const act = useMutation({ mutationFn: (a: "accept" | "keep") => post(`/profile-updates/${u.id}/${a}`), onSuccess: onDone });
  const paths = Object.keys(u.changes);
  return (
    <Card className="md-card md-decision">
      <div className="row" style={{ gap: 10, alignItems: "flex-start" }}>
        <span className="c-error" style={{ marginTop: 1 }}><ErrorIcon size={20} /></span>
        <div className="grow minw0">
          <div className="row" style={{ gap: 8 }}>
            <span className="fw-600 text-sm">{u.title}</span>
            <EffectTag effect={u.effect} />
          </div>
          <div className="md-decision-grid">
            {paths.map((p) => (
              <div key={p} className="contents">
                <div className="muted">{where(p)}</div>
                <div className="md-before">{value(u.before?.[p])}</div>
                <div className="md-after">→ {value(u.changes[p])}</div>
              </div>
            ))}
          </div>
          {u.detail && <div className="text-xs muted mt-8">{u.detail}</div>}
          {u.diff && <LinkButton className="text-xs mt-4" onClick={() => setOpen(!open)}>{open ? "Hide" : "Show what changed"}</LinkButton>}
          {open && u.diff && <DiffView diff={u.diff} />}
          {admin ? (
            <div className="row mt-12" style={{ gap: 8 }}>
              <Button size="sm" variant="solid" disabled={act.isPending} onClick={() => act.mutate("accept")}>Accept</Button>
              <Button size="sm" variant="outline" disabled={act.isPending} onClick={() => act.mutate("keep")}>Keep current</Button>
              <span className="text-xs muted">found {shortDateTime(u.created_at)}</span>
            </div>
          ) : <div className="text-xs muted mt-8">An admin can accept this or keep the current value.</div>}
          {act.isError && <Alert tone="error" className="mt-8">{(act.error as Error).message}</Alert>}
        </div>
      </div>
    </Card>
  );
}

// ------------------------------------------------------------------ what changed

interface Change {
  key: string; at: string; highlight: boolean; source: string; title: string; effect: Effect;
  detail?: string | null; diff?: string | null; note: string; url?: string | null;
}

const KIND_NOTE: Record<string, string> = {
  auto: "applied automatically", accepted: "accepted", kept: "kept current value", superseded: "no longer needed",
};

function changesOf(d: ProfileDetail): Change[] {
  const out: Change[] = d.updates.filter((u) => u.kind !== "pending").map((u) => ({
    key: `u${u.id}`, at: u.decided_at ?? u.created_at, highlight: u.kind === "auto" || u.kind === "accepted",
    source: u.source, title: u.title, effect: u.effect, diff: u.diff, url: u.url,
    // once decided, "Until accepted, jobs keep …" no longer applies
    detail: u.kind === "auto" ? u.detail : u.detail?.replace(/\s*Until accepted[^.]*(\.[^.]*may not match)?\.?$/, ""),
    note: (KIND_NOTE[u.kind] ?? u.kind) + (u.profile_version !== d.version ? ` · for profile v${u.profile_version}` : ""),
  }));
  for (const c of d.checks) {
    c.findings.filter((f: Finding) => f.kind === "note").forEach((f, i) => out.push({
      key: `c${c.id}-${i}`, at: c.checked_at, highlight: false, source: f.source, title: f.title, effect: f.effect,
      detail: f.detail, diff: f.diff, url: f.url, note: "note",
    }));
  }
  return out.sort((a, b) => Date.parse(b.at) - Date.parse(a.at));
}

const SRC_ICON: Record<string, ReactNode> = {
  huggingface: <DocumentIcon size={IS} />, openrouter: <GlobeIcon size={IS} />, sglang: <BugIcon size={IS} />,
};

function ChangeItem({ c }: { c: Change }) {
  const [open, setOpen] = useState(false);
  const more = c.highlight ? !!c.diff : !!(c.detail || c.diff);
  return (
    <div className={cx("md-change", c.highlight && "is-hl")}>
      <span className="md-ico">{c.highlight ? <SparkleIcon size={IS} /> : SRC_ICON[c.source]}</span>
      <div className="minw0">
        <div className="row" style={{ gap: 8 }}>
          <span className={c.highlight ? "text-sm fw-600" : "text-xs fw-500"} style={{ overflowWrap: "anywhere" }}>{c.title}</span>
          <EffectTag effect={c.effect} />
        </div>
        {(c.highlight || open) && c.detail && <div className="text-xs muted mt-4" style={{ lineHeight: 1.6 }}>{c.detail}</div>}
        {open && c.diff && <DiffView diff={c.diff} />}
        <div className="row mt-4" style={{ gap: 12 }}>
          {more && <LinkButton className="text-xs" onClick={() => setOpen(!open)}>{open ? "Hide" : c.diff ? "Show what changed" : "Details"}</LinkButton>}
          <span className="md-change-meta">{SOURCE_LABEL[c.source] ?? c.source} · {c.note} · {shortDateTime(c.at)}</span>
        </div>
      </div>
    </div>
  );
}

function WhatChanged({ d }: { d: ProfileDetail }) {
  const [all, setAll] = useState(false);
  const items = changesOf(d);
  const updates = items.filter((c) => c.highlight).length;
  const notes = items.length - updates;
  const shown = all ? items : items.slice(0, 5);
  const last = d.last_check;
  return (
    <Card className="md-card">
      <CardTitle icon={<HistoryIcon size={IS} />}
        right={<span className="text-xs muted">{last ? `checked ${shortDateTime(last.checked_at)}` : "not checked yet"}</span>}>
        What changed{items.length > 0 && <span className="text-xs muted" style={{ fontWeight: 400 }}>
          {" "}· {updates} update{updates === 1 ? "" : "s"} · {notes} note{notes === 1 ? "" : "s"}</span>}
      </CardTitle>
      {last && !last.ok && (
        <Alert tone="info" className="mb-8 text-xs">{last.errors.join(" · ")}. Tried again within an hour; jobs are not affected.</Alert>
      )}
      {items.length === 0 && <div className="text-sm muted">
        {last ? "Nothing changed since the profile was written." : "The first check runs within half an hour of the worker starting."}
      </div>}
      {shown.map((c) => <ChangeItem key={c.key} c={c} />)}
      {items.length > shown.length && <LinkButton className="text-xs" style={{ marginLeft: 12 }} onClick={() => setAll(true)}>
        Show {items.length - shown.length} older</LinkButton>}
    </Card>
  );
}

// ------------------------------------------------------------------ profile cards

function effortOf(d: ProfileDetail): string | null {
  const s = d.accuracy.sampling;
  const ctk = (s.chat_template_kwargs ?? {}) as Record<string, unknown>;
  const fromKw = Object.entries(ctk).find(([k]) => k.includes("effort"))?.[1];
  return (s.reasoning_effort as string) ?? (fromKw as string) ?? d.accuracy.default_effort;
}

function AccuracyCard({ d }: { d: ProfileDetail }) {
  const s = d.accuracy.sampling;
  const effort = effortOf(d);
  const ctk = (s.chat_template_kwargs ?? {}) as Record<string, unknown>;
  const thinkingKw = Object.entries(ctk).find(([k]) => /thinking$|enable_thinking/.test(k))?.[1];
  // what the test sends decides it: a thinking switch, else an effort (effort "none" = off), else the model default
  const on = thinkingKw !== undefined ? thinkingKw !== false : effort ? String(effort) !== "none" : d.accuracy.thinking_on;
  const sampling = Object.entries(s).filter(([k]) => !["max_tokens", "chat_template_kwargs", "reasoning_effort"].includes(k))
    .map(([k, v]) => `${k} ${value(v)}`).join(" · ");
  const parsers = [d.accuracy.reasoning_parser, d.accuracy.tool_call_parser].filter(Boolean);
  const tmpl = d.identity.template_file as string | undefined;
  return (
    <Card className="md-card">
      <CardTitle icon={<TargetIcon size={IS} />}>Accuracy test</CardTitle>
      <KV rows={[
        ["Thinking", on === null || on === undefined ? "model default" : `${on ? "on" : "off"}${on && effort ? ` · effort ${effort}` : ""}`],
        ["Sampling", sampling || "model default"],
        ["Max tokens", typeof s.max_tokens === "number" ? s.max_tokens.toLocaleString("en-US") : null],
        ["Parsers", parsers.length ? <Mono>{[...new Set(parsers)].join(" · ")}</Mono> : null],
        ["Never send", d.accuracy.never_send.length ? `effort ${d.accuracy.never_send.join(", ")}` : null],
        ["Prompt file", d.template_versions.length
          ? `${tmpl ?? "template"} · ${d.template_versions.length} version${d.template_versions.length === 1 ? "" : "s"} known` : null],
        ["Benchmark", d.accuracy.benchmark ? `${d.accuracy.benchmark.toUpperCase()}${d.accuracy.runs ? ` · average of ${d.accuracy.runs} runs` : ""}` : null],
      ]} />
    </Card>
  );
}

function ReferenceCard({ d }: { d: ProfileDetail }) {
  const a = d.reference.assumed ?? {};
  const r = (a.reasoning ?? {}) as Record<string, unknown>;
  const known = (v: unknown) => (v === null || v === undefined ? "unknown" : value(v));
  const defaults = [r.effort !== undefined ? `effort ${known(r.effort)}` : null,
    "top_p" in a ? `top_p ${known(a.top_p)}` : null,
    "temperature" in a ? `temperature ${known(a.temperature)}` : null].filter(Boolean).join(" · ");
  const tries = d.reference.try_if_mismatch.map((t) => value(t)).join(" → ");
  return (
    <Card className="md-card">
      <CardTitle icon={<GlobeIcon size={IS} />}>OpenRouter reference</CardTitle>
      <KV rows={[
        ["Model", d.reference.model ? <Mono>{d.reference.model}</Mono> : "none"],
        ["Defaults", defaults || null],
        ["Providers", d.reference.providers],
        ["If scores differ, try", tries || null],
      ]} />
      {d.reference.vendor_verifier && <div className="text-xs muted mt-8" style={{ lineHeight: 1.5 }}>{d.reference.vendor_verifier}</div>}
    </Card>
  );
}

function ServingCard({ d }: { d: ProfileDetail }) {
  const s = d.serving;
  const req = Object.entries(s.required_flags).map(([k, v]) => flag(k, v));
  const start = Object.entries(s.start_flags ?? {}).map(([k, v]) => flag(k, v));
  const keep = Object.entries(s.keep).map(([k, v]) => `${k.replace(/_/g, " ")} ${value(v)}`);
  const forced = Object.entries(s.forced_by_sglang).map(([k, v]) => `${k} ${value(v)}`);
  return (
    <Card className="md-card">
      <CardTitle icon={<ServerIcon size={IS} />}>Serving</CardTitle>
      <KV rows={[
        ["Image", s.image ? <Mono>{s.image}</Mono> : null],
        ["Always added", req.length ? <Mono>{req.join(" ")}</Mono> : null],
        ["First start uses", start.length ? <Mono>{start.join(" ")}</Mono> : null],
        ["Never change", keep.length ? keep.join(" · ") : null],
        ["Set by SGLang", forced.length ? forced.join(" · ") : null],
        ["Speed-ups tried", s.speculative.length ? s.speculative.map((x) => value(x)).join(" · ") : null],
        ["Not for accuracy", s.avoid_for_accuracy.length ? s.avoid_for_accuracy.join(" · ") : null],
        ["Known issues", s.known_issues.length ? <ul>{s.known_issues.map((k) => <li key={k}>{k}</li>)}</ul> : null],
      ]} />
    </Card>
  );
}

function ServerChecksCard({ d }: { d: ProfileDetail }) {
  return (
    <Card className="md-card">
      <CardTitle icon={<ShieldIcon size={IS} />} right={<span className="text-xs muted">{d.verify.length} to confirm</span>}>
        Checks on our server</CardTitle>
      {d.verify.length === 0 && <div className="text-sm muted">None listed.</div>}
      {d.verify.map((v) => (
        <div key={v} className="md-verify"><CircleIcon size={14} /><span style={{ overflowWrap: "anywhere" }}>{v}</span></div>
      ))}
    </Card>
  );
}

function JobsCard({ d }: { d: ProfileDetail }) {
  return (
    <Card className="md-card">
      <CardTitle icon={<HistoryIcon size={IS} />}>Jobs with this profile</CardTitle>
      {d.job_list.length === 0 ? (
        <div className="text-sm muted">None yet. Each job will show its GSM8K next to the OpenRouter reference score.</div>
      ) : (
        <Table dense>
          <thead><tr><th>Job</th><th>Status</th><th>Our GSM8K</th><th>OpenRouter reference</th><th>Started</th></tr></thead>
          <tbody>
            {d.job_list.map((j) => (
              <tr key={j.id}>
                <td><Link to={`/jobs/${j.id}`}>#{j.id}</Link> {j.model_name}</td>
                <td><StatusChip status={j.status} /></td>
                <td className="num">{j.accuracy === null ? "—" : accPct(j.accuracy)}</td>
                <td className="num">{j.reference === null ? "—" : accPct(j.reference)}</td>
                <td className="nowrap">{shortDateTime(j.created_at)}</td>
              </tr>
            ))}
          </tbody>
        </Table>
      )}
    </Card>
  );
}

// ------------------------------------------------------------------ detail

function ProfileDetailView({ name, admin }: { name: string; admin: boolean }) {
  const qc = useQueryClient();
  const { data: d, isLoading, error } = useQuery({
    queryKey: ["profile", name], queryFn: () => get<ProfileDetail>(`/profiles/${encodeURIComponent(name)}`),
  });
  const refresh = () => {
    qc.invalidateQueries({ queryKey: ["profile", name] });
    qc.invalidateQueries({ queryKey: ["profiles"] });
  };
  const check = useMutation({ mutationFn: () => post(`/profiles/${encodeURIComponent(name)}/check`), onSuccess: refresh });
  if (isLoading) return <Loading pad={24} />;
  if (error || !d) return <Alert tone="error">{(error as Error)?.message}</Alert>;
  const pending = d.updates.filter((u) => u.kind === "pending" && u.profile_version === d.version);
  return (
    <div>
      <div className="row wrap mb-12" style={{ gap: 10 }}>
        <span className="fw-700" style={{ fontSize: 18 }}>{d.display_name}</span>
        <Badge size="sm" variant="outline" tone={d.status === "approved" ? "success" : "warning"}
          label={d.status === "approved" ? "approved · verified on our server" : `${d.status} · not yet verified on our server`} />
        <span className="text-xs muted" style={{ marginLeft: "auto" }}>
          {[d.precision?.toUpperCase(), d.hf_repo, `profile v${d.version}${d.applied.length ? ` + ${d.applied.length} update${d.applied.length === 1 ? "" : "s"}` : ""}`]
            .filter(Boolean).join(" · ")}
        </span>
        {admin && (
          <Button size="sm" variant="outline" startIcon={check.isPending ? <Spinner size={14} /> : <RefreshIcon size={14} />}
            disabled={check.isPending} onClick={() => check.mutate()}>Check now</Button>
        )}
      </div>
      {check.isError && <Alert tone="error" className="mb-12">{(check.error as Error).message}</Alert>}
      {d.warnings.length > 0 && <Alert tone="warning" className="mb-12">{d.warnings.join(" · ")}</Alert>}
      {pending.map((u) => <DecisionCard key={u.id} u={u} admin={admin} onDone={refresh} />)}
      <WhatChanged d={d} />
      <div className="md-grid2"><AccuracyCard d={d} /><ReferenceCard d={d} /></div>
      <div className="md-grid2"><ServingCard d={d} /><ServerChecksCard d={d} /></div>
      <JobsCard d={d} />
    </div>
  );
}

// ------------------------------------------------------------------ tab

export default function ProfilesTab() {
  const { data: me } = useMe();
  const [params, setParams] = useSearchParams();
  const { data, isLoading, error } = useQuery({ queryKey: ["profiles"], queryFn: () => get<ProfileList>("/profiles") });
  if (isLoading) return <Loading />;
  if (error || !data) return <Alert tone="error">{(error as Error)?.message}</Alert>;
  if (!data.profiles.length) return <Alert tone="info">No model profiles found. They come with the backend image (rules/profiles).</Alert>;
  const ranked = [...data.profiles].sort((a, b) => rowState(a).rank - rowState(b).rank || a.display_name.localeCompare(b.display_name));
  const wanted = params.get("p");
  const selected = data.profiles.some((p) => p.name === wanted) ? wanted! : ranked[0].name;
  return (
    <div>
      {!data.enabled && <Alert tone="info" className="mb-12">Automatic profile checks are off (Settings → Model profiles).</Alert>}
      <ProfileListCard data={data} selected={selected} onPick={(n) => setParams({ p: n }, { replace: true })} />
      <ProfileDetailView key={selected} name={selected} admin={me?.role === "admin"} />
    </div>
  );
}

export function CheckedLine() {
  const { data } = useQuery({ queryKey: ["profiles"], queryFn: () => get<ProfileList>("/profiles") });
  if (!data) return null;
  const every = data.check_every_hours === 24 ? "daily" : `every ${data.check_every_hours} h`;
  return (
    <span className="md-checked text-xs muted">
      {data.enabled ? <RefreshIcon size={14} /> : <CheckCircleIcon size={14} />}
      <span>{data.enabled ? `Checked ${every}` : "Automatic checks off"}
        {data.last_checked_at ? ` · last ${shortDateTime(data.last_checked_at)}` : ""}</span>
    </span>
  );
}

================================================================================
FILE: frontend/src/pages/Models/RecipesTab.tsx
================================================================================
// Models → Recipes: the SGLang cookbook launch settings we keep (and approved recipe-agent finds), shown in full
// here, because the office network cannot open the cookbook. Click a row to see every launch setting.
import { Fragment, useState } from "react";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, CardBody, CardHeader, Col, Grid, IconButton, Loading, Row, Table, Tooltip } from "../../ui";
import { get, post } from "../../api/client";
import type { Recipe, RecipeCell } from "../../api/jobs";
import { SourceChip } from "../../components/common/Chips";
import { copyText, dateTime } from "../../utils/format";
import { BookIcon, CheckIcon, ChevronRightIcon, CopyIcon, ExpandMoreIcon } from "../../ui/icons";
import { useMe } from "../../hooks/useAuth";

const MATCH_ORDER = ["hw", "quant", "strategy", "nodes"];

/** Up to two letters for the family badge: "Llama-3.1" → "LL", "Kimi-K2" → "KK". */
const initials = (family: string) => {
  const words = family.replace(/[^A-Za-z0-9]+/g, " ").trim().split(" ");
  const two = words.length > 1 && /^[A-Za-z]/.test(words[1]) ? words[0][0] + words[1][0] : family.replace(/[^A-Za-z]/g, "").slice(0, 2);
  return two.toUpperCase() || "?";
};

/** The cell's flags as a launch command, one flag per line (templated values like {{model}} are left as is). */
export function cellCommand(cell: RecipeCell): string {
  const flags = (cell.flags ?? []).filter((f) => typeof f === "string" && f.trim());
  return ["python -m sglang.launch_server", ...flags].join(" \\\n  ");
}

function CopyButton({ text }: { text: string }) {
  const [done, setDone] = useState(false);
  return (
    <IconButton size="sm" label={done ? "Copied" : "Copy"}
      onClick={async (e) => { e.stopPropagation(); setDone(await copyText(text)); setTimeout(() => setDone(false), 1500); }}>
      {done ? <CheckIcon size={14} /> : <CopyIcon size={14} />}
    </IconButton>
  );
}

function CellBlock({ cell }: { cell: RecipeCell }) {
  const m = cell.match ?? {};
  const keys = [...MATCH_ORDER.filter((k) => m[k] !== undefined), ...Object.keys(m).filter((k) => !MATCH_ORDER.includes(k))];
  const cmd = cellCommand(cell);
  const hasFlags = (cell.flags ?? []).length > 0;
  return (
    <div className="rc-cell">
      <Row gap={6} wrap>
        {keys.map((k) => <Badge key={k} variant="outline" size="sm" label={`${k} ${m[k]}`} />)}
        <Badge size="sm" tone={cell.verified ? "success" : "neutral"} variant={cell.verified ? "soft" : "outline"}
          label={cell.verified ? "verified" : "not verified"} />
        <span className="grow" />
        {hasFlags && <CopyButton text={cmd} />}
      </Row>
      {hasFlags ? <pre className="codebox">{cmd}</pre>
        : <div className="text-xs muted mt-8">No launch flags stored for this setting.</div>}
    </div>
  );
}

function RecipeRow({ r, i }: { r: Recipe; i: number }) {
  const [open, setOpen] = useState(false);
  const cells = r.cells ?? [];
  const ok = cells.filter((c) => c.verified).length;
  const pct = cells.length ? Math.round((ok / cells.length) * 100) : 0;
  const images = Object.entries(r.docker_images ?? {});
  const image = images.length ? images[0][1] : null;
  const [date, time] = dateTime(r.fetched_at).split(", ");
  return (
    <Fragment>
      <tr className={[r.status === "active" ? "" : "is-off", "rc-row", open ? "is-open" : ""].join(" ").trim()}
        style={{ animationDelay: `${Math.min(i, 12) * 0.04}s` }} onClick={() => setOpen(!open)} aria-expanded={open}>
        <td style={{ width: 28, paddingRight: 0 }} className="muted">{open ? <ExpandMoreIcon size={16} /> : <ChevronRightIcon size={16} />}</td>
        <td>
          <div className="rt-fam">
            <span className="rt-mono">{initials(r.model_family)}</span>
            <div className="minw0">
              <div className="rt-name truncate" title={r.model_family}>{r.model_family}</div>
              <div className="rt-sub truncate" title={r.source_ref ?? ""}>{r.source_ref ?? "no source file"}</div>
            </div>
          </div>
        </td>
        <td><SourceChip source={r.source} /></td>
        <td>
          <div className="rt-meter" title={`${ok} of ${cells.length} launch settings verified`}>
            <div className="rt-meter-t"><b className="num">{ok}</b><span>/ {cells.length} verified</span></div>
            <div className="rt-track"><i style={{ width: `${pct}%` }} /></div>
          </div>
        </td>
        <td><span className={image ? "rt-image" : "rt-image is-default"} title={image ?? "default image"}>
          {image ?? "default"}{images.length > 1 ? ` +${images.length - 1}` : ""}</span></td>
        <td><Badge tone={r.status === "active" ? "success" : r.status === "rejected" ? "error" : "neutral"} label={r.status} /></td>
        <td className="right"><div className="rt-date">{date}</div>{time && <div className="rt-sub">{time}</div>}</td>
      </tr>
      {open && (
        <tr className="rc-detail">
          <td colSpan={7}>
            <div className="collapse-in" style={{ padding: "6px 4px 4px" }}>
              {images.length > 0 && (
                <div className="mb-12">
                  <div className="text-xs muted mb-4">Images</div>
                  {images.map(([hw, img]) => (
                    <div key={hw} className="rc-img">
                      <span className="k">{hw}</span><span className="mono-sm">{img}</span><CopyButton text={img} />
                    </div>
                  ))}
                </div>
              )}
              <div className="text-xs muted mb-8">Launch settings ({cells.length}){r.source_ref ? ` · from ${r.source_ref}` : ""}</div>
              {cells.length === 0 && <div className="text-sm muted">No launch settings stored.</div>}
              {cells.map((c, k) => <CellBlock key={k} cell={c} />)}
            </div>
          </td>
        </tr>
      )}
    </Fragment>
  );
}

export default function RecipesTab() {
  const qc = useQueryClient();
  const { data: me } = useMe();
  const admin = me?.role === "admin";
  const { data, isLoading, error } = useQuery({ queryKey: ["recipes"], queryFn: () => get<Recipe[]>("/recipes") });
  const act = useMutation({
    mutationFn: ({ id, action }: { id: number; action: "approve" | "reject" }) => post(`/recipes/${id}/${action}`),
    onSuccess: () => qc.invalidateQueries({ queryKey: ["recipes"] }),
  });
  if (isLoading) return <Loading />;
  if (error || !data) return <Alert tone="error">{(error as Error)?.message}</Alert>;
  const drafts = data.filter((r) => r.status === "draft");
  const library = data.filter((r) => r.status !== "draft");
  const cellTotal = library.reduce((n, r) => n + (r.cells ?? []).length, 0);
  const verifiedTotal = library.reduce((n, r) => n + (r.cells ?? []).filter((c) => c.verified).length, 0);

  return (
    <Grid className="recipes-page">
      <Col xs={12} lg={8}>
        <Card className="rt-card">
          <div className="rt-head">
            <span className="card-ico"><BookIcon size={18} /></span>
            <div className="grow minw0">
              <div className="rt-title">Serving recipes</div>
              <div className="text-xs muted">{library.length} {library.length === 1 ? "recipe" : "recipes"} · {verifiedTotal} of {cellTotal} launch settings verified on our GPU</div>
            </div>
          </div>
          <Table className="rt">
            <thead><tr><th /><th>Model family</th><th>Source</th><th>Launch settings</th><th>Image</th><th>Status</th><th className="right">Updated</th></tr></thead>
            <tbody>
              {library.map((r, i) => <RecipeRow key={r.id} r={r} i={i} />)}
              {library.length === 0 && (
                <tr><td colSpan={7} className="tc muted" style={{ padding: 32 }}>No recipes yet. They arrive from the SGLang cookbook when a job is created.</td></tr>
              )}
            </tbody>
          </Table>
        </Card>
        <p className="text-sm muted mt-12">
          Recipes come from the SGLang cookbook data files (refreshed when a job is created), from approved
          recipe-agent finds, and from earlier jobs ("learned": the last setup that started that model on that GPU
          type; the next job without a Docker command starts from it). Click a row to see every launch setting in full.
        </p>
      </Col>
      <Col xs={12} lg={4}>
        <Card><CardBody>
          <CardHeader title="Waiting for approval" right={drafts.length > 0 ? <Badge tone="warning" label={drafts.length} /> : undefined} />
          {drafts.length === 0 && <p className="text-sm muted mb-16">Nothing to approve.</p>}
          {drafts.length > 0 && (
            <div className="rt-drafts">
              {drafts.map((r) => (
                <div key={r.id} className="panel" style={{ padding: 14 }}>
                  <div className="text-sm fw-600">{r.model_family}</div>
                  <div className="text-xs muted">From the recipe agent · {r.source_ref}</div>
                  {admin ? (
                    <Row gap={8} wrap className="mt-12">
                      <Tooltip title="Adds it to the recipe library for good">
                        <Button size="sm" variant="solid" disabled={act.isPending} onClick={() => act.mutate({ id: r.id, action: "approve" })}>Approve</Button>
                      </Tooltip>
                      <Button size="sm" disabled={act.isPending} onClick={() => act.mutate({ id: r.id, action: "reject" })}>Reject</Button>
                    </Row>
                  ) : <div className="text-xs muted mt-8">An admin can approve or reject it.</div>}
                </div>
              ))}
            </div>
          )}
          {act.isError && <Alert tone="error" className="mb-12">{(act.error as Error).message}</Alert>}
          <p className="text-sm muted">Agent candidates are tried automatically in jobs; only making them permanent needs approval.</p>
        </CardBody></Card>
      </Col>
    </Grid>
  );
}

================================================================================
FILE: frontend/src/pages/Models/SettingEffectsTab.tsx
================================================================================
// Models → What helped: what each speed-search change did in earlier jobs, per model family, GPU type and goal.
// The next job of the family tries what helped first and skips what was slower in 2+ jobs (and never helped).
import { useState } from "react";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, Dialog, Link, Loading, Table, Tooltip } from "../../ui";
import { api, get } from "../../api/client";
import { dateOnly } from "../../utils/format";
import { useMe } from "../../hooks/useAuth";

interface JobEffect { job_id: number; outcome: string; gain_pct: number | null; trial: number }
interface SettingEffect {
  model_family: string; gpu: string | null; goal: string; change_key: string; label: string;
  change: Record<string, unknown>; helped: number; same: number; hurt: number; failed: number;
  avg_gain_pct: number | null; jobs: JobEffect[]; status: string; last_at: string | null;
}

const GOALS: Record<string, string> = { tps_per_gpu: "throughput", ttft: "lowest TTFT", tpot: "lowest TPOT" };
const OUTCOME: Record<string, string> = { helped: "helped", same: "no change", hurt: "slower", failed: "failed" };

/** {"moe_runner_backend": "flashinfer_mxfp4", "dp": null} → "--moe-runner-backend flashinfer_mxfp4, no --dp" */
function changeText(c: Record<string, unknown>): string {
  return Object.entries(c).map(([k, v]) => {
    const env = k.startsWith("env:") ? k.slice(4) : null;
    if (env) return `${env}=${v}`;
    const flag = `--${k.replace(/_/g, "-")}`;
    return v === null ? `no ${flag}` : v === true ? flag : `${flag} ${v}`;
  }).join(", ");
}

/** The stored gain is "better by x%" for every goal (latency goals are negated). Said as what the engineer measures:
 *  "+13.5% tok/s" for throughput, "−13.5% TTFT p95" for a latency goal (lower latency = a minus). */
const gainText = (v: number | null, goal: string) => {
  if (v === null) return "—";
  const lat = goal === "ttft" ? "TTFT p95" : goal === "tpot" ? "TPOT p95" : null;
  const x = lat ? -v : v;
  const s = Math.abs(x).toFixed(1);
  return `${s === "0.0" ? "" : x > 0 ? "+" : "−"}${s}% ${lat ?? "tok/s"}`;
};

export default function SettingEffectsTab() {
  const qc = useQueryClient();
  const { data: me } = useMe();
  const { data, isLoading, error } = useQuery({ queryKey: ["setting-effects"], queryFn: () => get<SettingEffect[]>("/setting-effects") });
  const [confirm, setConfirm] = useState<SettingEffect | null>(null);
  const forget = useMutation({
    mutationFn: (e: SettingEffect) => {
      const q = new URLSearchParams({ model_family: e.model_family, goal: e.goal, ...(e.gpu ? { gpu: e.gpu } : {}) });
      return api(`/setting-effects/${encodeURIComponent(e.change_key)}?${q}`, { method: "DELETE" });
    },
    onSuccess: () => { setConfirm(null); qc.invalidateQueries({ queryKey: ["setting-effects"] }); },
  });
  const admin = me?.role === "admin";
  const rows = data ?? [];

  return (
    <div>
      <p className="text-sm muted md-intro">
        What each speed-search change did in earlier jobs, for a model family on a GPU type and goal. The change is
        compared with the best configuration at that moment: <b>helped</b> (at least 2.5% better), <b>slower</b>,
        no change, or failed (did not start, or failed the accuracy check). The next job of the same family, GPU and
        goal tries what helped first and skips what was slower in two or more jobs and never helped. A fresh search
        (job form → Advanced) ignores this list.
      </p>
      {isLoading && <Loading />}
      {error && <Alert tone="error">{(error as Error).message}</Alert>}
      {data && !rows.length && <Alert tone="info">Nothing learned yet: the list fills as jobs finish their speed search.</Alert>}
      {rows.length > 0 && (
        <Card>
          <Table dense>
            <thead>
              <tr><th>Change</th><th>Model · GPU · goal</th><th>Result per job</th><th className="right">Average</th>
                <th>Next job</th><th>Last</th>{admin && <th />}</tr>
            </thead>
            <tbody>
              {rows.map((e) => (
                <tr key={`${e.model_family}|${e.gpu}|${e.goal}|${e.change_key}`} className="tr-top">
                  <td style={{ minWidth: 240, maxWidth: 380 }}>
                    <div className="text-sm">{e.label}</div>
                    <div className="mono-sm muted">{changeText(e.change)}</div>
                  </td>
                  <td className="nowrap">{e.model_family} · {e.gpu ?? "unknown GPU"} · {GOALS[e.goal] ?? e.goal}</td>
                  <td style={{ minWidth: 200 }}>
                    {e.jobs.map((j) => (
                      <div key={j.job_id} className="text-sm">
                        <Link to={`/jobs/${j.job_id}`}>job #{j.job_id}</Link>
                        {` trial ${j.trial}: ${OUTCOME[j.outcome] ?? j.outcome}`}
                        {j.gain_pct !== null && <span className="nowrap">{` (${gainText(j.gain_pct, e.goal)})`}</span>}
                      </div>
                    ))}
                  </td>
                  <td className="right nowrap num">{gainText(e.avg_gain_pct, e.goal)}</td>
                  <td className="nowrap">
                    <Tooltip title={e.status === "tried first" ? "Helped in more jobs than it was slower"
                      : e.status === "skipped" ? "Slower in two or more jobs and never helped" : "Not enough evidence either way"}>
                      <Badge size="sm" label={e.status} variant={e.status === "normal order" ? "outline" : "soft"}
                        tone={e.status === "tried first" ? "success" : e.status === "skipped" ? "warning" : "neutral"} />
                    </Tooltip>
                  </td>
                  <td className="nowrap">{dateOnly(e.last_at)}</td>
                  {admin && <td><Button size="sm" onClick={() => setConfirm(e)}>Forget</Button></td>}
                </tr>
              ))}
            </tbody>
          </Table>
        </Card>
      )}
      <Dialog open={!!confirm} onClose={() => setConfirm(null)} title="Forget what this change did?"
        actions={<>
          <Button onClick={() => setConfirm(null)}>Cancel</Button>
          <Button variant="solid" disabled={forget.isPending} onClick={() => confirm && forget.mutate(confirm)}>Forget</Button>
        </>}>
        <div className="text-sm mb-8">{confirm?.label}</div>
        <div className="text-sm">
          The next {confirm?.model_family} job on {confirm?.gpu ?? "this GPU"} tries it in its normal order again.
          The jobs and their trials are kept; only this learned result is removed.
        </div>
        {forget.error && <Alert tone="error" className="mt-8">{(forget.error as Error).message}</Alert>}
      </Dialog>
    </div>
  );
}

================================================================================
FILE: frontend/src/pages/Recipes/RecipesPage.tsx
================================================================================
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, CardBody, CardHeader, Col, Grid, Loading, Row, Table } from "../../ui";
import { get, post } from "../../api/client";
import type { Recipe } from "../../api/jobs";
import { SourceChip } from "../../components/common/Chips";
import { dateTime } from "../../utils/format";
import { BookIcon } from "../../ui/icons";

/** Up to two letters for the family badge: "Llama-3.1" → "LL", "Kimi-K2" → "KK". */
const initials = (family: string) => {
  const words = family.replace(/[^A-Za-z0-9]+/g, " ").trim().split(" ");
  const two = words.length > 1 && /^[A-Za-z]/.test(words[1]) ? words[0][0] + words[1][0] : family.replace(/[^A-Za-z]/g, "").slice(0, 2);
  return two.toUpperCase() || "?";
};


export default function RecipesPage() {
  const qc = useQueryClient();
  const { data, isLoading, error } = useQuery({ queryKey: ["recipes"], queryFn: () => get<Recipe[]>("/recipes") });
  const act = useMutation({
    mutationFn: ({ id, action }: { id: number; action: "approve" | "reject" }) => post(`/recipes/${id}/${action}`),
    onSuccess: () => qc.invalidateQueries({ queryKey: ["recipes"] }),
  });
  if (isLoading) return <Loading />;
  if (error || !data) return <Alert tone="error">{(error as Error)?.message}</Alert>;
  const drafts = data.filter((r) => r.status === "draft");
  const library = data.filter((r) => r.status !== "draft");
  const cellTotal = library.reduce((n, r) => n + (r.cells ?? []).length, 0);
  const verifiedTotal = library.reduce((n, r) => n + (r.cells ?? []).filter((c) => c.verified).length, 0);

  return (
    <Grid className="recipes-page">
      <Col xs={12} lg={8}>
        <Card className="rt-card">
          <div className="rt-head">
            <span className="card-ico"><BookIcon size={18} /></span>
            <div className="grow minw0">
              <div className="rt-title">Serving recipes</div>
              <div className="text-xs muted">{library.length} {library.length === 1 ? "recipe" : "recipes"} · {verifiedTotal} of {cellTotal} setups verified on our GPU</div>
            </div>
          </div>
          <Table className="rt">
            <thead><tr><th>Model family</th><th>Source</th><th>Setups for our GPU</th><th>Image</th><th>Status</th><th className="right">Updated</th></tr></thead>
            <tbody>
              {library.map((r, i) => {
                const cells = r.cells ?? [];
                const ok = cells.filter((c) => c.verified).length;
                const pct = cells.length ? Math.round((ok / cells.length) * 100) : 0;
                const image = r.docker_images ? Object.values(r.docker_images)[0] : null;
                const [date, time] = dateTime(r.fetched_at).split(", ");
                return (
                  <tr key={r.id} className={r.status === "active" ? undefined : "is-off"} style={{ animationDelay: `${Math.min(i, 12) * 0.04}s` }}>
                    <td>
                      <div className="rt-fam">
                        <span className="rt-mono">{initials(r.model_family)}</span>
                        <div className="minw0">
                          <div className="rt-name truncate" title={r.model_family}>{r.model_family}</div>
                          <div className="rt-sub truncate" title={r.source_ref ?? ""}>{r.source_ref ?? "no source file"}</div>
                        </div>
                      </div>
                    </td>
                    <td><SourceChip source={r.source} /></td>
                    <td>
                      <div className="rt-meter" title={`${ok} of ${cells.length} setups verified`}>
                        <div className="rt-meter-t"><b className="num">{ok}</b><span>/ {cells.length} verified</span></div>
                        <div className="rt-track"><i style={{ width: `${pct}%` }} /></div>
                      </div>
                    </td>
                    <td><span className={image ? "rt-image" : "rt-image is-default"} title={image ?? "default image"}>{image ?? "default"}</span></td>
                    <td><Badge tone={r.status === "active" ? "success" : r.status === "rejected" ? "error" : "neutral"} label={r.status} /></td>
                    <td className="right"><div className="rt-date">{date}</div>{time && <div className="rt-sub">{time}</div>}</td>
                  </tr>
                );
              })}
              {library.length === 0 && (
                <tr><td colSpan={6} className="tc muted" style={{ padding: 32 }}>No recipes yet. They arrive from the SGLang cookbook when a job is created.</td></tr>
              )}
            </tbody>
          </Table>
        </Card>
        <p className="text-sm muted mt-12">
          Recipes come from the SGLang cookbook data files (refreshed when a job is created) and from approved recipe-agent finds.
        </p>
      </Col>
      <Col xs={12} lg={4}>
        <Card><CardBody>
          <CardHeader title="Waiting for approval" right={drafts.length > 0 ? <Badge tone="warning" label={drafts.length} /> : undefined} />
          {drafts.length === 0 && <p className="text-sm muted mb-16">Nothing to approve.</p>}
          {drafts.length > 0 && (
            <div className="rt-drafts">
              {drafts.map((r) => (
                <div key={r.id} className="panel" style={{ padding: 14 }}>
                  <div className="text-sm fw-600">{r.model_family}</div>
                  <div className="text-xs muted">From the recipe agent · {r.source_ref}</div>
                  <Row gap={8} wrap className="mt-12">
                    <Button size="sm" variant="solid" disabled={act.isPending} onClick={() => act.mutate({ id: r.id, action: "approve" })}>Approve — make permanent</Button>
                    <Button size="sm" disabled={act.isPending} onClick={() => act.mutate({ id: r.id, action: "reject" })}>Reject</Button>
                  </Row>
                </div>
              ))}
            </div>
          )}
          {act.isError && <Alert tone="error" className="mb-12">{(act.error as Error).message}</Alert>}
          <p className="text-sm muted">Agent candidates are tried automatically in jobs; only making them permanent needs approval.</p>
        </CardBody></Card>
      </Col>
    </Grid>
  );
}

================================================================================
FILE: frontend/src/pages/Reports/ReportsPage.tsx
================================================================================
import { useState } from "react";
import { useQuery } from "@tanstack/react-query";
import { Alert, Button, ButtonGroup, Card, Empty, Loading, Table, Tabs } from "../../ui";
import { DocumentIcon, DownloadIcon } from "../../ui/icons";
import { get } from "../../api/client";
import type { Report } from "../../api/jobs";
import { dateOnly } from "../../utils/format";

const FORMATS = [["xlsx", "Excel"], ["md", "Markdown"], ["csv", "CSV"], ["json", "JSON"]] as const;

/** Day of the month for the badge ("03"), from the report's start date. */
const day = (iso: string) => { const d = new Date(iso); return Number.isNaN(d.getTime()) ? "–" : String(d.getDate()).padStart(2, "0"); };

export default function ReportsPage() {
  const [type, setType] = useState<"daily" | "weekly">("daily");
  const { data, isLoading, error } = useQuery({ queryKey: ["reports", type], queryFn: () => get<Report[]>(`/reports?type=${type}`) });
  return (
    <div>
      <Tabs value={type} onChange={setType}
        items={[{ value: "daily", label: "Daily reports" }, { value: "weekly", label: "Weekly reports" }]} />
      {isLoading && <Loading />}
      {error && <Alert tone="error">{(error as Error).message}</Alert>}
      {data && data.length === 0 && <Empty>No {type} reports yet — the first one is created at the scheduled time.</Empty>}
      {data && data.length > 0 && (
        <Card className="rt-card">
          <div className="rt-head">
            <span className="card-ico"><DocumentIcon size={18} /></span>
            <div className="grow minw0">
              <div className="rt-title">{type === "daily" ? "Daily reports" : "Weekly reports"}</div>
              <div className="text-xs muted">{data.length} {data.length === 1 ? "report" : "reports"} · download any of them as Excel, Markdown, CSV or JSON</div>
            </div>
          </div>
          <Table className="rt">
            <thead><tr><th>Report</th><th>Summary</th><th className="right">Download</th></tr></thead>
            <tbody>
              {data.map((r, i) => {
                const metrics = r.summary?.metrics ?? [];
                return (
                  <tr key={r.id} style={{ animationDelay: `${Math.min(i, 12) * 0.04}s` }}>
                    <td>
                      <div className="rt-fam">
                        <span className={type === "daily" ? "rt-mono" : "rt-mono sky"} title={dateOnly(r.period_start)}>{type === "daily" ? day(r.period_start) : "W"}</span>
                        <div className="minw0">
                          <div className="rt-name nowrap">{type === "daily" ? dateOnly(r.period_start) : `${dateOnly(r.period_start)} – ${dateOnly(r.period_end)}`}</div>
                          <div className="rt-sub">{type === "daily" ? "Daily report" : "Weekly report"}</div>
                        </div>
                      </div>
                    </td>
                    <td style={{ minWidth: 260 }}>
                      {metrics.length === 0 ? <span className="faint">—</span> : (
                        <div className="rt-chips">
                          {metrics.map((m) => (
                            <span key={m.name} className="rt-chip"
                              title={m.target ? `${m.name}: ${m.value} (target ${m.target})` : `${m.name}: ${m.value}`}>
                              {m.name} <b>{m.value}</b>
                            </span>
                          ))}
                        </div>
                      )}
                    </td>
                    <td className="right nowrap">
                      {/* one compact row of download buttons */}
                      <ButtonGroup>
                        {FORMATS.map(([f, l], k) => (
                          <Button key={f} size="sm" variant="outline" href={`/api/reports/${r.id}/download?format=${f}`}
                            startIcon={k === 0 ? <DownloadIcon size={14} /> : undefined}>{l}</Button>
                        ))}
                      </ButtonGroup>
                    </td>
                  </tr>
                );
              })}
            </tbody>
          </Table>
        </Card>
      )}
      {type === "weekly" && (
        <p className="text-sm muted mt-16">
          Weekly report: the 5 utilization metrics (GPU utilization %, MFU %, daily tokens, models validated / month, job completion %), the run log of the week and next week's queue plan.
        </p>
      )}
    </div>
  );
}

================================================================================
FILE: frontend/src/pages/Settings/ReadingCheckPanel.tsx
================================================================================
// Settings → Recipe agent: the reading test. Real pages the agent read, each with the settings a correct reading
// must give; the agent's LLM reads them with the agent's own prompt and gets a score.
import { useState } from "react";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, CardBody, Row, UrlLink, Spacer, Spinner } from "../../ui";
import { CancelIcon, CheckCircleIcon, ExpandLessIcon, ExpandMoreIcon } from "../../ui/icons";
import { get, post } from "../../api/client";
import { dateTime, num } from "../../utils/format";
import { useMe } from "../../hooks/useAuth";

interface CaseResult {
  name: string; about: string; url: string; title: string; expect_nothing: boolean;
  expected: { setting: string; found: boolean }[]; found: number; unexpected: number;
  suggestions: string[]; no_quote: string[]; passed: boolean; error?: string; seconds: number; tokens?: number | null;
}
interface ReadingResult {
  checked_at: string; llm_model: string | null; version: string; seconds: number; cases: CaseResult[];
  expected: number; found: number; pages: number; pages_passed: number; unexpected: number; no_quote: number;
  errors: number;
}
interface ReadingOut {
  result: ReadingResult | null; out_of_date: string | null; pages: number; llm_set: boolean; enabled: boolean;
}

export default function ReadingCheckPanel() {
  const qc = useQueryClient();
  const { data: me } = useMe();
  const { data } = useQuery({ queryKey: ["agent-reading"], queryFn: () => get<ReadingOut>("/agent/reading-check") });
  const run = useMutation({
    mutationFn: () => post<ReadingOut>("/agent/reading-check"),
    onSuccess: (d) => qc.setQueryData(["agent-reading"], d),
  });
  const r = data?.result ?? null;
  const admin = me?.role === "admin";

  return (
    <Card className="mt-16"><CardBody>
      <Row gap={8} wrap>
        <div className="card-title">Reading test</div>
        {/* no page answered = nothing measured: not a score of 0 */}
        {r && (r.errors >= r.pages && r.pages > 0
          ? <Badge tone="error" label="Not measured: the LLM could not be reached" />
          : <Badge tone={r.found === r.expected && !r.unexpected && !r.errors ? "success" : "warning"}
              label={`${r.found} of ${r.expected} settings found${r.errors ? ` · ${r.errors} page${r.errors === 1 ? "" : "s"} unanswered` : ""}`} />)}
        <Spacer />
        {admin && (
          <Button size="sm" variant="outline" disabled={run.isPending || !data?.llm_set}
            startIcon={run.isPending ? <Spinner size={14} /> : undefined} onClick={() => run.mutate()}>
            {run.isPending ? `Reading ${data?.pages ?? ""} pages…` : "Run reading test"}
          </Button>
        )}
      </Row>
      <p className="text-sm muted mt-8">
        {data?.pages ?? "Some"} real pages the agent has read, each with the settings a correct reading must give (or
        none, for a page with nothing to use). The agent's LLM reads them with the agent's own prompt. It runs by itself
        when the LLM model or the agent's prompt changes; a low score means the agent will miss settings on real pages.
      </p>
      {run.error && <Alert tone="error" className="mt-8">{(run.error as Error).message}</Alert>}
      {data && !data.llm_set && <Alert tone="info" className="mt-8">Set the LLM's model name and URL above to run the test.</Alert>}
      {data?.out_of_date && r && (
        <Alert tone="warning" className="mt-8">
          This result is out of date: {data.out_of_date}. {admin ? "Run the test again" : "The worker runs it again within the hour"}.
        </Alert>
      )}
      {!r && data?.llm_set && !run.isPending && (
        <p className="text-sm mt-8">Not run yet. The worker runs it within the hour{admin ? ", or run it now" : ""}.</p>
      )}
      {r && (
        <>
          <p className="text-sm mt-8">{summary(r)} · LLM {r.llm_model ?? "?"} · {dateTime(r.checked_at)} · took {num(r.seconds)} s</p>
          <div className="panel mt-8" style={{ overflow: "hidden" }}>
            {r.cases.map((c, i) => <CaseRow key={c.name} c={c} last={i === r.cases.length - 1} />)}
          </div>
        </>
      )}
    </CardBody></Card>
  );
}

function summary(r: ReadingResult): string {
  if (r.pages > 0 && r.errors >= r.pages) return `The LLM could not answer any of the ${r.pages} pages, so nothing was measured`;
  const parts = [`${r.pages_passed} of ${r.pages} pages read correctly`];
  if (r.unexpected) parts.push(`${r.unexpected} suggestion${r.unexpected === 1 ? "" : "s"} on pages with nothing to use`);
  if (r.no_quote) parts.push(`${r.no_quote} without a quote from the page`);
  if (r.errors) parts.push(`${r.errors} page${r.errors === 1 ? "" : "s"} the LLM could not answer`);
  return parts.join(" · ");
}

function CaseRow({ c, last }: { c: CaseResult; last: boolean }) {
  const [open, setOpen] = useState(false);
  const result = c.error ? "LLM error" : c.expect_nothing ? (c.unexpected ? `${c.unexpected} unexpected` : "Nothing, as expected")
    : `${c.found} of ${c.expected.length} found`;
  return (
    <div style={{ borderBottom: last ? 0 : "1px solid var(--border)" }}>
      <button type="button" className="rc-case" onClick={() => setOpen((v) => !v)} aria-expanded={open}>
        <span className={c.passed ? "c-success" : "c-error"}>{c.passed ? <CheckCircleIcon size={16} /> : <CancelIcon size={16} />}</span>
        <span className="grow truncate text-sm" style={{ textAlign: "left" }}>{c.about}</span>
        <span className={c.passed ? "text-sm c-success nowrap" : "text-sm muted nowrap"}>{result}</span>
        {open ? <ExpandLessIcon size={16} /> : <ExpandMoreIcon size={16} />}
      </button>
      {open && (
        <div className="collapse-in" style={{ padding: "0 12px 12px 40px" }}>
          {c.error && <Alert tone="warning" className="mb-8">{c.error}</Alert>}
          {c.expected.length > 0 && (
            <Row gap={6} wrap className="mb-8">
              {c.expected.map((e) => (
                <Badge key={e.setting} size="sm" variant="outline" mono tone={e.found ? "success" : "error"}
                  label={<>{e.found ? "✓" : "✗"} {e.setting}</>} />
              ))}
            </Row>
          )}
          <div className="text-sm muted">{c.suggestions.length ? `The LLM suggested (${c.suggestions.length}):` : "The LLM suggested nothing."}</div>
          {c.suggestions.map((s, i) => (
            <div key={i} className="mono-sm" style={{ wordBreak: "break-all", margin: "2px 0" }}>
              {s}{c.no_quote.includes(s) && <span className="text-xs c-warning"> · its quote is not on the page</span>}
            </div>
          ))}
          <div className="text-xs muted mt-8" style={{ wordBreak: "break-all" }}>
            {c.title} · {num(c.seconds, 1)} s{c.tokens ? ` · ${num(c.tokens / 1000, 1)}k tokens` : ""} ·{" "}
            <UrlLink href={c.url} />
          </div>
        </div>
      )}
    </div>
  );
}

================================================================================
FILE: frontend/src/pages/Settings/SectionForm.tsx
================================================================================
import { useEffect, useState } from "react";
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { Alert, Button, Card, CardBody, Col, Grid, LinkButton, Select, Switch, TextField } from "../../ui";
import { put } from "../../api/client";
import type { SettingsSection } from "../../api/types";
import type { FieldDef, SectionDef } from "./sections";
import { useMe } from "../../hooks/useAuth";

const PRECISIONS = ["fp4", "fp8", "bf16"];
/** A saved secret the user asked to remove: sent as "" on Save (the server then forgets it). */
const REMOVE = Symbol("remove");

function toForm(def: SectionDef, data: SettingsSection): Record<string, unknown> {
  const out: Record<string, unknown> = {};
  for (const f of def.fields) {
    const v = data[f.key];
    if (f.type === "intlist") out[f.key] = Array.isArray(v) ? v.join(", ") : "";
    else if (f.type === "secret") out[f.key] = "";            // never prefilled
    else if (f.type === "tflops") out[f.key] = { ...(v as Record<string, number> | undefined) };
    else out[f.key] = v ?? "";
  }
  return out;
}

function fromForm(def: SectionDef, form: Record<string, unknown>): { body: Record<string, unknown>; error?: string } {
  const body: Record<string, unknown> = {};
  for (const f of def.fields) {
    const v = form[f.key];
    if (f.type === "number") {
      if (v === "" || v === null || v === undefined) { body[f.key] = null; continue; }
      const n = Number(v);
      if (Number.isNaN(n)) return { body, error: `${f.label}: enter a number` };
      body[f.key] = n;
    } else if (f.type === "intlist") {
      const parts = String(v).split(",").map((s) => s.trim()).filter(Boolean);
      const nums = parts.map(Number);
      if (!nums.length || nums.some((n) => !Number.isInteger(n) || n <= 0)) return { body, error: `${f.label}: use whole numbers like 1, 16, 64` };
      body[f.key] = nums;
    } else if (f.type === "secret") {
      if (v === REMOVE) body[f.key] = "";                      // remove the saved value
      else if (v) body[f.key] = v;                             // empty = keep current
    } else if (f.type === "tflops") {
      const entries = Object.entries((v as Record<string, unknown>) ?? {}).filter(([, x]) => x !== "" && x !== null);
      const obj: Record<string, number> = {};
      for (const [k, x] of entries) {
        const n = Number(x);
        if (Number.isNaN(n) || n <= 0) return { body, error: `${f.label} (${k}): enter a positive number` };
        obj[k] = n;
      }
      body[f.key] = obj;
    } else body[f.key] = v;
  }
  return { body };
}

function Field({ f, value, current, onChange }: { f: FieldDef; value: unknown; current: unknown; onChange: (v: unknown) => void }) {
  if (f.type === "bool") {
    return (
      <div className="panel" style={{ padding: "10px 12px", marginTop: 22 }}>
        <Switch checked={Boolean(value)} onChange={(e) => onChange(e.target.checked)} label={f.label} />
        {f.hint && <div className="field-help mt-4">{f.hint}</div>}
      </div>
    );
  }
  if (f.type === "select") {
    return (
      <Select label={f.label} value={String(value ?? "")} onChange={(e) => onChange(e.target.value)} helperText={f.hint}
        options={f.options!.map((o) => ({ value: o.value, label: o.label }))} />
    );
  }
  if (f.type === "tflops") {
    const obj = (value as Record<string, unknown>) ?? {};
    return (
      <div>
        <div className="field-label mb-8">{f.label}</div>
        <Grid gap={10}>
          {PRECISIONS.map((p) => (
            <Col xs={4} key={p}>
              <TextField label={p.toUpperCase()} value={String(obj[p] ?? "")} onChange={(e) => onChange({ ...obj, [p]: e.target.value })} inputMode="decimal" />
            </Col>
          ))}
        </Grid>
        {f.hint && <div className="field-help mt-8">{f.hint}</div>}
      </div>
    );
  }
  if (f.type === "secret") return <SecretField f={f} value={value} saved={current === "set"} onChange={onChange} />;
  return (
    <TextField label={f.label} value={String(value ?? "")} type="text"
      inputMode={f.type === "number" ? "decimal" : undefined}
      helperText={f.hint} onChange={(e) => onChange(e.target.value)} autoComplete="off" />
  );
}

/** A password-style field whose saved value is never sent back: the status line says whether one is saved. */
function SecretField({ f, value, saved, onChange }: { f: FieldDef; value: unknown; saved: boolean; onChange: (v: unknown) => void }) {
  const removing = value === REMOVE;
  const typed = typeof value === "string" && value !== "" && !removing;
  let status: React.ReactNode;
  if (removing) status = <>Will be removed when you click Save · <LinkButton onClick={() => onChange("")}>Undo</LinkButton></>;
  else if (typed) status = saved ? "Replaces the saved value when you click Save" : "Saved when you click Save";
  else if (saved) status = <><span className="c-success fw-600">✓ Saved</span> (hidden for safety; type to replace) · <LinkButton onClick={() => onChange(REMOVE)}>Remove</LinkButton></>;
  else status = "Not set";
  return (
    <TextField label={f.label} value={removing ? "" : (value as string) ?? ""} type="password" disabled={removing}
      placeholder={saved && !removing ? "••••••••••••" : ""}
      onChange={(e) => onChange(e.target.value)} autoComplete="new-password"
      helperText={<>{status}{f.hint ? <span className="block">{f.hint}</span> : null}</>} />
  );
}

export default function SectionForm({ def, data }: { def: SectionDef; data: SettingsSection }) {
  const qc = useQueryClient();
  const admin = useMe().data?.role === "admin";   // the API saves only for admins: others see the values read-only
  const [form, setForm] = useState(() => toForm(def, data));
  const [localError, setLocalError] = useState<string>();
  useEffect(() => setForm(toForm(def, data)), [def, data]);

  const save = useMutation({
    mutationFn: (body: Record<string, unknown>) => put<SettingsSection>(`/settings/${def.key}`, body),
    onSuccess: (fresh) => {
      qc.setQueryData(["settings"], (old: Record<string, SettingsSection> | undefined) => ({ ...(old ?? {}), [def.key]: fresh }));
    },
  });

  const onSave = () => {
    const { body, error } = fromForm(def, form);
    setLocalError(error);
    if (!error) save.mutate(body);
  };

  return (
    <Card>
      <CardBody>
        <p className="text-sm muted mb-24" style={{ maxWidth: 760 }}>{def.intro}</p>
        <Grid gap={20} aria-disabled={!admin || undefined} style={admin ? undefined : { pointerEvents: "none" }}>
          {def.fields.map((f) => (
            <Col xs={12} sm={f.type === "tflops" ? 12 : 6} md={f.type === "tflops" ? 8 : 4} key={f.key}>
              <Field f={f} value={form[f.key]} current={data[f.key]} onChange={(v) => { setForm((s) => ({ ...s, [f.key]: v })); setLocalError(undefined); }} />
            </Col>
          ))}
        </Grid>
        {localError && <Alert tone="error" className="mt-16">{localError}</Alert>}
        {save.isError && <Alert tone="error" className="mt-16">{(save.error as Error).message}</Alert>}
        {save.isSuccess && !save.isPending && <Alert tone="success" className="mt-16">Saved.</Alert>}
        {admin && <>
          <div className="divider" style={{ marginTop: 24 }} />
          <Button variant="solid" onClick={onSave} disabled={save.isPending}>{save.isPending ? "Saving…" : "Save changes"}</Button>
        </>}
      </CardBody>
    </Card>
  );
}

================================================================================
FILE: frontend/src/pages/Settings/ServersPanel.tsx
================================================================================
import { useEffect, useState } from "react";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, CardBody, Col, Collapse, Grid, Loading, Radio, Row, Select, Spacer, Spinner, Table, TextField } from "../../ui";
import { ServerIcon } from "../../ui/icons";
import { get, post, put } from "../../api/client";
import type { AllSettings, Server, ServerFields, SettingsSection, Task } from "../../api/types";
import { dateTime, serverLabel } from "../../utils/format";
import { useMe } from "../../hooks/useAuth";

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
  // a saved server shows its check summary; its connection fields and images open on demand (a new one is open)
  const [open, setOpen] = useState(!server);
  const admin = useMe().data?.role === "admin";   // adding, saving and testing servers is admin-only in the API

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
      if (task.status !== "done") throw new Error("No answer from the worker. Is the worker container running?");
      return task;
    },
    onSettled: () => qc.invalidateQueries({ queryKey: ["servers"] }),
  });

  const images = (server?.last_check?.images ?? []).filter((i) => i.sglang);
  const fields: [keyof ServerFields, string, string?][] = [
    ["name", "Name"], ["host", "Host / IP"], ["ssh_port", "SSH port"], ["ssh_user", "SSH user"],
    ["ssh_key_name", "SSH key file name", "File inside the worker's key folder"], ["allowed_gpus", "Allowed GPUs", "GPUs jobs may use, e.g. 0-7 or 0,1. The utilization metric counts only these"],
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
            <Button onClick={() => setOpen((o) => !o)} aria-expanded={open}>{open ? "Hide settings" : admin ? "Edit settings" : "Show settings"}</Button>
          )}
          {server && admin && (
            <Button variant="outline" onClick={() => test.mutate()} disabled={test.isPending}
              startIcon={test.isPending ? <Spinner size={14} /> : undefined}>
              {test.isPending ? "Testing…" : "Test connection"}
            </Button>
          )}
        </Row>
        {server && <div className={open ? "mb-16" : undefined}><CheckSummary server={server} /></div>}
        {test.isError && <Alert tone="error" className={open ? "mt-16 mb-16" : "mt-16"}>{(test.error as Error).message}</Alert>}
        <Collapse open={open}>

        <Grid gap={18} aria-disabled={!admin || undefined} style={admin ? undefined : { pointerEvents: "none" }}>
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
              <div className="panel" style={admin ? { overflow: "hidden" } : { overflow: "hidden", pointerEvents: "none" }} aria-disabled={!admin || undefined}>
                <Table dense>
                  <thead><tr><th style={{ width: 70 }}>Default</th><th>Image</th><th className="right">Size</th><th>Use for model family</th></tr></thead>
                  <tbody>
                    {images.map((img) => {
                      const family = Object.entries(form.image_map ?? {}).find(([, t]) => t === img.tag)?.[0] ?? "";
                      return (
                        <tr key={img.tag}>
                          <td><Radio checked={form.default_image === img.tag} onChange={() => set("default_image", img.tag)} aria-label={`default image ${img.tag}`} /></td>
                          <td className="mono">{img.tag}</td>
                          <td className="muted right nowrap">{String(img.size ?? "").replace(/^([\d.]+)\s*([kKMGT]?B)$/, "$1 $2")}</td>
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
        {admin && <>
          <div className="divider" style={{ marginTop: 24 }} />
          <Button variant="solid" onClick={() => save.mutate()} disabled={save.isPending}>{save.isPending ? "Saving…" : server ? "Save changes" : "Add server"}</Button>
        </>}
        </Collapse>
      </CardBody>
    </Card>
  );
}

const CHECK_MINUTES = [2, 4, 6, 8, 10];

function AutoCheckInterval() {
  const qc = useQueryClient();
  const admin = useMe().data?.role === "admin";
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
          disabled={save.isPending || !admin} onChange={(e) => save.mutate(Number(e.target.value))}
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
  const admin = useMe().data?.role === "admin";
  if (isLoading) return <Loading />;
  if (error) return <Alert tone="error">{(error as Error).message}</Alert>;
  return (
    <div>
      <AutoCheckInterval />
      {(data ?? []).map((s) => <ServerCard key={s.id} server={s} onSaved={() => undefined} />)}
      {adding ? <ServerCard onSaved={() => setAdding(false)} /> : admin && <Button variant="outline" onClick={() => setAdding(true)}>+ Add GPU server</Button>}
    </div>
  );
}

================================================================================
FILE: frontend/src/pages/Settings/SettingsPage.tsx
================================================================================
import { useState } from "react";
import { useSearchParams } from "react-router-dom";
import { useQuery } from "@tanstack/react-query";
import { Alert, Loading, Tabs } from "../../ui";
import { get } from "../../api/client";
import type { AllSettings } from "../../api/types";
import { SECTIONS } from "./sections";
import SectionForm from "./SectionForm";
import ServersPanel from "./ServersPanel";
import ReadingCheckPanel from "./ReadingCheckPanel";
import { useMe } from "../../hooks/useAuth";

export default function SettingsPage() {
  const [params] = useSearchParams();               // /settings?tab=agent opens a section directly
  const [tab, setTab] = useState(() => {
    const t = params.get("tab");
    return t && SECTIONS.some((s) => s.key === t) ? t : "servers";
  });
  const { data, isLoading, error } = useQuery({ queryKey: ["settings"], queryFn: () => get<AllSettings>("/settings") });
  const section = SECTIONS.find((s) => s.key === tab);
  const { data: me } = useMe();

  return (
    <div>
      <Tabs value={tab} onChange={setTab}
        items={[{ value: "servers", label: "GPU servers" }, ...SECTIONS.map((s) => ({ value: s.key, label: s.label }))]} />
      {me && me.role !== "admin" && (
        <Alert tone="info" className="mb-16">View only: only an admin can change settings or servers.</Alert>
      )}
      {tab === "servers" && <ServersPanel />}
      {section && isLoading && <Loading />}
      {section && error && <Alert tone="error">{(error as Error).message}</Alert>}
      {section && data && <SectionForm def={section} data={data[section.key] ?? {}} />}
      {tab === "agent" && <ReadingCheckPanel />}
      <p className="text-xs muted mt-16">
        Every change is saved with who and when; each job keeps a copy of the settings it used.
      </p>
    </div>
  );
}

================================================================================
FILE: frontend/src/pages/Settings/sections.ts
================================================================================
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
      { key: "quick_screen", label: "Quick check first", type: "bool", hint: "A speed-search trial measures the other user counts only when it beats the best at the goal's user count (within measurement noise)" },
      { key: "max_hours", label: "Safety cap (hours)", type: "number" },
      { key: "max_trials", label: "Safety cap (trials)", type: "number" },
      { key: "stability_minutes", label: "Stability test (minutes)", type: "number" },
      { key: "default_goal", label: "Default goal", type: "select", options: [
        { value: "tps_per_gpu", label: "Highest throughput (tok/s per GPU)" }, { value: "ttft", label: "Lowest TTFT p95 (time to first token)" }, { value: "tpot", label: "Lowest TPOT p95 (time per output token)" }], hint: "Starting value on the Submit page; also used by jobs files and API calls that leave it out" },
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
    key: "profile_checks", label: "Model profiles",
    intro: "Every model profile is compared with Hugging Face, OpenRouter and SGLang's issues. Copied facts (a new prompt-file version, the OpenRouter provider count) are applied by themselves; a change to what the accuracy test sends waits for Accept or Keep current on the Models page. Jobs never wait for a check.",
    fields: [
      { key: "enabled", label: "Automatic profile checks", type: "bool" },
      { key: "check_every_hours", label: "Check every", type: "select", options: [
        { value: "6", label: "6 hours" }, { value: "12", label: "12 hours" }, { value: "24", label: "24 hours (daily)" }, { value: "48", label: "48 hours" }],
        hint: "A check that could not reach a source is tried again after an hour." },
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
      { key: "peak_tflops", label: "GPU peak TFLOPS per GPU (for MFU)", type: "tflops", hint: "Dense (not sparse) tensor TFLOPS from NVIDIA's data sheet. MFU uses the BF16 value; H100, H200 and A100 are known automatically; for B200 / B300 enter it here." },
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
    ],
  },
];

================================================================================
FILE: frontend/src/pages/Trials/TrialDetailPage.tsx
================================================================================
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
import { ApiError, get } from "../../api/client";
import AgentSource, { reasonWithoutUrl } from "../../components/common/AgentSource";
import type { TrialDetail } from "../../api/jobs";
import { SourceChip, StatusChip } from "../../components/common/Chips";
import {
  C, ChartLegend, ChartTitle, StatRow, StatTile, TipBox, niceRange, yScale, pctChange, tickFormat, signed, timeTicks, useAxis,
  useFirstAnimation, usersAxis, type Tone,
} from "../../components/common/chartKit";
import { copyText, accPct, dec, decText, ms, num } from "../../utils/format";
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
  // a 422 here means the address has no valid number (e.g. /trials/abc): for the reader that is "not found"
  if (error || !t) return <Alert tone="error">{error && !(error instanceof ApiError && error.status === 422) ? (error as Error).message : "Trial not found"}</Alert>;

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
          {t.agent_source && <div className="mt-4"><span className="text-xs muted">Idea found by the recipe agent on:</span>
            <AgentSource s={t.agent_source} maxWidth="none" /></div>}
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
  const r = reasonWithoutUrl(t.planner_reason, t.agent_source);
  if (t.phase === "stability") {
    const m = /(\d+)-min stability test of trial (\d+)/.exec(r);
    const users = /(?:@ c|at )(\d+)/.exec(String(t.stability?.["Duration"] ?? ""))?.[1] ?? t.series[0]?.concurrency ?? 64;
    if (m) return `${m[1]} minutes at ${users} users on the winning config (trial ${m[2]}), then the final full GSM8K.`;
  }
  if (t.phase === "retest") return `${r}: the same config launched again, to check its speed number is real.`;
  if (t.phase === "baseline") return `${r}: the reference accuracy every faster config is compared with.`;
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
      valueTone={String(st["Result"]) === "pass" ? "good" : "bad"} note={decText(String(st["Duration"] ?? ""))} />);
    tiles.push(<StatTile key="drift" label="Speed drift" value={decText(String(st["TPS drift"]))}
      tone={Math.abs(drift) > 10 ? "bad" : "good"} note={Math.abs(drift) > 10 ? "limit ±10%" : "steady (limit ±10%)"} />);
    tiles.push(<StatTile key="err" label="Errors / crashes" value={String(errors)} tone={errors ? "bad" : "good"}
      note={errors ? "must be 0" : "none"} />);
    tiles.push(<StatTile key="mem" label="GPU memory growth" value={decText(String(st["GPU memory growth"]))}
      tone={mem >= 4 ? "bad" : "good"} note={mem >= 4 ? "limit under 4 GB" : "no leak (limit 4 GB)"} />);
    if (!Number.isNaN(ratio))
      tiles.push(<StatTile key="ttft" label="TTFT p95 end ÷ start" value={`${dec(ratio)}×`} tone={ratio > 1.2 ? "bad" : "good"}
        note="limit 1.2×" />);
  }
  if (t.benches.length) {
    const b = t.benches.find((x) => x.concurrency === 64) ?? t.benches[t.benches.length - 1];
    tiles.push(<StatTile key="tps" label={`tok/s per GPU · ${b.concurrency} users`} value={num(b.tps_per_gpu)} />);
    tiles.push(<StatTile key="ttftb" label={`TTFT p95 · ${b.concurrency} users`} value={ms(b.ttft_ms?.p95)} />);
    tiles.push(<StatTile key="tpot" label={`TPOT p95 · ${b.concurrency} users`} value={b.tpot_ms?.p95 !== undefined ? `${dec(b.tpot_ms.p95)} ms` : "—"} />);
    if (b.accept_length !== null) tiles.push(<StatTile key="acc" label="Speculative accept length" value={dec(b.accept_length)} />);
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
  // 4 equal round steps around the data, never uneven marks
  const yAxis = niceRange(Math.min(...vals), Math.max(...vals));
  const isMem = strip?.metric === "gpu_mem_used_gb";
  const stripPts = (strip?.points ?? []).map(([sec, v]) => ({ sec, v }));
  const stripTop = isMem ? Math.max(1, Math.ceil(Math.max(...stripPts.map((p) => p.v), 0) * 1.15 / 10) * 10) : 100;
  const maxSec = Math.max(...pts.map((p) => p.sec), ...stripPts.map((p) => p.sec), 0);
  const ticks = timeTicks(maxSec);   // even time marks (every 30 s, 1, 2, 5 … min): no odd last mark
  const xProps = { dataKey: "sec", type: "number" as const, domain: [0, Math.max(maxSec, ticks[ticks.length - 1] ?? 0)],
                   ticks, tickFormatter: mmss, tick: ax.tick, axisLine: false, tickLine: false };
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
          <YAxis domain={yAxis.domain} ticks={yAxis.ticks} interval={0} tick={ax.tick} axisLine={false} tickLine={false} width={56}
                 tickFormatter={tickFormat(yAxis.ticks)} />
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
    { key: "tps", title: "Throughput (tok/s per GPU)", sub: "higher is better", color: C.blue, fmt: (v: number) => num(v) },
    { key: "ttft", title: "Time to first token (TTFT, p95)", sub: "ms, lower is better", color: C.orange, fmt: (v: number) => dec(v) },
    { key: "tpot", title: "Time per output token (TPOT, p95)", sub: "ms, lower is better", color: C.violet, fmt: (v: number) => dec(v) },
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
                  <XAxis {...usersAxis(ax.tick)} />
                  <YAxis tick={ax.tick} axisLine={false} tickLine={false} width={52}
                         {...yScale(Math.max(0, ...rows.map((r) => Number(r[c.key] ?? 0))))} />
                  <Tooltip cursor={{ stroke: ax.c.grid }} content={({ active, payload }) => {
                    const p = active && payload?.length ? (payload[0].payload as Record<string, number>) : null;
                    return p ? <TipBox title={`${p.users} users at once`} lines={[`throughput ${num(p.tps)} tok/s per GPU`,
                      `TTFT p95 ${dec(p.ttft)} ms`, ...(p.tpot != null ? [`TPOT p95 ${dec(p.tpot)} ms`] : [])]} /> : null;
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
              <td className="right num">{dec(b.tpot_ms?.p50)} / {dec(b.tpot_ms?.p95)} ms</td>
              {hasAccept && <td className="right num">{dec(b.accept_length)}</td>}</tr>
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
          void copyText(command).then((ok) => { if (ok) { setCopied(true); setTimeout(() => setCopied(false), 1500); } });
        }}>{copied ? "Copied" : "Copy full command"}</Button>
      )} />
      <pre className="codebox dark" style={{ wordBreak: "break-all" }}>
        {command ? sglangLines(command) : "Not available: the trial did not start a server."}
      </pre>
      {logPath && <p className="text-xs muted mt-8">Server log: <span className="mono">{logPath}</span></p>}
    </CardBody></Card>
  );
}

================================================================================
FILE: frontend/src/styles/app.css
================================================================================
/* ==========================================================================
   Model Eval design system. Hand-written CSS over the small UI kit in src/ui.
   1. Tokens (light / dark)   2. Base   3. Layout & utilities   4. Components
   5. App shell   6. Page pieces   7. Logo
   Light tokens here; dark tokens and the light / dark switch live in theme-dark.css.
   ========================================================================== */

/* 1. Tokens ---------------------------------------------------------------- */
:root {
  color-scheme: light;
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
.url-full { font-weight: 500; overflow-wrap: anywhere; word-break: break-word; }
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

/* small info icon with a hover tooltip (stepper steps, "What happens next" list) */
.info-tip-anchor { vertical-align: -2px; margin-left: 4px; }
.info-tip {
  display: inline-grid; place-items: center; border-radius: 50%; color: var(--text-3); cursor: help; outline: none;
  transition: color 0.15s, box-shadow 0.15s;
}
.info-tip:hover, .info-tip:focus-visible { color: var(--primary); }
.info-tip:focus-visible { box-shadow: 0 0 0 3px var(--primary-soft); }
.step.is-error .info-tip { color: color-mix(in srgb, var(--error) 70%, transparent); }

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

/* Submit job → "What happens next": a vertical timeline in three stages, one icon tile per step */
.nx { --nx-line: color-mix(in srgb, var(--primary) 32%, var(--border)); }
.nx-stage + .nx-stage { margin-top: 4px; }
.nx-stage-label {
  position: relative; display: flex; align-items: center; gap: 10px; margin: 0 0 10px 46px;
  font-size: 10.5px; font-weight: 650; letter-spacing: 0.12em; text-transform: uppercase; color: var(--text-3);
}
.nx-stage-label::after { content: ""; flex: 1; height: 1px; background: linear-gradient(90deg, var(--border), transparent); }
/* the spine: one short segment under each tile, carried through the stage labels, ending at the last step */
.nx-stage-label::before, .nx-step::before {
  content: ""; position: absolute; width: 1.5px; border-radius: 2px; background: var(--nx-line);
}
.nx-stage-label::before { left: -30.75px; top: -6px; bottom: -10px; }
.nx-stage:first-child .nx-stage-label::before { display: none; }
.nx-step::before { left: 15.25px; top: 32px; bottom: 0; }
.nx-stage:last-child .nx-step:last-child::before { display: none; }
.nx-list { list-style: none; margin: 0; padding: 0; }
.nx-step { position: relative; display: flex; align-items: flex-start; gap: 14px; padding-bottom: 16px; }
.nx-ico {
  position: relative; z-index: 1; flex: none; width: 32px; height: 32px; border-radius: 10px; display: grid; place-items: center;
  color: var(--primary-ink); background: linear-gradient(160deg, var(--surface) 15%, var(--primary-soft));
  border: 1px solid color-mix(in srgb, var(--primary) 22%, var(--border));
  box-shadow: 0 0 0 4px var(--surface), 0 2px 6px -3px rgba(16, 185, 129, 0.45);
  transition: transform 0.2s var(--ease), box-shadow 0.2s var(--ease);
}
.nx-step:hover .nx-ico { transform: translateY(-1px); box-shadow: 0 0 0 4px var(--surface), 0 6px 14px -6px rgba(16, 185, 129, 0.55); }
.nx-step.is-final .nx-ico {
  color: var(--on-primary); background: var(--primary-grad); border-color: transparent;
  box-shadow: 0 0 0 4px var(--surface), 0 6px 14px -6px var(--btn-shadow);
}
.nx-body { min-width: 0; padding-top: 5px; }
.nx-title { display: flex; align-items: center; flex-wrap: wrap; font-size: 13.5px; font-weight: 600; line-height: 1.35; color: var(--text); }
.nx-num { font-family: var(--mono); font-size: 10.5px; font-weight: 500; color: var(--text-3); margin-right: 7px; letter-spacing: 0.02em; }
.nx-title .info-tip-anchor { vertical-align: 0; margin-left: 5px; }
.nx-desc { margin-top: 2px; font-size: 12.5px; line-height: 1.5; color: var(--text-2); overflow-wrap: anywhere; }
.nx-stage:last-child .nx-step:last-child { padding-bottom: 0; }
.nx-foot {
  display: flex; align-items: center; gap: 9px; margin-top: 18px; padding: 10px 12px; border-radius: 11px;
  font-size: 12.5px; color: var(--text-2); background: var(--surface-2); border: 1px solid var(--border);
}
.nx-foot .icon { color: var(--primary); }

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

================================================================================
FILE: frontend/src/styles/models.css
================================================================================
/* Pieces brought over from the latest Model Eval code (Models page, diffs, dialogs, agent sources),
   drawn with the app's own tokens so they follow light and dark mode. */

/* dialog */
.dialog-wrap { position: fixed; inset: 0; z-index: 1300; display: grid; place-items: center; padding: 16px; }
.dialog-backdrop { position: absolute; inset: 0; background: rgba(10, 12, 20, 0.45); backdrop-filter: blur(2px); animation: fadeIn .15s ease; }
.dialog {
  position: relative; width: 100%; background: var(--surface); color: var(--text);
  border: 1px solid var(--border); border-radius: var(--radius-lg); box-shadow: var(--shadow-lift, 0 20px 50px rgba(0,0,0,.25));
  max-height: calc(100vh - 32px); overflow: auto; animation: dialogIn .18s var(--ease, ease);
}
.dialog-title { font-weight: 700; font-size: 16px; padding: 18px 20px 6px; }
.dialog-body { padding: 6px 20px 14px; font-size: 13px; }
.dialog-actions { display: flex; justify-content: flex-end; gap: 8px; padding: 10px 20px 16px; }
@keyframes dialogIn { from { opacity: 0; transform: translateY(8px) scale(.98); } to { opacity: 1; transform: none; } }
@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

/* unified diff */
.diffview {
  margin: 8px 0 0; padding: 8px; overflow: auto; background: var(--surface-2); border: 1px solid var(--border);
  border-radius: var(--radius-sm); font-family: var(--mono); font-size: 12px; line-height: 1.5;
}
.diffview > span { display: block; padding: 0 4px; white-space: pre-wrap; word-break: break-all; color: var(--text); }
.diffview .dv-add { background: var(--success-soft); color: var(--success); }
.diffview .dv-del { background: var(--error-soft); color: var(--error); }
.diffview .dv-head { color: var(--text-3); }

/* agent source under a chip */
.agent-src { margin-top: 4px; }

/* top bar time zone */
.ph-tz { align-self: center; }

/* Models page */
.md-tabs { display: flex; align-items: center; gap: 12px; flex-wrap: wrap; margin-bottom: 16px; }
.md-tabs .tabs { margin-bottom: 0; }
.md-checked { margin-left: auto; display: inline-flex; align-items: center; gap: 6px; }
.md-intro { max-width: 900px; margin: 0 0 14px; }
.md-card { padding: 16px; margin-bottom: 12px; }
.md-ctitle { display: flex; align-items: center; gap: 8px; margin-bottom: 10px; color: var(--text-2); }
.md-ctitle b { color: var(--text); font-size: 13px; font-weight: 650; }
.md-ctitle .md-right { margin-left: auto; }
.md-kv { display: grid; grid-template-columns: 136px minmax(0, 1fr); gap: 6px 12px; font-size: 12.5px; }
.md-kv > .k { color: var(--text-3); }
.md-kv > .v { min-width: 0; overflow-wrap: anywhere; }
.md-kv ul { margin: 0; padding-left: 16px; }
.md-grid2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); column-gap: 12px; }

.md-list { padding: 6px; margin-bottom: 16px; }
.md-lrow { display: grid; grid-template-columns: minmax(0, 1.7fr) 110px minmax(0, 1.3fr); gap: 10px; align-items: center; padding: 8px 10px; border-radius: var(--radius-sm); }
.md-lhead { font-size: 11px; color: var(--text-3); padding-top: 4px; padding-bottom: 4px; }
.md-lrow.is-btn { cursor: pointer; transition: background .12s; }
.md-lrow.is-btn:hover { background: var(--hover); }
.md-lrow.is-sel, .md-lrow.is-sel:hover { background: var(--primary-soft); }
.md-state { display: flex; align-items: center; gap: 6px; font-size: 12.5px; min-width: 0; color: var(--text-3); }
.md-state.is-error { color: var(--error); }
.md-state.is-primary { color: var(--primary); }
.md-state .icon.ok { color: var(--success); }

.md-decision { border-color: var(--error-line); }
.md-decision-grid { display: grid; grid-template-columns: auto auto minmax(0, 1fr); gap: 6px 14px; margin-top: 8px; font-size: 12.5px; align-items: baseline; }
.md-before { font-family: var(--mono); color: var(--text-3); text-decoration: line-through; overflow-wrap: anywhere; }
.md-after { font-family: var(--mono); overflow-wrap: anywhere; }

.md-change { display: grid; grid-template-columns: 20px minmax(0, 1fr); gap: 10px; padding: 8px 12px; margin-bottom: 6px; border-radius: var(--radius-sm); }
.md-change.is-hl { background: var(--primary-soft); padding-top: 10px; padding-bottom: 10px; }
.md-change .md-ico { color: var(--text-3); padding-top: 2px; }
.md-change.is-hl .md-ico { color: var(--primary); }
.md-change-meta { margin-left: auto; font-size: 11px; color: var(--text-3); }

.md-verify { display: grid; grid-template-columns: 18px minmax(0, 1fr); gap: 8px; padding: 4px 0; font-size: 12.5px; color: var(--text-2); }
.md-verify .icon { color: var(--text-3); margin-top: 1px; }

/* recipes: expandable rows with every launch setting */
.rc-row { cursor: pointer; }
.rc-row.is-open > td { border-bottom-color: transparent; }
.rc-detail > td { background: var(--surface-2); }
.rc-cell { border: 1px solid var(--border); border-radius: var(--radius); padding: 10px; margin-bottom: 8px; background: var(--surface); }
.rc-cell pre { margin: 8px 0 0; }
.rc-img { display: flex; gap: 8px; align-items: center; }
.rc-img .k { width: 60px; color: var(--text-3); font-size: 12px; }

.mono-sm { font-family: var(--mono); font-size: 12px; word-break: break-word; }
.tr-top > td { vertical-align: top; }
.is-dim { opacity: .6; }

/* Settings → reading test rows */
.rc-case { display: flex; align-items: center; gap: 8px; width: 100%; padding: 9px 12px; background: none; border: 0;
  color: inherit; font: inherit; cursor: pointer; }
.rc-case:hover { background: var(--hover); }
.c-warning { color: var(--warning); }

/* GPU colour legend (dashboard) */
.gpu-legend { display: inline-flex; flex-wrap: wrap; gap: 4px 14px; align-items: center; font-size: 12px; color: var(--text-3); }
.gpu-legend-i { display: inline-flex; align-items: center; gap: 6px; }

/* dashboard: things that need a person */
.attn { margin-bottom: 16px; }
.attn-line { padding: 1px 0; }
.attn-ok { display: flex; align-items: center; gap: 6px; color: var(--success); margin-bottom: 14px; font-size: 13px; }

/* job header facts */
.job-facts { display: flex; flex-wrap: wrap; column-gap: 24px; row-gap: 6px; margin: 6px 0 4px; max-width: 100%; }
.job-facts > div { max-width: 100%; }

================================================================================
FILE: frontend/src/styles/rich.css
================================================================================
/* ==========================================================================
   Rich layer: depth, texture, motion and a living navigation.
   Loaded after app.css (see main.tsx) and refines it without replacing it.
   Colours stay Emerald mist (#10B981 → #0EA5E9); dark mode overrides live in theme-dark.css.
   1. Tokens & type   2. Canvas   3. Sidebar   4. Page header   5. Page motion
   6. Cards & controls   7. Jobs list   8. Small screens & reduced motion
   ========================================================================== */

/* 1. Tokens & type --------------------------------------------------------- */
:root {
  --font: "Segoe UI Variable Text", "Segoe UI", system-ui, -apple-system, Roboto, "Helvetica Neue", Arial, sans-serif;
  --font-display: "Segoe UI Variable Display", "Segoe UI", system-ui, -apple-system, Roboto, "Helvetica Neue", Arial, sans-serif;
  --grad-a-rgb: 16, 185, 129;
  --grad-b-rgb: 14, 165, 233;
  --hairline: rgba(18, 21, 40, 0.08);
  --edge: inset 0 1px 0 rgba(255, 255, 255, 0.9);
  --dot: rgba(18, 21, 40, 0.055);
  --lift-1: 0 1px 2px rgba(18, 21, 40, 0.05), 0 1px 1px rgba(18, 21, 40, 0.03);
  --lift-2: 0 1px 2px rgba(18, 21, 40, 0.04), 0 4px 10px -2px rgba(18, 21, 40, 0.06), 0 12px 28px -12px rgba(18, 21, 40, 0.10);
  --lift-3: 0 2px 4px rgba(18, 21, 40, 0.04), 0 12px 24px -6px rgba(18, 21, 40, 0.10), 0 28px 56px -24px rgba(18, 21, 40, 0.16);
  --glide: cubic-bezier(0.22, 1, 0.36, 1);
  --grad-ring: linear-gradient(135deg, rgba(var(--grad-a-rgb), 0.65), rgba(var(--grad-b-rgb), 0.25) 60%, transparent);
}
body { font-family: var(--font); letter-spacing: 0.003em; }

/* 2. Canvas: a faint dot grid with soft emerald and sky glows in the top corners */
.shell {
  background:
    radial-gradient(900px 420px at 100% -10%, rgba(var(--grad-b-rgb), 0.07), transparent 60%),
    radial-gradient(800px 400px at 20% -20%, rgba(var(--grad-a-rgb), 0.07), transparent 60%),
    radial-gradient(var(--dot) 1px, transparent 1.2px) 0 0 / 22px 22px,
    var(--bg);
  background-attachment: fixed;
}

/* 3. Sidebar --------------------------------------------------------------- */
.sidebar-slot { z-index: 60; transition: width 0.38s var(--glide); }
.sidebar {
  overflow-x: hidden;
  background:
    linear-gradient(180deg, rgba(255, 255, 255, 0.97), rgba(250, 251, 252, 0.97)),
    radial-gradient(var(--dot) 1px, transparent 1.2px) 0 0 / 18px 18px;
  border-right: 1px solid var(--hairline);
  box-shadow: inset -1px 0 0 rgba(255, 255, 255, 0.8), 4px 0 24px -18px rgba(18, 21, 40, 0.25);
}
.sidebar.is-collapsed { overflow: visible; }
.sb-top { padding: 22px 18px 18px; margin: 0 6px 6px; border-bottom: 1px solid var(--border); transition: padding 0.38s var(--glide); }
.sb-brand { display: inline-flex; border-radius: 12px; padding: 4px; margin: -4px; text-decoration: none; transition: background 0.15s; }
.sb-brand:hover { background: var(--surface-3); }
.sb-brand .logo-text { max-width: 200px; overflow: hidden; transition: max-width 0.38s var(--glide), opacity 0.2s ease 0.08s; }
.sb-brand .logo { transition: gap 0.38s var(--glide); }

.sb-nav { position: relative; padding: 4px 14px 8px; }
.sb-ind {
  position: absolute; left: 14px; right: 14px; top: 0; border-radius: 12px; pointer-events: none;
  background: var(--surface);
  box-shadow: var(--edge), 0 0 0 1px var(--hairline), 0 2px 4px rgba(18, 21, 40, 0.04), 0 8px 18px -10px rgba(18, 21, 40, 0.2);
  transition: transform 0.42s var(--glide), height 0.3s var(--glide), opacity 0.2s;
}
.sb-ind::before {
  content: ""; position: absolute; left: -14px; top: 11px; bottom: 11px; width: 3.5px; border-radius: 0 4px 4px 0;
  background: var(--side-accent);
}
.sb-group-l { height: 34px; display: flex; align-items: flex-end; padding: 0 12px 7px; position: relative; }
.sb-group-l .sb-label { font-size: 10.5px; font-weight: 650; letter-spacing: 0.14em; text-transform: uppercase; color: var(--text-3); }
.sb-group-l::after {
  content: ""; position: absolute; left: 50%; bottom: 12px; width: 18px; height: 2px; margin-left: -9px; border-radius: 2px;
  background: var(--border-strong); opacity: 0; transition: opacity 0.2s;
}
.sb-link {
  position: relative; z-index: 1; display: flex; align-items: center; gap: 12px;
  height: 42px; padding: 0 8px; margin-bottom: 3px; border-radius: 12px;
  color: var(--side-text); text-decoration: none; font-size: 14px; font-weight: 550;
  transition: color 0.2s, background-color 0.2s, gap 0.38s var(--glide), padding 0.38s var(--glide);
}
.sb-link:not(.active):hover { background: rgba(18, 21, 40, 0.04); color: var(--text); }
.sb-link.active { color: var(--text); font-weight: 650; }
.sb-nav-ico {
  position: relative; width: 30px; height: 30px; border-radius: 9px; flex: none; display: grid; place-items: center;
  color: var(--text-3); border: 1px solid transparent;
  transition: color 0.2s, background 0.2s, transform 0.25s var(--glide), box-shadow 0.2s;
}
.sb-link:hover .sb-nav-ico { transform: translateX(1px); color: var(--text-2); }
.sb-link.active .sb-nav-ico {
  color: var(--primary); border-color: color-mix(in srgb, var(--primary) 20%, transparent);
  background: linear-gradient(180deg, var(--surface), var(--primary-soft));
  box-shadow: 0 2px 6px -2px rgba(var(--grad-a-rgb), 0.45);
  animation: sb-pop-ico 0.5s var(--glide);
}
@keyframes sb-pop-ico { 0% { transform: scale(0.8) rotate(-8deg); } 60% { transform: scale(1.08) rotate(2deg); } }
.sb-badge {
  margin-left: auto; min-width: 22px; height: 20px; padding: 0 7px; border-radius: 99px; display: grid; place-items: center;
  font-size: 11.5px; font-weight: 700; color: #fff; background: var(--primary-grad);
  box-shadow: 0 3px 8px -3px rgba(var(--grad-a-rgb), 0.7);
}
.sb-dot { position: absolute; top: -2px; right: -2px; width: 9px; height: 9px; border-radius: 50%; background: var(--primary); border: 2px solid var(--surface); animation: me-pulse 1.6s infinite; }
.sb-label {
  display: inline-block; max-width: 180px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
  transition: max-width 0.38s var(--glide), opacity 0.2s ease 0.08s, transform 0.3s ease;
}

/* collapsed: labels fold away, the group names turn into short rules, tooltips name each page */
.sidebar.is-collapsed .sb-label { max-width: 0; opacity: 0; transform: translateX(-6px); transition: max-width 0.38s var(--glide), opacity 0.12s, transform 0.2s; }
.sidebar.is-collapsed .sb-brand .logo-text { max-width: 0; opacity: 0; transition: max-width 0.38s var(--glide), opacity 0.12s; }
.sidebar.is-collapsed .sb-brand .logo { gap: 0; }
.sidebar.is-collapsed .sb-top { padding-left: 10px; padding-right: 10px; display: flex; justify-content: center; }
.sidebar.is-collapsed .sb-link { gap: 0; padding: 0 9px; }
.sidebar.is-collapsed .sb-badge { display: none; }
.sidebar.is-collapsed .sb-group-l::after { opacity: 1; }

.sidebar [data-tip] { position: relative; }
.sidebar.is-collapsed [data-tip]::after, .sb-toggle[data-tip]::after {
  content: attr(data-tip); position: absolute; left: calc(100% + 14px); top: 50%; z-index: 80; pointer-events: none; white-space: nowrap;
  padding: 6px 10px; border-radius: 8px; font-size: 12.5px; font-weight: 600; color: #fff; background: #151933;
  box-shadow: 0 8px 20px -6px rgba(18, 21, 40, 0.35); opacity: 0; transform: translate(-4px, -50%); transition: opacity 0.15s, transform 0.2s;
}
.sidebar.is-collapsed [data-tip]:hover::after, .sidebar.is-collapsed [data-tip]:focus-visible::after,
.sb-toggle[data-tip]:hover::after { opacity: 1; transform: translate(0, -50%); transition-delay: 0.12s; }
.sb-toggle[data-tip]::after { left: calc(100% + 10px); }

/* the collapse handle: a small round button on the menu's edge */
.sb-toggle {
  position: absolute; top: 34px; right: -13px; z-index: 5; width: 26px; height: 26px; border-radius: 50%; display: grid; place-items: center;
  border: 1px solid var(--border); background: var(--surface); color: var(--text-2); cursor: pointer; padding: 0;
  box-shadow: 0 1px 2px rgba(18, 21, 40, 0.08), 0 4px 10px -4px rgba(18, 21, 40, 0.18);
  transition: color 0.15s, border-color 0.15s, box-shadow 0.2s, transform 0.2s;
}
.sb-toggle:hover {
  color: var(--primary); border-color: color-mix(in srgb, var(--primary) 35%, var(--border)); transform: scale(1.08);
  box-shadow: 0 0 0 4px rgba(var(--grad-a-rgb), 0.12), 0 4px 12px -4px rgba(var(--grad-a-rgb), 0.5);
}

/* user card at the bottom, with a small menu that pops up */
.sb-user { position: relative; margin-top: auto; padding: 12px 14px 14px; border-top: 1px solid var(--border); }
.sb-user-btn {
  display: flex; align-items: center; gap: 10px; width: 100%; padding: 8px; border-radius: 12px; border: 1px solid transparent; background: none;
  cursor: pointer; text-align: left; font: inherit; color: var(--text);
  transition: background 0.15s, border-color 0.15s, box-shadow 0.15s, gap 0.38s var(--glide), padding 0.38s var(--glide);
}
.sb-user-btn:hover, .sb-user-btn.on { background: var(--surface); border-color: var(--border); box-shadow: var(--lift-1); }
.sidebar.is-collapsed .sb-user-btn { gap: 0; padding: 8px 7px; }
.sb-avatar { position: relative; display: inline-grid; flex: none; }
.sb-online { position: absolute; right: -1px; bottom: -1px; width: 11px; height: 11px; border-radius: 50%; background: var(--success); border: 2px solid var(--surface); }
.sb-user-t { display: grid; gap: 1px; flex: 1; min-width: 0; line-height: 1.3; }
.sb-user-t b { font-size: 13.5px; font-weight: 600; }
.sb-user-t small { font-size: 11.5px; color: var(--text-2); text-transform: capitalize; }
.sb-user-chev { color: var(--text-3); display: grid; place-items: center; transition: transform 0.25s; }
.sb-user-btn.on .sb-user-chev { transform: rotate(180deg); }
.sb-user-menu {
  position: absolute; left: 14px; bottom: calc(100% + 6px); width: 232px; z-index: 90; padding: 6px; border-radius: 14px;
  background: var(--surface); border: 1px solid var(--border); box-shadow: var(--shadow-md); display: grid; gap: 1px;
  transform-origin: bottom left; animation: sb-pop 0.22s var(--glide);
}
@keyframes sb-pop { from { opacity: 0; transform: translateY(6px) scale(0.97); } }
.sb-user-menu-h { display: flex; align-items: center; gap: 10px; padding: 8px 8px 10px; margin-bottom: 4px; border-bottom: 1px solid var(--border); }
.sb-user-menu-h b { font-size: 13.5px; }
.sb-user-menu-h small { font-size: 11.5px; color: var(--text-2); text-transform: capitalize; }
.sb-user-menu button {
  display: flex; align-items: center; gap: 10px; padding: 8px 10px; border: 0; border-radius: 8px; background: none; cursor: pointer;
  font: inherit; font-size: 13.5px; color: var(--text-2); text-align: left; transition: background 0.12s, color 0.12s;
}
.sb-user-menu button .icon { color: var(--text-3); }
.sb-user-menu button:hover { background: var(--surface-3); color: var(--text); }
.sb-user-menu button.danger:hover { background: var(--error-soft); color: var(--error); }
.sb-user-menu button.danger:hover .icon { color: var(--error); }
.sb-user-sep { height: 1px; background: var(--border); margin: 4px 6px; }

/* 4. Page header: frosted glass, an icon tile with a gradient ring, a gradient underline */
.ph {
  position: sticky; top: 0; z-index: 50;
  display: flex; align-items: center; gap: 20px; padding: 18px 32px; min-height: 86px;
  background: rgba(255, 255, 255, 0.72);
  backdrop-filter: saturate(1.6) blur(14px); -webkit-backdrop-filter: saturate(1.6) blur(14px);
  border-bottom: 1px solid var(--hairline);
  box-shadow: 0 1px 0 rgba(255, 255, 255, 0.7) inset, 0 6px 20px -16px rgba(18, 21, 40, 0.25);
}
.ph::after {
  content: ""; position: absolute; left: 32px; right: 32px; bottom: -1px; height: 1px; pointer-events: none;
  background: linear-gradient(90deg, rgba(var(--grad-a-rgb), 0.6), rgba(var(--grad-b-rgb), 0.35) 22%, transparent 55%);
}
.ph-sheen {
  position: absolute; left: 0; right: 0; bottom: -1px; height: 2px; pointer-events: none; opacity: 0;
  background: var(--primary-grad); animation: ph-sheen 0.9s var(--glide) 0.05s both;
}
@keyframes ph-sheen { 0% { opacity: 0; transform: scaleX(0); transform-origin: left; } 30% { opacity: 1; } 100% { opacity: 0; transform: scaleX(1); transform-origin: left; } }
.ph-main { display: flex; align-items: center; gap: 16px; min-width: 0; flex: 1; }
.ph-ico {
  position: relative; width: 50px; height: 50px; border-radius: 15px; display: grid; place-items: center; flex: none; color: var(--primary);
  background: linear-gradient(160deg, var(--surface) 30%, var(--primary-soft));
  box-shadow: var(--edge), 0 0 0 1px var(--hairline), var(--lift-2);
  animation: ph-ico 0.6s var(--glide) both;
}
.ph-ico::before {
  content: ""; position: absolute; inset: -1px; border-radius: inherit; padding: 1.2px; pointer-events: none; background: var(--grad-ring);
  -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0); -webkit-mask-composite: xor; mask-composite: exclude;
}
@keyframes ph-ico { 0% { opacity: 0; transform: scale(0.7) rotate(-8deg); } 60% { opacity: 1; transform: scale(1.06) rotate(2deg); } 100% { transform: none; } }
.ph-t { min-width: 0; display: grid; gap: 2px; }
.ph-t > * { animation: me-rise 0.55s var(--glide) both; }
.ph-t > :nth-child(2) { animation-delay: 0.05s; }
.ph-t > :nth-child(3) { animation-delay: 0.1s; }
.ph-crumbs { display: flex; align-items: center; gap: 6px; font-size: 12.5px; color: var(--text-3); }
.ph-crumbs a { color: var(--text-2); text-decoration: none; }
.ph-crumbs a:hover { color: var(--primary); }
.ph-crumbs > span { color: var(--text-2); font-weight: 550; }
.ph h1 {
  margin: 0; font-family: var(--font-display); font-size: 24px; font-weight: 700; letter-spacing: -0.02em; line-height: 1.2; color: var(--text);
  white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
}
.ph p { margin: 0; font-size: 14px; color: var(--text-2); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.ph-side { display: flex; align-items: center; gap: 10px; flex: none; }
.ph-state {
  display: inline-flex; align-items: center; gap: 10px; height: 38px; padding: 0 14px 0 4px; border-radius: 11px;
  border: 1px solid var(--hairline); background: rgba(255, 255, 255, 0.85); box-shadow: var(--edge), var(--lift-1);
  font-size: 13px; color: var(--text-2); text-decoration: none; transition: box-shadow 0.2s, transform 0.2s var(--glide);
}
.ph-state:hover { transform: translateY(-1px); box-shadow: var(--edge), var(--lift-2); }
.ph-state-l {
  font-size: 11px; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase; color: var(--text);
  background: var(--surface); border: 1px solid var(--border); border-radius: 7px; padding: 3px 8px;
}
.ph-state-v b { color: var(--text); font-weight: 700; }
.ph-state-dot { width: 8px; height: 8px; border-radius: 50%; background: var(--success); box-shadow: 0 0 0 3px rgba(21, 128, 61, 0.15); }
.ph-state.is-busy .ph-state-dot { background: var(--primary); animation: me-pulse 1.4s infinite; }
@keyframes me-pulse {
  0% { box-shadow: 0 0 0 0 rgba(var(--grad-a-rgb), 0.45); }
  70% { box-shadow: 0 0 0 7px rgba(var(--grad-a-rgb), 0); }
  100% { box-shadow: 0 0 0 0 rgba(var(--grad-a-rgb), 0); }
}

/* the old top bar and in-page hero are replaced by the header above */
.topbar, .page-hero { display: none; }

/* 5. Page motion: each block glides up out of a soft blur, one after another */
@keyframes me-rise { from { opacity: 0; transform: translateY(8px); filter: blur(3px); } to { opacity: 1; transform: none; filter: none; } }
.page { animation: none; padding-top: 26px; }
.page-body > div > * { animation: me-rise 0.55s var(--glide) both; }
.page-body > div > :nth-child(1) { animation-delay: 0.04s; }
.page-body > div > :nth-child(2) { animation-delay: 0.1s; }
.page-body > div > :nth-child(3) { animation-delay: 0.16s; }
.page-body > div > :nth-child(4) { animation-delay: 0.22s; }
.page-body > div > :nth-child(n+5) { animation-delay: 0.27s; }
.stat-row > .stat, .jt-stats > * { animation: me-rise 0.55s var(--glide) both; }
.stat-row > :nth-child(2), .jt-stats > :nth-child(2) { animation-delay: 0.06s; }
.stat-row > :nth-child(3), .jt-stats > :nth-child(3) { animation-delay: 0.12s; }
.stat-row > :nth-child(4), .jt-stats > :nth-child(4) { animation-delay: 0.18s; }
.stat-row > :nth-child(n+5) { animation-delay: 0.24s; }

/* 6. Cards & controls ------------------------------------------------------ */
.card { border-color: var(--hairline); border-radius: 18px; box-shadow: var(--edge), var(--lift-2); }
.card-flat { box-shadow: var(--edge); }
.card > .table-wrap .table th:first-child { border-top-left-radius: 18px; }
.card > .table-wrap .table th:last-child { border-top-right-radius: 18px; }
.card-head.has-ico { display: flex; align-items: center; gap: 12px; padding-bottom: 14px; margin-bottom: 16px; border-bottom: 1px solid var(--border); }
.card-head.has-ico .card-title::before { display: none; }
.card-ico {
  width: 36px; height: 36px; border-radius: 11px; flex: none; display: grid; place-items: center; color: var(--primary);
  background: linear-gradient(160deg, var(--surface) 20%, var(--primary-soft));
  border: 1px solid color-mix(in srgb, var(--primary) 18%, transparent); box-shadow: 0 2px 6px -2px rgba(var(--grad-a-rgb), 0.35);
}
.card-ico.sky { color: var(--accent); background: linear-gradient(160deg, var(--surface) 20%, var(--accent-soft)); border-color: var(--accent-line); box-shadow: 0 2px 6px -2px rgba(var(--grad-b-rgb), 0.35); }
.card-ico.gold { color: var(--warning); background: linear-gradient(160deg, var(--surface) 20%, var(--warning-soft)); border-color: var(--warning-line); box-shadow: 0 2px 6px -2px rgba(184, 101, 10, 0.3); }

.stat { border-color: var(--hairline); border-radius: 18px; box-shadow: var(--edge), var(--lift-2); }
.stat:hover { box-shadow: var(--edge), var(--lift-3); }
.stat-ico { width: 36px; height: 36px; border-radius: 11px; box-shadow: 0 2px 6px -3px color-mix(in srgb, var(--tone) 60%, transparent); }
.stat-value { font-size: 30px; }

.welcome { border-radius: 22px; box-shadow: 0 24px 48px -26px rgba(5, 120, 87, 0.8), inset 0 1px 0 rgba(255, 255, 255, 0.25); }

/* buttons: depth on the main actions and a light sheen that sweeps across on hover */
.btn-outline { border-color: var(--border-strong); box-shadow: var(--edge), var(--lift-1); }
.btn-solid { overflow: hidden; box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.25), 0 6px 16px -6px rgba(var(--grad-a-rgb), 0.65); }
.btn-solid::after {
  content: ""; position: absolute; top: 0; bottom: 0; left: -40%; width: 30%; transform: skewX(-20deg); pointer-events: none;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.4), transparent); transition: left 0.7s ease;
}
.btn-solid:hover::after { left: 120%; }

/* inputs: soft inset, crisp focus */
.input { box-shadow: inset 0 1px 2px rgba(18, 21, 40, 0.04); }
.input:focus { box-shadow: 0 0 0 4px rgba(var(--grad-a-rgb), 0.14), inset 0 1px 2px rgba(18, 21, 40, 0.03); }
.segmented, .tabs { background: linear-gradient(180deg, var(--surface-3), var(--surface-2)); box-shadow: inset 0 1px 2px rgba(18, 21, 40, 0.06); border-color: var(--hairline); }
.seg.is-active, .tab.is-active { box-shadow: 0 1px 2px rgba(18, 21, 40, 0.1), 0 2px 6px -2px rgba(18, 21, 40, 0.12), 0 0 0 1px rgba(18, 21, 40, 0.04); }

/* tables: a gradient tick on the hovered row */
.table-hover tbody tr td:first-child { position: relative; }
.table-hover tbody tr:hover td:first-child::before {
  content: ""; position: absolute; left: 0; top: 8px; bottom: 8px; width: 3px; border-radius: 0 3px 3px 0; background: var(--side-accent);
}
.card-body .table-hover tbody tr:hover td:first-child::before { display: none; }

/* GPU tiles light up with their load */
.gpu { border-color: var(--hairline); background: linear-gradient(180deg, var(--surface), var(--surface-2)); box-shadow: var(--edge), var(--lift-1); }
.gpu-meter { height: 4px; box-shadow: 0 0 8px rgba(var(--grad-a-rgb), 0.5); }
.server-ico { width: 40px; height: 40px; border-radius: 12px; background: linear-gradient(160deg, var(--surface) 20%, var(--primary-soft)); box-shadow: 0 2px 6px -2px rgba(var(--grad-a-rgb), 0.35); }

.empty {
  border-color: var(--border-strong);
  background:
    radial-gradient(420px 160px at 50% 0%, rgba(var(--grad-a-rgb), 0.07), transparent 70%),
    radial-gradient(var(--dot) 1px, transparent 1.2px) 0 0 / 16px 16px, var(--surface-2);
}

/* 7. Jobs list: status tiles that filter, rows with a coloured edge --------- */
.jt-stats { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 14px; margin-bottom: 18px; }
.jt-stat {
  --c: var(--primary); --bg: var(--primary-soft);
  position: relative; overflow: hidden; display: flex; align-items: center; gap: 14px; padding: 16px 18px; border-radius: 16px;
  border: 1px solid var(--hairline); background: var(--surface); box-shadow: var(--edge), var(--lift-1);
  cursor: pointer; text-align: left; font: inherit; color: var(--text);
  transition: border-color 0.15s, box-shadow 0.2s, transform 0.2s var(--glide);
}
.jt-stat::after {
  content: ""; position: absolute; right: -36px; top: -36px; width: 110px; height: 110px; border-radius: 50%; pointer-events: none;
  background: radial-gradient(circle, color-mix(in srgb, var(--c) 14%, transparent), transparent 70%);
}
.jt-stat:hover { transform: translateY(-2px); box-shadow: var(--edge), var(--lift-2); }
.jt-stat.on { border-color: var(--c); box-shadow: 0 0 0 1px var(--c), 0 10px 24px -14px color-mix(in srgb, var(--c) 70%, transparent); }
.jt-stat.run { --c: var(--accent); --bg: var(--accent-soft); }
.jt-stat.ok { --c: var(--success); --bg: var(--success-soft); }
.jt-stat.bad { --c: var(--error); --bg: var(--error-soft); }
.jt-stat-ico { width: 40px; height: 40px; border-radius: 12px; display: grid; place-items: center; background: var(--bg); color: var(--c); flex: none; }
.jt-stat b { display: block; font-family: var(--font-display); font-size: 26px; font-weight: 700; line-height: 1.1; letter-spacing: -0.02em; font-variant-numeric: tabular-nums; }
.jt-stat small { font-size: 12.5px; color: var(--text-2); font-weight: 550; }

.jl-card { overflow: hidden; }
.jl-bar { display: flex; align-items: center; gap: 10px; padding: 14px 18px; border-bottom: 1px solid var(--border); flex-wrap: wrap; background: linear-gradient(180deg, var(--surface), var(--surface-2)); }
.jl-search { position: relative; width: 280px; max-width: 100%; }
.jl-search .icon { position: absolute; left: 11px; top: 50%; transform: translateY(-50%); color: var(--text-3); pointer-events: none; }
.jl-search .input { padding-left: 34px; }
.jl-count { font-size: 13px; color: var(--text-2); }
.jl-count b { color: var(--text); }

.jl-list { list-style: none; margin: 0; padding: 0; }
.jl-row {
  --c: var(--accent);
  position: relative; display: grid; grid-template-columns: auto minmax(0, 1fr) auto; gap: 16px; align-items: center;
  padding: 16px 18px 16px 20px; border-bottom: 1px solid var(--border); cursor: pointer; outline: none;
  animation: me-rise 0.4s var(--glide) both; transition: background-color 0.15s;
}
.jl-row:last-child { border-bottom: 0; }
.jl-row::before { content: ""; position: absolute; left: 0; top: 12px; bottom: 12px; width: 3.5px; border-radius: 0 4px 4px 0; background: var(--c); opacity: 0.9; transition: top 0.2s, bottom 0.2s; }
.jl-row:hover, .jl-row:focus-visible { background: color-mix(in srgb, var(--c) 4%, var(--surface)); }
.jl-row:hover::before, .jl-row:focus-visible::before { top: 6px; bottom: 6px; }
.jl-row.ok { --c: var(--success); }
.jl-row.warn { --c: var(--warning); }
.jl-row.bad { --c: var(--error); }
.jl-row.wait, .jl-row.off { --c: var(--border-strong); }
.jl-ico {
  width: 40px; height: 40px; border-radius: 50%; display: grid; place-items: center; flex: none;
  color: var(--c); background: color-mix(in srgb, var(--c) 11%, var(--surface));
  box-shadow: inset 0 0 0 1px color-mix(in srgb, var(--c) 22%, transparent);
}
.jl-row.wait .jl-ico, .jl-row.off .jl-ico { color: var(--text-2); }
.jl-row.run .jl-ico { animation: me-pulse 1.6s infinite; }
.jl-main { display: grid; gap: 5px; min-width: 0; }
.jl-top { display: flex; align-items: center; gap: 8px; min-width: 0; flex-wrap: wrap; }
.jl-name { font-size: 15px; font-weight: 650; color: var(--text); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; max-width: 420px; }
.jl-id { font-family: var(--mono); font-size: 11.5px; color: var(--text-2); background: var(--surface-3); padding: 1px 7px; border-radius: 6px; }
.jl-path { font-family: var(--mono); font-size: 11.5px; color: var(--text-3); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.jl-meta { display: flex; flex-wrap: wrap; gap: 4px 16px; font-size: 12.5px; color: var(--text-2); }
.jl-meta span { display: inline-flex; align-items: center; gap: 5px; min-width: 0; }
.jl-meta .icon { color: var(--text-3); }
.jl-meta b { color: var(--text); font-weight: 600; }
.jl-phase { max-width: 360px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; display: inline-block !important; }
.jl-side { display: flex; align-items: center; gap: 18px; }
.jl-best { text-align: right; width: 110px; }
.jl-best b { display: block; font-family: var(--font-display); font-size: 20px; font-weight: 700; letter-spacing: -0.02em; line-height: 1.15; font-variant-numeric: tabular-nums; }
.jl-best.has b { background: var(--primary-grad); -webkit-background-clip: text; background-clip: text; color: transparent; }
.jl-best small { font-size: 11px; color: var(--text-3); white-space: nowrap; }
.jl-chips { display: grid; gap: 6px; justify-items: end; width: 150px; }
.jl-go { color: var(--text-3); transition: transform 0.2s var(--glide), color 0.2s; }
.jl-row:hover .jl-go { transform: translateX(3px); color: var(--primary); }

/* 8. Small screens & reduced motion ---------------------------------------- */
@media (max-width: 1100px) { .ph p { display: none; } .ph { padding: 14px 20px; min-height: 72px; } .ph::after { left: 20px; right: 20px; } }
@media (max-width: 899px) {
  .ph { gap: 12px; padding: 10px 14px; min-height: 62px; }
  .ph-ico { width: 40px; height: 40px; border-radius: 12px; }
  .ph h1 { font-size: 19px; }
  .ph-state-v { display: none; }
  .ph-state { padding-right: 10px; }
  .jt-stats { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .jl-row { grid-template-columns: auto minmax(0, 1fr); }
  .jl-side { grid-column: 2; justify-content: space-between; }
  .jl-go { display: none; }
}
@media (max-width: 599px) { .ph-ico { display: none; } .jl-best { text-align: left; } }
@media (prefers-reduced-motion: reduce) {
  .sidebar-slot, .sidebar *, .sb-ind { transition: none !important; }
}

/* 9. Large screens: wider than 1800px, everything is drawn 12% larger (text, spacing and icons together,
   so proportions stay the same), as in the reference app. Change --zoom to tune it.
   --vh is one viewport-height unit in zoomed pixels, so full-height areas still fit the window exactly. */
@media (min-width: 1800px) {
  html { --zoom: 1.12; zoom: var(--zoom); --vh: calc(1vh / var(--zoom)); --vw: calc(1vw / var(--zoom)); }
}
.shell { min-height: calc(100 * var(--vh, 1vh)); }
.sidebar-slot { height: calc(100 * var(--vh, 1vh)); }
.login { min-height: calc(100 * var(--vh, 1vh)); }

/* 10. Logo "Peak M" motion (see Logo.tsx). Slow, soft and always on; the global reduced-motion rule in app.css stops it.
   The M keeps drawing itself, holding and erasing (below); a shine crosses the tile every 9 s and "Eval" flows
   between emerald and sky. */
.pm .pm-m { stroke-opacity: 0.92; }
.pm .pm-glow { stroke-opacity: 0; stroke-dasharray: 16 184; filter: drop-shadow(0 0 1.5px rgba(255, 255, 255, 0.9)); }
.pm .pm-spark, .pm .pm-ring { transform-box: fill-box; transform-origin: center; }
.pm .pm-ring { opacity: 0; }
.pm .pm-shine { transform-box: view-box; transform-origin: 0 0; transform: translateX(-10px) rotate(20deg); }

/* one 9 s cycle, repeated forever: draw the M, raise the line, pop the spark, hold (the spark breathes and a light
   glides along the M), then erase in reverse (spark, line, M) and draw again */
.pm.is-animated .pm-m { stroke-dasharray: 100; animation: pm-m 9s var(--glide) infinite both; }
.pm.is-animated .pm-rise { stroke-dasharray: 100; animation: pm-rise 9s ease-in-out infinite both; }
.pm.is-animated .pm-spark { animation: pm-spark 9s ease-in-out infinite both; }
.pm.is-animated .pm-ring { animation: pm-ring 9s ease-out infinite both; }
.pm.is-animated .pm-glow { animation: pm-glide 9s ease-in-out infinite both; }
.pm.is-animated .pm-shine { animation: pm-shine 9s ease-in-out 3s infinite both; }
@keyframes pm-m {
  0% { stroke-dashoffset: 100; }
  14%, 82% { stroke-dashoffset: 0; }
  96%, 100% { stroke-dashoffset: 100; }
}
@keyframes pm-rise {
  0%, 13% { stroke-dashoffset: 100; }
  19%, 76% { stroke-dashoffset: 0; }
  81%, 100% { stroke-dashoffset: 100; }
}
@keyframes pm-spark {
  0%, 18% { transform: scale(0); }
  22% { transform: scale(1.25); }
  25% { transform: scale(1); }
  40% { transform: scale(1.14); }
  55% { transform: scale(1); }
  68% { transform: scale(1.14); }
  72% { transform: scale(1); }
  76%, 100% { transform: scale(0); }
}
@keyframes pm-ring {
  0%, 24% { opacity: 0; transform: scale(1); }
  25% { opacity: 0.7; transform: scale(1); }
  45%, 100% { opacity: 0; transform: scale(2.3); }
}
@keyframes pm-glide {
  0%, 30% { stroke-dashoffset: 16; stroke-opacity: 0; }
  34% { stroke-opacity: 1; }
  62% { stroke-dashoffset: -100; stroke-opacity: 1; }
  66%, 100% { stroke-dashoffset: -100; stroke-opacity: 0; }
}
@keyframes pm-shine { 0% { transform: translateX(-10px) rotate(20deg); } 40%, 100% { transform: translateX(80px) rotate(20deg); } }

/* the wordmark: "Eval" flows slowly between emerald and sky */
.logo.is-animated .logo-grad {
  background: linear-gradient(90deg, #059669, #10B981 25%, #0EA5E9 50%, #10B981 75%, #059669);
  background-size: 200% 100%; -webkit-background-clip: text; background-clip: text; color: transparent;
  animation: pm-flow 8s ease-in-out infinite alternate;
}
@keyframes pm-flow { from { background-position: 0% 50%; } to { background-position: 100% 50%; } }
.logo:hover .logo-mark { transform: rotate(-3deg) scale(1.04); }

/* 11. Recipes page: "Waiting for approval" comes first as its own full-width card, with the recipes to approve
   laid out side by side; the library table follows at full width. */
.recipes-page > .col { grid-column: span 12; }
.recipes-page > .col:last-child { order: -1; }
.rt-drafts { display: grid; grid-template-columns: repeat(auto-fill, minmax(340px, 1fr)); gap: 12px; margin-bottom: 16px; }
.recipes-page .table td { vertical-align: middle; }
.recipes-page .panel .btn { flex: none; }

/* the recipe and report tables: a titled card, airy rows with a small badge, a verified-setups meter, image pills and a
   gradient edge on the hovered row */
.rt-card { overflow: hidden; }
.rt-head { display: flex; align-items: center; gap: 12px; padding: 16px 20px; border-bottom: 1px solid var(--border);
  background: radial-gradient(420px 120px at 100% 0%, rgba(var(--grad-b-rgb), 0.07), transparent 70%), var(--surface); }
.rt-title { font-family: var(--font-display); font-size: 15.5px; font-weight: 700; letter-spacing: -0.01em; }
.table.rt th { background: linear-gradient(180deg, var(--surface-2), var(--surface-3)); padding: 10px 16px; font-size: 10.5px; letter-spacing: 0.09em;
  color: var(--text-2); border-bottom: 1px solid var(--border); }
.card > .table-wrap .table.rt th:first-child, .card > .table-wrap .table.rt th:last-child { border-radius: 0; }
.table.rt th:first-child, .table.rt td:first-child { padding-left: 20px; }
.table.rt th:last-child, .table.rt td:last-child { padding-right: 20px; }
.table.rt td { padding: 14px 16px; border-bottom: 1px solid color-mix(in srgb, var(--border) 70%, transparent); transition: background-color 0.18s; }
.table.rt tbody tr { animation: me-rise 0.45s var(--glide) both; }
.table.rt tbody tr:nth-child(even) td { background: color-mix(in srgb, var(--surface-2) 70%, transparent); }
.table.rt tbody tr:hover td { background: color-mix(in srgb, var(--primary) 5%, var(--surface)); }
.table.rt tbody tr td:first-child { position: relative; }
.table.rt tbody tr td:first-child::before { content: ""; position: absolute; left: 0; top: 10px; bottom: 10px; width: 3px; border-radius: 0 3px 3px 0;
  background: var(--side-accent); opacity: 0; transform: scaleY(0.4); transition: opacity 0.2s, transform 0.25s var(--glide); }
.table.rt tbody tr:hover td:first-child::before { opacity: 1; transform: none; }
.table.rt tbody tr.is-off td { opacity: 0.6; }
.rt-fam { display: flex; align-items: center; gap: 12px; min-width: 0; }
.rt-mono { width: 30px; height: 30px; border-radius: 6px; flex: none; display: grid; place-items: center; font-family: var(--font-display);
  font-size: 11.5px; font-weight: 700; letter-spacing: 0.02em; color: #fff; background: var(--primary-grad);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.25), 0 4px 10px -5px rgba(var(--grad-a-rgb), 0.75); transition: transform 0.3s var(--glide); }
.table.rt tbody tr:hover .rt-mono { transform: rotate(-4deg) scale(1.06); }
.rt-mono.sky { background: linear-gradient(135deg, #0EA5E9, #10B981); }
.rt-name { font-weight: 650; font-size: 14px; color: var(--text); max-width: 220px; }
.rt-sub { font-size: 11.5px; color: var(--text-3); max-width: 220px; }
.rt-meter { display: grid; gap: 6px; min-width: 120px; }
.rt-meter-t { display: flex; align-items: baseline; gap: 5px; font-size: 12px; color: var(--text-2); white-space: nowrap; }
.rt-meter-t b { font-size: 14px; color: var(--text); }
.rt-track { height: 6px; border-radius: 99px; background: var(--surface-3); overflow: hidden; box-shadow: inset 0 1px 2px rgba(18, 21, 40, 0.08); }
.rt-track i { display: block; height: 100%; border-radius: 99px; background: var(--primary-grad); transform-origin: left; animation: rt-grow 0.9s var(--glide) 0.2s both; }
@keyframes rt-grow { from { transform: scaleX(0); } }
.rt-image { display: inline-block; max-width: 230px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; vertical-align: middle;
  font-family: var(--mono); font-size: 11.5px; color: var(--text); padding: 3px 9px; border-radius: 7px;
  background: var(--surface-3); border: 1px solid var(--border); }
.rt-image.is-default { color: var(--text-3); background: transparent; border-style: dashed; }
.rt-date { font-size: 13px; font-weight: 550; color: var(--text); white-space: nowrap; font-variant-numeric: tabular-nums; }
.table.rt td.right .rt-sub { margin-left: auto; }

/* Reports: the summary of each report as plain, neutral pill chips ("GPU util 71%") that wrap neatly */
.rt-chips { display: flex; flex-wrap: wrap; gap: 6px; }
.rt-chip { display: inline-flex; align-items: center; gap: 4px; height: 24px; padding: 0 10px; border-radius: 999px; white-space: nowrap;
  font-size: 12px; color: var(--text-2); background: var(--surface); border: 1px solid var(--border); }
.rt-chip b { font-weight: 600; color: var(--text); font-variant-numeric: tabular-nums; }
.rt-chip.mono { font-family: var(--mono); font-size: 11px; }
.rt-chip.more { border-style: dashed; color: var(--text-3); }
.rt-big { font-family: var(--font-display); font-size: 15px; font-weight: 700; color: var(--text); }
.table.rt.table-hover tbody tr:hover td:first-child::before { top: 10px; bottom: 10px; }
.table.rt td .btn-group { box-shadow: var(--lift-1); border-radius: 9px; }

/* Trial explorer: a fixed-width table that never scrolls sideways. Six columns, key facts stacked in pairs
   (tok/s over GSM8K, status over finish time), settings on one line with "+N", and a row that opens to show
   every setting, the source and quick actions. Narrow screens drop source, then settings, into the opened row. */
.table.rt.tx { table-layout: fixed; }
.tx col.tx-c-trial { width: 26%; }
.tx col.tx-c-src { width: 150px; }
.tx col.tx-c-res { width: 132px; }
.tx col.tx-c-st { width: 156px; }
.tx col.tx-c-tog { width: 56px; }
.table.rt.tx th { vertical-align: bottom; line-height: 1.35; }
.tx-th-sub { display: block; font-weight: 500; opacity: 0.7; letter-spacing: 0.06em; }
.table.rt.tx td { padding-top: 12px; padding-bottom: 12px; }
.table.rt.tx td.tx-tog { padding-left: 4px; padding-right: 14px; text-align: right; }
.table.rt.tx th:last-child { padding-right: 14px; }
.tx .rt-name, .tx .rt-sub { max-width: none; }
/* striping by row, so an opened row's panel keeps its row's shade */
.table.rt.tx tbody tr:nth-child(even) td { background: transparent; }
.table.rt.tx tbody tr.is-alt td { background: color-mix(in srgb, var(--surface-2) 70%, transparent); }
.table.rt.tx tbody tr:not(.tx-detail):hover td { background: color-mix(in srgb, var(--primary) 5%, var(--surface)); }
.table.rt.tx tbody tr.is-open td { border-bottom-color: transparent; background: color-mix(in srgb, var(--primary) 4%, var(--surface)); }
.table.rt.tx tbody tr.is-open td:first-child::before { opacity: 1; transform: none; }

/* settings: one line, chips that do not fit are hidden and counted on the "+N" button */
.tx-line { display: flex; align-items: center; gap: 6px; min-width: 0; width: 100%; }
.tx-clip { position: relative; display: flex; gap: 6px; flex: 0 1 auto; min-width: 0; overflow: hidden; }
.tx-clip .rt-chip { flex: none; }
.tx-clip .rt-chip.is-out { position: absolute; left: 0; top: 0; visibility: hidden; pointer-events: none; }
.rt-chip.is-match { color: var(--primary-ink); border-color: color-mix(in srgb, var(--primary) 45%, var(--border)); background: var(--primary-soft); }
.rt-chip.is-match b { color: var(--primary-ink); }
.tx-more { flex: none; cursor: pointer; font: inherit; font-size: 12px; font-weight: 600; transition: color 0.15s, border-color 0.15s, background-color 0.15s; }
.tx-more:hover, .tx-more.is-on { color: var(--primary-ink); border-style: solid; border-color: color-mix(in srgb, var(--primary) 45%, var(--border)); background: var(--primary-soft); }

/* result: tok/s/GPU over the accuracy check, a trophy for the best trial of its job */
.tx-perf { display: inline-flex; align-items: center; gap: 6px; }
.tx-best { display: inline-grid; place-items: center; width: 22px; height: 22px; border-radius: 7px; color: var(--success);
  background: var(--success-soft); border: 1px solid var(--success-line); }
.tx-acc { font-size: 12px; font-weight: 600; color: var(--text-2); margin-top: 3px; white-space: nowrap; }
.tx-acc.is-up, .tx-facts b.is-up { color: var(--success); }
.tx-acc.is-dip, .tx-facts b.is-dip { color: var(--warning); }
.tx-acc.is-down, .tx-facts b.is-down { color: var(--error); }

/* open / close arrow */
.tx-chev { color: var(--text-3); border: 1px solid transparent; }
.tx-chev svg { transition: transform 0.25s var(--glide); }
.tx-chev.is-on { color: var(--primary-ink); background: var(--primary-soft); border-color: color-mix(in srgb, var(--primary) 30%, var(--border)); }
.tx-chev.is-on svg { transform: rotate(180deg); }
.table.rt.tx tbody tr:hover .tx-chev:not(.is-on) { color: var(--text); background: var(--hover); }

/* the opened row */
.table.rt.tx tbody tr.tx-detail { animation: none; cursor: default; }
.table.rt.tx tbody tr.tx-detail td { padding: 0 20px 16px; background: color-mix(in srgb, var(--primary) 4%, var(--surface)); }
.table.rt.tx tbody tr.tx-detail td:first-child::before { display: none; }
.tx-panel { display: grid; grid-template-columns: minmax(0, 1fr) 320px; gap: 20px; padding: 16px 18px; border-radius: 12px;
  background: var(--surface); border: 1px solid var(--border); box-shadow: var(--lift-1); animation: tx-open 0.28s var(--glide) both; }
@keyframes tx-open { from { opacity: 0; transform: translateY(-4px); } }
.tx-sec-t { font-size: 10.5px; font-weight: 700; letter-spacing: 0.09em; text-transform: uppercase; color: var(--text-2); margin-bottom: 10px; }
.tx-kv { display: grid; grid-template-columns: repeat(auto-fill, minmax(210px, 1fr)); gap: 6px; margin: 0; }
.tx-kv-i { display: flex; align-items: baseline; justify-content: space-between; gap: 10px; min-width: 0; padding: 6px 10px; border-radius: 8px;
  background: var(--surface-2); border: 1px solid color-mix(in srgb, var(--border) 70%, transparent); font-family: var(--mono); font-size: 11.5px; }
.tx-kv-i dt { color: var(--text-2); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; min-width: 0; }
.tx-kv-i dd { margin: 0; color: var(--text); font-weight: 600; text-align: right; overflow-wrap: anywhere; font-variant-numeric: tabular-nums; }
.tx-kv-i.is-match { background: var(--primary-soft); border-color: color-mix(in srgb, var(--primary) 40%, var(--border)); }
.tx-kv-i.is-match dt, .tx-kv-i.is-match dd { color: var(--primary-ink); }
.tx-kv-i.is-off dd { color: var(--text-3); font-weight: 500; }
.tx-side { display: grid; align-content: start; gap: 12px; padding-left: 20px; border-left: 1px solid var(--border); min-width: 0; }
.tx-facts { display: grid; gap: 7px; }
.tx-facts > div { display: flex; align-items: center; justify-content: space-between; gap: 12px; font-size: 12.5px; min-height: 24px; }
.tx-facts span { color: var(--text-3); }
.tx-facts b { font-weight: 650; color: var(--text); display: inline-flex; align-items: center; gap: 6px; }
.tx-best-l { font-style: normal; font-size: 11px; font-weight: 600; color: var(--success); background: var(--success-soft);
  border: 1px solid var(--success-line); border-radius: 99px; padding: 1px 7px; }
.tx-agent { max-width: 680px; padding: 8px 10px; border-radius: 8px; background: var(--surface-2); border: 1px solid var(--border); }
.tx-actions { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
.tx-actions .icon-btn { margin-left: auto; border: 1px solid var(--border); }

/* narrower screens: source moves into the opened row, then settings, then status */
/* A hidden column keeps its cells (so the others stay in their columns): its <col> goes to zero width and its cells
   are emptied of padding and content. */
@media (max-width: 1280px) { .tx col.tx-c-src { width: 0; } .tx .tx-src { padding: 0 !important; overflow: hidden; font-size: 0; } .tx .tx-src > * { display: none; } }
@media (max-width: 1100px) { .tx-all { display: none; } .rt-card:has(.tx) .rt-head { flex-wrap: wrap; } }
@media (max-width: 1000px) { .tx-panel { grid-template-columns: 1fr; } .tx-side { padding-left: 0; border-left: 0; padding-top: 14px; border-top: 1px solid var(--border); } }
@media (max-width: 1000px) { .tx col.tx-c-set { width: 0; } .tx col.tx-c-trial { width: auto; }
  .tx .tx-set { padding: 0 !important; overflow: hidden; font-size: 0; } .tx .tx-set > * { display: none; } }
@media (max-width: 520px) { .tx col.tx-c-st { width: 0; } .tx .tx-st { padding: 0 !important; overflow: hidden; font-size: 0; } .tx .tx-st > * { display: none; }
  .tx col.tx-c-res { width: 104px; } .tx .rt-mono { display: none; }
  .table.rt.tx tbody tr.tx-detail td { padding: 0 10px 12px; } .tx-panel { padding: 14px; } }

================================================================================
FILE: frontend/src/styles/theme-aubergine.css
================================================================================
/* Aubergine & Gold theme. Active when <html data-theme="aubergine"> (set in src/theme/theme.ts).
   Plum is the main accent (buttons, links, the active page), gold is the second accent (the active-page bar,
   accent badges, the logo). Pages sit on warm ivory; the sidebar and cards stay plain white.
   Contrast: white on #5b2a5e 11:1; dark-mode primary #d3a6d6 on #18141a 9:1. */
:root[data-theme="aubergine"] {
  --bg: #faf7f2;
  --surface: #ffffff;
  --surface-2: #fcfaf7;
  --surface-3: #f3efe9;
  --hover: rgba(40, 20, 40, 0.04);
  --border: #ebe5dd;
  --border-strong: #d9d1c6;
  --text: #1e1720;
  --text-2: #675e66;
  --text-3: #9b9299;

  --primary: #5b2a5e;
  --primary-hover: #47204a;
  --primary-soft: #f4ecf4;
  --primary-ink: #5b2a5e;
  --on-primary: #ffffff;
  --accent: #8a6a1c;    --accent-soft: #f8f1df;   --accent-line: #e6d4a3;
  --info: #2563c9;      --info-soft: #edf3fd;     --info-line: #bfd3f5;

  --side-accent: #c9a24a;

  --ring: 0 0 0 3px rgba(91, 42, 94, 0.18);
  --btn-shadow: rgba(60, 20, 62, 0.3);

  /* logo: gold to plum */
  --logo-a: #d9a93f;
  --logo-b: #8e3f7c;
  --logo-c: #4a2050;
  --logo-spark: #c9a24a;
  --logo-glow: rgba(201, 162, 74, 0.5);
  --logo-word: linear-gradient(100deg, #5b2a5e 0%, #8e4682 40%, #b8892f 75%, #5b2a5e 100%);
}

@media (prefers-color-scheme: dark) {
  :root[data-theme="aubergine"] {
    --bg: #0f0d10;
    --surface: #17141a;
    --surface-2: #1b181e;
    --surface-3: #221e25;
    --hover: rgba(255, 255, 255, 0.04);
    --border: #2a262d;
    --border-strong: #38333b;
    --text: #efebe6;
    --text-2: #a59ea6;
    --text-3: #736c74;

    --primary: #d3a6d6;
    --primary-hover: #e6c6e8;
    --primary-soft: rgba(211, 166, 214, 0.12);
    --primary-ink: #e2c0e4;
    --on-primary: #2a102d;
    --accent: #e0bd6a;    --accent-soft: rgba(224, 189, 106, 0.12);  --accent-line: rgba(224, 189, 106, 0.35);
    --info: #7aa7f7;      --info-soft: rgba(122, 167, 247, 0.12);  --info-line: rgba(122, 167, 247, 0.35);

    --side-accent: #e0bd6a;

    --ring: 0 0 0 3px rgba(211, 166, 214, 0.25);
    --btn-shadow: rgba(0, 0, 0, 0.4);

    --logo-a: #f0cc6e;
    --logo-b: #9a4f93;
    --logo-c: #62306a;
    --logo-spark: #ecca74;
    --logo-word: linear-gradient(100deg, #d9a9dc 0%, #c98bb8 40%, #ecca74 75%, #d9a9dc 100%);
  }
}

================================================================================
FILE: frontend/src/styles/theme-dark.css
================================================================================
/* ==========================================================================
   Dark theme and the light / dark switch.
   The dark theme swaps the colour tokens from app.css and rich.css; the Emerald mist gradient
   (#10B981 → #0EA5E9) stays the same, so both modes share one identity.
   Selected with <html data-theme="dark">, set by src/theme/theme.ts (and before first paint by index.html).
   Loaded last (see main.tsx).
   ========================================================================== */

:root[data-theme="light"] { color-scheme: light; }

:root[data-theme="dark"] {
  color-scheme: dark;

  /* neutrals: deep ink-blue greys */
  --bg: #0b0e14;
  --bg-wash: radial-gradient(1100px 420px at 70% -120px, rgba(16, 185, 129, 0.07), transparent 70%),
             radial-gradient(800px 360px at 0% -80px, rgba(14, 165, 233, 0.05), transparent 70%);
  --surface: #13161e;
  --surface-2: #181b24;
  --surface-3: #1f232e;
  --hover: rgba(255, 255, 255, 0.045);
  --border: #282d39;
  --border-strong: #363c4a;
  --text: #eceff4;
  --text-2: #a7aebd;
  --text-3: #707889;

  /* emerald, lifted for contrast on dark */
  --primary: #10b981;
  --primary-hover: #34d399;
  --primary-soft: #0e2a22;
  --primary-ink: #6ee7b7;
  --on-primary: #ffffff;

  /* status colours */
  --success: #4ade80;   --success-soft: #0f2519;  --success-line: #1d4a31;
  --warning: #fbbf24;   --warning-soft: #2a2111;  --warning-line: #5b4416;
  --error: #f87171;     --error-soft: #2c1518;    --error-line: #5c2429;
  --info: #60a5fa;      --info-soft: #121f37;     --info-line: #1f3a66;
  --accent: #38bdf8;    --accent-soft: #0c2231;   --accent-line: #164a66;
  --gold: #38bdf8;

  /* depth: darker shadows, a faint light edge instead of a white one */
  --shadow-xs: 0 1px 2px rgba(0, 0, 0, 0.3);
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.3), 0 4px 14px -6px rgba(0, 0, 0, 0.35);
  --shadow-md: 0 18px 44px -18px rgba(0, 0, 0, 0.7), 0 3px 8px rgba(0, 0, 0, 0.3);
  --shadow-lift: 0 2px 4px rgba(0, 0, 0, 0.3), 0 14px 32px -14px rgba(0, 0, 0, 0.6);
  --ring: 0 0 0 3.5px rgba(16, 185, 129, 0.3);
  --btn-shadow: rgba(0, 0, 0, 0.45);

  --hairline: rgba(255, 255, 255, 0.07);
  --edge: inset 0 1px 0 rgba(255, 255, 255, 0.045);
  --dot: rgba(255, 255, 255, 0.045);
  --lift-1: 0 1px 2px rgba(0, 0, 0, 0.35);
  --lift-2: 0 1px 2px rgba(0, 0, 0, 0.3), 0 6px 14px -4px rgba(0, 0, 0, 0.35), 0 16px 32px -16px rgba(0, 0, 0, 0.5);
  --lift-3: 0 2px 4px rgba(0, 0, 0, 0.3), 0 14px 28px -8px rgba(0, 0, 0, 0.45), 0 30px 60px -24px rgba(0, 0, 0, 0.6);

  /* sidebar */
  --side-bg: #11141b;
  --side-bg-2: #11161a;
  --side-text: #9aa1b1;
  --side-text-strong: #eceff4;
  --side-hover: rgba(16, 185, 129, 0.08);
  --side-active: linear-gradient(90deg, rgba(16, 185, 129, 0.16), rgba(16, 185, 129, 0.03));
  --side-line: #222632;
  --side-accent-ink: #34d399;
}

/* ---- dark-only touches for the few places that draw white or light grey directly */
[data-theme="dark"] .sidebar {
  background:
    linear-gradient(180deg, rgba(19, 22, 30, 0.97), rgba(15, 18, 25, 0.97)),
    radial-gradient(var(--dot) 1px, transparent 1.2px) 0 0 / 18px 18px;
  box-shadow: 4px 0 24px -18px rgba(0, 0, 0, 0.8);
}
[data-theme="dark"] .sb-link:not(.active):hover { background: var(--hover); }
[data-theme="dark"] .sb-ind { box-shadow: var(--edge), 0 0 0 1px var(--hairline), 0 2px 4px rgba(0, 0, 0, 0.3), 0 8px 18px -10px rgba(0, 0, 0, 0.6); }
[data-theme="dark"] .ph { background: rgba(15, 18, 25, 0.72); box-shadow: 0 8px 24px -18px rgba(0, 0, 0, 0.9); }
[data-theme="dark"] .ph-state { background: rgba(31, 35, 46, 0.85); }
[data-theme="dark"] .login {
  background:
    radial-gradient(900px 520px at 50% -10%, rgba(16, 185, 129, 0.08), transparent 70%),
    radial-gradient(700px 420px at 50% 110%, rgba(14, 165, 233, 0.06), transparent 70%),
    var(--bg);
}
[data-theme="dark"] .login-card { box-shadow: 0 1px 2px rgba(0, 0, 0, 0.3), 0 12px 32px -12px rgba(0, 0, 0, 0.6); }
[data-theme="dark"] .input { background-color: var(--bg); box-shadow: inset 0 1px 2px rgba(0, 0, 0, 0.35); }
[data-theme="dark"] .input:focus { box-shadow: 0 0 0 4px rgba(var(--grad-a-rgb), 0.2); }
[data-theme="dark"] .segmented, [data-theme="dark"] .tabs { background: var(--bg); box-shadow: inset 0 1px 2px rgba(0, 0, 0, 0.4); }
[data-theme="dark"] .seg.is-active, [data-theme="dark"] .tab.is-active { background: var(--surface-3); box-shadow: 0 1px 2px rgba(0, 0, 0, 0.4), 0 0 0 1px var(--hairline); }
[data-theme="dark"] .switch-thumb { background: #f3f4f6; }
[data-theme="dark"] .tooltip,
[data-theme="dark"] .sidebar.is-collapsed [data-tip]::after,
[data-theme="dark"] .sb-toggle[data-tip]::after { background: var(--surface-3); border: 1px solid var(--border-strong); color: var(--text); }
[data-theme="dark"] .codebox.dark { background: #07090d; border-color: var(--border); }
[data-theme="dark"] .welcome .btn-solid { background: #ffffff; color: #047857; }
[data-theme="dark"] .gpu-sub.idle { color: #e3c25a; }
[data-theme="dark"] .rt-track { box-shadow: inset 0 1px 2px rgba(0, 0, 0, 0.4); }

/* ---- switching: colours fade instead of jumping */
.theme-switching, .theme-switching *, .theme-switching *::before, .theme-switching *::after {
  transition: background-color 0.35s ease, border-color 0.35s ease, color 0.35s ease, fill 0.35s ease, box-shadow 0.35s ease !important;
}

/* ---- diagonal sweep (View Transitions): the new theme is revealed over the old one by src/theme/theme.ts */
::view-transition-old(root), ::view-transition-new(root) { animation: none; mix-blend-mode: normal; }
::view-transition-new(root) { z-index: 2; }
::view-transition-old(root) { z-index: 1; }
.theme-sweep *:not(.theme-toggle, .theme-toggle *) { transition: none !important; }

/* ---- the sun / moon switch */
.theme-toggle {
  position: relative; width: 56px; height: 30px; flex: none; border-radius: 99px; border: 1px solid var(--hairline); cursor: pointer; padding: 0;
  background: linear-gradient(180deg, var(--surface-3), var(--surface-2)); box-shadow: inset 0 1px 2px rgba(16, 24, 40, 0.08);
  transition: background 0.3s, border-color 0.3s;
}
.theme-toggle:hover { border-color: var(--border-strong); }
.tt-knob {
  position: absolute; top: 2px; left: 2px; width: 24px; height: 24px; border-radius: 50%; display: grid; place-items: center; color: #fff;
  background: var(--primary-grad); box-shadow: 0 2px 6px -1px rgba(var(--grad-a-rgb), 0.55);
  transition: transform 0.4s cubic-bezier(0.34, 1.4, 0.64, 1), background 0.3s;
}
.tt-knob svg { position: absolute; transition: opacity 0.25s, transform 0.4s cubic-bezier(0.34, 1.4, 0.64, 1); }
.tt-moon { opacity: 0; transform: rotate(-60deg) scale(0.6); }
.theme-toggle.is-dark .tt-knob { transform: translateX(26px); background: linear-gradient(135deg, #6366F1, #A855F7); box-shadow: 0 2px 8px -1px rgba(129, 140, 248, 0.6); }
.theme-toggle.is-dark .tt-sun { opacity: 0; transform: rotate(60deg) scale(0.6); }
.theme-toggle.is-dark .tt-moon { opacity: 1; transform: none; }
.ph-sep { width: 1px; height: 24px; background: var(--border); margin: 0 2px; }
.login-theme { position: fixed; top: 18px; right: 20px; z-index: 10; }

================================================================================
FILE: frontend/src/styles/theme-teal.css
================================================================================
/* Deep Teal theme. Active when <html data-theme="teal"> (set in src/theme/theme.ts).
   To switch theme, set ACCENT_THEME ("aubergine", "teal" or "blue") in src/theme/theme.ts; nothing else changes.
   Contrast: primary #0f766e on white 5.5:1, white on #0f766e 5.5:1; dark-mode primary #2dd4bf on #141518 10:1. */
:root[data-theme="teal"] {
  --bg: #f6f7f7;
  --surface: #ffffff;
  --surface-2: #fafafa;
  --surface-3: #f0f2f2;
  --hover: rgba(17, 24, 39, 0.04);
  --border: #e5e7e8;
  --border-strong: #d2d6d8;
  --text: #16191d;
  --text-2: #5f666d;
  --text-3: #959ba1;

  --primary: #0f766e;
  --primary-hover: #115e59;
  --primary-soft: #e3f3f0;
  --primary-ink: #115e59;
  --on-primary: #ffffff;
  /* info moves to blue so "Running" badges stay distinct from the teal accent */
  --info: #2563c9;      --info-soft: #edf3fd;     --info-line: #bfd3f5;

  --ring: 0 0 0 3px rgba(15, 118, 110, 0.2);
  --btn-shadow: rgba(8, 60, 55, 0.3);

}

@media (prefers-color-scheme: dark) {
  :root[data-theme="teal"] {
    --bg: #0c0d0f;
    --surface: #141518;
    --surface-2: #18191d;
    --surface-3: #1e2024;
    --hover: rgba(255, 255, 255, 0.04);
    --border: #26282d;
    --border-strong: #34373d;
    --text: #ececea;
    --text-2: #9ea1a7;
    --text-3: #6c7077;

    --primary: #2dd4bf;
    --primary-hover: #5eead4;
    --primary-soft: rgba(45, 212, 191, 0.12);
    --primary-ink: #5eead4;
    --on-primary: #042f2c;
    --info: #7aa7f7;      --info-soft: rgba(122, 167, 247, 0.12);  --info-line: rgba(122, 167, 247, 0.35);

    --ring: 0 0 0 3px rgba(45, 212, 191, 0.25);
    --btn-shadow: rgba(0, 0, 0, 0.4);
  }
}

================================================================================
FILE: frontend/src/theme/theme.ts
================================================================================
// Model Eval theme. The look lives in src/styles/app.css (light tokens) and src/styles/theme-dark.css (dark tokens)
// as CSS variables, selected by <html data-theme="light|dark">.
// The choice is saved in this browser; until you pick one, the app follows the system setting.
// index.html sets data-theme before first paint so the page never flashes the wrong colours.
// Emerald mist: #10B981 → #0EA5E9. Charts draw the main series in the emerald end.
import { useEffect, useState } from "react";

export const BRAND_COLOR = "#10b981";
/** @deprecated kept for older imports; same as BRAND_COLOR */
export const BRAND_BLUE = BRAND_COLOR;

export type Theme = "light" | "dark";

const KEY = "model-eval-theme";
const EVENT = "model-eval:theme";
const media = () => window.matchMedia("(prefers-color-scheme: dark)");

export const savedTheme = (): Theme | null => {
  try {
    const t = localStorage.getItem(KEY);
    return t === "dark" || t === "light" ? t : null;
  } catch { return null; }
};
export const currentTheme = (): Theme => {
  const t = document.documentElement.dataset.theme;
  if (t === "dark" || t === "light") return t;
  return savedTheme() || (media().matches ? "dark" : "light");
};

// Switching to dark sweeps in diagonally from the bottom-left corner to the top right;
// switching to light sweeps from the top-right corner to the bottom left.
// Uses the View Transitions API where the browser has it (Chrome, Edge); elsewhere the colours simply fade.
const SWEEP: Record<Theme, [string, string]> = {
  dark: ["polygon(0% 100%, 0% 100%, 0% 100%)", "polygon(0% 100%, 0% -100%, 200% 100%)"],
  light: ["polygon(100% 0%, 100% 0%, 100% 0%)", "polygon(100% 0%, 100% 200%, -100% 0%)"],
};

function setThemeAttr(t: Theme) {
  document.documentElement.dataset.theme = t;
  document.querySelector('meta[name="theme-color"]')?.setAttribute("content", t === "dark" ? "#0b0e14" : "#f4f5f9");
  window.dispatchEvent(new CustomEvent<Theme>(EVENT, { detail: t }));
}

type ViewTransitionDoc = Document & {
  startViewTransition?: (cb: () => void) => { ready: Promise<void>; finished: Promise<void> };
};

export function applyTheme(t: Theme, { animate = true }: { animate?: boolean } = {}) {
  const el = document.documentElement;
  const doc = document as ViewTransitionDoc;
  const reduce = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  if (animate && !reduce && doc.startViewTransition) {
    el.classList.add("theme-sweep");
    const vt = doc.startViewTransition(() => setThemeAttr(t));
    vt.ready.then(() => {
      el.animate({ clipPath: SWEEP[t] }, { duration: 750, easing: "cubic-bezier(.65, 0, .35, 1)", pseudoElement: "::view-transition-new(root)" });
    }).catch(() => {});
    vt.finished.finally(() => el.classList.remove("theme-sweep"));
    return;
  }
  if (animate) el.classList.add("theme-switching"); // fallback: fade colours for a moment
  setThemeAttr(t);
  if (animate) setTimeout(() => el.classList.remove("theme-switching"), 450);
}

/** The current theme and a function that flips it (and remembers the choice). */
export function useTheme(): [Theme, () => void] {
  const [theme, setTheme] = useState<Theme>(currentTheme);
  useEffect(() => {
    const onTheme = (e: Event) => setTheme((e as CustomEvent<Theme>).detail);
    const onSystem = () => { if (!savedTheme()) applyTheme(media().matches ? "dark" : "light", { animate: false }); };
    window.addEventListener(EVENT, onTheme);
    const mq = media();
    mq.addEventListener("change", onSystem);
    return () => { window.removeEventListener(EVENT, onTheme); mq.removeEventListener("change", onSystem); };
  }, []);
  const toggle = () => {
    const t: Theme = currentTheme() === "dark" ? "light" : "dark";
    try { localStorage.setItem(KEY, t); } catch { /* private mode */ }
    applyTheme(t);
  };
  return [theme, toggle];
}

================================================================================
FILE: frontend/src/ui/icons.tsx
================================================================================
// Lightweight inline SVG icons (24×24, 1.75 stroke, currentColor). They replace @mui/icons-material:
// each is a tiny component, so only the icons a page uses end up in its bundle.
import type { CSSProperties, ReactNode } from "react";

export interface IconProps {
  size?: number;
  className?: string;
  style?: CSSProperties;
  title?: string;
}

function make(paths: ReactNode, fill = false) {
  return function Icon({ size = 18, className, style, title }: IconProps) {
    return (
      <svg width={size} height={size} viewBox="0 0 24 24" fill={fill ? "currentColor" : "none"} stroke={fill ? "none" : "currentColor"}
        strokeWidth={1.75} strokeLinecap="round" strokeLinejoin="round" className={`icon${className ? ` ${className}` : ""}`}
        style={style} aria-hidden={title ? undefined : true} role={title ? "img" : undefined}>
        {title && <title>{title}</title>}
        {paths}
      </svg>
    );
  };
}

export const MenuIcon = make(<><path d="M4 7h16" /><path d="M4 12h16" /><path d="M4 17h16" /></>);
export const CloseIcon = make(<><path d="M6 6l12 12" /><path d="M18 6L6 18" /></>);
export const DashboardIcon = make(<><rect x="3.5" y="3.5" width="7" height="9" rx="1.5" /><rect x="13.5" y="3.5" width="7" height="5" rx="1.5" /><rect x="13.5" y="11.5" width="7" height="9" rx="1.5" /><rect x="3.5" y="15.5" width="7" height="5" rx="1.5" /></>);
export const AddCircleIcon = make(<><circle cx="12" cy="12" r="8.5" /><path d="M12 8.5v7" /><path d="M8.5 12h7" /></>);
export const ListIcon = make(<><path d="M9 7h11" /><path d="M9 12h11" /><path d="M9 17h11" /><circle cx="5" cy="7" r=".9" fill="currentColor" /><circle cx="5" cy="12" r=".9" fill="currentColor" /><circle cx="5" cy="17" r=".9" fill="currentColor" /></>);
export const ExploreIcon = make(<><circle cx="11" cy="11" r="6.5" /><path d="M20 20l-4.2-4.2" /><path d="M8.5 11h5" /><path d="M11 8.5v5" /></>);
export const InsightsIcon = make(<><path d="M4 19h16" /><path d="M6 15l4-5 3 3 5-7" /><circle cx="18" cy="6" r="1.2" fill="currentColor" /></>);
export const DocumentIcon = make(<><path d="M14 3.5H7.5A1.5 1.5 0 0 0 6 5v14a1.5 1.5 0 0 0 1.5 1.5h9A1.5 1.5 0 0 0 18 19V7.5z" /><path d="M14 3.5V7.5h4" /><path d="M9 12.5h6" /><path d="M9 16h6" /></>);
export const BookIcon = make(<><path d="M4 5.5A1.5 1.5 0 0 1 5.5 4H11v15H5.5A1.5 1.5 0 0 0 4 20.5z" /><path d="M20 5.5A1.5 1.5 0 0 0 18.5 4H13v15h5.5a1.5 1.5 0 0 1 1.5 1.5z" /></>);
export const SettingsIcon = make(<><circle cx="12" cy="12" r="3" /><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06A1.65 1.65 0 0 0 4.68 15a1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06A1.65 1.65 0 0 0 9 4.68a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06A1.65 1.65 0 0 0 19.4 9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 1 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z" /></>);
export const LogoutIcon = make(<><path d="M15 4h3.5A1.5 1.5 0 0 1 20 5.5v13a1.5 1.5 0 0 1-1.5 1.5H15" /><path d="M10 16l-4-4 4-4" /><path d="M6 12h10" /></>);
export const InfoIcon = make(<><circle cx="12" cy="12" r="8.5" /><path d="M12 11v5" /><circle cx="12" cy="8" r=".6" fill="currentColor" /></>);
export const CheckCircleIcon = make(<><circle cx="12" cy="12" r="8.5" /><path d="M8.5 12.2l2.4 2.4 4.6-4.9" /></>);
export const ErrorIcon = make(<><circle cx="12" cy="12" r="8.5" /><path d="M12 7.5v5.5" /><circle cx="12" cy="16.2" r=".6" fill="currentColor" /></>);
export const CancelIcon = make(<><circle cx="12" cy="12" r="8.5" /><path d="M9.2 9.2l5.6 5.6" /><path d="M14.8 9.2l-5.6 5.6" /></>);
export const WarningIcon = make(<><path d="M10.3 4.3L3 17.5A2 2 0 0 0 4.7 20.5h14.6a2 2 0 0 0 1.7-3L13.7 4.3a2 2 0 0 0-3.4 0z" /><path d="M12 9.5v4" /><circle cx="12" cy="16.8" r=".6" fill="currentColor" /></>);
export const SearchIcon = make(<><circle cx="11" cy="11" r="6.5" /><path d="M20 20l-4.2-4.2" /></>);
export const RemoveCircleIcon = make(<><circle cx="12" cy="12" r="8.5" /><path d="M8.5 12h7" /></>);
export const PlayCircleIcon = make(<><circle cx="12" cy="12" r="8.5" /><path d="M10.5 9v6l4.5-3z" /></>);
export const TrophyIcon = make(<><path d="M8 4h8v5a4 4 0 0 1-8 0z" /><path d="M16 5.5h2.5a1.5 1.5 0 0 1 0 3.5H16" /><path d="M8 5.5H5.5a1.5 1.5 0 0 0 0 3.5H8" /><path d="M12 13v3.5" /><path d="M8.5 20h7" /><path d="M9.5 16.5h5V20h-5z" /></>);
export const FlagIcon = make(<><path d="M5 21V4.5" /><path d="M5 4.5h11l-2 4 2 4H5" /></>);
export const HistoryIcon = make(<><path d="M3.5 12a8.5 8.5 0 1 0 2.5-6" /><path d="M3.5 4.5V8h3.5" /><path d="M12 8v4.5l3 2" /></>);
export const VerifiedIcon = make(<><path d="M12 3l2.2 1.6 2.7-.1.9 2.6 2.2 1.6-.8 2.6.8 2.6-2.2 1.6-.9 2.6-2.7-.1L12 21l-2.2-1.6-2.7.1-.9-2.6L4 15.3l.8-2.6L4 10.1l2.2-1.6.9-2.6 2.7.1z" /><path d="M8.8 12.2l2.2 2.2 4.2-4.4" /></>);
export const ExpandMoreIcon = make(<path d="M6.5 9.5l5.5 5.5 5.5-5.5" />);
export const ExpandLessIcon = make(<path d="M6.5 14.5L12 9l5.5 5.5" />);
export const ChevronRightIcon = make(<path d="M9.5 6.5l5.5 5.5-5.5 5.5" />);
export const ChevronLeftIcon = make(<path d="M14.5 6.5L9 12l5.5 5.5" />);
export const RobotIcon = make(<><rect x="4.5" y="8" width="15" height="11" rx="3" /><path d="M12 4.5V8" /><circle cx="12" cy="4" r=".9" fill="currentColor" /><circle cx="9.2" cy="13" r="1.1" fill="currentColor" /><circle cx="14.8" cy="13" r="1.1" fill="currentColor" /><path d="M9.5 16.3h5" /><path d="M2.5 12.5v2.5" /><path d="M21.5 12.5v2.5" /></>);
export const RocketIcon = make(<><path d="M14 4.5c3-1 5.5-1 5.5-1s0 2.5-1 5.5L13 14.5 9.5 11z" /><path d="M9.5 11L6 10.5 8.5 8h4" /><path d="M13 14.5l.5 3.5 2.5-2.5v-4" /><path d="M7 17c-1 .5-2 2.5-2 2.5s2-1 2.5-2" /><circle cx="15.5" cy="8.5" r="1.2" /></>);
export const ColumnsIcon = make(<><rect x="3.5" y="4.5" width="17" height="15" rx="1.5" /><path d="M9.2 4.5v15" /><path d="M14.8 4.5v15" /></>);
export const MemoryIcon = make(<><rect x="6" y="6" width="12" height="12" rx="1.5" /><rect x="9.5" y="9.5" width="5" height="5" rx=".5" /><path d="M9 3v3M15 3v3M9 18v3M15 18v3M3 9h3M3 15h3M18 9h3M18 15h3" /></>);
export const BuildIcon = make(<path d="M14.7 6.3a4 4 0 0 0-5.2 5.2L4 17v3h3l5.5-5.5a4 4 0 0 0 5.2-5.2l-2.5 2.5-2.5-.5-.5-2.5z" />);
export const TuneIcon = make(<><path d="M4 7h9" /><path d="M17 7h3" /><circle cx="15" cy="7" r="2" /><path d="M4 17h3" /><path d="M11 17h9" /><circle cx="9" cy="17" r="2" /></>);
export const GitHubIcon = make(<path d="M12 2.5a9.5 9.5 0 0 0-3 18.5c.48.09.65-.2.65-.46v-1.6c-2.64.57-3.2-1.27-3.2-1.27-.43-1.1-1.06-1.4-1.06-1.4-.86-.59.07-.58.07-.58.96.07 1.46.98 1.46.98.85 1.45 2.22 1.03 2.76.79.09-.62.33-1.03.6-1.27-2.1-.24-4.32-1.05-4.32-4.7 0-1.03.37-1.88.98-2.54-.1-.24-.43-1.21.09-2.52 0 0 .8-.26 2.62.97a9.1 9.1 0 0 1 4.77 0c1.82-1.23 2.62-.97 2.62-.97.52 1.31.19 2.28.09 2.52.61.66.98 1.51.98 2.54 0 3.66-2.23 4.46-4.35 4.7.34.3.65.88.65 1.78v2.64c0 .26.17.56.66.46A9.5 9.5 0 0 0 12 2.5z" />, true);
export const ArticleIcon = make(<><rect x="4.5" y="3.5" width="15" height="17" rx="1.5" /><path d="M8 8h8" /><path d="M8 12h8" /><path d="M8 16h5" /></>);
export const LightbulbIcon = make(<><path d="M9 17.5h6" /><path d="M10 20.5h4" /><path d="M12 3.5a5.5 5.5 0 0 0-3.2 10c.5.4.7.9.7 1.5v.5h5v-.5c0-.6.3-1.1.7-1.5A5.5 5.5 0 0 0 12 3.5z" /></>);
export const EditIcon = make(<><path d="M4 20h4L19 9a2.1 2.1 0 0 0-3-3L5 17z" /><path d="M14 8l3 3" /></>);
export const UploadIcon = make(<><path d="M14 3.5H7.5A1.5 1.5 0 0 0 6 5v14a1.5 1.5 0 0 0 1.5 1.5h9A1.5 1.5 0 0 0 18 19V7.5z" /><path d="M14 3.5V7.5h4" /><path d="M12 17v-6" /><path d="M9.5 13.5L12 11l2.5 2.5" /></>);
export const DownloadIcon = make(<><path d="M12 4v11" /><path d="M7.5 10.5L12 15l4.5-4.5" /><path d="M5 20h14" /></>);
export const CopyIcon = make(<><rect x="8.5" y="8.5" width="11" height="11" rx="2" /><path d="M15.5 8.5V6a1.5 1.5 0 0 0-1.5-1.5H6A1.5 1.5 0 0 0 4.5 6v8A1.5 1.5 0 0 0 6 15.5h2.5" /></>);
export const CheckIcon = make(<path d="M5 12.5l4.5 4.5L19 7.5" />);
export const ExternalIcon = make(<><path d="M14 4.5h5.5V10" /><path d="M19.5 4.5L11 13" /><path d="M18 14v4.5a1.5 1.5 0 0 1-1.5 1.5h-11A1.5 1.5 0 0 1 4 18.5v-11A1.5 1.5 0 0 1 5.5 6H10" /></>);
export const ArrowRightIcon = make(<><path d="M5 12h14" /><path d="M13 6l6 6-6 6" /></>);
export const ServerIcon = make(<><rect x="4" y="4" width="16" height="7" rx="1.5" /><rect x="4" y="13" width="16" height="7" rx="1.5" /><circle cx="8" cy="7.5" r=".8" fill="currentColor" /><circle cx="8" cy="16.5" r=".8" fill="currentColor" /></>);
export const SunIcon = make(<><circle cx="12" cy="12" r="4" /><path d="M12 2.5v2M12 19.5v2M4.6 4.6 6 6M18 18l1.4 1.4M2.5 12h2M19.5 12h2M4.6 19.4 6 18M18 6l1.4-1.4" /></>);
export const MoonIcon = make(<path d="M20 14.5A8 8 0 0 1 9.5 4a8 8 0 1 0 10.5 10.5Z" />);
export const MonitorIcon = make(<><rect x="3" y="4.5" width="18" height="12" rx="2" /><path d="M8.5 20h7M12 16.5V20" /></>);
export const GaugeIcon = make(<><path d="M4.5 17a8.5 8.5 0 1 1 15 0" /><path d="M12 13l3.5-4" /><circle cx="12" cy="13.2" r="1.3" /></>);
export const BoltIcon = make(<path d="M13 2.5 4.5 13.5H12l-1 8 8.5-11H12l1-8Z" />);
export const LayersIcon = make(<><path d="M12 3 2.5 8 12 13l9.5-5L12 3Z" /><path d="m2.5 12.5 9.5 5 9.5-5" /><path d="m2.5 16.5 9.5 5 9.5-5" /></>);
export const SparkleIcon = make(<><path d="M12 3.5 13.8 9a2 2 0 0 0 1.2 1.2l5.5 1.8-5.5 1.8a2 2 0 0 0-1.2 1.2L12 20.5 10.2 15A2 2 0 0 0 9 13.8L3.5 12 9 10.2A2 2 0 0 0 10.2 9L12 3.5Z" /></>);
export const ShieldIcon = make(<><path d="M12 3 4.5 6v5.5c0 4.5 3.2 8.3 7.5 9.5 4.3-1.2 7.5-5 7.5-9.5V6L12 3Z" /><path d="m9 12 2.2 2.2L15.5 10" /></>);
export const ClockIcon = make(<><circle cx="12" cy="12" r="8.5" /><path d="M12 7.5V12l3 2" /></>);
export const RefreshIcon = make(<><path d="M19.5 12a7.5 7.5 0 1 1-2.2-5.3" /><path d="M19.5 4.5v4h-4" /></>);
export const CloudOffIcon = make(<><path d="M7 18.5h10a4 4 0 0 0 1.3-7.8A6 6 0 0 0 9 7.6" /><path d="M6.2 9.5A4.5 4.5 0 0 0 7 18.5" /><path d="M3.5 3.5l17 17" /></>);
export const GlobeIcon = make(<><circle cx="12" cy="12" r="8.5" /><path d="M3.5 12h17" /><path d="M12 3.5c2.4 2.4 3.5 5.3 3.5 8.5s-1.1 6.1-3.5 8.5c-2.4-2.4-3.5-5.3-3.5-8.5s1.1-6.1 3.5-8.5z" /></>);
export const BugIcon = make(<><rect x="7.5" y="8" width="9" height="12" rx="4.5" /><path d="M9.5 8V6.5a2.5 2.5 0 0 1 5 0V8" /><path d="M3.5 13h4M16.5 13h4M4.5 8.5l3 1.5M19.5 8.5l-3 1.5M4.5 18.5l3-1.5M19.5 18.5l-3-1.5M12 11v9" /></>);
export const TargetIcon = make(<><circle cx="12" cy="12" r="8.5" /><circle cx="12" cy="12" r="4.5" /><circle cx="12" cy="12" r="1" fill="currentColor" /></>);
export const CircleIcon = make(<circle cx="12" cy="12" r="8" />);
export const TrashIcon = make(<><path d="M4.5 7h15" /><path d="M9.5 7V5a1.5 1.5 0 0 1 1.5-1.5h2A1.5 1.5 0 0 1 14.5 5v2" /><path d="M6.5 7l.8 12a1.5 1.5 0 0 0 1.5 1.4h6.4a1.5 1.5 0 0 0 1.5-1.4l.8-12" /></>);

================================================================================
FILE: frontend/src/ui/index.tsx
================================================================================
// The app's own UI kit: small components over hand-written CSS (src/styles). It replaces @mui/material.
// Every component takes className and style, so a page can add a one-off touch without new CSS.
import {
  forwardRef, useEffect, useId, useLayoutEffect, useRef, useState, useSyncExternalStore,
  type AnchorHTMLAttributes, type ButtonHTMLAttributes, type ChangeEvent, type CSSProperties, type HTMLAttributes,
  type InputHTMLAttributes, type ReactNode, type SelectHTMLAttributes, type TextareaHTMLAttributes,
} from "react";
import { createPortal } from "react-dom";
import { Link as RouterLink } from "react-router-dom";
import { CheckCircleIcon, ErrorIcon, InfoIcon, WarningIcon } from "./icons";
import { useTheme } from "../theme/theme";

export const cx = (...parts: (string | false | null | undefined | 0)[]) => parts.filter(Boolean).join(" ");

// ---------------------------------------------------------------- hooks

/** A CSS media query as React state (replaces MUI's useMediaQuery). */
export function useMediaQuery(query: string): boolean {
  return useSyncExternalStore(
    (cb) => {
      const m = window.matchMedia(query);
      m.addEventListener("change", cb);
      return () => m.removeEventListener("change", cb);
    },
    () => window.matchMedia(query).matches,
    () => false,
  );
}

/** Breakpoints, same as the CSS: sm 600px, md 900px, lg 1200px. */
export const BP = { sm: 600, md: 900, lg: 1200 } as const;
export const useUp = (bp: keyof typeof BP) => useMediaQuery(`(min-width: ${BP[bp]}px)`);
/** The app is light mode only; kept so chart code can still ask. */
/** True while the app is in dark mode (follows the light / dark switch). */
export const useDark = (): boolean => useTheme()[0] === "dark";

// ---------------------------------------------------------------- layout

type Gap = 0 | 2 | 4 | 6 | 8 | 10 | 12 | 16 | 20 | 24 | 32;
interface FlexProps extends HTMLAttributes<HTMLDivElement> {
  gap?: Gap; align?: CSSProperties["alignItems"]; justify?: CSSProperties["justifyContent"]; wrap?: boolean;
}

/** Horizontal flex row (items centred by default). */
export function Row({ gap = 8, align = "center", justify, wrap, className, style, ...rest }: FlexProps) {
  return <div className={cx("row", wrap && "wrap", className)} style={{ gap, alignItems: align, justifyContent: justify, ...style }} {...rest} />;
}

/** Vertical flex column. */
export function Stack({ gap = 8, align, justify, className, style, ...rest }: FlexProps) {
  return <div className={cx("stack", className)} style={{ gap, alignItems: align, justifyContent: justify, ...style }} {...rest} />;
}

/** A 12-column responsive grid; put <Col xs md lg> inside. */
export function Grid({ gap = 16, className, style, ...rest }: HTMLAttributes<HTMLDivElement> & { gap?: number }) {
  return <div className={cx("grid12", className)} style={{ gap, ...style }} {...rest} />;
}
type Span = 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12;
export function Col({ xs = 12, sm, md, lg, className, ...rest }: HTMLAttributes<HTMLDivElement> & { xs?: Span; sm?: Span; md?: Span; lg?: Span }) {
  return <div className={cx(`c-${xs}`, sm && `sm-${sm}`, md && `md-${md}`, lg && `lg-${lg}`, "col", className)} {...rest} />;
}

/** Text with the kit's sizes and tones: size sm = 13px body, xs = 12px caption. */
export function Text({ as: As = "div", size, tone, weight, className, ...rest }: HTMLAttributes<HTMLElement> & {
  as?: "div" | "span" | "p"; size?: "sm" | "xs" | "md"; tone?: "muted" | "faint" | "success" | "error" | "warning" | "info" | "primary";
  weight?: 500 | 600 | 700;
}) {
  const toneCls = tone === "muted" || tone === "faint" ? tone : tone ? `c-${tone}` : undefined;
  return <As className={cx(size === "sm" ? "text-sm" : size === "xs" ? "text-xs" : undefined, toneCls, weight && `fw-${weight}`, className)} {...rest} />;
}

export const Spacer = () => <div className="grow" />;
export const Divider = ({ className, style }: { className?: string; style?: CSSProperties }) => <hr className={cx("divider", className)} style={style} />;

// ---------------------------------------------------------------- surfaces

export function Card({ className, flat, ...rest }: HTMLAttributes<HTMLDivElement> & { flat?: boolean }) {
  return <div className={cx("card", flat && "card-flat", className)} {...rest} />;
}
export function CardBody({ className, as: As = "div", ...rest }: HTMLAttributes<HTMLElement> & { as?: "div" | "form" } & { onSubmit?: (e: React.FormEvent<HTMLFormElement>) => void; noValidate?: boolean }) {
  return <As className={cx("card-body", className)} {...(rest as HTMLAttributes<HTMLElement>)} />;
}

/** Card heading: a title, an optional muted line under it and actions on the right. */
/** With `icon`, the title gets an icon tile on its left and a rule underneath (iconTone: "sky" or "gold" recolours the tile). */
export function CardHeader({ title, sub, right, className, icon, iconTone }: {
  title: ReactNode; sub?: ReactNode; right?: ReactNode; className?: string; icon?: ReactNode; iconTone?: "sky" | "gold";
}) {
  if (icon) {
    return (
      <div className={cx("card-head has-ico", className)}>
        <span className={cx("card-ico", iconTone)}>{icon}</span>
        <div className="grow minw0">
          <div className="card-title">{title}</div>
          {sub && <div className="text-sm muted truncate">{sub}</div>}
        </div>
        {right}
      </div>
    );
  }
  return (
    <div className={cx("card-head", className)}>
      <div className="row" style={{ gap: 8 }}>
        <div className="card-title grow">{title}</div>
        {right}
      </div>
      {sub && <div className="text-sm muted" style={{ marginTop: 2 }}>{sub}</div>}
    </div>
  );
}

// ---------------------------------------------------------------- buttons & links

export type ButtonVariant = "solid" | "outline" | "ghost" | "soft" | "danger";
interface ButtonOwnProps {
  variant?: ButtonVariant; size?: "sm" | "md" | "lg"; fullWidth?: boolean; startIcon?: ReactNode; endIcon?: ReactNode;
  /** Router path: renders a react-router link. */
  to?: string;
  /** Plain URL: renders an <a>. */
  href?: string; target?: string; rel?: string; download?: boolean | string;
}
type ButtonProps = ButtonOwnProps & Omit<ButtonHTMLAttributes<HTMLButtonElement>, "type"> & { type?: "button" | "submit" | "reset" };

export function Button({ variant = "ghost", size = "md", fullWidth, startIcon, endIcon, to, href, target, rel, download,
  className, children, type = "button", disabled, ...rest }: ButtonProps) {
  const cls = cx("btn", `btn-${variant}`, `btn-${size}`, fullWidth && "btn-block", disabled && "is-disabled", className);
  const inner = <>{startIcon && <span className="btn-icon">{startIcon}</span>}{children}{endIcon && <span className="btn-icon">{endIcon}</span>}</>;
  if (to && !disabled) return <RouterLink to={to} className={cls} onClick={rest.onClick as never} title={rest.title} style={rest.style}>{inner}</RouterLink>;
  if (href && !disabled)
    return <a href={href} target={target} rel={rel} download={download} className={cls} title={rest.title} style={rest.style}
      onClick={rest.onClick as never}>{inner}</a>;
  return <button type={type} className={cls} disabled={disabled} {...rest}>{inner}</button>;
}

export function IconButton({ className, label, size = "md", ...rest }: ButtonHTMLAttributes<HTMLButtonElement> & { label: string; size?: "sm" | "md" }) {
  return <button type="button" aria-label={label} title={label} className={cx("icon-btn", `icon-btn-${size}`, className)} {...rest} />;
}

export function ButtonGroup({ className, ...rest }: HTMLAttributes<HTMLDivElement>) {
  return <div className={cx("btn-group", className)} role="group" {...rest} />;
}

/** A text link: `to` for app routes, `href` for anything else (external links open in a new tab). */
export function Link({ to, href, className, external, children, ...rest }: AnchorHTMLAttributes<HTMLAnchorElement> & { to?: string; external?: boolean }) {
  if (to) return <RouterLink to={to} className={cx("link", className)} {...rest}>{children}</RouterLink>;
  const ext = external ?? /^https?:/.test(href ?? "");
  return <a href={href} className={cx("link", className)} {...(ext ? { target: "_blank", rel: "noopener" } : {})} {...rest}>{children}</a>;
}

/** An outside web address shown in full (never shortened to a label), opening in a new tab. Long addresses
 *  wrap at any character so they never push a table or card wider, in light and dark mode alike. */
export function UrlLink({ href, className, ...rest }: Omit<AnchorHTMLAttributes<HTMLAnchorElement>, "children" | "href"> & { href: string }) {
  return <a href={href} className={cx("link url-full", className)} target="_blank" rel="noopener noreferrer" {...rest}>{href}</a>;
}

/** Looks like a link, acts as a button. */
export function LinkButton({ className, ...rest }: ButtonHTMLAttributes<HTMLButtonElement>) {
  return <button type="button" className={cx("link link-btn", className)} {...rest} />;
}

// ---------------------------------------------------------------- feedback

export type Tone = "neutral" | "primary" | "info" | "success" | "warning" | "error" | "accent";

export function Badge({ tone = "neutral", variant = "soft", size = "md", className, children, label, mono, ...rest }:
  HTMLAttributes<HTMLSpanElement> & { tone?: Tone; variant?: "soft" | "outline" | "solid"; size?: "sm" | "md"; label?: ReactNode; mono?: boolean }) {
  return (
    <span className={cx("badge", `badge-${tone}`, `badge-${variant}`, size === "sm" && "badge-sm", mono && "mono", className)} {...rest}>
      {variant !== "outline" && tone !== "neutral" && size !== "sm" && <span className="badge-dot" />}
      {label ?? children}
    </span>
  );
}

const ALERT_ICON = { info: InfoIcon, success: CheckCircleIcon, warning: WarningIcon, error: ErrorIcon };
export function Alert({ tone = "info", title, className, children, icon = true, ...rest }:
  Omit<HTMLAttributes<HTMLDivElement>, "title"> & { tone?: "info" | "success" | "warning" | "error"; title?: ReactNode; icon?: boolean }) {
  const I = ALERT_ICON[tone];
  return (
    <div role={tone === "error" ? "alert" : "status"} className={cx("alert", `alert-${tone}`, className)} {...rest}>
      {icon && <I size={18} className="alert-icon" />}
      <div className="alert-body">{title && <div className="alert-title">{title}</div>}{children}</div>
    </div>
  );
}

export function Spinner({ size = 22, className, style }: { size?: number; className?: string; style?: CSSProperties }) {
  return <span className={cx("spinner", className)} style={{ width: size, height: size, ...style }} role="progressbar" aria-label="Loading" />;
}

/** A centred spinner block, for a page or card that is still loading. */
export function Loading({ pad = 48, full }: { pad?: number; full?: boolean }) {
  return <div className="center" style={{ padding: pad, minHeight: full ? "calc(100 * var(--vh, 1vh))" : undefined }}><Spinner size={28} /></div>;
}

export function Empty({ children, className, style }: { children: ReactNode; className?: string; style?: CSSProperties }) {
  return <div className={cx("empty", className)} style={style}>{children}</div>;
}

// ---------------------------------------------------------------- tabs & segmented

export function Tabs<T extends string>({ value, onChange, items, className }: {
  value: T; onChange: (v: T) => void; items: { value: T; label: ReactNode; icon?: ReactNode }[]; className?: string;
}) {
  return (
    <div className={cx("tabs", className)} role="tablist">
      {items.map((it) => (
        <button key={it.value} type="button" role="tab" aria-selected={it.value === value}
          className={cx("tab", it.value === value && "is-active")} onClick={() => onChange(it.value)}>
          {it.icon}{it.label}
        </button>
      ))}
    </div>
  );
}

export function Segmented<T extends string>({ value, onChange, items, size = "md", className }: {
  value: T; onChange: (v: T) => void; items: { value: T; label: ReactNode; title?: string }[]; size?: "sm" | "md"; className?: string;
}) {
  return (
    <div className={cx("segmented", size === "sm" && "segmented-sm", className)} role="radiogroup">
      {items.map((it) => (
        <button key={it.value} type="button" role="radio" aria-checked={it.value === value} title={it.title}
          className={cx("seg", it.value === value && "is-active")} onClick={() => onChange(it.value)}>{it.label}</button>
      ))}
    </div>
  );
}

// ---------------------------------------------------------------- form fields

interface FieldShell { label?: ReactNode; helperText?: ReactNode; error?: boolean; fullWidth?: boolean; className?: string; style?: CSSProperties; size?: "sm" | "md" }

function Shell({ id, label, helperText, error, fullWidth = true, className, style, children }: FieldShell & { id: string; children: ReactNode }) {
  return (
    <div className={cx("field", fullWidth && "field-block", error && "has-error", className)} style={style}>
      {label && <label className="field-label" htmlFor={id}>{label}</label>}
      {children}
      {helperText !== undefined && helperText !== " " && <div className="field-help">{helperText}</div>}
    </div>
  );
}

type InputProps = FieldShell & Omit<InputHTMLAttributes<HTMLInputElement>, "size" | "className" | "style"> & { inputStyle?: CSSProperties };
export const TextField = forwardRef<HTMLInputElement, InputProps>(function TextField(
  { label, helperText, error, fullWidth, className, style, size = "md", inputStyle, id, ...rest }, ref) {
  const auto = useId();
  const fid = id ?? auto;
  return (
    <Shell id={fid} label={label} helperText={helperText} error={error} fullWidth={fullWidth} className={className} style={style}>
      <input ref={ref} id={fid} className={cx("input", size === "sm" && "input-sm")} aria-invalid={error || undefined} style={inputStyle} {...rest} />
    </Shell>
  );
});

type AreaProps = FieldShell & Omit<TextareaHTMLAttributes<HTMLTextAreaElement>, "className" | "style"> & { inputStyle?: CSSProperties };
export function TextArea({ label, helperText, error, fullWidth, className, style, inputStyle, id, ...rest }: AreaProps) {
  const auto = useId();
  const fid = id ?? auto;
  return (
    <Shell id={fid} label={label} helperText={helperText} error={error} fullWidth={fullWidth} className={className} style={style}>
      <textarea id={fid} className="input textarea" aria-invalid={error || undefined} style={inputStyle} {...rest} />
    </Shell>
  );
}

type SelectProps = FieldShell & Omit<SelectHTMLAttributes<HTMLSelectElement>, "size" | "className" | "style"> & {
  options?: { value: string | number; label: ReactNode }[];
};
/** A native <select>, styled. Pass `options`, or <option> children. */
export function Select({ label, helperText, error, fullWidth, className, style, size = "md", options, children, id, ...rest }: SelectProps) {
  const auto = useId();
  const fid = id ?? auto;
  return (
    <Shell id={fid} label={label} helperText={helperText} error={error} fullWidth={fullWidth} className={className} style={style}>
      <div className="select-wrap">
        <select id={fid} className={cx("input select", size === "sm" && "input-sm")} aria-invalid={error || undefined} {...rest}>
          {options ? options.map((o) => <option key={String(o.value)} value={o.value}>{o.label as string}</option>) : children}
        </select>
      </div>
    </Shell>
  );
}

export function Switch({ checked, onChange, label, disabled, className }: {
  checked: boolean; onChange: (e: ChangeEvent<HTMLInputElement>) => void; label?: ReactNode; disabled?: boolean; className?: string;
}) {
  return (
    <label className={cx("switch", disabled && "is-disabled", className)}>
      <input type="checkbox" role="switch" checked={checked} onChange={onChange} disabled={disabled} />
      <span className="switch-track"><span className="switch-thumb" /></span>
      {label && <span className="switch-label">{label}</span>}
    </label>
  );
}

export function Checkbox({ label, className, ...rest }: Omit<InputHTMLAttributes<HTMLInputElement>, "type"> & { label?: ReactNode }) {
  return (
    <label className={cx("check", className)} onClick={(e) => e.stopPropagation()}>
      <input type="checkbox" {...rest} />
      <span className="check-box" />
      {label && <span>{label}</span>}
    </label>
  );
}

export function Radio({ label, className, ...rest }: Omit<InputHTMLAttributes<HTMLInputElement>, "type"> & { label?: ReactNode }) {
  return (
    <label className={cx("check radio", className)}>
      <input type="radio" {...rest} />
      <span className="check-box" />
      {label && <span>{label}</span>}
    </label>
  );
}

// ---------------------------------------------------------------- tooltip & collapse

/** The CSS zoom on <html> (1.12 on screens wider than 1800px, see rich.css; otherwise 1). */
export function pageZoom(): number {
  const z = parseFloat(getComputedStyle(document.documentElement).zoom);
  return Number.isFinite(z) && z > 0 ? z : 1;
}

/** Hover / focus tooltip, drawn in a portal so tables and scroll boxes never clip it. */
export function Tooltip({ title, children, block, placement = "top", className, style }: {
  title: ReactNode; children: ReactNode; block?: boolean; placement?: "top" | "bottom"; className?: string; style?: CSSProperties;
}) {
  const ref = useRef<HTMLSpanElement>(null);
  const tip = useRef<HTMLDivElement>(null);
  const [open, setOpen] = useState(false);
  const [pos, setPos] = useState<{ left: number; top: number; below: boolean } | null>(null);
  useLayoutEffect(() => {
    if (!open || !ref.current || !tip.current) return;
    // on wide screens the page is drawn with CSS zoom (rich.css); measured boxes are in screen pixels,
    // positions are set in page pixels, so convert back
    const z = pageZoom();
    const sr = ref.current.getBoundingClientRect();
    const st = tip.current.getBoundingClientRect();
    const r = { top: sr.top / z, bottom: sr.bottom / z, left: sr.left / z, width: sr.width / z };
    const t = { width: st.width / z, height: st.height / z };
    const below = placement === "bottom" || r.top - t.height - 10 < 0;
    const left = Math.min(window.innerWidth / z - t.width - 8, Math.max(8, r.left + r.width / 2 - t.width / 2));
    setPos({ left, top: below ? r.bottom + 8 : r.top - t.height - 8, below });
  }, [open, placement, title]);
  useEffect(() => {
    if (!open) return;
    const close = () => setOpen(false);
    window.addEventListener("scroll", close, true);
    return () => window.removeEventListener("scroll", close, true);
  }, [open]);
  if (title === null || title === undefined || title === "" || title === false) return <>{children}</>;
  const show = () => { setPos(null); setOpen(true); };
  return (
    <span ref={ref} className={cx(block ? "tip-anchor-block" : "tip-anchor", className)} style={style}
      onMouseEnter={show} onMouseLeave={() => setOpen(false)} onFocus={show} onBlur={() => setOpen(false)}>
      {children}
      {open && createPortal(
        <div ref={tip} role="tooltip" className={cx("tooltip", pos?.below && "is-below")}
          style={pos ? { left: pos.left, top: pos.top } : { left: -9999, top: -9999 }}>{title}</div>,
        document.body)}
    </span>
  );
}

/** Shows its children when open, with a short fade-and-slide. */
export function Collapse({ open, children }: { open: boolean; children: ReactNode }) {
  return open ? <div className="collapse-in">{children}</div> : null;
}

// ---------------------------------------------------------------- misc

export function Avatar({ children, size = 32, className }: { children: ReactNode; size?: number; className?: string }) {
  return <span className={cx("avatar", className)} style={{ width: size, height: size, fontSize: size * 0.38 }}>{children}</span>;
}

/** Slide-in panel from the left with a backdrop (mobile navigation). */
export function Drawer({ open, onClose, children, width = 260 }: { open: boolean; onClose: () => void; children: ReactNode; width?: number }) {
  useEffect(() => {
    if (!open) return;
    const k = (e: KeyboardEvent) => e.key === "Escape" && onClose();
    window.addEventListener("keydown", k);
    return () => window.removeEventListener("keydown", k);
  }, [open, onClose]);
  return createPortal(
    <div className={cx("drawer", open && "is-open")} aria-hidden={!open}>
      <div className="drawer-backdrop" onClick={onClose} />
      <div className="drawer-panel" style={{ width }}>{children}</div>
    </div>,
    document.body,
  );
}

/** Table inside a horizontal scroll box. */
export function Table({ className, dense, hover, wrapClassName, style, ...rest }:
  HTMLAttributes<HTMLTableElement> & { dense?: boolean; hover?: boolean; wrapClassName?: string }) {
  return (
    <div className={cx("table-wrap", wrapClassName)}>
      <table className={cx("table", dense && "table-dense", hover && "table-hover", className)} style={style} {...rest} />
    </div>
  );
}


/** A centred modal with a title, body and action buttons; Escape or a click outside closes it. */
export function Dialog({ open, onClose, title, children, actions, width = 560 }: {
  open: boolean; onClose: () => void; title?: ReactNode; children: ReactNode; actions?: ReactNode; width?: number;
}) {
  useEffect(() => {
    if (!open) return;
    const k = (e: KeyboardEvent) => e.key === "Escape" && onClose();
    window.addEventListener("keydown", k);
    return () => window.removeEventListener("keydown", k);
  }, [open, onClose]);
  if (!open) return null;
  return createPortal(
    <div className="dialog-wrap">
      <div className="dialog-backdrop" onClick={onClose} />
      <div className="dialog" role="dialog" aria-modal="true" style={{ maxWidth: width }}>
        {title && <div className="dialog-title">{title}</div>}
        <div className="dialog-body">{children}</div>
        {actions && <div className="dialog-actions">{actions}</div>}
      </div>
    </div>,
    document.body,
  );
}

================================================================================
FILE: frontend/src/utils/format.ts
================================================================================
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

/** A GSM8K difference that says which check it came from: a 200-question quick screen swings a few %p,
 *  the full test set does not, so both are named. */
export const ppCheck = (v: number | null | undefined, mode: string | null | undefined) =>
  v === null || v === undefined ? "—" : mode === "quick" || mode === "full" ? `${pp(v)} (${mode})` : pp(v);

/** An accuracy with the same rule: 91.5%, 87.46%. */
export const accPct = (v: number | null | undefined) =>
  v === null || v === undefined || Number.isNaN(v) ? "—" : `${accNum(v)}%`;

/** A measured value with at most two decimals (1.23456789 → "1.23", 0.5 → "0.5", 12 → "12"). */
export const dec = (v: number | null | undefined, digits = 2) =>
  v === null || v === undefined || Number.isNaN(v) ? "—" : String(Math.round(v * 10 ** digits) / 10 ** digits);

/** The same rule inside text the backend already formatted ("-1.23456789%" → "-1.23%"); version numbers like 0.4.6 are left alone. */
export const decText = (s: string, digits = 2) =>
  s.replace(/(?<![\d.])-?\d+\.\d{3,}(?![\d.])/g, (m) => dec(Number(m), digits));

export const pct = (v: number | null | undefined, digits = 0) => (v === null || v === undefined ? "—" : `${v.toFixed(digits)}%`);

/** A latency without its unit, with the same precision everywhere: 5.54 · 10.1 · 673 · 2,087. Sub-10 ms values
 *  (TPOT, ITL) keep two decimals, so small differences between configs stay visible. */
export const msNum = (v: number | null | undefined) => {
  if (v === null || v === undefined || Number.isNaN(v)) return "—";
  const a = Math.abs(v);
  return a < 10 ? v.toFixed(2) : a < 100 ? v.toFixed(1) : Math.round(v).toLocaleString("en-US");
};
export const ms = (v: number | null | undefined) => (v === null || v === undefined || Number.isNaN(v) ? "—" : `${msNum(v)} ms`);

/** Every time on screen is shown in the servers' zone (REPORT_TIMEZONE, Asia/Seoul), not the viewer's own zone,
 * so a time reads the same in every office and matches the daily reports and server logs. main.tsx sets it from
 * /api/health before the first render. */
let timeZone = "Asia/Seoul";
export function setTimeZone(zone: string | null | undefined) {
  if (!zone) return;
  try {
    new Intl.DateTimeFormat("en-GB", { timeZone: zone });   // throws on an unknown zone: keep the old one
    timeZone = zone;
  } catch { /* keep the default */ }
}
/** "Asia/Seoul (GMT+9)" for the top bar. */
export function timeZoneLabel(): string {
  const off = new Intl.DateTimeFormat("en-GB", { timeZone, timeZoneName: "short" }).formatToParts(new Date())
    .find((p) => p.type === "timeZoneName")?.value;
  return off && off !== timeZone ? `${timeZone} (${off})` : timeZone;
}

export const dateTime = (v: string | null | undefined) =>
  v ? new Date(v).toLocaleString("en-GB", { timeZone, year: "numeric", month: "2-digit", day: "2-digit", hour: "2-digit", minute: "2-digit" }) : "—";

/** dd/mm/yyyy, like dateTime. A plain "2026-11-30" is a calendar day: shown as is, never shifted by time zone. */
export const dateOnly = (v: string | null | undefined) => {
  if (!v) return "—";
  const d = /^(\d{4})-(\d{2})-(\d{2})$/.exec(v);
  return d ? `${d[3]}/${d[2]}/${d[1]}`
    : new Date(v).toLocaleDateString("en-GB", { timeZone, year: "numeric", month: "2-digit", day: "2-digit" });
};

/** A length in seconds, rounded for reading: "8 min", "2 h 40 min", "1 day 3 h". */
export function secs(s: number): string {
  const mins = Math.max(1, Math.round(s / 60));
  if (mins < 60) return `${mins} min`;
  const h = Math.floor(mins / 60);
  if (h < 24) return `${h} h${mins % 60 ? ` ${mins % 60} min` : ""}`;
  return `${Math.floor(h / 24)} day${h >= 48 ? "s" : ""}${h % 24 ? ` ${h % 24} h` : ""}`;
}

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

/** One name per metric everywhere (tables, tiles, charts, menus, reports):
 *  throughput "tok/s per GPU" · "TTFT p95" (time to first token) · "TPOT p95" (time per output token) ·
 *  load "64 users" (requests at the same time) · "Cut-off answers". */
export const GOAL_LABEL: Record<string, string> = { tps_per_gpu: "highest tok/s per GPU", ttft: "lowest TTFT p95", tpot: "lowest TPOT p95" };
export const goalText = (g: { metric?: string; concurrency?: number; ttft_p95_ms?: number | null; tpot_p95_ms?: number | null } | null | undefined) => {
  if (!g) return "—";
  const limits = [g.ttft_p95_ms ? `TTFT p95 ≤ ${g.ttft_p95_ms.toLocaleString()} ms` : "", g.tpot_p95_ms ? `TPOT p95 ≤ ${g.tpot_p95_ms.toLocaleString()} ms` : ""].filter(Boolean);
  return `${GOAL_LABEL[g.metric ?? "tps_per_gpu"] ?? g.metric} at ${g.concurrency ?? 64} users${limits.length ? `, limits ${limits.join(" and ")}` : ""}`;
};

const WORKLOADS: Record<string, [number, number]> = { "random-8k-1k": [8192, 1024], "chat-1k-1k": [1024, 1024], "reasoning-1k-8k": [1024, 8192] };

/** "random-8k-1k" / "custom-2000-300" → "8,192 in / 1,024 out tokens" */
export const workloadText = (w: string | null | undefined) => {
  const m = /^custom-(\d+)-(\d+)$/.exec(w ?? "");
  const io = m ? [Number(m[1]), Number(m[2])] : WORKLOADS[w ?? "random-8k-1k"];
  return io ? `${io[0].toLocaleString()} in / ${io[1].toLocaleString()} out tokens${m ? " (custom)" : ""}` : (w ?? "");
};

/** "14:05:09" in the app's time zone, for "Updated at …". */
export const clockTime = (ms: number) =>
  new Date(ms).toLocaleTimeString("en-GB", { timeZone, hour: "2-digit", minute: "2-digit", second: "2-digit" });

/** "8 Dec 09:00": short date and time for check results. */
export const shortDateTime = (v: string | null | undefined) =>
  v ? new Date(v).toLocaleString("en-GB", { timeZone, day: "numeric", month: "short", hour: "2-digit", minute: "2-digit" }) : "—";

/** Copy text; also works on a plain-http page, where navigator.clipboard is not available. */
export async function copyText(text: string): Promise<boolean> {
  try {
    if (navigator.clipboard && window.isSecureContext) {
      await navigator.clipboard.writeText(text);
      return true;
    }
  } catch { /* fall through to the old way */ }
  // inside a dialog the textarea must sit in the dialog, or its focus trap takes the focus back and nothing is copied
  const host = (document.activeElement?.closest('[role="dialog"]') as HTMLElement | null) ?? document.body;
  const ta = document.createElement("textarea");
  ta.value = text;
  ta.setAttribute("readonly", "");
  ta.style.position = "fixed";
  ta.style.top = "0";
  ta.style.left = "0";
  ta.style.opacity = "0";
  host.appendChild(ta);
  ta.focus();
  ta.select();
  let ok = false;
  try {
    ok = document.execCommand("copy");
  } catch {
    ok = false;
  }
  host.removeChild(ta);
  return ok;
}

================================================================================
FILE: frontend/index.html
================================================================================
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <title>Model Eval</title>
    <meta name="theme-color" content="#f4f5f9" />
    <meta name="color-scheme" content="light dark" />
    <script>
      // Pick light or dark before first paint (saved choice, else the system setting); see src/theme/theme.ts.
      (function () {
        var t = null;
        try { t = localStorage.getItem("model-eval-theme"); } catch (e) {}
        if (t !== "dark" && t !== "light") t = window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light";
        document.documentElement.dataset.theme = t;
        if (t === "dark") document.querySelector('meta[name="theme-color"]').setAttribute("content", "#0b0e14");
      })();
    </script>
    <meta name="description" content="Model Eval: deploy, evaluate and tune LLM serving." />
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>

================================================================================
FILE: frontend/package.json
================================================================================
{
  "name": "model-eval-frontend",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc --noEmit && vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "@fontsource-variable/jetbrains-mono": "5.3.0",
    "@tanstack/react-query": "5.59.0",
    "react": "18.3.1",
    "react-dom": "18.3.1",
    "react-router-dom": "6.26.2",
    "recharts": "2.13.0"
  },
  "devDependencies": {
    "@types/react": "18.3.11",
    "@types/react-dom": "18.3.0",
    "@vitejs/plugin-react": "4.3.2",
    "typescript": "5.6.2",
    "vite": "5.4.8"
  }
}

================================================================================
FILE: frontend/tsconfig.json
================================================================================
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "skipLibCheck": true,
    "isolatedModules": true,
    "resolveJsonModule": true,
    "types": ["vite/client"]
  },
  "include": ["src", "vite.config.ts"]
}

================================================================================
FILE: frontend/vite.config.ts
================================================================================
import { defineConfig, loadEnv } from "vite";
import react from "@vitejs/plugin-react";

// In development the API runs locally (default http://localhost:8000; override with API_TARGET in
// .env.development.local). In production nginx forwards /api to the api container.
export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, ".", "");
  return {
    plugins: [react()],
    server: {
      port: 5173,
      proxy: { "/api": env.API_TARGET || "http://localhost:8000" },
    },
    build: {
      rollupOptions: {
        output: {
          // libraries in their own files: they change rarely, so browsers keep them cached across app updates
          manualChunks: {
            react: ["react", "react-dom", "react-router-dom", "@tanstack/react-query"],
            charts: ["recharts"],
          },
        },
      },
    },
  };
});

