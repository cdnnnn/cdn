/* Model Eval frontend, round 6: Trial Details shows at most 2 decimals (paths relative to frontend\frontend).
   Copy each file over the one at the same path. No new files, no files deleted this round.
   Integers, IDs, configuration values and sampling settings are shown exactly as before. */

/* ===== SUMMARY OF THIS ROUND =====
   UPDATED
   src/utils/format.ts                    new dec() (a number with at most 2 decimals, trailing zeros dropped, "—" when missing)
                                          and decText() (same rule for numbers inside backend text, e.g. "-1.234567%" -> "-1.23%")
   src/pages/Trials/TrialDetailPage.tsx   tiles: speed drift, GPU memory growth, duration note, TTFT p95 end/start ratio,
                                          TPOT p95, speculative accept length; TPOT chart labels and tooltip;
                                          benchmark table TPOT p50 / p95 and accept length
*/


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

/** A measured value with at most two decimals (1.23456789 → "1.23", 0.5 → "0.5", 12 → "12"). */
export const dec = (v: number | null | undefined, digits = 2) =>
  v === null || v === undefined || Number.isNaN(v) ? "—" : String(Math.round(v * 10 ** digits) / 10 ** digits);

/** The same rule inside text the backend already formatted ("-1.23456789%" → "-1.23%"); version numbers like 0.4.6 are left alone. */
export const decText = (s: string, digits = 2) =>
  s.replace(/(?<![\d.])-?\d+\.\d{3,}(?![\d.])/g, (m) => dec(Number(m), digits));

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
import { accPct, dec, decText, ms, num } from "../../utils/format";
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
    { key: "tpot", title: "Time per output token (p95)", sub: "ms — lower is better", color: C.violet, fmt: (v: number) => dec(v) },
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
                      `TTFT p95 ${num(p.ttft)} ms`, `TPOT p95 ${dec(p.tpot)} ms`]} /> : null;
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
