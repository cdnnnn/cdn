// Model Eval logo: a rounded hexagon badge (a chip) holding a score gauge whose needle sits high,
// framed by a fine inner line. Colours come from the --logo-* CSS variables, so it follows the active accent
// theme (plum with gold for Aubergine & Gold). Same drawing as public/favicon*.svg.
// On first appearance the gauge sweeps up to its reading; after that only a slow glint runs along the inner
// line. All motion is off when the system asks for reduced motion.
import { useId } from "react";

export const APP_NAME = "Model Eval";

const HEX = "M24 4.5 40.9 14.25V33.75L24 43.5 7.1 33.75V14.25Z";
const HEX_IN = "M24 9.2 36.8 16.6V31.4L24 38.8 11.2 31.4V16.6Z";

/** The mark alone (square). */
export function LogoMark({ size = 32, animated = true }: { size?: number; animated?: boolean }) {
  const id = useId().replace(/:/g, "");
  return (
    <svg width={size} height={size} viewBox="0 0 48 48" aria-hidden="true" className={`logo-mark${animated ? " is-animated" : ""}`}
      style={{ flex: "none", display: "block", overflow: "visible" }}>
      <defs>
        <linearGradient id={`${id}f`} x1="10" y1="4" x2="38" y2="44" gradientUnits="userSpaceOnUse">
          <stop offset="0" style={{ stopColor: "var(--logo-b)" }} />
          <stop offset="1" style={{ stopColor: "var(--logo-c)" }} />
        </linearGradient>
        <linearGradient id={`${id}s`} x1="0" y1="4" x2="0" y2="20" gradientUnits="userSpaceOnUse">
          <stop offset="0" stopColor="#ffffff" stopOpacity="0.22" />
          <stop offset="1" stopColor="#ffffff" stopOpacity="0" />
        </linearGradient>
      </defs>
      {/* badge */}
      <path d={HEX} fill={`url(#${id}f)`} stroke={`url(#${id}f)`} strokeWidth="4" strokeLinejoin="round" />
      <path d={HEX} fill={`url(#${id}s)`} stroke="none" />
      {/* fine inner line in the accent (gold) */}
      <path className="logo-frame" d={HEX_IN} fill="none" style={{ stroke: "var(--logo-a)" }} strokeWidth="0.9" strokeLinejoin="round" opacity="0.85" pathLength={100} />
      {/* gauge: faint track, accent reading, needle */}
      <path d="M16.2 30.5A9 9 0 1 1 31.8 30.5" fill="none" stroke="#ffffff" strokeOpacity="0.28" strokeWidth="2.2" strokeLinecap="round" />
      <path className="logo-reading" d="M16.2 30.5A9 9 0 0 1 29.79 19.11" fill="none" stroke="#ffffff" strokeWidth="2.2" strokeLinecap="round" pathLength={1} />
      <g className="logo-needle">
        <path d="M24 26 28.6 20.5" style={{ stroke: "var(--logo-a)" }} strokeWidth="2.2" strokeLinecap="round" />
        <circle cx="24" cy="26" r="2.1" style={{ fill: "var(--logo-a)" }} />
      </g>
    </svg>
  );
}

/** Mark + "Model Eval" wordmark; "Eval" is set in an italic serif with the theme gradient. */
export default function Logo({ size = 32, showName = true, animated = true, className }: {
  size?: number; showName?: boolean; animated?: boolean; className?: string;
}) {
  return (
    <span className={`logo${className ? ` ${className}` : ""}`} aria-label={APP_NAME} role="img" style={{ fontSize: size * 0.62 }}>
      <LogoMark size={size} animated={animated} />
      {showName && (
        <span className="logo-word" aria-hidden="true">
          Model <span className={`logo-grad${animated ? " is-animated" : ""}`}>Eval</span>
        </span>
      )}
    </span>
  );
}




















/* ==========================================================================
   Model Eval design system. Hand-written CSS that replaces MUI + Emotion.
   1. Tokens (light / dark)   2. Base   3. Layout & utilities   4. Components
   5. App shell   6. Page pieces
   ========================================================================== */

