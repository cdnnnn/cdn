Model Eval frontend: Reports page redesign (v18: v17 + new Reports table with plain period text, highlight stat cells and a one-line XLSX | MD | CSV | JSON download capsule per row; light and dark)
Changed files (full code). NEW = new file.

  - frontend/src/pages/Reports/ReportsPage.tsx
  - frontend/src/styles/reports.css   (NEW)
  - frontend/src/main.tsx   (imports reports.css)

================================================================================
FILE: frontend/src/pages/Reports/ReportsPage.tsx
================================================================================
// Reports: one card per report type (daily / weekly). Each row shows the period (date, weekday or week number), the report's
// headline numbers as small stat cells (with a thin meter for percentages and "done / total" values), and the four
// download formats as one capsule of short links. The newest report is marked "Latest" and can also be downloaded as Excel
// from the card header.
import { useState } from "react";
import { useQuery } from "@tanstack/react-query";
import { Alert, Button, Card, Empty, Loading, Table, Tabs, cx } from "../../ui";
import { ClockIcon, DocumentIcon, DownloadIcon, InfoIcon } from "../../ui/icons";
import { get } from "../../api/client";
import type { Report } from "../../api/jobs";
import { dateOnly, timeZoneLabel } from "../../utils/format";

type Kind = "daily" | "weekly";
type Metric = NonNullable<NonNullable<Report["summary"]>["metrics"]>[number];

/** The download formats, in the order they are offered. `tag` is the short label shown in the download capsule. */
const FORMATS = [
  { id: "xlsx", label: "Excel", tag: "XLSX", hint: "Spreadsheet (.xlsx)" },
  { id: "md", label: "Markdown", tag: "MD", hint: "Text document (.md)" },
  { id: "csv", label: "CSV", tag: "CSV", hint: "Comma-separated values (.csv)" },
  { id: "json", label: "JSON", tag: "JSON", hint: "Raw data (.json)" },
] as const;
type Format = (typeof FORMATS)[number];

const downloadUrl = (id: number, f: Format["id"]) => `/api/reports/${id}/download?format=${f}`;

/** A calendar day from "2026-12-03" or a full timestamp, read without time-zone shifts for plain dates. */
function parseDay(iso: string): Date | null {
  const m = /^(\d{4})-(\d{2})-(\d{2})/.exec(iso);
  const d = m ? new Date(Number(m[1]), Number(m[2]) - 1, Number(m[3])) : new Date(iso);
  return Number.isNaN(d.getTime()) ? null : d;
}
const weekday = (d: Date | null) => (d ? d.toLocaleDateString("en-GB", { weekday: "long" }) : "");
/** "7 days" between two calendar days, both counted. */
function spanDays(a: Date | null, b: Date | null): string {
  if (!a || !b) return "—";
  const n = Math.round((b.getTime() - a.getTime()) / 86_400_000) + 1;
  return `${n} ${n === 1 ? "day" : "days"}`;
}
/** ISO-8601 week number (weeks start on Monday, week 1 holds the first Thursday). */
function isoWeek(d: Date): number {
  const t = new Date(Date.UTC(d.getFullYear(), d.getMonth(), d.getDate()));
  const dow = t.getUTCDay() || 7;
  t.setUTCDate(t.getUTCDate() + 4 - dow);
  const y0 = new Date(Date.UTC(t.getUTCFullYear(), 0, 1));
  return Math.ceil(((t.getTime() - y0.getTime()) / 86_400_000 + 1) / 7);
}

/** How full a metric is, 0–1, when its value reads as a percentage ("71%") or a fraction ("3/3"); otherwise null. */
function fill(v: Metric["value"]): number | null {
  const s = String(v).trim();
  const p = /^(-?\d+(?:\.\d+)?)\s*%$/.exec(s);
  if (p) return Math.max(0, Math.min(1, Number(p[1]) / 100));
  const f = /^(\d+(?:\.\d+)?)\s*\/\s*(\d+(?:\.\d+)?)$/.exec(s);
  if (f && Number(f[2]) > 0) return Math.max(0, Math.min(1, Number(f[1]) / Number(f[2])));
  return null;
}

function Stats({ metrics }: { metrics: Metric[] }) {
  if (metrics.length === 0) return <span className="faint">No summary</span>;
  return (
    <div className="rp-stats">
      {metrics.map((m) => {
        const f = fill(m.value);
        return (
          <div key={m.name} className="rp-stat" title={m.target ? `${m.name}: ${m.value} (target ${m.target})` : `${m.name}: ${m.value}`}>
            <span className="rp-stat-k">{m.name}</span>
            <span className="rp-stat-v">{m.value}</span>
            {f !== null && <span className="rp-meter"><i style={{ transform: `scaleX(${f})` }} /></span>}
            {m.target && <span className="rp-stat-t">target {m.target}</span>}
          </div>
        );
      })}
    </div>
  );
}

