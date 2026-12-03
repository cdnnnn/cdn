//theme-emerald.css
/* Emerald & Sand theme. Active when <html data-theme="emerald"> (set in src/theme/theme.ts).
   Emerald is the accent (buttons, links, the active page), pages sit on warm sand, the sidebar and cards stay
   plain white (neutral dark in dark mode). The logo picks up a touch of sand gold.
   Contrast: white on #047857 5.5:1, #065f46 on #d1fae5 7:1; dark-mode primary #34d399 on #161716 10:1. */
:root[data-theme="emerald"] {
  --bg: #faf8f3;
  --surface: #ffffff;
  --surface-2: #fcfbf8;
  --surface-3: #f3f1ea;
  --hover: rgba(30, 30, 20, 0.04);
  --border: #e7e5df;
  --border-strong: #d6d3ca;
  --text: #1a1d1b;
  --text-2: #5f645f;
  --text-3: #979b95;

  --primary: #047857;
  --primary-hover: #065f46;
  --primary-soft: #e3f6ed;
  --primary-ink: #065f46;
  --on-primary: #ffffff;
  --accent: #8a6a1c;    --accent-soft: #f7f0df;   --accent-line: #e4d3a6;
  --info: #2563c9;      --info-soft: #edf3fd;     --info-line: #bfd3f5;

  --side-active: #d1fae5;
  --side-active-text: #065f46;
  --side-accent: #047857;

  --ring: 0 0 0 3px rgba(4, 120, 87, 0.2);
  --btn-shadow: rgba(4, 70, 50, 0.3);

  /* logo: emerald badge with a sand-gold line and needle */
  --logo-a: #d2ae5c;
  --logo-b: #059669;
  --logo-c: #064e3b;
  --logo-spark: #d2ae5c;
  --logo-glow: rgba(5, 150, 105, 0.4);
  --logo-word: linear-gradient(100deg, #065f46 0%, #047857 40%, #a8843a 75%, #065f46 100%);
}

@media (prefers-color-scheme: dark) {
  :root[data-theme="emerald"] {
    --bg: #0e0f0e;
    --surface: #161716;
    --surface-2: #1a1b1a;
    --surface-3: #212321;
    --hover: rgba(255, 255, 255, 0.04);
    --border: #292b29;
    --border-strong: #373a37;
    --text: #ecebe6;
    --text-2: #a2a49f;
    --text-3: #6f726d;

    --primary: #34d399;
    --primary-hover: #6ee7b7;
    --primary-soft: rgba(52, 211, 153, 0.12);
    --primary-ink: #6ee7b7;
    --on-primary: #04291d;
    --accent: #e3c88a;    --accent-soft: rgba(227, 200, 138, 0.12);  --accent-line: rgba(227, 200, 138, 0.35);
    --info: #7aa7f7;      --info-soft: rgba(122, 167, 247, 0.12);  --info-line: rgba(122, 167, 247, 0.35);

    --side-active: rgba(52, 211, 153, 0.13);
    --side-active-text: #6ee7b7;
    --side-accent: #34d399;

    --ring: 0 0 0 3px rgba(52, 211, 153, 0.25);
    --btn-shadow: rgba(0, 0, 0, 0.4);

    --logo-a: #e3c88a;
    --logo-b: #0f8f68;
    --logo-c: #0a4d3a;
    --logo-spark: #e3c88a;
    --logo-word: linear-gradient(100deg, #6ee7b7 0%, #34d399 40%, #e3c88a 75%, #6ee7b7 100%);
  }
}