/* 1. Tokens ---------------------------------------------------------------- */
:root {
  color-scheme: light;
  --font: "Inter", "Segoe UI Variable Text", "Segoe UI", -apple-system, BlinkMacSystemFont, "Helvetica Neue", Roboto, Arial, sans-serif;
  --font-display: "Inter Tight", "Inter", "Segoe UI Variable Display", "Segoe UI", -apple-system, BlinkMacSystemFont, sans-serif;
  --mono: "JetBrains Mono", "Cascadia Code", "SF Mono", ui-monospace, Menlo, Consolas, monospace;

  --bg: #f6f6f3;
  --surface: #ffffff;
  --surface-2: #fafaf8;
  --surface-3: #f2f1ed;
  --hover: rgba(28, 27, 25, 0.04);
  --border: #e8e6df;
  --border-strong: #d8d5cb;
  --text: #1b1b19;
  --text-2: #64635d;
  --text-3: #9b9990;

  --primary: #2f5bea;
  --primary-hover: #234ad0;
  --primary-soft: #eef2fe;
  --primary-ink: #1d3fae;
  --on-primary: #ffffff;
  --success: #12804a;   --success-soft: #eaf7ef;  --success-line: #b9e3c9;
  --warning: #b15c06;   --warning-soft: #fdf4e6;  --warning-line: #f1d3a4;
  --error: #c4352d;     --error-soft: #fdf0ef;    --error-line: #f2c3bf;
  --info: #0b7285;      --info-soft: #e8f6f8;     --info-line: #b5e0e7;
  --accent: #6b4fd8;    --accent-soft: #f2effd;   --accent-line: #d6ccf7;

  --radius-lg: 14px;
  --radius: 10px;
  --radius-sm: 7px;
  --shadow-xs: 0 1px 2px rgba(24, 22, 16, 0.05);
  --shadow-sm: 0 1px 2px rgba(24, 22, 16, 0.04), 0 2px 8px -2px rgba(24, 22, 16, 0.05);
  --shadow-md: 0 12px 32px -12px rgba(24, 22, 16, 0.18), 0 2px 6px rgba(24, 22, 16, 0.05);
  --ring: 0 0 0 3px rgba(47, 91, 234, 0.18);

  /* sidebar: a plain surface like the cards, with the accent only on the active item */
  --side-bg: var(--surface);
  --side-bg-2: var(--surface);
  --side-text: var(--text-2);
  --side-text-strong: var(--text);
  --side-hover: var(--hover);
  --side-active: var(--primary-soft);
  --side-active-text: var(--primary-ink);
  --side-line: var(--border);
  --side-accent: var(--primary);
  --side-accent-ink: var(--primary);
  /* logo colours (mark, spark and the "Eval" word); each accent theme can override these */
  --logo-a: #ff8a4c;
  --logo-b: #f2477e;
  --logo-c: #8b5cf6;
  --logo-spark: #ff8a4c;
  --logo-glow: rgba(242, 71, 126, 0.45);
  --logo-word: linear-gradient(100deg, #ff8a4c 0%, #f2477e 45%, #8b5cf6 75%, #ff8a4c 100%);
  --btn-shadow: rgba(23, 45, 120, 0.25);

  --ease: cubic-bezier(0.2, 0.8, 0.2, 1);
}

@media (prefers-color-scheme: dark) {
  :root {
    color-scheme: dark;
    --bg: #0d0f13;
    --surface: #14171d;
    --surface-2: #181c23;
    --surface-3: #1e222a;
    --hover: rgba(255, 255, 255, 0.04);
    --border: #252a32;
    --border-strong: #333a45;
    --text: #ebe9e4;
    --text-2: #9ca2ab;
    --text-3: #6b717b;

    --primary: #7d9bf7;
    --primary-hover: #97affa;
    --primary-soft: rgba(125, 155, 247, 0.12);
    --primary-ink: #a9bdfb;
    --on-primary: #0d1220;
    --success: #4cc38a;   --success-soft: rgba(76, 195, 138, 0.12);  --success-line: rgba(76, 195, 138, 0.35);
    --warning: #f0a54a;   --warning-soft: rgba(240, 165, 74, 0.12);  --warning-line: rgba(240, 165, 74, 0.35);
    --error: #f07167;     --error-soft: rgba(240, 113, 103, 0.12);   --error-line: rgba(240, 113, 103, 0.35);
    --info: #4fc3d4;      --info-soft: rgba(79, 195, 212, 0.12);     --info-line: rgba(79, 195, 212, 0.35);
    --accent: #a993f5;    --accent-soft: rgba(169, 147, 245, 0.12);  --accent-line: rgba(169, 147, 245, 0.35);

    --shadow-xs: 0 1px 2px rgba(0, 0, 0, 0.3);
    --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.3);
    --shadow-md: 0 16px 40px -12px rgba(0, 0, 0, 0.6), 0 2px 6px rgba(0, 0, 0, 0.3);
    --ring: 0 0 0 3px rgba(125, 155, 247, 0.25);

  }
}