/** One capsule per row: a download icon, then the four formats as short links split by hairlines. Each link tints to its
 * format colour on hover; the full name is in its tooltip. */
function FormatLinks({ id, label }: { id: number; label: string }) {
  return (
    <div className="rp-capsule" role="group" aria-label={`Download ${label}`}>
      <span className="rp-capsule-ico" aria-hidden><DownloadIcon size={14} /></span>
      {FORMATS.map((f) => (
        <a key={f.id} className={cx("rp-capsule-i", `is-${f.id}`)} href={downloadUrl(id, f.id)} download
          title={`Download ${label} · ${f.hint}`} aria-label={`Download ${label} as ${f.label}`}>{f.tag}</a>
      ))}
    </div>
  );
}

export default function ReportsPage() {
  const [type, setType] = useState<Kind>("daily");
  const { data, isLoading, error } = useQuery({ queryKey: ["reports", type], queryFn: () => get<Report[]>(`/reports?type=${type}`) });
  const daily = type === "daily";
  const latest = data?.[0];

  return (
    <div className="rp">
      <div className="rp-bar">
        <Tabs value={type} onChange={setType}
          items={[{ value: "daily", label: "Daily reports" }, { value: "weekly", label: "Weekly reports" }]} />
      </div>

      {isLoading && <Loading />}
      {error && <Alert tone="error">{(error as Error).message}</Alert>}
      {data && data.length === 0 && <Empty>No {type} reports yet — the first one is created at the scheduled time.</Empty>}

      {data && data.length > 0 && latest && (
        <Card className="rt-card rp-card">
          <div className="rp-head">
            <span className="card-ico"><DocumentIcon size={18} /></span>
            <div className="grow minw0">
              <div className="rt-title">{daily ? "Daily reports" : "Weekly reports"}</div>
              <div className="rp-head-sub">
                <span><b>{data.length}</b> {data.length === 1 ? "report" : "reports"}</span>
                <span className="rp-dot" />
                <span>latest {daily ? dateOnly(latest.period_start) : `${dateOnly(latest.period_start)} – ${dateOnly(latest.period_end)}`}</span>
                <span className="rp-dot" />
                <span className="rp-tz"><ClockIcon size={12} /> {timeZoneLabel()}</span>
              </div>
            </div>
            <Button variant="solid" size="sm" href={downloadUrl(latest.id, "xlsx")} download
              startIcon={<DownloadIcon size={14} />} title="Download the latest report as Excel (.xlsx)">
              Latest as Excel
            </Button>
          </div>

          <Table className="rt rp-table">
            <colgroup>
              <col className="rp-c-period" />
              <col />
              <col className="rp-c-dl" />
            </colgroup>
            <thead>
              <tr><th>Period</th><th>Highlights</th><th className="right">Download</th></tr>
            </thead>
            <tbody>
              {data.map((r, i) => {
                const start = parseDay(r.period_start);
                const title = daily ? dateOnly(r.period_start) : `${dateOnly(r.period_start)} – ${dateOnly(r.period_end)}`;
                return (
                  <tr key={r.id} className={cx(i === 0 && "is-latest")} style={{ animationDelay: `${Math.min(i, 12) * 0.04}s` }}>
                    <td>
                      <div className="rp-period">
                        <div className="minw0">
                          <div className="rp-name nowrap">
                            {title}
                            {i === 0 && <span className="rp-latest">Latest</span>}
                          </div>
                          <div className="rp-sub">{daily ? `${weekday(start)} · daily report` : `Week ${start ? isoWeek(start) : "–"} · ${spanDays(start, parseDay(r.period_end))}`}</div>
                        </div>
                      </div>
                    </td>
                    <td className="rp-td-stats"><Stats metrics={r.summary?.metrics ?? []} /></td>
                    <td className="right rp-td-dl"><FormatLinks id={r.id} label={`${daily ? "daily" : "weekly"} report ${title}`} /></td>
                  </tr>
                );
              })}
            </tbody>
          </Table>

          <div className="rp-foot">
            <InfoIcon size={14} />
            {daily
              ? <span>Excel and CSV open in any spreadsheet; Markdown pastes straight into a wiki or chat; JSON is the raw data for scripts.</span>
              : <span>Weekly report: the 5 utilization metrics (GPU utilization %, MFU %, daily tokens, models validated / month, job completion %), the run log of the week and next week's queue plan.</span>}
          </div>
        </Card>
      )}
    </div>
  );
}

================================================================================
FILE: frontend/src/styles/reports.css
================================================================================
/* ==========================================================================
   Reports page. Uses only the colour tokens from app.css / rich.css / theme-dark.css, so light and dark both follow.
   1. Top bar (tabs)   2. Card head and foot   3. Table
   5. Highlight stat cells             6. Download capsule  7. Dark mode   8. Small screens
   ========================================================================== */

/* every format has one hue, used when its link in the download capsule is hovered */
.rp { --fc-xlsx: #16a34a; --fc-md: #6366f1; --fc-csv: #0284c7; --fc-json: #d97706; }
.rp .is-xlsx { --fc: var(--fc-xlsx); }
.rp .is-md { --fc: var(--fc-md); }
.rp .is-csv { --fc: var(--fc-csv); }
.rp .is-json { --fc: var(--fc-json); }

/* 1. Top bar --------------------------------------------------------------- */
.rp-bar { display: flex; align-items: center; gap: 12px 20px; flex-wrap: wrap; margin-bottom: 18px; }
.rp-bar .tabs { margin-bottom: 0; }

/* 2. Card head and foot ---------------------------------------------------- */
.rp-card { overflow: hidden; }
.rp-head { display: flex; align-items: center; gap: 12px; padding: 16px 20px; border-bottom: 1px solid var(--border);
  background: radial-gradient(420px 120px at 100% 0%, rgba(var(--grad-b-rgb), 0.07), transparent 70%), var(--surface); }
.rp-head-sub { display: flex; align-items: center; flex-wrap: wrap; gap: 4px 8px; margin-top: 2px; font-size: 12px; color: var(--text-2); }
.rp-head-sub b { color: var(--text); font-weight: 650; font-variant-numeric: tabular-nums; }
.rp-dot { width: 3px; height: 3px; border-radius: 50%; background: var(--text-3); opacity: 0.7; }
.rp-tz { display: inline-flex; align-items: center; gap: 4px; color: var(--text-3); }
.rp-head .btn { flex: none; }
.rp-foot { display: flex; align-items: flex-start; gap: 8px; padding: 12px 20px; font-size: 12px; line-height: 1.5; color: var(--text-2);
  border-top: 1px solid var(--border); background: var(--surface-2); }
.rp-foot svg { flex: none; margin-top: 2px; color: var(--text-3); }

/* 3. Table ----------------------------------------------------------------- */
.rp-table col.rp-c-period { width: 270px; }
.rp-table col.rp-c-dl { width: 1%; }
.table.rt.rp-table td { padding-top: 16px; padding-bottom: 16px; }
/* no zebra: rows are split by hairlines, the latest row carries a soft tint and a permanent accent edge */
.table.rt.rp-table tbody tr:nth-child(even) td { background: transparent; }
.table.rt.rp-table tbody tr.is-latest td { background: color-mix(in srgb, var(--primary) 3.5%, var(--surface)); }
.table.rt.rp-table tbody tr.is-latest td:first-child::before { opacity: 1; transform: none; }
.table.rt.rp-table tbody tr:hover td { background: color-mix(in srgb, var(--primary) 6%, var(--surface)); }

.rp-period { display: flex; align-items: center; gap: 14px; min-width: 0; }
.rp-name { display: flex; align-items: center; gap: 8px; font-weight: 650; font-size: 14px; color: var(--text); font-variant-numeric: tabular-nums; }
.rp-sub { font-size: 12px; color: var(--text-3); margin-top: 2px; }
.rp-latest { display: inline-flex; align-items: center; height: 18px; padding: 0 7px; border-radius: 999px; font-size: 10px; font-weight: 700;
  letter-spacing: 0.06em; text-transform: uppercase; color: var(--primary-ink); background: var(--primary-soft);
  border: 1px solid color-mix(in srgb, var(--primary) 35%, transparent); }

/* 5. Highlights: label over value, a thin meter when the value is a % or "done / total" */
.rp-stats { display: flex; flex-wrap: wrap; gap: 12px 30px; }
.rp-stat { display: grid; align-content: start; gap: 3px; min-width: 76px; }
.rp-stat-k { font-size: 11px; font-weight: 550; color: var(--text-3); white-space: nowrap; }
.rp-stat-v { font-family: var(--font-display); font-size: 15px; font-weight: 700; letter-spacing: -0.01em; color: var(--text);
  white-space: nowrap; font-variant-numeric: tabular-nums; }
.rp-stat-t { font-size: 10.5px; color: var(--text-3); white-space: nowrap; }
.rp-meter { display: block; width: 100%; max-width: 72px; height: 3px; border-radius: 99px; background: var(--surface-3); overflow: hidden; }
.rp-meter i { display: block; height: 100%; border-radius: inherit; background: var(--primary-grad); transform-origin: left;
  animation: rp-grow 0.9s var(--glide) 0.2s both; }
@keyframes rp-grow { from { transform: scaleX(0); } }

/* 6. Download capsule ------------------------------------------------------ */
.rp-capsule { display: inline-flex; align-items: center; height: 30px; padding: 0 4px 0 10px; border-radius: 999px; white-space: nowrap;
  border: 1px solid var(--border); background: var(--surface); box-shadow: var(--lift-1); }
.rp-capsule-ico { display: inline-flex; color: var(--text-3); margin-right: 4px; }
.rp-capsule-i { position: relative; display: inline-flex; align-items: center; height: 22px; padding: 0 9px; border-radius: 999px;
  font-family: var(--mono); font-size: 11px; font-weight: 700; letter-spacing: 0.03em; color: var(--text-2); text-decoration: none;
  transition: color 0.15s, background-color 0.15s; }
.rp-capsule-i + .rp-capsule-i::before { content: ""; position: absolute; left: -0.5px; top: 6px; bottom: 6px; width: 1px; background: var(--border);
  transition: opacity 0.15s; }
.rp-capsule-i:hover, .rp-capsule-i:focus-visible { color: var(--fc); background: color-mix(in srgb, var(--fc) 12%, var(--surface)); outline: none; }
.rp-capsule-i:hover::before, .rp-capsule-i:hover + .rp-capsule-i::before,
.rp-capsule-i:focus-visible::before, .rp-capsule-i:focus-visible + .rp-capsule-i::before { opacity: 0; }
.rp-capsule-i:focus-visible { box-shadow: 0 0 0 2px color-mix(in srgb, var(--fc) 40%, transparent); }

/* 7. Dark mode: brighter hues so the hovered format stays readable on dark surfaces */
[data-theme="dark"] .rp { --fc-xlsx: #4ade80; --fc-md: #a5b4fc; --fc-csv: #38bdf8; --fc-json: #fbbf24; }
[data-theme="dark"] .rp-capsule { background: var(--surface-2); }
[data-theme="dark"] .rp-foot { background: color-mix(in srgb, var(--surface-2) 70%, var(--surface)); }

/* wide screens: all highlights on one line */
@media (min-width: 1600px) { .rp-stats { flex-wrap: nowrap; gap: 12px 26px; } }

/* 8. Smaller screens */
@media (max-width: 1599px) {
  .table.rt.rp-table td.rp-td-stats { min-width: 400px; }
}
@media (max-width: 1280px) {
  .table.rt.rp-table td.rp-td-stats { min-width: 300px; }
}
@media (max-width: 900px) {
  .rp-head { flex-wrap: wrap; }
  .rp-table col.rp-c-period { width: 220px; }
}
/* up to 1160px (tablets, phones) each report becomes a stacked card: period, highlights, then the download capsule */
@media (max-width: 1160px) {
  .table.rt.rp-table, .rp-table tbody, .rp-table tr, .rp-table td { display: block; width: 100%; }
  .rp-table colgroup, .rp-table thead { display: none; }
  .table.rt.rp-table tbody tr { position: relative; padding: 16px 20px; border-bottom: 1px solid var(--border); }
  .table.rt.rp-table tbody tr:last-child { border-bottom: 0; }
  .table.rt.rp-table td { padding: 0; border: 0; background: transparent !important; }
  .table.rt.rp-table tbody tr.is-latest { background: color-mix(in srgb, var(--primary) 3.5%, var(--surface)); }
  .table.rt.rp-table tbody tr td:first-child { position: static; }
  .table.rt.rp-table tbody tr td:first-child::before { top: 14px; bottom: 14px; }
  .table.rt.rp-table td.rp-td-stats { margin-top: 14px; min-width: 0; }
  .table.rt.rp-table td.rp-td-dl { margin-top: 14px; text-align: left; }
}
@media (max-width: 700px) {
  .table.rt.rp-table tbody tr { padding: 14px 16px; }
    .rp-stats { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 12px 12px; }
  .rp-stat { min-width: 0; }
  .rp-stat-k { white-space: normal; line-height: 1.25; }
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
import "./styles/dashboard.css";
import "./styles/reports.css";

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

