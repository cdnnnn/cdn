//ModelEvalLayout.tsx
// The frame around every Model Eval page inside SemcoEval: the page header and the page itself. The menu is SemcoEval's
// sidebar; on phones, where that sidebar is hidden, the header has a button that opens the same list.
import { Suspense, useState } from "react";
import { useQuery } from "@tanstack/react-query";
import { cx, Drawer, IconButton, Loading, Tooltip, useMediaQuery } from "../../ui";
import { ChevronRightIcon, ClockIcon, LogoutIcon, MenuIcon } from "../../ui/icons";
import { Link, Outlet, useLocation, useNavigate } from "../../router";
import Logo, { APP_NAME, LogoMark } from "./Logo";
import AttentionBell from "./AttentionBell";
import { isAt, NAV } from "./nav";
import PageErrorBoundary from "../common/PageErrorBoundary";
import { timeZoneLabel } from "../../utils/format";
import { useLogout, useMe } from "../../hooks/useAuth";
import { jobsApi } from "../../api/endpoints/jobs";
import { useWatchNewCount } from "../../pages/Downloads/hooks";

const WIDTH = 256;   // $sidebar-width in SemcoEval's _variables.scss
const ACTIVE = ["queued", "preparing", "running"];

/** Title, section (the line above it) and one line on what each page is for (shown in the page header). */
const PAGES: Record<string, { title: string; section: string; sub: string }> = {
  "/": { title: "Dashboard", section: "Overview", sub: "Your fleet, running jobs and latest results at a glance." },
  "/submit": { title: "Submit a job", section: "Evaluate", sub: "Point Model Eval at a model and it deploys, benchmarks and tunes it for you." },
  "/jobs": { title: "Jobs", section: "Evaluate", sub: "Every evaluation run, its progress and its verdict." },
  "/compare": { title: "Compare jobs", section: "Evaluate", sub: "Up to four finished jobs side by side, each by its best setup." },
  "/downloads": { title: "Model downloads", section: "Insights", sub: "From Hugging Face to the download machine, then to your GPU servers." },
  "/downloads/new-models": { title: "Model downloads", section: "Insights", sub: "New models from the organizations you watch." },
  "/explorer": { title: "Trial explorer", section: "Evaluate", sub: "Compare trials side by side across jobs and configurations." },
  "/metrics": { title: "Utilization metrics", section: "Insights", sub: "How well the fleet is used, week over week." },
  "/reports": { title: "Reports", section: "Insights", sub: "Release reports for finished evaluations." },
  "/models": { title: "Models", section: "Insights", sub: "Model profiles, serving recipes, known issues and what helped." },
  "/recipes": { title: "Models", section: "Insights", sub: "Model profiles, serving recipes, known issues and what helped." },
  "/known-issues": { title: "Models", section: "Insights", sub: "Model profiles, serving recipes, known issues and what helped." },
  "/what-helped": { title: "Models", section: "Insights", sub: "Model profiles, serving recipes, known issues and what helped." },
  "/settings": { title: "Settings", section: "Admin", sub: "Servers, checks and evaluation defaults." },
};

/** Jobs in progress, for the badge in the menu and the header (shares the dashboard's cached list). */
function useActiveCount() {
  const { data } = useQuery({ queryKey: ["jobs", "all"], queryFn: () => jobsApi.list({ status: "all" }), refetchInterval: 15_000 });
  return (data ?? []).filter((j) => ACTIVE.includes(j.status)).length;
}

/** Ends the Model Eval session only; SemcoEval's own log out (bottom of the sidebar) ends both. */
function SignOut() {
  const { data: me } = useMe();
  const logout = useLogout();
  const navigate = useNavigate();
  const label = `Sign out of ${APP_NAME} (${me?.display_name || me?.username || ""})`;
  return (
    <Tooltip title={label} placement="bottom">
      <IconButton label={label} onClick={() => logout.mutate(undefined, { onSuccess: () => navigate("/login") })}><LogoutIcon size={18} /></IconButton>
    </Tooltip>
  );
}

