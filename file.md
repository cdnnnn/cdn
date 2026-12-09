diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/App.tsx src/App.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/App.tsx	2026-12-09 08:35:55.463993032 +0000
+++ src/App.tsx	2026-12-09 08:37:43.363068500 +0000
@@ -1,6 +1,6 @@
 import { lazy } from "react";
 import { Navigate, Route, Routes } from "react-router-dom";
-import { Loading } from "./ui";
+import { Alert, Button, Loading } from "./ui";
 import AppShell from "./components/layout/AppShell";
 import { useMe } from "./hooks/useAuth";
 import DashboardPage from "./pages/Dashboard/DashboardPage";
@@ -13,14 +13,27 @@
 const JobsPage = lazy(() => import("./pages/Jobs/JobsPage"));
 const SubmitJobPage = lazy(() => import("./pages/Jobs/SubmitJobPage"));
 const MetricsPage = lazy(() => import("./pages/Metrics/MetricsPage"));
-const RecipesPage = lazy(() => import("./pages/Recipes/RecipesPage"));
+const ModelsPage = lazy(() => import("./pages/Models/ModelsPage"));
 const ReportsPage = lazy(() => import("./pages/Reports/ReportsPage"));
 const SettingsPage = lazy(() => import("./pages/Settings/SettingsPage"));
 const TrialDetailPage = lazy(() => import("./pages/Trials/TrialDetailPage"));
 
 function Protected() {
-  const { data: me, isLoading } = useMe();
+  const { data: me, isLoading, error, refetch, isFetching } = useMe();
   if (isLoading) return <Loading full />;
+  // not signed in is a 401 (me = null); anything else (server down, 5xx) is not a reason to show the login page
+  if (me === undefined && error) {
+    return (
+      <div className="center" style={{ minHeight: "calc(100 * var(--vh, 1vh))", padding: 16 }}>
+        <Alert tone="error" style={{ maxWidth: 560 }} title="Cannot reach the Model Eval server">
+          <div>{(error as Error).message}. Your session is kept; retry once it is back.</div>
+          <Button size="sm" variant="outline" className="mt-8" disabled={isFetching} onClick={() => void refetch()}>
+            {isFetching ? "Trying…" : "Retry"}
+          </Button>
+        </Alert>
+      </div>
+    );
+  }
   if (!me) return <Navigate to="/login" replace />;
   return <AppShell />;
 }
@@ -38,7 +51,10 @@
         <Route path="/explorer" element={<ExplorerPage />} />
         <Route path="/metrics" element={<MetricsPage />} />
         <Route path="/reports" element={<ReportsPage />} />
-        <Route path="/recipes" element={<RecipesPage />} />
+        <Route path="/models" element={<ModelsPage />} />
+        <Route path="/recipes" element={<ModelsPage />} />
+        <Route path="/known-issues" element={<ModelsPage />} />
+        <Route path="/what-helped" element={<ModelsPage />} />
         <Route path="/settings" element={<SettingsPage />} />
         <Route path="*" element={<Navigate to="/" replace />} />
       </Route>
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/api/client.ts src/api/client.ts
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/api/client.ts	2026-12-09 08:35:55.492993031 +0000
+++ src/api/client.ts	2026-12-09 08:37:03.903430900 +0000
@@ -10,7 +10,10 @@
   if (typeof detail === "string") return detail;
   if (Array.isArray(detail)) {
     return detail
-      .map((d) => (d && typeof d === "object" && "msg" in d ? `${(d as { loc?: unknown[] }).loc?.slice(-1)[0] ?? ""}: ${(d as { msg: string }).msg}` : String(d)))
+      // "concurrencies: each user count must be between 1 and 4,096" (pydantic's "Value error, " prefix dropped)
+      .map((d) => (d && typeof d === "object" && "msg" in d
+        ? `${(d as { loc?: unknown[] }).loc?.slice(-1)[0] ?? ""}: ${(d as { msg: string }).msg.replace(/^(Value|Assertion) error, /, "")}`
+        : String(d)))
       .join("; ");
   }
   return fallback;
@@ -23,6 +26,10 @@
     headers: { "Content-Type": "application/json", ...(init.headers ?? {}) },
   });
   if (res.status === 204) return undefined as T;
+  // the session ended (expired, or signed out in another tab): go to the login page, then come back here
+  if (res.status === 401 && !path.startsWith("/auth/") && window.location.pathname !== "/login") {
+    window.location.assign(`/login?next=${encodeURIComponent(window.location.pathname + window.location.search)}`);
+  }
   const body = await res.json().catch(() => undefined);
   if (!res.ok) {
     const detail = body?.detail;
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/api/jobs.ts src/api/jobs.ts
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/api/jobs.ts	2026-12-09 08:35:55.501993031 +0000
+++ src/api/jobs.ts	2026-12-09 08:37:03.952595300 +0000
@@ -63,8 +63,12 @@
   live_stage?: string | null;   // starting / weights / graphs / ready / error / gsm8k / bench
   live_text?: string | null;    // what the server is doing now, in plain words
   live_at?: string | null;      // when that was last read
+  agent_source?: AgentSourceInfo | null;   // for a trial that tested a recipe-agent idea: where it came from
 }
 
+/** Where a recipe-agent idea came from: page kind ("GitHub issue"), its title, full address, quote. */
+export interface AgentSourceInfo { kind: string; title: string | null; url: string | null; quote: string | null }
+
 export interface JobDetail extends Job {
   user_docker_command: string | null;
   eval_settings: Record<string, unknown> | null;
@@ -158,7 +162,12 @@
   validation: { ok: boolean; reasons: string[]; notes?: string[]; result?: string; raw?: string;
     reported_result?: string | null; title?: string; gpu?: string | null; why?: string | null;
     quote?: string | null; cached_from?: number;
-    env?: Record<string, string> } | null;   // SGLANG_* variables the source page sets for this idea
+    env?: Record<string, string>;            // SGLANG_* variables the source page sets for this idea
+    // a setup for more GPUs than this server: its other settings are tried with the job's own GPU layout
+    adapted?: { from_gpus: number; removed: Record<string, unknown> } | null;
+    hints?: Record<string, string>;          // settings the speed search tries itself (the MoE engine)
+    // the order the job tries the ideas in: the most likely to help the job's goal first
+    rank?: { place: number; of: number; goal: string; why: string } | null } | null;
   tried_trial_id: number | null;
 }
 
@@ -186,6 +195,7 @@
   n?: number; total?: number; url?: string; title?: string; updated?: string | null;
   matched?: string | null; match?: "model" | "family";   // the search term that found the page
   perf?: boolean;                     // found by the performance-report search
+  files?: string[];                   // a pull request's changed files read with it (its launch commands)
   issues_ignored?: { error_text: string; why: string }[];  // errors too vague to explain a failure
   status?: "reading" | "done" | "error"; seconds?: number; tokens?: number | null;
   candidate_ids?: number[]; issues?: { error_text: string; fix: string }[];
@@ -218,7 +228,7 @@
   accuracy_delta_pp: number | null;
   accuracy_mode?: "full" | "quick" | null;
   finished_at: string | null;
-  agent_source?: { kind: string; title: string | null; url: string | null; quote: string | null } | null;
+  agent_source?: AgentSourceInfo | null;
 }
 
 export interface MetricsSummary {
@@ -254,12 +264,20 @@
     notes?: string[] } | null;
 }
 
+/** One cookbook launch setting: which hardware / precision / strategy it is for, and its server flags. */
+export interface RecipeCell {
+  match: Record<string, string>;
+  verified: boolean;
+  flags?: string[];
+  [key: string]: unknown;
+}
+
 export interface Recipe {
   id: number;
   model_family: string;
   source: string;
   source_ref: string | null;
-  cells: { match: Record<string, string>; verified: boolean }[] | null;
+  cells: RecipeCell[] | null;
   docker_images: Record<string, string> | null;
   status: "active" | "draft" | "rejected";
   fetched_at: string | null;
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/api/profiles.ts src/api/profiles.ts
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/api/profiles.ts	1970-01-01 00:00:00.000000000 +0000
+++ src/api/profiles.ts	2026-12-09 08:37:04.018178700 +0000
@@ -0,0 +1,129 @@
+// Models → Profiles: model profiles with the automatic daily checks (Hugging Face, OpenRouter, SGLang).
+
+export type Effect = "none" | "may" | "affects";
+export type UpdateKind = "auto" | "pending" | "accepted" | "kept" | "superseded";
+
+export interface Finding {
+  source: "huggingface" | "openrouter" | "sglang";
+  kind: "note" | "update" | "decision";
+  effect: Effect;
+  title: string;
+  detail?: string;
+  url?: string | null;
+  diff?: string | null;
+  update_id?: number;
+  state?: string;
+}
+
+export interface ProfileCheck {
+  id: number;
+  checked_at: string;
+  ok: boolean;
+  errors: string[];
+  findings: Finding[];
+}
+
+export interface ProfileUpdate {
+  id: number;
+  kind: UpdateKind;
+  profile_version: number;
+  effect: Effect;
+  source: string;
+  title: string;
+  detail: string | null;
+  changes: Record<string, unknown>;
+  before: Record<string, unknown> | null;
+  url: string | null;
+  diff: string | null;
+  created_at: string;
+  decided_at: string | null;
+}
+
+export interface ProfileSummary {
+  name: string;
+  display_name: string;
+  org: string | null;
+  status: string;
+  version: number;
+  updated: string | null;
+  hf_repo: string | null;
+  openrouter_model: string | null;
+  precision: string | null;
+  last_check: ProfileCheck | null;
+  pending: number;
+  auto_updates: number;
+  accepted: number;
+  recent_auto: number;
+  jobs: number;
+}
+
+export interface ProfileList {
+  enabled: boolean;
+  check_every_hours: number;
+  last_checked_at: string | null;
+  profiles: ProfileSummary[];
+}
+
+export interface ProfileJob {
+  id: number;
+  model_name: string;
+  status: string;
+  verdict: string | null;
+  created_at: string;
+  reference: number | null;
+  accuracy: number | null;
+  profile_version: number | null;
+}
+
+export interface ProfileDetail extends ProfileSummary {
+  identity: Record<string, unknown>;
+  template_versions: string[];
+  accuracy: {
+    thinking_on: boolean | null;
+    default_effort: string | null;
+    effort_levels: string[];
+    request: Record<string, unknown> | null;
+    sampling: Record<string, unknown>;
+    never_send: string[];
+    reasoning_parser: string | null;
+    tool_call_parser: string | null;
+    benchmark: string | null;
+    runs: number | null;
+  };
+  reference: {
+    model: string | null;
+    assumed: Record<string, unknown>;
+    providers: string | null;
+    try_if_mismatch: Record<string, unknown>[];
+    vendor_verifier: string | null;
+    do_not_use: string[];
+  };
+  serving: {
+    image: string | null;
+    required_flags: Record<string, unknown>;
+    start_flags?: Record<string, unknown>;
+    keep: Record<string, unknown>;
+    forced_by_sglang: Record<string, unknown>;
+    avoid_for_accuracy: string[];
+    speculative: string[];
+    speculative_note: string | null;
+    known_issues: string[];
+  };
+  verify: string[];
+  applied: { id: number; kind: string; title: string }[];
+  warnings: string[];
+  updates: ProfileUpdate[];
+  checks: ProfileCheck[];
+  job_list: ProfileJob[];
+}
+
+/** Plain words for an update's effect on the accuracy test. */
+export const EFFECT: Record<Effect, { label: string; color: "success" | "warning" | "error" }> = {
+  none: { label: "no effect on test", color: "success" },
+  may: { label: "may affect test", color: "warning" },
+  affects: { label: "affects test", color: "error" },
+};
+
+export const SOURCE_LABEL: Record<string, string> = {
+  huggingface: "Hugging Face", openrouter: "OpenRouter", sglang: "SGLang",
+};
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/common/AgentSource.tsx src/components/common/AgentSource.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/common/AgentSource.tsx	1970-01-01 00:00:00.000000000 +0000
+++ src/components/common/AgentSource.tsx	2026-12-09 08:38:09.547623700 +0000
@@ -0,0 +1,26 @@
+import { Tooltip } from "../../ui";
+import type { AgentSourceInfo } from "../../api/jobs";
+
+/** Only real web addresses become links (never javascript: or other schemes). */
+export const safeUrl = (url: string | null | undefined) => (url && /^https?:\/\//i.test(url) ? url : null);
+
+/** Where a recipe-agent idea came from, under its "from agent" chip: page kind and title, then the full
+ *  link. The quote from the page shows on hover. Nothing for trials that did not come from the agent. */
+export default function AgentSource({ s, maxWidth = 230 }: { s: AgentSourceInfo | null | undefined; maxWidth?: number | "none" }) {
+  if (!s) return null;
+  const text = `${s.kind}${s.title ? `: ${s.title}` : ""}`;
+  const url = safeUrl(s.url);
+  return (
+    <Tooltip title={s.quote ? `“${s.quote}”` : ""} block>
+      <div className="agent-src" style={{ minWidth: url && maxWidth !== "none" ? 190 : undefined, maxWidth }}>
+        <span className="text-xs muted block">{text}</span>
+        {url && <a className="link text-xs block" style={{ wordBreak: "break-all" }} href={url} target="_blank" rel="noopener noreferrer"
+          onClick={(e) => e.stopPropagation()}>{url}</a>}
+      </div>
+    </Tooltip>
+  );
+}
+
+/** A trial's reason without the idea's address in brackets, when the link is already shown beside it. */
+export const reasonWithoutUrl = (reason: string | null | undefined, s: AgentSourceInfo | null | undefined) =>
+  s?.url && reason ? reason.replace(` (${s.url})`, "") : reason ?? "";
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/common/BestResult.tsx src/components/common/BestResult.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/common/BestResult.tsx	1970-01-01 00:00:00.000000000 +0000
+++ src/components/common/BestResult.tsx	2026-12-09 08:38:38.659755000 +0000
@@ -0,0 +1,22 @@
+// The "best result" of a job, said in the job's own goal metric, the same way on the Jobs list and the Dashboard.
+import type { Job } from "../../api/jobs";
+import { num } from "../../utils/format";
+import { metricText } from "./BestSoFarChart";
+
+/** The best trial in the job's own goal metric ("812 ms TTFT p95"), with tok/s under it when the goal is a latency. */
+export default function BestResult({ job: j }: { job: Job }) {
+  if (j.verdict === "hold")
+    return <span className="text-sm muted" title="The job ended on Hold: its best config did not pass the checks">none passed</span>;
+  const b = j.best;
+  if (!b) return <span className="faint">—</span>;
+  const metric = j.goal?.metric ?? "tps_per_gpu";
+  const v = metric === "ttft" ? b.ttft_p95_ms : metric === "tpot" ? b.tpot_p95_ms : b.tps_per_gpu;
+  const running = j.status === "running" || j.status === "preparing";
+  return (
+    <div title={`Trial #${b.trial_number}${running ? ", best so far" : ""}`}>
+      <div className="text-sm num">{v === null || v === undefined ? "—" : metricText(metric, v)}</div>
+      {metric !== "tps_per_gpu" && b.tps_per_gpu !== null &&
+        <div className="text-xs muted">{num(b.tps_per_gpu)} tok/s per GPU</div>}
+    </div>
+  );
+}
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/common/BestSoFarChart.tsx src/components/common/BestSoFarChart.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/common/BestSoFarChart.tsx	2026-12-09 08:35:55.586993029 +0000
+++ src/components/common/BestSoFarChart.tsx	2026-12-09 08:38:32.797359400 +0000
@@ -2,8 +2,8 @@
 // configs are grey diamonds; the orange stepped line is the record. One plain sentence says what happened.
 import { CartesianGrid, LabelList, Line, LineChart, ResponsiveContainer, Tooltip, XAxis, YAxis } from "recharts";
 import type { Trial } from "../../api/jobs";
-import { C, ChartLegend, TipBox, pctChange, signed, useAxis, useFirstAnimation, type LegendItem } from "./chartKit";
-import { num } from "../../utils/format";
+import { C, ChartLegend, TipBox, niceRange, pctChange, tickFormat, signed, useAxis, useFirstAnimation, type LegendItem } from "./chartKit";
+import { msNum, num, pp } from "../../utils/format";
 
 type Kind = "search" | "retest" | "failed";
 export interface Point {
@@ -12,12 +12,18 @@
 }
 
 const METRIC = {
-  tps_per_gpu: { unit: "tok/s per GPU", higher: true, get: (t: Trial) => t.tps_per_gpu },
-  ttft: { unit: "ms TTFT p95", higher: false, get: (t: Trial) => t.ttft_p95_ms },
-  tpot: { unit: "ms TPOT p95", higher: false, get: (t: Trial) => t.tpot_p95_ms },
+  tps_per_gpu: { unit: "tok/s per GPU", higher: true, get: (t: Trial) => t.tps_per_gpu, fmt: (v: number) => num(v) },
+  ttft: { unit: "ms TTFT p95", higher: false, get: (t: Trial) => t.ttft_p95_ms, fmt: msNum },
+  tpot: { unit: "ms TPOT p95", higher: false, get: (t: Trial) => t.tpot_p95_ms, fmt: msNum },
 } as const;
 type MetricKey = keyof typeof METRIC;
 
+/** A goal-metric value with its unit: "3,512 tok/s per GPU", "8.53 ms TPOT p95". */
+export function metricText(metric: string, v: number): string {
+  const M = METRIC[(metric in METRIC ? metric : "tps_per_gpu") as MetricKey];
+  return `${M.fmt(v)} ${M.unit}`;
+}
+
 /** What a trial tried, in a few words (the full reason is in the tooltip). */
 export function shortLabel(t: Trial): string {
   if (t.phase === "retest") {
@@ -25,7 +31,7 @@
     return m ? `re-test #${m[1]}` : "re-test";
   }
   if (t.search_group === "start") return "start";
-  const r = (t.planner_reason ?? "").replace(/\s*\([^)]*\)/g, "").replace(/\s+—.*$/, "").trim();
+  const r = (t.planner_reason ?? "").replace(/\s*\([^)]*\)/g, "").replace(/\s+—.*$/, "").replace(/;\s.*$/, "").trim();
   if (/^recipe agent/i.test(r)) return "agent idea";
   return r || (t.search_group ?? `trial ${t.number}`);
 }
@@ -68,7 +74,7 @@
   const word = M.higher ? "fastest" : "best";
   let s = best.n === start.n
     ? `The start config stayed the ${word}: ${ideas} idea${ideas === 1 ? "" : "s"} tried, none ${M.higher ? "faster" : "better"}.`
