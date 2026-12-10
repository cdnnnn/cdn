Model Eval frontend: Reports page redesign (v18: v17 + new Reports table, calendar period badges, highlight stat cells and colour-coded Excel / Markdown / CSV / JSON download tiles; light and dark)
Changed files (full code). NEW = new file.

  - frontend/src/pages/Reports/ReportsPage.tsx
  - frontend/src/styles/reports.css   (NEW)
  - frontend/src/main.tsx   (imports reports.css)

================================================================================
FILE: frontend/src/pages/Reports/ReportsPage.tsx
================================================================================
// Reports: one card per report type (daily / weekly). Each row shows the period as a calendar badge, the report's
// headline numbers as small stat cells (with a thin meter for percentages and "done / total" values), and the four
// download formats as coloured file tiles. The newest report is marked "Latest" and can also be downloaded as Excel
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

/** The download formats, in the order they are offered. `tag` is the short label drawn on the file tile. */
const FORMATS = [
  { id: "xlsx", label: "Excel", tag: "XLS", hint: "Spreadsheet (.xlsx)" },
  { id: "md", label: "Markdown", tag: "MD", hint: "Text document (.md)" },
  { id: "csv", label: "CSV", tag: "CSV", hint: "Comma-separated values (.csv)" },
  { id: "json", label: "JSON", tag: "{ }", hint: "Raw data (.json)" },
] as const;
type Format = (typeof FORMATS)[number];

const downloadUrl = (id: number, f: Format["id"]) => `/api/reports/${id}/download?format=${f}`;

/** A calendar day from "2026-12-03" or a full timestamp, read without time-zone shifts for plain dates. */
function parseDay(iso: string): Date | null {
  const m = /^(\d{4})-(\d{2})-(\d{2})/.exec(iso);
  const d = m ? new Date(Number(m[1]), Number(m[2]) - 1, Number(m[3])) : new Date(iso);
  return Number.isNaN(d.getTime()) ? null : d;
}
const MONTHS = ["JAN", "FEB", "MAR", "APR", "MAY", "JUN", "JUL", "AUG", "SEP", "OCT", "NOV", "DEC"];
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

