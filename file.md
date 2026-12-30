//ModelEvalNav.tsx
// "Model Eval" in SemcoEval's sidebar (components/layout/Sidebar.tsx): one main line that opens to all of its pages.
// The main line is level with the sidebar's others and its pages are indented under it, so its "Dashboard", "Reports"
// and "Models" are not mistaken for SemcoEval's own. It opens by itself on a Model Eval page. The lines use the sidebar's own classes, passed in.
import { useEffect, useRef, useState } from "react";
import { Link, useLocation } from "react-router-dom";
import { ChevronRightIcon } from "../../ui/icons";
import { MODEL_EVAL_BASE } from "../../config";
import { LogoMark } from "./Logo";
import { isAt, NAV } from "./nav";
import styles from "./ModelEvalNav.module.scss";

export default function ModelEvalNav({ itemClass, activeClass }: { itemClass: string; activeClass: string }) {
  const { pathname } = useLocation();
  const inside = pathname === MODEL_EVAL_BASE || pathname.startsWith(`${MODEL_EVAL_BASE}/`);
  const path = inside ? pathname.slice(MODEL_EVAL_BASE.length).replace(/\/+$/, "") || "/" : "";
  const here = inside ? NAV.flatMap((g) => g.items).find((it) => isAt(it, path)) : undefined;
  const [open, setOpen] = useState(inside);
  const [wasInside, setWasInside] = useState(inside);
  if (inside !== wasInside) {
    setWasInside(inside);
    if (inside) setOpen(true);
  }

  // on a short window the sidebar scrolls: keep the current page's line in sight, and show the pages when opened
  const box = useRef<HTMLDivElement>(null);
  const current = useRef<HTMLAnchorElement>(null);
  useEffect(() => { current.current?.scrollIntoView({ block: "nearest" }); }, [here]);

  return (
    <div ref={box} className={`${styles.group} ${open ? styles.open : ""}`}>
      <button type="button" className={`${itemClass} ${styles.main} ${inside && !open ? activeClass : ""}`}
        aria-expanded={open} aria-controls="model-eval-pages" onClick={() => setOpen((o) => !o)}>
        <LogoMark size={30} animated={false} />
        Model Eval
        <span className={styles.chev}><ChevronRightIcon size={15} /></span>
      </button>
      <div id="model-eval-pages" className={styles.fold}
        onTransitionEnd={(e) => { if (open && e.target === e.currentTarget) box.current?.scrollIntoView({ block: "nearest", behavior: "smooth" }); }}>
        <div className={styles.items}>
          {NAV.map((g) => (
            <div key={g.group} className={styles.part} role="group" aria-label={g.group}>
              {g.items.length > 1 && <div className={styles.label} aria-hidden="true">{g.group}</div>}
              {g.items.map((it) => (
                <Link key={it.to} ref={it === here ? current : undefined} to={it.to === "/" ? MODEL_EVAL_BASE : MODEL_EVAL_BASE + it.to}
                  aria-current={it === here ? "page" : undefined} className={`${itemClass} ${styles.item} ${it === here ? activeClass : ""}`}>
                  {it.icon(16)}
                  {it.label}
                </Link>
              ))}
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}






















//ModelEvalNav.module.scss
@use '../../../styles/variables' as *;

// Only what the sidebar's own .nav-item does not have: the arrow and the smaller, indented page lines.
// The main line stands level with the sidebar's other lines; its pages start under its label.

.group { flex-shrink: 0; }

// ---- the main line ----
.group .main { gap: 6px; padding: 5px 12px 5px 8px; border-radius: 10px; font-family: inherit; }
.group > .main.main { box-shadow: none; }          // no bar at the left when it stands for the current page
.open .main { color: $ink; font-weight: 700; }
.chev { flex-shrink: 0; margin-left: auto; display: inline-flex; transition: transform 0.2s ease; }
.open .chev { transform: rotate(90deg); }

// ---- its pages: they slide open; closed, they can't be reached with the keyboard either ----
.fold { display: grid; grid-template-rows: 0fr; visibility: hidden; transition: grid-template-rows 0.22s ease, visibility 0.22s; }
.open .fold { grid-template-rows: 1fr; visibility: visible; }
.items { min-height: 0; overflow: hidden; margin-left: 32px; }
.part { display: flex; flex-direction: column; gap: 1px; }
.part:first-child { padding-top: 2px; }
.part:last-child { padding-top: 6px; }
.label {
  padding: 12px 12px 4px; color: $ink-3;
  font-family: $font-mono; font-size: 0.6786em; font-weight: 700; letter-spacing: 0.12em; text-transform: uppercase;
}
.items .item { gap: 10px; padding: 6px 12px; border-radius: 9px; font-size: 0.9286em; }
.items .item[aria-current] { background: $wash; box-shadow: none; }

.group .main:focus-visible, .items .item:focus-visible { outline: 2px solid $signal-active; outline-offset: -2px; }

@media (prefers-reduced-motion: reduce) { .chev, .fold { transition: none; } }


















//Logo.tsx
// Model Eval logo, "Peak M": a solid ink tile with the signal sheen (as the design standard's logo mark) holding an M drawn as a results
// chart, with a line rising to a white spark on the best run. Same drawing as public/favicon.svg.
// Motion (styles in _rich.scss), on a slow 9 s loop: the M draws itself, the line rises and the spark pops; while it
// holds, the spark breathes and a soft light glides along the M; then it erases in reverse and draws again.
// A shine crosses the tile now and then. Everything is slow and low-contrast, and it stops when the system asks for reduced motion.
import { useId } from "react";
import { PALETTE } from "../../theme/theme";

export const APP_NAME = "Model Eval";
export const APP_TAGLINE = "LLM serving evaluation";

const M = "M11.5 34V17.5l8 10 8-10V34";

/** The mark alone (square). Still (animated = false), it needs no styles, so SemcoEval's sidebar can show it too. */
export function LogoMark({ size = 32, animated = true }: { size?: number; animated?: boolean }) {
  const id = useId().replace(/:/g, "");
  return (
    <svg width={size} height={size} viewBox="0 0 48 48" aria-hidden="true" className={`logo-mark pm${animated ? " is-animated" : ""}`}
      style={{ flex: "none", display: "block", overflow: "visible" }}>
      <defs>
        <linearGradient id={`${id}f`} x1="10" y1="3" x2="42" y2="46" gradientUnits="userSpaceOnUse">
          <stop offset="0.4" stopColor={PALETTE.signal} stopOpacity="0" />
          <stop offset="1" stopColor={PALETTE.signal} stopOpacity="0.8" />
        </linearGradient>
        <linearGradient id={`${id}b`} x1="0" y1="0" x2="1" y2="0">
          <stop offset="0" stopColor="#ffffff" stopOpacity="0" />
          <stop offset="0.5" stopColor="#ffffff" stopOpacity="0.35" />
          <stop offset="1" stopColor="#ffffff" stopOpacity="0" />
        </linearGradient>
        <clipPath id={`${id}c`}><rect x="3" y="3" width="42" height="42" rx="13" /></clipPath>
      </defs>
      <rect x="3" y="3" width="42" height="42" rx="13" fill={PALETTE.inkSolid} />
      <rect x="3" y="3" width="42" height="42" rx="13" fill={`url(#${id}f)`} />
      {animated && (
        <g clipPath={`url(#${id}c)`}>
          <rect className="pm-shine" x="-14" y="-6" width="12" height="60" fill={`url(#${id}b)`}/>
        </g>
      )}
      <rect x="3.5" y="3.5" width="41" height="41" rx="12.5" fill="none" stroke="#ffffff" strokeOpacity="0.2" />
      <g fill="none" stroke="#ffffff" strokeLinecap="round" strokeLinejoin="round">
        <path className="pm-m" d={M} strokeWidth="3.6" strokeOpacity="0.92" pathLength={100} />
        {animated && <path className="pm-glow" d={M} strokeWidth="3.6" pathLength={100} />}
        <path className="pm-rise" d="M27.5 17.5l9-6" strokeWidth="3" strokeOpacity="0.7" pathLength={100} />
      </g>
      {animated && <circle className="pm-ring" cx="36.5" cy="11.5" r="3.4" fill="none" stroke="#ffffff" strokeWidth="1.2" />}
      <circle className="pm-spark" cx="36.5" cy="11.5" r="3.4" fill="#ffffff" />
    </svg>
  );
}

/** Mark + "Model Eval" wordmark. */
export default function Logo({ size = 32, showName = true, animated = true, className, tagline }: {
  size?: number; showName?: boolean; animated?: boolean; className?: string; tagline?: boolean;
}) {
  return (
    <span className={`logo${animated ? " is-animated" : ""}${className ? ` ${className}` : ""}`} aria-label={APP_NAME} role="img" style={{ fontSize: size * 0.56 }}>
      <LogoMark size={size} animated={animated} />
      {showName && (
        <span className="logo-text" aria-hidden="true">
          <span className="logo-word">{APP_NAME}</span>
          {tagline && <span className="logo-tag">{APP_TAGLINE}</span>}
        </span>
      )}
    </span>
  );
}