-    : `Best: trial ${best.n} (${best.label}) at ${num(best.value)} — ${signed(pctChange(best.value, start.value), 0)}% vs the start, `
+    : `Best: trial ${best.n} (${best.label}) at ${M.fmt(best.value)} ${M.unit}, ${signed(pctChange(best.value, start.value), 0)}% vs the start, `
       + `after ${ideas} idea${ideas === 1 ? "" : "s"}; ${search.filter((p) => p.recordSet).length - 1} set a new record.`;
   const pick = chosen !== undefined && chosen !== null ? points.find((p) => p.n === chosen && p.kind !== "retest") : undefined;
   if (pick && pick.n !== best.n) {
@@ -81,7 +87,7 @@
     const a = twoRuns(pick.n), r = twoRuns(best.n);
     const why = a !== null && r !== null
       ? (M.higher ? a >= r : a <= r)
-        ? `it was ${M.higher ? "faster" : "better"} on average over its two launches (${num(a)} vs ${num(r)})`
+        ? `it was ${M.higher ? "faster" : "better"} on average over its two launches (${M.fmt(a)} vs ${M.fmt(r)} ${M.unit})`
         : `averaged over two launches it was within ${Math.abs(pctChange(a, r)).toFixed(1)}% of trial ${best.n} and is the simpler config`
       : "see the report checklist for why";
     s += ` The job picked trial ${pick.n} (${pick.label}) as the final config: ${why}.`;
@@ -142,8 +148,8 @@
   const points = bestSoFarPoints(trials, metric);
   if (!points.length) return null;
   const vals = points.flatMap((p) => [p.value, p.record]);
-  const lo = Math.min(...vals), hi = Math.max(...vals), pad = Math.max((hi - lo) * 0.12, hi * 0.02);
-  const domain = [Math.max(0, Math.floor((lo - pad) / 10) * 10), Math.ceil((hi + pad) / 10) * 10];
+  // 4 equal round steps around the data (3,000 / 3,500 / 4,000 …), never uneven marks; decimals only when a step needs them
+  const { domain, ticks } = niceRange(Math.min(...vals), Math.max(...vals));
   const maxChars = compact ? 0 : 16;   // the tick narrows it to the room it has
   const legend: LegendItem[] = [
     { label: "Best so far (the record)", color: C.orange, shape: "line" },
@@ -161,12 +167,12 @@
           <CartesianGrid {...ax.grid} />
           <XAxis dataKey="n" type="category" interval={0} axisLine={false} tickLine={false} height={compact ? 24 : 40}
                  tick={(p: object) => <Tick {...p} points={points} maxChars={maxChars} ink={ax.c.ink} muted={ax.c.muted} />} />
-          <YAxis domain={domain} tick={ax.tick} axisLine={false} tickLine={false} width={56}
-                 tickFormatter={(v: number) => num(v)} />
+          <YAxis domain={domain} ticks={ticks} interval={0} tick={ax.tick} axisLine={false} tickLine={false} width={56}
+                 tickFormatter={tickFormat(ticks)} />
           <Tooltip cursor={{ stroke: ax.c.grid }} content={({ active, payload }) => {
             const p = active && payload?.length ? (payload[0].payload as Point) : null;
             if (!p) return null;
-            const lines: string[] = [`${num(p.value)} ${M.unit}`];
+            const lines: string[] = [`${M.fmt(p.value)} ${M.unit}`];
             if (p.kind === "retest" && p.of !== null) {
               const orig = points.find((q) => q.n === p.of);
               if (orig) lines.push(`Second launch of #${p.of}: ${signed(pctChange(p.value, orig.value))}% vs its first run`);
@@ -181,7 +187,7 @@
               lines.push(`${(M.higher ? d < 0 : d > 0) ? "Worse" : "Not better"}: ${signed(d)}% vs the record (#${p.recordTrial})`);
             }
             if (chosen === p.n && p.kind !== "retest") lines.push("The job's chosen config");
-            if (p.gsm8k !== null && p.kind !== "retest") lines.push(`GSM8K ${signed(p.gsm8k)}%p vs base`);
+            if (p.gsm8k !== null && p.kind !== "retest") lines.push(`GSM8K ${pp(p.gsm8k)} vs base`);
             return <TipBox title={`#${p.n} · ${p.full || p.label}`} lines={lines} />;
           }} />
           <Line type="stepAfter" dataKey="record" stroke={C.orange} strokeWidth={2} dot={false} activeDot={false}
@@ -194,7 +200,7 @@
                 activeDot={{ r: 7, fill: C.blue, stroke: ax.c.surface, strokeWidth: 2 }}>
             {!compact && points.length <= 14 && (
               <LabelList dataKey="value" position="top" offset={10} fontSize={11} fill={ax.c.ink}
-                         formatter={(v: number) => num(v)} />
+                         formatter={(v: number) => M.fmt(v)} />
             )}
           </Line>
         </LineChart>
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/common/Chips.tsx src/components/common/Chips.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/common/Chips.tsx	2026-12-09 08:35:55.597993028 +0000
+++ src/components/common/Chips.tsx	2026-12-09 08:37:07.625595000 +0000
@@ -22,7 +22,7 @@
   return <Badge tone={tone} label={label} />;
 }
 
-const SOURCE: Record<string, Tone> = { cookbook: "primary", agent: "accent", profile: "info", reused: "neutral" };
+const SOURCE: Record<string, Tone> = { cookbook: "primary", agent: "accent", profile: "info", reused: "neutral", learned: "success" };
 
 export function SourceChip({ source }: { source: string }) {
   return <Badge variant={source === "agent" ? "soft" : "outline"} tone={SOURCE[source] ?? "neutral"}
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/common/DiffView.tsx src/components/common/DiffView.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/common/DiffView.tsx	1970-01-01 00:00:00.000000000 +0000
+++ src/components/common/DiffView.tsx	2026-12-09 08:38:09.581228600 +0000
@@ -0,0 +1,14 @@
+// A unified diff shown in the app (the office network cannot open Hugging Face): added lines green, removed red.
+export default function DiffView({ diff, maxHeight = 360 }: { diff: string; maxHeight?: number }) {
+  const lines = diff.split("\n");
+  return (
+    <pre className="diffview" style={{ maxHeight }}>
+      {lines.map((l, i) => {
+        const add = l.startsWith("+") && !l.startsWith("+++");
+        const del = l.startsWith("-") && !l.startsWith("---");
+        const head = l.startsWith("@@") || l.startsWith("+++") || l.startsWith("---") || l.startsWith("… ");
+        return <span key={i} className={head ? "dv-head" : add ? "dv-add" : del ? "dv-del" : undefined}>{l || " "}</span>;
+      })}
+    </pre>
+  );
+}
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/common/GpuTiles.tsx src/components/common/GpuTiles.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/common/GpuTiles.tsx	2026-12-09 08:35:55.666993027 +0000
+++ src/components/common/GpuTiles.tsx	2026-12-09 08:46:24.902018200 +0000
@@ -78,7 +78,52 @@
   return groups;
 }
 
-const list = (ns: number[]) => ns.join(", ");
+/** GPU numbers, with runs shortened: [0,1,2,3,6] → "0–3, 6". */
+export function list(ns: number[]): string {
+  const s = [...new Set(ns)].sort((a, b) => a - b);
+  const out: string[] = [];
+  for (let i = 0; i < s.length; i++) {
+    let j = i;
+    while (j + 1 < s.length && s[j + 1] === s[j] + 1) j++;
+    out.push(j - i >= 2 ? `${s[i]}–${s[j]}` : j > i ? `${s[i]}, ${s[j]}` : `${s[i]}`);
+    i = j;
+  }
+  return out.join(", ");
+}
+
+// Words in nvidia-smi names that say how the card is built, not what it is ("NVIDIA H100 80GB HBM3" → "H100").
+const FORM = /^(nvidia|tesla|sxm\d*|pcie|nvl|hbm\d*e?|ac|oam|\d+\s?gb)$/i;
+
+/** A GPU's short type from its nvidia-smi name, by rule (no list of known GPUs): "NVIDIA B300 SXM6 AC" → "B300". */
+export function shortGpuName(name: string | null | undefined): string {
+  const words = (name ?? "").replace(/-(\d+GB)\b/i, " $1").split(/\s+/).filter((w) => w && !FORM.test(w));
+  return words.join(" ") || (name ?? "").trim() || "GPU";
+}
+
+/** "8 × B300 · 288 GB each", or "6 × H100 + 2 × A100" for a mixed server; read from the last check, so new or
+ *  swapped GPUs show up by themselves. */
+export function gpuTypes(gpus: GpuReading[], fallbackGb: number | null = null): string {
+  const named = gpus.map((g) => ({ n: shortGpuName(g.name), gb: g.memory_total_gb ?? fallbackGb }));
+  if (!named.length) return "";
+  const counts = new Map<string, number>();
+  for (const g of named) counts.set(g.n, (counts.get(g.n) ?? 0) + 1);
+  const kinds = [...counts].map(([n, c]) => `${c} × ${n}`).join(" + ");
+  const gbs = new Set(named.map((g) => (g.gb ? Math.round(g.gb) : null)));
+  const gb = gbs.size === 1 ? [...gbs][0] : null;
+  return gb && counts.size === 1 ? `${kinds} · ${gb} GB each` : kinds;
+}
+
+/** The four GPU colours in words, shown once above the server list. */
+export function GpuLegend() {
+  const items: [GpuState, string][] = [["ours", "our test"], ["other", "other program"], ["idle", "idle, holding memory"], ["free", "free"]];
+  return (
+    <span className="gpu-legend">
+      {items.map(([k, label]) => (
+        <span key={k} className="gpu-legend-i"><span className={cx("gpu-sq", k !== "free" && k)} />{label}</span>
+      ))}
+    </span>
+  );
+}
 
 export default function GpuTiles({ server, now = Date.now() }: { server: Server; now?: number }) {
   const c = server.last_check!;
@@ -148,7 +193,7 @@
       )}
       {gr.views.map((v) => (
         <div key={v.g.index} className="text-xs faint num">
-          GPU {v.g.index} · {v.g.util_pct != null ? `${v.g.util_pct}% busy` : "busy % not read"} ·{" "}
+          GPU {v.g.index} · {shortGpuName(v.g.name)} · {v.g.util_pct != null ? `${v.g.util_pct}% busy` : "busy % not read"} ·{" "}
           {v.totalGb ? `${Math.round(v.g.memory_used_gb ?? 0)} of ${Math.round(v.totalGb)} GB` : `${Math.round(v.g.memory_used_gb ?? 0)} GB used`}
           {v.g.temp_c != null ? ` · ${v.g.temp_c} °C` : ""}{v.forJobs ? "" : " · not for jobs"}
         </div>
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/common/PageErrorBoundary.tsx src/components/common/PageErrorBoundary.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/common/PageErrorBoundary.tsx	1970-01-01 00:00:00.000000000 +0000
+++ src/components/common/PageErrorBoundary.tsx	2026-12-09 08:38:09.531007200 +0000
@@ -0,0 +1,30 @@
+// A page that throws while drawing shows this box instead of blanking the whole app; the menu stays usable.
+// AppShell keys it by the page address, so opening another page starts clean.
+import { Component, type ErrorInfo, type ReactNode } from "react";
+import { Alert, Button } from "../../ui";
+
+interface State { error: Error | null }
+
+export default class PageErrorBoundary extends Component<{ children: ReactNode }, State> {
+  state: State = { error: null };
+
+  static getDerivedStateFromError(error: Error): State {
+    return { error };
+  }
+
+  componentDidCatch(error: Error, info: ErrorInfo) {
+    console.error("page failed to draw", error, info.componentStack);
+  }
+
+  render() {
+    const { error } = this.state;
+    if (!error) return this.props.children;
+    return (
+      <Alert tone="error" title="This page could not be shown.">
+        <div className="text-sm">Something in its data was not what the page expected. Other pages still work. Reload to try again.</div>
+        <pre className="pre text-xs mt-8 mb-8" style={{ whiteSpace: "pre-wrap", overflowWrap: "anywhere", opacity: 0.8 }}>{error.message}</pre>
+        <Button size="sm" variant="outline" onClick={() => window.location.reload()}>Reload</Button>
+      </Alert>
+    );
+  }
+}
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/common/ServerLog.tsx src/components/common/ServerLog.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/common/ServerLog.tsx	2026-12-09 08:35:55.650993027 +0000
+++ src/components/common/ServerLog.tsx	2026-12-09 08:45:25.036479500 +0000
@@ -4,6 +4,7 @@
 import { Badge, Button, Card, CardBody, CardHeader, cx } from "../../ui";
 import { CheckIcon, CopyIcon } from "../../ui/icons";
 import type { Trial } from "../../api/jobs";
+import { copyText } from "../../utils/format";
 
 const STALE_S = 60;   // the worker reads the log every 10 s; much older means no news
 
@@ -88,7 +89,7 @@
         right={<div className="row" style={{ gap: 6 }}>
           {!follow && <Button size="sm" onClick={() => setFollow(true)}>↓ Jump to latest</Button>}
           <Button size="sm" variant="outline" startIcon={copied ? <CheckIcon size={14} /> : <CopyIcon size={14} />} onClick={() => {
-            navigator.clipboard?.writeText(text).then(() => { setCopied(true); setTimeout(() => setCopied(false), 1500); });
+            void copyText(text).then((ok) => { if (ok) { setCopied(true); setTimeout(() => setCopied(false), 1500); } });
           }}>{copied ? "Copied" : "Copy"}</Button>
         </div>} />
       <pre ref={box} className="codebox dark server-log"
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/common/chartKit.tsx src/components/common/chartKit.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/common/chartKit.tsx	2026-12-09 08:35:55.639993027 +0000
+++ src/components/common/chartKit.tsx	2026-12-09 08:39:05.067420600 +0000
@@ -44,6 +44,68 @@
   return first.current;
 }
 
+/** Axis 0 → a round top with room above the highest point (so its value label stays inside the chart), in 4 equal
+ *  steps: 1,302 → 0 / 400 / 800 / 1,200 / 1,600; 24.16 → 0 / 8 / 16 / 24 / 32. */
+export function niceScale(max: number, headroom = 1.15): { top: number; ticks: number[] } {
+  if (!(max > 0)) return { top: 1, ticks: [0, 1] };
+  const raw = (max * headroom) / 4;
+  const mag = 10 ** Math.floor(Math.log10(raw));
+  const step = ([1, 1.5, 2, 2.5, 3, 4, 5, 6, 8, 10].find((m) => m * mag >= raw) ?? 10) * mag;
+  const ticks = [0, 1, 2, 3, 4].map((i) => Number((i * step).toPrecision(12)));
+  return { top: ticks[4], ticks };
+}
+
+/** An axis around lo..hi (not from 0) in 4 equal round steps, with a little room above and below. */
+export function niceRange(lo: number, hi: number): { domain: [number, number]; ticks: number[] } {
+  if (!Number.isFinite(lo) || !Number.isFinite(hi)) return { domain: [0, 1], ticks: [0, 1] };
+  const span = Math.max(hi - lo, Math.abs(hi) * 0.05, 1e-9);
+  for (const m of [1, 1.5, 2, 2.5, 3, 4, 5, 6, 8, 10, 15, 20, 25, 30, 40, 50, 60, 80, 100]) {
+    const mag = 10 ** Math.floor(Math.log10((span * 1.3) / 4));
+    const step = m * mag;
+    const bottom = Math.max(0, Math.floor((lo - span * 0.1) / step) * step);
+    if (bottom + 4 * step >= hi + span * 0.1) {
+      const ticks = [0, 1, 2, 3, 4].map((i) => Number((bottom + i * step).toPrecision(12)));
+      return { domain: [ticks[0], ticks[4]], ticks };
+    }
+  }
+  return { domain: [0, hi], ticks: [0, hi] };
+}
+
+/** Axis-mark text with as many decimals as the step between marks needs (0.8 / 1.6 / 2.4, not 1 / 2 / 2),
+ *  thousands separated (3,500). */
+export function tickFormat(ticks: number[]): (v: number) => string {
+  const step = ticks.length > 1 ? Math.abs(ticks[1] - ticks[0]) : 1;
+  // fewest decimals (0-3) that show every mark exactly: step 0.25 → 2, 0.8 → 1, 500 → 0
+  const digits = [0, 1, 2, 3].find((d) => Math.abs(step * 10 ** d - Math.round(step * 10 ** d)) < 1e-6) ?? 3;
+  return (v: number) => v.toLocaleString("en-US", { maximumFractionDigits: digits, minimumFractionDigits: digits });
+}
+
+/** YAxis props for niceScale: domain and the 5 equal marks. */
+export function yScale(max: number) {
+  const { top, ticks } = niceScale(max);
+  return { domain: [0, top] as [number, number], ticks, interval: 0 as const, tickFormatter: tickFormat(ticks) };
+}
+
+/** Even marks for a time axis in seconds (every 30 s, 1, 2, 5, 10, 15, 30 or 60 min): no odd last mark like 4:21. */
+export function timeTicks(maxSec: number, most = 6): number[] {
+  const steps = [15, 30, 60, 120, 300, 600, 900, 1800, 3600];
+  const step = steps.find((s) => maxSec / s <= most) ?? 3600;
+  const out: number[] = [];
+  for (let t = 0; t <= maxSec + 0.001; t += step) out.push(t);
+  return out;
+}
+
+/** X axis for "by number of users" charts: room at both ends so the first and last points and their labels do not
+ *  touch the edges, and the axis name centred under the plot. */
+export function usersAxis(tick: object) {
+  return {
+    dataKey: "users", tick, axisLine: false as const, tickLine: false as const, interval: 0 as const,
+    padding: { left: 18, right: 26 }, height: 38,
+    label: { value: "users (requests at the same time)", position: "insideBottom" as const, offset: 0,
+             fontSize: 11, fill: "#9198ae" },
+  };
+}
+
 export type Tone = "good" | "warn" | "bad" | "neutral";
 const TONE: Record<Tone, string> = { good: "tone-good", warn: "tone-warn", bad: "tone-bad", neutral: "tone-neutral" };
 
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/layout/AppShell.tsx src/components/layout/AppShell.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/components/layout/AppShell.tsx	2026-12-09 08:35:55.698993026 +0000
+++ src/components/layout/AppShell.tsx	2026-12-09 08:37:57.260250700 +0000
@@ -8,6 +8,8 @@
 } from "../../ui/icons";
 import Logo, { APP_NAME } from "./Logo";
 import ThemeToggle from "./ThemeToggle";
+import PageErrorBoundary from "../common/PageErrorBoundary";
+import { timeZoneLabel } from "../../utils/format";
 import { useLogout, useMe } from "../../hooks/useAuth";
 import { get } from "../../api/client";
 import type { Job } from "../../api/jobs";
@@ -17,7 +19,7 @@
 const KEY = "me-sidebar";
 const ACTIVE = ["queued", "preparing", "running"];
 
-type NavItem = { to: string; label: string; icon: (s: number) => ReactNode };
+type NavItem = { to: string; label: string; icon: (s: number) => ReactNode; also?: string[] };
 const NAV: { group: string; items: NavItem[] }[] = [
   { group: "Overview", items: [{ to: "/", label: "Dashboard", icon: (s) => <DashboardIcon size={s} /> }] },
   {
@@ -33,7 +35,7 @@
     items: [
       { to: "/metrics", label: "Metrics", icon: (s) => <InsightsIcon size={s} /> },
       { to: "/reports", label: "Reports", icon: (s) => <DocumentIcon size={s} /> },
-      { to: "/recipes", label: "Recipes", icon: (s) => <BookIcon size={s} /> },
+      { to: "/models", label: "Models", icon: (s) => <BookIcon size={s} />, also: ["/recipes", "/known-issues", "/what-helped"] },
     ],
   },
   { group: "Admin", items: [{ to: "/settings", label: "Settings", icon: (s) => <SettingsIcon size={s} /> }] },
@@ -47,7 +49,10 @@
   "/explorer": { title: "Trial explorer", section: "Evaluate", sub: "Compare trials side by side across jobs and configurations.", icon: (s) => <ExploreIcon size={s} /> },
   "/metrics": { title: "Utilization metrics", section: "Insights", sub: "How well the fleet is used, week over week.", icon: (s) => <InsightsIcon size={s} /> },
   "/reports": { title: "Reports", section: "Insights", sub: "Release reports for finished evaluations.", icon: (s) => <DocumentIcon size={s} /> },
-  "/recipes": { title: "Recipe library", section: "Insights", sub: "Proven serving configurations, ready to reuse.", icon: (s) => <BookIcon size={s} /> },
+  "/models": { title: "Models", section: "Insights", sub: "Model profiles, serving recipes, known issues and what helped.", icon: (s) => <BookIcon size={s} /> },
+  "/recipes": { title: "Models", section: "Insights", sub: "Model profiles, serving recipes, known issues and what helped.", icon: (s) => <BookIcon size={s} /> },
+  "/known-issues": { title: "Models", section: "Insights", sub: "Model profiles, serving recipes, known issues and what helped.", icon: (s) => <BookIcon size={s} /> },
+  "/what-helped": { title: "Models", section: "Insights", sub: "Model profiles, serving recipes, known issues and what helped.", icon: (s) => <BookIcon size={s} /> },
   "/settings": { title: "Settings", section: "Admin", sub: "Servers, checks and evaluation defaults.", icon: (s) => <SettingsIcon size={s} /> },
 };
 
@@ -124,7 +129,8 @@
             {g.items.map((it) => {
               const badge = it.to === "/jobs" && active > 0;
               return (
-                <NavLink key={it.to} to={it.to} end={it.to === "/"} onClick={onNavigate} className="sb-link"
+                <NavLink key={it.to} to={it.to} end={it.to === "/"} onClick={onNavigate}
+                  className={({ isActive }) => cx("sb-link", (isActive || it.also?.some((p) => pathname.startsWith(p))) && "active")}
                   data-tip={badge ? `${it.label} · ${active} in progress` : it.label} aria-label={it.label}>
                   <span className="sb-nav-ico">{it.icon(17)}{badge && collapsed && <i className="sb-dot" />}</span>
                   <span className="sb-label">{it.label}</span>
@@ -202,6 +208,7 @@
               <span className="ph-state-dot" />
               <span className="ph-state-v">{active > 0 ? <><b className="num">{active}</b> in progress</> : "All quiet"}</span>
             </Link>
+            {wide && <span className="ph-tz text-xs muted nowrap" title="Every time in the app is shown in this zone">Times: {timeZoneLabel()}</span>}
             <span className="ph-sep" aria-hidden="true" />
             <ThemeToggle />
           </div>
@@ -211,7 +218,7 @@
           {/* pages load on first visit (see App.tsx); the menu and header stay while one loads */}
           <div className="page-body" key={pathname}>
             <Suspense fallback={<Loading pad={64} />}>
-              <Outlet />
+              <PageErrorBoundary key={pathname}><Outlet /></PageErrorBoundary>
             </Suspense>
           </div>
         </main>
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/main.tsx src/main.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/main.tsx	2026-12-09 08:35:56.415993008 +0000
+++ src/main.tsx	2026-12-09 08:37:43.396716300 +0000
@@ -3,10 +3,12 @@
 import { BrowserRouter } from "react-router-dom";
 import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
 import App from "./App";
+import { setTimeZone } from "./utils/format";
 import "@fontsource-variable/jetbrains-mono";
 import "./styles/app.css";
 import "./styles/rich.css";
 import "./styles/theme-dark.css";
+import "./styles/models.css";
 
 const queryClient = new QueryClient({
   defaultOptions: { queries: { retry: 1, refetchOnWindowFocus: false } },
@@ -14,12 +16,26 @@
 
 // The look is CSS variables (src/styles/app.css light, src/styles/theme-dark.css dark), switched by
 // <html data-theme> (src/theme/theme.ts), so no theme provider is needed.
-createRoot(document.getElementById("root")!).render(
-  <StrictMode>
-    <QueryClientProvider client={queryClient}>
-      <BrowserRouter>
-        <App />
-      </BrowserRouter>
-    </QueryClientProvider>
-  </StrictMode>,
-);
+// times are shown in the servers' zone: ask the backend which one before the first render (default Asia/Seoul;
+// never wait more than 2 s, and render anyway if the call fails)
+async function loadTimeZone() {
+  const ctl = new AbortController();
+  const timer = setTimeout(() => ctl.abort(), 2000);
+  try {
+    const r = await fetch("/api/health", { signal: ctl.signal });
+    if (r.ok) setTimeZone((await r.json())?.time_zone);
+  } catch { /* keep the default */ } finally {
+    clearTimeout(timer);
+  }
+}
+
+void loadTimeZone().then(() =>
+  createRoot(document.getElementById("root")!).render(
+    <StrictMode>
+      <QueryClientProvider client={queryClient}>
+        <BrowserRouter>
+          <App />
+        </BrowserRouter>
+      </QueryClientProvider>
+    </StrictMode>,
+  ));
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Dashboard/DashboardPage.tsx src/pages/Dashboard/DashboardPage.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Dashboard/DashboardPage.tsx	2026-12-09 08:35:56.206993014 +0000
+++ src/pages/Dashboard/DashboardPage.tsx	2026-12-09 08:48:04.346795800 +0000
@@ -1,18 +1,104 @@
+import { useState } from "react";
 import { useNavigate } from "react-router-dom";
 import { useQuery } from "@tanstack/react-query";
-import { Alert, Badge, Button, Card, CardBody, CardHeader, Col, Empty, Grid, Link, Row, Stack, Table } from "../../ui";
-import { AddCircleIcon, ArrowRightIcon, BoltIcon, CheckCircleIcon, ClockIcon, ExternalIcon, GaugeIcon, ListIcon, PlayCircleIcon, ServerIcon, TrophyIcon, VerifiedIcon } from "../../ui/icons";
+import { Alert, Badge, Button, Card, CardBody, CardHeader, Col, Empty, Grid, Link, LinkButton, Row, Stack, Table } from "../../ui";
+import { AddCircleIcon, ArrowRightIcon, BoltIcon, CheckCircleIcon, ClockIcon, DownloadIcon, ExternalIcon, GaugeIcon, ListIcon, PlayCircleIcon, ServerIcon, TrophyIcon, VerifiedIcon } from "../../ui/icons";
 import { useMe } from "../../hooks/useAuth";
 import { get } from "../../api/client";
-import type { Job, JobDetail, MetricsSummary } from "../../api/jobs";
+import type { Job, JobDetail, MetricsSummary, Recipe, Report } from "../../api/jobs";
+import type { ProfileList, ProfileSummary } from "../../api/profiles";
 import type { Server, SettingsSection } from "../../api/types";
 import { StatusChip, VerdictChip } from "../../components/common/Chips";
 import JobStepper from "../../components/common/JobStepper";
-import StaleJobWarning from "../../components/common/StaleJobWarning";
-import BestSoFarChart, { bestSoFarPoints } from "../../components/common/BestSoFarChart";
+import StaleJobWarning, { isStale } from "../../components/common/StaleJobWarning";
+import BestSoFarChart, { bestSoFarPoints, metricText } from "../../components/common/BestSoFarChart";
+import BestResult from "../../components/common/BestResult";
 import { StatRow, StatTile, type Tone } from "../../components/common/chartKit";
-import { duration, num, ppCheck, serverLabel } from "../../utils/format";
-import GpuTiles from "../../components/common/GpuTiles";
+import { clockTime, dateOnly, duration, ppCheck, secs, serverLabel } from "../../utils/format";
+import GpuTiles, { GpuLegend, allowedSet, gpuTypes, viewOf } from "../../components/common/GpuTiles";
+
+const DAY_MS = 24 * 3600_000;
+const IDLE_ALERT_MIN = 60;
+const LOW_DISK_TB = 0.5;
+
+interface Attention { key: string; text: string; to: string; kind?: string; server?: string; since?: string }
+
+// Most serious first: a broken server or a stuck job before a reminder.
+const RANK = ["bad", "stale", "end", "disk", "idle", "old", "prof", "drafts"];
+const SHOWN = 3;
+
+/** Everything that needs a person, one line each. Empty when all is well. */
+function attentionItems(jobs: Job[], servers: Server[], drafts: number, everyMin: number, now: number,
+  profiles: ProfileSummary[] = []): Attention[] {
+  const out: Attention[] = [];
+  for (const j of jobs) {
+    if (isStale(j)) out.push({ key: `stale${j.id}`, to: `/jobs/${j.id}`,
+      kind: "stale", text: `Job #${j.id} ${j.model_name}: no sign of life for ${duration(j.heartbeat_at)}, it may be stuck` });
+    if (["alerted", "failed"].includes(j.status) && j.finished_at && now - Date.parse(j.finished_at) < DAY_MS)
+      out.push({ key: `end${j.id}`, to: `/jobs/${j.id}`, kind: "end",
+        text: `Job #${j.id} ${j.model_name} ended ${j.status === "alerted" ? "Alerted" : "Failed"} ${duration(j.finished_at)} ago` });
+  }
+  for (const s of servers) {
+    if (s.role === "disabled" || s.enabled === false) continue;
+    const c = s.last_check;
+    if (c && !c.ok) out.push({ key: `bad${s.id}`, to: "/settings", kind: "bad", text: `${s.name}: ${c.errors?.[0] ?? "needs attention"}` });
+    if (s.last_check_at && now - Date.parse(s.last_check_at) > Math.max(3 * everyMin, 15) * 60_000)
+      out.push({ key: `old${s.id}`, to: "/settings", kind: "old", server: s.name, since: s.last_check_at,
+        text: `${s.name}: not checked for ${duration(s.last_check_at)}` });
+    if (c?.disk && c.disk.free_tb < LOW_DISK_TB)
+      out.push({ key: `disk${s.id}`, to: "/settings", kind: "disk", text: `${s.name}: only ${Math.round(c.disk.free_tb * 1000)} GB disk free` });
+    if (c) {
+      const idle = c.gpus.map((g) => viewOf(g, s.running_trials ?? [], allowedSet(s.allowed_gpus), c.gpu_memory_gb, now))
+        .filter((v) => v.state === "idle" && v.g.idle_since && now - Date.parse(v.g.idle_since) >= IDLE_ALERT_MIN * 60_000);
+      if (idle.length) {
+        const gb = Math.round(idle.reduce((a, v) => a + (v.g.memory_used_gb ?? 0), 0));
+        out.push({ key: `idle${s.id}`, to: "/", kind: "idle", text: `${s.name} GPU ${idle.map((v) => v.g.index).join(", ")}: `
+          + `idle for over ${IDLE_ALERT_MIN} min while holding ${gb} GB` });
+      }
+    }
+  }
+  if (drafts) out.push({ key: "drafts", to: "/recipes", kind: "drafts", text: `${drafts} recipe${drafts === 1 ? "" : "s"} waiting for approval` });
+  for (const p of profiles) {
+    if (p.pending) out.push({ key: `prof${p.name}`, to: `/models?p=${encodeURIComponent(p.name)}`, kind: "prof",
+      text: `${p.display_name}: ${p.pending} profile change${p.pending === 1 ? "" : "s"} waiting for Accept or Keep current` });
+  }
+  return tidy(out);
+}
+
+/** Same kind on several servers or profiles becomes one line; then most serious first. */
+function tidy(items: Attention[]): Attention[] {
+  const old = items.filter((i) => i.kind === "old");
+  const prof = items.filter((i) => i.kind === "prof");
+  const rest = items.filter((i) => !(old.length > 1 && i.kind === "old") && !(prof.length > 1 && i.kind === "prof"));
+  if (old.length > 1) {
+    const oldest = old.map((i) => i.since!).sort()[0];
+    rest.push({ key: "old", kind: "old", to: "/settings",
+      text: `${old.length} servers not checked recently, the longest for ${duration(oldest)} (${old.map((i) => i.server).join(", ")})` });
+  }
+  if (prof.length > 1) {
+    rest.push({ key: "prof", kind: "prof", to: "/models", text: `${prof.length} model profiles have changes waiting for Accept or Keep current` });
+  }
+  const rank = (i: Attention) => { const r = RANK.indexOf(i.kind ?? ""); return r < 0 ? RANK.length : r; };
+  return rest.map((i, n) => ({ i, n })).sort((a, b) => rank(a.i) - rank(b.i) || a.n - b.n).map((x) => x.i);
+}
+
+function AttentionBar({ items, loading, partial }: { items: Attention[]; loading: boolean; partial: boolean }) {
+  const [all, setAll] = useState(false);
+  if (loading) return null;
+  if (!items.length && partial) return null;   // jobs or servers did not load: "all good" would be a guess
+  if (!items.length) return <div className="attn-ok"><CheckCircleIcon size={16} />All good. Nothing needs you right now.</div>;
+  return (
+    <Alert className="attn" tone={items.some((i) => i.kind === "bad" || i.kind === "stale") ? "error" : "warning"}
+      title={`${items.length} thing${items.length === 1 ? " needs" : "s need"} you`}>
+      {(all ? items : items.slice(0, SHOWN)).map((i) => (
+        <div key={i.key} className="attn-line text-sm">{i.text} · <Link to={i.to}>Open</Link></div>
+      ))}
+      {items.length > SHOWN && (
+        <LinkButton className="text-sm fw-600 mt-4" onClick={() => setAll(!all)}>{all ? "Show fewer" : `${items.length - SHOWN} more`}</LinkButton>
+      )}
+    </Alert>
+  );
+}
 
 const tone = (v: number | null | undefined, target: number, below: Tone = "warn"): Tone =>
   v === null || v === undefined ? "neutral" : v >= target ? "good" : below;
@@ -22,7 +108,9 @@
 function RunningJob({ job }: { job: Job }) {
   const { data } = useQuery({ queryKey: ["job", job.id], queryFn: () => get<JobDetail>(`/jobs/${job.id}`), refetchInterval: 10_000 });
   const curve = bestSoFarPoints(data?.trials ?? [], data?.goal?.metric ?? "tps_per_gpu");
-  const gain = job.best?.tps_per_gpu && job.start_tps_per_gpu ? Math.round((job.best.tps_per_gpu / job.start_tps_per_gpu - 1) * 100) : null;
+  const metric = job.goal?.metric ?? "tps_per_gpu";
+  const bestV = !job.best ? null : metric === "ttft" ? job.best.ttft_p95_ms : metric === "tpot" ? job.best.tpot_p95_ms : job.best.tps_per_gpu;
+  const gain = metric === "tps_per_gpu" && job.best?.tps_per_gpu && job.start_tps_per_gpu ? Math.round((job.best.tps_per_gpu / job.start_tps_per_gpu - 1) * 100) : null;
   return (
     <Card className="h100"><CardBody>
       <CardHeader title="Running job" icon={<PlayCircleIcon size={19} />} sub="Live progress and the best result so far"
@@ -35,7 +123,7 @@
       <JobStepper job={job} compact />
       <StaleJobWarning job={job} />
       <p className="text-sm muted">
-        Best so far: <b className="num" style={{ color: "var(--text)" }}>{num(job.best?.tps_per_gpu)} tok/s/GPU</b>{job.best ? ` (trial ${job.best.trial_number})` : ""}
+        Best so far: <b className="num" style={{ color: "var(--text)" }}>{bestV === null || bestV === undefined ? "—" : metricText(metric, bestV)}</b>{job.best ? ` (trial ${job.best.trial_number})` : ""}
         {gain !== null ? <> · <span className="c-success fw-600">+{gain}%</span> vs start</> : ""}{job.best ? ` · GSM8K ${ppCheck(job.best.accuracy_delta_pp, job.best.accuracy_mode)}` : ""}
       </p>
       {curve.length > 1 && data && (
@@ -50,14 +138,37 @@
 export default function DashboardPage() {
   const navigate = useNavigate();
   const { data: m } = useQuery({ queryKey: ["summary"], queryFn: () => get<MetricsSummary>("/metrics/summary"), refetchInterval: 60_000 });
-  const { data: jobs } = useQuery({ queryKey: ["jobs", "all"], queryFn: () => get<Job[]>("/jobs?status=all"), refetchInterval: 10_000 });
+  const { data: jobs, dataUpdatedAt, error: jobsError } = useQuery({ queryKey: ["jobs", "all"], queryFn: () => get<Job[]>("/jobs?status=all"), refetchInterval: 10_000 });
   // the worker re-checks every server every 2–10 min (Settings → GPU servers); reading the result is cheap
   const { data: servers, error } = useQuery({ queryKey: ["servers"], queryFn: () => get<Server[]>("/settings/servers"), refetchInterval: 30_000 });
   const { data: checks } = useQuery({ queryKey: ["settings", "server_checks"], queryFn: () => get<SettingsSection>("/settings/server_checks") });
+  const { data: recipes } = useQuery({ queryKey: ["recipes"], queryFn: () => get<Recipe[]>("/recipes"), refetchInterval: 300_000 });
+  const { data: profiles } = useQuery({ queryKey: ["profiles"], queryFn: () => get<ProfileList>("/profiles"), refetchInterval: 300_000 });
+  const { data: reports } = useQuery({ queryKey: ["reports", "latest"], queryFn: () => get<Report[]>("/reports?limit=1"), refetchInterval: 300_000 });
   const every = Number(checks?.check_every_minutes ?? 2);
-  const running = jobs?.find((j) => j.status === "running" || j.status === "preparing");
-  const queued = (jobs ?? []).filter((j) => j.status === "queued");
-  const recent = (jobs ?? []).filter((j) => ["done", "partial", "alerted", "failed"].includes(j.status)).slice(0, 5);
+  const now = Date.now();
+  const all = jobs ?? [];
+  const runningAll = all.filter((j) => j.status === "running" || j.status === "preparing");
+  const running = runningAll[0];
+  const queued = all.filter((j) => j.status === "queued")
+    .sort((a, b) => (a.starts_in_seconds ?? Infinity) - (b.starts_in_seconds ?? Infinity) || b.priority - a.priority || a.id - b.id);
+  const recent = all.filter((j) => ["done", "partial", "alerted", "failed"].includes(j.status)).slice(0, 6);
+  const runningOn = new Map(runningAll.map((j) => [j.server_name ?? "", j]));
+  // servers running a job first, then other test servers, then production; disabled ones are listed apart
+  const rank = (s: Server) => (runningOn.has(s.name) ? 0 : s.role === "test" ? 1 : 2);
+  const active = (servers ?? []).filter((s) => s.role !== "disabled" && s.enabled !== false).sort((a, b) => rank(a) - rank(b) || a.id - b.id);
+  const off = (servers ?? []).filter((s) => s.role === "disabled" || s.enabled === false);
+  const jobsFailed = jobs === undefined && !!jobsError;
+  const loading = (jobs === undefined && !jobsError) || (servers === undefined && !error);
+  const items = attentionItems(all, servers ?? [], (recipes ?? []).filter((r) => r.status === "draft").length, every, now,
+    profiles?.profiles ?? []);
+  const report = reports?.[0];
+  const when = (j: Job) => {
+    if (j.starts_in_seconds === 0) return "next";
+    if (j.starts_in_seconds != null) return `in about ${secs(j.starts_in_seconds)}`;
+    const ahead = runningOn.get(j.server_name ?? "");
+    return ahead ? `after #${ahead.id}` : "waiting";   // no estimate yet: say what it waits for
+  };
 
   const { data: me } = useMe();
   const hour = new Date().getHours();
@@ -71,7 +182,8 @@
           <div className="eyebrow">Overview</div>
           <h2>{greeting}{name ? `, ${name}` : ""}</h2>
           <p>
-            {running ? <>Job <b>#{running.id} · {running.model_name}</b> is {running.status}.</> : "No job is running right now."}
+            {runningAll.length > 1 ? <><b>{runningAll.length} jobs</b> are running.</>
+              : running ? <>Job <b>#{running.id} · {running.model_name}</b> is {running.status}.</> : "No job is running right now."}
             {" "}{queued.length > 0 ? `${queued.length} waiting in the queue.` : "The queue is empty."}
           </p>
         </div>
@@ -81,6 +193,9 @@
         </Row>
       </section>
 
+      <AttentionBar items={items} loading={loading} partial={jobsFailed || (servers === undefined && !!error)} />
+      {jobsError && <Alert tone="error" className="mb-16">Jobs could not be loaded: {(jobsError as Error).message}</Alert>}
+
       <StatRow>
         <StatTile icon={<GaugeIcon size={17} />} label="GPU utilization · this week" value={m?.gpu_util_pct != null ? `${m.gpu_util_pct}%` : "—"}
           tone={tone(m?.gpu_util_pct, m?.gpu_util_target ?? 70, "bad")} note={vsTarget(m?.gpu_util_pct, m?.gpu_util_target ?? 70, "%")} />
@@ -98,7 +213,7 @@
 
       <Grid>
         <Col xs={12} md={7}>
-          {running ? <RunningJob job={running} /> : (
+          {runningAll.length > 0 ? <Stack gap={16}>{runningAll.map((j) => <RunningJob key={j.id} job={j} />)}</Stack> : (
             <Card className="h100"><CardBody>
               <CardHeader title="Running job" icon={<PlayCircleIcon size={19} />} sub="Live progress and the best result so far" />
               <Empty style={{ padding: "40px 16px" }}>
@@ -112,9 +227,21 @@
         </Col>
         <Col xs={12} md={5}>
           <Stack gap={16}>
-            {error && <Alert tone="error">{(error as Error).message}</Alert>}
-            {(servers ?? []).map((s) => {
+            {error && <Alert tone="error">GPU servers could not be loaded: {(error as Error).message}</Alert>}
+            {active.length > 0 && (
+              <Row gap={8} wrap justify="space-between">
+                {active.some((s) => (s.last_check?.gpus ?? []).length > 0) ? <GpuLegend /> : <span />}
+                {dataUpdatedAt > 0 && <span className="text-xs muted">Updated {clockTime(dataUpdatedAt)}</span>}
+              </Row>
+            )}
+            {servers && active.length === 0 && (
+              <Card><CardBody><p className="text-sm muted">No active GPU servers. <Link to="/settings">Add one in Settings</Link>.</p></CardBody></Card>
+            )}
+            {active.map((s) => {
               const c = s.last_check;
+              const lowDisk = c?.disk && c.disk.free_tb < LOW_DISK_TB;
+              const job = runningOn.get(s.name);
+              const next = queued.find((q) => q.server_name === s.name);
               return (
                 <Card key={s.id}><CardBody>
                   <Row gap={10} wrap className="mb-12">
@@ -125,10 +252,20 @@
                   </Row>
                   {c ? (
                     <>
-                      {c.gpu_count > 0 && <p className="text-sm muted">{c.gpu_count} GPUs{c.gpu_memory_gb ? ` · ${c.gpu_memory_gb} GB each` : ""} · driver {c.driver} · CUDA {c.cuda}{c.disk ? ` · ${c.disk.free_tb} TB free` : ""}</p>}
+                      {c.gpu_count > 0 && <p className="text-sm muted">
+                        {gpuTypes(c.gpus ?? [], c.gpu_memory_gb) || `${c.gpu_count} GPUs`} · driver {c.driver} · CUDA {c.cuda}
+                        {c.disk ? <> · <span className={lowDisk ? "c-warning fw-600" : undefined}>disk {c.disk.free_tb >= 1 ? `${c.disk.free_tb} TB` : `${Math.round(c.disk.free_tb * 1000)} GB`} free</span></> : ""}
+                      </p>}
+                      {s.role !== "production" && (
+                        <p className="text-sm mt-4">
+                          {job ? <>Running <Link to={`/jobs/${job.id}`}>#{job.id} {job.model_name}</Link></>
+                            : <><span className="fw-600">{c.ok ? "Ready for jobs" : "No job of ours running; the last check found a problem"}</span>
+                              <span className="muted"> · {next ? <>next: <Link to={`/jobs/${next.id}`}>#{next.id} {next.model_name}</Link></> : "nothing queued for this server"}</span></>}
+                        </p>
+                      )}
                       {!c.ok && (c.errors ?? []).map((e) => <p key={e} className="text-sm c-warning">{e}</p>)}
                       {s.last_check_at && <p className="text-xs faint">Updated {duration(s.last_check_at)} ago</p>}
-                      {c.gpus.length > 0 && <GpuTiles server={s} />}
+                      {c.gpus.length > 0 && <GpuTiles server={s} now={now} />}
                     </>
                   ) : <p className="text-sm muted">
                     {s.role === "disabled" ? "Disabled — not checked." : `Waiting for the first automatic check (every ${every} min).`}
@@ -140,6 +277,9 @@
                 </CardBody></Card>
               );
             })}
+            {off.length > 0 && (
+              <p className="text-xs muted">{off.map((s) => `${s.name} (IP ${s.host})`).join(", ")}: disabled, not checked · <Link to="/settings">Settings</Link></p>
+            )}
           </Stack>
         </Col>
 
@@ -148,14 +288,23 @@
             <CardHeader title="Queue" icon={<ClockIcon size={19} />} iconTone="sky" sub="Jobs waiting for a GPU server" right={queued.length > 0 ? <Badge label={`${queued.length} waiting`} /> : undefined} />
             {queued.length === 0 ? <p className="text-sm muted">Nothing waiting.</p> : (
               <Table dense hover>
-                <thead><tr><th>#</th><th>Model</th><th>Waiting</th></tr></thead>
+                <thead><tr><th>#</th><th>Model</th><th>Server</th><th>Starts</th></tr></thead>
                 <tbody>{queued.map((j) => (
                   <tr key={j.id} onClick={() => navigate(`/jobs/${j.id}`)}>
-                    <td className="muted num">{j.id}</td><td className="fw-500">{j.model_name}</td><td className="muted nowrap">{duration(j.created_at)}</td>
+                    <td className="muted num">{j.id}</td><td className="fw-500">{j.model_name}</td>
+                    <td className="muted nowrap">{j.server_name ?? "—"}</td>
+                    <td className="muted nowrap" title={`waiting ${duration(j.created_at)}`}>{when(j)}</td>
                   </tr>
                 ))}</tbody>
               </Table>
             )}
+            {report && (
+              <Row gap={8} className="mt-12">
+                <Button size="sm" variant="outline" href={`/api/reports/${report.id}/download?format=xlsx`} startIcon={<DownloadIcon size={14} />}>
+                  Latest {report.type} report ({dateOnly(report.period_start)})
+                </Button>
+              </Row>
+            )}
           </CardBody></Card>
         </Col>
         <Col xs={12} md={7}>
@@ -163,10 +312,12 @@
             <CardHeader title="Recent results" icon={<TrophyIcon size={19} />} iconTone="gold" sub="The latest finished evaluations" right={<Link to="/jobs" className="text-sm">All jobs</Link>} />
             {recent.length === 0 ? <p className="text-sm muted">No finished jobs yet.</p> : (
               <Table dense hover>
-                <thead><tr><th>#</th><th>Model</th><th className="right">Best tok/s/GPU</th><th>Verdict</th></tr></thead>
+                <thead><tr><th>#</th><th>Model</th><th className="right" title="Best trial in the job's goal metric">Best result</th><th className="right">GSM8K</th><th className="right">Took</th><th>Verdict</th></tr></thead>
                 <tbody>{recent.map((j) => (
                   <tr key={j.id} onClick={() => navigate(`/jobs/${j.id}`)}>
-                    <td className="muted num">{j.id}</td><td className="fw-500">{j.model_name}</td><td className="right num fw-600">{j.verdict === "hold" ? <span className="muted fw-500" title="The job ended on Hold: its fastest config did not pass the checks">none passed</span> : num(j.best?.tps_per_gpu)}</td>
+                    <td className="muted num">{j.id}</td><td className="fw-500">{j.model_name}</td><td className="right fw-600 nowrap"><BestResult job={j} /></td>
+                    <td className="right num nowrap">{ppCheck(j.best?.accuracy_delta_pp, j.best?.accuracy_mode)}</td>
+                    <td className="right muted nowrap">{j.started_at && j.finished_at ? secs((Date.parse(j.finished_at) - Date.parse(j.started_at)) / 1000) : "—"}</td>
                     <td>{j.verdict ? <VerdictChip verdict={j.verdict} /> : <StatusChip status={j.status} />}</td>
                   </tr>
                 ))}</tbody>
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Explorer/ExplorerPage.tsx src/pages/Explorer/ExplorerPage.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Explorer/ExplorerPage.tsx	2026-12-09 08:35:56.369993010 +0000
+++ src/pages/Explorer/ExplorerPage.tsx	2026-12-09 08:44:47.551090100 +0000
@@ -1,7 +1,8 @@
-import { useState } from "react";
+import { useMemo, useState } from "react";
 import { useNavigate } from "react-router-dom";
 import { useQuery } from "@tanstack/react-query";
-import { Alert, Button, Card, CardBody, Col, Grid, Link, Loading, Select, Table, TextField, Tooltip } from "../../ui";
+import { Alert, Badge, Button, Card, CardBody, Col, Grid, Link, Loading, Segmented, Select, Table, TextField, Tooltip } from "../../ui";
+import { safeUrl } from "../../components/common/AgentSource";
 import { ExploreIcon, SearchIcon } from "../../ui/icons";
 import { get } from "../../api/client";
 import type { ExplorerRow } from "../../api/jobs";
@@ -40,7 +41,6 @@
 export default function ExplorerPage() {
   const [form, setForm] = useState({ model: "", param: "", value: "", source: "" });
   const [query, setQuery] = useState(form);
-  const navigate = useNavigate();
   const qs = new URLSearchParams(Object.entries(query).filter(([, v]) => v)).toString();
   const { data, isLoading, error } = useQuery({ queryKey: ["explorer", qs], queryFn: () => get<ExplorerRow[]>(`/trials/search?${qs}`) });
   const set = (k: keyof typeof form) => (e: { target: { value: string } }) => setForm((f) => ({ ...f, [k]: e.target.value }));
@@ -58,7 +58,7 @@
             <Col xs={12} sm={6} md={2}><TextField label="Value" value={form.value} onChange={set("value")} disabled={!form.param} /></Col>
             <Col xs={12} sm={6} md={2}>
               <Select label="Source" value={form.source} onChange={set("source")}
-                options={["", "cookbook", "agent", "planner", "profile", "user", "reused"].map((s) => ({ value: s, label: s || "Any" }))} />
+                options={["", "cookbook", "learned", "agent", "planner", "profile", "user", "reused"].map((s) => ({ value: s, label: s || "Any" }))} />
             </Col>
             <Col xs={12} md={2}><Button type="submit" variant="solid" fullWidth startIcon={<SearchIcon size={16} />}>Search</Button></Col>
           </Grid>
@@ -66,14 +66,47 @@
       </Card>
       {isLoading && <Loading />}
       {error && <Alert tone="error">{(error as Error).message}</Alert>}
-      {data && (
+      {data && <TrialTable rows={data} filtered={Object.values(query).some((v) => v.trim() !== "")} />}
+      <p className="text-sm muted mt-12">
+        Every trial of every job is kept. The Parameter Planner uses the same history to start new jobs from values that worked before.
+      </p>
+    </div>
+  );
+}
+
+const LIMIT = 300;   // the API returns at most this many trials, newest first
+const GOOD = new Set(["pass", "done"]);
+type Sort = "newest" | "fastest";
+
+function TrialTable({ rows, filtered }: { rows: ExplorerRow[]; filtered: boolean }) {
+  const navigate = useNavigate();
+  const [sort, setSort] = useState<Sort>("newest");
+  const data = useMemo(() => (sort === "fastest"
+    ? [...rows].sort((a, b) => (b.tps_per_gpu ?? -1) - (a.tps_per_gpu ?? -1) || b.trial_id - a.trial_id) : rows), [rows, sort]);
+  // the fastest trial that passed, per job: marked "best"
+  const bestOf = useMemo(() => {
+    const m = new Map<number, ExplorerRow>();
+    for (const r of rows) {
+      if (!GOOD.has(r.status) || !((r.tps_per_gpu ?? 0) > 0)) continue;
+      const b = m.get(r.job_id);
+      if (!b || (r.tps_per_gpu ?? 0) > (b.tps_per_gpu ?? 0)) m.set(r.job_id, r);
+    }
+    return m;
+  }, [rows]);
+  const jobs = new Set(rows.map((r) => r.job_id)).size;
+  return (
         <Card className="rt-card">
           <div className="rt-head">
             <span className="card-ico"><ExploreIcon size={18} /></span>
             <div className="grow minw0">
               <div className="rt-title">Trials</div>
-              <div className="text-xs muted">{data.length} {data.length === 1 ? "trial" : "trials"} match · click a row to open the trial</div>
+              <div className="text-xs muted">
+                {data.length} {data.length === 1 ? "trial" : "trials"} in {jobs} {jobs === 1 ? "job" : "jobs"}
+                {data.length >= LIMIT ? ` · showing the latest ${LIMIT}, narrow the search to see older ones` : ""} · click a row to open the trial
+              </div>
             </div>
+            <Segmented<Sort> size="sm" value={sort} onChange={setSort}
+              items={[{ value: "newest", label: "Newest first" }, { value: "fastest", label: "Fastest first" }]} />
           </div>
           <Table hover className="rt">
             <thead><tr><th>Model</th><th>Phase</th><th>Key settings</th><th>Source</th><th className="right">tok/s/GPU</th><th className="right">GSM8K vs base</th><th>Status</th><th className="right">Finished</th></tr></thead>
@@ -94,22 +127,21 @@
                     <td><span className="rt-chip">{phaseLabel(r.phase)}</span></td>
                     <td style={{ maxWidth: 440 }} title={settingsText(r.config)}><SettingTags config={r.config} /></td>
                     <td style={{ maxWidth: 240 }}><SourceChip source={r.source} /><AgentSource s={r.agent_source} /></td>
-                    <td className="right"><span className="rt-big num">{num(r.tps_per_gpu)}</span></td>
+                    <td className="right">
+                      <span className="rt-big num">{num(r.tps_per_gpu)}</span>
+                      {bestOf.get(r.job_id)?.trial_id === r.trial_id && <div><Badge size="sm" tone="success" variant="outline" label="best in job" /></div>}
+                    </td>
                     <td className="right nowrap num fw-600">{ppCheck(r.accuracy_delta_pp, r.accuracy_mode)}</td>
                     <td><StatusChip status={r.status} /></td>
                     <td className="right"><div className="rt-date">{date}</div>{time && <div className="rt-sub">{time}</div>}</td>
                   </tr>
                 );
               })}
-              {data.length === 0 && <tr><td colSpan={8} className="tc muted" style={{ padding: 32 }}>No trials match.</td></tr>}
+              {data.length === 0 && <tr><td colSpan={8} className="tc muted" style={{ padding: 32 }}>
+                {filtered ? "No trials match these filters." : "No trials yet. They appear here once a job has run."}</td></tr>}
             </tbody>
           </Table>
         </Card>
-      )}
-      <p className="text-sm muted mt-12">
-        Every trial of every job is kept. The Parameter Planner uses the same history to start new jobs from values that worked before.
-      </p>
-    </div>
   );
 }
 
@@ -117,8 +149,9 @@
 function AgentSource({ s }: { s: ExplorerRow["agent_source"] }) {
   if (!s) return null;
   const text = `${s.kind}${s.title ? `: ${s.title}` : ""}`;
-  const body = s.url
-    ? <Link href={s.url} external onClick={(e) => e.stopPropagation()}>{text} ↗</Link>
+  const url = safeUrl(s.url);
+  const body = url
+    ? <Link href={url} external onClick={(e) => e.stopPropagation()}>{text} ↗</Link>
     : text;
   const line = <div className="text-xs muted truncate mt-4" style={{ maxWidth: 220 }}>{body}</div>;
   return s.quote ? <Tooltip title={`“${s.quote}”`} block>{line}</Tooltip> : line;
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Jobs/AgentTab.tsx src/pages/Jobs/AgentTab.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Jobs/AgentTab.tsx	2026-12-09 08:35:56.285993012 +0000
+++ src/pages/Jobs/AgentTab.tsx	2026-12-09 08:50:52.918135100 +0000
@@ -8,7 +8,7 @@
 } from "../../ui/icons";
 import { get } from "../../api/client";
 import type { AgentCandidate, AgentError, AgentRun, AgentStep, JobDetail, Trial } from "../../api/jobs";
-import { dateTime, num, ppCheck } from "../../utils/format";
+import { copyText, dateTime, num, ppCheck } from "../../utils/format";
 import AgentHighlights from "./AgentHighlights";
 import { isKept } from "../../components/agent/modelCard";
 
@@ -40,6 +40,12 @@
   return `${Math.floor(s / 60)}:${String(s % 60).padStart(2, "0")}`;
 }
 
+/** 1 → "1st", 2 → "2nd", 11 → "11th" */
+export function ordinal(n: number): string {
+  const s = n % 100 >= 11 && n % 100 <= 13 ? "th" : ({ 1: "st", 2: "nd", 3: "rd" } as Record<number, string>)[n % 10] ?? "th";
+  return `${n}${s}`;
+}
+
 function gain(score: number | null, base: number | null | undefined): number | null {
   return score !== null && base ? ((score - base) / base) * 100 : null;
 }
@@ -69,7 +75,7 @@
     <button type="button" className="copy-mini"
       onClick={(e) => {
         e.stopPropagation();
-        navigator.clipboard?.writeText(text).then(() => { setDone(true); setTimeout(() => setDone(false), 1200); }).catch(() => undefined);
+        void copyText(text).then((ok) => { if (ok) { setDone(true); setTimeout(() => setDone(false), 1200); } });
       }}>
       {done ? "Copied" : "Copy"}
     </button>
@@ -564,7 +570,7 @@
   if (!v?.ok) status = <Text as="span" size="sm" tone="error"> · {(v?.reasons ?? []).join("; ") || "rejected"}</Text>;
   else if (trial) {
     const [tone, label] = trialResult(trial, keptIds.has(c.id), gain(trial.tps_per_gpu, base), finished);
-    status = <> · <Link to={`/trials/${trial.id}`} onClick={(e) => e.stopPropagation()}>trial {trial.number}</Link>: <Text as="span" size="sm" color={tone === "ok" ? "success.main" : tone === "bad" ? "error.main" : "text.secondary"}>{label}</Text></>;
+    status = <> · <Link to={`/trials/${trial.id}`} onClick={(e) => e.stopPropagation()}>trial {trial.number}</Link>: <Text as="span" size="sm" tone={tone === "ok" ? "success" : tone === "bad" ? "error" : "muted"}>{label}</Text></>;
   } else if (v.result) status = <Text as="span" size="sm" tone="muted"> · not tried: {v.result}</Text>;
   else status = finished
     ? <Text as="span" size="sm" tone="muted"> · passed our checks, not tried in this job</Text>
@@ -578,16 +584,39 @@
           : <CancelIcon size={15} className="c-error" style={{ verticalAlign: "-3px", marginRight: 5 }} />}
         {(c.source_url ?? "").startsWith("https://huggingface.co/") && <Badge size="sm" tone="info" variant="outline" label="Official" style={{ marginRight: 6 }} />}
         <Mono>{flags}</Mono><CopyButton text={flags} />{status}
+        {v?.ok && v.rank && (
+          <Tooltip title={`Ideas are tried in this order, the most likely to help the job's goal first: ${v.rank.why}`}>
+            <Badge size="sm" variant="outline" label={`${ordinal(v.rank.place)} to try of ${v.rank.of}`} style={{ marginLeft: 6 }} />
+          </Tooltip>
+        )}
       </div>
+      {v?.adapted && (
+        <Text size="sm" tone="muted" style={{ marginBlock: 2 }}>
+          Adapted from a {v.adapted.from_gpus}-GPU setup: <Mono>{flagText(v.adapted.removed)}</Mono> left out (this server
+          allows fewer GPUs), the other settings run with this job's own GPU layout.
+        </Text>
+      )}
+      {Object.entries(v?.hints ?? {}).map(([k, x]) => (
+        <Text key={k} size="sm" tone="muted" style={{ marginBlock: 2 }}>
+          <Mono>--{k.replace(/_/g, "-")} {x}</Mono> from this page is tried by the speed search's MoE engine step instead,
+          with a GSM8K check, because it can change results.
+        </Text>
+      ))}
       {v?.quote && <div className="quote text-sm">“{v.quote}”</div>}
       {!v?.quote && v?.why && <Text size="sm" tone="muted" style={{ marginBlock: 2 }}>Why: {v.why}</Text>}
       <Text size="xs" tone="muted">{meta}</Text>
+      {/^https?:\/\//.test(c.source_url ?? "") && (
+        <Text size="xs" tone="muted" style={{ wordBreak: "break-all" }}>
+          Source: <Link href={c.source_url!} onClick={(e) => e.stopPropagation()}>{c.source_url}</Link>
+        </Text>
+      )}
     </div>
   );
 }
 
 function CandidateList(props: { cands: AgentCandidate[]; trialById: Map<number, Trial>; keptIds: Set<number>; base: number | null; finished: boolean }) {
-  const sorted = [...props.cands].sort((a, b) => Number(!!b.validation?.ok) - Number(!!a.validation?.ok));
+  const place = (c: AgentCandidate) => c.validation?.rank?.place ?? Number.MAX_SAFE_INTEGER;
+  const sorted = [...props.cands].sort((a, b) => Number(!!b.validation?.ok) - Number(!!a.validation?.ok) || place(a) - place(b));
   return <div>{sorted.map((c) => <CandidateLine key={c.id} c={c} {...props} />)}</div>;
 }
 
@@ -595,7 +624,7 @@
   step: AgentStep; cands: AgentCandidate[]; trialById: Map<number, Trial>; keptIds: Set<number>; base: number | null; finished: boolean;
 }) {
   const meta = [KIND_LONG[step.source ?? ""] ?? "GitHub issue",
-    step.matched ? `found by "${step.matched}"${step.perf ? " with speed words" : ""}${step.match === "family" ? " (model family, may be about a related model)" : ""}` : null,
+    step.matched ? `found by "${step.matched}"${step.perf ? " with speed words" : ""}${step.match === "family" ? " (the model family's name)" : ""}` : null,
     step.updated ? `updated ${dateTime(step.updated)}` : null,
     step.seconds !== undefined ? `LLM took ${step.seconds < 1 ? "under 1" : num(step.seconds, 0)} s` : null,
     step.tokens ? `${num(step.tokens / 1000, 1)}k tokens` : null].filter(Boolean).join(" · ");
@@ -603,6 +632,11 @@
     <div>
       {step.status === "error" && step.error && <div className="mb-8"><ErrorDetail error={step.error} /></div>}
       {step.status === "reading" && <Text size="sm" tone="muted" className="mb-8">Waiting for the LLM…</Text>}
+      {(step.files ?? []).length > 0 && (
+        <Text size="sm" tone="muted" className="mb-8">
+          Also read the launch commands in its changed files: {(step.files ?? []).map((f) => f.split("/").pop()).join(", ")}.
+        </Text>
+      )}
       {cands.length > 0 && <CandidateList cands={cands} {...rest} />}
       {(step.issues ?? []).map((k) => (
         <div key={k.error_text} className="mb-8">
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Jobs/JobDetailPage.tsx src/pages/Jobs/JobDetailPage.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Jobs/JobDetailPage.tsx	2026-12-09 08:35:56.316993011 +0000
+++ src/pages/Jobs/JobDetailPage.tsx	2026-12-09 08:49:13.712288100 +0000
@@ -18,9 +18,11 @@
 import { LiveLine } from "../../components/common/ServerLog";
 import BestSoFarChart, { bestSoFarPoints, retestOf, shortLabel } from "../../components/common/BestSoFarChart";
 import {
-  CATEGORICAL, ChartLegend, ChartTitle, NoData, TipBox, useAxis, useFirstAnimation,
+  CATEGORICAL, ChartLegend, ChartTitle, NoData, TipBox, yScale, useAxis, useFirstAnimation, usersAxis,
 } from "../../components/common/chartKit";
-import { accPct, dateTime, goalText, GROUP_LABEL, ms, num, phaseLabel, ppCheck } from "../../utils/format";
+import AgentSource, { reasonWithoutUrl } from "../../components/common/AgentSource";
+import { useMe } from "../../hooks/useAuth";
+import { copyText, accPct, dateTime, goalText, GROUP_LABEL, ms, num, phaseLabel, ppCheck, workloadText } from "../../utils/format";
 import { cardOf, useAgentRuns } from "../../components/agent/modelCard";
 import AccuracySampling from "./AccuracySampling";
 import { verifiedJobOf } from "../../components/common/JobStepper";
@@ -30,6 +32,8 @@
 
 export default function JobDetailPage() {
   const id = Number(useParams().id);
+  const { data: me } = useMe();
+  const canRun = me?.role === "admin" || me?.role === "submitter";     // the server refuses others
   const [tab, setTab] = useState<string>("overview");
   const [selected, setSelected] = useState<number[]>([]);
   const qc = useQueryClient();
@@ -43,7 +47,8 @@
   });
 
   if (isLoading) return <Loading />;
-  if (error || !job) return <Alert tone="error">{(error as Error)?.message ?? "Job not found"}</Alert>;
+  // a 422 here means the address has no valid number (e.g. /jobs/abc): for the reader that is "not found"
+  if (error || !job) return <Alert tone="error">{error && !(error instanceof ApiError && error.status === 422) ? (error as Error).message : "Job not found"}</Alert>;
   const benchTrials = job.trials.filter((t) => t.tps_per_gpu !== null);
   const sel = selected.length ? selected : defaultSelection(job);
   const active = ["queued", "preparing", "running"].includes(job.status);
@@ -56,15 +61,23 @@
           <div className="job-head">
             <div className="grow">
               <h2 className="title-lg">#{job.id} · {job.model_name}</h2>
-              <p className="text-sm muted mt-4" style={{ wordBreak: "break-all" }}>
-                <span className="mono">{job.model_path}</span> · base GSM8K {job.base_accuracy}% · goal {goalText(job.goal)} · {job.server_name} · image {job.image ?? "default"}
-              </p>
+              {/* labelled facts instead of one long run-on line */}
+              <div className="job-facts">
+                {([["Goal", goalText(job.goal)], ["Workload", workloadText(job.workload)], ["Base GSM8K", `${job.base_accuracy}%`],
+                   ["Server", job.server_name ?? ""], ["Image", job.image ?? "default"], ["Model folder", job.model_path]] as const)
+                  .filter(([, v]) => v).map(([k, v]) => (
+                  <div key={k} className="minw0">
+                    <div className="text-xs muted">{k}</div>
+                    <div className={k === "Model folder" || k === "Image" ? "text-sm mono" : "text-sm"} style={{ overflowWrap: "anywhere" }}>{v}</div>
+                  </div>
+                ))}
+              </div>
               <ProfileTag job={job} />
             </div>
             <Row gap={8} wrap>
               <StatusChip status={job.status} />
               {job.verdict && <VerdictChip verdict={job.verdict} />}
-              {active && (
+              {active && canRun && (
                 <Button size="sm" variant="outline" className="c-error" onClick={() => cancel.mutate()} disabled={cancel.isPending || job.cancel_requested}>
                   {job.cancel_requested ? "Cancelling…" : "Cancel job"}
                 </Button>
@@ -82,10 +95,16 @@
             ) : null;
           })()}
           <StaleJobWarning job={job} />
+          {active && job.cancel_requested && (
+            <Alert tone="info" className="mt-8">
+              Cancel requested. The worker stops this job: the running trial is closed, the job's containers on the
+              server are removed, and the status changes to Cancelled. Trials that already finished stay on this page.
+            </Alert>
+          )}
           <VerifyNotice job={job} />
           {job.stop_reason && !job.stop_reason.startsWith("Verify only") && (
             <Alert tone={job.status === "alerted" || job.status === "failed" ? "error" : "info"} className="mt-8">
-              {job.failure_kind === "input" && <b>Input problem — fix the job and submit it again. </b>}
+              {job.failure_kind === "input" && <b>Input problem: fix the job and submit it again. </b>}
               {job.stop_reason}
             </Alert>
           )}
@@ -100,7 +119,7 @@
         const base = s.length ? s : sel;
         return base.includes(n) ? base.filter((x) => x !== n) : [...base, n];
       })} onCompare={() => setTab("compare")} />}
-      {tab === "compare" && <Compare jobId={job.id} trials={benchTrials} selected={sel} onPick={() => setTab("trials")} />}
+      {tab === "compare" && <Compare jobId={job.id} trials={benchTrials} selected={sel} users={job.goal?.concurrency || 64 /* as the backend: goal_concurrency */} onPick={() => setTab("trials")} />}
       {tab === "agent" && <AgentTab job={job} />}
       {tab === "log" && <Log job={job} />}
       {tab === "report" && <Report jobId={job.id} />}
@@ -127,7 +146,7 @@
       <Col xs={12} md={8}>
         <Card className="h100">
           <CardBody>
-            <ChartTitle title={`Best-so-far curve · ${label} @ ${job.goal?.concurrency ?? 64} users`}
+            <ChartTitle title={`Best-so-far curve · ${label} at ${job.goal?.concurrency ?? 64} users`}
               sub="Each dot is one speed trial; the orange line is the record. Hover a dot for what it tried." />
             {!hasCurve ? <NoData height={280} text={verifiedJobOf(job.trials) !== null
                 ? "Verify only — no speed search: this job re-measured an earlier job's best config (its speed is under Current best)."
@@ -240,12 +259,13 @@
                   </td>
                   <td><Link to={`/trials/${t.id}`} className="num">{t.number}</Link></td>
                   <td className="nowrap">{phaseLabel(t.phase)}{isBest && <Badge size="sm" tone="primary" label="best" className="ml-8" />}</td>
-                  <td style={{ minWidth: 260 }}>{t.planner_reason}</td>
+                  <td style={{ minWidth: 260 }}>{reasonWithoutUrl(t.planner_reason, t.agent_source)}
+                    <AgentSource s={t.agent_source} maxWidth="none" /></td>
                   <td><SourceChip source={t.source} /></td>
                   <td className="right nowrap num">{ppCheck(t.accuracy_delta_pp, t.accuracy_mode)}</td>
                   <td className="right num fw-600">{num(t.tps_per_gpu)}</td>
                   <td className="right nowrap num">{ms(t.ttft_p95_ms)}</td>
-                  <td className="right nowrap num">{t.tpot_p95_ms !== null ? `${t.tpot_p95_ms} ms` : "—"}</td>
+                  <td className="right nowrap num">{ms(t.tpot_p95_ms)}</td>
                   <td><StatusChip status={t.status} /></td>
                 </tr>
               );
@@ -257,12 +277,13 @@
   );
 }
 
-function Compare({ jobId, trials, selected, onPick }: { jobId: number; trials: Trial[]; selected: number[]; onPick: () => void }) {
+function Compare({ jobId, trials, selected, users, onPick }: { jobId: number; trials: Trial[]; selected: number[]; users: number | null; onPick: () => void }) {
   const { data } = useQuery({ queryKey: ["curves", jobId], queryFn: () => get<Curves>(`/jobs/${jobId}/curves`) });
   const chosen = (data?.trials ?? []).filter((c) => selected.includes(c.number));
   const concs = [1, 16, 64, 256];
-  const rows = (key: "tps_per_gpu" | "ttft_p95_ms") => concs.map((c) => ({
-    c: `c${c}`, ...Object.fromEntries(chosen.map((t) => [`#${t.number}`, t.points.find((p) => p.concurrency === c)?.[key] ?? null])),
+  type CurveKey = "tps_per_gpu" | "ttft_p95_ms" | "tpot_p95_ms";
+  const rows = (key: CurveKey) => concs.map((c) => ({
+    users: c, ...Object.fromEntries(chosen.map((t) => [`#${t.number}`, t.points.find((p) => p.concurrency === c)?.[key] ?? null])),
   }));
   const cfgs = trials.filter((t) => selected.includes(t.number));
   const keys = [...new Set(cfgs.flatMap((t) => Object.keys(t.config)))].sort();
@@ -276,27 +297,38 @@
     const of = retestOf(t);
     return of !== null ? `re-test of #${of}` : shortLabel(t);
   };
+  const at = users ? <span className="muted" style={{ fontWeight: 400 }}> at {users} users</span> : null;   // the job's goal user count
+  // TPOT only when a chosen trial measured it (older runs did not)
+  const curveCharts: (readonly [CurveKey, string, string])[] = [
+    ["tps_per_gpu", "Throughput (tok/s per GPU)", "higher is better"],
+    ["ttft_p95_ms", "Time to first token (TTFT, p95)", "ms, lower is better"],
+    ...(chosen.some((t) => t.points.some((p) => p.tpot_p95_ms !== null))
+      ? [["tpot_p95_ms", "Time per output token (TPOT, p95)", "ms, lower is better"] as const] : []),
+  ];
 
   return (
     <div>
       <Alert tone="info" className="mb-16">
-        Comparing {chosen.length} trial(s). Tick trials in the <LinkButton onClick={onPick}>Trials</LinkButton> tab to change the selection.
+        Comparing {chosen.length} trial{chosen.length === 1 ? "" : "s"}. Tick trials in the <LinkButton onClick={onPick}>Trials</LinkButton> tab to change the selection.
         {cfgs.some((t) => retestOf(t) !== null) && " A re-test is the same config launched a second time, so its settings match the original."}
       </Alert>
       <Grid>
-        {([["tps_per_gpu", "Throughput", "tok/s per GPU — higher is better"], ["ttft_p95_ms", "Time to first token (p95)", "ms — lower is better"]] as const).map(([k, title, sub]) => (
-          <Col xs={12} md={6} key={k}>
+        {curveCharts.map(([k, title, sub]) => (
+          <Col xs={12} md={(12 / curveCharts.length) as 4 | 6} key={k}>
             <Card className="h100"><CardBody>
               <ChartTitle title={title} sub={`${sub}, by number of users`} />
               <ChartLegend items={chosen.map((t, i) => ({ label: `#${t.number} ${what(t.number)}`, color: CATEGORICAL[i % CATEGORICAL.length] }))} />
               <ResponsiveContainer width="100%" height={240}>
                 <LineChart data={rows(k)} margin={{ top: 8, right: 16, bottom: 0, left: 0 }}>
                   <CartesianGrid {...ax.grid} />
-                  <XAxis dataKey="c" tick={ax.tick} axisLine={false} tickLine={false} />
-                  <YAxis tick={ax.tick} axisLine={false} tickLine={false} width={56} tickFormatter={(v: number) => num(v)} />
+                  <XAxis {...usersAxis(ax.tick)} />
+                  <YAxis tick={ax.tick} axisLine={false} tickLine={false} width={56}
+                         {...yScale(Math.max(0, ...rows(k).flatMap(({ users: _u, ...v }) => Object.values(v).map(Number)
+                           .filter(Number.isFinite))))} />
                   <Tooltip cursor={{ stroke: ax.c.grid }} content={({ active, payload, label }) => (active && payload?.length ? (
-                    <TipBox title={`${String(label).slice(1)} users at once`} lines={payload.map((p) =>
-                      `${p.dataKey} ${what(Number(String(p.dataKey).slice(1)))}: ${num(p.value as number)}${k === "ttft_p95_ms" ? " ms" : " tok/s per GPU"}`)} />
+                    <TipBox title={`${label} users at once`} lines={payload.map((p) =>
+                      `${p.dataKey} ${what(Number(String(p.dataKey).slice(1)))}: ${p.value === null || p.value === undefined ? "no data"
+                        : k === "tps_per_gpu" ? `${num(p.value as number)} tok/s per GPU` : ms(p.value as number)}`)} />
                   ) : null)} />
                   {chosen.map((t, i) => <Line isAnimationActive={animate} animationDuration={700} key={t.trial_id} type="monotone"
                     dataKey={`#${t.number}`} stroke={CATEGORICAL[i % CATEGORICAL.length]} strokeWidth={2} connectNulls
@@ -314,10 +346,13 @@
               <tbody>
                 <tr><td className="fw-600">What it was</td>{cfgs.map((t) => <td key={t.id}>{what(t.number)}</td>)}</tr>
                 {differs.map((k) => (
-                  <tr key={k}><td className="mono">{k}</td>{cfgs.map((t) => <td key={t.id}>{t.config[k] === undefined ? "—" : String(t.config[k])}</td>)}</tr>
+                  <tr key={k}><td className="mono">{k}</td>{cfgs.map((t) => <td key={t.id} className="mono">{t.config[k] === undefined
+                    ? <span className="muted" title="Not set in this trial, so the engine default applies">default</span> : String(t.config[k])}</td>)}</tr>
                 ))}
-                <tr><td className="fw-600">tok/s/GPU</td>{cfgs.map((t) => <td key={t.id} className="fw-700 num">{num(t.tps_per_gpu)}</td>)}</tr>
-                <tr><td>GSM8K</td>{cfgs.map((t) => <td key={t.id} className="num">{ppCheck(t.accuracy_delta_pp, t.accuracy_mode)}</td>)}</tr>
+                <tr><td className="fw-600">tok/s/GPU{at}</td>{cfgs.map((t) => <td key={t.id} className="fw-700 num">{num(t.tps_per_gpu)}</td>)}</tr>
+                <tr><td>TTFT p95{at}</td>{cfgs.map((t) => <td key={t.id} className="num">{ms(t.ttft_p95_ms)}</td>)}</tr>
+                {cfgs.some((t) => t.tpot_p95_ms !== null) && <tr><td>TPOT p95{at}</td>{cfgs.map((t) => <td key={t.id} className="num">{ms(t.tpot_p95_ms)}</td>)}</tr>}
+                <tr><td>GSM8K</td>{cfgs.map((t) => <td key={t.id} className="num">{t.accuracy_delta_pp === null ? <span className="muted">not checked</span> : ppCheck(t.accuracy_delta_pp, t.accuracy_mode)}</td>)}</tr>
               </tbody>
             </Table>
           </CardBody></Card>
@@ -329,7 +364,7 @@
 
 function Log({ job }: { job: JobDetail }) {
   const lines = job.trials.map((t) =>
-    `${t.started_at ? dateTime(t.started_at) : "—"}  trial ${String(t.number).padStart(2)}  [${t.phase}${t.search_group ? `/${t.search_group}` : ""}]  ${t.status.toUpperCase().padEnd(7)}  ${t.planner_reason ?? ""}${t.tps_per_gpu ? `  → ${num(t.tps_per_gpu)} tok/s/GPU` : ""}${t.accuracy_delta_pp !== null ? `  ${t.phase === "stability" ? "final full GSM8K" : "GSM8K"} ${ppCheck(t.accuracy_delta_pp, t.accuracy_mode)}` : ""}${t.status === "fail" && t.failure_reason ? `\n${" ".repeat(20)}why: ${t.failure_reason}` : ""}`);
+    `${t.started_at ? dateTime(t.started_at) : "not started"}  trial ${String(t.number).padStart(2)}  [${t.phase}${t.search_group ? `/${t.search_group}` : ""}]  ${t.status.toUpperCase().padEnd(7)}  ${t.planner_reason ?? ""}${t.tps_per_gpu ? `  → ${num(t.tps_per_gpu)} tok/s/GPU` : ""}${t.accuracy_delta_pp !== null ? `  ${t.phase === "stability" ? "final full GSM8K" : "GSM8K"} ${ppCheck(t.accuracy_delta_pp, t.accuracy_mode)}` : ""}${t.status === "fail" && t.failure_reason ? `\n${" ".repeat(20)}why: ${t.failure_reason}` : ""}`);
   return (
     <Card><CardBody>
       <CardHeader title="Planner log" />
@@ -347,6 +382,22 @@
   accuracy: "4. Accuracy", tooling: "5. Tooling", stability: "6. Stability record", verdict: "7. Verdict",
 };
 
+/** Report cards go two to a row; the serving recipe is full width, and so is any card that would sit alone at half width
+ *  (just before the full-width one, or last). */
+function sectionLayout(items: [string, string][]): [string, string, 6 | 12][] {
+  const full = (k: string) => k === "serving_recipe";
+  const out: [string, string, 6 | 12][] = [];
+  let open = false;                      // a half-width card is waiting for a partner on its row
+  items.forEach(([k, title], i) => {
+    if (full(k)) { out.push([k, title, 12]); open = false; return; }
+    const next = items[i + 1];
+    const alone = !open && (!next || full(next[0]));
+    out.push([k, title, alone ? 12 : 6]);
+    open = alone ? false : !open;
+  });
+  return out;
+}
+
 /** pairs: show table rows as label / value lines (narrow cards, e.g. the accuracy section) instead of a wide table */
 function SectionBody({ value, pairs = false }: { value: unknown; pairs?: boolean }) {
   if (Array.isArray(value)) {
@@ -486,8 +537,8 @@
       </Row>
       {data.verdict_reasons?.length ? <VerdictReasons reasons={data.verdict_reasons} verdict={data.verdict} /> : null}
       <Grid>
-        {Object.entries(SECTION_TITLES).filter(([k]) => k in data.sections).map(([k, title]) => (
-          <Col xs={12} md={k === "serving_recipe" ? 12 : 6} key={k}>
+        {sectionLayout(Object.entries(SECTION_TITLES).filter(([k]) => k in data.sections)).map(([k, title, md]) => (
+          <Col xs={12} md={md} key={k}>
             <Card className="h100"><CardBody>
               <CardHeader title={title} />
               <SectionBody value={data.sections[k]} pairs={k === "accuracy"} />
@@ -516,7 +567,7 @@
   const [copied, setCopied] = useState(false);
   return (
     <Button size="sm" variant="outline" startIcon={copied ? <CheckIcon size={14} /> : <CopyIcon size={14} />} onClick={() => {
-      navigator.clipboard?.writeText(text).then(() => { setCopied(true); setTimeout(() => setCopied(false), 1500); });
+      void copyText(text).then((ok) => { if (ok) { setCopied(true); setTimeout(() => setCopied(false), 1500); } });
     }}>{copied ? "Copied" : "Copy"}</Button>
   );
 }
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Jobs/JobsPage.tsx src/pages/Jobs/JobsPage.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Jobs/JobsPage.tsx	2026-12-09 08:35:56.243993013 +0000
+++ src/pages/Jobs/JobsPage.tsx	2026-12-09 08:44:03.526235300 +0000
@@ -10,7 +10,28 @@
 import type { Job } from "../../api/jobs";
 import { StatusChip, VerdictChip } from "../../components/common/Chips";
 import { isStale } from "../../components/common/StaleJobWarning";
-import { dateTime, duration, goalText, num } from "../../utils/format";
+import { dateTime, duration, goalText, msNum, num } from "../../utils/format";
+
+/** "#80" = job 80 only; other text matches the job id, model name, model folder, server or status, case-insensitive. */
+const matches = (j: Job, q: string) => {
+  const t = q.trim().toLowerCase();
+  if (!t) return true;
+  if (/^#\d+$/.test(t)) return String(j.id) === t.slice(1);
+  return [String(j.id), j.model_name, j.model_path, j.server_name ?? "", j.status].some((v) => (v ?? "").toLowerCase().includes(t));
+};
+
+/** The best trial in the job's own goal metric: [value, unit, tok/s line when the goal is a latency]. */
+function bestInGoal(j: Job): [string, string, string | null] {
+  const b = j.best;
+  const metric = j.goal?.metric ?? "tps_per_gpu";
+  if (!b) return ["—", metric === "ttft" ? "best TTFT p95" : metric === "tpot" ? "best TPOT p95" : "best tok/s/GPU", null];
+  if (metric === "ttft" || metric === "tpot") {
+    const v = metric === "ttft" ? b.ttft_p95_ms : b.tpot_p95_ms;
+    return [v === null || v === undefined ? "—" : msNum(v), `ms ${metric === "ttft" ? "TTFT" : "TPOT"} p95`,
+      b.tps_per_gpu !== null ? `${num(b.tps_per_gpu)} tok/s/GPU` : null];
+  }
+  return [num(b.tps_per_gpu), "best tok/s/GPU", null];
+}
 
 // Same groups as the server's ?status= filter (backend: jobs.py list_jobs).
 const GROUPS: Record<string, string[] | null> = {
@@ -42,10 +63,8 @@
   const count = (k: string) => (all ? all.filter((j) => !GROUPS[k] || GROUPS[k]!.includes(j.status)).length : null);
 
   const shown = useMemo(() => {
-    const t = q.trim().toLowerCase();
-    if (!data || !t) return data;
-    return data.filter((j) => [String(j.id), j.model_name, j.model_path, j.server_name ?? "", j.status]
-      .some((v) => (v ?? "").toLowerCase().includes(t)));
+    if (!data || !q.trim()) return data;
+    return data.filter((j) => matches(j, q));
   }, [data, q]);
 
   return (
@@ -64,7 +83,7 @@
         <div className="jl-bar">
           <label className="jl-search">
             <SearchIcon size={16} />
-            <input className="input input-sm" placeholder="Search model, path, server or #id" value={q}
+            <input className="input input-sm" placeholder="Search #id, model, folder, server" value={q}
               onChange={(e) => setQ(e.target.value)} aria-label="Search jobs" />
           </label>
           {shown && <span className="jl-count"><b>{shown.length}</b> {shown.length === 1 ? "job" : "jobs"}</span>}
@@ -81,6 +100,8 @@
             {shown.map((j, i) => {
               const [cls, icon] = LOOK[j.status] ?? ["off", <HistoryIcon size={18} />];
               const open = () => navigate(`/jobs/${j.id}`);
+              const [bestV, bestL, bestSub] = bestInGoal(j);
+              const running = j.status === "running" || j.status === "preparing";
               return (
                 <li key={j.id} className={cx("jl-row", cls)} style={{ animationDelay: `${Math.min(i, 12) * 0.03}s` }}
                   role="link" tabIndex={0} onClick={open} onKeyDown={(e) => { if (e.key === "Enter") open(); }}>
@@ -91,22 +112,23 @@
                       <span className="jl-id">#{j.id}</span>
                       {isStale(j) && <Badge tone="warning" variant="outline" size="sm" label="no sign of life" />}
                       {j.failure_kind === "input" && <Badge tone="error" variant="outline" size="sm" label="input problem"
-                        title="What was submitted is wrong (e.g. the model folder) — fix the job and submit it again" />}
+                        title="What was submitted is wrong (e.g. the model folder). Fix the job and submit it again" />}
                     </div>
                     <div className="jl-path" title={j.model_path}>{j.model_path}</div>
                     <div className="jl-meta">
                       <span><GaugeIcon size={14} />Goal <b>{goalText(j.goal)}</b></span>
                       <span><ServerIcon size={14} />{j.server_name ?? "—"}</span>
                       <span><ClockIcon size={14} />{dateTime(j.created_at)}</span>
-                      {j.started_at && <span><HistoryIcon size={14} />{duration(j.started_at, j.finished_at)}</span>}
-                      {j.phase && <span className="jl-phase" title={j.stop_reason ? `${j.phase} — ${j.stop_reason}` : j.phase}>{j.phase}</span>}
+                      {j.started_at && <span title={j.finished_at ? "ran for" : "running for"}><HistoryIcon size={14} />{j.finished_at ? "ran for" : "running for"} {duration(j.started_at, j.finished_at)}</span>}
+                      {j.phase && <span className="jl-phase" title={j.stop_reason ? `${j.phase}: ${j.stop_reason}` : j.phase}>{j.phase}</span>}
                     </div>
                   </div>
                   <div className="jl-side">
                     <div className={cx("jl-best", j.best && j.verdict !== "hold" && "has", j.verdict === "hold" && "is-hold")}
-                      title={j.verdict === "hold" ? "The job ended on Hold: its fastest config did not pass the checks" : undefined}>
-                      <b>{j.verdict === "hold" ? "none passed" : j.best ? num(j.best.tps_per_gpu) : "—"}</b>
-                      <small>best tok/s/GPU</small>
+                      title={j.verdict === "hold" ? "The job ended on Hold: its best config did not pass the checks"
+                        : j.best ? `Trial #${j.best.trial_number}${running ? ", best so far" : ""}${bestSub ? ` · ${bestSub}` : ""}` : undefined}>
+                      <b>{j.verdict === "hold" ? "none passed" : bestV}</b>
+                      <small>{bestL}</small>
                     </div>
                     <div className="jl-chips">
                       <StatusChip status={j.status} />
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Jobs/SubmitJobPage.tsx src/pages/Jobs/SubmitJobPage.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Jobs/SubmitJobPage.tsx	2026-12-09 08:35:56.331993010 +0000
+++ src/pages/Jobs/SubmitJobPage.tsx	2026-12-09 08:52:07.057601200 +0000
@@ -1,9 +1,9 @@
-import { useState, type ReactNode } from "react";
+import { useEffect, useRef, useState, type ReactNode } from "react";
 import { useNavigate, useSearchParams } from "react-router-dom";
 import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
 import { Alert, Button, Card, CardBody, CardHeader, Col, Grid, Row, Select, Tabs, TextArea, TextField } from "../../ui";
 import {
-  ArticleIcon, CheckCircleIcon, ClockIcon, EditIcon, FlagIcon, GaugeIcon, InsightsIcon, RocketIcon, SearchIcon, UploadIcon,
+  ArticleIcon, CheckCircleIcon, CheckIcon, ClockIcon, CopyIcon, DocumentIcon, EditIcon, FlagIcon, GaugeIcon, InsightsIcon, RocketIcon, SearchIcon, UploadIcon,
   VerifiedIcon,
 } from "../../ui/icons";
 import BatchUpload from "./BatchUpload";
@@ -11,12 +11,15 @@
 import { get, post } from "../../api/client";
 import type { Job } from "../../api/jobs";
 import type { Server, SettingsSection } from "../../api/types";
-import { serverLabel } from "../../utils/format";
+import { copyText, serverLabel } from "../../utils/format";
+import { gpuTypes } from "../../components/common/GpuTiles";
+import { useMe } from "../../hooks/useAuth";
 
 interface Form {
   model_name: string; model_path: string; base_accuracy: string; docker_command: string; image: string;
   thinking: string; max_tokens: string; temperature: string; presence_penalty: string; top_k: string;
   metric: string; concurrency: string; ttft_p95_ms: string; tpot_p95_ms: string; workload: string;
+  isl: string; osl: string;
   fp8: string; bf16: string; nvfp4: string; draft: string; hf_model_id: string; pin: string; exclude: string;
   history_mode: string; priority: string;
 }
@@ -25,6 +28,7 @@
   model_name: "", model_path: "", base_accuracy: "", docker_command: "", image: "",
   thinking: "recipe", max_tokens: "", temperature: "", presence_penalty: "", top_k: "",
   metric: "tps_per_gpu", concurrency: "64", ttft_p95_ms: "", tpot_p95_ms: "", workload: "random-8k-1k",
+  isl: "", osl: "",
   fp8: "", bf16: "", nvfp4: "", draft: "", hf_model_id: "", pin: "", exclude: "", history_mode: "", priority: "0",
 };
 
@@ -45,6 +49,12 @@
   for (const k of ["max_tokens", "temperature", "concurrency", "ttft_p95_ms", "tpot_p95_ms"] as const) {
     if (f[k].trim() && (Number.isNaN(Number(f[k])) || Number(f[k]) < 0)) e[k] = "Enter a positive number";
   }
+  if (f.workload === "custom") {
+    for (const [k, max] of [["isl", 262144], ["osl", 65536]] as const) {
+      const n = Number(f[k]);
+      if (!f[k].trim() || !Number.isInteger(n) || n < 1 || n > max) e[k] = `A whole number from 1 to ${max.toLocaleString()}`;
+    }
+  }
   // same limits as the server checks
   const pres = Number(f.presence_penalty);
   if (f.presence_penalty.trim() && (Number.isNaN(pres) || pres < -2 || pres > 2)) e.presence_penalty = "Between -2 and 2";
@@ -56,6 +66,43 @@
 const opt = (v: string) => (v.trim() ? v.trim() : null);
 const optNum = (v: string) => (v.trim() ? Number(v) : null);
 
+/** The job as one entry of a jobs YAML file (Upload YAML tab), leaving out what is empty or default. */
+export function specYaml(f: Form): string {
+  const val = (v: string | number) => {
+    if (typeof v === "number") return String(v);
+    const plain = /^[A-Za-z0-9_./-]+$/.test(v) && !/^(on|off|yes|no|true|false|null|~|-?\d[\d.]*)$/i.test(v);
+    return plain ? v : JSON.stringify(v);
+  };
+  const lines: string[] = [];
+  const add = (indent: number, k: string, v: string | number | null | undefined) => {
+    if (v === null || v === undefined || v === "") return;
+    lines.push(`${"  ".repeat(indent)}${k}: ${val(v)}`);
+  };
+  const group = (name: string, entries: [string, string | number | null][]) => {
+    const kept = entries.filter(([, v]) => v !== null && v !== "");
+    if (!kept.length) return;
+    lines.push(`    ${name}:`);
+    kept.forEach(([k, v]) => add(3, k, v));
+  };
+  lines.push("jobs:");
+  lines.push(`  - model_name: ${val(f.model_name.trim() || "<model name>")}`);
+  add(2, "model_path", f.model_path.trim() || "<model folder>");
+  add(2, "base_accuracy", f.base_accuracy.trim() ? Number(f.base_accuracy) : "<GSM8K %>");
+  add(2, "image", opt(f.image));
+  add(2, "docker_command", opt(f.docker_command));
+  add(2, "hf_model_id", opt(f.hf_model_id));
+  add(2, "workload", f.workload === "custom" ? `custom-${f.isl || "<in>"}-${f.osl || "<out>"}` : f.workload);
+  group("goal", [["metric", f.metric], ["concurrency", Number(f.concurrency || 64)],
+                 ["ttft_p95_ms", optNum(f.ttft_p95_ms)], ["tpot_p95_ms", optNum(f.tpot_p95_ms)]]);
+  group("eval", [["thinking", f.thinking === "recipe" ? null : f.thinking], ["max_tokens", optNum(f.max_tokens)],
+                 ["temperature", optNum(f.temperature)], ["presence_penalty", optNum(f.presence_penalty)], ["top_k", optNum(f.top_k)]]);
+  group("extra_paths", [["fp8", opt(f.fp8)], ["bf16", opt(f.bf16)], ["nvfp4", opt(f.nvfp4)], ["draft", opt(f.draft)]]);
+  group("pins", [["pin", opt(f.pin)], ["exclude", opt(f.exclude)]]);
+  add(2, "history_mode", opt(f.history_mode));
+  add(2, "priority", Number(f.priority || 0) || null);
+  return lines.join("\n");
+}
+
 type NextStep = { n: number; icon: ReactNode; title: string; desc: string; info: string; final?: boolean };
 
 /** "What happens next" on Submit job: the job's steps in three stages, each with its info tooltip. */
@@ -83,7 +130,9 @@
 }
 
 export default function SubmitJobPage() {
+  const { data: me } = useMe();
   const [f, setF] = useState<Form>(EMPTY);
+  const [copied, setCopied] = useState(false);
   const [errors, setErrors] = useState<Errors>({});
   const navigate = useNavigate();
   const [params, setParams] = useSearchParams();
@@ -92,10 +141,28 @@
   const { data: servers } = useQuery({ queryKey: ["servers"], queryFn: () => get<Server[]>("/settings/servers") });
   const { data: perf } = useQuery({ queryKey: ["settings", "performance"], queryFn: () => get<SettingsSection>("/settings/performance") });
   const stabilityMin = Number(perf?.stability_minutes ?? 30);
+  // Goal fields start from Settings → Performance defaults, once they load, unless the user already changed them
+  const touched = useRef(new Set<keyof Form>());
+  useEffect(() => {
+    if (!perf) return;
+    const d: Partial<Form> = {};
+    if (["tps_per_gpu", "ttft", "tpot"].includes(String(perf.default_goal))) d.metric = String(perf.default_goal);
+    const c = Number(perf.default_concurrency);
+    if (Number.isInteger(c) && c >= 1 && c <= 4096) d.concurrency = String(c);
+    if (["random-8k-1k", "chat-1k-1k", "reasoning-1k-8k"].includes(String(perf.default_workload))) d.workload = String(perf.default_workload);
+    setF((s) => ({ ...s, ...Object.fromEntries(Object.entries(d).filter(([k]) => !touched.current.has(k as keyof Form))) }));
+  }, [perf]);
+  // the user counts every job measures (Settings → Performance → Benchmark concurrencies), plus the chosen target
+  // (the worker measures a target that is not in the list as well)
+  const measured = (Array.isArray(perf?.concurrencies) ? (perf!.concurrencies as unknown[]) : [1, 16, 64, 256])
+    .map(Number).filter((c) => Number.isInteger(c) && c >= 1).map(String);
+  const concurrencies = Array.from(new Set([...measured, f.concurrency])).sort((a, b) => Number(a) - Number(b));
   const target = servers?.find((s) => s.enabled && s.role === "test");
+  const gpus = target?.last_check?.gpus?.length ? gpuTypes(target.last_check.gpus, target.last_check.gpu_memory_gb) : "";
   const images = (target?.last_check?.images ?? []).filter((i) => i.sglang).map((i) => i.tag);
 
   const set = (k: keyof Form) => (e: { target: { value: string } }) => {
+    touched.current.add(k);
     setF((s) => ({ ...s, [k]: e.target.value }));
     if (errors[k]) setErrors((x) => ({ ...x, [k]: undefined }));
   };
@@ -118,7 +185,7 @@
       },
       goal: { metric: f.metric, concurrency: Number(f.concurrency || 64), ttft_p95_ms: optNum(f.ttft_p95_ms),
         tpot_p95_ms: optNum(f.tpot_p95_ms) },
-      workload: f.workload,
+      workload: f.workload === "custom" ? `custom-${Number(f.isl)}-${Number(f.osl)}` : f.workload,
       extra_paths: { fp8: opt(f.fp8), bf16: opt(f.bf16), nvfp4: opt(f.nvfp4), draft: opt(f.draft) },
       hf_model_id: opt(f.hf_model_id), pins: { pin: opt(f.pin), exclude: opt(f.exclude) },
       history_mode: f.history_mode || null, priority: Number(f.priority || 0),
@@ -132,6 +199,10 @@
     if (Object.keys(e).length === 0) submit.mutate();
   };
 
+  if (me && me.role !== "admin" && me.role !== "submitter")
+    return <Alert tone="info">Your account is view-only, so it cannot submit jobs. Ask an admin for submit access.</Alert>;
+
+  const yaml = specYaml(f);
   const section = (n: number, t: string, note?: string) => (
     <div className="row" style={{ gap: 10, margin: "28px 0 14px", alignItems: "baseline" }}>
       <span className="overline" style={{ color: "var(--primary)" }}>{String(n).padStart(2, "0")}</span>
@@ -185,19 +256,24 @@
             <Grid gap={G}>
               <Col xs={12} sm={4}>
                 {select("metric", "Optimize for", [
-                  { value: "tps_per_gpu", label: "Throughput — tok/s per GPU" }, { value: "ttft", label: "Lowest TTFT" }, { value: "tpot", label: "Lowest TPOT" },
-                ])}
+                  { value: "tps_per_gpu", label: "Highest throughput (tok/s per GPU)" }, { value: "ttft", label: "Lowest TTFT p95" }, { value: "tpot", label: "Lowest TPOT p95" },
+                ], f.metric === "tps_per_gpu" ? "Highest throughput per GPU" : "Lowest latency at the target concurrency")}
               </Col>
               <Col xs={12} sm={4}>
-                {select("concurrency", "Target concurrency", ["1", "16", "64", "256"].map((c) => ({ value: c, label: `c${c}` })))}
+                {select("concurrency", "Target concurrency", concurrencies.map((c) => ({ value: c, label: `${c} users` })),
+                  `Users at the same time; all ${measured.length} counts are measured`)}
               </Col>
               <Col xs={12} sm={4}>
                 {select("workload", "Workload", [
                   { value: "random-8k-1k", label: "8k in / 1k out (cookbook)" }, { value: "chat-1k-1k", label: "Chat 1k / 1k" },
-                  { value: "reasoning-1k-8k", label: "Reasoning 1k / 8k" },
-                ])}
+                  { value: "reasoning-1k-8k", label: "Reasoning 1k / 8k" }, { value: "custom", label: "Custom (your traffic)" },
+                ], "Input → output tokens per request")}
               </Col>
-              <Col xs={12} sm={6}>{field("ttft_p95_ms", "Limit: TTFT p95 (ms, optional)")}</Col>
+              {f.workload === "custom" && (<>
+                <Col xs={12} sm={6}>{field("isl", "Input length (ISL, tokens) *", { placeholder: "2000", hint: "Typical prompt of your traffic", inputMode: "numeric" })}</Col>
+                <Col xs={12} sm={6}>{field("osl", "Output length (OSL, tokens) *", { placeholder: "300", hint: "Typical answer", inputMode: "numeric" })}</Col>
+              </>)}
+              <Col xs={12} sm={6}>{field("ttft_p95_ms", "Limit: TTFT p95 (ms, optional)", { placeholder: "none", hint: "Setups within your limits win; the report says how many users fit", inputMode: "numeric" })}</Col>
               <Col xs={12} sm={6}>{field("tpot_p95_ms", "Limit: TPOT p95 (ms, optional)")}</Col>
             </Grid>
 
@@ -206,7 +282,7 @@
               <Col xs={12} sm={4}>{field("fp8", "FP8 checkpoint path")}</Col>
               <Col xs={12} sm={4}>{field("bf16", "BF16 checkpoint path")}</Col>
               <Col xs={12} sm={4}>{field("nvfp4", "NVFP4 checkpoint path")}</Col>
-              <Col xs={12} sm={6}>{field("draft", "Draft model path (speculative decoding)")}</Col>
+              <Col xs={12} sm={6}>{field("draft", "Draft model path (speculative decoding)", { placeholder: "/data/models/my-model-eagle3", hint: "Mounted into the container and tried as the speculative draft" })}</Col>
               <Col xs={12} sm={6}>{field("hf_model_id", "Hugging Face model ID", { hint: "To download missing tokenizer files" })}</Col>
             </Grid>
 
@@ -238,9 +314,12 @@
         </Card>
       </Col>
       <Col xs={12} lg={4}>
-        <Card style={{ position: "sticky", top: 84 }}>
+        <div style={{ position: "sticky", top: 84 }}>
+        <Card>
           <CardBody>
-            <CardHeader icon={<RocketIcon size={18} />} title="What happens next" sub="Seven steps, fully automatic" />
+            <CardHeader icon={<RocketIcon size={18} />} title="What happens next"
+              sub={target ? `Runs on ${serverLabel(target)}` : "Seven steps, fully automatic"} />
+            {gpus && <p className="text-xs muted" style={{ marginTop: -6, marginBottom: 10 }}>{gpus} · GPUs {target?.allowed_gpus ?? "all"}</p>}
             <div className="nx">
               {nextStages(target ? serverLabel(target) : "the GPU server", stabilityMin).map((stage) => (
                 <div className="nx-stage" key={stage.label}>
@@ -267,9 +346,24 @@
               <InsightsIcon size={15} />
               <span>Follow each step live on the job page.</span>
             </div>
-            {!target && servers && <Alert tone="warning" className="mt-16">No GPU server with role “test” — add one in Settings.</Alert>}
+            {!target && servers && <Alert tone="warning" className="mt-16">No GPU server with role “test”. Add one in Settings.</Alert>}
           </CardBody>
         </Card>
+        {mode === "form" && (
+          <Card className="mt-16">
+            <CardBody>
+              <CardHeader icon={<DocumentIcon size={18} />} title="Job spec" sub="Live YAML of this form"
+                right={<Button size="sm" variant="outline" startIcon={copied ? <CheckIcon size={14} /> : <CopyIcon size={14} />}
+                  onClick={() => void copyText(yaml).then((ok) => { if (ok) { setCopied(true); setTimeout(() => setCopied(false), 1500); } })}>
+                  {copied ? "Copied" : "Copy YAML"}</Button>} />
+              <pre className="codebox" style={{ margin: 0, maxHeight: 320 }}>{yaml}</pre>
+              <p className="text-xs muted mt-8">
+                The same format as Upload YAML: paste several of these under one <code className="mono">jobs:</code> list to submit a batch.
+              </p>
+            </CardBody>
+          </Card>
+        )}
+        </div>
       </Col>
     </Grid>
   );
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Login/LoginPage.tsx src/pages/Login/LoginPage.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Login/LoginPage.tsx	2026-12-09 08:35:55.982993019 +0000
+++ src/pages/Login/LoginPage.tsx	2026-12-09 08:37:46.143735200 +0000
@@ -1,5 +1,5 @@
 import { useState, type FormEvent } from "react";
-import { Navigate, useNavigate } from "react-router-dom";
+import { Navigate, useNavigate, useSearchParams } from "react-router-dom";
 import { Alert, Button, TextField } from "../../ui";
 import Logo, { APP_NAME } from "../../components/layout/Logo";
 import ThemeToggle from "../../components/layout/ThemeToggle";
@@ -9,18 +9,22 @@
   const { data: me } = useMe();
   const login = useLogin();
   const navigate = useNavigate();
+  // back to the page the user was on when the session ended; only a path inside this app
+  const [params] = useSearchParams();
+  const asked = params.get("next") ?? "";
+  const next = asked.startsWith("/") && !asked.startsWith("//") && !asked.startsWith("/login") ? asked : "/";
   const [username, setUsername] = useState("");
   const [password, setPassword] = useState("");
   const [touched, setTouched] = useState(false);
 
-  if (me) return <Navigate to="/" replace />;
+  if (me) return <Navigate to={next} replace />;
 
   const missing = touched && (!username.trim() || !password);
   const submit = (e: FormEvent) => {
     e.preventDefault();
     setTouched(true);
     if (!username.trim() || !password) return;
-    login.mutate({ username: username.trim(), password }, { onSuccess: () => navigate("/", { replace: true }) });
+    login.mutate({ username: username.trim(), password }, { onSuccess: () => navigate(next, { replace: true }) });
   };
 
   return (
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Metrics/MetricsPage.tsx src/pages/Metrics/MetricsPage.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Metrics/MetricsPage.tsx	2026-12-09 08:35:56.011993018 +0000
+++ src/pages/Metrics/MetricsPage.tsx	2026-12-09 08:45:01.777688200 +0000
@@ -4,9 +4,9 @@
 import { get } from "../../api/client";
 import type { MetricsTrends } from "../../api/jobs";
 import { VerdictChip } from "../../components/common/Chips";
-import { dateOnly } from "../../utils/format";
+import { dateOnly, timeZoneLabel } from "../../utils/format";
 import {
-  C, ChartLegend, ChartTitle, NoData, StatRow, StatTile, TipBox, useAxis, useFirstAnimation,
+  C, ChartLegend, ChartTitle, NoData, StatRow, StatTile, TipBox, niceScale, tickFormat, useAxis, useFirstAnimation,
 } from "../../components/common/chartKit";
 
 /** Weekly bars (agreed style): blue = target met, grey = missed, orange = this week; dashed labelled target line,
@@ -69,6 +69,8 @@
 /** Tokens per day (one bar per day): how much text the test server processed. */
 function DailyTokens({ days }: { days: { day: string; tokens: number | null }[] }) {
   const ax = useAxis();
+  const yTok = niceScale(Math.max(0, ...days.map((d) => d.tokens ?? 0)));
+  const tokFmt = tickFormat(yTok.ticks);
   const animate = useFirstAnimation();
   return (
     <Card className="h100"><CardBody>
@@ -79,7 +81,8 @@
             <CartesianGrid {...ax.grid} />
             <XAxis dataKey="day" tick={ax.tick} axisLine={false} tickLine={false} interval={0} angle={days.length > 10 ? -40 : 0}
                    textAnchor={days.length > 10 ? "end" : "middle"} height={days.length > 10 ? 40 : 24} />
-            <YAxis tick={ax.tick} axisLine={false} tickLine={false} width={52} tickFormatter={(v: number) => `${v}M`} />
+            <YAxis tick={ax.tick} axisLine={false} tickLine={false} width={52} domain={[0, yTok.top]} ticks={yTok.ticks} interval={0}
+                   tickFormatter={(v: number) => `${tokFmt(v)}M`} />
             <Tooltip cursor={{ fill: ax.c.grid, opacity: 0.4 }} content={({ active, payload }) => {
               const p = active && payload?.length ? (payload[0].payload as { day: string; tokens: number | null }) : null;
               return p ? <TipBox title={p.day} lines={[p.tokens === null ? "no jobs ran" : `${p.tokens.toFixed(1)} M tokens`]} /> : null;
@@ -104,7 +107,7 @@
           <div key={r.label ?? r.gpu} className="contents">
             <span className="text-xs muted nowrap" style={{ alignSelf: "center", paddingRight: 6 }}>{r.label ?? `GPU ${r.gpu}`}</span>
             {r.hours.map((v, h) => (
-              <UiTooltip key={h} block title={`${r.label ?? `GPU ${r.gpu}`}, ${String(h).padStart(2, "0")}:00 UTC — ${v === null ? "no data" : `${v}% busy`}`}>
+              <UiTooltip key={h} block title={`${r.label ?? `GPU ${r.gpu}`}, ${String(h).padStart(2, "0")}:00 ${timeZoneLabel()}: ${v === null ? "no data" : `${v}% busy`}`}>
                 <div className="heat" style={v === null ? { background: "var(--surface-3)" } : { background: C.blue, opacity: 0.1 + (v / 100) * 0.9 }} />
               </UiTooltip>
             ))}
@@ -149,7 +152,7 @@
       <Col xs={12} md={6}><WeeklyBars title="Job completion % per week" data={data.weekly} dataKey="job_completion_pct" target={t.job_completion_pct} unit="%" note="Jobs that produced a validation report ÷ jobs run. Not counted: cancelled jobs, and jobs stopped by an input mistake (no model folder, an image that does not exist)." /></Col>
       <Col xs={12} md={6}>
         <Card className="h100"><CardBody>
-          <ChartTitle title="GPU utilization by hour — this week" sub={`Average over this week's days (UTC hours), the GPUs jobs may use. Darker = busier; a GPU-hour counts as used above ${t.busy_threshold_pct}%.`} />
+          <ChartTitle title="GPU utilization by hour, this week" sub={`Average over this week's days, hours in ${timeZoneLabel()}, the GPUs jobs may use. Darker = busier; a GPU-hour counts as used above ${t.busy_threshold_pct}%.`} />
           <Heatmap rows={data.heatmap} />
         </CardBody></Card>
       </Col>
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Models/KnownIssuesTab.tsx src/pages/Models/KnownIssuesTab.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Models/KnownIssuesTab.tsx	1970-01-01 00:00:00.000000000 +0000
+++ src/pages/Models/KnownIssuesTab.tsx	2026-12-09 08:41:04.349066300 +0000
@@ -0,0 +1,124 @@
+// Models → Known issues: server errors with the change that fixes them. Two kinds:
+//  - learned: a start that failed and then started after a change (our own jobs); reused at once next time
+//  - from a page: an error and fix the recipe agent read on GitHub or a blog; used to explain failed trials
+import { useState } from "react";
+import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
+import { Alert, Badge, Button, Card, Dialog, Link, Loading, Table, Tooltip } from "../../ui";
+import { api, get } from "../../api/client";
+import { dateOnly, num } from "../../utils/format";
+import { useMe } from "../../hooks/useAuth";
+
+interface KnownIssue {
+  id: number; model_family: string | null; error_text: string | null; fix: string | null; source: string | null;
+  hits: number; learned: boolean; changes: Record<string, unknown> | null; gpu: string | null;
+  flags: string | null; usable: boolean; created_at: string | null;
+}
+
+/** {"--moe-a2a-backend": "none", "SGLANG_X": "1", "--flag": null} → "--moe-a2a-backend none SGLANG_X=1 no --flag" */
+function changesText(c: Record<string, unknown>): string {
+  return Object.entries(c).map(([k, v]) => (k.startsWith("--") ? (v === null ? `no ${k}` : v === true ? k : `${k} ${v}`)
+    : `${k}=${v}`)).join(" ");
+}
+
+function shortUrl(u: string): string {
+  const m = /github\.com\/([^/]+\/[^/]+)\/(issues|pull)\/(\d+)/.exec(u);
+  if (m) return `${m[1]} ${m[2] === "pull" ? "PR" : "issue"} ${m[3]}`;
+  return u.replace(/^https?:\/\//, "").slice(0, 50);
+}
+
+function Source({ k }: { k: KnownIssue }) {
+  const job = /^job #(\d+)/.exec(k.source ?? "")?.[1];
+  if (job) return <Link to={`/jobs/${job}`}>job #{job}</Link>;
+  if (/^https?:\/\//.test(k.source ?? "")) return <Link href={k.source!} style={{ wordBreak: "break-all" }}>{shortUrl(k.source!)} ↗</Link>;
+  return <>{k.source ?? "—"}</>;
+}
+
+export default function KnownIssuesTab() {
+  const qc = useQueryClient();
+  const { data: me } = useMe();
+  const { data, isLoading, error } = useQuery({ queryKey: ["known-issues"], queryFn: () => get<KnownIssue[]>("/known-issues") });
+  const [confirm, setConfirm] = useState<KnownIssue | null>(null);
+  const del = useMutation({
+    mutationFn: (id: number) => api(`/known-issues/${id}`, { method: "DELETE" }),
+    onSuccess: () => { setConfirm(null); qc.invalidateQueries({ queryKey: ["known-issues"] }); },
+  });
+  const admin = me?.role === "admin";
+  const rows = data ?? [];
+  const learned = rows.filter((k) => k.learned).length;
+
+  return (
+    <div>
+      <p className="text-sm muted md-intro">
+        Server errors with the change that fixes them. <b>Learned</b>: a job's server did not start, and started after a
+        change the recipe agent's LLM read from the error; the next job of that model with the same error makes the same
+        change at once, without asking the LLM. <b>From a page</b>: an error and fix the recipe agent read online; it
+        explains a failed trial when the same error is in the server log.
+      </p>
+      {isLoading && <Loading />}
+      {error && <Alert tone="error">{(error as Error).message}</Alert>}
+      {data && !rows.length && <Alert tone="info">No known issues yet.</Alert>}
+      {rows.length > 0 && (
+        <Card>
+          <div className="text-sm" style={{ padding: "14px 16px 4px" }}>
+            {rows.length} known issue{rows.length === 1 ? "" : "s"}: {learned} learned from our jobs, {rows.length - learned} from pages.
+          </div>
+          <Table dense>
+            <thead>
+              <tr><th>Error</th><th>Fix</th><th>Found by</th><th>Model</th><th className="right">Used</th><th>Added</th>{admin && <th />}</tr>
+            </thead>
+            <tbody>
+              {rows.map((k) => (
+                <tr key={k.id} className={k.usable ? "tr-top" : "tr-top is-dim"}>
+                  <td style={{ minWidth: 260, maxWidth: 420 }}>
+                    <div className="mono-sm">{k.error_text}</div>
+                    {!k.usable && (
+                      <Tooltip title="Many unrelated failures print this text, so it is never used to explain or fix one.">
+                        <Badge size="sm" variant="outline" className="mt-4" label="too generic, not used" />
+                      </Tooltip>
+                    )}
+                  </td>
+                  <td style={{ minWidth: 240, maxWidth: 380 }}>
+                    {k.learned && k.changes && <div className="mono-sm mb-4">{changesText(k.changes)}</div>}
+                    <div className={k.learned ? "text-sm muted" : "text-sm"}>
+                      {k.learned ? (k.fix ?? "").replace(/^[^:]*:\s*/, "") : k.fix}
+                    </div>
+                  </td>
+                  <td className="nowrap">
+                    <div className="stack" style={{ gap: 4, alignItems: "flex-start" }}>
+                      <Badge size="sm" tone={k.learned ? "success" : "neutral"} variant={k.learned ? "soft" : "outline"}
+                        label={k.learned ? "Learned" : "From a page"} />
+                      <span className="text-sm"><Source k={k} /></span>
+                      {k.gpu && <span className="text-xs muted">on {k.gpu}</span>}
+                    </div>
+                  </td>
+                  <td className="nowrap">{k.model_family ?? "any"}</td>
+                  <td className="right">
+                    <Tooltip title={k.learned ? "Times it was reused to start a server" : "Times it explained a failed trial"}>
+                      <span className="num">{num(k.hits)}×</span>
+                    </Tooltip>
+                  </td>
+                  <td className="nowrap">{dateOnly(k.created_at)}</td>
+                  {admin && <td><Button size="sm" variant="ghost" className="c-error" onClick={() => setConfirm(k)}>Delete</Button></td>}
+                </tr>
+              ))}
+            </tbody>
+          </Table>
+        </Card>
+      )}
+      <Dialog open={!!confirm} onClose={() => setConfirm(null)} title="Delete this known issue?"
+        actions={<>
+          <Button onClick={() => setConfirm(null)}>Cancel</Button>
+          <Button variant="danger" disabled={del.isPending} onClick={() => confirm && del.mutate(confirm.id)}>Delete</Button>
+        </>}>
+        <div className="mono-sm mb-8">{confirm?.error_text}</div>
+        <div className="text-sm">
+          {confirm?.learned
+            ? "Jobs will no longer make this change by themselves when this error appears; the recipe agent's LLM is asked again instead."
+            : "Failed trials with this error will no longer show this fix."}{" "}
+          This cannot be undone (the agent may find it again on the page).
+        </div>
+        {del.error && <Alert tone="error" className="mt-8">{(del.error as Error).message}</Alert>}
+      </Dialog>
+    </div>
+  );
+}
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Models/ModelsPage.tsx src/pages/Models/ModelsPage.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Models/ModelsPage.tsx	1970-01-01 00:00:00.000000000 +0000
+++ src/pages/Models/ModelsPage.tsx	2026-12-09 08:40:26.037723800 +0000
@@ -0,0 +1,33 @@
+// Models: the model profiles (how each model is tested fairly, kept current by the daily check) and the recipe
+// library (cookbook launch settings) and the known issues (errors with their fix, found online or learned from our own
+// jobs) and what each speed setting did in earlier jobs. /models opens Profiles, /recipes Recipes, /known-issues Known
+// issues, /what-helped What helped.
+import { useLocation, useNavigate } from "react-router-dom";
+import { Tabs } from "../../ui";
+import ProfilesTab, { CheckedLine } from "./ProfilesTab";
+import RecipesTab from "./RecipesTab";
+import KnownIssuesTab from "./KnownIssuesTab";
+import SettingEffectsTab from "./SettingEffectsTab";
+
+type TabKey = "profiles" | "recipes" | "issues" | "helped";
+const PATHS: Record<TabKey, string> = { profiles: "/models", recipes: "/recipes", issues: "/known-issues", helped: "/what-helped" };
+
+export default function ModelsPage() {
+  const { pathname } = useLocation();
+  const navigate = useNavigate();
+  const tab: TabKey = pathname.startsWith("/recipes") ? "recipes" : pathname.startsWith("/known-issues") ? "issues"
+    : pathname.startsWith("/what-helped") ? "helped" : "profiles";
+  return (
+    <div>
+      <div className="md-tabs">
+        <Tabs<TabKey> value={tab} onChange={(v) => navigate(PATHS[v] ?? "/models")} items={[
+          { value: "profiles", label: "Profiles" }, { value: "recipes", label: "Recipes" },
+          { value: "issues", label: "Known issues" }, { value: "helped", label: "What helped" },
+        ]} />
+        {tab === "profiles" && <CheckedLine />}
+      </div>
+      {tab === "profiles" ? <ProfilesTab /> : tab === "recipes" ? <RecipesTab /> : tab === "issues" ? <KnownIssuesTab />
+        : <SettingEffectsTab />}
+    </div>
+  );
+}
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Models/ProfilesTab.tsx src/pages/Models/ProfilesTab.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Models/ProfilesTab.tsx	1970-01-01 00:00:00.000000000 +0000
+++ src/pages/Models/ProfilesTab.tsx	2026-12-09 08:42:10.139314000 +0000
@@ -0,0 +1,450 @@
+// Models → Profiles: each model profile, what the daily check found (with the changed text shown here, since the
+// office network cannot open Hugging Face), decisions waiting for Accept / Keep current, and the profile itself.
+import { useState, type ReactNode } from "react";
+import { useSearchParams } from "react-router-dom";
+import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
+import { Alert, Badge, Button, Card, Link, LinkButton, Loading, Spinner, Table, cx } from "../../ui";
+import {
+  BugIcon, CheckCircleIcon, CheckIcon, CircleIcon, CloudOffIcon, DocumentIcon, ErrorIcon, GlobeIcon, HistoryIcon,
+  RefreshIcon, ServerIcon, ShieldIcon, SparkleIcon, TargetIcon,
+} from "../../ui/icons";
+import { get, post } from "../../api/client";
+import {
+  EFFECT, SOURCE_LABEL, type Effect, type Finding, type ProfileDetail, type ProfileList, type ProfileSummary,
+  type ProfileUpdate,
+} from "../../api/profiles";
+import { StatusChip } from "../../components/common/Chips";
+import DiffView from "../../components/common/DiffView";
+import { useMe } from "../../hooks/useAuth";
+import { accPct, shortDateTime } from "../../utils/format";
+
+const SHOW_ROWS = 4;
+const IS = 16;   // icon size
+
+// ------------------------------------------------------------------ small parts
+
+const TONE = { success: "success", warning: "warning", error: "error" } as const;
+
+function EffectTag({ effect }: { effect: Effect }) {
+  const e = EFFECT[effect] ?? EFFECT.may;
+  return <Badge size="sm" variant="outline" tone={TONE[e.color]} label={e.label} style={{ marginLeft: "auto", flexShrink: 0 }} />;
+}
+
+function StatusTag({ status }: { status: string }) {
+  return <Badge size="sm" variant="outline" tone={status === "approved" ? "success" : "warning"} label={status} />;
+}
+
+function CardTitle({ icon, children, right }: { icon: ReactNode; children: ReactNode; right?: ReactNode }) {
+  return (
+    <div className="md-ctitle">
+      {icon}<b>{children}</b>
+      {right && <span className="md-right">{right}</span>}
+    </div>
+  );
+}
+
+/** Label / value rows. */
+function KV({ rows }: { rows: [string, ReactNode][] }) {
+  const shown = rows.filter(([, v]) => v !== null && v !== undefined && v !== "");
+  return (
+    <div className="md-kv">
+      {shown.map(([k, v]) => <div key={k} className="contents"><div className="k">{k}</div><div className="v">{v}</div></div>)}
+    </div>
+  );
+}
+
+const Mono = ({ children }: { children: ReactNode }) => <span className="mono-sm">{children}</span>;
+
+function value(v: unknown): string {
+  if (v === null || v === undefined) return "not set";
+  if (typeof v === "boolean") return v ? "on" : "off";          // YAML reads "off" as false
+  if (typeof v === "string" && /^[0-9a-f]{64}$/.test(v)) return `${v.slice(0, 12)}…`;   // a file hash
+  if (Array.isArray(v)) return v.map(value).join(", ");
+  if (typeof v === "object") {
+    const o = v as Record<string, unknown>;
+    if ("$add" in o) return `add ${value(o.$add)}`;
+    return Object.entries(o).map(([k, x]) => `${k} ${value(x)}`).join(" · ");
+  }
+  return String(v);
+}
+
+/** "sampling.top_p" → "top_p · accuracy test". */
+function where(path: string): string {
+  if (path === "identity.template_sha256") return "known template versions";
+  const key = path.split(".").slice(-1)[0];
+  if (path.startsWith("sampling.") || path.startsWith("thinking.")) return `${key} · accuracy test`;
+  if (path.startsWith("reference.")) return `${key} · OpenRouter reference`;
+  return key;
+}
+
+const flag = (k: string, v: unknown) => `--${k.replace(/_/g, "-")}${v === true ? "" : ` ${value(v)}`}`;
+
+// ------------------------------------------------------------------ list
+
+interface RowState { text: string; tone: "" | "is-error" | "is-primary"; icon: ReactNode; rank: number }
+
+function rowState(p: ProfileSummary): RowState {
+  const c = p.last_check;
+  if (p.pending) return { rank: 0, tone: "is-error", icon: <ErrorIcon size={IS} />,
+    text: `${p.pending} decision${p.pending === 1 ? "" : "s"} waiting` };
+  if (c && !c.ok) {
+    const src = (c.errors[0] ?? "A source").split(":")[0];
+    const retry = shortDateTime(new Date(Date.parse(c.checked_at) + 3600_000).toISOString()).split(" ").pop();
+    return { rank: 1, tone: "", icon: <CloudOffIcon size={IS} />, text: `${src} didn't answer, retry ${retry}` };
+  }
+  if (!c) return { rank: 3, tone: "", icon: <CircleIcon size={IS} />, text: "Not checked yet" };
+  if (p.recent_auto) return { rank: 2, tone: "is-primary", icon: <SparkleIcon size={IS} />,
+    text: `${p.recent_auto} automatic update${p.recent_auto === 1 ? "" : "s"}` };
+  return { rank: 4, tone: "", icon: <CheckIcon size={IS} className="ok" />, text: "Up to date" };
+}
+
+function ProfileListCard({ data, selected, onPick }: { data: ProfileList; selected: string; onPick: (n: string) => void }) {
+  const [all, setAll] = useState(false);
+  const rows = data.profiles.map((p) => ({ p, s: rowState(p) }))
+    .sort((a, b) => a.s.rank - b.s.rank || a.p.display_name.localeCompare(b.p.display_name));
+  const needs = rows.filter((r) => r.s.rank < 3).length;
+  const cut = Math.max(SHOW_ROWS, needs);
+  const shown = all ? rows : rows.filter((r, i) => i < cut || r.p.name === selected);
+  const rest = rows.length - shown.length;
+  const restAllGood = rows.slice(cut).every((r) => r.s.rank === 4);
+  return (
+    <Card className="md-list">
+      <div className="md-lrow md-lhead"><span>Model</span><span>Status</span><span>State</span></div>
+      {shown.map(({ p, s }) => (
+        <div key={p.name} onClick={() => onPick(p.name)} role="button" tabIndex={0}
+          onKeyDown={(e) => { if (e.key === "Enter") onPick(p.name); }}
+          className={cx("md-lrow is-btn", p.name === selected && "is-sel")}>
+          <div className="truncate">
+            <span className="fw-600 text-sm">{p.display_name}</span>
+            {p.org && <span className="text-xs muted"> · {p.org}</span>}
+          </div>
+          <div><StatusTag status={p.status} /></div>
+          <div className={cx("md-state", s.tone)}>{s.icon}<span className="truncate">{s.text}</span></div>
+        </div>
+      ))}
+      {rest > 0 && (
+        <div className="text-xs muted" style={{ padding: "6px 10px 4px" }}>
+          {rest} more{restAllGood ? " · all up to date" : ""} · <LinkButton onClick={() => setAll(true)}>Show</LinkButton>
+        </div>
+      )}
+    </Card>
+  );
+}
+
+// ------------------------------------------------------------------ decisions
+
+function DecisionCard({ u, admin, onDone }: { u: ProfileUpdate; admin: boolean; onDone: () => void }) {
+  const [open, setOpen] = useState(false);
+  const act = useMutation({ mutationFn: (a: "accept" | "keep") => post(`/profile-updates/${u.id}/${a}`), onSuccess: onDone });
+  const paths = Object.keys(u.changes);
+  return (
+    <Card className="md-card md-decision">
+      <div className="row" style={{ gap: 10, alignItems: "flex-start" }}>
+        <span className="c-error" style={{ marginTop: 1 }}><ErrorIcon size={20} /></span>
+        <div className="grow minw0">
+          <div className="row" style={{ gap: 8 }}>
+            <span className="fw-600 text-sm">{u.title}</span>
+            <EffectTag effect={u.effect} />
+          </div>
+          <div className="md-decision-grid">
+            {paths.map((p) => (
+              <div key={p} className="contents">
+                <div className="muted">{where(p)}</div>
+                <div className="md-before">{value(u.before?.[p])}</div>
+                <div className="md-after">→ {value(u.changes[p])}</div>
+              </div>
+            ))}
+          </div>
+          {u.detail && <div className="text-xs muted mt-8">{u.detail}</div>}
+          {u.diff && <LinkButton className="text-xs mt-4" onClick={() => setOpen(!open)}>{open ? "Hide" : "Show what changed"}</LinkButton>}
+          {open && u.diff && <DiffView diff={u.diff} />}
+          {admin ? (
+            <div className="row mt-12" style={{ gap: 8 }}>
+              <Button size="sm" variant="solid" disabled={act.isPending} onClick={() => act.mutate("accept")}>Accept</Button>
+              <Button size="sm" variant="outline" disabled={act.isPending} onClick={() => act.mutate("keep")}>Keep current</Button>
+              <span className="text-xs muted">found {shortDateTime(u.created_at)}</span>
+            </div>
+          ) : <div className="text-xs muted mt-8">An admin can accept this or keep the current value.</div>}
+          {act.isError && <Alert tone="error" className="mt-8">{(act.error as Error).message}</Alert>}
+        </div>
+      </div>
+    </Card>
+  );
+}
+
+// ------------------------------------------------------------------ what changed
+
+interface Change {
+  key: string; at: string; highlight: boolean; source: string; title: string; effect: Effect;
+  detail?: string | null; diff?: string | null; note: string; url?: string | null;
+}
+
+const KIND_NOTE: Record<string, string> = {
+  auto: "applied automatically", accepted: "accepted", kept: "kept current value", superseded: "no longer needed",
+};
+
+function changesOf(d: ProfileDetail): Change[] {
+  const out: Change[] = d.updates.filter((u) => u.kind !== "pending").map((u) => ({
+    key: `u${u.id}`, at: u.decided_at ?? u.created_at, highlight: u.kind === "auto" || u.kind === "accepted",
+    source: u.source, title: u.title, effect: u.effect, diff: u.diff, url: u.url,
+    // once decided, "Until accepted, jobs keep …" no longer applies
+    detail: u.kind === "auto" ? u.detail : u.detail?.replace(/\s*Until accepted[^.]*(\.[^.]*may not match)?\.?$/, ""),
+    note: (KIND_NOTE[u.kind] ?? u.kind) + (u.profile_version !== d.version ? ` · for profile v${u.profile_version}` : ""),
+  }));
+  for (const c of d.checks) {
+    c.findings.filter((f: Finding) => f.kind === "note").forEach((f, i) => out.push({
+      key: `c${c.id}-${i}`, at: c.checked_at, highlight: false, source: f.source, title: f.title, effect: f.effect,
+      detail: f.detail, diff: f.diff, url: f.url, note: "note",
+    }));
+  }
+  return out.sort((a, b) => Date.parse(b.at) - Date.parse(a.at));
+}
+
+const SRC_ICON: Record<string, ReactNode> = {
+  huggingface: <DocumentIcon size={IS} />, openrouter: <GlobeIcon size={IS} />, sglang: <BugIcon size={IS} />,
+};
+
+function ChangeItem({ c }: { c: Change }) {
+  const [open, setOpen] = useState(false);
+  const more = c.highlight ? !!c.diff : !!(c.detail || c.diff);
+  return (
+    <div className={cx("md-change", c.highlight && "is-hl")}>
+      <span className="md-ico">{c.highlight ? <SparkleIcon size={IS} /> : SRC_ICON[c.source]}</span>
+      <div className="minw0">
+        <div className="row" style={{ gap: 8 }}>
+          <span className={c.highlight ? "text-sm fw-600" : "text-xs fw-500"} style={{ overflowWrap: "anywhere" }}>{c.title}</span>
+          <EffectTag effect={c.effect} />
+        </div>
+        {(c.highlight || open) && c.detail && <div className="text-xs muted mt-4" style={{ lineHeight: 1.6 }}>{c.detail}</div>}
+        {open && c.diff && <DiffView diff={c.diff} />}
+        <div className="row mt-4" style={{ gap: 12 }}>
+          {more && <LinkButton className="text-xs" onClick={() => setOpen(!open)}>{open ? "Hide" : c.diff ? "Show what changed" : "Details"}</LinkButton>}
+          <span className="md-change-meta">{SOURCE_LABEL[c.source] ?? c.source} · {c.note} · {shortDateTime(c.at)}</span>
+        </div>
+      </div>
+    </div>
+  );
+}
+
+function WhatChanged({ d }: { d: ProfileDetail }) {
+  const [all, setAll] = useState(false);
+  const items = changesOf(d);
+  const updates = items.filter((c) => c.highlight).length;
+  const notes = items.length - updates;
+  const shown = all ? items : items.slice(0, 5);
+  const last = d.last_check;
+  return (
+    <Card className="md-card">
+      <CardTitle icon={<HistoryIcon size={IS} />}
+        right={<span className="text-xs muted">{last ? `checked ${shortDateTime(last.checked_at)}` : "not checked yet"}</span>}>
+        What changed{items.length > 0 && <span className="text-xs muted" style={{ fontWeight: 400 }}>
+          {" "}· {updates} update{updates === 1 ? "" : "s"} · {notes} note{notes === 1 ? "" : "s"}</span>}
+      </CardTitle>
+      {last && !last.ok && (
+        <Alert tone="info" className="mb-8 text-xs">{last.errors.join(" · ")}. Tried again within an hour; jobs are not affected.</Alert>
+      )}
+      {items.length === 0 && <div className="text-sm muted">
+        {last ? "Nothing changed since the profile was written." : "The first check runs within half an hour of the worker starting."}
+      </div>}
+      {shown.map((c) => <ChangeItem key={c.key} c={c} />)}
+      {items.length > shown.length && <LinkButton className="text-xs" style={{ marginLeft: 12 }} onClick={() => setAll(true)}>
+        Show {items.length - shown.length} older</LinkButton>}
+    </Card>
+  );
+}
+
+// ------------------------------------------------------------------ profile cards
+
+function effortOf(d: ProfileDetail): string | null {
+  const s = d.accuracy.sampling;
+  const ctk = (s.chat_template_kwargs ?? {}) as Record<string, unknown>;
+  const fromKw = Object.entries(ctk).find(([k]) => k.includes("effort"))?.[1];
+  return (s.reasoning_effort as string) ?? (fromKw as string) ?? d.accuracy.default_effort;
+}
+
+function AccuracyCard({ d }: { d: ProfileDetail }) {
+  const s = d.accuracy.sampling;
+  const effort = effortOf(d);
+  const ctk = (s.chat_template_kwargs ?? {}) as Record<string, unknown>;
+  const thinkingKw = Object.entries(ctk).find(([k]) => /thinking$|enable_thinking/.test(k))?.[1];
+  // what the test sends decides it: a thinking switch, else an effort (effort "none" = off), else the model default
+  const on = thinkingKw !== undefined ? thinkingKw !== false : effort ? String(effort) !== "none" : d.accuracy.thinking_on;
+  const sampling = Object.entries(s).filter(([k]) => !["max_tokens", "chat_template_kwargs", "reasoning_effort"].includes(k))
+    .map(([k, v]) => `${k} ${value(v)}`).join(" · ");
+  const parsers = [d.accuracy.reasoning_parser, d.accuracy.tool_call_parser].filter(Boolean);
+  const tmpl = d.identity.template_file as string | undefined;
+  return (
+    <Card className="md-card">
+      <CardTitle icon={<TargetIcon size={IS} />}>Accuracy test</CardTitle>
+      <KV rows={[
+        ["Thinking", on === null || on === undefined ? "model default" : `${on ? "on" : "off"}${on && effort ? ` · effort ${effort}` : ""}`],
+        ["Sampling", sampling || "model default"],
+        ["Max tokens", typeof s.max_tokens === "number" ? s.max_tokens.toLocaleString("en-US") : null],
+        ["Parsers", parsers.length ? <Mono>{[...new Set(parsers)].join(" · ")}</Mono> : null],
+        ["Never send", d.accuracy.never_send.length ? `effort ${d.accuracy.never_send.join(", ")}` : null],
+        ["Prompt file", d.template_versions.length
+          ? `${tmpl ?? "template"} · ${d.template_versions.length} version${d.template_versions.length === 1 ? "" : "s"} known` : null],
+        ["Benchmark", d.accuracy.benchmark ? `${d.accuracy.benchmark.toUpperCase()}${d.accuracy.runs ? ` · average of ${d.accuracy.runs} runs` : ""}` : null],
+      ]} />
+    </Card>
+  );
+}
+
+function ReferenceCard({ d }: { d: ProfileDetail }) {
+  const a = d.reference.assumed ?? {};
+  const r = (a.reasoning ?? {}) as Record<string, unknown>;
+  const known = (v: unknown) => (v === null || v === undefined ? "unknown" : value(v));
+  const defaults = [r.effort !== undefined ? `effort ${known(r.effort)}` : null,
+    "top_p" in a ? `top_p ${known(a.top_p)}` : null,
+    "temperature" in a ? `temperature ${known(a.temperature)}` : null].filter(Boolean).join(" · ");
+  const tries = d.reference.try_if_mismatch.map((t) => value(t)).join(" → ");
+  return (
+    <Card className="md-card">
+      <CardTitle icon={<GlobeIcon size={IS} />}>OpenRouter reference</CardTitle>
+      <KV rows={[
+        ["Model", d.reference.model ? <Mono>{d.reference.model}</Mono> : "none"],
+        ["Defaults", defaults || null],
+        ["Providers", d.reference.providers],
+        ["If scores differ, try", tries || null],
+      ]} />
+      {d.reference.vendor_verifier && <div className="text-xs muted mt-8" style={{ lineHeight: 1.5 }}>{d.reference.vendor_verifier}</div>}
+    </Card>
+  );
+}
+
+function ServingCard({ d }: { d: ProfileDetail }) {
+  const s = d.serving;
+  const req = Object.entries(s.required_flags).map(([k, v]) => flag(k, v));
+  const start = Object.entries(s.start_flags ?? {}).map(([k, v]) => flag(k, v));
+  const keep = Object.entries(s.keep).map(([k, v]) => `${k.replace(/_/g, " ")} ${value(v)}`);
+  const forced = Object.entries(s.forced_by_sglang).map(([k, v]) => `${k} ${value(v)}`);
+  return (
+    <Card className="md-card">
+      <CardTitle icon={<ServerIcon size={IS} />}>Serving</CardTitle>
+      <KV rows={[
+        ["Image", s.image ? <Mono>{s.image}</Mono> : null],
+        ["Always added", req.length ? <Mono>{req.join(" ")}</Mono> : null],
+        ["First start uses", start.length ? <Mono>{start.join(" ")}</Mono> : null],
+        ["Never change", keep.length ? keep.join(" · ") : null],
+        ["Set by SGLang", forced.length ? forced.join(" · ") : null],
+        ["Speed-ups tried", s.speculative.length ? s.speculative.map((x) => value(x)).join(" · ") : null],
+        ["Not for accuracy", s.avoid_for_accuracy.length ? s.avoid_for_accuracy.join(" · ") : null],
+        ["Known issues", s.known_issues.length ? <ul>{s.known_issues.map((k) => <li key={k}>{k}</li>)}</ul> : null],
+      ]} />
+    </Card>
+  );
+}
+
+function ServerChecksCard({ d }: { d: ProfileDetail }) {
+  return (
+    <Card className="md-card">
+      <CardTitle icon={<ShieldIcon size={IS} />} right={<span className="text-xs muted">{d.verify.length} to confirm</span>}>
+        Checks on our server</CardTitle>
+      {d.verify.length === 0 && <div className="text-sm muted">None listed.</div>}
+      {d.verify.map((v) => (
+        <div key={v} className="md-verify"><CircleIcon size={14} /><span style={{ overflowWrap: "anywhere" }}>{v}</span></div>
+      ))}
+    </Card>
+  );
+}
+
+function JobsCard({ d }: { d: ProfileDetail }) {
+  return (
+    <Card className="md-card">
+      <CardTitle icon={<HistoryIcon size={IS} />}>Jobs with this profile</CardTitle>
+      {d.job_list.length === 0 ? (
+        <div className="text-sm muted">None yet. Each job will show its GSM8K next to the OpenRouter reference score.</div>
+      ) : (
+        <Table dense>
+          <thead><tr><th>Job</th><th>Status</th><th>Our GSM8K</th><th>OpenRouter reference</th><th>Started</th></tr></thead>
+          <tbody>
+            {d.job_list.map((j) => (
+              <tr key={j.id}>
+                <td><Link to={`/jobs/${j.id}`}>#{j.id}</Link> {j.model_name}</td>
+                <td><StatusChip status={j.status} /></td>
+                <td className="num">{j.accuracy === null ? "—" : accPct(j.accuracy)}</td>
+                <td className="num">{j.reference === null ? "—" : accPct(j.reference)}</td>
+                <td className="nowrap">{shortDateTime(j.created_at)}</td>
+              </tr>
+            ))}
+          </tbody>
+        </Table>
+      )}
+    </Card>
+  );
+}
+
+// ------------------------------------------------------------------ detail
+
+function ProfileDetailView({ name, admin }: { name: string; admin: boolean }) {
+  const qc = useQueryClient();
+  const { data: d, isLoading, error } = useQuery({
+    queryKey: ["profile", name], queryFn: () => get<ProfileDetail>(`/profiles/${encodeURIComponent(name)}`),
+  });
+  const refresh = () => {
+    qc.invalidateQueries({ queryKey: ["profile", name] });
+    qc.invalidateQueries({ queryKey: ["profiles"] });
+  };
+  const check = useMutation({ mutationFn: () => post(`/profiles/${encodeURIComponent(name)}/check`), onSuccess: refresh });
+  if (isLoading) return <Loading pad={24} />;
+  if (error || !d) return <Alert tone="error">{(error as Error)?.message}</Alert>;
+  const pending = d.updates.filter((u) => u.kind === "pending" && u.profile_version === d.version);
+  return (
+    <div>
+      <div className="row wrap mb-12" style={{ gap: 10 }}>
+        <span className="fw-700" style={{ fontSize: 18 }}>{d.display_name}</span>
+        <Badge size="sm" variant="outline" tone={d.status === "approved" ? "success" : "warning"}
+          label={d.status === "approved" ? "approved · verified on our server" : `${d.status} · not yet verified on our server`} />
+        <span className="text-xs muted" style={{ marginLeft: "auto" }}>
+          {[d.precision?.toUpperCase(), d.hf_repo, `profile v${d.version}${d.applied.length ? ` + ${d.applied.length} update${d.applied.length === 1 ? "" : "s"}` : ""}`]
+            .filter(Boolean).join(" · ")}
+        </span>
+        {admin && (
+          <Button size="sm" variant="outline" startIcon={check.isPending ? <Spinner size={14} /> : <RefreshIcon size={14} />}
+            disabled={check.isPending} onClick={() => check.mutate()}>Check now</Button>
+        )}
+      </div>
+      {check.isError && <Alert tone="error" className="mb-12">{(check.error as Error).message}</Alert>}
+      {d.warnings.length > 0 && <Alert tone="warning" className="mb-12">{d.warnings.join(" · ")}</Alert>}
+      {pending.map((u) => <DecisionCard key={u.id} u={u} admin={admin} onDone={refresh} />)}
+      <WhatChanged d={d} />
+      <div className="md-grid2"><AccuracyCard d={d} /><ReferenceCard d={d} /></div>
+      <div className="md-grid2"><ServingCard d={d} /><ServerChecksCard d={d} /></div>
+      <JobsCard d={d} />
+    </div>
+  );
+}
+
+// ------------------------------------------------------------------ tab
+
+export default function ProfilesTab() {
+  const { data: me } = useMe();
+  const [params, setParams] = useSearchParams();
+  const { data, isLoading, error } = useQuery({ queryKey: ["profiles"], queryFn: () => get<ProfileList>("/profiles") });
+  if (isLoading) return <Loading />;
+  if (error || !data) return <Alert tone="error">{(error as Error)?.message}</Alert>;
+  if (!data.profiles.length) return <Alert tone="info">No model profiles found. They come with the backend image (rules/profiles).</Alert>;
+  const ranked = [...data.profiles].sort((a, b) => rowState(a).rank - rowState(b).rank || a.display_name.localeCompare(b.display_name));
+  const wanted = params.get("p");
+  const selected = data.profiles.some((p) => p.name === wanted) ? wanted! : ranked[0].name;
+  return (
+    <div>
+      {!data.enabled && <Alert tone="info" className="mb-12">Automatic profile checks are off (Settings → Model profiles).</Alert>}
+      <ProfileListCard data={data} selected={selected} onPick={(n) => setParams({ p: n }, { replace: true })} />
+      <ProfileDetailView key={selected} name={selected} admin={me?.role === "admin"} />
+    </div>
+  );
+}
+
+export function CheckedLine() {
+  const { data } = useQuery({ queryKey: ["profiles"], queryFn: () => get<ProfileList>("/profiles") });
+  if (!data) return null;
+  const every = data.check_every_hours === 24 ? "daily" : `every ${data.check_every_hours} h`;
+  return (
+    <span className="md-checked text-xs muted">
+      {data.enabled ? <RefreshIcon size={14} /> : <CheckCircleIcon size={14} />}
+      <span>{data.enabled ? `Checked ${every}` : "Automatic checks off"}
+        {data.last_checked_at ? ` · last ${shortDateTime(data.last_checked_at)}` : ""}</span>
+    </span>
+  );
+}
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Models/RecipesTab.tsx src/pages/Models/RecipesTab.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Models/RecipesTab.tsx	1970-01-01 00:00:00.000000000 +0000
+++ src/pages/Models/RecipesTab.tsx	2026-12-09 08:40:26.062565100 +0000
@@ -0,0 +1,188 @@
+// Models → Recipes: the SGLang cookbook launch settings we keep (and approved recipe-agent finds), shown in full
+// here, because the office network cannot open the cookbook. Click a row to see every launch setting.
+import { Fragment, useState } from "react";
+import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
+import { Alert, Badge, Button, Card, CardBody, CardHeader, Col, Grid, IconButton, Loading, Row, Table, Tooltip } from "../../ui";
+import { get, post } from "../../api/client";
+import type { Recipe, RecipeCell } from "../../api/jobs";
+import { SourceChip } from "../../components/common/Chips";
+import { copyText, dateTime } from "../../utils/format";
+import { BookIcon, CheckIcon, ChevronRightIcon, CopyIcon, ExpandMoreIcon } from "../../ui/icons";
+import { useMe } from "../../hooks/useAuth";
+
+const MATCH_ORDER = ["hw", "quant", "strategy", "nodes"];
+
+/** Up to two letters for the family badge: "Llama-3.1" → "LL", "Kimi-K2" → "KK". */
+const initials = (family: string) => {
+  const words = family.replace(/[^A-Za-z0-9]+/g, " ").trim().split(" ");
+  const two = words.length > 1 && /^[A-Za-z]/.test(words[1]) ? words[0][0] + words[1][0] : family.replace(/[^A-Za-z]/g, "").slice(0, 2);
+  return two.toUpperCase() || "?";
+};
+
+/** The cell's flags as a launch command, one flag per line (templated values like {{model}} are left as is). */
+export function cellCommand(cell: RecipeCell): string {
+  const flags = (cell.flags ?? []).filter((f) => typeof f === "string" && f.trim());
+  return ["python -m sglang.launch_server", ...flags].join(" \\\n  ");
+}
+
+function CopyButton({ text }: { text: string }) {
+  const [done, setDone] = useState(false);
+  return (
+    <IconButton size="sm" label={done ? "Copied" : "Copy"}
+      onClick={async (e) => { e.stopPropagation(); setDone(await copyText(text)); setTimeout(() => setDone(false), 1500); }}>
+      {done ? <CheckIcon size={14} /> : <CopyIcon size={14} />}
+    </IconButton>
+  );
+}
+
+function CellBlock({ cell }: { cell: RecipeCell }) {
+  const m = cell.match ?? {};
+  const keys = [...MATCH_ORDER.filter((k) => m[k] !== undefined), ...Object.keys(m).filter((k) => !MATCH_ORDER.includes(k))];
+  const cmd = cellCommand(cell);
+  const hasFlags = (cell.flags ?? []).length > 0;
+  return (
+    <div className="rc-cell">
+      <Row gap={6} wrap>
+        {keys.map((k) => <Badge key={k} variant="outline" size="sm" label={`${k} ${m[k]}`} />)}
+        <Badge size="sm" tone={cell.verified ? "success" : "neutral"} variant={cell.verified ? "soft" : "outline"}
+          label={cell.verified ? "verified" : "not verified"} />
+        <span className="grow" />
+        {hasFlags && <CopyButton text={cmd} />}
+      </Row>
+      {hasFlags ? <pre className="codebox">{cmd}</pre>
+        : <div className="text-xs muted mt-8">No launch flags stored for this setting.</div>}
+    </div>
+  );
+}
+
+function RecipeRow({ r, i }: { r: Recipe; i: number }) {
+  const [open, setOpen] = useState(false);
+  const cells = r.cells ?? [];
+  const ok = cells.filter((c) => c.verified).length;
+  const pct = cells.length ? Math.round((ok / cells.length) * 100) : 0;
+  const images = Object.entries(r.docker_images ?? {});
+  const image = images.length ? images[0][1] : null;
+  const [date, time] = dateTime(r.fetched_at).split(", ");
+  return (
+    <Fragment>
+      <tr className={[r.status === "active" ? "" : "is-off", "rc-row", open ? "is-open" : ""].join(" ").trim()}
+        style={{ animationDelay: `${Math.min(i, 12) * 0.04}s` }} onClick={() => setOpen(!open)} aria-expanded={open}>
+        <td style={{ width: 28, paddingRight: 0 }} className="muted">{open ? <ExpandMoreIcon size={16} /> : <ChevronRightIcon size={16} />}</td>
+        <td>
+          <div className="rt-fam">
+            <span className="rt-mono">{initials(r.model_family)}</span>
+            <div className="minw0">
+              <div className="rt-name truncate" title={r.model_family}>{r.model_family}</div>
+              <div className="rt-sub truncate" title={r.source_ref ?? ""}>{r.source_ref ?? "no source file"}</div>
+            </div>
+          </div>
+        </td>
+        <td><SourceChip source={r.source} /></td>
+        <td>
+          <div className="rt-meter" title={`${ok} of ${cells.length} launch settings verified`}>
+            <div className="rt-meter-t"><b className="num">{ok}</b><span>/ {cells.length} verified</span></div>
+            <div className="rt-track"><i style={{ width: `${pct}%` }} /></div>
+          </div>
+        </td>
+        <td><span className={image ? "rt-image" : "rt-image is-default"} title={image ?? "default image"}>
+          {image ?? "default"}{images.length > 1 ? ` +${images.length - 1}` : ""}</span></td>
+        <td><Badge tone={r.status === "active" ? "success" : r.status === "rejected" ? "error" : "neutral"} label={r.status} /></td>
+        <td className="right"><div className="rt-date">{date}</div>{time && <div className="rt-sub">{time}</div>}</td>
+      </tr>
+      {open && (
+        <tr className="rc-detail">
+          <td colSpan={7}>
+            <div className="collapse-in" style={{ padding: "6px 4px 4px" }}>
+              {images.length > 0 && (
+                <div className="mb-12">
+                  <div className="text-xs muted mb-4">Images</div>
+                  {images.map(([hw, img]) => (
+                    <div key={hw} className="rc-img">
+                      <span className="k">{hw}</span><span className="mono-sm">{img}</span><CopyButton text={img} />
+                    </div>
+                  ))}
+                </div>
+              )}
+              <div className="text-xs muted mb-8">Launch settings ({cells.length}){r.source_ref ? ` · from ${r.source_ref}` : ""}</div>
+              {cells.length === 0 && <div className="text-sm muted">No launch settings stored.</div>}
+              {cells.map((c, k) => <CellBlock key={k} cell={c} />)}
+            </div>
+          </td>
+        </tr>
+      )}
+    </Fragment>
+  );
+}
+
+export default function RecipesTab() {
+  const qc = useQueryClient();
+  const { data: me } = useMe();
+  const admin = me?.role === "admin";
+  const { data, isLoading, error } = useQuery({ queryKey: ["recipes"], queryFn: () => get<Recipe[]>("/recipes") });
+  const act = useMutation({
+    mutationFn: ({ id, action }: { id: number; action: "approve" | "reject" }) => post(`/recipes/${id}/${action}`),
+    onSuccess: () => qc.invalidateQueries({ queryKey: ["recipes"] }),
+  });
+  if (isLoading) return <Loading />;
+  if (error || !data) return <Alert tone="error">{(error as Error)?.message}</Alert>;
+  const drafts = data.filter((r) => r.status === "draft");
+  const library = data.filter((r) => r.status !== "draft");
+  const cellTotal = library.reduce((n, r) => n + (r.cells ?? []).length, 0);
+  const verifiedTotal = library.reduce((n, r) => n + (r.cells ?? []).filter((c) => c.verified).length, 0);
+
+  return (
+    <Grid className="recipes-page">
+      <Col xs={12} lg={8}>
+        <Card className="rt-card">
+          <div className="rt-head">
+            <span className="card-ico"><BookIcon size={18} /></span>
+            <div className="grow minw0">
+              <div className="rt-title">Serving recipes</div>
+              <div className="text-xs muted">{library.length} {library.length === 1 ? "recipe" : "recipes"} · {verifiedTotal} of {cellTotal} launch settings verified on our GPU</div>
+            </div>
+          </div>
+          <Table className="rt">
+            <thead><tr><th /><th>Model family</th><th>Source</th><th>Launch settings</th><th>Image</th><th>Status</th><th className="right">Updated</th></tr></thead>
+            <tbody>
+              {library.map((r, i) => <RecipeRow key={r.id} r={r} i={i} />)}
+              {library.length === 0 && (
+                <tr><td colSpan={7} className="tc muted" style={{ padding: 32 }}>No recipes yet. They arrive from the SGLang cookbook when a job is created.</td></tr>
+              )}
+            </tbody>
+          </Table>
+        </Card>
+        <p className="text-sm muted mt-12">
+          Recipes come from the SGLang cookbook data files (refreshed when a job is created), from approved
+          recipe-agent finds, and from earlier jobs ("learned": the last setup that started that model on that GPU
+          type; the next job without a Docker command starts from it). Click a row to see every launch setting in full.
+        </p>
+      </Col>
+      <Col xs={12} lg={4}>
+        <Card><CardBody>
+          <CardHeader title="Waiting for approval" right={drafts.length > 0 ? <Badge tone="warning" label={drafts.length} /> : undefined} />
+          {drafts.length === 0 && <p className="text-sm muted mb-16">Nothing to approve.</p>}
+          {drafts.length > 0 && (
+            <div className="rt-drafts">
+              {drafts.map((r) => (
+                <div key={r.id} className="panel" style={{ padding: 14 }}>
+                  <div className="text-sm fw-600">{r.model_family}</div>
+                  <div className="text-xs muted">From the recipe agent · {r.source_ref}</div>
+                  {admin ? (
+                    <Row gap={8} wrap className="mt-12">
+                      <Tooltip title="Adds it to the recipe library for good">
+                        <Button size="sm" variant="solid" disabled={act.isPending} onClick={() => act.mutate({ id: r.id, action: "approve" })}>Approve</Button>
+                      </Tooltip>
+                      <Button size="sm" disabled={act.isPending} onClick={() => act.mutate({ id: r.id, action: "reject" })}>Reject</Button>
+                    </Row>
+                  ) : <div className="text-xs muted mt-8">An admin can approve or reject it.</div>}
+                </div>
+              ))}
+            </div>
+          )}
+          {act.isError && <Alert tone="error" className="mb-12">{(act.error as Error).message}</Alert>}
+          <p className="text-sm muted">Agent candidates are tried automatically in jobs; only making them permanent needs approval.</p>
+        </CardBody></Card>
+      </Col>
+    </Grid>
+  );
+}
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Models/SettingEffectsTab.tsx src/pages/Models/SettingEffectsTab.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Models/SettingEffectsTab.tsx	1970-01-01 00:00:00.000000000 +0000
+++ src/pages/Models/SettingEffectsTab.tsx	2026-12-09 08:41:04.361192700 +0000
@@ -0,0 +1,121 @@
+// Models → What helped: what each speed-search change did in earlier jobs, per model family, GPU type and goal.
+// The next job of the family tries what helped first and skips what was slower in 2+ jobs (and never helped).
+import { useState } from "react";
+import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
+import { Alert, Badge, Button, Card, Dialog, Link, Loading, Table, Tooltip } from "../../ui";
+import { api, get } from "../../api/client";
+import { dateOnly } from "../../utils/format";
+import { useMe } from "../../hooks/useAuth";
+
+interface JobEffect { job_id: number; outcome: string; gain_pct: number | null; trial: number }
+interface SettingEffect {
+  model_family: string; gpu: string | null; goal: string; change_key: string; label: string;
+  change: Record<string, unknown>; helped: number; same: number; hurt: number; failed: number;
+  avg_gain_pct: number | null; jobs: JobEffect[]; status: string; last_at: string | null;
+}
+
+const GOALS: Record<string, string> = { tps_per_gpu: "throughput", ttft: "lowest TTFT", tpot: "lowest TPOT" };
+const OUTCOME: Record<string, string> = { helped: "helped", same: "no change", hurt: "slower", failed: "failed" };
+
+/** {"moe_runner_backend": "flashinfer_mxfp4", "dp": null} → "--moe-runner-backend flashinfer_mxfp4, no --dp" */
+function changeText(c: Record<string, unknown>): string {
+  return Object.entries(c).map(([k, v]) => {
+    const env = k.startsWith("env:") ? k.slice(4) : null;
+    if (env) return `${env}=${v}`;
+    const flag = `--${k.replace(/_/g, "-")}`;
+    return v === null ? `no ${flag}` : v === true ? flag : `${flag} ${v}`;
+  }).join(", ");
+}
+
+/** The stored gain is "better by x%" for every goal (latency goals are negated). Said as what the engineer measures:
+ *  "+13.5% tok/s" for throughput, "−13.5% TTFT p95" for a latency goal (lower latency = a minus). */
+const gainText = (v: number | null, goal: string) => {
+  if (v === null) return "—";
+  const lat = goal === "ttft" ? "TTFT p95" : goal === "tpot" ? "TPOT p95" : null;
+  const x = lat ? -v : v;
+  const s = Math.abs(x).toFixed(1);
+  return `${s === "0.0" ? "" : x > 0 ? "+" : "−"}${s}% ${lat ?? "tok/s"}`;
+};
+
+export default function SettingEffectsTab() {
+  const qc = useQueryClient();
+  const { data: me } = useMe();
+  const { data, isLoading, error } = useQuery({ queryKey: ["setting-effects"], queryFn: () => get<SettingEffect[]>("/setting-effects") });
+  const [confirm, setConfirm] = useState<SettingEffect | null>(null);
+  const forget = useMutation({
+    mutationFn: (e: SettingEffect) => {
+      const q = new URLSearchParams({ model_family: e.model_family, goal: e.goal, ...(e.gpu ? { gpu: e.gpu } : {}) });
+      return api(`/setting-effects/${encodeURIComponent(e.change_key)}?${q}`, { method: "DELETE" });
+    },
+    onSuccess: () => { setConfirm(null); qc.invalidateQueries({ queryKey: ["setting-effects"] }); },
+  });
+  const admin = me?.role === "admin";
+  const rows = data ?? [];
+
+  return (
+    <div>
+      <p className="text-sm muted md-intro">
+        What each speed-search change did in earlier jobs, for a model family on a GPU type and goal. The change is
+        compared with the best configuration at that moment: <b>helped</b> (at least 2.5% better), <b>slower</b>,
+        no change, or failed (did not start, or failed the accuracy check). The next job of the same family, GPU and
+        goal tries what helped first and skips what was slower in two or more jobs and never helped. A fresh search
+        (job form → Advanced) ignores this list.
+      </p>
+      {isLoading && <Loading />}
+      {error && <Alert tone="error">{(error as Error).message}</Alert>}
+      {data && !rows.length && <Alert tone="info">Nothing learned yet: the list fills as jobs finish their speed search.</Alert>}
+      {rows.length > 0 && (
+        <Card>
+          <Table dense>
+            <thead>
+              <tr><th>Change</th><th>Model · GPU · goal</th><th>Result per job</th><th className="right">Average</th>
+                <th>Next job</th><th>Last</th>{admin && <th />}</tr>
+            </thead>
+            <tbody>
+              {rows.map((e) => (
+                <tr key={`${e.model_family}|${e.gpu}|${e.goal}|${e.change_key}`} className="tr-top">
+                  <td style={{ minWidth: 240, maxWidth: 380 }}>
+                    <div className="text-sm">{e.label}</div>
+                    <div className="mono-sm muted">{changeText(e.change)}</div>
+                  </td>
+                  <td className="nowrap">{e.model_family} · {e.gpu ?? "unknown GPU"} · {GOALS[e.goal] ?? e.goal}</td>
+                  <td style={{ minWidth: 200 }}>
+                    {e.jobs.map((j) => (
+                      <div key={j.job_id} className="text-sm">
+                        <Link to={`/jobs/${j.job_id}`}>job #{j.job_id}</Link>
+                        {` trial ${j.trial}: ${OUTCOME[j.outcome] ?? j.outcome}`}
+                        {j.gain_pct !== null && <span className="nowrap">{` (${gainText(j.gain_pct, e.goal)})`}</span>}
+                      </div>
+                    ))}
+                  </td>
+                  <td className="right nowrap num">{gainText(e.avg_gain_pct, e.goal)}</td>
+                  <td className="nowrap">
+                    <Tooltip title={e.status === "tried first" ? "Helped in more jobs than it was slower"
+                      : e.status === "skipped" ? "Slower in two or more jobs and never helped" : "Not enough evidence either way"}>
+                      <Badge size="sm" label={e.status} variant={e.status === "normal order" ? "outline" : "soft"}
+                        tone={e.status === "tried first" ? "success" : e.status === "skipped" ? "warning" : "neutral"} />
+                    </Tooltip>
+                  </td>
+                  <td className="nowrap">{dateOnly(e.last_at)}</td>
+                  {admin && <td><Button size="sm" onClick={() => setConfirm(e)}>Forget</Button></td>}
+                </tr>
+              ))}
+            </tbody>
+          </Table>
+        </Card>
+      )}
+      <Dialog open={!!confirm} onClose={() => setConfirm(null)} title="Forget what this change did?"
+        actions={<>
+          <Button onClick={() => setConfirm(null)}>Cancel</Button>
+          <Button variant="solid" disabled={forget.isPending} onClick={() => confirm && forget.mutate(confirm)}>Forget</Button>
+        </>}>
+        <div className="text-sm mb-8">{confirm?.label}</div>
+        <div className="text-sm">
+          The next {confirm?.model_family} job on {confirm?.gpu ?? "this GPU"} tries it in its normal order again.
+          The jobs and their trials are kept; only this learned result is removed.
+        </div>
+        {forget.error && <Alert tone="error" className="mt-8">{(forget.error as Error).message}</Alert>}
+      </Dialog>
+    </div>
+  );
+}
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Settings/ReadingCheckPanel.tsx src/pages/Settings/ReadingCheckPanel.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Settings/ReadingCheckPanel.tsx	1970-01-01 00:00:00.000000000 +0000
+++ src/pages/Settings/ReadingCheckPanel.tsx	2026-12-09 08:43:22.331284300 +0000
@@ -0,0 +1,126 @@
+// Settings → Recipe agent: the reading test. Real pages the agent read, each with the settings a correct reading
+// must give; the agent's LLM reads them with the agent's own prompt and gets a score.
+import { useState } from "react";
+import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
+import { Alert, Badge, Button, Card, CardBody, Link, Row, Spacer, Spinner } from "../../ui";
+import { CancelIcon, CheckCircleIcon, ExpandLessIcon, ExpandMoreIcon } from "../../ui/icons";
+import { get, post } from "../../api/client";
+import { dateTime, num } from "../../utils/format";
+import { useMe } from "../../hooks/useAuth";
+
+interface CaseResult {
+  name: string; about: string; url: string; title: string; expect_nothing: boolean;
+  expected: { setting: string; found: boolean }[]; found: number; unexpected: number;
+  suggestions: string[]; no_quote: string[]; passed: boolean; error?: string; seconds: number; tokens?: number | null;
+}
+interface ReadingResult {
+  checked_at: string; llm_model: string | null; version: string; seconds: number; cases: CaseResult[];
+  expected: number; found: number; pages: number; pages_passed: number; unexpected: number; no_quote: number;
+  errors: number;
+}
+interface ReadingOut {
+  result: ReadingResult | null; out_of_date: string | null; pages: number; llm_set: boolean; enabled: boolean;
+}
+
+export default function ReadingCheckPanel() {
+  const qc = useQueryClient();
+  const { data: me } = useMe();
+  const { data } = useQuery({ queryKey: ["agent-reading"], queryFn: () => get<ReadingOut>("/agent/reading-check") });
+  const run = useMutation({
+    mutationFn: () => post<ReadingOut>("/agent/reading-check"),
+    onSuccess: (d) => qc.setQueryData(["agent-reading"], d),
+  });
+  const r = data?.result ?? null;
+  const admin = me?.role === "admin";
+
+  return (
+    <Card className="mt-16"><CardBody>
+      <Row gap={8} wrap>
+        <div className="card-title">Reading test</div>
+        {/* no page answered = nothing measured: not a score of 0 */}
+        {r && (r.errors >= r.pages && r.pages > 0
+          ? <Badge tone="error" label="Not measured: the LLM could not be reached" />
+          : <Badge tone={r.found === r.expected && !r.unexpected && !r.errors ? "success" : "warning"}
+              label={`${r.found} of ${r.expected} settings found${r.errors ? ` · ${r.errors} page${r.errors === 1 ? "" : "s"} unanswered` : ""}`} />)}
+        <Spacer />
+        {admin && (
+          <Button size="sm" variant="outline" disabled={run.isPending || !data?.llm_set}
+            startIcon={run.isPending ? <Spinner size={14} /> : undefined} onClick={() => run.mutate()}>
+            {run.isPending ? `Reading ${data?.pages ?? ""} pages…` : "Run reading test"}
+          </Button>
+        )}
+      </Row>
+      <p className="text-sm muted mt-8">
+        {data?.pages ?? "Some"} real pages the agent has read, each with the settings a correct reading must give (or
+        none, for a page with nothing to use). The agent's LLM reads them with the agent's own prompt. It runs by itself
+        when the LLM model or the agent's prompt changes; a low score means the agent will miss settings on real pages.
+      </p>
+      {run.error && <Alert tone="error" className="mt-8">{(run.error as Error).message}</Alert>}
+      {data && !data.llm_set && <Alert tone="info" className="mt-8">Set the LLM's model name and URL above to run the test.</Alert>}
+      {data?.out_of_date && r && (
+        <Alert tone="warning" className="mt-8">
+          This result is out of date: {data.out_of_date}. {admin ? "Run the test again" : "The worker runs it again within the hour"}.
+        </Alert>
+      )}
+      {!r && data?.llm_set && !run.isPending && (
+        <p className="text-sm mt-8">Not run yet. The worker runs it within the hour{admin ? ", or run it now" : ""}.</p>
+      )}
+      {r && (
+        <>
+          <p className="text-sm mt-8">{summary(r)} · LLM {r.llm_model ?? "?"} · {dateTime(r.checked_at)} · took {num(r.seconds)} s</p>
+          <div className="panel mt-8" style={{ overflow: "hidden" }}>
+            {r.cases.map((c, i) => <CaseRow key={c.name} c={c} last={i === r.cases.length - 1} />)}
+          </div>
+        </>
+      )}
+    </CardBody></Card>
+  );
+}
+
+function summary(r: ReadingResult): string {
+  if (r.pages > 0 && r.errors >= r.pages) return `The LLM could not answer any of the ${r.pages} pages, so nothing was measured`;
+  const parts = [`${r.pages_passed} of ${r.pages} pages read correctly`];
+  if (r.unexpected) parts.push(`${r.unexpected} suggestion${r.unexpected === 1 ? "" : "s"} on pages with nothing to use`);
+  if (r.no_quote) parts.push(`${r.no_quote} without a quote from the page`);
+  if (r.errors) parts.push(`${r.errors} page${r.errors === 1 ? "" : "s"} the LLM could not answer`);
+  return parts.join(" · ");
+}
+
+function CaseRow({ c, last }: { c: CaseResult; last: boolean }) {
+  const [open, setOpen] = useState(false);
+  const result = c.error ? "LLM error" : c.expect_nothing ? (c.unexpected ? `${c.unexpected} unexpected` : "Nothing, as expected")
+    : `${c.found} of ${c.expected.length} found`;
+  return (
+    <div style={{ borderBottom: last ? 0 : "1px solid var(--border)" }}>
+      <button type="button" className="rc-case" onClick={() => setOpen((v) => !v)} aria-expanded={open}>
+        <span className={c.passed ? "c-success" : "c-error"}>{c.passed ? <CheckCircleIcon size={16} /> : <CancelIcon size={16} />}</span>
+        <span className="grow truncate text-sm" style={{ textAlign: "left" }}>{c.about}</span>
+        <span className={c.passed ? "text-sm c-success nowrap" : "text-sm muted nowrap"}>{result}</span>
+        {open ? <ExpandLessIcon size={16} /> : <ExpandMoreIcon size={16} />}
+      </button>
+      {open && (
+        <div className="collapse-in" style={{ padding: "0 12px 12px 40px" }}>
+          {c.error && <Alert tone="warning" className="mb-8">{c.error}</Alert>}
+          {c.expected.length > 0 && (
+            <Row gap={6} wrap className="mb-8">
+              {c.expected.map((e) => (
+                <Badge key={e.setting} size="sm" variant="outline" mono tone={e.found ? "success" : "error"}
+                  label={<>{e.found ? "✓" : "✗"} {e.setting}</>} />
+              ))}
+            </Row>
+          )}
+          <div className="text-sm muted">{c.suggestions.length ? `The LLM suggested (${c.suggestions.length}):` : "The LLM suggested nothing."}</div>
+          {c.suggestions.map((s, i) => (
+            <div key={i} className="mono-sm" style={{ wordBreak: "break-all", margin: "2px 0" }}>
+              {s}{c.no_quote.includes(s) && <span className="text-xs c-warning"> · its quote is not on the page</span>}
+            </div>
+          ))}
+          <div className="text-xs muted mt-8" style={{ wordBreak: "break-all" }}>
+            {c.title} · {num(c.seconds, 1)} s{c.tokens ? ` · ${num(c.tokens / 1000, 1)}k tokens` : ""} ·{" "}
+            <Link href={c.url}>open page ↗</Link>
+          </div>
+        </div>
+      )}
+    </div>
+  );
+}
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Settings/SectionForm.tsx src/pages/Settings/SectionForm.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Settings/SectionForm.tsx	2026-12-09 08:35:56.102993016 +0000
+++ src/pages/Settings/SectionForm.tsx	2026-12-09 08:43:22.272734800 +0000
@@ -4,6 +4,7 @@
 import { put } from "../../api/client";
 import type { SettingsSection } from "../../api/types";
 import type { FieldDef, SectionDef } from "./sections";
+import { useMe } from "../../hooks/useAuth";
 
 const PRECISIONS = ["fp4", "fp8", "bf16"];
 /** A saved secret the user asked to remove: sent as "" on Save (the server then forgets it). */
@@ -110,6 +111,7 @@
 
 export default function SectionForm({ def, data }: { def: SectionDef; data: SettingsSection }) {
   const qc = useQueryClient();
+  const admin = useMe().data?.role === "admin";   // the API saves only for admins: others see the values read-only
   const [form, setForm] = useState(() => toForm(def, data));
   const [localError, setLocalError] = useState<string>();
   useEffect(() => setForm(toForm(def, data)), [def, data]);
@@ -131,7 +133,7 @@
     <Card>
       <CardBody>
         <p className="text-sm muted mb-24" style={{ maxWidth: 760 }}>{def.intro}</p>
-        <Grid gap={20}>
+        <Grid gap={20} aria-disabled={!admin || undefined} style={admin ? undefined : { pointerEvents: "none" }}>
           {def.fields.map((f) => (
             <Col xs={12} sm={f.type === "tflops" ? 12 : 6} md={f.type === "tflops" ? 8 : 4} key={f.key}>
               <Field f={f} value={form[f.key]} current={data[f.key]} onChange={(v) => { setForm((s) => ({ ...s, [f.key]: v })); setLocalError(undefined); }} />
@@ -141,8 +143,10 @@
         {localError && <Alert tone="error" className="mt-16">{localError}</Alert>}
         {save.isError && <Alert tone="error" className="mt-16">{(save.error as Error).message}</Alert>}
         {save.isSuccess && !save.isPending && <Alert tone="success" className="mt-16">Saved.</Alert>}
-        <div className="divider" style={{ marginTop: 24 }} />
-        <Button variant="solid" onClick={onSave} disabled={save.isPending}>{save.isPending ? "Saving…" : "Save changes"}</Button>
+        {admin && <>
+          <div className="divider" style={{ marginTop: 24 }} />
+          <Button variant="solid" onClick={onSave} disabled={save.isPending}>{save.isPending ? "Saving…" : "Save changes"}</Button>
+        </>}
       </CardBody>
     </Card>
   );
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Settings/ServersPanel.tsx src/pages/Settings/ServersPanel.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Settings/ServersPanel.tsx	2026-12-09 08:35:56.119993016 +0000
+++ src/pages/Settings/ServersPanel.tsx	2026-12-09 08:43:22.246528000 +0000
@@ -1,10 +1,11 @@
 import { useEffect, useState } from "react";
 import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
-import { Alert, Badge, Button, Card, CardBody, Col, Grid, Loading, Radio, Row, Select, Spacer, Spinner, Table, TextField } from "../../ui";
+import { Alert, Badge, Button, Card, CardBody, Col, Collapse, Grid, Loading, Radio, Row, Select, Spacer, Spinner, Table, TextField } from "../../ui";
 import { ServerIcon } from "../../ui/icons";
 import { get, post, put } from "../../api/client";
 import type { AllSettings, Server, ServerFields, SettingsSection, Task } from "../../api/types";
 import { dateTime, serverLabel } from "../../utils/format";
+import { useMe } from "../../hooks/useAuth";
 
 const EMPTY: ServerFields = {
   name: "", host: "", ssh_port: 22, ssh_user: "evalsvc", ssh_key_name: "id_ed25519", role: "test",
@@ -40,6 +41,9 @@
   const [form, setForm] = useState<ServerFields>(server ? pick(server) : EMPTY);
   useEffect(() => { if (server) setForm(pick(server)); }, [server]);
   const set = <K extends keyof ServerFields>(k: K, v: ServerFields[K]) => setForm((f) => ({ ...f, [k]: v }));
+  // a saved server shows its check summary; its connection fields and images open on demand (a new one is open)
+  const [open, setOpen] = useState(!server);
+  const admin = useMe().data?.role === "admin";   // adding, saving and testing servers is admin-only in the API
 
   const save = useMutation({
     mutationFn: () => {
@@ -57,7 +61,7 @@
         task = await get<Task>(`/tasks/${task.id}`);
       }
       if (task.status === "failed") throw new Error(task.error ?? "check failed");
-      if (task.status !== "done") throw new Error("No answer from the worker — is the worker container running?");
+      if (task.status !== "done") throw new Error("No answer from the worker. Is the worker container running?");
       return task;
     },
     onSettled: () => qc.invalidateQueries({ queryKey: ["servers"] }),
@@ -66,7 +70,7 @@
   const images = (server?.last_check?.images ?? []).filter((i) => i.sglang);
   const fields: [keyof ServerFields, string, string?][] = [
     ["name", "Name"], ["host", "Host / IP"], ["ssh_port", "SSH port"], ["ssh_user", "SSH user"],
-    ["ssh_key_name", "SSH key file name", "File inside the worker's key folder"], ["allowed_gpus", "Allowed GPUs", "GPUs jobs may use, e.g. 0-7 or 0,1 — the utilization metric counts only these"],
+    ["ssh_key_name", "SSH key file name", "File inside the worker's key folder"], ["allowed_gpus", "Allowed GPUs", "GPUs jobs may use, e.g. 0-7 or 0,1. The utilization metric counts only these"],
     ["port_range", "SGLang port range", "Ports Prometheus already scrapes"], ["metrics_port", "Metrics port"],
     ["work_folder", "Work folder", "Only place cleanup may touch"], ["grafana_url", "Grafana dashboard link"],
   ];
@@ -81,16 +85,20 @@
           {server?.last_check && <Badge tone={server.last_check.ok ? "success" : "warning"} label={server.last_check.ok ? "Healthy" : "Needs attention"} />}
           <Spacer />
           {server && (
+            <Button onClick={() => setOpen((o) => !o)} aria-expanded={open}>{open ? "Hide settings" : admin ? "Edit settings" : "Show settings"}</Button>
+          )}
+          {server && admin && (
             <Button variant="outline" onClick={() => test.mutate()} disabled={test.isPending}
               startIcon={test.isPending ? <Spinner size={14} /> : undefined}>
               {test.isPending ? "Testing…" : "Test connection"}
             </Button>
           )}
         </Row>
-        {server && <div className="mb-16"><CheckSummary server={server} /></div>}
-        {test.isError && <Alert tone="error" className="mb-16">{(test.error as Error).message}</Alert>}
+        {server && <div className={open ? "mb-16" : undefined}><CheckSummary server={server} /></div>}
+        {test.isError && <Alert tone="error" className={open ? "mt-16 mb-16" : "mt-16"}>{(test.error as Error).message}</Alert>}
+        <Collapse open={open}>
 
-        <Grid gap={18}>
+        <Grid gap={18} aria-disabled={!admin || undefined} style={admin ? undefined : { pointerEvents: "none" }}>
           {fields.map(([k, label, hint]) => (
             <Col xs={12} sm={6} md={4} key={k}>
               <TextField label={label} value={String((form[k] as string | number | null) ?? "")} helperText={hint}
@@ -113,9 +121,9 @@
             {images.length === 0 ? (
               <p className="text-sm muted">Run “Test connection” to list the images.</p>
             ) : (
-              <div className="panel" style={{ overflow: "hidden" }}>
+              <div className="panel" style={admin ? { overflow: "hidden" } : { overflow: "hidden", pointerEvents: "none" }} aria-disabled={!admin || undefined}>
                 <Table dense>
-                  <thead><tr><th style={{ width: 70 }}>Default</th><th>Image</th><th>Size</th><th>Use for model family</th></tr></thead>
+                  <thead><tr><th style={{ width: 70 }}>Default</th><th>Image</th><th className="right">Size</th><th>Use for model family</th></tr></thead>
                   <tbody>
                     {images.map((img) => {
                       const family = Object.entries(form.image_map ?? {}).find(([, t]) => t === img.tag)?.[0] ?? "";
@@ -123,7 +131,7 @@
                         <tr key={img.tag}>
                           <td><Radio checked={form.default_image === img.tag} onChange={() => set("default_image", img.tag)} aria-label={`default image ${img.tag}`} /></td>
                           <td className="mono">{img.tag}</td>
-                          <td className="muted">{img.size}</td>
+                          <td className="muted right nowrap">{String(img.size ?? "").replace(/^([\d.]+)\s*([kKMGT]?B)$/, "$1 $2")}</td>
                           <td style={{ minWidth: 160 }}>
                             <TextField size="sm" placeholder="e.g. glm" value={family} onChange={(e) => {
                               const map = Object.fromEntries(Object.entries(form.image_map ?? {}).filter(([, t]) => t !== img.tag));
@@ -148,8 +156,11 @@
         )}
 
         {save.isError && <Alert tone="error" className="mt-16">{(save.error as Error).message}</Alert>}
-        <div className="divider" style={{ marginTop: 24 }} />
-        <Button variant="solid" onClick={() => save.mutate()} disabled={save.isPending}>{save.isPending ? "Saving…" : server ? "Save changes" : "Add server"}</Button>
+        {admin && <>
+          <div className="divider" style={{ marginTop: 24 }} />
+          <Button variant="solid" onClick={() => save.mutate()} disabled={save.isPending}>{save.isPending ? "Saving…" : server ? "Save changes" : "Add server"}</Button>
+        </>}
+        </Collapse>
       </CardBody>
     </Card>
   );
@@ -159,6 +170,7 @@
 
 function AutoCheckInterval() {
   const qc = useQueryClient();
+  const admin = useMe().data?.role === "admin";
   const { data } = useQuery({ queryKey: ["settings"], queryFn: () => get<AllSettings>("/settings") });
   const current = Number(data?.server_checks?.check_every_minutes ?? 2);
   const save = useMutation({
@@ -169,7 +181,7 @@
     <Card className="mb-16"><CardBody>
       <Row gap={20} wrap align="flex-end">
         <Select label="Check servers automatically every" value={String(current)} style={{ width: 260 }} fullWidth={false}
-          disabled={save.isPending} onChange={(e) => save.mutate(Number(e.target.value))}
+          disabled={save.isPending || !admin} onChange={(e) => save.mutate(Number(e.target.value))}
           options={CHECK_MINUTES.map((m) => ({ value: m, label: `${m} minutes` }))} />
         <p className="text-sm muted grow" style={{ flexBasis: 280, paddingBottom: 8 }}>
           Runs the same check as Test connection on every enabled server; the dashboard's GPU utilization updates by itself.
@@ -183,13 +195,14 @@
 export default function ServersPanel() {
   const { data, isLoading, error } = useQuery({ queryKey: ["servers"], queryFn: () => get<Server[]>("/settings/servers") });
   const [adding, setAdding] = useState(false);
+  const admin = useMe().data?.role === "admin";
   if (isLoading) return <Loading />;
   if (error) return <Alert tone="error">{(error as Error).message}</Alert>;
   return (
     <div>
       <AutoCheckInterval />
       {(data ?? []).map((s) => <ServerCard key={s.id} server={s} onSaved={() => undefined} />)}
-      {adding ? <ServerCard onSaved={() => setAdding(false)} /> : <Button variant="outline" onClick={() => setAdding(true)}>+ Add GPU server</Button>}
+      {adding ? <ServerCard onSaved={() => setAdding(false)} /> : admin && <Button variant="outline" onClick={() => setAdding(true)}>+ Add GPU server</Button>}
     </div>
   );
 }
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Settings/SettingsPage.tsx src/pages/Settings/SettingsPage.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Settings/SettingsPage.tsx	2026-12-09 08:35:56.127993015 +0000
+++ src/pages/Settings/SettingsPage.tsx	2026-12-09 08:43:22.296810600 +0000
@@ -7,6 +7,8 @@
 import { SECTIONS } from "./sections";
 import SectionForm from "./SectionForm";
 import ServersPanel from "./ServersPanel";
+import ReadingCheckPanel from "./ReadingCheckPanel";
+import { useMe } from "../../hooks/useAuth";
 
 export default function SettingsPage() {
   const [params] = useSearchParams();               // /settings?tab=agent opens a section directly
@@ -16,15 +18,20 @@
   });
   const { data, isLoading, error } = useQuery({ queryKey: ["settings"], queryFn: () => get<AllSettings>("/settings") });
   const section = SECTIONS.find((s) => s.key === tab);
+  const { data: me } = useMe();
 
   return (
     <div>
       <Tabs value={tab} onChange={setTab}
         items={[{ value: "servers", label: "GPU servers" }, ...SECTIONS.map((s) => ({ value: s.key, label: s.label }))]} />
+      {me && me.role !== "admin" && (
+        <Alert tone="info" className="mb-16">View only: only an admin can change settings or servers.</Alert>
+      )}
       {tab === "servers" && <ServersPanel />}
       {section && isLoading && <Loading />}
       {section && error && <Alert tone="error">{(error as Error).message}</Alert>}
       {section && data && <SectionForm def={section} data={data[section.key] ?? {}} />}
+      {tab === "agent" && <ReadingCheckPanel />}
       <p className="text-xs muted mt-16">
         Every change is saved with who and when; each job keeps a copy of the settings it used.
       </p>
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Settings/sections.ts src/pages/Settings/sections.ts
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Settings/sections.ts	2026-12-09 08:35:56.111993016 +0000
+++ src/pages/Settings/sections.ts	2026-12-09 08:37:03.860994400 +0000
@@ -36,11 +36,12 @@
       { key: "plateau_min_gain_pct", label: "Plateau: minimum gain (%)", type: "number" },
       { key: "plateau_window_trials", label: "Plateau window (trials)", type: "number" },
       { key: "trial_skip_below_pct_of_best", label: "Skip trial below (% of best)", type: "number" },
+      { key: "quick_screen", label: "Quick check first", type: "bool", hint: "A speed-search trial measures the other user counts only when it beats the best at the goal's user count (within measurement noise)" },
       { key: "max_hours", label: "Safety cap (hours)", type: "number" },
       { key: "max_trials", label: "Safety cap (trials)", type: "number" },
       { key: "stability_minutes", label: "Stability test (minutes)", type: "number" },
       { key: "default_goal", label: "Default goal", type: "select", options: [
-        { value: "tps_per_gpu", label: "Throughput — tok/s per GPU" }, { value: "ttft", label: "Lowest TTFT" }, { value: "tpot", label: "Lowest TPOT" }], hint: "Starting value on the Submit page; also used by jobs files and API calls that leave it out" },
+        { value: "tps_per_gpu", label: "Highest throughput (tok/s per GPU)" }, { value: "ttft", label: "Lowest TTFT p95 (time to first token)" }, { value: "tpot", label: "Lowest TPOT p95 (time per output token)" }], hint: "Starting value on the Submit page; also used by jobs files and API calls that leave it out" },
       { key: "default_concurrency", label: "Default target concurrency", type: "number", hint: "Starting value on the Submit page; also used by jobs files and API calls that leave it out" },
       { key: "concurrencies", label: "Benchmark concurrencies", type: "intlist", hint: "Comma separated, e.g. 1, 16, 64, 256" },
       { key: "default_workload", label: "Default workload", type: "select", options: [
@@ -63,6 +64,16 @@
     ],
   },
   {
+    key: "profile_checks", label: "Model profiles",
+    intro: "Every model profile is compared with Hugging Face, OpenRouter and SGLang's issues. Copied facts (a new prompt-file version, the OpenRouter provider count) are applied by themselves; a change to what the accuracy test sends waits for Accept or Keep current on the Models page. Jobs never wait for a check.",
+    fields: [
+      { key: "enabled", label: "Automatic profile checks", type: "bool" },
+      { key: "check_every_hours", label: "Check every", type: "select", options: [
+        { value: "6", label: "6 hours" }, { value: "12", label: "12 hours" }, { value: "24", label: "24 hours (daily)" }, { value: "48", label: "48 hours" }],
+        hint: "A check that could not reach a source is tried again after an hour." },
+    ],
+  },
+  {
     key: "utilization", label: "Utilization metrics",
     intro: "Weekly report metrics and their targets.",
     fields: [
@@ -70,10 +81,7 @@
       { key: "gpu_util_target_pct", label: "GPU utilization target (%)", type: "number" },
       { key: "models_validated_target_per_month", label: "Models validated target (per month)", type: "number" },
       { key: "job_completion_target_pct", label: "Job completion target (%)", type: "number" },
-      { key: "peak_tflops", label: "GPU peak TFLOPS per GPU (for MFU)", type: "tflops", hint: "Dense (not sparse) tensor TFLOPS from NVIDIA's data sheet. MFU uses the BF16 value; H100, H200 and A100 are known automatically — for B200 / B300 enter it here." },
-      { key: "daily_report_time", label: "Daily report time (KST)", type: "text" },
-      { key: "weekly_report_day", label: "Weekly report day", type: "select", options: [
-        { value: "monday", label: "Monday" }, { value: "friday", label: "Friday" }] },
+      { key: "peak_tflops", label: "GPU peak TFLOPS per GPU (for MFU)", type: "tflops", hint: "Dense (not sparse) tensor TFLOPS from NVIDIA's data sheet. MFU uses the BF16 value; H100, H200 and A100 are known automatically; for B200 / B300 enter it here." },
     ],
   },
   {
@@ -86,7 +94,6 @@
       { key: "temperature", label: "Temperature", type: "number" },
       { key: "seed", label: "Seed", type: "number" },
       { key: "few_shot_base_models", label: "Few-shot examples (base models)", type: "number" },
-      { key: "deterministic_inference", label: "Deterministic inference during evals", type: "bool" },
     ],
   },
 ];
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Trials/TrialDetailPage.tsx src/pages/Trials/TrialDetailPage.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/pages/Trials/TrialDetailPage.tsx	2026-12-09 08:35:56.164993015 +0000
+++ src/pages/Trials/TrialDetailPage.tsx	2026-12-09 08:50:13.218619000 +0000
@@ -8,13 +8,15 @@
 import {
   Area, AreaChart, CartesianGrid, LabelList, Line, LineChart, ResponsiveContainer, Tooltip, XAxis, YAxis,
 } from "recharts";
-import { get } from "../../api/client";
+import { ApiError, get } from "../../api/client";
+import AgentSource, { reasonWithoutUrl } from "../../components/common/AgentSource";
 import type { TrialDetail } from "../../api/jobs";
 import { SourceChip, StatusChip } from "../../components/common/Chips";
 import {
-  C, ChartLegend, ChartTitle, StatRow, StatTile, TipBox, pctChange, signed, useAxis, useFirstAnimation, type Tone,
+  C, ChartLegend, ChartTitle, StatRow, StatTile, TipBox, niceRange, yScale, pctChange, tickFormat, signed, timeTicks, useAxis,
+  useFirstAnimation, usersAxis, type Tone,
 } from "../../components/common/chartKit";
-import { accPct, dec, decText, ms, num } from "../../utils/format";
+import { copyText, accPct, dec, decText, ms, num } from "../../utils/format";
 import { AdviceLine, cardOf, pickAdvice, testThinking, useAgentRuns } from "../../components/agent/modelCard";
 import { LiveLine, ServerLog } from "../../components/common/ServerLog";
 
@@ -28,7 +30,8 @@
     refetchInterval: (q) => (q.state.data?.status === "running" ? 10000 : false),
   });
   if (isLoading) return <Loading />;
-  if (error || !t) return <Alert tone="error">{(error as Error)?.message ?? "Trial not found"}</Alert>;
+  // a 422 here means the address has no valid number (e.g. /trials/abc): for the reader that is "not found"
+  if (error || !t) return <Alert tone="error">{error && !(error instanceof ApiError && error.status === 422) ? (error as Error).message : "Trial not found"}</Alert>;
 
   const isStability = t.phase === "stability";
   const isSpeed = t.benches.length > 0;
@@ -47,6 +50,8 @@
             <SourceChip source={t.source} /><StatusChip status={t.status} />
           </Row>
           <p className="text-sm muted mt-4">{whatItDid(t)}</p>
+          {t.agent_source && <div className="mt-4"><span className="text-xs muted">Idea found by the recipe agent on:</span>
+            <AgentSource s={t.agent_source} maxWidth="none" /></div>}
           <LiveLine trial={t} />
           {t.failure_reason && <Alert tone="error" className="mt-12">{t.failure_reason}</Alert>}
         </CardBody>
@@ -125,14 +130,14 @@
 }
 
 function whatItDid(t: TrialDetail): string {
-  const r = t.planner_reason ?? "";
+  const r = reasonWithoutUrl(t.planner_reason, t.agent_source);
   if (t.phase === "stability") {
     const m = /(\d+)-min stability test of trial (\d+)/.exec(r);
-    const users = /@ c(\d+)/.exec(String(t.stability?.["Duration"] ?? ""))?.[1] ?? t.series[0]?.concurrency ?? 64;
+    const users = /(?:@ c|at )(\d+)/.exec(String(t.stability?.["Duration"] ?? ""))?.[1] ?? t.series[0]?.concurrency ?? 64;
     if (m) return `${m[1]} minutes at ${users} users on the winning config (trial ${m[2]}), then the final full GSM8K.`;
   }
-  if (t.phase === "retest") return `${r} — the same config launched again, to check its speed number is real.`;
-  if (t.phase === "baseline") return `${r} — the reference accuracy every faster config is compared with.`;
+  if (t.phase === "retest") return `${r}: the same config launched again, to check its speed number is real.`;
+  if (t.phase === "baseline") return `${r}: the reference accuracy every faster config is compared with.`;
   return r;
 }
 
@@ -227,14 +232,15 @@
   const pts = raw.map((p, i) => ({ ...p, s: showAvg && i < k + (k === 1 ? 1 : 0) ? start : null,
                                     e: showAvg && i >= raw.length - k - (k === 1 ? 1 : 0) ? end : null }));
   const vals = pts.map((p) => p.v);
-  const lo = Math.min(...vals), hi = Math.max(...vals), pad = Math.max((hi - lo) * 0.25, hi * 0.03);
-  const domain = [Math.max(0, Math.floor((lo - pad) / 50) * 50), Math.ceil((hi + pad) / 50) * 50];
+  // 4 equal round steps around the data, never uneven marks
+  const yAxis = niceRange(Math.min(...vals), Math.max(...vals));
   const isMem = strip?.metric === "gpu_mem_used_gb";
   const stripPts = (strip?.points ?? []).map(([sec, v]) => ({ sec, v }));
   const stripTop = isMem ? Math.max(1, Math.ceil(Math.max(...stripPts.map((p) => p.v), 0) * 1.15 / 10) * 10) : 100;
   const maxSec = Math.max(...pts.map((p) => p.sec), ...stripPts.map((p) => p.sec), 0);
-  const xProps = { dataKey: "sec", type: "number" as const, domain: [0, maxSec], tickFormatter: mmss, tick: ax.tick,
-                   axisLine: false, tickLine: false };
+  const ticks = timeTicks(maxSec);   // even time marks (every 30 s, 1, 2, 5 … min): no odd last mark
+  const xProps = { dataKey: "sec", type: "number" as const, domain: [0, Math.max(maxSec, ticks[ticks.length - 1] ?? 0)],
+                   ticks, tickFormatter: mmss, tick: ax.tick, axisLine: false, tickLine: false };
   const sub = showAvg
     ? <>tok/s per GPU, measured every {mmssWords(series.interval_s)}. Dashed lines = average of the first and last {winMin > 0 ? `${winMin} minute${winMin === 1 ? "" : "s"}` : "readings"}{start && end
         ? <> ({num(start)} → {num(end)}, <b>{signed(pctChange(end, start))}%</b>)</> : null}; close together means no slowdown.</>
@@ -249,7 +255,8 @@
         <LineChart data={pts} margin={{ top: 16, right: 16, bottom: 0, left: 4 }} syncId={`t${series.metric}`}>
           <CartesianGrid {...ax.grid} />
           <XAxis {...xProps} hide={!!strip} />
-          <YAxis domain={domain} tick={ax.tick} axisLine={false} tickLine={false} width={56} tickFormatter={(v: number) => num(v)} />
+          <YAxis domain={yAxis.domain} ticks={yAxis.ticks} interval={0} tick={ax.tick} axisLine={false} tickLine={false} width={56}
+                 tickFormatter={tickFormat(yAxis.ticks)} />
           <Tooltip cursor={{ stroke: ax.c.grid }} content={({ active, payload }) => {
             const p = active && payload?.length ? (payload[0].payload as { sec: number; v: number }) : null;
             return p ? <TipBox title={`at ${mmss(p.sec)}`} lines={[`${num(p.v)} tok/s per GPU`,
@@ -296,9 +303,9 @@
   const rows = t.benches.map((b) => ({ users: b.concurrency, tps: b.tps_per_gpu, ttft: b.ttft_ms?.p95 ?? null, tpot: b.tpot_ms?.p95 ?? null }));
   const hasAccept = t.benches.some((b) => b.accept_length !== null && b.accept_length !== undefined);
   const charts = [
-    { key: "tps", title: "Throughput", sub: "tok/s per GPU — higher is better", color: C.blue, fmt: (v: number) => num(v) },
-    { key: "ttft", title: "Time to first token (p95)", sub: "ms — lower is better", color: C.orange, fmt: (v: number) => num(v) },
-    { key: "tpot", title: "Time per output token (p95)", sub: "ms — lower is better", color: C.violet, fmt: (v: number) => dec(v) },
+    { key: "tps", title: "Throughput (tok/s per GPU)", sub: "higher is better", color: C.blue, fmt: (v: number) => num(v) },
+    { key: "ttft", title: "Time to first token (TTFT, p95)", sub: "ms, lower is better", color: C.orange, fmt: (v: number) => dec(v) },
+    { key: "tpot", title: "Time per output token (TPOT, p95)", sub: "ms, lower is better", color: C.violet, fmt: (v: number) => dec(v) },
   ] as const;
   return (
     <>
@@ -310,12 +317,13 @@
               <ResponsiveContainer width="100%" height={200}>
                 <LineChart data={rows} margin={{ top: 18, right: 14, bottom: 0, left: 0 }}>
                   <CartesianGrid {...ax.grid} />
-                  <XAxis dataKey="users" tick={ax.tick} axisLine={false} tickLine={false} tickFormatter={(v) => `${v}`} />
-                  <YAxis tick={ax.tick} axisLine={false} tickLine={false} width={48} tickFormatter={(v: number) => num(v)} />
+                  <XAxis {...usersAxis(ax.tick)} />
+                  <YAxis tick={ax.tick} axisLine={false} tickLine={false} width={52}
+                         {...yScale(Math.max(0, ...rows.map((r) => Number(r[c.key] ?? 0))))} />
                   <Tooltip cursor={{ stroke: ax.c.grid }} content={({ active, payload }) => {
                     const p = active && payload?.length ? (payload[0].payload as Record<string, number>) : null;
                     return p ? <TipBox title={`${p.users} users at once`} lines={[`throughput ${num(p.tps)} tok/s per GPU`,
-                      `TTFT p95 ${num(p.ttft)} ms`, `TPOT p95 ${dec(p.tpot)} ms`]} /> : null;
+                      `TTFT p95 ${dec(p.ttft)} ms`, ...(p.tpot != null ? [`TPOT p95 ${dec(p.tpot)} ms`] : [])]} /> : null;
                   }} />
                   <Line type="monotone" dataKey={c.key} stroke={c.color} strokeWidth={2} connectNulls
                         dot={{ r: 4, fill: c.color, stroke: ax.c.surface, strokeWidth: 2 }}
@@ -440,7 +448,7 @@
     <Card className="h100"><CardBody>
       <CardHeader title="Launch command" right={command && (
         <Button size="sm" variant="outline" startIcon={copied ? <CheckIcon size={14} /> : <CopyIcon size={14} />} onClick={() => {
-          navigator.clipboard?.writeText(command).then(() => { setCopied(true); setTimeout(() => setCopied(false), 1500); });
+          void copyText(command).then((ok) => { if (ok) { setCopied(true); setTimeout(() => setCopied(false), 1500); } });
         }}>{copied ? "Copied" : "Copy full command"}</Button>
       )} />
       <pre className="codebox dark" style={{ wordBreak: "break-all" }}>
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/styles/models.css src/styles/models.css
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/styles/models.css	1970-01-01 00:00:00.000000000 +0000
+++ src/styles/models.css	2026-12-09 08:49:13.738673300 +0000
@@ -0,0 +1,104 @@
+/* Pieces brought over from the latest Model Eval code (Models page, diffs, dialogs, agent sources),
+   drawn with the app's own tokens so they follow light and dark mode. */
+
+/* dialog */
+.dialog-wrap { position: fixed; inset: 0; z-index: 1300; display: grid; place-items: center; padding: 16px; }
+.dialog-backdrop { position: absolute; inset: 0; background: rgba(10, 12, 20, 0.45); backdrop-filter: blur(2px); animation: fadeIn .15s ease; }
+.dialog {
+  position: relative; width: 100%; background: var(--surface); color: var(--text);
+  border: 1px solid var(--border); border-radius: var(--radius-lg); box-shadow: var(--shadow-lift, 0 20px 50px rgba(0,0,0,.25));
+  max-height: calc(100vh - 32px); overflow: auto; animation: dialogIn .18s var(--ease, ease);
+}
+.dialog-title { font-weight: 700; font-size: 16px; padding: 18px 20px 6px; }
+.dialog-body { padding: 6px 20px 14px; font-size: 13px; }
+.dialog-actions { display: flex; justify-content: flex-end; gap: 8px; padding: 10px 20px 16px; }
+@keyframes dialogIn { from { opacity: 0; transform: translateY(8px) scale(.98); } to { opacity: 1; transform: none; } }
+@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
+
+/* unified diff */
+.diffview {
+  margin: 8px 0 0; padding: 8px; overflow: auto; background: var(--surface-2); border: 1px solid var(--border);
+  border-radius: var(--radius-sm); font-family: var(--mono); font-size: 12px; line-height: 1.5;
+}
+.diffview > span { display: block; padding: 0 4px; white-space: pre-wrap; word-break: break-all; color: var(--text); }
+.diffview .dv-add { background: var(--success-soft); color: var(--success); }
+.diffview .dv-del { background: var(--error-soft); color: var(--error); }
+.diffview .dv-head { color: var(--text-3); }
+
+/* agent source under a chip */
+.agent-src { margin-top: 4px; }
+
+/* top bar time zone */
+.ph-tz { align-self: center; }
+
+/* Models page */
+.md-tabs { display: flex; align-items: center; gap: 12px; flex-wrap: wrap; margin-bottom: 16px; }
+.md-tabs .tabs { margin-bottom: 0; }
+.md-checked { margin-left: auto; display: inline-flex; align-items: center; gap: 6px; }
+.md-intro { max-width: 900px; margin: 0 0 14px; }
+.md-card { padding: 16px; margin-bottom: 12px; }
+.md-ctitle { display: flex; align-items: center; gap: 8px; margin-bottom: 10px; color: var(--text-2); }
+.md-ctitle b { color: var(--text); font-size: 13px; font-weight: 650; }
+.md-ctitle .md-right { margin-left: auto; }
+.md-kv { display: grid; grid-template-columns: 136px minmax(0, 1fr); gap: 6px 12px; font-size: 12.5px; }
+.md-kv > .k { color: var(--text-3); }
+.md-kv > .v { min-width: 0; overflow-wrap: anywhere; }
+.md-kv ul { margin: 0; padding-left: 16px; }
+.md-grid2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); column-gap: 12px; }
+
+.md-list { padding: 6px; margin-bottom: 16px; }
+.md-lrow { display: grid; grid-template-columns: minmax(0, 1.7fr) 110px minmax(0, 1.3fr); gap: 10px; align-items: center; padding: 8px 10px; border-radius: var(--radius-sm); }
+.md-lhead { font-size: 11px; color: var(--text-3); padding-top: 4px; padding-bottom: 4px; }
+.md-lrow.is-btn { cursor: pointer; transition: background .12s; }
+.md-lrow.is-btn:hover { background: var(--hover); }
+.md-lrow.is-sel, .md-lrow.is-sel:hover { background: var(--primary-soft); }
+.md-state { display: flex; align-items: center; gap: 6px; font-size: 12.5px; min-width: 0; color: var(--text-3); }
+.md-state.is-error { color: var(--error); }
+.md-state.is-primary { color: var(--primary); }
+.md-state .icon.ok { color: var(--success); }
+
+.md-decision { border-color: var(--error-line); }
+.md-decision-grid { display: grid; grid-template-columns: auto auto minmax(0, 1fr); gap: 6px 14px; margin-top: 8px; font-size: 12.5px; align-items: baseline; }
+.md-before { font-family: var(--mono); color: var(--text-3); text-decoration: line-through; overflow-wrap: anywhere; }
+.md-after { font-family: var(--mono); overflow-wrap: anywhere; }
+
+.md-change { display: grid; grid-template-columns: 20px minmax(0, 1fr); gap: 10px; padding: 8px 12px; margin-bottom: 6px; border-radius: var(--radius-sm); }
+.md-change.is-hl { background: var(--primary-soft); padding-top: 10px; padding-bottom: 10px; }
+.md-change .md-ico { color: var(--text-3); padding-top: 2px; }
+.md-change.is-hl .md-ico { color: var(--primary); }
+.md-change-meta { margin-left: auto; font-size: 11px; color: var(--text-3); }
+
+.md-verify { display: grid; grid-template-columns: 18px minmax(0, 1fr); gap: 8px; padding: 4px 0; font-size: 12.5px; color: var(--text-2); }
+.md-verify .icon { color: var(--text-3); margin-top: 1px; }
+
+/* recipes: expandable rows with every launch setting */
+.rc-row { cursor: pointer; }
+.rc-row.is-open > td { border-bottom-color: transparent; }
+.rc-detail > td { background: var(--surface-2); }
+.rc-cell { border: 1px solid var(--border); border-radius: var(--radius); padding: 10px; margin-bottom: 8px; background: var(--surface); }
+.rc-cell pre { margin: 8px 0 0; }
+.rc-img { display: flex; gap: 8px; align-items: center; }
+.rc-img .k { width: 60px; color: var(--text-3); font-size: 12px; }
+
+.mono-sm { font-family: var(--mono); font-size: 12px; word-break: break-word; }
+.tr-top > td { vertical-align: top; }
+.is-dim { opacity: .6; }
+
+/* Settings → reading test rows */
+.rc-case { display: flex; align-items: center; gap: 8px; width: 100%; padding: 9px 12px; background: none; border: 0;
+  color: inherit; font: inherit; cursor: pointer; }
+.rc-case:hover { background: var(--hover); }
+.c-warning { color: var(--warning); }
+
+/* GPU colour legend (dashboard) */
+.gpu-legend { display: inline-flex; flex-wrap: wrap; gap: 4px 14px; align-items: center; font-size: 12px; color: var(--text-3); }
+.gpu-legend-i { display: inline-flex; align-items: center; gap: 6px; }
+
+/* dashboard: things that need a person */
+.attn { margin-bottom: 16px; }
+.attn-line { padding: 1px 0; }
+.attn-ok { display: flex; align-items: center; gap: 6px; color: var(--success); margin-bottom: 14px; font-size: 13px; }
+
+/* job header facts */
+.job-facts { display: flex; flex-wrap: wrap; column-gap: 24px; row-gap: 6px; margin: 6px 0 4px; max-width: 100%; }
+.job-facts > div { max-width: 100%; }
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/ui/icons.tsx src/ui/icons.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/ui/icons.tsx	2026-12-09 08:35:55.900993021 +0000
+++ src/ui/icons.tsx	2026-12-09 08:39:51.802820600 +0000
@@ -75,3 +75,10 @@
 export const SparkleIcon = make(<><path d="M12 3.5 13.8 9a2 2 0 0 0 1.2 1.2l5.5 1.8-5.5 1.8a2 2 0 0 0-1.2 1.2L12 20.5 10.2 15A2 2 0 0 0 9 13.8L3.5 12 9 10.2A2 2 0 0 0 10.2 9L12 3.5Z" /></>);
 export const ShieldIcon = make(<><path d="M12 3 4.5 6v5.5c0 4.5 3.2 8.3 7.5 9.5 4.3-1.2 7.5-5 7.5-9.5V6L12 3Z" /><path d="m9 12 2.2 2.2L15.5 10" /></>);
 export const ClockIcon = make(<><circle cx="12" cy="12" r="8.5" /><path d="M12 7.5V12l3 2" /></>);
+export const RefreshIcon = make(<><path d="M19.5 12a7.5 7.5 0 1 1-2.2-5.3" /><path d="M19.5 4.5v4h-4" /></>);
+export const CloudOffIcon = make(<><path d="M7 18.5h10a4 4 0 0 0 1.3-7.8A6 6 0 0 0 9 7.6" /><path d="M6.2 9.5A4.5 4.5 0 0 0 7 18.5" /><path d="M3.5 3.5l17 17" /></>);
+export const GlobeIcon = make(<><circle cx="12" cy="12" r="8.5" /><path d="M3.5 12h17" /><path d="M12 3.5c2.4 2.4 3.5 5.3 3.5 8.5s-1.1 6.1-3.5 8.5c-2.4-2.4-3.5-5.3-3.5-8.5s1.1-6.1 3.5-8.5z" /></>);
+export const BugIcon = make(<><rect x="7.5" y="8" width="9" height="12" rx="4.5" /><path d="M9.5 8V6.5a2.5 2.5 0 0 1 5 0V8" /><path d="M3.5 13h4M16.5 13h4M4.5 8.5l3 1.5M19.5 8.5l-3 1.5M4.5 18.5l3-1.5M19.5 18.5l-3-1.5M12 11v9" /></>);
+export const TargetIcon = make(<><circle cx="12" cy="12" r="8.5" /><circle cx="12" cy="12" r="4.5" /><circle cx="12" cy="12" r="1" fill="currentColor" /></>);
+export const CircleIcon = make(<circle cx="12" cy="12" r="8" />);
+export const TrashIcon = make(<><path d="M4.5 7h15" /><path d="M9.5 7V5a1.5 1.5 0 0 1 1.5-1.5h2A1.5 1.5 0 0 1 14.5 5v2" /><path d="M6.5 7l.8 12a1.5 1.5 0 0 0 1.5 1.4h6.4a1.5 1.5 0 0 0 1.5-1.4l.8-12" /></>);
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/ui/index.tsx src/ui/index.tsx
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/ui/index.tsx	2026-12-09 08:35:55.928993020 +0000
+++ src/ui/index.tsx	2026-12-09 08:39:51.831942700 +0000
@@ -395,3 +395,27 @@
   );
 }
 
+
+/** A centred modal with a title, body and action buttons; Escape or a click outside closes it. */
+export function Dialog({ open, onClose, title, children, actions, width = 560 }: {
+  open: boolean; onClose: () => void; title?: ReactNode; children: ReactNode; actions?: ReactNode; width?: number;
+}) {
+  useEffect(() => {
+    if (!open) return;
+    const k = (e: KeyboardEvent) => e.key === "Escape" && onClose();
+    window.addEventListener("keydown", k);
+    return () => window.removeEventListener("keydown", k);
+  }, [open, onClose]);
+  if (!open) return null;
+  return createPortal(
+    <div className="dialog-wrap">
+      <div className="dialog-backdrop" onClick={onClose} />
+      <div className="dialog" role="dialog" aria-modal="true" style={{ maxWidth: width }}>
+        {title && <div className="dialog-title">{title}</div>}
+        <div className="dialog-body">{children}</div>
+        {actions && <div className="dialog-actions">{actions}</div>}
+      </div>
+    </div>,
+    document.body,
+  );
+}
diff -ruN /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/utils/format.ts src/utils/format.ts
--- /sessions/rcw-01aj7pzmp1wqhrufe6vpmghd/backup-src/utils/format.ts	2026-12-09 08:35:55.946993020 +0000
+++ src/utils/format.ts	2026-12-09 08:36:55.953977400 +0000
@@ -19,9 +19,10 @@
   return `${s !== "0.0" && !s.startsWith("-") ? "+" : ""}${s}%p`;
 };
 
-/** A GSM8K difference that says which check it came from: a 200-question quick screen swings a few %p. */
+/** A GSM8K difference that says which check it came from: a 200-question quick screen swings a few %p,
+ *  the full test set does not, so both are named. */
 export const ppCheck = (v: number | null | undefined, mode: string | null | undefined) =>
-  v === null || v === undefined ? "—" : mode === "quick" ? `${pp(v)} (quick)` : pp(v);
+  v === null || v === undefined ? "—" : mode === "quick" || mode === "full" ? `${pp(v)} (${mode})` : pp(v);
 
 /** An accuracy with the same rule: 91.5%, 87.46%. */
 export const accPct = (v: number | null | undefined) =>
@@ -37,19 +38,53 @@
 
 export const pct = (v: number | null | undefined, digits = 0) => (v === null || v === undefined ? "—" : `${v.toFixed(digits)}%`);
 
-export const ms = (v: number | null | undefined) => (v === null || v === undefined ? "—" : `${Math.round(v).toLocaleString("en-US")} ms`);
+/** A latency without its unit, with the same precision everywhere: 5.54 · 10.1 · 673 · 2,087. Sub-10 ms values
+ *  (TPOT, ITL) keep two decimals, so small differences between configs stay visible. */
+export const msNum = (v: number | null | undefined) => {
+  if (v === null || v === undefined || Number.isNaN(v)) return "—";
+  const a = Math.abs(v);
+  return a < 10 ? v.toFixed(2) : a < 100 ? v.toFixed(1) : Math.round(v).toLocaleString("en-US");
+};
+export const ms = (v: number | null | undefined) => (v === null || v === undefined || Number.isNaN(v) ? "—" : `${msNum(v)} ms`);
+
+/** Every time on screen is shown in the servers' zone (REPORT_TIMEZONE, Asia/Seoul), not the viewer's own zone,
+ * so a time reads the same in every office and matches the daily reports and server logs. main.tsx sets it from
+ * /api/health before the first render. */
+let timeZone = "Asia/Seoul";
+export function setTimeZone(zone: string | null | undefined) {
+  if (!zone) return;
+  try {
+    new Intl.DateTimeFormat("en-GB", { timeZone: zone });   // throws on an unknown zone: keep the old one
+    timeZone = zone;
+  } catch { /* keep the default */ }
+}
+/** "Asia/Seoul (GMT+9)" for the top bar. */
+export function timeZoneLabel(): string {
+  const off = new Intl.DateTimeFormat("en-GB", { timeZone, timeZoneName: "short" }).formatToParts(new Date())
+    .find((p) => p.type === "timeZoneName")?.value;
+  return off && off !== timeZone ? `${timeZone} (${off})` : timeZone;
+}
 
 export const dateTime = (v: string | null | undefined) =>
-  v ? new Date(v).toLocaleString("en-GB", { year: "numeric", month: "2-digit", day: "2-digit", hour: "2-digit", minute: "2-digit" }) : "—";
+  v ? new Date(v).toLocaleString("en-GB", { timeZone, year: "numeric", month: "2-digit", day: "2-digit", hour: "2-digit", minute: "2-digit" }) : "—";
 
 /** dd/mm/yyyy, like dateTime. A plain "2026-11-30" is a calendar day: shown as is, never shifted by time zone. */
 export const dateOnly = (v: string | null | undefined) => {
   if (!v) return "—";
   const d = /^(\d{4})-(\d{2})-(\d{2})$/.exec(v);
   return d ? `${d[3]}/${d[2]}/${d[1]}`
-    : new Date(v).toLocaleDateString("en-GB", { year: "numeric", month: "2-digit", day: "2-digit" });
+    : new Date(v).toLocaleDateString("en-GB", { timeZone, year: "numeric", month: "2-digit", day: "2-digit" });
 };
 
+/** A length in seconds, rounded for reading: "8 min", "2 h 40 min", "1 day 3 h". */
+export function secs(s: number): string {
+  const mins = Math.max(1, Math.round(s / 60));
+  if (mins < 60) return `${mins} min`;
+  const h = Math.floor(mins / 60);
+  if (h < 24) return `${h} h${mins % 60 ? ` ${mins % 60} min` : ""}`;
+  return `${Math.floor(h / 24)} day${h >= 48 ? "s" : ""}${h % 24 ? ` ${h % 24} h` : ""}`;
+}
+
 export function duration(start: string | null | undefined, end?: string | null) {
   if (!start) return "—";
   const s = new Date(start).getTime();
@@ -72,6 +107,59 @@
   speculative_settings: "Speculative", memory: "Memory", kernels: "Kernels", small_flags: "Small flags",
 };
 
-export const GOAL_LABEL: Record<string, string> = { tps_per_gpu: "tok/s per GPU", ttft: "lowest TTFT", tpot: "lowest TPOT" };
-export const goalText = (g: { metric?: string; concurrency?: number } | null | undefined) =>
-  g ? `${GOAL_LABEL[g.metric ?? "tps_per_gpu"] ?? g.metric} @ c${g.concurrency ?? 64}` : "—";
+/** One name per metric everywhere (tables, tiles, charts, menus, reports):
+ *  throughput "tok/s per GPU" · "TTFT p95" (time to first token) · "TPOT p95" (time per output token) ·
+ *  load "64 users" (requests at the same time) · "Cut-off answers". */
+export const GOAL_LABEL: Record<string, string> = { tps_per_gpu: "highest tok/s per GPU", ttft: "lowest TTFT p95", tpot: "lowest TPOT p95" };
+export const goalText = (g: { metric?: string; concurrency?: number; ttft_p95_ms?: number | null; tpot_p95_ms?: number | null } | null | undefined) => {
+  if (!g) return "—";
+  const limits = [g.ttft_p95_ms ? `TTFT p95 ≤ ${g.ttft_p95_ms.toLocaleString()} ms` : "", g.tpot_p95_ms ? `TPOT p95 ≤ ${g.tpot_p95_ms.toLocaleString()} ms` : ""].filter(Boolean);
+  return `${GOAL_LABEL[g.metric ?? "tps_per_gpu"] ?? g.metric} at ${g.concurrency ?? 64} users${limits.length ? `, limits ${limits.join(" and ")}` : ""}`;
+};
+
+const WORKLOADS: Record<string, [number, number]> = { "random-8k-1k": [8192, 1024], "chat-1k-1k": [1024, 1024], "reasoning-1k-8k": [1024, 8192] };
+
+/** "random-8k-1k" / "custom-2000-300" → "8,192 in / 1,024 out tokens" */
+export const workloadText = (w: string | null | undefined) => {
+  const m = /^custom-(\d+)-(\d+)$/.exec(w ?? "");
+  const io = m ? [Number(m[1]), Number(m[2])] : WORKLOADS[w ?? "random-8k-1k"];
+  return io ? `${io[0].toLocaleString()} in / ${io[1].toLocaleString()} out tokens${m ? " (custom)" : ""}` : (w ?? "");
+};
+
+/** "14:05:09" in the app's time zone, for "Updated at …". */
+export const clockTime = (ms: number) =>
+  new Date(ms).toLocaleTimeString("en-GB", { timeZone, hour: "2-digit", minute: "2-digit", second: "2-digit" });
+
+/** "8 Dec 09:00": short date and time for check results. */
+export const shortDateTime = (v: string | null | undefined) =>
+  v ? new Date(v).toLocaleString("en-GB", { timeZone, day: "numeric", month: "short", hour: "2-digit", minute: "2-digit" }) : "—";
+
+/** Copy text; also works on a plain-http page, where navigator.clipboard is not available. */
+export async function copyText(text: string): Promise<boolean> {
+  try {
+    if (navigator.clipboard && window.isSecureContext) {
+      await navigator.clipboard.writeText(text);
+      return true;
+    }
+  } catch { /* fall through to the old way */ }
+  // inside a dialog the textarea must sit in the dialog, or its focus trap takes the focus back and nothing is copied
+  const host = (document.activeElement?.closest('[role="dialog"]') as HTMLElement | null) ?? document.body;
+  const ta = document.createElement("textarea");
+  ta.value = text;
+  ta.setAttribute("readonly", "");
+  ta.style.position = "fixed";
+  ta.style.top = "0";
+  ta.style.left = "0";
+  ta.style.opacity = "0";
+  host.appendChild(ta);
+  ta.focus();
+  ta.select();
+  let ok = false;
+  try {
+    ok = document.execCommand("copy");
+  } catch {
+    ok = false;
+  }
+  host.removeChild(ta);
+  return ok;
+}