/* 2. Base ------------------------------------------------------------------ */
*, *::before, *::after { box-sizing: border-box; }
html { -webkit-text-size-adjust: 100%; }
body {
  margin: 0;
  font-family: var(--font);
  font-size: 14px;
  line-height: 1.5;
  color: var(--text);
  background: var(--bg);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  font-feature-settings: "cv11", "ss01";
  text-rendering: optimizeLegibility;
}
h1, h2, h3, h4, h5, h6, p { margin: 0; }
ul, ol { margin: 0; padding-left: 20px; }
button, input, select, textarea { font: inherit; color: inherit; }
b, strong { font-weight: 600; }
hr { border: 0; }
::selection { background: var(--primary-soft); color: var(--primary-ink); }
:focus-visible { outline: 2px solid var(--primary); outline-offset: 2px; border-radius: 4px; }
code, pre, .mono { font-family: var(--mono); font-size: 0.86em; }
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
.title-lg { font-family: var(--font-display); font-size: 22px; font-weight: 650; letter-spacing: -0.02em; line-height: 1.25; }
.title { font-family: var(--font-display); font-size: 16px; font-weight: 650; letter-spacing: -0.01em; line-height: 1.35; }
.subtitle { font-size: 13px; font-weight: 600; letter-spacing: 0.01em; }
.text { font-size: 14px; }
.text-sm { font-size: 13px; line-height: 1.55; }
.text-xs { font-size: 12px; line-height: 1.45; }
.text-2xs { font-size: 11px; line-height: 1.4; }
.overline { font-size: 11px; font-weight: 600; letter-spacing: 0.08em; text-transform: uppercase; color: var(--text-3); }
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
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-sm);
  min-width: 0;
}
.card-flat { box-shadow: none; }
.card-body { padding: 20px 22px; }
.card-body > :last-child { margin-bottom: 0; }
@media (max-width: 599px) { .card-body { padding: 16px; } }
.card-head { margin-bottom: 14px; }
.card-title { font-family: var(--font-display); font-size: 15px; font-weight: 650; letter-spacing: -0.01em; line-height: 1.4; }
.panel { border: 1px solid var(--border); border-radius: var(--radius); background: var(--surface-2); }

.divider { height: 1px; background: var(--border); margin: 16px 0; }