/** The menu on phones. */
function PhoneMenu({ onNavigate, active }: { onNavigate: () => void; active: number }) {
  const { pathname } = useLocation();
  const fresh = useWatchNewCount().data?.new ?? 0;
  return (
    <nav className="sidebar" aria-label={APP_NAME}>
      <div className="sb-top"><Logo size={36} tagline /></div>
      <div className="sb-nav">
        {NAV.map((g) => (
          <div key={g.group} className="sb-group">
            <div className="sb-group-l">{g.group}</div>
            {g.items.map((it) => {
              const n = it.to === "/jobs" ? active : it.to === "/downloads" ? fresh : 0;
              const on = isAt(it, pathname);
              return (
                <Link key={it.to} to={it.to} onClick={onNavigate} className={cx("sb-link", on && "active")} aria-current={on ? "page" : undefined}>
                  {it.icon(18)}{it.label}{n > 0 && <span className="sb-badge num">{n}</span>}
                </Link>
              );
            })}
          </div>
        ))}
      </div>
    </nav>
  );
}

export default function ModelEvalLayout() {
  const phone = useMediaQuery("(max-width: 768px)");   // where SemcoEval hides its sidebar
  const narrow = useMediaQuery("(max-width: 1100px)");  // no room for both names on one line: Model Eval goes above
  const [open, setOpen] = useState(false);
  const active = useActiveCount();
  const { pathname } = useLocation();
  const page = PAGES[pathname];
  // job / trial pages show "#id · model" in their own header, so the page header only names the kind of page
  const head = page ?? (pathname.startsWith("/jobs/")
    ? { title: "Job details", section: "Evaluate", sub: "Progress, trials and the verdict for one evaluation." }
    : pathname.startsWith("/trials/")
      ? { title: "Trial details", section: "Evaluate", sub: "One configuration: how it ran and what it scored." }
      : pathname.startsWith("/downloads/orgs/")
        ? { title: "Watched organization", section: "Insights", sub: "Every model it has on Hugging Face." }
      : { title: APP_NAME, section: "", sub: "" });

  return (
    <div className="main-col">
      {phone && (
        <Drawer open={open} onClose={() => setOpen(false)} width={WIDTH}>
          <PhoneMenu onNavigate={() => setOpen(false)} active={active} />
        </Drawer>
      )}
      <header className="ph">
        {phone && <IconButton label="Open menu" onClick={() => setOpen(true)} style={{ marginLeft: -6 }}><MenuIcon size={20} /></IconButton>}
        {/* SemcoEval has pages with the same names (Dashboard, Models, Reports), so the title says whose page this is */}
        {!phone && <span className="ph-logo"><LogoMark size={36} animated={false} /></span>}
        <div className="ph-t">
          {head.section && <p className="ph-eyebrow">{narrow && <span className="ph-app-s">{APP_NAME}</span>}{head.section}</p>}
          <h1>
            {!narrow && head.title !== APP_NAME && (
              <><Link to="/" className="ph-app">{APP_NAME}</Link><ChevronRightIcon size={18} className="ph-sep" />{" "}</>
            )}
            <span className="ph-name">{head.title}</span>
          </h1>
          {head.sub && <p className="ph-sub">{head.sub}</p>}
        </div>
        <div className="ph-side">
          <Link to="/jobs" className={cx("ph-state", active > 0 && "is-busy")} title="Jobs refresh live">
            {active > 0 ? `${active} in progress` : "All quiet"}
          </Link>
          {!phone && <span className="ph-tz" title="Every time in the app is shown in this zone"><ClockIcon size={13} />{timeZoneLabel()}</span>}
          <PageErrorBoundary fallback={null}><AttentionBell /></PageErrorBoundary>
          <SignOut />
        </div>
      </header>
      <div className="page">
        {/* pages load on first visit (see App.tsx); the and header stay while one loads */}
        <div className="page-body" key={pathname}>
          <Suspense fallback={<Loading pad={64} />}>
            <PageErrorBoundary key={pathname}><Outlet /></PageErrorBoundary>
          </Suspense>
        </div>
      </div>
    </div>
  );
}




























