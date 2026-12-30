//ModelEvalNav.tsx
// "Model Eval" in SemcoEval's sidebar (components/layout/Sidebar.tsx): one main line that opens to all of its pages.
// Open, the line and its pages share one soft panel, so its "Dashboard", "Reports" and "Models" are not mistaken for
// SemcoEval's own. It opens by itself on a Model Eval page. The lines use the sidebar's own classes, passed in.
import { useEffect, useRef, useState } from "react";
import { Link, useLocation } from "react-router-dom";
import { ChevronRightIcon, GaugeIcon } from "../../ui/icons";
import { MODEL_EVAL_BASE } from "../../config";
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
        <span className={styles.mark}><GaugeIcon size={17} /></span>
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

// Only what the sidebar's own .nav-item does not have: the panel, the icon tile, the arrow and the smaller page lines.
// Icons and labels stand exactly under those of the sidebar's other lines.
$hover: color-mix(in srgb, $ink 6%, transparent);

.group { flex-shrink: 0; border-radius: 14px; transition: background 0.2s ease; }
.open { background: $paper; }

// ---- the main line ----
.group .main { gap: 7px; padding: 6px 12px 6px 9px; border-radius: 12px; font-family: inherit; }
.group > .main.main { box-shadow: none; }          // no bar at the left when it stands for the current page
.group .main:hover { background: $hover; }
.open .main { color: $ink; font-weight: 700; }
.mark {
  flex-shrink: 0; width: 28px; height: 28px; border-radius: 9px;
  display: inline-flex; align-items: center; justify-content: center; background: $wash;
}
.group .mark svg { color: $signal-active; }
.chev { flex-shrink: 0; margin-left: auto; display: inline-flex; transition: transform 0.2s ease; }
.open .chev { transform: rotate(90deg); }

// ---- its pages: they slide open; closed, they can't be reached with the keyboard either ----
.fold { display: grid; grid-template-rows: 0fr; visibility: hidden; transition: grid-template-rows 0.22s ease, visibility 0.22s; }
.open .fold { grid-template-rows: 1fr; visibility: visible; }
.items { min-height: 0; overflow: hidden; padding: 0 6px; }
.part { display: flex; flex-direction: column; gap: 1px; }
.part:first-child { padding-top: 2px; }
.part:last-child { padding: 6px 0; }
.label {
  padding: 12px 9px 4px; color: $ink-3;
  font-family: $font-mono; font-size: 0.6786em; font-weight: 700; letter-spacing: 0.12em; text-transform: uppercase;
}
.items .item { gap: 13px; padding: 6px 9px; border-radius: 9px; font-size: 0.9286em; }
.items .item:hover { background: $hover; }
.items .item[aria-current] { background: $wash; box-shadow: none; }

.group .main:focus-visible, .items .item:focus-visible { outline: 2px solid $signal-active; outline-offset: -2px; }

@media (prefers-reduced-motion: reduce) { .group, .chev, .fold { transition: none; } }
























//_menu.scss
@use "variables" as *;

// The Model Eval menu on phones, where SemcoEval hides its sidebar. Same look as that sidebar.
.sidebar { width: 100%; height: 100%; background: $card; display: flex; flex-direction: column; font-size: 0.875rem; }
.sb-top { padding: 20px 22px; border-bottom: 1px solid $line; }
.sb-nav { flex: 1; min-height: 0; overflow-y: auto; padding: 14px 12px; display: flex; flex-direction: column; gap: 2px; }
.sb-group { display: flex; flex-direction: column; gap: 2px; }
.sb-group-l { padding: 16px 14px 6px; font-size: 0.7143em; font-weight: 700; letter-spacing: 0.14em; text-transform: uppercase; color: $ink-3; }
.sb-group:first-child .sb-group-l { padding-top: 4px; }
.sb-link {
  display: flex; align-items: center; gap: 12px; padding: 10px 14px; border-radius: 10px;
  font-size: 0.9643em; font-weight: 550; line-height: 1.4; color: $ink-2; text-decoration: none;

  svg { flex-shrink: 0; color: $ink-3; }
  &:hover { color: $ink; background: $paper; }
  &.active {
    color: $signal-active; background: $wash; font-weight: 700;
    svg { color: $signal-active; }
  }
}
.sb-badge {
  margin-left: auto; min-width: 22px; height: 20px; padding: 0 7px; border-radius: 99px; text-align: center;
  font-size: 0.7857em; line-height: 20px; font-weight: 700; color: #fff; background: $signal;
}