/* buttons */
.btn {
  --h: 36px;
  display: inline-flex; align-items: center; justify-content: center; gap: 7px;
  height: var(--h); padding: 0 14px;
  border-radius: var(--radius-sm);
  border: 1px solid transparent;
  font-size: 13.5px; font-weight: 550; letter-spacing: 0.005em; line-height: 1;
  white-space: nowrap; text-decoration: none; cursor: pointer; user-select: none;
  transition: background-color 0.15s, border-color 0.15s, color 0.15s, box-shadow 0.15s, transform 0.05s;
}
.btn:active:not(:disabled) { transform: translateY(0.5px); }
.btn-sm { --h: 30px; padding: 0 10px; font-size: 12.5px; gap: 5px; }
.btn-lg { --h: 42px; padding: 0 18px; font-size: 14.5px; }
.btn-block { display: flex; width: 100%; }
.btn-icon { display: inline-flex; margin-inline: -2px; }
.btn-solid { background: var(--primary); color: var(--on-primary); box-shadow: 0 1px 2px var(--btn-shadow), inset 0 1px 0 rgba(255, 255, 255, 0.12); }
.btn-solid:hover { background: var(--primary-hover); }
.btn-outline { background: var(--surface); color: var(--text); border-color: var(--border-strong); box-shadow: var(--shadow-xs); }
.btn-outline:hover { background: var(--surface-2); border-color: var(--text-3); }
.btn-ghost { background: transparent; color: var(--primary); }
.btn-ghost:hover { background: var(--primary-soft); }
.btn-soft { background: var(--primary-soft); color: var(--primary-ink); }
.btn-soft:hover { background: color-mix(in srgb, var(--primary) 16%, transparent); }
.btn-danger { background: var(--error); color: #fff; }
.btn:disabled, .btn.is-disabled { opacity: 0.5; cursor: not-allowed; box-shadow: none; }

.btn-group { display: inline-flex; }
.btn-group > .btn { border-radius: 0; margin-left: -1px; }
.btn-group > .btn:first-child { border-radius: var(--radius-sm) 0 0 var(--radius-sm); margin-left: 0; }
.btn-group > .btn:last-child { border-radius: 0 var(--radius-sm) var(--radius-sm) 0; }
.btn-group > .btn:hover { position: relative; z-index: 1; }

.icon-btn {
  display: inline-grid; place-items: center; width: 36px; height: 36px; border-radius: var(--radius-sm);
  border: 0; background: transparent; color: var(--text-2); cursor: pointer; transition: background-color 0.15s, color 0.15s;
}
.icon-btn-sm { width: 28px; height: 28px; }
.icon-btn:hover { background: var(--hover); color: var(--text); }

/* links */
.link { color: var(--primary); text-decoration: none; font-weight: 500; cursor: pointer; border-radius: 3px; }
.link:hover { text-decoration: underline; text-underline-offset: 3px; text-decoration-thickness: 1px; }
.link-btn { background: none; border: 0; padding: 0; font: inherit; }

/* badges */
.badge {
  --c: var(--text-2); --bg: var(--surface-3); --line: var(--border-strong);
  display: inline-flex; align-items: center; gap: 6px;
  height: 22px; padding: 0 9px; border-radius: 999px;
  font-size: 12px; font-weight: 550; line-height: 1; white-space: nowrap; vertical-align: middle;
  color: var(--c); background: var(--bg); border: 1px solid transparent;
}
.badge-sm { height: 19px; padding: 0 7px; font-size: 11px; gap: 4px; }
.badge.mono { font-family: var(--mono); font-size: 11px; font-weight: 500; letter-spacing: -0.01em; }
.badge-dot { width: 6px; height: 6px; border-radius: 50%; background: currentColor; opacity: 0.85; }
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
  display: flex; gap: 10px; align-items: flex-start;
  padding: 11px 14px; border-radius: var(--radius);
  background: var(--bg); border: 1px solid var(--line); color: var(--text);
  font-size: 13.5px; line-height: 1.55;
}
.alert-icon { color: var(--c); margin-top: 1px; }
.alert-body { flex: 1; min-width: 0; }
.alert-title { font-weight: 600; margin-bottom: 2px; }
.alert-success { --c: var(--success); --bg: var(--success-soft); --line: var(--success-line); }
.alert-warning { --c: var(--warning); --bg: var(--warning-soft); --line: var(--warning-line); }
.alert-error { --c: var(--error); --bg: var(--error-soft); --line: var(--error-line); }

/* spinner */
.spinner {
  display: inline-block; flex: none; border-radius: 50%;
  border: 2px solid color-mix(in srgb, var(--primary) 18%, transparent);
  border-top-color: var(--primary);
  animation: spin 0.7s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }

.empty {
  display: grid; place-items: center; text-align: center; padding: 28px 16px;
  color: var(--text-2); font-size: 13.5px;
  border: 1px dashed var(--border-strong); border-radius: var(--radius); background: var(--surface-2);
}

/* tabs */
.tabs {
  display: flex; gap: 4px; overflow-x: auto; scrollbar-width: none;
  border-bottom: 1px solid var(--border); margin-bottom: 20px;
}
.tabs::-webkit-scrollbar { display: none; }
.tab {
  position: relative; display: inline-flex; align-items: center; gap: 7px;
  padding: 10px 12px 12px; border: 0; background: none; cursor: pointer; white-space: nowrap;
  font-size: 13.5px; font-weight: 550; color: var(--text-2); transition: color 0.15s;
}
.tab:hover { color: var(--text); }
.tab::after {
  content: ""; position: absolute; left: 10px; right: 10px; bottom: -1px; height: 2px; border-radius: 2px;
  background: var(--primary); transform: scaleX(0); transition: transform 0.25s var(--ease);
}
.tab.is-active { color: var(--text); }
.tab.is-active::after { transform: scaleX(1); }

