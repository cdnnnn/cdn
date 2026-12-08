/* Model Eval frontend, round 4: dark and light mode, same behaviour as the reference (Ref\src theme.js / ThemeToggle.jsx /
   theme-dark.css) in our own design (paths relative to frontend\frontend). Copy each file over the one at the same path.
   New files: src/components/layout/ThemeToggle.tsx, src/styles/theme-dark.css. No files deleted this round. */

/* ===== SUMMARY OF THIS ROUND =====
   ADDED
   src/components/layout/ThemeToggle.tsx  sun / moon switch (header and login page)
   src/styles/theme-dark.css              dark colour tokens, dark-only touches, colour fade + diagonal sweep, switch styles

   UPDATED
   index.html                             sets data-theme before first paint (saved choice, else system); color-scheme "light dark"
   src/theme/theme.ts                     useTheme / applyTheme: saved in this browser, follows the system until picked, View Transitions sweep
   src/main.tsx                           imports theme-dark.css after rich.css
   src/ui/index.tsx                       useDark() follows the real theme (charts switch colours)
   src/components/common/chartKit.tsx     dark chart colours matched to the new dark surfaces
   src/components/layout/AppShell.tsx     theme switch in the page header, after the Live pill
   src/pages/Login/LoginPage.tsx          theme switch in the top-right corner
   src/styles/app.css                     color-scheme: light (was "light only"); comment
   src/styles/rich.css                    comment only
*/


/* ===== FILE: index.html ===== */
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

/* ===== FILE: src/theme/theme.ts ===== */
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

/* ===== FILE: src/components/layout/ThemeToggle.tsx ===== */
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

/* ===== FILE: src/styles/theme-dark.css ===== */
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

/* ===== FILE: src/main.tsx ===== */
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import App from "./App";
import "@fontsource-variable/jetbrains-mono";
import "./styles/app.css";
import "./styles/rich.css";
import "./styles/theme-dark.css";

const queryClient = new QueryClient({
  defaultOptions: { queries: { retry: 1, refetchOnWindowFocus: false } },
});

// The look is CSS variables (src/styles/app.css light, src/styles/theme-dark.css dark), switched by
// <html data-theme> (src/theme/theme.ts), so no theme provider is needed.
createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <QueryClientProvider client={queryClient}>
      <BrowserRouter>
        <App />
      </BrowserRouter>
    </QueryClientProvider>
  </StrictMode>,
);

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
import ThemeToggle from "./ThemeToggle";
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
            <span className="ph-sep" aria-hidden="true" />
            <ThemeToggle />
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

/* ===== FILE: src/pages/Login/LoginPage.tsx ===== */
import { useState, type FormEvent } from "react";
import { Navigate, useNavigate } from "react-router-dom";
import { Alert, Button, TextField } from "../../ui";
import Logo, { APP_NAME } from "../../components/layout/Logo";
import ThemeToggle from "../../components/layout/ThemeToggle";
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

/* ===== FILE: src/styles/app.css ===== */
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

/* ===== FILE: src/styles/rich.css ===== */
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
