Model Eval frontend - full code of all added/modified files (v13: Trial Explorer table without horizontal scroll)
Paths are relative to frontend/frontend/.

MODIFIED (2):
  src/pages/Explorer/ExplorerPage.tsx
  src/styles/rich.css

===== FILE: src/pages/Explorer/ExplorerPage.tsx (modified) =====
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
===== END: src/pages/Explorer/ExplorerPage.tsx =====

===== FILE: src/styles/rich.css (modified) =====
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
===== END: src/styles/rich.css =====