/* segmented control */
.segmented {
  display: inline-flex; padding: 3px; gap: 2px; border-radius: 10px;
  background: var(--surface-3); border: 1px solid var(--border); max-width: 100%; overflow-x: auto;
}
.seg {
  border: 0; background: transparent; cursor: pointer; white-space: nowrap;
  height: 30px; padding: 0 12px; border-radius: 7px;
  font-size: 13px; font-weight: 550; color: var(--text-2); transition: background-color 0.15s, color 0.15s, box-shadow 0.15s;
}
.seg:hover { color: var(--text); }
.seg.is-active { background: var(--surface); color: var(--text); box-shadow: var(--shadow-xs), 0 0 0 1px var(--border); }
.segmented-sm .seg { height: 26px; padding: 0 10px; font-size: 12.5px; }

/* fields */
.field { display: inline-flex; flex-direction: column; gap: 6px; min-width: 0; }
.field-block { display: flex; width: 100%; }
.field-label { font-size: 12.5px; font-weight: 600; color: var(--text); letter-spacing: 0.005em; }
.field-help { font-size: 12px; color: var(--text-2); line-height: 1.45; }
.has-error .field-help { color: var(--error); }
.input {
  width: 100%; height: 38px; padding: 0 12px;
  background: var(--surface); color: var(--text);
  border: 1px solid var(--border-strong); border-radius: var(--radius-sm);
  font-size: 14px; outline: none; box-shadow: var(--shadow-xs);
  transition: border-color 0.15s, box-shadow 0.15s;
}
.input-sm { height: 32px; padding: 0 10px; font-size: 13px; }
.input::placeholder { color: var(--text-3); }
.input:hover { border-color: var(--text-3); }
.input:focus { border-color: var(--primary); box-shadow: var(--ring); }
.input:disabled { background: var(--surface-3); color: var(--text-3); cursor: not-allowed; }
.has-error .input, .input[aria-invalid="true"] { border-color: var(--error); }
.has-error .input:focus { box-shadow: 0 0 0 3px color-mix(in srgb, var(--error) 18%, transparent); }
.textarea { height: auto; min-height: 90px; padding: 10px 12px; resize: vertical; line-height: 1.5; }
.select-wrap { position: relative; }
.select { appearance: none; padding-right: 34px; cursor: pointer; }
.select-wrap::after {
  content: ""; position: absolute; right: 14px; top: 50%; width: 7px; height: 7px; pointer-events: none;
  border-right: 1.6px solid var(--text-2); border-bottom: 1.6px solid var(--text-2);
  transform: translateY(-70%) rotate(45deg);
}

/* switch */
.switch { display: inline-flex; align-items: center; gap: 10px; cursor: pointer; font-size: 14px; user-select: none; }
.switch input, .check input { position: absolute; opacity: 0; width: 1px; height: 1px; pointer-events: none; }
.switch-track {
  position: relative; width: 36px; height: 20px; border-radius: 999px; flex: none;
  background: var(--border-strong); transition: background-color 0.2s;
}
.switch-thumb {
  position: absolute; top: 2px; left: 2px; width: 16px; height: 16px; border-radius: 50%;
  background: #fff; box-shadow: 0 1px 2px rgba(0, 0, 0, 0.25); transition: transform 0.2s var(--ease);
}
.switch input:checked + .switch-track { background: var(--primary); }
.switch input:checked + .switch-track .switch-thumb { transform: translateX(16px); }
.switch input:focus-visible + .switch-track { box-shadow: var(--ring); }
.switch.is-disabled { opacity: 0.5; cursor: not-allowed; }

