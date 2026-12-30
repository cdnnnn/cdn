@use '../../../styles/variables' as *;

// Only what the sidebar's own .nav-item does not have: the icon tile, the arrow and the smaller, indented page lines.
// The main line stands level with the sidebar's other lines; its pages start under its label.

.group { flex-shrink: 0; }

// ---- the main line ----
.group .main { gap: 7px; padding: 6px 12px 6px 9px; border-radius: 10px; font-family: inherit; }
.group > .main.main { box-shadow: none; }          // no bar at the left when it stands for the current page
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