function PeriodBadge({ kind, start }: { kind: Kind; start: Date | null }) {
  if (kind === "weekly")
    return (
      <span className="rp-cal is-week" aria-hidden>
        <span className="rp-cal-top">WEEK</span>
        <span className="rp-cal-num">{start ? isoWeek(start) : "–"}</span>
      </span>
    );
  return (
    <span className="rp-cal" aria-hidden>
      <span className="rp-cal-top">{start ? MONTHS[start.getMonth()] : "—"}</span>
      <span className="rp-cal-num">{start ? String(start.getDate()).padStart(2, "0") : "–"}</span>
    </span>
  );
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

function FileTiles({ id, label }: { id: number; label: string }) {
  return (
    <div className="rp-files" role="group" aria-label={`Download ${label}`}>
      {FORMATS.map((f) => (
        <a key={f.id} className={cx("rp-file", `is-${f.id}`)} href={downloadUrl(id, f.id)} download
          title={`Download ${label} · ${f.hint}`} aria-label={`Download ${label} as ${f.label}`}>
          <span className="rp-file-ico" aria-hidden>
            <span className="rp-file-tag">{f.tag}</span>
            <span className="rp-file-dl"><DownloadIcon size={13} /></span>
          </span>
          <span className="rp-file-l">{f.label}</span>
        </a>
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
        <div className="rp-legend" aria-label="Download formats">
          <span className="rp-legend-l">Formats</span>
          {FORMATS.map((f) => (
            <span key={f.id} className={cx("rp-legend-i", `is-${f.id}`)} title={f.hint}>
              <span className="rp-file-ico" aria-hidden>{f.tag}</span>{f.label}
            </span>
          ))}
        </div>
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
                        <PeriodBadge kind={type} start={start} />
                        <div className="minw0">
                          <div className="rp-name nowrap">
                            {title}
                            {i === 0 && <span className="rp-latest">Latest</span>}
                          </div>
                          <div className="rp-sub">{daily ? `${weekday(start)} · daily report` : `${spanDays(start, parseDay(r.period_end))} · weekly report`}</div>
                        </div>
                      </div>
                    </td>
                    <td className="rp-td-stats"><Stats metrics={r.summary?.metrics ?? []} /></td>
                    <td className="right rp-td-dl"><FileTiles id={r.id} label={`${daily ? "daily" : "weekly"} report ${title}`} /></td>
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
   1. Top bar (tabs + format legend)   2. Card head and foot   3. Table   4. Period badge
   5. Highlight stat cells             6. Download file tiles  7. Dark mode   8. Small screens
   ========================================================================== */

/* every format has one hue; tiles, legend and glyphs mix it with the surface so both themes stay calm */
.rp { --fc-xlsx: #16a34a; --fc-md: #6366f1; --fc-csv: #0284c7; --fc-json: #d97706; }
.rp .is-xlsx { --fc: var(--fc-xlsx); }
.rp .is-md { --fc: var(--fc-md); }
.rp .is-csv { --fc: var(--fc-csv); }
.rp .is-json { --fc: var(--fc-json); }

/* 1. Top bar --------------------------------------------------------------- */
.rp-bar { display: flex; align-items: center; gap: 12px 20px; flex-wrap: wrap; margin-bottom: 18px; }
.rp-bar .tabs { margin-bottom: 0; }
.rp-legend { margin-left: auto; display: flex; align-items: center; gap: 6px 14px; flex-wrap: wrap; font-size: 12px; color: var(--text-2); }
.rp-legend-l { font-size: 10.5px; font-weight: 650; letter-spacing: 0.09em; text-transform: uppercase; color: var(--text-3); }
.rp-legend-i { display: inline-flex; align-items: center; gap: 6px; white-space: nowrap; }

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

/* 4. Period badge: a tiny tear-off calendar (month over day, or WEEK over its number) */
.rp-cal { flex: none; width: 42px; border-radius: 9px; overflow: hidden; display: grid; grid-template-rows: 15px 27px; text-align: center;
  background: var(--surface); border: 1px solid var(--border-strong); box-shadow: var(--lift-1);
  transition: transform 0.3s var(--glide), box-shadow 0.3s var(--glide); }
.rp-cal-top { display: grid; place-items: center; font-size: 8.5px; font-weight: 750; letter-spacing: 0.12em; color: #fff; background: var(--primary-grad); }
.rp-cal-num { display: grid; place-items: center; font-family: var(--font-display); font-size: 16px; font-weight: 750; line-height: 1;
  color: var(--text); font-variant-numeric: tabular-nums; }
.rp-cal.is-week .rp-cal-top { background: linear-gradient(135deg, #0EA5E9, #6366F1); }
.table.rt tbody tr:hover .rp-cal { transform: translateY(-1px) rotate(-3deg); box-shadow: var(--shadow-sm); }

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

/* 6. Download file tiles ---------------------------------------------------- */
.rp-files { display: inline-flex; gap: 6px; justify-content: flex-end; flex-wrap: nowrap; }
.rp-file { display: inline-flex; align-items: center; gap: 8px; height: 34px; padding: 0 11px 0 5px; border-radius: 9px;
  font-size: 12.5px; font-weight: 600; color: var(--text); text-decoration: none; white-space: nowrap;
  background: var(--surface); border: 1px solid var(--border); box-shadow: var(--lift-1);
  transition: border-color 0.18s, background-color 0.18s, color 0.18s, transform 0.25s var(--glide), box-shadow 0.25s var(--glide); }
.rp-file-ico { display: inline-grid; place-items: center; width: 26px; height: 24px; border-radius: 6px; flex: none; overflow: hidden;
  font-family: var(--mono); font-size: 9px; font-weight: 800; letter-spacing: 0.02em; color: var(--fc);
  background: color-mix(in srgb, var(--fc) 13%, var(--surface)); border: 1px solid color-mix(in srgb, var(--fc) 28%, transparent);
  transition: background-color 0.18s, color 0.18s, border-color 0.18s; }
.rp-legend-i .rp-file-ico { width: 24px; height: 18px; font-size: 8px; border-radius: 5px; }
/* on hover the format tag slides up and a download arrow takes its place: same box, so nothing around it moves */
.rp-file-tag, .rp-file-dl { grid-area: 1 / 1; display: inline-flex; transition: transform 0.25s var(--glide), opacity 0.18s; }
.rp-file-dl { transform: translateY(110%); opacity: 0; }
.rp-file:hover { color: color-mix(in srgb, var(--fc) 80%, var(--text)); border-color: color-mix(in srgb, var(--fc) 45%, var(--border));
  background: color-mix(in srgb, var(--fc) 6%, var(--surface)); transform: translateY(-1px);
  box-shadow: 0 6px 14px -8px color-mix(in srgb, var(--fc) 60%, transparent); }
.rp-file:hover .rp-file-ico, .rp-file:focus-visible .rp-file-ico { color: #fff; background: var(--fc); border-color: transparent; }
.rp-file:hover .rp-file-tag, .rp-file:focus-visible .rp-file-tag { transform: translateY(-110%); opacity: 0; }
.rp-file:hover .rp-file-dl, .rp-file:focus-visible .rp-file-dl { transform: none; opacity: 1; }
.rp-file:active { transform: none; }
.rp-file:focus-visible { outline: none; box-shadow: 0 0 0 3px color-mix(in srgb, var(--fc) 30%, transparent); border-color: var(--fc); }

/* 7. Dark mode: brighter hues so the glyph text stays readable on dark surfaces */
[data-theme="dark"] .rp { --fc-xlsx: #4ade80; --fc-md: #a5b4fc; --fc-csv: #38bdf8; --fc-json: #fbbf24; }
[data-theme="dark"] .rp-file { background: var(--surface-2); }
[data-theme="dark"] .rp-file:hover .rp-file-ico, [data-theme="dark"] .rp-file:focus-visible .rp-file-ico { color: #0b0e14; }
[data-theme="dark"] .rp-cal { background: var(--surface-2); }
[data-theme="dark"] .rp-foot { background: color-mix(in srgb, var(--surface-2) 70%, var(--surface)); }

/* wide screens: all highlights on one line */
@media (min-width: 1600px) { .rp-stats { flex-wrap: nowrap; gap: 12px 26px; } }

/* 8. Smaller screens: below 1600px the tiles drop their labels (the XLS / MD / CSV / { } glyph, the tooltip and the legend remain); on phones each report becomes a card */
@media (max-width: 1599px) {
  .table.rt.rp-table td.rp-td-stats { min-width: 400px; }
  .rp-file { padding: 0 4px; gap: 0; }
  .rp-file-l { display: none; }
  .rp-file-ico { width: 30px; height: 26px; }
}
@media (max-width: 900px) {
  .rp-legend { margin-left: 0; }
  .rp-head { flex-wrap: wrap; }
  .rp-table col.rp-c-period { width: 220px; }
}
/* up to 1100px (tablets, phones) each report becomes a stacked card: period, highlights, then labelled file tiles */
@media (max-width: 1100px) {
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
  .rp-files { flex-wrap: wrap; justify-content: flex-start; }
  .rp-file { gap: 8px; padding: 0 11px 0 5px; }
  .rp-file-l { display: inline; }
  .rp-file-ico { width: 26px; height: 24px; }
}
@media (max-width: 700px) {
  .table.rt.rp-table tbody tr { padding: 14px 16px; }
  .rp-legend { display: none; }
  .rp-stats { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 12px 12px; }
  .rp-stat { min-width: 0; }
  .rp-stat-k { white-space: normal; line-height: 1.25; }
  .rp-files { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 6px; width: 100%; }
  .rp-file { min-width: 0; }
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