/* checkbox / radio */
.check { position: relative; display: inline-flex; align-items: center; gap: 8px; cursor: pointer; font-size: 13.5px; }
.check-box {
  width: 17px; height: 17px; flex: none; border-radius: 5px;
  border: 1.5px solid var(--border-strong); background: var(--surface);
  display: grid; place-items: center; transition: background-color 0.15s, border-color 0.15s;
}
.check-box::after {
  content: ""; width: 4.5px; height: 8.5px; margin-top: -2px;
  border-right: 2px solid var(--on-primary); border-bottom: 2px solid var(--on-primary);
  transform: rotate(45deg) scale(0); transition: transform 0.15s var(--ease);
}
.check input:checked + .check-box { background: var(--primary); border-color: var(--primary); }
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
  padding: 7px 10px; border-radius: 8px;
  background: #1d1f24; color: #f1f1ef; font-size: 12px; line-height: 1.45;
  box-shadow: var(--shadow-md);
  animation: tip-in 0.12s ease-out;
}
@media (prefers-color-scheme: dark) { .tooltip { background: #2a2f38; } }
@keyframes tip-in { from { opacity: 0; transform: translateY(3px); } }
.tooltip.is-below { animation-name: tip-in-below; }
@keyframes tip-in-below { from { opacity: 0; transform: translateY(-3px); } }

/* collapse */
.collapse-in { animation: collapse-in 0.22s var(--ease); }
@keyframes collapse-in { from { opacity: 0; transform: translateY(-4px); } }

/* avatar */
.avatar {
  display: inline-grid; place-items: center; flex: none; border-radius: 50%;
  background: linear-gradient(135deg, var(--primary), color-mix(in srgb, var(--primary) 55%, var(--accent)));
  color: #fff; font-weight: 650; letter-spacing: 0.02em;
}

/* table */
.table-wrap { overflow-x: auto; min-width: 0; }
.table { width: 100%; border-collapse: separate; border-spacing: 0; font-size: 13.5px; }
.table th {
  text-align: left; font-size: 11.5px; font-weight: 600; letter-spacing: 0.04em; text-transform: uppercase;
  color: var(--text-3); padding: 10px 14px; border-bottom: 1px solid var(--border); white-space: nowrap;
  background: var(--surface-2);
}
.table td { padding: 12px 14px; border-bottom: 1px solid var(--border); vertical-align: middle; }
.table tbody tr:last-child td { border-bottom: 0; }
.table-dense th { padding: 8px 12px; }
.table-dense td { padding: 9px 12px; }
.table-hover tbody tr { cursor: pointer; transition: background-color 0.12s; }
.table-hover tbody tr:hover td { background: var(--hover); }
.table .right, .table th.right { text-align: right; }
.table td.top { vertical-align: top; }
.card > .table-wrap .table th:first-child { border-top-left-radius: var(--radius-lg); }
.card > .table-wrap .table th:last-child { border-top-right-radius: var(--radius-lg); }
.table tr.is-selected td { background: var(--primary-soft); }

/* drawer */
.drawer { position: fixed; inset: 0; z-index: 900; pointer-events: none; }
.drawer-backdrop { position: absolute; inset: 0; background: rgba(10, 12, 16, 0.45); opacity: 0; transition: opacity 0.25s; backdrop-filter: blur(2px); }
.drawer-panel { position: absolute; top: 0; bottom: 0; left: 0; transform: translateX(-102%); transition: transform 0.3s var(--ease); box-shadow: var(--shadow-md); }
.drawer.is-open { pointer-events: auto; }
.drawer.is-open .drawer-backdrop { opacity: 1; }
.drawer.is-open .drawer-panel { transform: none; }

/* 5. App shell ------------------------------------------------------------- */
.shell { display: flex; min-height: 100vh; }
.sidebar-slot { width: 248px; flex: none; position: sticky; top: 0; height: 100vh; align-self: flex-start; }
.sidebar {
  height: 100%; display: flex; flex-direction: column; overflow-y: auto;
  background: linear-gradient(180deg, var(--side-bg-2), var(--side-bg));
  color: var(--side-text); border-right: 1px solid var(--side-line);
}
.brand { display: flex; align-items: center; gap: 11px; padding: 20px 20px 18px; }
.brand-name { color: var(--side-text-strong); font-family: var(--font-display); font-weight: 650; font-size: 15px; letter-spacing: -0.01em; line-height: 1.2; }
.brand-sub { font-size: 11.5px; color: var(--side-text); opacity: 0.8; }
.nav-group { padding: 6px 12px; }
.nav-label { font-size: 10.5px; font-weight: 600; letter-spacing: 0.1em; text-transform: uppercase; color: var(--side-text); opacity: 0.55; padding: 10px 10px 6px; }
.nav-item {
  position: relative; display: flex; align-items: center; gap: 11px;
  height: 36px; padding: 0 10px; margin-bottom: 2px; border-radius: 8px;
  color: var(--side-text); text-decoration: none; font-size: 13.5px; font-weight: 500;
  transition: background-color 0.15s, color 0.15s;
}
.nav-item:hover { background: var(--side-hover); color: var(--side-text-strong); }
.nav-item.active { background: var(--side-active); color: var(--side-active-text); font-weight: 600; }
.nav-item.active::before {
  content: ""; position: absolute; left: -12px; top: 9px; bottom: 9px; width: 3px; border-radius: 0 3px 3px 0;
  background: var(--side-accent);
}
.nav-item .icon { opacity: 0.85; }
.nav-item.active .icon { opacity: 1; color: var(--side-accent-ink); }
.sidebar-foot { margin-top: auto; padding: 14px 20px 18px; border-top: 1px solid var(--side-line); font-size: 11.5px; opacity: 0.6; }

.main-col { flex: 1; min-width: 0; display: flex; flex-direction: column; }
.topbar {
  position: sticky; top: 0; z-index: 50;
  display: flex; align-items: center; gap: 12px;
  height: 64px; padding: 0 28px;
  background: color-mix(in srgb, var(--bg) 82%, transparent);
  backdrop-filter: saturate(1.4) blur(12px); -webkit-backdrop-filter: saturate(1.4) blur(12px);
  border-bottom: 1px solid var(--border);
}
.topbar-title { flex: 1; min-width: 0; font-family: var(--font-display); font-size: 19px; font-weight: 650; letter-spacing: -0.02em; }
.user-chip { display: flex; align-items: center; gap: 9px; padding: 4px 4px 4px 4px; }
.user-name { font-size: 13px; font-weight: 550; line-height: 1.2; }
.user-role { font-size: 11.5px; color: var(--text-2); line-height: 1.2; text-transform: capitalize; }
.page { width: 100%; max-width: 1320px; padding: 28px; animation: page-in 0.3s var(--ease); }
@keyframes page-in { from { opacity: 0; transform: translateY(4px); } }
@media (max-width: 899px) {
  .topbar { padding: 0 14px; height: 58px; }
  .page { padding: 16px; }
}

/* login */
.login-bg {
  min-height: 100vh; display: grid; place-items: center; padding: 20px;
  background:
    radial-gradient(1200px 600px at 10% -10%, color-mix(in srgb, var(--primary) 12%, transparent), transparent 60%),
    radial-gradient(900px 500px at 110% 110%, color-mix(in srgb, var(--accent) 10%, transparent), transparent 60%),
    var(--bg);
}
.login-card { width: 100%; max-width: 400px; }
.login-card .card-body { padding: 36px 34px 30px; }

/* 6. Page pieces ----------------------------------------------------------- */

/* stat tiles */
.stat-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(170px, 1fr)); gap: 12px; margin-bottom: 20px; }
.stat {
  position: relative; min-width: 0; padding: 14px 16px 13px;
  background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius);
  box-shadow: var(--shadow-xs);
}
.card .stat, .stat-row.inset .stat { background: var(--surface-2); box-shadow: none; }
.stat-label { font-size: 12px; color: var(--text-2); font-weight: 500; line-height: 1.4; }
.stat-value {
  font-family: var(--font-display); font-size: 24px; font-weight: 650; letter-spacing: -0.02em; line-height: 1.3; margin-top: 2px;
  font-variant-numeric: tabular-nums; white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
}
.stat-note { font-size: 12px; line-height: 1.4; margin-top: 2px; display: flex; align-items: center; gap: 6px; }
.stat-note::before { content: ""; width: 6px; height: 6px; border-radius: 50%; background: currentColor; flex: none; }
.tone-good { color: var(--success); } .tone-warn { color: var(--warning); } .tone-bad { color: var(--error); } .tone-neutral { color: var(--text-2); }
.stat-note.tone-neutral::before { display: none; }

