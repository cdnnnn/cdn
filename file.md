/* Model Eval frontend: full content of every file added or changed by the redesign (paths relative to frontend\frontend).
   Copy each file over the one at the same path. Deleted files are listed at the end. */


/* ===== FILE: package.json ===== */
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



/* ===== FILE: index.html ===== */
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <title>Model Eval</title>
    <meta name="theme-color" content="#f4f5f9" />
    <meta name="color-scheme" content="light only" />
    <meta name="description" content="Model Eval: deploy, evaluate and tune LLM serving." />
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>



/* ===== FILE: public/favicon.svg ===== */
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 48 48">
  <!-- Model Eval mark, "Peak M": same drawing as src/components/layout/Logo.tsx (static here) -->
  <defs>
    <linearGradient id="f" x1="6" y1="4" x2="42" y2="44" gradientUnits="userSpaceOnUse">
      <stop offset="0" stop-color="#10B981"/><stop offset="1" stop-color="#0EA5E9"/>
    </linearGradient>
    <linearGradient id="s" x1="0" y1="3" x2="0" y2="28" gradientUnits="userSpaceOnUse">
      <stop offset="0" stop-color="#fff" stop-opacity=".3"/><stop offset="1" stop-color="#fff" stop-opacity="0"/>
    </linearGradient>
  </defs>
  <rect x="3" y="3" width="42" height="42" rx="13" fill="url(#f)"/>
  <rect x="3" y="3" width="42" height="42" rx="13" fill="url(#s)"/>
  <rect x="3.5" y="3.5" width="41" height="41" rx="12.5" fill="none" stroke="#fff" stroke-opacity=".2"/>
  <g fill="none" stroke="#fff" stroke-linecap="round" stroke-linejoin="round">
    <path d="M11.5 34V17.5l8 10 8-10V34" stroke-width="3.6"/>
    <path d="M27.5 17.5l9-6" stroke-width="3" stroke-opacity=".7"/>
  </g>
  <circle cx="36.5" cy="11.5" r="3.4" fill="#fff"/>
</svg>



/* ===== FILE: src/main.tsx ===== */
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import App from "./App";
import "@fontsource-variable/jetbrains-mono";
import "./styles/app.css";
import "./styles/rich.css";

const queryClient = new QueryClient({
  defaultOptions: { queries: { retry: 1, refetchOnWindowFocus: false } },
});

// The look is CSS variables (src/styles/app.css, light mode only), so no theme provider is needed.
createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <QueryClientProvider client={queryClient}>
      <BrowserRouter>
        <App />
      </BrowserRouter>
    </QueryClientProvider>
  </StrictMode>,
);



/* ===== FILE: src/theme/theme.ts ===== */
// Model Eval theme. The look lives in src/styles/app.css as CSS variables; the app is light mode only.
// This file keeps the brand colour for code that draws it directly (charts).
// Emerald mist: #10B981 → #0EA5E9. Charts draw the main series in the emerald end.
export const BRAND_COLOR = "#10b981";
/** @deprecated kept for older imports; same as BRAND_COLOR */
export const BRAND_BLUE = BRAND_COLOR;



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

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.001ms !important; animation-iteration-count: 1 !important; transition-duration: 0.001ms !important; }
}



/* ===== FILE: src/styles/rich.css ===== */
/* ==========================================================================
   Rich layer: depth, texture, motion and a living navigation.
   Loaded after app.css (see main.tsx) and refines it without replacing it.
   Colours stay Emerald mist (#10B981 → #0EA5E9); the app stays light only.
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



/* ===== FILE: src/ui/index.tsx ===== */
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
export const useDark = (): boolean => false;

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




/* ===== FILE: src/ui/icons.tsx ===== */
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



/* ===== FILE: src/components/layout/AppShell.tsx ===== */
import { Suspense, useEffect, useLayoutEffect, useRef, useState, type ReactNode } from "react";
import { Link, NavLink, Outlet, useLocation, useNavigate } from "react-router-dom";
import { useQuery } from "@tanstack/react-query";
import { Avatar, cx, Drawer, IconButton, Loading, useUp } from "../../ui";
import {
  AddCircleIcon, BookIcon, ChevronLeftIcon, ChevronRightIcon, DashboardIcon, DocumentIcon, ExpandLessIcon, ExploreIcon,
  InsightsIcon, ListIcon, LogoutIcon, MenuIcon, SettingsIcon, TuneIcon,
} from "../../ui/icons";
import Logo, { APP_NAME } from "./Logo";
import { useLogout, useMe } from "../../hooks/useAuth";
import { get } from "../../api/client";
import type { Job } from "../../api/jobs";

const WIDTH = 264;
const COLLAPSED = 80;
const KEY = "me-sidebar";
const ACTIVE = ["queued", "preparing", "running"];

type NavItem = { to: string; label: string; icon: (s: number) => ReactNode };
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
      { to: "/recipes", label: "Recipes", icon: (s) => <BookIcon size={s} /> },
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
  "/recipes": { title: "Recipe library", section: "Insights", sub: "Proven serving configurations, ready to reuse.", icon: (s) => <BookIcon size={s} /> },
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
                <NavLink key={it.to} to={it.to} end={it.to === "/"} onClick={onNavigate} className="sb-link"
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
          </div>
          <span className="ph-sheen" key={`s${pathname}`} aria-hidden="true" />
        </header>
        <main className="page">
          {/* pages load on first visit (see App.tsx); the menu and header stay while one loads */}
          <div className="page-body" key={pathname}>
            <Suspense fallback={<Loading pad={64} />}>
              <Outlet />
            </Suspense>
          </div>
        </main>
      </div>
    </div>
  );
}



/* ===== FILE: src/components/layout/Logo.tsx ===== */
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



/* ===== FILE: src/components/common/chartKit.tsx ===== */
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
    grid: dark ? "#20253a" : "#e9efed",
    muted: dark ? "#6b7290" : "#9198ae",
    ink: dark ? "#c5c9de" : "#474d66",
    surface: dark ? "#0f1220" : "#FFFFFF",
    missed: dark ? "#4a5070" : "#b9bdcc",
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



/* ===== FILE: src/pages/Login/LoginPage.tsx ===== */
import { useState, type FormEvent } from "react";
import { Navigate, useNavigate } from "react-router-dom";
import { Alert, Button, TextField } from "../../ui";
import Logo, { APP_NAME } from "../../components/layout/Logo";
import { useLogin, useMe } from "../../hooks/useAuth";

export default function LoginPage() {
  const { data: me } = useMe();
  const login = useLogin();
  const navigate = useNavigate();
  const [username, setUsername] = useState("");
  const [password, setPassword] = useState("");
  const [touched, setTouched] = useState(false);

  if (me) return <Navigate to="/" replace />;

  const missing = touched && (!username.trim() || !password);
  const submit = (e: FormEvent) => {
    e.preventDefault();
    setTouched(true);
    if (!username.trim() || !password) return;
    login.mutate({ username: username.trim(), password }, { onSuccess: () => navigate("/", { replace: true }) });
  };

  return (
    <main className="login">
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
import { duration, num, pp, serverLabel } from "../../utils/format";

const tone = (v: number | null | undefined, target: number, below: Tone = "warn"): Tone =>
  v === null || v === undefined ? "neutral" : v >= target ? "good" : below;
const vsTarget = (v: number | null | undefined, target: number, unit = "") =>
  `target ${target}${unit}${v === null || v === undefined ? "" : v >= target ? " · on target" : " · below"}`;

/** "0-3,6" → {0,1,2,3,6} — the GPUs jobs may use on a server (others are shown greyed out). */
function allowedSet(text: string | undefined): Set<number> | null {
  const out = new Set<number>();
  for (const part of (text ?? "").replace(/\s/g, "").split(",")) {
    const m = /^(\d+)(?:-(\d+))?$/.exec(part);
    if (!m) { if (part) return null; continue; }
    for (let i = Number(m[1]); i <= Number(m[2] ?? m[1]); i++) out.add(i);
  }
  return out.size ? out : null;
}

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
        {gain !== null ? <> · <span className="c-success fw-600">+{gain}%</span> vs start</> : ""}{job.best ? ` · GSM8K ${pp(job.best.accuracy_delta_pp)}` : ""}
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
                      {c.gpus.length > 0 && (
                        <div className="gpu-grid">
                          {c.gpus.map((g) => {
                            const forJobs = allowedSet(s.allowed_gpus)?.has(g.index) ?? true;
                            return (
                              <div key={g.index} title={forJobs ? `${g.name ?? "GPU"} · used by jobs` : `${g.name ?? "GPU"} · not given to jobs (Settings → GPU servers)`}
                                   className={`gpu${forJobs ? "" : " is-off"}`}>
                                <div className="text-2xs muted">GPU {g.index}</div>
                                <div className="text-sm fw-700 num">{g.util_pct ?? "—"}%</div>
                                {!forJobs && <div className="text-2xs muted">not for jobs</div>}
                                {g.util_pct !== null && <span className="gpu-meter" style={{ width: `${Math.min(100, g.util_pct)}%` }} />}
                              </div>
                            );
                          })}
                        </div>
                      )}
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
                    <td className="muted num">{j.id}</td><td className="fw-500">{j.model_name}</td><td className="right num fw-600">{num(j.best?.tps_per_gpu)}</td>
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
                    <div className={cx("jl-best", j.best && "has")}>
                      <b>{j.best ? num(j.best.tps_per_gpu) : "—"}</b>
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



/* ===== FILE: src/pages/Jobs/SubmitJobPage.tsx ===== */
import { useState } from "react";
import { useNavigate, useSearchParams } from "react-router-dom";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { Alert, Button, Card, CardBody, CardHeader, Col, Grid, Row, Select, Tabs, TextArea, TextField } from "../../ui";
import { EditIcon, UploadIcon } from "../../ui/icons";
import BatchUpload from "./BatchUpload";
import { get, post } from "../../api/client";
import type { Job } from "../../api/jobs";
import type { Server, SettingsSection } from "../../api/types";
import { serverLabel } from "../../utils/format";

interface Form {
  model_name: string; model_path: string; base_accuracy: string; docker_command: string; image: string;
  thinking: string; max_tokens: string; temperature: string; presence_penalty: string; top_k: string;
  metric: string; concurrency: string; ttft_p95_ms: string; tpot_p95_ms: string; workload: string;
  fp8: string; bf16: string; nvfp4: string; draft: string; hf_model_id: string; pin: string; exclude: string;
  history_mode: string; priority: string;
}

const EMPTY: Form = {
  model_name: "", model_path: "", base_accuracy: "", docker_command: "", image: "",
  thinking: "recipe", max_tokens: "", temperature: "", presence_penalty: "", top_k: "",
  metric: "tps_per_gpu", concurrency: "64", ttft_p95_ms: "", tpot_p95_ms: "", workload: "random-8k-1k",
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
  // same limits as the server checks
  const pres = Number(f.presence_penalty);
  if (f.presence_penalty.trim() && (Number.isNaN(pres) || pres < -2 || pres > 2)) e.presence_penalty = "Between -2 and 2";
  const topK = Number(f.top_k);
  if (f.top_k.trim() && (!Number.isInteger(topK) || topK === 0 || topK < -1 || topK > 1000)) e.top_k = "-1 (off) or 1 to 1000";
  return e;
}

const opt = (v: string) => (v.trim() ? v.trim() : null);
const optNum = (v: string) => (v.trim() ? Number(v) : null);

export default function SubmitJobPage() {
  const [f, setF] = useState<Form>(EMPTY);
  const [errors, setErrors] = useState<Errors>({});
  const navigate = useNavigate();
  const [params, setParams] = useSearchParams();
  const mode = params.get("mode") === "yaml" ? "yaml" : "form";
  const qc = useQueryClient();
  const { data: servers } = useQuery({ queryKey: ["servers"], queryFn: () => get<Server[]>("/settings/servers") });
  const { data: perf } = useQuery({ queryKey: ["settings", "performance"], queryFn: () => get<SettingsSection>("/settings/performance") });
  const stabilityMin = Number(perf?.stability_minutes ?? 30);
  const target = servers?.find((s) => s.enabled && s.role === "test");
  const images = (target?.last_check?.images ?? []).filter((i) => i.sglang).map((i) => i.tag);

  const set = (k: keyof Form) => (e: { target: { value: string } }) => {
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
      workload: f.workload,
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
                  { value: "tps_per_gpu", label: "Throughput — tok/s per GPU" }, { value: "ttft", label: "Lowest TTFT" }, { value: "tpot", label: "Lowest TPOT" },
                ])}
              </Col>
              <Col xs={12} sm={4}>
                {select("concurrency", "Target concurrency", ["1", "16", "64", "256"].map((c) => ({ value: c, label: `c${c}` })))}
              </Col>
              <Col xs={12} sm={4}>
                {select("workload", "Workload", [
                  { value: "random-8k-1k", label: "8k in / 1k out (cookbook)" }, { value: "chat-1k-1k", label: "Chat 1k / 1k" },
                  { value: "reasoning-1k-8k", label: "Reasoning 1k / 8k" },
                ])}
              </Col>
              <Col xs={12} sm={6}>{field("ttft_p95_ms", "Limit: TTFT p95 (ms, optional)")}</Col>
              <Col xs={12} sm={6}>{field("tpot_p95_ms", "Limit: TPOT p95 (ms, optional)")}</Col>
            </Grid>

            {section(5, "Extra files", "optional")}
            <Grid gap={G}>
              <Col xs={12} sm={4}>{field("fp8", "FP8 checkpoint path")}</Col>
              <Col xs={12} sm={4}>{field("bf16", "BF16 checkpoint path")}</Col>
              <Col xs={12} sm={4}>{field("nvfp4", "NVFP4 checkpoint path")}</Col>
              <Col xs={12} sm={6}>{field("draft", "Draft model path (speculative decoding)")}</Col>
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
        <Card style={{ position: "sticky", top: 84 }}>
          <CardBody>
            <CardHeader title="What happens next" />
            <ol className="steps-list">
              <li>Checks the path, files and image on {target ? serverLabel(target) : "the GPU server"}; the recipe agent searches GitHub and LMSYS</li>
              <li>Waits until the server is free</li>
              <li>Baseline with the safest config</li>
              <li>Phase A — accuracy loop (GSM8K)</li>
              <li>Phase B — performance search, stops on plateau</li>
              <li>Re-test top 2 · full GSM8K · {stabilityMin}-min stability test</li>
              <li>Validation report + proposed deployment command</li>
            </ol>
            {!target && servers && <Alert tone="warning" className="mt-16">No GPU server with role “test” — add one in Settings.</Alert>}
          </CardBody>
        </Card>
      </Col>
    </Grid>
  );
}



