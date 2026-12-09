Model Eval frontend — v14: show full URLs for all external links
Changed files: 11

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

