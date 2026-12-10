Model Eval frontend: Dashboard redesign (v17: v16 + calmer 'things need you' bar, moved below the week's numbers and closed by default)
Changed files (full code). NEW = new file.

  - frontend/src/pages/Dashboard/DashboardPage.tsx
  - frontend/src/components/dashboard/ServerBand.tsx   (NEW)
  - frontend/src/components/dashboard/MiniCharts.tsx   (NEW)
  - frontend/src/styles/dashboard.css   (NEW)
  - frontend/src/main.tsx

================================================================================
FILE: frontend/src/pages/Dashboard/DashboardPage.tsx
================================================================================
// The first page: is anything wrong · how this week is going · what is running and next · what each server is doing ·
// the latest results.
import { useState, type ReactNode } from "react";
import { useNavigate } from "react-router-dom";
import { useQuery } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, CardBody, CardHeader, Empty, Link, Table, Tooltip, cx } from "../../ui";
import {
  AddCircleIcon, ArrowRightIcon, BoltIcon, BookIcon, CheckCircleIcon, ChevronRightIcon, ClockIcon, DocumentIcon, DownloadIcon, ErrorIcon,
  GaugeIcon, InsightsIcon, LayersIcon, ListIcon, MemoryIcon, PlayCircleIcon, RefreshIcon, ServerIcon, TrophyIcon,
  VerifiedIcon, WarningIcon,
} from "../../ui/icons";
import { useMe } from "../../hooks/useAuth";
import { get } from "../../api/client";
import type { Job, JobDetail, MetricsSummary, MetricsTrends, Recipe, Report } from "../../api/jobs";
import type { ProfileList, ProfileSummary } from "../../api/profiles";
import type { Server, SettingsSection } from "../../api/types";
import { StatusChip, VerdictChip } from "../../components/common/Chips";
import JobStepper from "../../components/common/JobStepper";
import StaleJobWarning, { isStale } from "../../components/common/StaleJobWarning";
import BestSoFarChart, { bestSoFarPoints, metricText } from "../../components/common/BestSoFarChart";
import BestResult from "../../components/common/BestResult";
import { StatRow, StatTile, type Tone } from "../../components/common/chartKit";
import { GpuLegend, allowedSet, viewOf } from "../../components/common/GpuTiles";
import ServerBand, { LOW_DISK_TB, bandOrder } from "../../components/dashboard/ServerBand";
import { clockTime, dateOnly, duration, num, ppCheck, secs } from "../../utils/format";

const ACTIVE = ["running", "preparing"];
const DAY_MS = 24 * 3600_000;
const IDLE_ALERT_MIN = 60;

export interface Attention { key: string; text: string; to: string; kind?: string; server?: string; since?: string }

// Most serious first: a broken server or a stuck job before a reminder.
const RANK = ["bad", "stale", "end", "disk", "idle", "old", "prof", "drafts"];
export const SHOWN = 3;