/* chart bits */
.legend { display: flex; flex-wrap: wrap; column-gap: 16px; row-gap: 4px; margin-bottom: 8px; }
.legend-item { display: inline-flex; align-items: center; gap: 6px; font-size: 12px; color: var(--text-2); }
.tipbox {
  background: var(--surface); border: 1px solid var(--border); border-radius: 9px;
  padding: 8px 11px; box-shadow: var(--shadow-md); max-width: 320px; font-size: 12px; line-height: 1.5;
}
.tipbox-title { font-weight: 650; color: var(--text); }
.tipbox-line { color: var(--text-2); }
.recharts-wrapper text { font-family: var(--font); }

/* bars that grow in */
.growbar { position: relative; background: var(--surface-3); border-radius: 999px; }
.growbar-fill { height: 100%; border-radius: 999px; transition: width 1.1s var(--ease); }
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
.step.is-done::before, .step.is-active::before { background: var(--primary); }
.step-dot {
  position: relative; z-index: 1; width: 28px; height: 28px; border-radius: 50%;
  display: grid; place-items: center; font-size: 12px; font-weight: 650;
  background: var(--surface); color: var(--text-3); border: 1.5px solid var(--border-strong);
  transition: all 0.25s;
}
.compact .step-dot { width: 24px; height: 24px; font-size: 11px; }
.compact .step::before { top: 11px; right: calc(50% + 15px); left: calc(-50% + 15px); }
.step.is-done .step-dot { background: var(--primary); border-color: var(--primary); color: var(--on-primary); }
.step.is-active .step-dot { border-color: var(--primary); color: var(--primary); box-shadow: 0 0 0 4px var(--primary-soft); }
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
  border: 1px solid var(--border); border-radius: 8px; padding: 7px 6px 6px; text-align: center; background: var(--surface-2);
  position: relative; overflow: hidden;
}
.gpu-meter { position: absolute; left: 0; bottom: 0; height: 2px; background: var(--primary); opacity: 0.7; }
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
.codebox.dark { background: #0f1115; color: #d7dae0; border-color: #20242c; }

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
.feature-icon { width: 34px; height: 34px; border-radius: 9px; display: grid; place-items: center; flex: none; background: var(--primary-soft); color: var(--primary); }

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
  content: counter(s); position: absolute; left: 0; top: -1px; width: 24px; height: 24px; border-radius: 50%;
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
.best-figure { font-family: var(--font-display); font-size: 30px; font-weight: 650; letter-spacing: -0.03em; line-height: 1.1; display: flex; align-items: baseline; flex-wrap: wrap; }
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
.pill.is-active { background: var(--text); border-color: var(--text); color: var(--surface); }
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

/* ---------------------------------------------------------------- logo (Model Eval) */
.logo { display: inline-flex; align-items: center; gap: 0.5em; line-height: 1; }
.logo-word {
  font-family: var(--font-display); font-weight: 700; letter-spacing: -0.03em; white-space: nowrap;
  color: var(--text);
}
.sidebar .logo-word { color: var(--side-text-strong); }
.logo-grad {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, "Book Antiqua", Georgia, "Times New Roman", serif;
  font-style: italic; font-weight: 600; letter-spacing: -0.01em; font-size: 1.08em; padding-right: 0.08em;
  background: var(--logo-word);
  background-size: 220% 100%; background-position: 0% 50%;
  -webkit-background-clip: text; background-clip: text; color: transparent;
}
.logo-grad.is-animated { animation: logo-shimmer 8s ease-in-out infinite; }
@keyframes logo-shimmer { 0%, 60% { background-position: 0% 50%; } 85%, 100% { background-position: 100% 50%; } }

.logo-mark .logo-needle { transform-box: view-box; transform-origin: 24px 26px; }
.logo-mark .logo-reading { stroke-dasharray: 1; stroke-dashoffset: 0; }
.logo-mark .logo-frame { stroke-dasharray: 100; }
.logo-mark.is-animated .logo-needle { animation: logo-needle 1.1s cubic-bezier(0.25, 0.9, 0.3, 1.15) 0.15s both; }
.logo-mark.is-animated .logo-reading { animation: logo-reading 1.1s cubic-bezier(0.25, 0.9, 0.3, 1) 0.15s both; }
.logo-mark.is-animated .logo-frame { stroke-dasharray: 14 86; animation: logo-glint 6s linear 1.4s infinite; }
@keyframes logo-needle { from { transform: rotate(-125deg); } }
@keyframes logo-reading { from { stroke-dashoffset: 1; } }
@keyframes logo-glint {
  0% { stroke-dasharray: 100 0; stroke-dashoffset: 0; opacity: 0.85; }
  8% { stroke-dasharray: 14 86; opacity: 1; }
  45% { stroke-dasharray: 14 86; stroke-dashoffset: -100; opacity: 1; }
  53%, 100% { stroke-dasharray: 100 0; stroke-dashoffset: -100; opacity: 0.85; }
}
.logo-mark { transition: filter 0.2s ease; }
.logo:hover .logo-mark { filter: drop-shadow(0 2px 6px var(--logo-glow)); }

@media (prefers-reduced-motion: reduce) {
  .logo-grad.is-animated, .logo-mark.is-animated .logo-needle, .logo-mark.is-animated .logo-reading,
  .logo-mark.is-animated .logo-frame { animation: none !important; }
  .logo-mark.is-animated .logo-frame { stroke-dasharray: 100 0; }
}