//_page-header.scss
@use "variables" as *;

// ===========================================================================
// Page header and the space under it: the design reference's header (NewEvaluation.module.scss, .ev__header) for every
// page. An eyebrow with a short rule, the title, one line on what the page is for, and the status on the right. The
// content starts a small step below it on the paper background.
// Font sizes are in `em` of the header's base size, as in the reference.
// ===========================================================================

%micro {
  font-family: $font-mono;
  font-size: 0.8462em; // 0.6875rem / 0.8125rem
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
}

.ph {
  position: sticky; top: 0; z-index: 50;
  font-size: 0.8125rem;
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 1rem;
  padding: 24px 32px 20px;
  border-bottom: 1px solid $line;
  background: $card;

  h1 {
    font-family: $font-display;
    font-size: 1.8462em; // 1.5rem / 0.8125rem
    font-weight: 800;
    letter-spacing: -0.02em;
    line-height: 1.2;
    color: $ink;
    display: flex; align-items: center; gap: 6px; min-width: 0;
  }
}
/* "Model Eval > Dashboard": the app's logo and name, then the page */
.ph-logo { flex-shrink: 0; align-self: center; margin: 0 -4px 0 -2px; }
.ph-app { flex-shrink: 0; color: $ink-3; font-weight: 700; text-decoration: none; border-radius: 6px; transition: color 0.15s ease; &:hover { color: $signal-active; } }
.ph-sep { color: $ink-3; }
.ph-name { min-width: 0; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.ph-app-s { color: $ink-2; &::after { content: "/"; margin-left: 8px; color: $ink-3; } }
.ph-t { flex: 1; min-width: 0; }

.ph-eyebrow {
  @extend %micro;
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 6px;
  color: $signal-active;

  &::before { content: ""; width: 16px; height: 2px; border-radius: 2px; background: $signal-active; }
}
.ph-sub {
  margin-top: 4px;
  font-size: 1.0385em; // 0.84375rem / 0.8125rem
  color: $ink-2;
  white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
}

/* right side: the status pill, the time zone and the bell */
.ph-side { flex-shrink: 0; display: flex; align-items: center; gap: 10px; }
.ph-state {
  display: inline-flex; align-items: center; gap: 7px; padding: 7px 13px; border-radius: 999px;
  border: 1px solid $line; background: $paper;
  font-family: $font-mono; font-size: 0.8846em; font-weight: 700; letter-spacing: 0.06em; text-transform: uppercase; // 0.71875rem / 0.8125rem
  color: $ink-2; white-space: nowrap; text-decoration: none;
  transition: border-color 0.15s ease;

  &::before { content: ""; width: 6px; height: 6px; border-radius: 50%; background: $ink-3; }
  &:hover { border-color: $ink-3; }

  &.is-busy {
    color: $signal-active; background: $wash; border-color: rgba($signal, 0.35);
    &::before { background: $signal-active; animation: me-ph-pulse 1.1s ease-in-out infinite; }
  }
}
@keyframes me-ph-pulse { 50% { opacity: 0.35; } }
.ph-tz { display: inline-flex; align-items: center; gap: 6px; font-size: 0.9231em; font-weight: 600; color: $ink-3; white-space: nowrap; }

/* the page: a small, even space between the header and the first block */
.page { width: 100%; max-width: 1800px; padding: 22px 32px 26px; }

@media (max-width: 1100px) { .ph-tz { display: none; } }
@media (max-width: 899px) {
  .ph { align-items: center; gap: 10px; padding: 14px 16px 12px; h1 { font-size: 1.5385em; } }
  .page { padding: 16px 16px 26px; }
}
@media (max-width: 599px) { .ph-sub, .ph-state { display: none; } }