/** Everything that needs a person, one line each. Empty when all is well. */
export function attentionItems(jobs: Job[], servers: Server[], drafts: number, everyMin: number, now: number,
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
export function tidy(items: Attention[]): Attention[] {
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

// ---------------------------------------------------------------- things that need a person

type Sev = "error" | "warning" | "info";
const KIND: Record<string, { sev: Sev; label: string; icon: ReactNode }> = {
  bad: { sev: "error", label: "Server", icon: <ServerIcon size={15} /> },
  stale: { sev: "error", label: "Stuck job", icon: <ClockIcon size={15} /> },
  end: { sev: "error", label: "Job ended", icon: <ErrorIcon size={15} /> },
  disk: { sev: "warning", label: "Disk", icon: <LayersIcon size={15} /> },
  idle: { sev: "warning", label: "Idle GPUs", icon: <MemoryIcon size={15} /> },
  old: { sev: "info", label: "Not checked", icon: <RefreshIcon size={15} /> },
  prof: { sev: "info", label: "Profile", icon: <BookIcon size={15} /> },
  drafts: { sev: "info", label: "Recipes", icon: <DocumentIcon size={15} /> },
};
const kindOf = (i: Attention) => KIND[i.kind ?? ""] ?? { sev: "info" as Sev, label: "Note", icon: <WarningIcon size={15} /> };

/** A calm, collapsed bar: how many things need a person and the most serious one in a line. It opens into the
 *  full list on a click, so the page does not greet everyone with a wall of red. */
function AttentionPanel({ items, loading, partial }: { items: Attention[]; loading: boolean; partial: boolean }) {
  const [open, setOpen] = useState(false);
  const [all, setAll] = useState(false);
  if (loading) return null;
  if (!items.length && partial) return null;   // jobs or servers did not load: "all good" would be a guess
  if (!items.length) {
    return (
      <div className="attn-ok">
        <span className="attn-ok-ico"><CheckCircleIcon size={15} /></span>
        <span><b>All good.</b> Nothing needs you right now.</span>
      </div>
    );
  }
  const count = (s: Sev) => items.filter((i) => kindOf(i).sev === s).length;
  const urgent = count("error"), warn = count("warning"), info = count("info");
  const top: Sev = urgent ? "error" : warn ? "warning" : "info";
  const shown = all ? items : items.slice(0, SHOWN);
  return (
    <section className={cx("attn-panel", `sev-${top}`, open && "is-open")} aria-label="Things that need you">
      <button type="button" className="attn-head" onClick={() => setOpen(!open)} aria-expanded={open}>
        <span className="attn-head-ico"><WarningIcon size={16} /></span>
        <span className="attn-head-text">
          <span className="attn-title">{items.length} thing{items.length === 1 ? " needs" : "s need"} your attention</span>
          {!open && <span className="attn-sub">{items[0].text}</span>}
        </span>
        <span className="attn-counts">
          {urgent > 0 && <span className="attn-count sev-error"><i />{urgent} urgent</span>}
          {warn > 0 && <span className="attn-count sev-warning"><i />{warn} warning{warn === 1 ? "" : "s"}</span>}
          {info > 0 && <span className="attn-count sev-info"><i />{info} to review</span>}
        </span>
        <span className="attn-toggle">{open ? "Hide" : "Review"}<ChevronRightIcon size={15} className="attn-chev" /></span>
      </button>
      {open && (
        <div className="attn-body">
          <ul className="attn-list">
            {shown.map((i) => {
              const k = kindOf(i);
              return (
                <li key={i.key} className={cx("attn-item", `sev-${k.sev}`)}>
                  <span className="attn-ico">{k.icon}</span>
                  <span className="attn-kind">{k.label}</span>
                  <span className="attn-text">{i.text}</span>
                  <Link to={i.to} className="attn-open">Open <ArrowRightIcon size={13} /></Link>
                </li>
              );
            })}
          </ul>
          {items.length > SHOWN && (
            <button type="button" className="attn-more" onClick={() => setAll(!all)}>
              {all ? "Show fewer" : `Show ${items.length - SHOWN} more`}
            </button>
          )}
        </div>
      )}
    </section>
  );
}

// ---------------------------------------------------------------- this week

type Week = MetricsTrends["weekly"][number];

const tone = (v: number | null | undefined, target: number, below: Tone = "warn"): Tone =>
  v === null || v === undefined ? "neutral" : v >= target ? "good" : below;
const vsTarget = (v: number | null | undefined, target: number, unit = "") =>
  `target ${target}${unit}${v === null || v === undefined ? "" : v >= target ? " · on target" : " · below"}`;

/** "▲ 5.5 pts" against last week: green / amber when the number has a target, grey when it has none. */
function Delta({ v, last, unit = "", judged }: { v: number | null | undefined; last: number | null | undefined; unit?: string; judged?: boolean }) {
  if (v == null || last == null) return null;
  const d = v - last;
  if (Math.abs(d) < 0.05) return null;
  return (
    <span className={cx("stat-delta", judged ? (d > 0 ? "up" : "down") : "flat")} title={`Last week: ${num(last, 1)}${unit}`}>
      {d > 0 ? "▲" : "▼"} {num(Math.abs(d), 1)}{unit === "%" ? " pts" : unit}
    </span>
  );
}

function SectionHead({ title, sub, right }: { title: ReactNode; sub?: ReactNode; right?: ReactNode }) {
  return (
    <div className="dash-sec">
      <div className="minw0">
        <h3 className="dash-sec-title">{title}</h3>
        {sub && <div className="dash-sec-sub">{sub}</div>}
      </div>
      {right && <div className="dash-sec-right">{right}</div>}
    </div>
  );
}

// ---------------------------------------------------------------- running job

function RunningJob({ job }: { job: Job }) {
  const { data } = useQuery({ queryKey: ["job", job.id], queryFn: () => get<JobDetail>(`/jobs/${job.id}`), refetchInterval: 10_000 });
  const metric = data?.goal?.metric ?? job.goal?.metric ?? "tps_per_gpu";
  const curve = bestSoFarPoints(data?.trials ?? [], metric);
  const latency = metric === "ttft" || metric === "tpot";
  const bestV = !job.best ? null : metric === "ttft" ? job.best.ttft_p95_ms : metric === "tpot" ? job.best.tpot_p95_ms : job.best.tps_per_gpu;
  const startV = latency ? curve.find((p) => p.kind === "search")?.value ?? null : job.start_tps_per_gpu ?? null;
  const gain = bestV && startV ? Math.round((bestV / startV - 1) * 100) : null;
  const better = gain !== null && (latency ? gain < 0 : gain > 0);
  const trials = data?.trials ?? [];
  const current = [...trials].reverse().find((t) => t.status === "running") ?? trials[trials.length - 1];
  const stale = isStale(job);
  return (
    <Card className="h100 dash-card"><CardBody>
      <CardHeader title="Running job" icon={<PlayCircleIcon size={19} />} sub="Live progress and the best result so far"
        right={<Link to={`/jobs/${job.id}`} className="row text-sm" style={{ gap: 4 }}>Open <ArrowRightIcon size={14} /></Link>} />
      <div className="rj-head">
        <div className="minw0 grow">
          <div className="rj-model">{job.model_name}</div>
          <div className="text-xs muted">#{job.id} · {job.server_name ?? "—"} · started {duration(job.started_at)} ago{current ? ` · trial ${current.number}` : ""}</div>
        </div>
        <StatusChip status={job.status} />
      </div>
      <div className="rj-kpis">
        <div className="rj-kpi">
          <div className="rj-kpi-l">Best so far</div>
          <div className="rj-kpi-v num">{bestV == null ? "—" : metricText(metric, bestV).split(" ")[0]}</div>
          <div className="rj-kpi-s">{bestV == null ? "no result yet" : metricText(metric, bestV).split(" ").slice(1).join(" ")}</div>
        </div>
        <div className="rj-kpi">
          <div className="rj-kpi-l">vs start</div>
          <div className={cx("rj-kpi-v num", gain !== null && gain !== 0 && (better ? "c-success" : "c-error"))}>
            {gain === null ? "—" : `${gain > 0 ? "+" : ""}${gain}%`}
          </div>
          <div className="rj-kpi-s">{job.best ? `trial ${job.best.trial_number}` : "speed search"}</div>
        </div>
        <div className="rj-kpi">
          <div className="rj-kpi-l">GSM8K</div>
          <div className="rj-kpi-v num">{job.best ? ppCheck(job.best.accuracy_delta_pp, job.best.accuracy_mode).replace(/\s*\(.*\)$/, "") : "—"}</div>
          <div className="rj-kpi-s">{job.best?.accuracy_mode ? `${job.best.accuracy_mode} set, vs baseline` : "vs baseline"}</div>
        </div>
        <div className="rj-kpi">
          <div className="rj-kpi-l">Time left</div>
          <div className={cx("rj-kpi-v num", stale && "c-warning")}>{stale ? "stuck?" : job.left_seconds != null ? `~${secs(job.left_seconds)}` : "—"}</div>
          <div className="rj-kpi-s">{stale ? `quiet for ${duration(job.heartbeat_at)}` : job.left_seconds != null ? "rough estimate" : "estimate not ready"}</div>
        </div>
      </div>
      <JobStepper job={job} trials={data?.trials} compact />
      <StaleJobWarning job={job} />
      {curve.length > 1 && data ? (
        <div className="rj-chart">
          <BestSoFarChart trials={data.trials} metric={metric} height={190} compact />
        </div>
      ) : <p className="text-sm muted mt-12">The best-so-far chart appears once the speed search (Phase B) has two results.</p>}
    </CardBody></Card>
  );
}

// ---------------------------------------------------------------- up next

function UpNext({ queued, report, when, failed }: { queued: Job[]; report?: Report; when: (j: Job) => string; failed: boolean }) {
  const navigate = useNavigate();
  return (
    <Card className="h100 dash-card"><CardBody className="col-body">
      <CardHeader title="Up next" icon={<ClockIcon size={19} />} iconTone="sky" sub="Jobs waiting for a GPU server"
        right={queued.length > 0 ? <Badge tone="info" label={`${queued.length} waiting`} /> : undefined} />
      <div className="grow">
        {failed ? <p className="text-sm c-error">Jobs could not be loaded.</p>
          : queued.length === 0 ? <Empty style={{ padding: "28px 16px" }}>Nothing waiting.</Empty>
          : (
            <ol className="q-list">
              {queued.map((j, i) => {
                const w = when(j);
                return (
                  <li key={j.id} className="q-item" onClick={() => navigate(`/jobs/${j.id}`)} tabIndex={0}
                      onKeyDown={(e) => { if (e.key === "Enter") navigate(`/jobs/${j.id}`); }}>
                    <span className="q-pos">{i + 1}</span>
                    <div className="minw0 grow">
                      <Tooltip title={j.model_name} block><div className="q-model truncate">{j.model_name}</div></Tooltip>
                      <div className="text-xs muted truncate">#{j.id} · {j.server_name ?? "any server"} · waiting {duration(j.created_at)}</div>
                    </div>
                    <span className={cx("q-when", w === "next" && "is-next")}>{w}</span>
                  </li>
                );
              })}
            </ol>
          )}
      </div>
      <div className="q-foot">
        <Button size="sm" variant="solid" to="/submit" startIcon={<AddCircleIcon size={14} />}>Submit job</Button>
        {report && (
          <Button size="sm" variant="outline" href={`/api/reports/${report.id}/download?format=xlsx`} startIcon={<DownloadIcon size={14} />}>
            Latest {report.type} report ({dateOnly(report.period_start)})
          </Button>
        )}
      </div>
    </CardBody></Card>
  );
}

// ---------------------------------------------------------------- page

export default function DashboardPage() {
  const navigate = useNavigate();
  const { data: m } = useQuery({ queryKey: ["summary"], queryFn: () => get<MetricsSummary>("/metrics/summary"), refetchInterval: 60_000 });
  const { data: weeks } = useQuery({ queryKey: ["trends"], queryFn: () => get<MetricsTrends>("/metrics/trends"),
    refetchInterval: 300_000, select: (t) => t.weekly });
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
  const runningAll = all.filter((j) => ACTIVE.includes(j.status));
  const running = runningAll[0];
  const queued = all.filter((j) => j.status === "queued")
    .sort((a, b) => (a.starts_in_seconds ?? Infinity) - (b.starts_in_seconds ?? Infinity) || b.priority - a.priority || a.id - b.id);
  const recent = all.filter((j) => ["done", "partial", "alerted", "failed"].includes(j.status)).slice(0, 6);
  const runningOn = new Map(runningAll.map((j) => [j.server_name ?? "", j]));
  const bands = bandOrder(servers ?? [], new Set(runningOn.keys()));
  const off = (servers ?? []).filter((s) => s.role === "disabled" || s.enabled === false);
  const jobsFailed = jobs === undefined && !!jobsError;
  const loading = (jobs === undefined && !jobsError) || (servers === undefined && !error);
  const items = attentionItems(all, servers ?? [], (recipes ?? []).filter((r) => r.status === "draft").length, every, now,
    profiles?.profiles ?? []);
  const report = reports?.[0];
  const prev: Week | undefined = weeks && weeks.length >= 2 ? weeks[weeks.length - 2] : undefined;   // the last full week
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
    <div className="dash">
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
        <div className="row" style={{ gap: 10, flexWrap: "wrap" }}>
          <Button variant="solid" size="lg" to="/submit" startIcon={<AddCircleIcon size={17} />}>Submit job</Button>
          <Button variant="outline" size="lg" to="/jobs" startIcon={<ListIcon size={17} />}>View jobs</Button>
        </div>
      </section>

      {jobsError && <Alert tone="error" className="mb-16">Jobs could not be loaded: {(jobsError as Error).message}</Alert>}

      <SectionHead title="This week" sub={m?.week_start ? `Week of ${dateOnly(m.week_start)} · arrows compare with last week` : undefined}
        right={<>
          {m && m.mfu_pct == null && <Link to="/settings" className="text-sm">Set up MFU</Link>}
          <Link to="/metrics" className="text-sm row" style={{ gap: 4 }}><InsightsIcon size={14} />All numbers by week</Link>
        </>} />
      <StatRow>
        <StatTile icon={<GaugeIcon size={17} />} label="GPU utilization · this week"
          value={m?.gpu_util_pct != null ? <>{m.gpu_util_pct}%<Delta v={m.gpu_util_pct} last={prev?.gpu_util_pct} unit="%" judged /></> : "—"}
          tone={tone(m?.gpu_util_pct, m?.gpu_util_target ?? 70, "bad")} note={vsTarget(m?.gpu_util_pct, m?.gpu_util_target ?? 70, "%")} />
        <StatTile icon={<BoltIcon size={17} />} label="MFU · this week"
          value={m?.mfu_pct != null ? <>{m.mfu_pct}%<Delta v={m.mfu_pct} last={prev?.mfu_pct} unit="%" /></> : "—"}
          note={m?.mfu_pct != null ? "of peak compute, while serving" : "needs the GPU peak (Settings → Utilization)"} />
        <StatTile icon={<ClockIcon size={17} />} label="Tokens a day · this week"
          value={m?.daily_tokens_m != null ? <>{m.daily_tokens_m} M<Delta v={m.daily_tokens_m} last={prev?.daily_tokens_m} unit=" M" /></> : "—"}
          note="average of the days with jobs" />
        <StatTile icon={<VerifiedIcon size={17} />} label="Models validated · this month" value={m ? String(m.models_validated) : "—"}
          tone={tone(m?.models_validated, m?.models_validated_target ?? 2)}
          note={`target ≥ ${m?.models_validated_target ?? 2}${m?.models_conditional ? ` · ${m.models_conditional} conditional not counted` : ""}`} />
        <StatTile icon={<CheckCircleIcon size={17} />} label="Job completion · this week"
          value={m?.job_completion_pct != null ? <>{m.job_completion_pct}%<Delta v={m.job_completion_pct} last={prev?.job_completion_pct} unit="%" judged /></> : "—"}
          tone={tone(m?.job_completion_pct, m?.job_completion_target ?? 90)}
          note={`${vsTarget(m?.job_completion_pct, m?.job_completion_target ?? 90, "%")}${m?.input_mistakes ? ` · ${m.input_mistakes} input mistake${m.input_mistakes === 1 ? "" : "s"} not counted` : ""}`} />
      </StatRow>

      <AttentionPanel items={items} loading={loading} partial={jobsFailed || (servers === undefined && !!error)} />

      <div className="dash-grid">
        <div className="dash-main">
          {runningAll.length > 0 ? runningAll.map((j) => <RunningJob key={j.id} job={j} />) : (
            <Card className="h100 dash-card"><CardBody>
              <CardHeader title="Running job" icon={<PlayCircleIcon size={19} />} sub="Live progress and the best result so far" />
              <Empty style={{ padding: "40px 16px" }}>
                <div className="stack" style={{ alignItems: "center", gap: 12 }}>
                  <span>{jobsFailed ? "Jobs could not be loaded." : "No job is running."}</span>
                  <Button variant="solid" to="/submit" startIcon={<AddCircleIcon size={16} />}>Submit job</Button>
                </div>
              </Empty>
            </CardBody></Card>
          )}
        </div>
        <div className="dash-side">
          <UpNext queued={queued} report={report} when={when} failed={jobsFailed} />
        </div>
      </div>

      <SectionHead title="GPU servers" sub="What each server is doing now and what holds its GPUs"
        right={<>
          {bands.some((s) => (s.last_check?.gpus ?? []).length > 0) && <GpuLegend />}
          {dataUpdatedAt > 0 && <span className="dash-updated"><span className="live-dot run" />Updated {clockTime(dataUpdatedAt)}</span>}
        </>} />
      {error && <Alert tone="error" className="mb-16">GPU servers could not be loaded: {(error as Error).message}</Alert>}
      <Card className="dash-card sband-card">
        {/* wait for the jobs too, or a busy server shows "Ready for jobs" for a moment */}
        {loading && <div className="sband-msg"><span className="skel" /><span className="skel" /></div>}
        {!loading && bands.length === 0 && servers && (
          <p className="sband-msg text-sm muted">No active GPU servers. <Link to="/settings">Add one in Settings</Link>.</p>
        )}
        {!loading && jobsFailed && bands.length > 0 && (
          <p className="sband-msg text-sm muted">Server status is shown once the job list loads (without it a busy server would look free).</p>
        )}
        {!loading && !jobsFailed && bands.map((s) => (
          <ServerBand key={s.id} server={s} job={runningOn.get(s.name)} now={now} next={queued.find((q) => q.server_name === s.name)} />
        ))}
        {off.length > 0 && (
          <div className="sband-off">
            {off.map((s) => `${s.name} (IP ${s.host})`).join(", ")}: disabled, not checked · <Link to="/settings">Settings</Link>
          </div>
        )}
      </Card>

      <Card className="dash-card mt-section"><CardBody>
        <CardHeader title="Recent results" icon={<TrophyIcon size={19} />} iconTone="gold" sub="The latest finished evaluations"
          right={<Link to="/jobs" className="row text-sm" style={{ gap: 4 }}>All jobs <ArrowRightIcon size={14} /></Link>} />
        {jobsFailed ? <p className="text-sm c-error">Jobs could not be loaded.</p>
          : recent.length === 0 ? <Empty style={{ padding: "28px 16px" }}>No finished jobs yet.</Empty> : (
          <Table dense hover className="rr-table">
            <thead><tr>
              <th style={{ width: 64 }}>#</th><th>Model</th><th>Server</th>
              <th className="right" title="Best trial in the job's goal metric">Best result</th>
              <th className="right">GSM8K</th><th className="right">Took</th><th>Finished</th><th>Verdict</th>
            </tr></thead>
            <tbody>{recent.map((j) => (
              <tr key={j.id} onClick={() => navigate(`/jobs/${j.id}`)}>
                <td className="muted num">{j.id}</td>
                <td className="fw-600">{j.model_name}</td>
                <td className="muted nowrap">{j.server_name ?? "—"}</td>
                <td className="right fw-600 nowrap"><BestResult job={j} /></td>
                <td className="right num nowrap">{ppCheck(j.best?.accuracy_delta_pp, j.best?.accuracy_mode)}</td>
                <td className="right muted nowrap">{j.started_at && j.finished_at ? secs((Date.parse(j.finished_at) - Date.parse(j.started_at)) / 1000) : "—"}</td>
                <td className="muted nowrap">{j.finished_at ? `${duration(j.finished_at)} ago` : "—"}</td>
                <td>{j.verdict ? <VerdictChip verdict={j.verdict} /> : <StatusChip status={j.status} />}</td>
              </tr>
            ))}</tbody>
          </Table>
        )}
      </CardBody></Card>
    </div>
  );
}

================================================================================
FILE: frontend/src/components/dashboard/ServerBand.tsx
================================================================================
// One row per GPU server on the Dashboard: who it is | what it is doing now | what is on its GPUs.
// The three columns stack on narrow screens.
import { useQuery } from "@tanstack/react-query";
import { Badge, Link, cx } from "../../ui";
import { ArrowRightIcon, ExternalIcon, ServerIcon } from "../../ui/icons";
import { get } from "../../api/client";
import type { Job, JobDetail } from "../../api/jobs";
import type { Server } from "../../api/types";
import GpuTiles, { allowedSet, groupViews, gpuTypes, viewOf } from "../common/GpuTiles";
import { STEPS, activeStep } from "../common/JobStepper";
import { isStale } from "../common/StaleJobWarning";
import { bestSoFarPoints } from "../common/BestSoFarChart";
import { HourStrip, SpeedSteps, StepSegments } from "./MiniCharts";
import { duration, ms, num, ppCheck, secs } from "../../utils/format";

export const LOW_DISK_TB = 0.5;
const SHORT_STEP = ["Checks", "Baseline", "Phase A", "Phase B", "Top 2", "Stability", "Report"];

/** Bands go: servers running a job, then other test servers, then production. Disabled ones are listed apart. */
export function bandOrder(servers: Server[], runningOn: Set<string>): Server[] {
  const rank = (s: Server) => (runningOn.has(s.name) ? 0 : s.role === "test" ? 1 : 2);
  return servers.filter((s) => s.role !== "disabled" && s.enabled !== false)
    .sort((a, b) => rank(a) - rank(b) || a.id - b.id);
}

const diskText = (tb: number) => (tb >= 1 ? `${tb} TB` : `${Math.round(tb * 1000)} GB`);

export default function ServerBand({ server, job, next, now }: { server: Server; job?: Job; next?: Job; now: number }) {
  const c = server.last_check;
  const lowDisk = !!c?.disk && c.disk.free_tb < LOW_DISK_TB;
  const state = !c ? "waiting" : !c.ok ? "problem" : server.role === "production" ? "prod" : job ? "busy" : "ready";
  return (
    <div className={cx("sband", `is-${state}`)}>
      <div className="sband-id">
        <div className="sband-name">
          <span className="server-ico"><ServerIcon size={17} /></span>
          <div className="minw0">
            <div className="sband-title">{server.name}</div>
            <div className="text-xs muted">IP {server.host}</div>
          </div>
        </div>
        {c && <div className="sband-hw">{gpuTypes(c.gpus ?? [], c.gpu_memory_gb) || `${c.gpu_count} GPUs`}</div>}
        <div className="sband-chips">
          {c && <Badge size="sm" tone={c.ok ? "success" : "warning"} label={c.ok ? "Healthy" : "Needs attention"} />}
          <Badge size="sm" variant="outline" label={server.role === "test" ? "Test" : "Production"} />
        </div>
        <div className="sband-meta">
          {c?.disk && <span className={cx(lowDisk && "c-warning fw-600")}>Disk {diskText(c.disk.free_tb)} free</span>}
          {server.last_check_at && <span>checked {duration(server.last_check_at)} ago</span>}
          {c && (c.driver || c.cuda) && <span>driver {c.driver ?? "?"} · CUDA {c.cuda ?? "?"}</span>}
        </div>
        {server.grafana_url && (
          <a className="sband-grafana" href={server.grafana_url} target="_blank" rel="noopener" title={server.grafana_url}>
            Grafana <ExternalIcon size={12} />
          </a>
        )}
      </div>

      <div className="sband-now">
        {c && !c.ok && (c.errors ?? []).length > 0 && (
          <div className="sband-errors">{(c.errors ?? []).map((e) => <div key={e}>{e}</div>)}</div>
        )}
        {!c ? <p className="text-sm muted">Waiting for the first automatic check.</p>
          : server.role === "production" ? <ProductionNow server={server} now={now} />
          : job ? <JobNow job={job} />
          : (
            <div>
              {/* the job runner does not wait for a passing check, so a failed check is not "ready" and not "blocked" */}
              <div className="sband-state">
                <span className={cx("live-dot", c.ok ? "ok" : "warn")} />
                {c.ok ? "Ready for jobs" : "No job of ours running; the last check found a problem"}
              </div>
              {!c.ok && <p className="text-xs muted mt-4">Queued jobs still start here; fix the problem above first.</p>}
              <p className="text-sm muted mt-4">
                {next ? <>Next: <Link to={`/jobs/${next.id}`}>#{next.id} {next.model_name}</Link></> : "Nothing queued for this server"}
              </p>
            </div>
          )}
      </div>

      <div className="sband-gpus">
        {c && (c.gpus ?? []).length > 0 ? <GpuTiles server={server} now={now} />
          : <p className="text-xs muted">{c ? "No GPUs read in the last check." : ""}</p>}
      </div>
    </div>
  );
}

/** Production server: what it serves (from the GPU check) and how busy it was each hour today. */
function ProductionNow({ server, now }: { server: Server; now: number }) {
  const c = server.last_check!;
  const views = (c.gpus ?? []).map((g) => viewOf(g, server.running_trials ?? [], allowedSet(server.allowed_gpus), c.gpu_memory_gb, now));
  const models = [...new Set(groupViews(views).filter((g) => g.state !== "free").map((g) => g.title))];
  const hours = server.busy_today ?? [];
  const read = hours.filter((v): v is number => v !== null);
  const peakAt = read.length ? hours.indexOf(Math.max(...read)) : -1;
  return (
    <div>
      <div className="sband-state"><span className="live-dot prod" />{models.length ? `Serving ${models.join(", ")}` : "Nothing serving now"}</div>
      <p className="text-xs muted mt-4 mb-8">Watched only. Jobs never run here.</p>
      {read.length > 0 ? (
        <>
          <HourStrip hours={hours} />
          <p className="text-xs muted mt-4">
            <b className="num" style={{ color: "var(--text)" }}>{Math.round(read.reduce((a, b) => a + b, 0) / read.length)}%</b> busy on average today
            {peakAt >= 0 ? ` · peak ${Math.round(hours[peakAt]!)}% at ${String(peakAt).padStart(2, "0")}:00` : ""}
          </p>
        </>
      ) : <p className="text-xs muted">No busy readings yet today.</p>}
    </div>
  );
}

/** A running job, compact: name, the 7 steps as segments, where it is and how long is left, and the speed search. */
function JobNow({ job }: { job: Job }) {
  const { data } = useQuery({ queryKey: ["job", job.id], queryFn: () => get<JobDetail>(`/jobs/${job.id}`), refetchInterval: 10_000 });
  const trials = data?.trials ?? [];
  const step = activeStep(job, data?.trials);
  const metric = data?.goal?.metric ?? job.goal?.metric ?? "tps_per_gpu";
  const pts = bestSoFarPoints(trials, metric);
  const lastRecord = pts.map((p) => p.recordSet).lastIndexOf(true);
  const sinceRecord = lastRecord >= 0 ? pts.slice(lastRecord + 1).filter((p) => p.kind === "search").length : 0;
  const current = [...trials].reverse().find((t) => t.status === "running") ?? trials[trials.length - 1];
  const latency = metric === "ttft" || metric === "tpot";
  const bestV = !job.best ? null : metric === "ttft" ? job.best.ttft_p95_ms : metric === "tpot" ? job.best.tpot_p95_ms : job.best.tps_per_gpu;
  const startV = latency ? pts.find((p) => p.kind === "search")?.value ?? null : job.start_tps_per_gpu ?? null;
  const gain = bestV && startV ? Math.round((bestV / startV - 1) * 100) : null;     // latency: minus = faster
  const better = gain !== null && (latency ? gain < 0 : gain > 0);
  const stale = isStale(job);
  return (
    <div>
      <div className="row" style={{ gap: 8, alignItems: "baseline" }}>
        <div className="sband-state grow minw0" style={{ overflowWrap: "anywhere" }}>
          <span className={cx("live-dot", stale ? "warn" : "run")} />#{job.id} {job.model_name}
        </div>
        <Link to={`/jobs/${job.id}`} className="text-sm row nowrap" style={{ gap: 3 }}>Open <ArrowRightIcon size={13} /></Link>
      </div>
      <StepSegments steps={STEPS} step={step} stale={stale} />
      <p className="text-xs muted">
        <b style={{ color: "var(--text)" }}>{SHORT_STEP[Math.max(0, step)] ?? ""}</b>{current ? ` · trial ${current.number}` : ""} · {duration(job.started_at)} in
        {job.left_seconds != null && !stale ? <> · <b style={{ color: "var(--text)" }}>about {secs(job.left_seconds)} left</b></> : ""}
      </p>
      {stale && <p className="text-xs c-warning">No sign of life for {duration(job.heartbeat_at)}. It may be stuck.</p>}
      {pts.length > 0 ? (
        <div className="sband-speed">
          <div className="grow minw0"><SpeedSteps trials={trials} metric={metric} /></div>
          <div className="sband-best">
            <div className="sband-best-v num">{bestV === null ? "—" : latency ? ms(bestV) : num(bestV)}</div>
            <div className="text-xs muted">{metric === "ttft" ? "best TTFT p95" : metric === "tpot" ? "best TPOT p95" : "best tok/s per GPU"}</div>
            <div className="text-xs">
              {gain !== null && gain !== 0 && <span title="Change from the start of the speed search"
                className={better ? "c-success fw-600" : "c-error fw-600"}>{gain > 0 ? "+" : ""}{gain}% vs start </span>}
              {job.best && <span className="muted">· GSM8K {ppCheck(job.best.accuracy_delta_pp, job.best.accuracy_mode)}</span>}
            </div>
          </div>
        </div>
      ) : <p className="text-xs muted mt-4">The speed search starts in Phase B.</p>}
      {sinceRecord >= 3 && <p className="text-xs muted">No gain in the last {sinceRecord} trials.</p>}
    </div>
  );
}

================================================================================
FILE: frontend/src/components/dashboard/MiniCharts.tsx
================================================================================
// Small charts for the Dashboard. They fill the width they are given, keep a fixed height so the page never jumps,
// refresh quietly on live updates (no replayed animation), and say in words what they show.
import { Line, LineChart, ResponsiveContainer, Tooltip, YAxis } from "recharts";
import type { Trial } from "../../api/jobs";
import { Tooltip as Tip, cx } from "../../ui";
import { bestSoFarPoints, metricText, type Point } from "../common/BestSoFarChart";
import { C, TipBox, useChartColors, useFirstAnimation } from "../common/chartKit";

/** Speed search so far: the step line is the best so far, each dot one trial (red ring = failed the accuracy check,
 *  hollow grey = re-test of a top config). */
export function SpeedSteps({ trials, metric, height = 56 }: { trials: Trial[]; metric: string; height?: number }) {
  const first = useFirstAnimation();
  const c = useChartColors();
  const pts = bestSoFarPoints(trials, metric);
  if (pts.length === 0) return null;
  const data = pts.map((p, i) => ({ ...p, i }));
  const values = pts.map((p) => p.value);
  const lo = Math.min(...values), hi = Math.max(...values);
  const pad = Math.max((hi - lo) * 0.15, hi * 0.02, 1);             // a flat search still gets a visible band
  const Dot = (props: { cx?: number; cy?: number; payload?: Point }) => {
    const { cx: x, cy: y, payload: p } = props;
    if (x === undefined || y === undefined || !p) return null;
    if (p.kind === "failed") return <circle cx={x} cy={y} r={2.8} fill="none" stroke={C.red} strokeWidth={1.3} />;
    if (p.kind === "retest") return <circle cx={x} cy={y} r={2.4} fill="none" stroke={c.missed} strokeWidth={1.3} />;
    return <circle cx={x} cy={y} r={p.recordSet ? 2.9 : 2.2} fill={p.recordSet ? C.orange : c.missed} />;
  };
  return (
    <div role="img" aria-label={`Speed search so far: ${pts.length} trials`} style={{ width: "100%", height }}>
      <ResponsiveContainer width="100%" height="100%">
        <LineChart data={data} margin={{ top: 5, right: 5, bottom: 5, left: 5 }}>
          <YAxis hide domain={[lo - pad, hi + pad]} />
          <Tooltip cursor={false} isAnimationActive={false} content={({ active, payload }) => {
            const p = active && (payload?.[0]?.payload as Point | undefined);
            return p ? <TipBox title={`Trial ${p.n} · ${metricText(metric, p.value)}`} lines={[p.label,
              p.kind === "failed" ? "failed the accuracy check" : p.recordSet ? "new best" : `best so far ${metricText(metric, p.record)}`]} /> : null;
          }} />
          <Line dataKey="record" type="stepAfter" stroke={C.orange} strokeWidth={1.8} dot={false} activeDot={false}
                isAnimationActive={first} />
          <Line dataKey="value" stroke="none" dot={<Dot />} activeDot={false} isAnimationActive={false} />
        </LineChart>
      </ResponsiveContainer>
    </div>
  );
}

/** 24 cells for today's hours, stronger = busier. Hours with no reading (or still to come) stay empty. */
export function HourStrip({ hours }: { hours: (number | null)[] }) {
  const cells = Array.from({ length: 24 }, (_, h) => hours[h] ?? null);
  return (
    <div className="hour-strip">
      <div className="hour-cells" role="img" aria-label="GPU busy by hour today">
        {cells.map((v, h) => (
          <Tip key={h} block title={`${String(h).padStart(2, "0")}:00 · ${v === null ? "no reading" : `${Math.round(v)}% busy`}`}>
            <span className={cx("hour-cell", v === null && "is-empty")}
                  style={v === null ? undefined : { ["--a" as string]: `${Math.round(12 + 0.88 * Math.min(100, Math.max(0, v)))}%` }} />
          </Tip>
        ))}
      </div>
      <div className="hour-axis">{["0h", "6h", "12h", "18h", "24h"].map((l) => <span key={l}>{l}</span>)}</div>
    </div>
  );
}

/** Seven thin segments for the job steps: done, the current one (amber when the job looks stuck), still to come. */
export function StepSegments({ steps, step, stale }: { steps: string[]; step: number; stale?: boolean }) {
  const at = Math.max(0, step);
  return (
    <div className="seg-steps" role="img" aria-label={`Step ${at + 1} of ${steps.length}: ${steps[at]}`}>
      {steps.map((s, i) => (
        <Tip key={s} block title={s} style={{ flex: 1 }}>
          <span className={cx("seg-step", i < step && "is-done", i === step && (stale ? "is-stale" : "is-now"))} />
        </Tip>
      ))}
    </div>
  );
}

================================================================================
FILE: frontend/src/styles/dashboard.css
================================================================================
/* ==========================================================================
   Dashboard. Uses only the colour tokens from app.css / theme-dark.css, so light and dark mode both follow.
   The welcome banner and the stat tiles keep their own styles (app.css, rich.css).
   1. Section heads   2. Things that need you   3. Stat deltas   4. Running job / Up next
   5. GPU server bands   6. Recent results   7. Small screens
   ========================================================================== */

.dash { --sec-gap: 26px; }
.dash .mt-section { margin-top: var(--sec-gap); }

/* 1. Section heads ---------------------------------------------------------- */
.dash-sec { display: flex; align-items: flex-end; gap: 12px 20px; flex-wrap: wrap; margin: 4px 2px 12px; }
.dash-sec-title {
  display: flex; align-items: center; gap: 9px; margin: 0;
  font-family: var(--font-display); font-size: 16px; font-weight: 700; letter-spacing: -0.015em; color: var(--text);
}
.dash-sec-title::before { content: ""; width: 4px; height: 16px; border-radius: 3px; background: var(--primary-grad); }
.dash-sec-sub { font-size: 12.5px; color: var(--text-2); margin-top: 3px; padding-left: 13px; }
.dash-sec-right { margin-left: auto; display: flex; align-items: center; gap: 8px 18px; flex-wrap: wrap; }
.dash-updated { display: inline-flex; align-items: center; gap: 7px; font-size: 12px; color: var(--text-3); white-space: nowrap; }

.dash-grid + .dash-sec, .stat-row + .dash-grid { margin-top: 0; }
.dash-grid { display: grid; gap: 18px; grid-template-columns: minmax(0, 1.65fr) minmax(0, 1fr); margin-bottom: var(--sec-gap); align-items: stretch; }
.dash-main { display: flex; flex-direction: column; gap: 18px; min-width: 0; }
.dash-side { min-width: 0; }
.dash-card { border-radius: 18px; }

/* live dots */
.live-dot { width: 8px; height: 8px; border-radius: 50%; flex: none; display: inline-block; background: var(--text-3); position: relative; }
.live-dot.ok { background: var(--success); }
.live-dot.warn { background: var(--warning); }
.live-dot.prod { background: #e07b2e; }
.live-dot.run { background: var(--primary); }
.live-dot.run::after, .live-dot.warn::after {
  content: ""; position: absolute; inset: -4px; border-radius: 50%; border: 2px solid currentColor; color: inherit;
  border-color: color-mix(in srgb, var(--primary) 45%, transparent); animation: dash-ping 1.8s ease-out infinite;
}
.live-dot.warn::after { border-color: color-mix(in srgb, var(--warning) 50%, transparent); }
@keyframes dash-ping { from { transform: scale(0.6); opacity: 1; } to { transform: scale(1.6); opacity: 0; } }

/* 2. Things that need you: a calm bar under the week's numbers, closed by default ------------------------ */
.attn-panel {
  --sev: var(--warning); --sev-soft: var(--warning-soft); --sev-line: var(--warning-line);
  margin: -6px 0 22px; border-radius: 16px; overflow: hidden;
  background: var(--surface); border: 1px solid var(--border); box-shadow: var(--shadow-xs);
  transition: box-shadow 0.2s, border-color 0.2s;
}
.attn-panel:hover, .attn-panel.is-open { border-color: var(--border-strong); box-shadow: var(--shadow-sm); }
.sev-error { --sev: var(--error); --sev-soft: var(--error-soft); --sev-line: var(--error-line); }
.sev-warning { --sev: var(--warning); --sev-soft: var(--warning-soft); --sev-line: var(--warning-line); }
.sev-info { --sev: var(--info); --sev-soft: var(--info-soft); --sev-line: var(--info-line); }

.attn-head {
  width: 100%; display: flex; align-items: center; gap: 12px; padding: 11px 16px; text-align: left; cursor: pointer;
  font: inherit; color: var(--text); background: transparent; border: 0; outline: none;
}
.attn-head:hover { background: var(--hover); }
.attn-head:focus-visible { box-shadow: inset var(--ring); }
.attn-head-ico {
  width: 30px; height: 30px; border-radius: 9px; flex: none; display: grid; place-items: center;
  color: var(--sev); background: var(--sev-soft);
}
.attn-head-text { flex: 1; min-width: 0; display: flex; align-items: baseline; gap: 10px; }
.attn-title { font-size: 13.5px; font-weight: 650; color: var(--text); white-space: nowrap; }
.attn-sub { font-size: 12.5px; color: var(--text-2); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; min-width: 0; }
.attn-sub::before { content: "·"; margin-right: 8px; color: var(--text-3); }
.attn-counts { display: flex; gap: 12px; flex: none; }
.attn-count { display: inline-flex; align-items: center; gap: 6px; font-size: 12px; font-weight: 600; color: var(--text-2); white-space: nowrap; }
.attn-count i { width: 7px; height: 7px; border-radius: 50%; background: var(--sev); }
.attn-toggle {
  flex: none; display: inline-flex; align-items: center; gap: 4px; padding: 5px 8px 5px 12px; border-radius: 8px;
  font-size: 12.5px; font-weight: 650; color: var(--primary-ink); border: 1px solid var(--border); background: var(--surface);
}
.attn-chev { transition: transform 0.2s var(--ease); }
.attn-panel.is-open .attn-chev { transform: rotate(90deg); }
.attn-body { border-top: 1px solid var(--border); padding-top: 10px; animation: me-rise 0.3s var(--glide, ease) both; }

.attn-list { list-style: none; margin: 0; padding: 0 12px 8px 14px; display: grid; grid-template-columns: minmax(0, 1fr); gap: 4px; }
.attn-item {
  display: grid; grid-template-columns: 30px 96px minmax(0, 1fr) auto; align-items: center; gap: 12px;
  padding: 8px 10px 8px 8px; border-radius: 12px; font-size: 13.5px; color: var(--text);
  background: color-mix(in srgb, var(--surface-2) 70%, transparent); border: 1px solid transparent;
  transition: background-color 0.15s, border-color 0.15s, transform 0.15s var(--ease);
}
.attn-item:hover { background: color-mix(in srgb, var(--sev) 6%, var(--surface)); border-color: color-mix(in srgb, var(--sev-line) 70%, transparent); }
.attn-ico {
  width: 30px; height: 30px; border-radius: 9px; display: grid; place-items: center;
  color: var(--sev); background: var(--sev-soft); border: 1px solid color-mix(in srgb, var(--sev-line) 80%, transparent);
}
.attn-kind {
  font-size: 10.5px; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase; color: var(--sev);
  white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
}
.attn-text { min-width: 0; line-height: 1.45; overflow-wrap: anywhere; }
.attn-open {
  display: inline-flex; align-items: center; gap: 4px; padding: 5px 11px; border-radius: 8px; font-size: 12.5px; white-space: nowrap;
  border: 1px solid var(--border); background: var(--surface); color: var(--text); font-weight: 600; text-decoration: none;
  transition: border-color 0.15s, color 0.15s, background-color 0.15s;
}
.attn-open:hover { border-color: color-mix(in srgb, var(--primary) 45%, var(--border)); color: var(--primary-ink); }
.attn-more {
  display: block; width: calc(100% - 26px); margin: 0 12px 12px 14px; padding: 7px; border-radius: 10px; cursor: pointer;
  font: inherit; font-size: 12.5px; font-weight: 650; color: var(--text-2);
  background: transparent; border: 1px dashed var(--border-strong); transition: color 0.15s, border-color 0.15s, background-color 0.15s;
}
.attn-more:hover { color: var(--primary-ink); border-color: var(--primary); background: var(--primary-soft); }

.attn-ok {
  display: flex; align-items: center; gap: 10px; margin: -6px 0 22px; padding: 10px 16px; border-radius: 14px; font-size: 13px;
  color: var(--text-2); background: var(--surface); border: 1px solid var(--border);
}
.attn-ok b { color: var(--success); }
.attn-ok-ico { width: 26px; height: 26px; border-radius: 8px; display: grid; place-items: center; color: var(--success); background: var(--surface); border: 1px solid var(--success-line); }

/* 3. Stat deltas (inside the value; the tile itself is unchanged) ----------- */
.stat-delta {
  display: inline-block; margin-left: 9px; vertical-align: 5px; padding: 2px 7px; border-radius: 999px;
  font-family: var(--font); font-size: 11.5px; font-weight: 650; letter-spacing: 0; line-height: 1.5;
  -webkit-text-fill-color: currentColor; background-clip: border-box; -webkit-background-clip: border-box;
}
.stat-delta.up { color: var(--success); background: var(--success-soft); }
.stat-delta.down { color: var(--warning); background: var(--warning-soft); }
.stat-delta.flat { color: var(--text-2); background: var(--surface-3); }

/* 4. Running job / Up next -------------------------------------------------- */
.rj-head { display: flex; align-items: center; gap: 12px; margin-bottom: 14px; }
.rj-model { font-family: var(--font-display); font-size: 17px; font-weight: 700; letter-spacing: -0.02em; overflow-wrap: anywhere; line-height: 1.3; }
.rj-kpis { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 10px; margin-bottom: 8px; }
.rj-kpi {
  padding: 11px 13px; border-radius: 12px; min-width: 0;
  background: linear-gradient(180deg, var(--surface-2), color-mix(in srgb, var(--surface-2) 40%, var(--surface)));
  border: 1px solid var(--border);
}
.rj-kpi-l { font-size: 11px; font-weight: 650; letter-spacing: 0.07em; text-transform: uppercase; color: var(--text-3); }
.rj-kpi-v { font-family: var(--font-display); font-size: 20px; font-weight: 750; letter-spacing: -0.02em; margin-top: 3px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.rj-kpi-s { font-size: 11.5px; color: var(--text-2); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.rj-chart { margin-top: 10px; padding: 12px 12px 4px; border-radius: 14px; border: 1px solid var(--border); background: var(--surface-2); }

.col-body { display: flex; flex-direction: column; height: 100%; }
.q-list { list-style: none; margin: 0; padding: 0; display: grid; grid-template-columns: minmax(0, 1fr); gap: 6px; }
.q-item {
  display: flex; align-items: center; gap: 12px; padding: 10px 12px; border-radius: 12px; cursor: pointer; outline: none;
  border: 1px solid var(--border); background: var(--surface-2);
  transition: border-color 0.15s, transform 0.15s var(--ease), box-shadow 0.2s, background-color 0.15s;
}
.q-item:hover, .q-item:focus-visible {
  border-color: color-mix(in srgb, var(--primary) 40%, var(--border)); background: var(--surface);
  transform: translateY(-1px); box-shadow: var(--shadow-sm);
}
.q-pos {
  width: 28px; height: 28px; border-radius: 9px; flex: none; display: grid; place-items: center;
  font-size: 12.5px; font-weight: 700; color: var(--accent); background: var(--accent-soft); border: 1px solid var(--accent-line);
}
.q-item:first-child .q-pos { color: var(--on-primary); background: var(--primary-grad); border-color: transparent; }
.q-model { font-size: 13.5px; font-weight: 650; color: var(--text); }
.q-when {
  flex: none; font-size: 11.5px; font-weight: 650; padding: 4px 9px; border-radius: 999px; white-space: nowrap;
  color: var(--text-2); background: var(--surface-3); border: 1px solid var(--border);
}
.q-when.is-next { color: var(--success); background: var(--success-soft); border-color: var(--success-line); }
.q-foot { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 16px; padding-top: 14px; border-top: 1px solid var(--border); }

/* 5. GPU server bands --------------------------------------------------------- */
.sband-card { overflow: hidden; margin-bottom: var(--sec-gap); }
.sband {
  --state: var(--text-3);
  position: relative; display: grid; gap: 18px 22px; padding: 18px 22px 18px 26px;
  grid-template-columns: 230px minmax(0, 1.25fr) minmax(0, 1fr);
  transition: background-color 0.2s;
}
.sband + .sband { border-top: 1px solid var(--border); }
.sband::before {
  content: ""; position: absolute; left: 0; top: 14px; bottom: 14px; width: 4px; border-radius: 0 4px 4px 0;
  background: var(--state);
}
.sband:hover { background: color-mix(in srgb, var(--surface-2) 60%, transparent); }
.sband.is-busy { --state: var(--primary); }
.sband.is-ready { --state: var(--success); }
.sband.is-problem { --state: var(--warning); }
.sband.is-prod { --state: #e07b2e; }

.sband-name { display: flex; align-items: center; gap: 11px; }
.sband-title { font-family: var(--font-display); font-size: 15px; font-weight: 700; letter-spacing: -0.015em; line-height: 1.3; overflow-wrap: anywhere; }
.sband-hw { font-size: 13px; font-weight: 600; margin-top: 10px; color: var(--text); }
.sband-chips { display: flex; gap: 6px; flex-wrap: wrap; margin-top: 8px; }
.sband-meta { display: grid; gap: 2px; margin-top: 10px; font-size: 12px; color: var(--text-2); }
.sband-grafana {
  display: inline-flex; align-items: center; gap: 5px; margin-top: 10px; padding: 4px 10px; border-radius: 8px;
  font-size: 12px; font-weight: 600; text-decoration: none; color: var(--primary-ink);
  background: var(--primary-soft); border: 1px solid color-mix(in srgb, var(--primary) 25%, transparent);
}
.sband-grafana:hover { border-color: var(--primary); }

.sband-now {
  min-width: 0; align-self: start; padding: 14px 16px; border-radius: 14px;
  background: var(--surface-2); border: 1px solid var(--border);
}
.sband-state { display: flex; align-items: center; gap: 9px; font-size: 14px; font-weight: 700; color: var(--text); line-height: 1.4; }
.sband-errors {
  margin-bottom: 10px; padding: 8px 11px; border-radius: 10px; font-size: 12.5px; line-height: 1.45;
  color: var(--warning); background: var(--warning-soft); border: 1px solid var(--warning-line);
}
.sband-speed { display: flex; align-items: center; gap: 14px; margin-top: 10px; padding-top: 10px; border-top: 1px dashed var(--border-strong); }
.sband-best { flex: none; text-align: right; }
.sband-best-v { font-family: var(--font-display); font-size: 19px; font-weight: 750; letter-spacing: -0.02em; line-height: 1.2; }
.sband-gpus { min-width: 0; }
.sband-gpus .gpu-list { margin-top: 0; }
.sband-msg { display: grid; gap: 10px; padding: 20px 24px; margin: 0; }
.skel { display: block; height: 22px; border-radius: 8px; background: linear-gradient(90deg, var(--surface-3), var(--surface-2), var(--surface-3)); background-size: 200% 100%; animation: skel 1.4s linear infinite; }
@keyframes skel { from { background-position: 200% 0; } to { background-position: -200% 0; } }
.sband-off { padding: 11px 26px; font-size: 12px; color: var(--text-2); border-top: 1px solid var(--border); background: var(--surface-2); }

/* step segments and the hour strip */
.seg-steps { display: flex; gap: 3px; margin: 10px 0 7px; }
.seg-step { display: block; height: 6px; border-radius: 3px; background: var(--surface-3); border: 1px solid var(--border); }
.seg-step.is-done { background: var(--primary-grad); border-color: transparent; }
.seg-step.is-now { background: color-mix(in srgb, var(--accent) 55%, var(--surface)); border-color: var(--accent); animation: seg-now 1.8s ease-in-out infinite; }
.seg-step.is-stale { background: var(--warning); border-color: var(--warning); }
@keyframes seg-now { 50% { opacity: 0.55; } }

.hour-cells { display: grid; grid-template-columns: repeat(24, minmax(0, 1fr)); gap: 2px; }
.hour-cell { display: block; height: 18px; border-radius: 3px; background: color-mix(in srgb, #e07b2e var(--a, 0%), transparent); }
.hour-cell.is-empty { background: transparent; border: 1px dashed var(--border-strong); }
.hour-axis { display: flex; justify-content: space-between; margin-top: 3px; font-size: 10.5px; color: var(--text-3); }

/* 6. Recent results ----------------------------------------------------------- */
.rr-table td { vertical-align: middle; }
.rr-table tbody tr { cursor: pointer; }

/* 7. Small screens ------------------------------------------------------------- */
@media (max-width: 1280px) {
  .sband { grid-template-columns: 200px minmax(0, 1fr); }
  .sband-gpus { grid-column: 1 / -1; }
}
@media (max-width: 1100px) {
  .dash-grid { grid-template-columns: minmax(0, 1fr); }
}
@media (max-width: 760px) {
  .rj-kpis { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .sband { grid-template-columns: minmax(0, 1fr); padding: 16px 16px 16px 20px; }
  .attn-item { grid-template-columns: 30px minmax(0, 1fr) auto; }
  .attn-kind { display: none; }
  .dash-sec-right { margin-left: 0; }
  .attn-sub, .attn-counts { display: none; }
}

/* dark mode: a touch more glow on the alert so it reads on the deep background */
[data-theme="dark"] .attn-item { background: color-mix(in srgb, var(--surface-2) 85%, transparent); }
[data-theme="dark"] .q-item:first-child .q-pos { color: #04140f; }

/* a value with a week-over-week delta: the delta drops under the number when the tile is narrow, never cutting it off */
.stat-value:has(.stat-delta) { white-space: normal; overflow: visible; text-overflow: clip; }
.stat-value .stat-delta { white-space: nowrap; }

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
import "./styles/dashboard.css";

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