/* ===== FILE: src/pages/Recipes/RecipesPage.tsx ===== */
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



/* ===== FILE: src/pages/Reports/ReportsPage.tsx ===== */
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



/* ===== FILE: src/pages/Explorer/ExplorerPage.tsx ===== */
import { useState } from "react";
import { useNavigate } from "react-router-dom";
import { useQuery } from "@tanstack/react-query";
import { Alert, Button, Card, CardBody, Col, Grid, Loading, Select, Table, TextField } from "../../ui";
import { ExploreIcon, SearchIcon } from "../../ui/icons";
import { get } from "../../api/client";
import type { ExplorerRow } from "../../api/jobs";
import { SourceChip, StatusChip } from "../../components/common/Chips";
import { dateTime, num, phaseLabel, pp } from "../../utils/format";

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
                    <td><SourceChip source={r.source} /></td>
                    <td className="right"><span className="rt-big num">{num(r.tps_per_gpu)}</span></td>
                    <td className="right nowrap num fw-600">{pp(r.accuracy_delta_pp)}</td>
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



/* ===== FILE: package-lock.json ===== */
{
  "name": "model-eval-frontend",
  "version": "1.0.0",
  "lockfileVersion": 3,
  "requires": true,
  "packages": {
    "": {
      "name": "model-eval-frontend",
      "version": "1.0.0",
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
    },
    "node_modules/@babel/code-frame": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/code-frame/-/code-frame-7.29.7.tgz",
      "integrity": "sha512-Aup7aUOfpbAUg2ROOJN6Iw5f9DMBlzu0mIkm/malLQFN/YQgO48wCj0Kxa3sEHJvPVFg7siR+qRInwXd2qhQKw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/helper-validator-identifier": "^7.29.7",
        "js-tokens": "^4.0.0",
        "picocolors": "^1.1.1"
      },
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/compat-data": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/compat-data/-/compat-data-7.29.7.tgz",
      "integrity": "sha512-locTkQyKvwIEgBzVrn8693ebc97F2U8ZHjbXwDXJ5Fn2TCpNwTlKcaKLkdHop5c/icOFE7qt7Q9JC5hnKNa6Gg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/core": {
      "version": "7.29.13",
      "resolved": "https://registry.npmjs.org/@babel/core/-/core-7.29.13.tgz",
      "integrity": "sha512-j1nvOQCZYSgp7HLmisnCXFTpVvFODiijQ9QHkORfGKWH6YDtskTEeCJS7eV545GZ9UBzrq0e2xsOd5QQ5PjIqw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/code-frame": "^7.29.7",
        "@babel/generator": "^7.29.13",
        "@babel/helper-compilation-targets": "^7.29.13",
        "@babel/helper-module-transforms": "^7.29.13",
        "@babel/helpers": "^7.29.13",
        "@babel/parser": "^7.29.13",
        "@babel/template": "^7.29.7",
        "@babel/traverse": "^7.29.13",
        "@babel/types": "^7.29.11",
        "@jridgewell/remapping": "^2.3.5",
        "convert-source-map": "^2.0.0",
        "debug": "^4.1.0",
        "gensync": "^1.0.0-beta.2",
        "json5": "^2.2.3",
        "semver": "^6.3.1"
      },
      "engines": {
        "node": ">=6.9.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/babel"
      }
    },
    "node_modules/@babel/core/node_modules/convert-source-map": {
      "version": "2.0.0",
      "resolved": "https://registry.npmjs.org/convert-source-map/-/convert-source-map-2.0.0.tgz",
      "integrity": "sha512-Kvp459HrV2FEJ1CAsi1Ku+MY3kasH19TFykTz2xWmMeq6bk2NU3XXvfJ+Q61m0xktWwt+1HSYf3JZsTms3aRJg==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/@babel/generator": {
      "version": "7.29.14",
      "resolved": "https://registry.npmjs.org/@babel/generator/-/generator-7.29.14.tgz",
      "integrity": "sha512-qSY56jgW5JnSXzuekLVil6zaOQxOCtOHidr65KkaMBw772IuAY28Qx4ZykAcDn8+FRF15qk80XzKwgSc/RYW6g==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/parser": "^7.29.14",
        "@babel/types": "^7.29.14",
        "@jridgewell/gen-mapping": "^0.3.12",
        "@jridgewell/trace-mapping": "^0.3.28",
        "jsesc": "^3.0.2"
      },
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/helper-compilation-targets": {
      "version": "7.29.13",
      "resolved": "https://registry.npmjs.org/@babel/helper-compilation-targets/-/helper-compilation-targets-7.29.13.tgz",
      "integrity": "sha512-8WxJ4/Vmes3ghacj8VOJy3NW8eyHiFY/4thU/LSBuBE470+igjR/j1ZTNn8fV5VdNrLx6iXUwig526UdOvfP0w==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/compat-data": "^7.29.7",
        "@babel/helper-validator-option": "^7.29.7",
        "browserslist": "^4.24.0",
        "lru-cache": "^5.1.1",
        "semver": "^6.3.1"
      },
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/helper-globals": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/helper-globals/-/helper-globals-7.29.7.tgz",
      "integrity": "sha512-3nQVUAtvkKH9zahfWgw96Jc/uFOmjACE1kQz82E2lqWmHBgjzbNlsC22nuQTfahmWeQtTq5nQ/4Nnd2A1wj4zA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/helper-module-imports": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/helper-module-imports/-/helper-module-imports-7.29.7.tgz",
      "integrity": "sha512-ejHwrQQYcm9xnTivShn2IDOlIzInN34AXskvq9QicvCtEzq1Vzclu/tKF8Jq1Cg8JG2GL6/EmjgsCT7lXepE3g==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/traverse": "^7.29.7",
        "@babel/types": "^7.29.7"
      },
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/helper-module-transforms": {
      "version": "7.29.14",
      "resolved": "https://registry.npmjs.org/@babel/helper-module-transforms/-/helper-module-transforms-7.29.14.tgz",
      "integrity": "sha512-2XDvQVd9JESaOgGc4jT2/jquTAO7ppA5noTZQqH+MmZ89yjCzScLwtCPbWtkPZylL+TLWR49IwWmk+QkRR4GsA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/helper-module-imports": "^7.29.7",
        "@babel/helper-validator-identifier": "^7.29.7",
        "@babel/traverse": "^7.29.14"
      },
      "engines": {
        "node": ">=6.9.0"
      },
      "peerDependencies": {
        "@babel/core": "^7.0.0"
      }
    },
    "node_modules/@babel/helper-plugin-utils": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/helper-plugin-utils/-/helper-plugin-utils-7.29.7.tgz",
      "integrity": "sha512-G7sHYigPY17oO5SYWnfD/0MTBwVR781S/JI643e/JhUYgVgWE/61SoW3NH9KWUKyKq5LVh3npif99Wkt6j86Jw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/helper-string-parser": {
      "version": "7.29.14",
      "resolved": "https://registry.npmjs.org/@babel/helper-string-parser/-/helper-string-parser-7.29.14.tgz",
      "integrity": "sha512-CXvKMFvM80ihI7Vox9jb+kQjnyjESQNPM+vB7U0Zz6TWuZA+Z/FL0QPMH300h33qJtIx+REeBhXqWOPW48TcAQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/helper-validator-identifier": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/helper-validator-identifier/-/helper-validator-identifier-7.29.7.tgz",
      "integrity": "sha512-qehxGkRj55h/ff8EMaJ+cYhyaKlHIxqYDn682wQD7RNp9UujOQsHog2uS0r2vzr4pW+sXf90NeeayjcNaX3fFg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/helper-validator-option": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/helper-validator-option/-/helper-validator-option-7.29.7.tgz",
      "integrity": "sha512-N9ZErrD+yW5geCDtBqnOoxmR8+tNKiGuxKlDpuJxfsqpa2dFcexaziGAE/qoHLiDDreVNMupxGmSoNlyvsA3gw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/helpers": {
      "version": "7.29.14",
      "resolved": "https://registry.npmjs.org/@babel/helpers/-/helpers-7.29.14.tgz",
      "integrity": "sha512-6E3Mi1r0B0umq6vmZa4/78q+64fqO2YY0THUdjDPKUCKhNb0yQy5NQIaPHCSD3ryTgiTss//P4JsWS80AsZ6LQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/template": "^7.29.7",
        "@babel/types": "^7.29.14"
      },
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/parser": {
      "version": "7.29.14",
      "resolved": "https://registry.npmjs.org/@babel/parser/-/parser-7.29.14.tgz",
      "integrity": "sha512-VL220vXuyO2z3rNIQwY7ftj9UwpqOt+33sH+sBWkOekbsSR2g7EEMnOx24ZlCH0xOA3DM/33SifVFGbnJD8r/w==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/types": "^7.29.14"
      },
      "bin": {
        "parser": "bin/babel-parser.js"
      },
      "engines": {
        "node": ">=6.0.0"
      }
    },
    "node_modules/@babel/plugin-transform-react-jsx-self": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/plugin-transform-react-jsx-self/-/plugin-transform-react-jsx-self-7.29.7.tgz",
      "integrity": "sha512-TL0hMc9xzy86VD31nUiwzd5otRAcyEPcsegCxolO0PvcXuH1v0kECe/UIznYFihpkvU5wg/jk4v0TTEFfm53fw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/helper-plugin-utils": "^7.29.7"
      },
      "engines": {
        "node": ">=6.9.0"
      },
      "peerDependencies": {
        "@babel/core": "^7.0.0-0"
      }
    },
    "node_modules/@babel/plugin-transform-react-jsx-source": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/plugin-transform-react-jsx-source/-/plugin-transform-react-jsx-source-7.29.7.tgz",
      "integrity": "sha512-06IyK09H3wi4cGbhDBwp5gUGo0IKtnYa8tyTiephirPCK6fbobVGiXMMI5zLQ4aKEYP3wZ3ArU44o+8KMrSG/Q==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/helper-plugin-utils": "^7.29.7"
      },
      "engines": {
        "node": ">=6.9.0"
      },
      "peerDependencies": {
        "@babel/core": "^7.0.0-0"
      }
    },
    "node_modules/@babel/runtime": {
      "version": "7.29.14",
      "resolved": "https://registry.npmjs.org/@babel/runtime/-/runtime-7.29.14.tgz",
      "integrity": "sha512-Y5tqevQaUAZhhj82BpYMNC1ssvLQTVAfwKdm8iy8qwmhvC2/CpcAu8OC+QEtjM7pMk7knx83u1Qj8gzkicyelw==",
      "license": "MIT",
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/template": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/template/-/template-7.29.7.tgz",
      "integrity": "sha512-puq+Gf35oI24FeN11LkoUQFqv9uwNeWpxXZi/Ji3rRIoKAzKnxRaZ+Gkj0vKS9ZCiTESfng1N9LyOyXvo+m+Gg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/code-frame": "^7.29.7",
        "@babel/parser": "^7.29.7",
        "@babel/types": "^7.29.7"
      },
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/traverse": {
      "version": "7.29.14",
      "resolved": "https://registry.npmjs.org/@babel/traverse/-/traverse-7.29.14.tgz",
      "integrity": "sha512-RAdQJrBgmIH1FWvN0X+1hoDxzMzlP4cv/1Zi4dn4tG1H0cTb+rw7CzUxQJhp1f4ANd8j5vH3fy8BAWFGkBDEsA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/code-frame": "^7.29.7",
        "@babel/generator": "^7.29.14",
        "@babel/helper-globals": "^7.29.7",
        "@babel/parser": "^7.29.14",
        "@babel/template": "^7.29.7",
        "@babel/types": "^7.29.14",
        "debug": "^4.3.1"
      },
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/types": {
      "version": "7.29.14",
      "resolved": "https://registry.npmjs.org/@babel/types/-/types-7.29.14.tgz",
      "integrity": "sha512-UjI/dKmwJwT9pOszJitq2G6EObZPnsZUfdCr92z2TlF3EZK9J3EdfOKUrCzHl6wFthbzwhzl1Soc/UIwxRiq6w==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/helper-string-parser": "^7.29.14",
        "@babel/helper-validator-identifier": "^7.29.7"
      },
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@esbuild/aix-ppc64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/aix-ppc64/-/aix-ppc64-0.21.5.tgz",
      "integrity": "sha512-1SDgH6ZSPTlggy1yI6+Dbkiz8xzpHJEVAlF/AM1tHPLsf5STom9rwtjE4hKAF20FfXXNTFqEYXyJNWh1GiZedQ==",
      "cpu": [
        "ppc64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "aix"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/android-arm": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/android-arm/-/android-arm-0.21.5.tgz",
      "integrity": "sha512-vCPvzSjpPHEi1siZdlvAlsPxXl7WbOVUBBAowWug4rJHb68Ox8KualB+1ocNvT5fjv6wpkX6o/iEpbDrf68zcg==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/android-arm64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/android-arm64/-/android-arm64-0.21.5.tgz",
      "integrity": "sha512-c0uX9VAUBQ7dTDCjq+wdyGLowMdtR/GoC2U5IYk/7D1H1JYC0qseD7+11iMP2mRLN9RcCMRcjC4YMclCzGwS/A==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/android-x64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/android-x64/-/android-x64-0.21.5.tgz",
      "integrity": "sha512-D7aPRUUNHRBwHxzxRvp856rjUHRFW1SdQATKXH2hqA0kAZb1hKmi02OpYRacl0TxIGz/ZmXWlbZgjwWYaCakTA==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/darwin-arm64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/darwin-arm64/-/darwin-arm64-0.21.5.tgz",
      "integrity": "sha512-DwqXqZyuk5AiWWf3UfLiRDJ5EDd49zg6O9wclZ7kUMv2WRFr4HKjXp/5t8JZ11QbQfUS6/cRCKGwYhtNAY88kQ==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/darwin-x64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/darwin-x64/-/darwin-x64-0.21.5.tgz",
      "integrity": "sha512-se/JjF8NlmKVG4kNIuyWMV/22ZaerB+qaSi5MdrXtd6R08kvs2qCN4C09miupktDitvh8jRFflwGFBQcxZRjbw==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/freebsd-arm64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/freebsd-arm64/-/freebsd-arm64-0.21.5.tgz",
      "integrity": "sha512-5JcRxxRDUJLX8JXp/wcBCy3pENnCgBR9bN6JsY4OmhfUtIHe3ZW0mawA7+RDAcMLrMIZaf03NlQiX9DGyB8h4g==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "freebsd"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/freebsd-x64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/freebsd-x64/-/freebsd-x64-0.21.5.tgz",
      "integrity": "sha512-J95kNBj1zkbMXtHVH29bBriQygMXqoVQOQYA+ISs0/2l3T9/kj42ow2mpqerRBxDJnmkUDCaQT/dfNXWX/ZZCQ==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "freebsd"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/linux-arm": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-arm/-/linux-arm-0.21.5.tgz",
      "integrity": "sha512-bPb5AHZtbeNGjCKVZ9UGqGwo8EUu4cLq68E95A53KlxAPRmUyYv2D6F0uUI65XisGOL1hBP5mTronbgo+0bFcA==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/linux-arm64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-arm64/-/linux-arm64-0.21.5.tgz",
      "integrity": "sha512-ibKvmyYzKsBeX8d8I7MH/TMfWDXBF3db4qM6sy+7re0YXya+K1cem3on9XgdT2EQGMu4hQyZhan7TeQ8XkGp4Q==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/linux-ia32": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-ia32/-/linux-ia32-0.21.5.tgz",
      "integrity": "sha512-YvjXDqLRqPDl2dvRODYmmhz4rPeVKYvppfGYKSNGdyZkA01046pLWyRKKI3ax8fbJoK5QbxblURkwK/MWY18Tg==",
      "cpu": [
        "ia32"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/linux-loong64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-loong64/-/linux-loong64-0.21.5.tgz",
      "integrity": "sha512-uHf1BmMG8qEvzdrzAqg2SIG/02+4/DHB6a9Kbya0XDvwDEKCoC8ZRWI5JJvNdUjtciBGFQ5PuBlpEOXQj+JQSg==",
      "cpu": [
        "loong64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/linux-mips64el": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-mips64el/-/linux-mips64el-0.21.5.tgz",
      "integrity": "sha512-IajOmO+KJK23bj52dFSNCMsz1QP1DqM6cwLUv3W1QwyxkyIWecfafnI555fvSGqEKwjMXVLokcV5ygHW5b3Jbg==",
      "cpu": [
        "mips64el"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/linux-ppc64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-ppc64/-/linux-ppc64-0.21.5.tgz",
      "integrity": "sha512-1hHV/Z4OEfMwpLO8rp7CvlhBDnjsC3CttJXIhBi+5Aj5r+MBvy4egg7wCbe//hSsT+RvDAG7s81tAvpL2XAE4w==",
      "cpu": [
        "ppc64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/linux-riscv64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-riscv64/-/linux-riscv64-0.21.5.tgz",
      "integrity": "sha512-2HdXDMd9GMgTGrPWnJzP2ALSokE/0O5HhTUvWIbD3YdjME8JwvSCnNGBnTThKGEB91OZhzrJ4qIIxk/SBmyDDA==",
      "cpu": [
        "riscv64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/linux-s390x": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-s390x/-/linux-s390x-0.21.5.tgz",
      "integrity": "sha512-zus5sxzqBJD3eXxwvjN1yQkRepANgxE9lgOW2qLnmr8ikMTphkjgXu1HR01K4FJg8h1kEEDAqDcZQtbrRnB41A==",
      "cpu": [
        "s390x"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/linux-x64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-x64/-/linux-x64-0.21.5.tgz",
      "integrity": "sha512-1rYdTpyv03iycF1+BhzrzQJCdOuAOtaqHTWJZCWvijKD2N5Xu0TtVC8/+1faWqcP9iBCWOmjmhoH94dH82BxPQ==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/netbsd-x64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/netbsd-x64/-/netbsd-x64-0.21.5.tgz",
      "integrity": "sha512-Woi2MXzXjMULccIwMnLciyZH4nCIMpWQAs049KEeMvOcNADVxo0UBIQPfSmxB3CWKedngg7sWZdLvLczpe0tLg==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "netbsd"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/openbsd-x64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/openbsd-x64/-/openbsd-x64-0.21.5.tgz",
      "integrity": "sha512-HLNNw99xsvx12lFBUwoT8EVCsSvRNDVxNpjZ7bPn947b8gJPzeHWyNVhFsaerc0n3TsbOINvRP2byTZ5LKezow==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "openbsd"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/sunos-x64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/sunos-x64/-/sunos-x64-0.21.5.tgz",
      "integrity": "sha512-6+gjmFpfy0BHU5Tpptkuh8+uw3mnrvgs+dSPQXQOv3ekbordwnzTVEb4qnIvQcYXq6gzkyTnoZ9dZG+D4garKg==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "sunos"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/win32-arm64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/win32-arm64/-/win32-arm64-0.21.5.tgz",
      "integrity": "sha512-Z0gOTd75VvXqyq7nsl93zwahcTROgqvuAcYDUr+vOv8uHhNSKROyU961kgtCD1e95IqPKSQKH7tBTslnS3tA8A==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/win32-ia32": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/win32-ia32/-/win32-ia32-0.21.5.tgz",
      "integrity": "sha512-SWXFF1CL2RVNMaVs+BBClwtfZSvDgtL//G/smwAc5oVK/UPu2Gu9tIaRgFmYFFKrmg3SyAjSrElf0TiJ1v8fYA==",
      "cpu": [
        "ia32"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@esbuild/win32-x64": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/@esbuild/win32-x64/-/win32-x64-0.21.5.tgz",
      "integrity": "sha512-tQd/1efJuzPC6rCFwEvLtci/xNFcTZknmXs98FYDfGE4wP9ClFV98nyKrzJKVPMhdDnjzLhdUyMX4PsQAPjwIw==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/@fontsource-variable/jetbrains-mono": {
      "version": "5.3.0",
      "resolved": "https://registry.npmjs.org/@fontsource-variable/jetbrains-mono/-/jetbrains-mono-5.3.0.tgz",
      "integrity": "sha512-F32xpS2NsGYoQi2ADSkKTgpJj7ozajsGgDJ8woTnqjmIB+dxDIqImjl4pXZVEExu8UFZ2ndhmX18EBS/hdz3Lw==",
      "license": "OFL-1.1",
      "funding": {
        "url": "https://github.com/sponsors/ayuhito"
      }
    },
    "node_modules/@jridgewell/gen-mapping": {
      "version": "0.3.13",
      "resolved": "https://registry.npmjs.org/@jridgewell/gen-mapping/-/gen-mapping-0.3.13.tgz",
      "integrity": "sha512-2kkt/7niJ6MgEPxF0bYdQ6etZaA+fQvDcLKckhy1yIQOzaoKjBBjSj63/aLVjYE3qhRt5dvM+uUyfCg6UKCBbA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@jridgewell/sourcemap-codec": "^1.5.0",
        "@jridgewell/trace-mapping": "^0.3.24"
      }
    },
    "node_modules/@jridgewell/remapping": {
      "version": "2.3.5",
      "resolved": "https://registry.npmjs.org/@jridgewell/remapping/-/remapping-2.3.5.tgz",
      "integrity": "sha512-LI9u/+laYG4Ds1TDKSJW2YPrIlcVYOwi2fUC6xB43lueCjgxV4lffOCZCtYFiH6TNOX+tQKXx97T4IKHbhyHEQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@jridgewell/gen-mapping": "^0.3.5",
        "@jridgewell/trace-mapping": "^0.3.24"
      }
    },
    "node_modules/@jridgewell/resolve-uri": {
      "version": "3.1.3",
      "resolved": "https://registry.npmjs.org/@jridgewell/resolve-uri/-/resolve-uri-3.1.3.tgz",
      "integrity": "sha512-lhTtjtoEArWBjismtfS761S9Hlyn+nIZqOZVYoZ1Xn82PMNMVnk+jj/NhC4fAXGTs7ydONcJiR5vyQBTMDu27g==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6.0.0"
      }
    },
    "node_modules/@jridgewell/sourcemap-codec": {
      "version": "1.6.0",
      "resolved": "https://registry.npmjs.org/@jridgewell/sourcemap-codec/-/sourcemap-codec-1.6.0.tgz",
      "integrity": "sha512-T7jf+5zgsZHwNJ4lvQ7/aezbyk0nNX+zJVWpmHA7VYsEx7a7qr5Rg5IbtJFqkgze5Y2sruq1RUY8Q837Od7iFw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/@jridgewell/trace-mapping": {
      "version": "0.3.31",
      "resolved": "https://registry.npmjs.org/@jridgewell/trace-mapping/-/trace-mapping-0.3.31.tgz",
      "integrity": "sha512-zzNR+SdQSDJzc8joaeP8QQoCQr8NuYx2dIIytl1QeBEZHJ9uW6hebsrYgbz8hJwUQao3TWCMtmfV8Nu1twOLAw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@jridgewell/resolve-uri": "^3.1.0",
        "@jridgewell/sourcemap-codec": "^1.4.14"
      }
    },
    "node_modules/@remix-run/router": {
      "version": "1.19.2",
      "resolved": "https://registry.npmjs.org/@remix-run/router/-/router-1.19.2.tgz",
      "integrity": "sha512-baiMx18+IMuD1yyvOGaHM9QrVUPGGG0jC+z+IPHnRJWUAUvaKuWKyE8gjDj2rzv3sz9zOGoRSPgeBVHRhZnBlA==",
      "license": "MIT",
      "engines": {
        "node": ">=14.0.0"
      }
    },
    "node_modules/@rollup/rollup-android-arm-eabi": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-android-arm-eabi/-/rollup-android-arm-eabi-4.68.5.tgz",
      "integrity": "sha512-4iPGohjhOlA8ovAwOrHcbsLFw2X0lG49y2iWSlyLrRLJMO47D+XNM930CcGVQKPUpCsDfCdK3BV0y1ki6OBdhw==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ]
    },
    "node_modules/@rollup/rollup-android-arm64": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-android-arm64/-/rollup-android-arm64-4.68.5.tgz",
      "integrity": "sha512-mBK6NsYThYGRkGy8uX7fODOIT0YHz9UyvtYv/fhqdfEZw8Sg2kPiuUsQ8OmzRfq5ve0nHqZVDz2zLOy1xVaVzQ==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ]
    },
    "node_modules/@rollup/rollup-android-x64": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-android-x64/-/rollup-android-x64-4.68.5.tgz",
      "integrity": "sha512-8D/A3B5bsLlBcVGsUN+IWcA0wreB+Fvmvs3PLBHyEq3itxGefdPsubG/tPHvezUKPTDAh05YoutzsVFDxkcrJQ==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ]
    },
    "node_modules/@rollup/rollup-darwin-arm64": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-darwin-arm64/-/rollup-darwin-arm64-4.68.5.tgz",
      "integrity": "sha512-xJVTzKZnwwQsQ5WA9cV4Q8l1SVYF9UyVa/3ECoCFfgtow4MUt7HcI3AB8Hwa/4790fimHPXzYfsuyMp67ErQ8w==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ]
    },
    "node_modules/@rollup/rollup-darwin-x64": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-darwin-x64/-/rollup-darwin-x64-4.68.5.tgz",
      "integrity": "sha512-0Ft351J6xgaXhBtsRtV1qC1iFRSGzOoEpqbfIw5kPA1/R2ldOON8IVHx15XK6X46OI1QvxkETmWT+BIQxfHiOQ==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ]
    },
    "node_modules/@rollup/rollup-freebsd-arm64": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-freebsd-arm64/-/rollup-freebsd-arm64-4.68.5.tgz",
      "integrity": "sha512-crcRf4EJ792/UuuPf8QduPogDOS9t6E7Mlkvgk8KSBQ/r+ZYyL4VKLEg4GmNmz4AUjq/Mr+4fHJ/RqtCFXq47w==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "freebsd"
      ]
    },
    "node_modules/@rollup/rollup-freebsd-x64": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-freebsd-x64/-/rollup-freebsd-x64-4.68.5.tgz",
      "integrity": "sha512-6SrbCoHnaFiipnX4TsDnQ74Zd8puOFQma6WdXDvnh0/Oy5Ash2RbNbeOdfbQNQOyNZe65eAg/G/U+EOoaR284w==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "freebsd"
      ]
    },
    "node_modules/@rollup/rollup-linux-arm-gnueabihf": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-arm-gnueabihf/-/rollup-linux-arm-gnueabihf-4.68.5.tgz",
      "integrity": "sha512-Du8EftwTEY5i9H/VmLrvHrv8W4WpnLSvlT4/th5zQR10baXOQM/8Vn+q4MkNZrWwwulUuhuAUItevugalTNCLA==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-arm-musleabihf": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-arm-musleabihf/-/rollup-linux-arm-musleabihf-4.68.5.tgz",
      "integrity": "sha512-eT4t5h+qexha98N75YpiKMY1XDfimwkVL4TCHgQXr3JRFEqRacd38ldXB7dAAi5G62Mkuxlvw7VBHe5UXY2UHw==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-arm64-gnu": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-arm64-gnu/-/rollup-linux-arm64-gnu-4.68.5.tgz",
      "integrity": "sha512-jUsTbXqgd+cJlwgKePc56J8Yie+JZRWl7xiViSR2eQuloZ26PzWCS7ZJrCEZRmY7vrqhnvnbj6fP1ikinE0dfQ==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-arm64-musl": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-arm64-musl/-/rollup-linux-arm64-musl-4.68.5.tgz",
      "integrity": "sha512-HHjSkN3VAI8ZD45xEO4WcV5+yUB04vpR0r5g0ayLX8YfafV61hAIWoh8Qa22HujnxEtOXYDstF4qKbWGicI2RA==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-loong64-gnu": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-loong64-gnu/-/rollup-linux-loong64-gnu-4.68.5.tgz",
      "integrity": "sha512-Y//CvF+v/RiwP6ZscB23xFU+x8BtSbRpwEnVb6140X1TBqSjrZwQwdH/hRCG2FKBaUF2sWsOVjdeZ5UmsF5Cqg==",
      "cpu": [
        "loong64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-loong64-musl": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-loong64-musl/-/rollup-linux-loong64-musl-4.68.5.tgz",
      "integrity": "sha512-O3fyuDSEV+sXQNTfVfZFPCdc5QymYVxS4PT7YXxsouO/LZhmYy8y6xNZJx9tBQCiR96c2sBfRNLRztkhnvahcg==",
      "cpu": [
        "loong64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-ppc64-gnu": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-ppc64-gnu/-/rollup-linux-ppc64-gnu-4.68.5.tgz",
      "integrity": "sha512-xIzFIoRROEVGJZBc/ljGteOcF/sA6Hjuz+x3zHNdcFc24xlVenPm3RPTOJfNvNVF0MZTyfGq1YYIhG4Tj/nYiA==",
      "cpu": [
        "ppc64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-ppc64-musl": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-ppc64-musl/-/rollup-linux-ppc64-musl-4.68.5.tgz",
      "integrity": "sha512-srRfsMFnBDxlmpXwlStiwUSQ/4jCbR4u4i52pZg+bV+Anni0V5EmDeHGZ4YbmTIvM+XhcvEecFcjHmZWFWzVpA==",
      "cpu": [
        "ppc64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-riscv64-gnu": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-riscv64-gnu/-/rollup-linux-riscv64-gnu-4.68.5.tgz",
      "integrity": "sha512-hkrVfI5WMnWaZg0vaM8DlJCRlIUhaRa3Z2BT99AuFl739uIcOnnvpYr7kVhUiPuCvHvWEPgExtXtgNRpBDuxbw==",
      "cpu": [
        "riscv64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-riscv64-musl": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-riscv64-musl/-/rollup-linux-riscv64-musl-4.68.5.tgz",
      "integrity": "sha512-ZWDUe13obQhNg0qD1pkft3aWBZgDD26TO3ADvuJ2T9SN/T3h632VRVc+GDCjgRzEnd8a8yCOkl9opkkTPxhF0Q==",
      "cpu": [
        "riscv64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-s390x-gnu": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-s390x-gnu/-/rollup-linux-s390x-gnu-4.68.5.tgz",
      "integrity": "sha512-9TsAn9NJQv5NsyGS4yOmJZGlM2ASrzQXC6pc6hrjduk5QwtoapONtooLiDSJlPq6+IAwhS2AdJ9+B8tidcdh5w==",
      "cpu": [
        "s390x"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-x64-gnu": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-x64-gnu/-/rollup-linux-x64-gnu-4.68.5.tgz",
      "integrity": "sha512-JK5S9YhArjVwuetZ9nf6/GdpiXLl7DAVTdRUpF40wVMQNq28hkBrQI1+xy9sqjqtPvW08xagGPfBCBj5wLerZA==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-x64-musl": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-x64-musl/-/rollup-linux-x64-musl-4.68.5.tgz",
      "integrity": "sha512-pF0UxfDULcfZhdp5azfIvTW5c++AYjYs0Q8iTCzVCVzVH9+9e0Ah0vIZS3MIZbO7GoyPjTuPjAcUgQQvYbM81A==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-openbsd-x64": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-openbsd-x64/-/rollup-openbsd-x64-4.68.5.tgz",
      "integrity": "sha512-5bkgrD3xTj4pVAaKZ/D+GBWfWaJtorYRdj8i7nHcCsalDaIgiGVmCb/KucTO8P80UXCcPnqMJGcCS4xM94qsbw==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "openbsd"
      ]
    },
    "node_modules/@rollup/rollup-openharmony-arm64": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-openharmony-arm64/-/rollup-openharmony-arm64-4.68.5.tgz",
      "integrity": "sha512-Fu+Jd8JWALOrVQdXTBfqUgkDXqWYqWAfjrpvSuvqYOVaSfwwi2wc9TORUEbbyd/8dsAmHLi04K9FnIwnjvWoJQ==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "openharmony"
      ]
    },
    "node_modules/@rollup/rollup-win32-arm64-msvc": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-win32-arm64-msvc/-/rollup-win32-arm64-msvc-4.68.5.tgz",
      "integrity": "sha512-WX+jUzphTWxca8eKMPtNSTW58aW6TxScbKQ3Tc0Nagjwrysy1Bu0Wl7BUt5STCPB+WM0EisGFFAyjfZ952f/JA==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ]
    },
    "node_modules/@rollup/rollup-win32-ia32-msvc": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-win32-ia32-msvc/-/rollup-win32-ia32-msvc-4.68.5.tgz",
      "integrity": "sha512-z7EKzmD+jJQ3/ISVQSBkLptuUhtYcPf9Vamg8Ovf2jnZMN/Zvf5xCxHPh+TWPoUx9knc1al4EIOi6c9XayVXyQ==",
      "cpu": [
        "ia32"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ]
    },
    "node_modules/@rollup/rollup-win32-x64-gnu": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-win32-x64-gnu/-/rollup-win32-x64-gnu-4.68.5.tgz",
      "integrity": "sha512-VnHYErHaF8wRwdvq0A92NHmE1/u0sbuSgyTgGyOrH1vO14GWhu9aXERntg9SPnZoyK/LM+X4YawBE4g1FNkLBA==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ]
    },
    "node_modules/@rollup/rollup-win32-x64-msvc": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-win32-x64-msvc/-/rollup-win32-x64-msvc-4.68.5.tgz",
      "integrity": "sha512-gVfBrzSqeYl0/QRJegeK9njmGxojS3oiU9cAHNY0wU22AjS44dGzt4WnnuYsTCNO8P40H4Ulykg8cxq2zWWo9Q==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ]
    },
    "node_modules/@tanstack/query-core": {
      "version": "5.59.0",
      "resolved": "https://registry.npmjs.org/@tanstack/query-core/-/query-core-5.59.0.tgz",
      "integrity": "sha512-WGD8uIhX6/deH/tkZqPNcRyAhDUqs729bWKoByYHSogcshXfFbppOdTER5+qY7mFvu8KEFJwT0nxr8RfPTVh0Q==",
      "license": "MIT",
      "funding": {
        "type": "github",
        "url": "https://github.com/sponsors/tannerlinsley"
      }
    },
    "node_modules/@tanstack/react-query": {
      "version": "5.59.0",
      "resolved": "https://registry.npmjs.org/@tanstack/react-query/-/react-query-5.59.0.tgz",
      "integrity": "sha512-YDXp3OORbYR+8HNQx+lf4F73NoiCmCcSvZvgxE29OifmQFk0sBlO26NWLHpcNERo92tVk3w+JQ53/vkcRUY1hA==",
      "license": "MIT",
      "dependencies": {
        "@tanstack/query-core": "5.59.0"
      },
      "funding": {
        "type": "github",
        "url": "https://github.com/sponsors/tannerlinsley"
      },
      "peerDependencies": {
        "react": "^18 || ^19"
      }
    },
    "node_modules/@types/babel__core": {
      "version": "7.20.5",
      "resolved": "https://registry.npmjs.org/@types/babel__core/-/babel__core-7.20.5.tgz",
      "integrity": "sha512-qoQprZvz5wQFJwMDqeseRXWv3rqMvhgpbXFfVyWhbx9X47POIA6i/+dXefEmZKoAgOaTdaIgNSMqMIU61yRyzA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/parser": "^7.20.7",
        "@babel/types": "^7.20.7",
        "@types/babel__generator": "*",
        "@types/babel__template": "*",
        "@types/babel__traverse": "*"
      }
    },
    "node_modules/@types/babel__generator": {
      "version": "7.27.0",
      "resolved": "https://registry.npmjs.org/@types/babel__generator/-/babel__generator-7.27.0.tgz",
      "integrity": "sha512-ufFd2Xi92OAVPYsy+P4n7/U7e68fex0+Ee8gSG9KX7eo084CWiQ4sdxktvdl0bOPupXtVJPY19zk6EwWqUQ8lg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/types": "^7.0.0"
      }
    },
    "node_modules/@types/babel__template": {
      "version": "7.4.4",
      "resolved": "https://registry.npmjs.org/@types/babel__template/-/babel__template-7.4.4.tgz",
      "integrity": "sha512-h/NUaSyG5EyxBIp8YRxo4RMe2/qQgvyowRwVMzhYhBCONbW8PUsg4lkFMrhgZhUe5z3L3MiLDuvyJ/CaPa2A8A==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/parser": "^7.1.0",
        "@babel/types": "^7.0.0"
      }
    },
    "node_modules/@types/babel__traverse": {
      "version": "7.28.0",
      "resolved": "https://registry.npmjs.org/@types/babel__traverse/-/babel__traverse-7.28.0.tgz",
      "integrity": "sha512-8PvcXf70gTDZBgt9ptxJ8elBeBjcLOAcOtoO/mPJjtji1+CdGbHgm77om1GrsPxsiE+uXIpNSK64UYaIwQXd4Q==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/types": "^7.28.2"
      }
    },
    "node_modules/@types/d3-array": {
      "version": "3.2.2",
      "resolved": "https://registry.npmjs.org/@types/d3-array/-/d3-array-3.2.2.tgz",
      "integrity": "sha512-hOLWVbm7uRza0BYXpIIW5pxfrKe0W+D5lrFiAEYR+pb6w3N2SwSMaJbXdUfSEv+dT4MfHBLtn5js0LAWaO6otw==",
      "license": "MIT"
    },
    "node_modules/@types/d3-color": {
      "version": "3.1.3",
      "resolved": "https://registry.npmjs.org/@types/d3-color/-/d3-color-3.1.3.tgz",
      "integrity": "sha512-iO90scth9WAbmgv7ogoq57O9YpKmFBbmoEoCHDB2xMBY0+/KVrqAaCDyCE16dUspeOvIxFFRI+0sEtqDqy2b4A==",
      "license": "MIT"
    },
    "node_modules/@types/d3-ease": {
      "version": "3.0.2",
      "resolved": "https://registry.npmjs.org/@types/d3-ease/-/d3-ease-3.0.2.tgz",
      "integrity": "sha512-NcV1JjO5oDzoK26oMzbILE6HW7uVXOHLQvHshBUW4UMdZGfiY6v5BeQwh9a9tCzv+CeefZQHJt5SRgK154RtiA==",
      "license": "MIT"
    },
    "node_modules/@types/d3-interpolate": {
      "version": "3.0.4",
      "resolved": "https://registry.npmjs.org/@types/d3-interpolate/-/d3-interpolate-3.0.4.tgz",
      "integrity": "sha512-mgLPETlrpVV1YRJIglr4Ez47g7Yxjl1lj7YKsiMCb27VJH9W8NVM6Bb9d8kkpG/uAQS5AmbA48q2IAolKKo1MA==",
      "license": "MIT",
      "dependencies": {
        "@types/d3-color": "*"
      }
    },
    "node_modules/@types/d3-path": {
      "version": "3.1.1",
      "resolved": "https://registry.npmjs.org/@types/d3-path/-/d3-path-3.1.1.tgz",
      "integrity": "sha512-VMZBYyQvbGmWyWVea0EHs/BwLgxc+MKi1zLDCONksozI4YJMcTt8ZEuIR4Sb1MMTE8MMW49v0IwI5+b7RmfWlg==",
      "license": "MIT"
    },
    "node_modules/@types/d3-scale": {
      "version": "4.0.9",
      "resolved": "https://registry.npmjs.org/@types/d3-scale/-/d3-scale-4.0.9.tgz",
      "integrity": "sha512-dLmtwB8zkAeO/juAMfnV+sItKjlsw2lKdZVVy6LRr0cBmegxSABiLEpGVmSJJ8O08i4+sGR6qQtb6WtuwJdvVw==",
      "license": "MIT",
      "dependencies": {
        "@types/d3-time": "*"
      }
    },
    "node_modules/@types/d3-shape": {
      "version": "3.2.0",
      "resolved": "https://registry.npmjs.org/@types/d3-shape/-/d3-shape-3.2.0.tgz",
      "integrity": "sha512-kVd74ta9eof3eJOvbNd1vGKS/XERRyQbT26Og63hIsvDO84cjD5gEOhsXf26w3FSoNlPVz84DOFcKv/oou+fMw==",
      "license": "MIT",
      "dependencies": {
        "@types/d3-path": "*"
      }
    },
    "node_modules/@types/d3-time": {
      "version": "3.0.4",
      "resolved": "https://registry.npmjs.org/@types/d3-time/-/d3-time-3.0.4.tgz",
      "integrity": "sha512-yuzZug1nkAAaBlBBikKZTgzCeA+k1uy4ZFwWANOfKw5z5LRhV0gNA7gNkKm7HoK+HRN0wX3EkxGk0fpbWhmB7g==",
      "license": "MIT"
    },
    "node_modules/@types/d3-timer": {
      "version": "3.0.2",
      "resolved": "https://registry.npmjs.org/@types/d3-timer/-/d3-timer-3.0.2.tgz",
      "integrity": "sha512-Ps3T8E8dZDam6fUyNiMkekK3XUsaUEik+idO9/YjPtfj2qruF8tFBXS7XhtE4iIXBLxhmLjP3SXpLhVf21I9Lw==",
      "license": "MIT"
    },
    "node_modules/@types/estree": {
      "version": "1.0.10",
      "resolved": "https://registry.npmjs.org/@types/estree/-/estree-1.0.10.tgz",
      "integrity": "sha512-lTyOMnOcmRBzdCv6/4zUZCrEhV0xrqQiUZBZtVcbmLHBXKLnN8q89v/wKRF/Q0HbwVsqbIG3o5HDoFl9sduM+g==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/@types/prop-types": {
      "version": "15.7.15",
      "resolved": "https://registry.npmjs.org/@types/prop-types/-/prop-types-15.7.15.tgz",
      "integrity": "sha512-F6bEyamV9jKGAFBEmlQnesRPGOQqS2+Uwi0Em15xenOxHaf2hv6L8YCVn3rPdPJOiJfPiCnLIRyvwVaqMY3MIw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/@types/react": {
      "version": "18.3.11",
      "resolved": "https://registry.npmjs.org/@types/react/-/react-18.3.11.tgz",
      "integrity": "sha512-r6QZ069rFTjrEYgFdOck1gK7FLVsgJE7tTz0pQBczlBNUhBNk0MQH4UbnFSwjpQLMkLzgqvBBa+qGpLje16eTQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@types/prop-types": "*",
        "csstype": "^3.0.2"
      }
    },
    "node_modules/@types/react-dom": {
      "version": "18.3.0",
      "resolved": "https://registry.npmjs.org/@types/react-dom/-/react-dom-18.3.0.tgz",
      "integrity": "sha512-EhwApuTmMBmXuFOikhQLIBUn6uFg81SwLMOAUgodJF14SOBOCMdU04gDoYi0WOJJHD144TL32z4yDqCW3dnkQg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@types/react": "*"
      }
    },
    "node_modules/@vitejs/plugin-react": {
      "version": "4.3.2",
      "resolved": "https://registry.npmjs.org/@vitejs/plugin-react/-/plugin-react-4.3.2.tgz",
      "integrity": "sha512-hieu+o05v4glEBucTcKMK3dlES0OeJlD9YVOAPraVMOInBCwzumaIFiUjr4bHK7NPgnAHgiskUoceKercrN8vg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/core": "^7.25.2",
        "@babel/plugin-transform-react-jsx-self": "^7.24.7",
        "@babel/plugin-transform-react-jsx-source": "^7.24.7",
        "@types/babel__core": "^7.20.5",
        "react-refresh": "^0.14.2"
      },
      "engines": {
        "node": "^14.18.0 || >=16.0.0"
      },
      "peerDependencies": {
        "vite": "^4.2.0 || ^5.0.0"
      }
    },
    "node_modules/baseline-browser-mapping": {
      "version": "2.11.38",
      "resolved": "https://registry.npmjs.org/baseline-browser-mapping/-/baseline-browser-mapping-2.11.38.tgz",
      "integrity": "sha512-rMgy5YW7x28SMfXHLlVZDBqlWzYZ0x2rVR/6FWrNBF0chjigARK1H6nM0hKA1Um3kPOlkQFVtjJs00d2N1ezuw==",
      "dev": true,
      "license": "Apache-2.0",
      "bin": {
        "baseline-browser-mapping": "dist/cli.cjs"
      },
      "engines": {
        "node": ">=6.0.0"
      }
    },
    "node_modules/browserslist": {
      "version": "4.29.6",
      "resolved": "https://registry.npmjs.org/browserslist/-/browserslist-4.29.6.tgz",
      "integrity": "sha512-CmVVIQ3RVc5HxYEc9X84GvxK/C8C1wH8TlKAiO7uTxF8PDwt7r8t9Qk3J9NkMOVzX5O/HbLv3yzxZg9HPrnI9w==",
      "dev": true,
      "funding": [
        {
          "type": "opencollective",
          "url": "https://opencollective.com/browserslist"
        },
        {
          "type": "tidelift",
          "url": "https://tidelift.com/funding/github/npm/browserslist"
        },
        {
          "type": "github",
          "url": "https://github.com/sponsors/ai"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "baseline-browser-mapping": "^2.11.37",
        "caniuse-lite": "^1.0.30001826",
        "electron-to-chromium": "^1.5.486",
        "node-releases": "^2.0.64",
        "update-browserslist-db": "^1.4.0"
      },
      "bin": {
        "browserslist": "cli.js"
      },
      "engines": {
        "node": "^6 || ^7 || ^8 || ^9 || ^10 || ^11 || ^12 || >=13.7"
      }
    },
    "node_modules/caniuse-lite": {
      "version": "1.0.30001826",
      "resolved": "https://registry.npmjs.org/caniuse-lite/-/caniuse-lite-1.0.30001826.tgz",
      "integrity": "sha512-wTB+9tIbLro/BCXwLuNV1meHE4L9dS6dArMDwgYfNBPMYScqClHyGunhkCSDtHhe/69Xl0sHlKgBVZ+fNsYtWA==",
      "dev": true,
      "funding": [
        {
          "type": "opencollective",
          "url": "https://opencollective.com/browserslist"
        },
        {
          "type": "tidelift",
          "url": "https://tidelift.com/funding/github/npm/caniuse-lite"
        },
        {
          "type": "github",
          "url": "https://github.com/sponsors/ai"
        }
      ],
      "license": "CC-BY-4.0"
    },
    "node_modules/clsx": {
      "version": "2.1.1",
      "resolved": "https://registry.npmjs.org/clsx/-/clsx-2.1.1.tgz",
      "integrity": "sha512-eYm0QWBtUrBWZWG0d386OGAw16Z995PiOVo2B7bjWSbHedGl5e0ZWaq65kOGgUSNesEIDkB9ISbTg/JK9dhCZA==",
      "license": "MIT",
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/csstype": {
      "version": "3.2.4",
      "resolved": "https://registry.npmjs.org/csstype/-/csstype-3.2.4.tgz",
      "integrity": "sha512-PoKaoPzQapnEoqUSnHx1u6W6ku8CVEgKsnpmmzU3m1nwkidpPBQ8V/Zq2+bWNrsOKoKLwTGdbx6xF7BXP1zLVQ==",
      "license": "MIT"
    },
    "node_modules/d3-array": {
      "version": "3.2.5",
      "resolved": "https://registry.npmjs.org/d3-array/-/d3-array-3.2.5.tgz",
      "integrity": "sha512-Th8qGXoBalmWsstpkuhmBuTsBQIFqYOJtjlBvNVvBfJ8E3uYusBUwUR8HU20U0qKKQkgCvKyR1YjiozWadk5QA==",
      "license": "ISC",
      "dependencies": {
        "internmap": "1 - 2"
      },
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/d3-color": {
      "version": "3.1.1",
      "resolved": "https://registry.npmjs.org/d3-color/-/d3-color-3.1.1.tgz",
      "integrity": "sha512-lfab8x0Bj0UO7SNsY8dZSbNIA6ipbkE3X0NG9nqjCu6CfCHZseuDnOSJY7hidKrjpP++i1M2qT+FlAdPKYRilA==",
      "license": "ISC",
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/d3-ease": {
      "version": "3.0.2",
      "resolved": "https://registry.npmjs.org/d3-ease/-/d3-ease-3.0.2.tgz",
      "integrity": "sha512-B5znKqRmKROAN4oHWQ50W/qisVjA9GXh2WMsVKdFVp4DxWmcrOsweqgUOUVsv5th96kwaZlokU6SlV4J3gak1w==",
      "license": "BSD-3-Clause",
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/d3-format": {
      "version": "3.1.3",
      "resolved": "https://registry.npmjs.org/d3-format/-/d3-format-3.1.3.tgz",
      "integrity": "sha512-+F+/49swqmGuQJmSKnVMIDH/QkEFV5li9QRj0xm/KhyAUBv099O5PrvpQFxBp24PYph17Mnvt9mjKQV0ii0nMA==",
      "license": "ISC",
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/d3-interpolate": {
      "version": "3.0.2",
      "resolved": "https://registry.npmjs.org/d3-interpolate/-/d3-interpolate-3.0.2.tgz",
      "integrity": "sha512-IRzGU62DtxhvsnSTWMQIdnoZ6gA+BCWwBon1EJI6SjoN595799b6z/QRBzXfFhE8iupUPp3042yBNo0STPqnzQ==",
      "license": "ISC",
      "dependencies": {
        "d3-color": "1 - 3"
      },
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/d3-path": {
      "version": "3.1.1",
      "resolved": "https://registry.npmjs.org/d3-path/-/d3-path-3.1.1.tgz",
      "integrity": "sha512-jsbgV8zIT38ReB9O7X7gcLndTQRONSqNNd+oGIaTBdUug4r5jFmp0N6RY9R5GWbdUDucn0qoTGyfjapT4tDhcg==",
      "license": "ISC",
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/d3-scale": {
      "version": "4.0.3",
      "resolved": "https://registry.npmjs.org/d3-scale/-/d3-scale-4.0.3.tgz",
      "integrity": "sha512-66cWobCNzcMvlfoaDHCxuIv9TBUWG1BLOWdv9kHHFuCr1JdqAWPvTmsaEYDD5NRMyWZ5+7u0GqiCDfMXMqh3hg==",
      "license": "ISC",
      "dependencies": {
        "d3-array": "2.10.0 - 3",
        "d3-format": "1 - 3",
        "d3-interpolate": "1.2.0 - 3",
        "d3-time": "2.1.1 - 3",
        "d3-time-format": "2 - 4"
      },
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/d3-shape": {
      "version": "3.2.1",
      "resolved": "https://registry.npmjs.org/d3-shape/-/d3-shape-3.2.1.tgz",
      "integrity": "sha512-dm2o+lbKdzg9tY7GEag/dB9hcbodLfwkE/DkvqbELJXaMz0yKzWWhZqhbI7CKubukA7HnRyz0avdtvi7EPxPvw==",
      "license": "ISC",
      "dependencies": {
        "d3-path": "^3.1.1"
      },
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/d3-time": {
      "version": "3.1.1",
      "resolved": "https://registry.npmjs.org/d3-time/-/d3-time-3.1.1.tgz",
      "integrity": "sha512-Ze7rjrhMzdeulh0/hjcfFj7XLAHOfowtEMfsoG6DU866HPynQNW7Wfen6hzXcqKTv8XzxvF6Hzr5XD6bMHr2ug==",
      "license": "ISC",
      "dependencies": {
        "d3-array": "2 - 3"
      },
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/d3-time-format": {
      "version": "4.1.1",
      "resolved": "https://registry.npmjs.org/d3-time-format/-/d3-time-format-4.1.1.tgz",
      "integrity": "sha512-22XaqjyCjpqgda20erhsOjGmC3vvYwTNYniKAd45W5UWLDF43moeOuV9qYpRqobIlsnK0UhnKZjUUJm3VgORUA==",
      "license": "ISC",
      "dependencies": {
        "d3-time": "1 - 3"
      },
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/d3-timer": {
      "version": "3.0.2",
      "resolved": "https://registry.npmjs.org/d3-timer/-/d3-timer-3.0.2.tgz",
      "integrity": "sha512-1Il1aliroVSErrv5aulRBxAY+7+DnaoLIWGd1C6SsBTWDeobWiP/V69vwb8vT6abR1kKwaNe1196pmaQ1fK90A==",
      "license": "ISC",
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/debug": {
      "version": "4.4.3",
      "resolved": "https://registry.npmjs.org/debug/-/debug-4.4.3.tgz",
      "integrity": "sha512-RGwwWnwQvkVfavKVt22FGLw+xYSdzARwm0ru6DhTVA3umU5hZc28V3kO4stgYryrTlLpuvgI9GiijltAjNbcqA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "ms": "^2.1.3"
      },
      "engines": {
        "node": ">=6.0"
      },
      "peerDependenciesMeta": {
        "supports-color": {
          "optional": true
        }
      }
    },
    "node_modules/decimal.js-light": {
      "version": "2.5.1",
      "resolved": "https://registry.npmjs.org/decimal.js-light/-/decimal.js-light-2.5.1.tgz",
      "integrity": "sha512-qIMFpTMZmny+MMIitAB6D7iVPEorVw6YQRWkvarTkT4tBeSLLiHzcwj6q0MmYSFCiVpiqPJTJEYIrpcPzVEIvg==",
      "license": "MIT"
    },
    "node_modules/dom-helpers": {
      "version": "5.2.1",
      "resolved": "https://registry.npmjs.org/dom-helpers/-/dom-helpers-5.2.1.tgz",
      "integrity": "sha512-nRCa7CK3VTrM2NmGkIy4cbK7IZlgBE/PYMn55rrXefr5xXDP0LdtfPnblFDoVdcAfslJ7or6iqAUnx0CCGIWQA==",
      "license": "MIT",
      "dependencies": {
        "@babel/runtime": "^7.8.7",
        "csstype": "^3.0.2"
      }
    },
    "node_modules/electron-to-chromium": {
      "version": "1.5.487",
      "resolved": "https://registry.npmjs.org/electron-to-chromium/-/electron-to-chromium-1.5.487.tgz",
      "integrity": "sha512-qWotOhQYeYEj+DK4+Y+cfPj44qiC6ETIiWtJLfmDJydED2BJJ7loPA4SfBbbrMI6X/X3tryJgxnY9nxsO545Zw==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/esbuild": {
      "version": "0.21.5",
      "resolved": "https://registry.npmjs.org/esbuild/-/esbuild-0.21.5.tgz",
      "integrity": "sha512-mg3OPMV4hXywwpoDxu3Qda5xCKQi+vCTZq8S9J/EpkhB2HzKXq4SNFZE3+NK93JYxc8VMSep+lOUSC/RVKaBqw==",
      "dev": true,
      "hasInstallScript": true,
      "license": "MIT",
      "bin": {
        "esbuild": "bin/esbuild"
      },
      "engines": {
        "node": ">=12"
      },
      "optionalDependencies": {
        "@esbuild/aix-ppc64": "0.21.5",
        "@esbuild/android-arm": "0.21.5",
        "@esbuild/android-arm64": "0.21.5",
        "@esbuild/android-x64": "0.21.5",
        "@esbuild/darwin-arm64": "0.21.5",
        "@esbuild/darwin-x64": "0.21.5",
        "@esbuild/freebsd-arm64": "0.21.5",
        "@esbuild/freebsd-x64": "0.21.5",
        "@esbuild/linux-arm": "0.21.5",
        "@esbuild/linux-arm64": "0.21.5",
        "@esbuild/linux-ia32": "0.21.5",
        "@esbuild/linux-loong64": "0.21.5",
        "@esbuild/linux-mips64el": "0.21.5",
        "@esbuild/linux-ppc64": "0.21.5",
        "@esbuild/linux-riscv64": "0.21.5",
        "@esbuild/linux-s390x": "0.21.5",
        "@esbuild/linux-x64": "0.21.5",
        "@esbuild/netbsd-x64": "0.21.5",
        "@esbuild/openbsd-x64": "0.21.5",
        "@esbuild/sunos-x64": "0.21.5",
        "@esbuild/win32-arm64": "0.21.5",
        "@esbuild/win32-ia32": "0.21.5",
        "@esbuild/win32-x64": "0.21.5"
      }
    },
    "node_modules/escalade": {
      "version": "3.2.0",
      "resolved": "https://registry.npmjs.org/escalade/-/escalade-3.2.0.tgz",
      "integrity": "sha512-WUj2qlxaQtO4g6Pq5c29GTcWGDyd8itL8zTlipgECz3JesAiiOKotd8JU6otB3PACgG6xkJUyVhboMS+bje/jA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/eventemitter3": {
      "version": "4.0.7",
      "resolved": "https://registry.npmjs.org/eventemitter3/-/eventemitter3-4.0.7.tgz",
      "integrity": "sha512-8guHBZCwKnFhYdHr2ysuRWErTwhoN2X8XELRlrRwpmfeY2jjuUN4taQMsULKUVo1K4DvZl+0pgfyoysHxvmvEw==",
      "license": "MIT"
    },
    "node_modules/fast-equals": {
      "version": "5.4.5",
      "resolved": "https://registry.npmjs.org/fast-equals/-/fast-equals-5.4.5.tgz",
      "integrity": "sha512-yKEpcFuRPu/pTQL2VB8YKE2yFldrLlIsoWtJeBnAdqEhvu21OgkFT0C8njf/xYc2LSZGEr3K9JGjthHJxnVLvQ==",
      "license": "MIT",
      "engines": {
        "node": ">=6.0.0"
      }
    },
    "node_modules/fsevents": {
      "version": "2.3.3",
      "resolved": "https://registry.npmjs.org/fsevents/-/fsevents-2.3.3.tgz",
      "integrity": "sha512-5xoDfX+fL7faATnagmWPpbFtwh/R77WmMMqqHGS65C3vvB0YHrgF+B1YmZ3441tMj5n63k0212XNoJwzlhffQw==",
      "dev": true,
      "hasInstallScript": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": "^8.16.0 || ^10.6.0 || >=11.0.0"
      }
    },
    "node_modules/gensync": {
      "version": "1.0.0-beta.2",
      "resolved": "https://registry.npmjs.org/gensync/-/gensync-1.0.0-beta.2.tgz",
      "integrity": "sha512-3hN7NaskYvMDLQY55gnW3NQ+mesEAepTqlg+VEbj7zzqEMBVNhzcGYYeqFo/TlYz6eQiFcp1HcsCZO+nGgS8zg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/internmap": {
      "version": "2.0.3",
      "resolved": "https://registry.npmjs.org/internmap/-/internmap-2.0.3.tgz",
      "integrity": "sha512-5Hh7Y1wQbvY5ooGgPbDaL5iYLAPzMTUrjMulskHLH6wnv/A+1q5rgEaiuqEjB+oxGXIVZs1FF+R/KPN3ZSQYYg==",
      "license": "ISC",
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/js-tokens": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/js-tokens/-/js-tokens-4.0.0.tgz",
      "integrity": "sha512-RdJUflcE3cUzKiMqQgsCu06FPu9UdIJO0beYbPhHN4k6apgJtifcoCtT9bcxOpYBtpD2kCM6Sbzg4CausW/PKQ==",
      "license": "MIT"
    },
    "node_modules/jsesc": {
      "version": "3.1.0",
      "resolved": "https://registry.npmjs.org/jsesc/-/jsesc-3.1.0.tgz",
      "integrity": "sha512-/sM3dO2FOzXjKQhJuo0Q173wf2KOo8t4I8vHy6lF9poUp7bKT0/NHE8fPX23PwfhnykfqnC2xRxOnVw5XuGIaA==",
      "dev": true,
      "license": "MIT",
      "bin": {
        "jsesc": "bin/jsesc"
      },
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/json5": {
      "version": "2.2.3",
      "resolved": "https://registry.npmjs.org/json5/-/json5-2.2.3.tgz",
      "integrity": "sha512-XmOWe7eyHYH14cLdVPoyg+GOH3rYX++KpzrylJwSW98t3Nk+U8XOl8FWKOgwtzdb8lXGf6zYwDUzeHMWfxasyg==",
      "dev": true,
      "license": "MIT",
      "bin": {
        "json5": "lib/cli.js"
      },
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/lodash": {
      "version": "4.18.1",
      "resolved": "https://registry.npmjs.org/lodash/-/lodash-4.18.1.tgz",
      "integrity": "sha512-dMInicTPVE8d1e5otfwmmjlxkZoUpiVLwyeTdUsi/Caj/gfzzblBcCE5sRHV/AsjuCmxWrte2TNGSYuCeCq+0Q==",
      "license": "MIT"
    },
    "node_modules/loose-envify": {
      "version": "1.4.0",
      "resolved": "https://registry.npmjs.org/loose-envify/-/loose-envify-1.4.0.tgz",
      "integrity": "sha512-lyuxPGr/Wfhrlem2CL/UcnUc1zcqKAImBDzukY7Y5F/yQiNdko6+fRLevlw1HgMySw7f611UIY408EtxRSoK3Q==",
      "license": "MIT",
      "dependencies": {
        "js-tokens": "^3.0.0 || ^4.0.0"
      },
      "bin": {
        "loose-envify": "cli.js"
      }
    },
    "node_modules/lru-cache": {
      "version": "5.1.1",
      "resolved": "https://registry.npmjs.org/lru-cache/-/lru-cache-5.1.1.tgz",
      "integrity": "sha512-KpNARQA3Iwv+jTA0utUVVbrh+Jlrr1Fv0e56GGzAFOXN7dk/FviaDW8LHmK52DlcH4WP2n6gI8vN1aesBFgo9w==",
      "dev": true,
      "license": "ISC",
      "dependencies": {
        "yallist": "^3.0.2"
      }
    },
    "node_modules/ms": {
      "version": "2.1.3",
      "resolved": "https://registry.npmjs.org/ms/-/ms-2.1.3.tgz",
      "integrity": "sha512-6FlzubTLZG3J2a/NVCAleEhjzq5oxgHyaCU9yYXvcLsvoVaHJq/s5xXI6/XXP6tz7R9xAOtHnSO/tXtF3WRTlA==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/nanoid": {
      "version": "3.3.20",
      "resolved": "https://registry.npmjs.org/nanoid/-/nanoid-3.3.20.tgz",
      "integrity": "sha512-uKdg2G3GNCKQn9byYOpxbGqrT2fGO5KRt5J/8b3pok8rT6qxGWF6hxMyJiEYtAf+FVyYuD9hRaDqX5uPFYJ4ZQ==",
      "dev": true,
      "funding": [
        {
          "type": "github",
          "url": "https://github.com/sponsors/ai"
        }
      ],
      "license": "MIT",
      "bin": {
        "nanoid": "bin/nanoid.cjs"
      },
      "engines": {
        "node": "^10 || ^12 || ^13.7 || ^14 || >=15.0.1"
      }
    },
    "node_modules/node-releases": {
      "version": "2.0.64",
      "resolved": "https://registry.npmjs.org/node-releases/-/node-releases-2.0.64.tgz",
      "integrity": "sha512-zAPCKqMcnqs2nGy6nlkm7JduFseiBJy3EXHGLh+8pFR+TxGCBxxiEN21+UROU5CKwX/f4TlUcYjiM+vs/tsyxw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/object-assign": {
      "version": "4.1.1",
      "resolved": "https://registry.npmjs.org/object-assign/-/object-assign-4.1.1.tgz",
      "integrity": "sha512-rJgTQnkUnH1sFw8yT6VSU3zD3sWmu6sZhIseY8VX+GRu3P6F7Fu+JNDoXfklElbLJSnc3FUQHVe4cU5hj+BcUg==",
      "license": "MIT",
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/picocolors": {
      "version": "1.1.1",
      "resolved": "https://registry.npmjs.org/picocolors/-/picocolors-1.1.1.tgz",
      "integrity": "sha512-xceH2snhtb5M9liqDsmEw56le376mTZkEX/jEb/RxNFyegNul7eNslCXP9FDj/Lcu0X8KEyMceP2ntpaHrDEVA==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/postcss": {
      "version": "8.5.33",
      "resolved": "https://registry.npmjs.org/postcss/-/postcss-8.5.33.tgz",
      "integrity": "sha512-RVHEU9/Pp1Fnjr/MpAJsZoADukCKhfIi15OunEYiGktIkYLkPVvC1sioWolGDS7XByMTx9m/IGbro0Js13zhnQ==",
      "dev": true,
      "funding": [
        {
          "type": "opencollective",
          "url": "https://opencollective.com/postcss/"
        },
        {
          "type": "tidelift",
          "url": "https://tidelift.com/funding/github/npm/postcss"
        },
        {
          "type": "github",
          "url": "https://github.com/sponsors/ai"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "nanoid": "^3.3.20",
        "picocolors": "^1.1.1",
        "source-map-js": "^1.2.2"
      },
      "engines": {
        "node": "^10 || ^12 || >=14"
      }
    },
    "node_modules/prop-types": {
      "version": "15.8.1",
      "resolved": "https://registry.npmjs.org/prop-types/-/prop-types-15.8.1.tgz",
      "integrity": "sha512-oj87CgZICdulUohogVAR7AjlC0327U4el4L6eAvOqCeudMDVU0NThNaV+b9Df4dXgSP1gXMTnPdhfe/2qDH5cg==",
      "license": "MIT",
      "dependencies": {
        "loose-envify": "^1.4.0",
        "object-assign": "^4.1.1",
        "react-is": "^16.13.1"
      }
    },
    "node_modules/prop-types/node_modules/react-is": {
      "version": "16.13.1",
      "resolved": "https://registry.npmjs.org/react-is/-/react-is-16.13.1.tgz",
      "integrity": "sha512-24e6ynE2H+OKt4kqsOvNd8kBpV65zoxbA4BVsEOB3ARVWQki/DHzaUoC5KuON/BiccDaCCTZBuOcfZs70kR8bQ==",
      "license": "MIT"
    },
    "node_modules/react": {
      "version": "18.3.1",
      "resolved": "https://registry.npmjs.org/react/-/react-18.3.1.tgz",
      "integrity": "sha512-wS+hAgJShR0KhEvPJArfuPVN1+Hz1t0Y6n5jLrGQbkb4urgPE/0Rve+1kMB1v/oWgHgm4WIcV+i7F2pTVj+2iQ==",
      "license": "MIT",
      "dependencies": {
        "loose-envify": "^1.1.0"
      },
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/react-dom": {
      "version": "18.3.1",
      "resolved": "https://registry.npmjs.org/react-dom/-/react-dom-18.3.1.tgz",
      "integrity": "sha512-5m4nQKp+rZRb09LNH59GM4BxTh9251/ylbKIbpe7TpGxfJ+9kv6BLkLBXIjjspbgbnIBNqlI23tRnTWT0snUIw==",
      "license": "MIT",
      "dependencies": {
        "loose-envify": "^1.1.0",
        "scheduler": "^0.23.2"
      },
      "peerDependencies": {
        "react": "^18.3.1"
      }
    },
    "node_modules/react-is": {
      "version": "18.3.1",
      "resolved": "https://registry.npmjs.org/react-is/-/react-is-18.3.1.tgz",
      "integrity": "sha512-/LLMVyas0ljjAtoYiPqYiL8VWXzUUdThrmU5+n20DZv+a+ClRoevUzw5JxU+Ieh5/c87ytoTBV9G1FiKfNJdmg==",
      "license": "MIT"
    },
    "node_modules/react-refresh": {
      "version": "0.14.2",
      "resolved": "https://registry.npmjs.org/react-refresh/-/react-refresh-0.14.2.tgz",
      "integrity": "sha512-jCvmsr+1IUSMUyzOkRcvnVbX3ZYC6g9TDrDbFuFmRDq7PD4yaGbLKNQL6k2jnArV8hjYxh7hVhAZB6s9HDGpZA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/react-router": {
      "version": "6.26.2",
      "resolved": "https://registry.npmjs.org/react-router/-/react-router-6.26.2.tgz",
      "integrity": "sha512-tvN1iuT03kHgOFnLPfLJ8V95eijteveqdOSk+srqfePtQvqCExB8eHOYnlilbOcyJyKnYkr1vJvf7YqotAJu1A==",
      "license": "MIT",
      "dependencies": {
        "@remix-run/router": "1.19.2"
      },
      "engines": {
        "node": ">=14.0.0"
      },
      "peerDependencies": {
        "react": ">=16.8"
      }
    },
    "node_modules/react-router-dom": {
      "version": "6.26.2",
      "resolved": "https://registry.npmjs.org/react-router-dom/-/react-router-dom-6.26.2.tgz",
      "integrity": "sha512-z7YkaEW0Dy35T3/QKPYB1LjMK2R1fxnHO8kWpUMTBdfVzZrWOiY9a7CtN8HqdWtDUWd5FY6Dl8HFsqVwH4uOtQ==",
      "license": "MIT",
      "dependencies": {
        "@remix-run/router": "1.19.2",
        "react-router": "6.26.2"
      },
      "engines": {
        "node": ">=14.0.0"
      },
      "peerDependencies": {
        "react": ">=16.8",
        "react-dom": ">=16.8"
      }
    },
    "node_modules/react-smooth": {
      "version": "4.0.4",
      "resolved": "https://registry.npmjs.org/react-smooth/-/react-smooth-4.0.4.tgz",
      "integrity": "sha512-gnGKTpYwqL0Iii09gHobNolvX4Kiq4PKx6eWBCYYix+8cdw+cGo3do906l1NBPKkSWx1DghC1dlWG9L2uGd61Q==",
      "license": "MIT",
      "dependencies": {
        "fast-equals": "^5.0.1",
        "prop-types": "^15.8.1",
        "react-transition-group": "^4.4.5"
      },
      "peerDependencies": {
        "react": "^16.8.0 || ^17.0.0 || ^18.0.0 || ^19.0.0",
        "react-dom": "^16.8.0 || ^17.0.0 || ^18.0.0 || ^19.0.0"
      }
    },
    "node_modules/react-transition-group": {
      "version": "4.4.5",
      "resolved": "https://registry.npmjs.org/react-transition-group/-/react-transition-group-4.4.5.tgz",
      "integrity": "sha512-pZcd1MCJoiKiBR2NRxeCRg13uCXbydPnmB4EOeRrY7480qNWO8IIgQG6zlDkm6uRMsURXPuKq0GWtiM59a5Q6g==",
      "license": "BSD-3-Clause",
      "dependencies": {
        "@babel/runtime": "^7.5.5",
        "dom-helpers": "^5.0.1",
        "loose-envify": "^1.4.0",
        "prop-types": "^15.6.2"
      },
      "peerDependencies": {
        "react": ">=16.6.0",
        "react-dom": ">=16.6.0"
      }
    },
    "node_modules/recharts": {
      "version": "2.13.0",
      "resolved": "https://registry.npmjs.org/recharts/-/recharts-2.13.0.tgz",
      "integrity": "sha512-sbfxjWQ+oLWSZEWmvbq/DFVdeRLqqA6d0CDjKx2PkxVVdoXo16jvENCE+u/x7HxOO+/fwx//nYRwb8p8X6s/lQ==",
      "deprecated": "1.x and 2.x branches are no longer active. Bump to Recharts v3 to receive latest features and bugfixes. See https://github.com/recharts/recharts/wiki/3.0-migration-guide",
      "license": "MIT",
      "dependencies": {
        "clsx": "^2.0.0",
        "eventemitter3": "^4.0.1",
        "lodash": "^4.17.21",
        "react-is": "^18.3.1",
        "react-smooth": "^4.0.0",
        "recharts-scale": "^0.4.4",
        "tiny-invariant": "^1.3.1",
        "victory-vendor": "^36.6.8"
      },
      "engines": {
        "node": ">=14"
      },
      "peerDependencies": {
        "react": "^16.0.0 || ^17.0.0 || ^18.0.0",
        "react-dom": "^16.0.0 || ^17.0.0 || ^18.0.0"
      }
    },
    "node_modules/recharts-scale": {
      "version": "0.4.5",
      "resolved": "https://registry.npmjs.org/recharts-scale/-/recharts-scale-0.4.5.tgz",
      "integrity": "sha512-kivNFO+0OcUNu7jQquLXAxz1FIwZj8nrj+YkOKc5694NbjCvcT6aSZiIzNzd2Kul4o4rTto8QVR9lMNtxD4G1w==",
      "license": "MIT",
      "dependencies": {
        "decimal.js-light": "^2.4.1"
      }
    },
    "node_modules/rollup": {
      "version": "4.68.5",
      "resolved": "https://registry.npmjs.org/rollup/-/rollup-4.68.5.tgz",
      "integrity": "sha512-m6toRYCueVCY+5aEIriX7Dc36g3EHzn3Wk7xCW5aGgCQtTo4uXLZiZPNhDFMmPfVSvC92y3wEwIP2DCUp/ukXg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@types/estree": "^1.0.10"
      },
      "bin": {
        "rollup": "dist/bin/rollup"
      },
      "engines": {
        "node": ">=18.0.0",
        "npm": ">=8.0.0"
      },
      "optionalDependencies": {
        "@rollup/rollup-android-arm-eabi": "4.68.5",
        "@rollup/rollup-android-arm64": "4.68.5",
        "@rollup/rollup-android-x64": "4.68.5",
        "@rollup/rollup-darwin-arm64": "4.68.5",
        "@rollup/rollup-darwin-x64": "4.68.5",
        "@rollup/rollup-freebsd-arm64": "4.68.5",
        "@rollup/rollup-freebsd-x64": "4.68.5",
        "@rollup/rollup-linux-arm-gnueabihf": "4.68.5",
        "@rollup/rollup-linux-arm-musleabihf": "4.68.5",
        "@rollup/rollup-linux-arm64-gnu": "4.68.5",
        "@rollup/rollup-linux-arm64-musl": "4.68.5",
        "@rollup/rollup-linux-loong64-gnu": "4.68.5",
        "@rollup/rollup-linux-loong64-musl": "4.68.5",
        "@rollup/rollup-linux-ppc64-gnu": "4.68.5",
        "@rollup/rollup-linux-ppc64-musl": "4.68.5",
        "@rollup/rollup-linux-riscv64-gnu": "4.68.5",
        "@rollup/rollup-linux-riscv64-musl": "4.68.5",
        "@rollup/rollup-linux-s390x-gnu": "4.68.5",
        "@rollup/rollup-linux-x64-gnu": "4.68.5",
        "@rollup/rollup-linux-x64-musl": "4.68.5",
        "@rollup/rollup-openbsd-x64": "4.68.5",
        "@rollup/rollup-openharmony-arm64": "4.68.5",
        "@rollup/rollup-win32-arm64-msvc": "4.68.5",
        "@rollup/rollup-win32-ia32-msvc": "4.68.5",
        "@rollup/rollup-win32-x64-gnu": "4.68.5",
        "@rollup/rollup-win32-x64-msvc": "4.68.5",
        "fsevents": "~2.3.2"
      }
    },
    "node_modules/scheduler": {
      "version": "0.23.2",
      "resolved": "https://registry.npmjs.org/scheduler/-/scheduler-0.23.2.tgz",
      "integrity": "sha512-UOShsPwz7NrMUqhR6t0hWjFduvOzbtv7toDH1/hIrfRNIDBnnBWd0CwJTGvTpngVlmwGCdP9/Zl/tVrDqcuYzQ==",
      "license": "MIT",
      "dependencies": {
        "loose-envify": "^1.1.0"
      }
    },
    "node_modules/semver": {
      "version": "6.3.2",
      "resolved": "https://registry.npmjs.org/semver/-/semver-6.3.2.tgz",
      "integrity": "sha512-GYrCADwpu6yV5OAvchkQ27Z5wwMxWAEMg5NNWjyHh/5DboFFqbdbvYNIvZouQpxXyeMPoTOh0vdPYKlf0ZswdQ==",
      "dev": true,
      "license": "ISC",
      "bin": {
        "semver": "bin/semver.js"
      }
    },
    "node_modules/source-map-js": {
      "version": "1.2.2",
      "resolved": "https://registry.npmjs.org/source-map-js/-/source-map-js-1.2.2.tgz",
      "integrity": "sha512-KGj/8Y43x35aZVDtt+J4mK1hoLGHULMYfSkODJNQjNDC3oW1PqPoxMwo0pLUsWM/UEGzON/NxeHywEfNXNP3Vw==",
      "dev": true,
      "license": "BSD-3-Clause",
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/tiny-invariant": {
      "version": "1.3.3",
      "resolved": "https://registry.npmjs.org/tiny-invariant/-/tiny-invariant-1.3.3.tgz",
      "integrity": "sha512-+FbBPE1o9QAYvviau/qC5SE3caw21q3xkvWKBtja5vgqOWIHHJ3ioaq1VPfn/Szqctz2bU/oYeKd9/z5BL+PVg==",
      "license": "MIT"
    },
    "node_modules/typescript": {
      "version": "5.6.2",
      "resolved": "https://registry.npmjs.org/typescript/-/typescript-5.6.2.tgz",
      "integrity": "sha512-NW8ByodCSNCwZeghjN3o+JX5OFH0Ojg6sadjEKY4huZ52TqbJTJnDo5+Tw98lSy63NZvi4n+ez5m2u5d4PkZyw==",
      "dev": true,
      "license": "Apache-2.0",
      "bin": {
        "tsc": "bin/tsc",
        "tsserver": "bin/tsserver"
      },
      "engines": {
        "node": ">=14.17"
      }
    },
    "node_modules/update-browserslist-db": {
      "version": "1.4.0",
      "resolved": "https://registry.npmjs.org/update-browserslist-db/-/update-browserslist-db-1.4.0.tgz",
      "integrity": "sha512-WPJuOnjI9FWDct4fB+ej4Mz8opLaw5CDcZ2t44tFZ0vIQVYWzBhWR3mkixuUj/A7+vY4V9+ApOZ2YYLwdgq46w==",
      "dev": true,
      "funding": [
        {
          "type": "opencollective",
          "url": "https://opencollective.com/browserslist"
        },
        {
          "type": "tidelift",
          "url": "https://tidelift.com/funding/github/npm/browserslist"
        },
        {
          "type": "github",
          "url": "https://github.com/sponsors/ai"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "escalade": "^3.2.0",
        "picocolors": "^1.1.1"
      },
      "bin": {
        "update-browserslist-db": "cli.js"
      },
      "peerDependencies": {
        "browserslist": ">= 4.21.0"
      }
    },
    "node_modules/victory-vendor": {
      "version": "36.9.2",
      "resolved": "https://registry.npmjs.org/victory-vendor/-/victory-vendor-36.9.2.tgz",
      "integrity": "sha512-PnpQQMuxlwYdocC8fIJqVXvkeViHYzotI+NJrCuav0ZYFoq912ZHBk3mCeuj+5/VpodOjPe1z0Fk2ihgzlXqjQ==",
      "license": "MIT AND ISC",
      "dependencies": {
        "@types/d3-array": "^3.0.3",
        "@types/d3-ease": "^3.0.0",
        "@types/d3-interpolate": "^3.0.1",
        "@types/d3-scale": "^4.0.2",
        "@types/d3-shape": "^3.1.0",
        "@types/d3-time": "^3.0.0",
        "@types/d3-timer": "^3.0.0",
        "d3-array": "^3.1.6",
        "d3-ease": "^3.0.1",
        "d3-interpolate": "^3.0.1",
        "d3-scale": "^4.0.2",
        "d3-shape": "^3.1.0",
        "d3-time": "^3.0.0",
        "d3-timer": "^3.0.1"
      }
    },
    "node_modules/vite": {
      "version": "5.4.8",
      "resolved": "https://registry.npmjs.org/vite/-/vite-5.4.8.tgz",
      "integrity": "sha512-FqrItQ4DT1NC4zCUqMB4c4AZORMKIa0m8/URVCZ77OZ/QSNeJ54bU1vrFADbDsuwfIPcgknRkmqakQcgnL4GiQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "esbuild": "^0.21.3",
        "postcss": "^8.4.43",
        "rollup": "^4.20.0"
      },
      "bin": {
        "vite": "bin/vite.js"
      },
      "engines": {
        "node": "^18.0.0 || >=20.0.0"
      },
      "funding": {
        "url": "https://github.com/vitejs/vite?sponsor=1"
      },
      "optionalDependencies": {
        "fsevents": "~2.3.3"
      },
      "peerDependencies": {
        "@types/node": "^18.0.0 || >=20.0.0",
        "less": "*",
        "lightningcss": "^1.21.0",
        "sass": "*",
        "sass-embedded": "*",
        "stylus": "*",
        "sugarss": "*",
        "terser": "^5.4.0"
      },
      "peerDependenciesMeta": {
        "@types/node": {
          "optional": true
        },
        "less": {
          "optional": true
        },
        "lightningcss": {
          "optional": true
        },
        "sass": {
          "optional": true
        },
        "sass-embedded": {
          "optional": true
        },
        "stylus": {
          "optional": true
        },
        "sugarss": {
          "optional": true
        },
        "terser": {
          "optional": true
        }
      }
    },
    "node_modules/yallist": {
      "version": "3.1.1",
      "resolved": "https://registry.npmjs.org/yallist/-/yallist-3.1.1.tgz",
      "integrity": "sha512-a4UGQaWPH59mOXUYnAG2ewncQS4i4F43Tv3JoAM+s2VDAmS9NsK8GpDMLrCHPksFT7h3K6TOoUNn2pb7RoXx4g==",
      "dev": true,
      "license": "ISC"
    }
  }
}




/* ===== DELETED FILES (retired by the redesign; remove them if they are still in the folder) ===== */
src/styles/theme-aubergine.css   (still present, delete it)
src/styles/theme-teal.css   (still present, delete it)
public/favicon-classic.svg   (still present, delete it)
