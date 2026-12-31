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
        {!phone && <span className="ph-logo"><LogoMark size={52} animated={false} /></span>}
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
.ph-logo { flex-shrink: 0; align-self: center; margin: 0 -2px 0 -3px; }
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



























//final
Model Eval inside SemcoEval, v29, 31 Dec 2026
The code goes into semcoeval-app/src/ModelEval, plus one new file: src/api/axiosInstance1.ts.
AppRoutes.tsx and Sidebar.tsx are the same as in v23.

New in v29: the page header shows the logo and "Model Eval > page name". Changed since v28:
- src/ModelEval/components/layout/ModelEvalLayout.tsx
- src/ModelEval/styles/_page-header.scss

New in v28: the sidebar shows the Model Eval logo. Changed since v27, in src/ModelEval/components/layout:
- ModelEvalNav.tsx
- ModelEvalNav.module.scss
- Logo.tsx

New in v27: the open Model Eval menu has no background, and its pages are indented. Changed since v26:
- src/ModelEval/components/layout/ModelEvalNav.module.scss
- src/ModelEval/components/layout/ModelEvalNav.tsx (only a comment)

New in v26: new design of the Model Eval menu in the sidebar. Changed since v25:
- src/ModelEval/components/layout/ModelEvalNav.tsx
- src/ModelEval/components/layout/ModelEvalNav.module.scss
- src/ModelEval/styles/_menu.scss (the same menu on phones)

New in v25: Model Eval pages scroll by themselves, so long pages always get a scrollbar.
Only src/ModelEval/styles/_root.scss changed in that version.

New in v24: API calls are made like in the rest of SemcoEval.
- src/api/axiosInstance1.ts: the axios instance and interceptor for the Model Eval backend
- src/ModelEval/api/endpoints/*.ts: one file per area (jobsApi, trialsApi, downloadsApi, ...); the pages call these
- src/ModelEval/api/client.ts is gone: delete it if you copy the files by hand

Needed outside src:
1. npm install @tanstack/react-query@5.59.0 recharts@2.13.0 react-markdown@9.1.0 remark-gfm@4.0.1
2. In vite.config.ts, inside server.proxy, before '/api':
      '/model-eval-api': {
        target: 'http://localhost:8000',   // the Model Eval backend
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/model-eval-api/, '/api'),
      },

Full content of each file follows under ===== FILE: headers.

  src/api/axiosInstance1.ts
  src/ModelEval/App.tsx
  src/ModelEval/ModelEvalEntry.tsx
  src/ModelEval/api/downloads.ts
  src/ModelEval/api/endpoints/agent.ts
  src/ModelEval/api/endpoints/auth.ts
  src/ModelEval/api/endpoints/downloads.ts
  src/ModelEval/api/endpoints/health.ts
  src/ModelEval/api/endpoints/huggingFace.ts
  src/ModelEval/api/endpoints/jobs.ts
  src/ModelEval/api/endpoints/knownIssues.ts
  src/ModelEval/api/endpoints/metrics.ts
  src/ModelEval/api/endpoints/perf.ts
  src/ModelEval/api/endpoints/profiles.ts
  src/ModelEval/api/endpoints/recipes.ts
  src/ModelEval/api/endpoints/reports.ts
  src/ModelEval/api/endpoints/servers.ts
  src/ModelEval/api/endpoints/settingEffects.ts
  src/ModelEval/api/endpoints/settings.ts
  src/ModelEval/api/endpoints/tasks.ts
  src/ModelEval/api/endpoints/trials.ts
  src/ModelEval/api/jobs.ts
  src/ModelEval/api/models.ts
  src/ModelEval/api/perf.ts
  src/ModelEval/api/profiles.ts
  src/ModelEval/api/types.ts
  src/ModelEval/components/agent/modelCard.tsx
  src/ModelEval/components/common/AgentSource.tsx
  src/ModelEval/components/common/BestResult.tsx
  src/ModelEval/components/common/BestSoFarChart.tsx
  src/ModelEval/components/common/Chips.tsx
  src/ModelEval/components/common/CopyButton.tsx
  src/ModelEval/components/common/DiffView.tsx
  src/ModelEval/components/common/Fold.tsx
  src/ModelEval/components/common/GpuTiles.tsx
  src/ModelEval/components/common/JobStepper.tsx
  src/ModelEval/components/common/PageErrorBoundary.tsx
  src/ModelEval/components/common/Scale.tsx
  src/ModelEval/components/common/ServerLog.tsx
  src/ModelEval/components/common/StaleJobWarning.tsx
  src/ModelEval/components/common/UsersChart.tsx
  src/ModelEval/components/common/chartKit.tsx
  src/ModelEval/components/dashboard/MiniCharts.tsx
  src/ModelEval/components/dashboard/ServerBand.tsx
  src/ModelEval/components/job/Conditions.tsx
  src/ModelEval/components/job/FinalConfig.tsx
  src/ModelEval/components/job/JobAnswer.tsx
  src/ModelEval/components/job/ReportView.tsx
  src/ModelEval/components/job/SearchStory.tsx
  src/ModelEval/components/job/story.ts
  src/ModelEval/components/job/verdictReasons.ts
  src/ModelEval/components/layout/AttentionBell.tsx
  src/ModelEval/components/layout/Logo.tsx
  src/ModelEval/components/layout/ModelEvalLayout.tsx
  src/ModelEval/components/layout/ModelEvalNav.module.scss
  src/ModelEval/components/layout/ModelEvalNav.tsx
  src/ModelEval/components/layout/ThemeToggle.tsx
  src/ModelEval/components/layout/nav.tsx
  src/ModelEval/config.ts
  src/ModelEval/hooks/useAuth.ts
  src/ModelEval/index.tsx
  src/ModelEval/pages/Compare/CompareJobsPage.tsx
  src/ModelEval/pages/Dashboard/DashboardPage.tsx
  src/ModelEval/pages/Downloads/DownloadDialog.tsx
  src/ModelEval/pages/Downloads/DownloadList.tsx
  src/ModelEval/pages/Downloads/DownloadsPage.tsx
  src/ModelEval/pages/Downloads/ModelDetailsDrawer.tsx
  src/ModelEval/pages/Downloads/NewModelsTab.tsx
  src/ModelEval/pages/Downloads/OrgBrowsePage.tsx
  src/ModelEval/pages/Downloads/RowMenu.tsx
  src/ModelEval/pages/Downloads/hooks.ts
  src/ModelEval/pages/Downloads/state.ts
  src/ModelEval/pages/Explorer/ExplorerPage.tsx
  src/ModelEval/pages/Jobs/AccuracySampling.tsx
  src/ModelEval/pages/Jobs/AgentHighlights.tsx
  src/ModelEval/pages/Jobs/AgentTab.tsx
  src/ModelEval/pages/Jobs/BatchUpload.tsx
  src/ModelEval/pages/Jobs/JobDetailPage.tsx
  src/ModelEval/pages/Jobs/JobsPage.tsx
  src/ModelEval/pages/Jobs/ModelProfileLine.tsx
  src/ModelEval/pages/Jobs/SubmitJobPage.tsx
  src/ModelEval/pages/Login/LoginPage.tsx
  src/ModelEval/pages/Metrics/MetricsPage.tsx
  src/ModelEval/pages/Models/KnownIssuesTab.tsx
  src/ModelEval/pages/Models/ModelsPage.tsx
  src/ModelEval/pages/Models/ProfilesTab.tsx
  src/ModelEval/pages/Models/RecipesTab.tsx
  src/ModelEval/pages/Models/SettingEffectsTab.tsx
  src/ModelEval/pages/Perf/PerfResults.tsx
  src/ModelEval/pages/Perf/PerfSubmitForm.tsx
  src/ModelEval/pages/Perf/ProfilePicker.tsx
  src/ModelEval/pages/Perf/StartPerfDialog.tsx
  src/ModelEval/pages/Reports/ReportsPage.tsx
  src/ModelEval/pages/Settings/ReadingCheckPanel.tsx
  src/ModelEval/pages/Settings/SectionForm.tsx
  src/ModelEval/pages/Settings/ServersPanel.tsx
  src/ModelEval/pages/Settings/SettingsPage.tsx
  src/ModelEval/pages/Settings/sections.ts
  src/ModelEval/pages/Trials/TrialDetailPage.tsx
  src/ModelEval/portal.ts
  src/ModelEval/queryClient.ts
  src/ModelEval/router.tsx
  src/ModelEval/session.ts
  src/ModelEval/styles/_app.scss
  src/ModelEval/styles/_dashboard.scss
  src/ModelEval/styles/_helpers.scss
  src/ModelEval/styles/_menu.scss
  src/ModelEval/styles/_models.scss
  src/ModelEval/styles/_page-header.scss
  src/ModelEval/styles/_reports.scss
  src/ModelEval/styles/_reset.scss
  src/ModelEval/styles/_rich.scss
  src/ModelEval/styles/_root.scss
  src/ModelEval/styles/_system.scss
  src/ModelEval/styles/_variables.scss
  src/ModelEval/styles/index.scss
  src/ModelEval/styles/toggle.scss
  src/ModelEval/theme/theme.ts
  src/ModelEval/ui/compat-icons.tsx
  src/ModelEval/ui/compat.tsx
  src/ModelEval/ui/icons.tsx
  src/ModelEval/ui/index.tsx
  src/ModelEval/ui/sx.ts
  src/ModelEval/utils/format.ts

===== FILE: src/api/axiosInstance1.ts =====
import axios from 'axios';
import type { AxiosError } from 'axios';
import { API_BASE, SIGNED_OUT } from '../ModelEval/config';

// The axios instance of the Model Eval backend; axiosInstance.ts is the one of SemcoEval's own backend.
// Used by the files in ModelEval/api/endpoints.
//
// Two differences from axiosInstance.ts, because this backend works differently:
// - it signs in with its own session cookie, so SemcoEval's bearer token is not sent to it;
// - no time limit: some of its answers take longer than 20 seconds.

/** What a failed call rejects with. `message` is ready to show; `detail` is what the backend sent. */
export class ApiError extends Error {
  status: number;          // 0 = no answer at all
  detail?: unknown;

  constructor(status: number, message: string, detail?: unknown) {
    super(message);
    this.status = status;
    this.detail = detail;
  }
}

export const api1 = axios.create({
  baseURL: API_BASE,
  withCredentials: true,
  headers: {
    'Content-Type': 'application/json',
  },
});

// ---- Response interceptor: normalize answers and errors + handle 401 ----
api1.interceptors.response.use(
  (response) => {
    if (response.status === 204) response.data = undefined;
    // A web page instead of data: nothing forwards API_BASE to the Model Eval backend.
    if (String(response.headers['content-type'] ?? '').includes('text/html')) {
      return Promise.reject(new ApiError(response.status,
        `${API_BASE} is not connected to the Model Eval backend. Forward it in vite.config.ts (development) or nginx (production)`));
    }
    return response;
  },
  (error: AxiosError<{ detail?: unknown }>) => {
    if (axios.isCancel(error)) return Promise.reject(error); // the page itself stopped waiting

    const status = error.response?.status;
    if (status === undefined) {
      return Promise.reject(new ApiError(0, "Model Eval can't be reached. Check your network connection, then try again"));
    }

    // The session ended (expired, or signed out in another tab): Model Eval shows its sign-in page.
    if (status === 401 && !error.config?.url?.startsWith('/auth/')) {
      window.dispatchEvent(new Event(SIGNED_OUT));
    }

    const detail = error.response?.data?.detail;
    // The backend writes "job not found"; an error box reads better as a sentence: "Job not found".
    const text = messageFrom(detail) ?? statusText(status);
    return Promise.reject(new ApiError(status, text.charAt(0).toUpperCase() + text.slice(1), detail));
  }
);

function statusText(status: number): string {
  if (status >= 502 && status <= 504) return `Model Eval's backend isn't answering (${status}). It may be restarting: try again in a minute`;
  if (status >= 500) return `Model Eval's backend had an error (${status}). Try again; if it stays, the backend log says why`;
  return `The request was not accepted (${status})`;
}

function messageFrom(detail: unknown): string | undefined {
  if (typeof detail === 'string') return detail;
  if (!Array.isArray(detail)) return undefined;
  return detail
    // "concurrencies: each user count must be between 1 and 4,096" (pydantic's "Value error, " prefix dropped)
    .map((d) => (d && typeof d === 'object' && 'msg' in d
      ? `${(d as { loc?: unknown[] }).loc?.slice(-1)[0] ?? ''}: ${(d as { msg: string }).msg.replace(/^(Value|Assertion) error, /, '')}`
      : String(d)))
    .join('; ');
}

export default api1;

===== FILE: src/ModelEval/App.tsx =====
import { lazy } from "react";
import { Navigate, Route, Routes, useLocation } from "./router";
import { Alert, Button, Loading } from "./ui";
import ModelEvalLayout from "./components/layout/ModelEvalLayout";
import { useMe } from "./hooks/useAuth";
import DashboardPage from "./pages/Dashboard/DashboardPage";
import LoginPage from "./pages/Login/LoginPage";

// Mounted under MODEL_EVAL_BASE (config.ts), so the paths here are relative to it. The dashboard and login load first;
// every other page (and its charts) loads on first visit.
const CompareJobsPage = lazy(() => import("./pages/Compare/CompareJobsPage"));
const DownloadsPage = lazy(() => import("./pages/Downloads/DownloadsPage"));
const OrgBrowsePage = lazy(() => import("./pages/Downloads/OrgBrowsePage"));
const ExplorerPage = lazy(() => import("./pages/Explorer/ExplorerPage"));
const JobDetailPage = lazy(() => import("./pages/Jobs/JobDetailPage"));
const JobsPage = lazy(() => import("./pages/Jobs/JobsPage"));
const SubmitJobPage = lazy(() => import("./pages/Jobs/SubmitJobPage"));
const MetricsPage = lazy(() => import("./pages/Metrics/MetricsPage"));
const ModelsPage = lazy(() => import("./pages/Models/ModelsPage"));
const ReportsPage = lazy(() => import("./pages/Reports/ReportsPage"));
const SettingsPage = lazy(() => import("./pages/Settings/SettingsPage"));
const TrialDetailPage = lazy(() => import("./pages/Trials/TrialDetailPage"));

function Protected() {
  const loc = useLocation();
  const { data: me, isLoading, error, refetch, isFetching } = useMe();
  if (isLoading) return <Loading full />;
  // not signed in is a 401 (me = null); anything else (server down, 5xx) is not a reason to show the login page
  if (me === undefined && error) {
    return (
      <div className="center" style={{ minHeight: "calc(100 * var(--vh, 1vh))", padding: 16 }}>
        <Alert tone="error" style={{ maxWidth: 560 }} title="Cannot reach the Model Eval server">
          <div>{(error as Error).message}. Your session is kept; retry once it is back.</div>
          <Button size="sm" variant="outline" className="mt-8" disabled={isFetching} onClick={() => void refetch()}>
            {isFetching ? "Trying…" : "Retry"}
          </Button>
        </Alert>
      </div>
    );
  }
  if (!me) {
    // back to this page after signing in
    const here = loc.pathname + loc.search + loc.hash;
    return <Navigate to={here === "/" ? "/login" : `/login?next=${encodeURIComponent(here)}`} replace />;
  }
  return <ModelEvalLayout />;
}

export default function App() {
  return (
    <Routes>
      <Route path="login" element={<LoginPage />} />
      <Route element={<Protected />}>
        <Route index element={<DashboardPage />} />
        <Route path="submit" element={<SubmitJobPage />} />
        <Route path="jobs" element={<JobsPage />} />
        <Route path="jobs/:id" element={<JobDetailPage />} />
        <Route path="compare" element={<CompareJobsPage />} />
        <Route path="downloads" element={<DownloadsPage />} />
        <Route path="downloads/new-models" element={<DownloadsPage />} />
        <Route path="downloads/orgs/:watchId" element={<OrgBrowsePage />} />
        <Route path="trials/:id" element={<TrialDetailPage />} />
        <Route path="explorer" element={<ExplorerPage />} />
        <Route path="metrics" element={<MetricsPage />} />
        <Route path="reports" element={<ReportsPage />} />
        <Route path="models" element={<ModelsPage />} />
        <Route path="recipes" element={<ModelsPage />} />
        <Route path="known-issues" element={<ModelsPage />} />
        <Route path="what-helped" element={<ModelsPage />} />
        <Route path="settings" element={<SettingsPage />} />
        <Route path="*" element={<Navigate to="/" replace />} />
      </Route>
    </Routes>
  );
}

===== FILE: src/ModelEval/ModelEvalEntry.tsx =====
// What routes/AppRoutes.tsx mounts. Model Eval (its pages, charts and styles) loads on the first visit, so the rest of
// SemcoEval starts as fast as before.
import { Component, lazy, Suspense, type ReactNode } from "react";

const ModelEval = lazy(() => import("./index"));

/** If its files cannot be loaded (for example a tab that was open during an update), only this area says so. */
class LoadBoundary extends Component<{ children: ReactNode }, { failed: boolean }> {
  state = { failed: false };
  static getDerivedStateFromError() { return { failed: true }; }
  render() {
    if (!this.state.failed) return this.props.children;
    return (
      <div style={{ padding: 40 }}>
        <p style={{ marginBottom: 12 }}>Model Eval could not be loaded.</p>
        <button type="button" className="btn btn-ghost" onClick={() => window.location.reload()}>Reload</button>
      </div>
    );
  }
}

export default function ModelEvalEntry() {
  return (
    <LoadBoundary>
      <Suspense fallback={null}><ModelEval /></Suspense>
    </LoadBoundary>
  );
}

===== FILE: src/ModelEval/api/downloads.ts =====
// Model downloads: fetched on the download machine (Hugging Face CLI + hf-xet), copied to servers (rsync / scp),
// each in its own tmux session on the download machine.

export type RunStatus = "queued" | "running" | "done" | "failed" | "cancelled";

export interface ModelCopy {
  id: number; download_id: number; server_id: number; server_name: string | null; dest_path: string;
  method: "rsync" | "scp"; status: RunStatus; bytes_done: number | null; bytes_total: number | null;
  percent: number | null; message: string | null; log_tail: string | null; tmux_session: string | null;
  attach: string | null; attempts: number; created_at: string | null; started_at: string | null; finished_at: string | null;
}

export interface ModelDownload {
  id: number; repo_id: string; revision: string; include: string[] | null; exclude: string[] | null;
  server_id: number; server_name: string | null; path: string; status: RunStatus;
  bytes_done: number | null; bytes_total: number | null; percent: number | null; files_total: number | null;
  commit_sha: string | null; message: string | null; log_tail: string | null; tmux_session: string | null;
  verify: boolean; verify_result: VerifyResult | null; action: "download" | "verify";
  attach: string | null; attempts: number; created_by: string | null; created_at: string | null;
  started_at: string | null; finished_at: string | null; transfers: ModelCopy[];
}

/** The integrity check: every file against the SHA-256 / git hash Hugging Face lists for it. */
export interface VerifyResult {
  state: "running" | "ok" | "failed" | "unavailable"; reason?: string; commit?: string | null;
  files?: number; files_done?: number; bytes_total?: number; bytes_done?: number; rate?: number;
  sha256?: number; git_sha1?: number; size_only?: number; seconds?: number;
  bad?: { file: string; why: string }[]; missing?: string[];
}

export interface Machine {
  id: number; name: string; host: string; role: string; enabled: boolean; models_folder: string;
  last_check: Record<string, unknown> | null;
}

export const ACTIVE: RunStatus[] = ["queued", "running"];

/** 12_300_000_000 → "12.3 GB" */
export function bytes(n: number | null | undefined): string {
  if (n == null) return "?";
  if (n >= 1e12) return `${(n / 1e12).toFixed(2)} TB`;
  if (n >= 1e9) return `${(n / 1e9).toFixed(1)} GB`;
  if (n >= 1e6) return `${(n / 1e6).toFixed(0)} MB`;
  if (n < 1e3) return `${Math.max(0, Math.round(n))} B`;
  return `${Math.round(n / 1e3)} kB`;
}

/** "a, b\nc" → ["a", "b", "c"] */
export const patterns = (text: string) => text.split(/[\n,]+/).map((x) => x.trim()).filter(Boolean);

/** Qwen/Qwen3-0.6B or https://huggingface.co/Qwen/Qwen3-0.6B/tree/main → Qwen3-0.6B (the default folder name) */
export function repoName(text: string): string {
  const t = text.trim().replace(/^https?:\/\/(www\.)?(huggingface\.co|hf\.co)\/(models\/)?/, "").replace(/\/tree\/.*$/, "")
    .replace(/[?#].*$/, "").replace(/\/+$/, "");
  return t.split("/").pop() ?? "";
}

/** A watched Hugging Face organization: the worker looks every interval_minutes for models that appeared. */
export interface WatchModel {
  id: number; repo_id: string; status: "new" | "seen" | "dismissed" | "downloaded"; matched: boolean;
  created_at_hf: string | null; first_seen_at: string | null; download_id: number | null;
  info: { pipeline_tag?: string; library_name?: string; likes?: number; downloads?: number; private?: boolean;
          gated?: string | boolean; base_model?: string } | null;
}
export interface Watch {
  id: number; org: string; enabled: boolean; interval_minutes: number; match: string[] | null;
  baseline_done: boolean; check_now: boolean; last_checked_at: string | null; last_ok_at: string | null;
  last_error: string | null; models_seen: number; new_count: number; models: WatchModel[]; created_at: string | null;
}
export const WATCH_INTERVALS: [number, string][] = [[15, "15 min"], [30, "30 min"], [60, "1 hour"], [180, "3 hours"],
  [360, "6 hours"], [720, "12 hours"], [1440, "1 day"]];

/** Where a download goes when nothing else is said (Settings → Model downloads). */
export interface DownloadDefaults { machine_id: number | null; download_dir: string | null; copy_dir: string | null; download_base: string | null }

/** Every model recorded for a watched organization, one page of it (Model downloads → a watched organization). */
export interface WatchBrowse {
  watch_id: number; org: string; total: number; all: number; items: WatchModel[];
  tasks: { name: string; count: number }[]; libraries: { name: string; count: number }[];
  statuses: Record<string, number>;
}

/** What Hugging Face says about one model: fetched by the worker when opened, then kept (refresh on request). */
export interface QuantVariant {
  repo_id: string; official: boolean; kind: string | null; downloads: number | null; likes: number | null;
  created_at: string | null; gated: string | boolean | null;
}
export interface ModelDetails {
  repo_id: string; sha?: string; author?: string; created_at?: string; last_modified?: string;
  private?: boolean; gated?: string | boolean; pipeline_tag?: string; library_name?: string; license?: string;
  parameters?: number; parameters_by_dtype?: Record<string, number>;
  model_bytes?: number; weight_format?: string; weight_formats?: Record<string, number>; safetensors_files?: number;
  weight_files?: number; weight_rule?: string; other_weight_bytes?: number;
  gguf_versions?: { name: string; bytes: number; files: number }[]; model_bytes_min?: number; model_bytes_max?: number;
  file_count?: number; total_bytes?: number; quantization?: string;
  files?: { name: string; size: number | null; text: string; cut: boolean }[];
  files_not_read?: { name: string; size: number | null; why: string }[]; files_refused?: string[];
  variants?: QuantVariant[]; missing?: string[];
}
export interface ModelDetailsOut {
  repo_id: string; details: ModelDetails | null; error: string | null; fetched_at: string | null; fresh: boolean;
  task_id: number | null;
  downloads: { id: number; status: RunStatus; path: string; machine: string | null; revision: string }[];
  watched: { watch_id: number; model_id: number; status: string }[];
}

/** 1.03 T / 8.2 B / 600 M parameters */
export function count(n: number | null | undefined): string {
  if (!n) return "—";
  for (const [v, u] of [[1e12, "T"], [1e9, "B"], [1e6, "M"], [1e3, "K"]] as const)
    // Number() drops trailing zeros after the point only: 480 stays 480, 1.50 becomes 1.5
    if (n >= v) return `${Number((n / v).toFixed(n / v >= 100 ? 0 : n / v >= 10 ? 1 : 2))} ${u}`;
  return String(n);
}

===== FILE: src/ModelEval/api/endpoints/agent.ts =====
import api1 from '../../../api/axiosInstance1';
import type { ReadingOut } from '../models';

export const agentApi = {
  readingCheck: () => api1.get<ReadingOut>('/agent/reading-check').then((r) => r.data),

  runReadingCheck: () => api1.post<ReadingOut>('/agent/reading-check').then((r) => r.data),
};

===== FILE: src/ModelEval/api/endpoints/auth.ts =====
import api1 from '../../../api/axiosInstance1';
import type { User } from '../types';

export const authApi = {
  me: () => api1.get<User>('/auth/me').then((r) => r.data),

  login: (payload: { username: string; password: string }) =>
    api1.post<User>('/auth/login', payload).then((r) => r.data),

  logout: () => api1.post<void>('/auth/logout').then(() => undefined),
};

===== FILE: src/ModelEval/api/endpoints/downloads.ts =====
import api1 from '../../../api/axiosInstance1';
import type { DownloadDefaults, Machine, ModelCopy, ModelDownload } from '../downloads';

export const downloadsApi = {
  list: () => api1.get<ModelDownload[]>('/downloads').then((r) => r.data),

  get: (downloadId: number) => api1.get<ModelDownload>(`/downloads/${downloadId}`).then((r) => r.data),

  machines: () => api1.get<Machine[]>('/downloads/machines').then((r) => r.data),

  defaults: () => api1.get<DownloadDefaults>('/downloads/defaults').then((r) => r.data),

  create: (payload: Record<string, unknown>) => api1.post<ModelDownload>('/downloads', payload).then((r) => r.data),

  cancel: (downloadId: number) => api1.post<unknown>(`/downloads/${downloadId}/cancel`).then((r) => r.data),

  retry: (downloadId: number) => api1.post<unknown>(`/downloads/${downloadId}/retry`).then((r) => r.data),

  verify: (downloadId: number) => api1.post<unknown>(`/downloads/${downloadId}/verify`).then((r) => r.data),

  remove: (downloadId: number) => api1.delete<void>(`/downloads/${downloadId}`).then(() => undefined),

  copyTo: (downloadId: number, payload: { server_ids: number[]; method: string; dest_path: string | null }) =>
    api1.post<ModelCopy[]>(`/downloads/${downloadId}/copies`, payload).then((r) => r.data),
};

// One download copied to one server.
export const copiesApi = {
  cancel: (copyId: number) => api1.post<unknown>(`/copies/${copyId}/cancel`).then((r) => r.data),

  retry: (copyId: number) => api1.post<unknown>(`/copies/${copyId}/retry`).then((r) => r.data),

  remove: (copyId: number) => api1.delete<void>(`/copies/${copyId}`).then(() => undefined),
};

===== FILE: src/ModelEval/api/endpoints/health.ts =====
import api1 from '../../../api/axiosInstance1';

export const healthApi = {
  // Asked before the first page: never waits more than 2 seconds.
  get: () => api1.get<{ time_zone?: string }>('/health', { timeout: 2000 }).then((r) => r.data),
};

===== FILE: src/ModelEval/api/endpoints/huggingFace.ts =====
import api1 from '../../../api/axiosInstance1';
import type { ModelDetailsOut, ModelDownload, Watch, WatchBrowse } from '../downloads';

// Organizations watched for new models.
export const watchesApi = {
  list: () => api1.get<Watch[]>('/hf-watches').then((r) => r.data),

  newCount: () => api1.get<{ new: number }>('/hf-watches/new-count').then((r) => r.data),

  models: (watchId: number, params: URLSearchParams) =>
    api1.get<WatchBrowse>(`/hf-watches/${watchId}/models`, { params }).then((r) => r.data),

  create: (payload: { org: string; interval_minutes: number; match: string[] }) =>
    api1.post<Watch>('/hf-watches', payload).then((r) => r.data),

  setEnabled: (watchId: number, enabled: boolean) =>
    api1.patch<unknown>(`/hf-watches/${watchId}`, { enabled }).then((r) => r.data),

  checkNow: (watchId: number) => api1.post<unknown>(`/hf-watches/${watchId}/check`).then((r) => r.data),

  dismissAll: (watchId: number) => api1.post<unknown>(`/hf-watches/${watchId}/dismiss-all`).then((r) => r.data),

  remove: (watchId: number) => api1.delete<void>(`/hf-watches/${watchId}`).then(() => undefined),

  dismissModel: (modelId: number) => api1.post<unknown>(`/hf-watch-models/${modelId}/dismiss`).then((r) => r.data),

  downloadModel: (modelId: number, payload: Record<string, unknown>) =>
    api1.post<ModelDownload>(`/hf-watch-models/${modelId}/download`, payload).then((r) => r.data),
};

// What Hugging Face says about one model.
export const hfModelsApi = {
  details: (repoId: string) =>
    api1.get<ModelDetailsOut>(`/hf-models/details?repo_id=${encodeURIComponent(repoId)}`).then((r) => r.data),

  readDetails: (payload: { repo_id: string; refresh: boolean }) =>
    api1.post<ModelDetailsOut>('/hf-models/details', payload).then((r) => r.data),
};

===== FILE: src/ModelEval/api/endpoints/jobs.ts =====
import api1 from '../../../api/axiosInstance1';
import { API_BASE } from '../../config';
import type { AgentRun, BatchCheck, Curves, Job, JobDetail, ValidationReport } from '../jobs';
import type { PerfResults } from '../perf';
import type { Task } from '../types';

export const jobsApi = {
  list: (params: { status?: string; kind?: string; limit?: number } = {}) =>
    api1.get<Job[]>('/jobs', { params }).then((r) => r.data),

  get: (jobId: number) => api1.get<JobDetail>(`/jobs/${jobId}`).then((r) => r.data),

  create: (payload: Record<string, unknown>) => api1.post<Job>('/jobs', payload).then((r) => r.data),

  cancel: (jobId: number) => api1.post<unknown>(`/jobs/${jobId}/cancel`).then((r) => r.data),

  curves: (jobId: number) => api1.get<Curves>(`/jobs/${jobId}/curves`).then((r) => r.data),

  agentRuns: (jobId: number) => api1.get<AgentRun[]>(`/jobs/${jobId}/agent`).then((r) => r.data),

  validationReport: (jobId: number) =>
    api1.get<ValidationReport>(`/jobs/${jobId}/validation-report`).then((r) => r.data),

  // The model profile a job on this folder would use; the answer comes with the task (tasksApi.get).
  findModelProfile: (modelPath: string) =>
    api1.post<Task>('/jobs/model-profile', { model_path: modelPath }).then((r) => r.data),

  // ---- several jobs from one YAML file ----
  checkBatch: (yaml: string) => api1.post<BatchCheck>('/jobs/batch/check', { yaml }).then((r) => r.data),

  createBatch: (payload: { yaml: string; base_accuracy: Record<string, number> }) =>
    api1.post<Job[]>('/jobs/batch', payload).then((r) => r.data),

  // ---- AI Perf ----
  perf: (jobId: number) => api1.get<PerfResults>(`/jobs/${jobId}/perf`).then((r) => r.data),

  startPerf: (jobId: number, payload: { profiles: string[]; priority: number }) =>
    api1.post<Job>(`/jobs/${jobId}/ai-perf`, payload).then((r) => r.data),
};

// Addresses of files, for links the browser downloads itself.
export const jobFiles = {
  batchSample: () => `${API_BASE}/jobs/batch/sample`,
  validationReport: (jobId: number, format: string) => `${API_BASE}/jobs/${jobId}/validation-report/download?format=${format}`,
  perfSummary: (jobId: number) => `${API_BASE}/jobs/${jobId}/perf/download`,
  aiperf: (jobId: number) => `${API_BASE}/jobs/${jobId}/perf/aiperf`,
  aiperfWave: (jobId: number, profile: string, users: number) =>
    `${API_BASE}/jobs/${jobId}/perf/aiperf?profile=${encodeURIComponent(profile)}&users=${users}`,
};

===== FILE: src/ModelEval/api/endpoints/knownIssues.ts =====
import api1 from '../../../api/axiosInstance1';
import type { KnownIssue } from '../models';

export const knownIssuesApi = {
  list: () => api1.get<KnownIssue[]>('/known-issues').then((r) => r.data),

  remove: (issueId: number) => api1.delete<void>(`/known-issues/${issueId}`).then(() => undefined),
};

===== FILE: src/ModelEval/api/endpoints/metrics.ts =====
import api1 from '../../../api/axiosInstance1';
import type { MetricsSummary, MetricsTrends } from '../jobs';

export const metricsApi = {
  summary: () => api1.get<MetricsSummary>('/metrics/summary').then((r) => r.data),

  trends: () => api1.get<MetricsTrends>('/metrics/trends').then((r) => r.data),
};

===== FILE: src/ModelEval/api/endpoints/perf.ts =====
import api1 from '../../../api/axiosInstance1';
import { API_BASE } from '../../config';
import type { Job } from '../jobs';
import type { PerfProfile } from '../perf';

export const perfApi = {
  profiles: () => api1.get<PerfProfile[]>('/perf/profiles').then((r) => r.data),

  createProfile: (payload: Record<string, unknown>) =>
    api1.post<PerfProfile>('/perf/profiles', payload).then((r) => r.data),

  generateProfiles: (payload: Record<string, unknown>) =>
    api1.post<{ profiles: PerfProfile[]; saved: number }>('/perf/profiles/generate', payload).then((r) => r.data),

  removeProfile: (key: string) =>
    api1.delete<void>(`/perf/profiles/${encodeURIComponent(key)}`).then(() => undefined),

  createJob: (payload: Record<string, unknown>) => api1.post<Job>('/perf/jobs', payload).then((r) => r.data),

  createEndpointJob: (payload: Record<string, unknown>) =>
    api1.post<Job>('/perf/endpoint-jobs', payload).then((r) => r.data),
};

// Address of a profile's prompt file (one JSON line per request), for links the browser downloads itself.
export const datasetUrl = (key: string) => `${API_BASE}/perf/profiles/${encodeURIComponent(key)}/dataset`;

===== FILE: src/ModelEval/api/endpoints/profiles.ts =====
import api1 from '../../../api/axiosInstance1';
import type { ProfileDetail, ProfileList } from '../profiles';

export const profilesApi = {
  list: () => api1.get<ProfileList>('/profiles').then((r) => r.data),

  get: (name: string) => api1.get<ProfileDetail>(`/profiles/${encodeURIComponent(name)}`).then((r) => r.data),

  check: (name: string) => api1.post<unknown>(`/profiles/${encodeURIComponent(name)}/check`).then((r) => r.data),

  decideUpdate: (updateId: number, action: 'accept' | 'keep') =>
    api1.post<unknown>(`/profile-updates/${updateId}/${action}`).then((r) => r.data),
};

===== FILE: src/ModelEval/api/endpoints/recipes.ts =====
import api1 from '../../../api/axiosInstance1';
import type { Recipe } from '../jobs';

export const recipesApi = {
  list: () => api1.get<Recipe[]>('/recipes').then((r) => r.data),

  decide: (recipeId: number, action: 'approve' | 'reject') =>
    api1.post<unknown>(`/recipes/${recipeId}/${action}`).then((r) => r.data),
};

===== FILE: src/ModelEval/api/endpoints/reports.ts =====
import api1 from '../../../api/axiosInstance1';
import { API_BASE } from '../../config';
import type { Report } from '../jobs';

export const reportsApi = {
  list: (params: { type?: string; limit?: number } = {}) =>
    api1.get<Report[]>('/reports', { params }).then((r) => r.data),
};

// Address of a report file, for links the browser downloads itself.
export const reportFile = (reportId: number, format: string) => `${API_BASE}/reports/${reportId}/download?format=${format}`;

===== FILE: src/ModelEval/api/endpoints/servers.ts =====
import api1 from '../../../api/axiosInstance1';
import type { Server, ServerFields, Task } from '../types';

export const serversApi = {
  list: () => api1.get<Server[]>('/settings/servers').then((r) => r.data),

  create: (payload: ServerFields) => api1.post<Server>('/settings/servers', payload).then((r) => r.data),

  update: (serverId: number, payload: ServerFields) =>
    api1.put<Server>(`/settings/servers/${serverId}`, payload).then((r) => r.data),

  // Runs in the background: follow the task with tasksApi.get.
  test: (serverId: number) => api1.post<Task>(`/settings/servers/${serverId}/test`).then((r) => r.data),
};

===== FILE: src/ModelEval/api/endpoints/settingEffects.ts =====
import api1 from '../../../api/axiosInstance1';
import type { SettingEffect } from '../models';

export const settingEffectsApi = {
  list: () => api1.get<SettingEffect[]>('/setting-effects').then((r) => r.data),

  forget: (effect: SettingEffect) =>
    api1
      .delete<void>(`/setting-effects/${encodeURIComponent(effect.change_key)}`, {
        params: new URLSearchParams({
          model_family: effect.model_family,
          goal: effect.goal,
          ...(effect.gpu ? { gpu: effect.gpu } : {}),
          ...(effect.prompts ? { prompts: effect.prompts } : {}),
        }),
      })
      .then(() => undefined),
};

===== FILE: src/ModelEval/api/endpoints/settings.ts =====
import api1 from '../../../api/axiosInstance1';
import type { AllSettings, SettingsSection } from '../types';

export const settingsApi = {
  all: () => api1.get<AllSettings>('/settings').then((r) => r.data),

  section: (key: string) => api1.get<SettingsSection>(`/settings/${key}`).then((r) => r.data),

  saveSection: (key: string, payload: Record<string, unknown>) =>
    api1.put<SettingsSection>(`/settings/${key}`, payload).then((r) => r.data),
};

===== FILE: src/ModelEval/api/endpoints/tasks.ts =====
import api1 from '../../../api/axiosInstance1';
import type { Task } from '../types';

// Work the backend's worker does in the background: ask again until its status is "done" or "failed".
export const tasksApi = {
  get: (taskId: number) => api1.get<Task>(`/tasks/${taskId}`).then((r) => r.data),
};

===== FILE: src/ModelEval/api/endpoints/trials.ts =====
import api1 from '../../../api/axiosInstance1';
import type { ExplorerRow, TrialDetail } from '../jobs';

export const trialsApi = {
  get: (trialId: number) => api1.get<TrialDetail>(`/trials/${trialId}`).then((r) => r.data),

  search: (params: URLSearchParams) => api1.get<ExplorerRow[]>('/trials/search', { params }).then((r) => r.data),
};

===== FILE: src/ModelEval/api/jobs.ts =====
// Types for jobs, trials, metrics, reports and recipes (match the backend schemas).

export type JobStatus = "queued" | "preparing" | "running" | "done" | "partial" | "failed" | "alerted" | "cancelled";
export type Verdict = "release" | "conditional" | "hold" | null;

export interface Best {
  trial_number: number;
  tps_per_gpu: number | null;
  ttft_p95_ms: number | null;
  tpot_p95_ms: number | null;
  accuracy?: number | null;            // the GSM8K score accuracy_delta_pp is from
  accuracy_delta_pp: number | null;
  accuracy_mode?: "full" | "quick" | null;
  config: Record<string, unknown>;
}

export interface Job {
  id: number;
  // single_trial: your Docker command, run once; ai_perf: one config measured on long-context workload profiles
  kind?: "model_eval" | "single_trial" | "ai_perf";
  source_job_id?: number | null;       // ai_perf started from this model-eval job's best config
  perf_profiles?: string[] | null;     // ai_perf: profile names
  model_name: string;
  model_path: string;
  base_accuracy: number;
  status: JobStatus;
  phase: string | null;
  priority: number;
  verdict: Verdict;
  goal: { metric: string; concurrency: number; ttft_p95_ms?: number | null; tpot_p95_ms?: number | null } | null;
  workload: string | null;
  image: string | null;
  server_name: string | null;
  stop_reason: string | null;
  failure_kind?: "input" | "system" | null;   // failed jobs: input = what was submitted is wrong (fix and resubmit)
  created_at: string | null;
  started_at: string | null;
  finished_at: string | null;
  best: Best | null;
  start_tps_per_gpu: number | null;
  trial_count: number;
  heartbeat_at: string | null;
  stale_after_seconds: number;
  stability_minutes: number;
  left_seconds?: number | null;        // running: rough time still needed (none until enough jobs finished)
  starts_in_seconds?: number | null;   // queued: rough wait (0 = next, its server is free)
  profile_line?: string | null;        // "Profile: …" / "No profile, …"; null until the job has chosen
}

export interface Trial {
  id: number;
  number: number;
  phase: string;
  search_group: string | null;
  source: string;
  status: string;
  planner_reason: string | null;
  failure_reason: string | null;
  config: Record<string, unknown>;
  diff_from_previous: Record<string, [unknown, unknown]> | null;
  accuracy: number | null;
  accuracy_delta_pp: number | null;
  accuracy_mode?: "full" | "quick" | null;
  tps_per_gpu: number | null;
  ttft_p95_ms: number | null;
  tpot_p95_ms: number | null;
  started_at: string | null;
  finished_at: string | null;
  live_stage?: string | null;   // starting / weights / graphs / ready / error / gsm8k / bench
  live_text?: string | null;    // what the server is doing now, in plain words
  live_at?: string | null;      // when that was last read
  agent_source?: AgentSourceInfo | null;   // for a trial that tested a recipe-agent idea: where it came from
  /** Phase B: did the search adopt this trial as its best (the start, or a win beyond measurement noise and within
   *  your limits)? null outside Phase B; absent from an older server. */
  new_best?: boolean | null;
  gpus?: number[];              // GPU numbers its server was started on; empty: it never started one
}

/** Where a recipe-agent idea came from: page kind ("GitHub issue"), its title, full address, quote. */
export interface AgentSourceInfo { kind: string; title: string | null; url: string | null; quote: string | null }

export interface JobDetail extends Job {
  user_docker_command: string | null;
  eval_settings: Record<string, unknown> | null;
  extra_paths: Record<string, string> | null;
  pins: { pin?: string | null; exclude?: string | null } | null;
  history_mode: string | null;
  hf_model_id: string | null;
  cancel_requested: boolean;
  trials: Trial[];
  job_gpus?: number[];               // GPUs jobs may use on this server: each trial's own are shown among these
  profile_name?: string | null;      // model profile used (rules/profiles/)
  profile_display_name?: string | null;   // the model's public name, as in the Jobs list
  profile_version?: number | null;
  profile_status?: string | null;    // approved / researched / checked (by this job) / family
  checklist?: string[];                    // what the job decided and why, saved as it runs
  accuracy_by_sampling?: SamplingRun[];   // this model's GSM8K at each sampling setting it was tested with
}

// Batch submit (YAML file): result of /jobs/batch/check
export interface BatchIssue { message: string; field: string | null; line: number | null }

export interface BatchRow {
  index: number;                 // 1-based job number in the file
  line: number | null;
  model_name: string | null;
  model_path: string | null;
  has_docker_command: boolean;
  base_accuracy: number | null;
  errors: BatchIssue[];
  warnings: string[];
}

export interface BatchCheck { ok: boolean; file_errors: BatchIssue[]; jobs: BatchRow[] }

export interface Stats { mean?: number; p50?: number; p95?: number; p99?: number }

export interface TrialDetail extends Trial {
  job_id: number;
  job_model_name: string;
  job_gpus?: number[];              // as JobDetail's
  command: string | null;
  deploy_command?: string | null;   // the same without the test-only parts (no job / trial numbers), to deploy
  goal_concurrency?: number;        // the job's goal user count: the headline numbers are at it
  log_path: string | null;
  log_tail?: string | null;     // last server log lines (live while it runs, kept after)
  evals: { dataset: string; mode: string; harness: string | null; num_examples: number | null; accuracy: number | null;
    delta_pp: number | null; invalid_rate: number | null; truncation_rate: number | null; passed: boolean | null;
    limit_pp?: number | null;                        // allowed drop below the base (older results: not stored)
    settings?: Record<string, unknown> | null;        // sampling / thinking settings the check ran with
    accept_length?: number | null }[];               // speculative decoding: accept length on these real questions
  benches: { concurrency: number; num_gpus: number | null; tps_total: number | null; tps_per_gpu: number | null;
    ttft_ms: Stats | null; tpot_ms: Stats | null; itl_ms: Stats | null; e2e_ms: Stats | null;
    accept_length: number | null; mfu: number | null; workload: Record<string, unknown> }[];
  series: { metric: string; concurrency: number | null; interval_s: number; points: [number, number][] }[];
  base_accuracy?: number | null;
  truncation_limit?: number | null;                  // share of cut-off answers that gets flagged
  stability?: Record<string, unknown> | null;        // the report's stability record (stability trials)
  conditions?: ConditionRow[];                        // test conditions: what it ran on and how it was measured
  conditions_text?: string;                           // the same as plain text ("Copy as text")
  conditions_full?: boolean;                          // false: an older trial, only what was stored then
  server_settings?: Record<string, unknown>;          // every setting SGLang reported it used
}

export interface ConditionRow { group: string; label: string; value: string; warn: boolean }

export interface Curves {
  trials: { trial_id: number; number: number;
    points: { concurrency: number; tps_per_gpu: number | null; ttft_p95_ms: number | null; tpot_p95_ms: number | null }[] }[];
}

export interface AgentSource { kind?: string; url?: string; title?: string; error?: string; note?: string }

/** The maker's sampling advice for one mode, read from the model card ("Non-thinking mode for text tasks"). */
export interface SamplingAdvice {
  mode: string; temperature?: number; top_p?: number; top_k?: number; min_p?: number;
  presence_penalty?: number; repetition_penalty?: number;
}

/** What the model card gave: read / gated / not_found / no_name / error. */
export interface CardInfo { repo?: string | null; url?: string | null; card_status?: string; sampling?: SamplingAdvice[] | null }

/** This model's full GSM8K at one sampling setting (first full check of a job). */
export interface SamplingRun {
  temperature: number | null; presence_penalty: number | null; top_k: number | null;
  thinking?: "on" | "off" | null;   // as the test ran (null = not known)
  accuracy: number; job_id: number; trial_number: number; this_job: boolean;
  passed?: boolean | null;          // that job's own verdict on the check (its tolerance)
  limit_pp?: number | null;         // the allowed drop below the reference it was judged with
}

export interface AgentRun {
  id: number;
  model_family: string | null;
  status: string;
  sources: (string | AgentSource)[] | null;
  llm_model: string | null;
  error: string | null;
  created_at: string | null;
  finished_at: string | null;
  candidates: AgentCandidate[];
  events: AgentStep[];                // step-by-step log; old runs are rebuilt from `sources` (no times)
}

export interface AgentCandidate {
  id: number; flags: Record<string, unknown>; source_url: string | null; sglang_version: string | null;
  validation: { ok: boolean; reasons: string[]; notes?: string[]; result?: string; raw?: string;
    reported_result?: string | null; title?: string; gpu?: string | null; why?: string | null;
    quote?: string | null; cached_from?: number;
    env?: Record<string, string>;            // SGLANG_* variables the source page sets for this idea
    // a setup for more GPUs than this server: its other settings are tried with the job's own GPU layout
    adapted?: { from_gpus: number; removed: Record<string, unknown> } | null;
    hints?: Record<string, string>;          // settings the speed search tries itself (the MoE engine)
    // the order the job tries the ideas in: the most likely to help the job's goal first
    rank?: { place: number; of: number; goal: string; why: string } | null } | null;
  tried_trial_id: number | null;
}

/** A failure in plain words; action = which setting fixes it. */
export interface AgentError { message: string; hint?: string | null; detail?: string; action?: "github_token" | "github_token_change" | "llm" | null }

export interface AgentStep {
  t: number | null;                   // seconds since the agent started
  kind: "model" | "cache" | "search" | "page" | "done" | "failed" | "note";
  // model
  architecture?: string; moe?: boolean; size_gb?: number; gpus?: number;
  gpu?: string; gpu_known?: boolean;  // the GPU searched for (from the server's last Test connection)
  // cache
  from_run?: number; from_job?: number | null; days?: number | null; passed?: number;
  pages?: number; copied?: number;    // pages the reused search read; its suggestions copied to this job
  card?: CardInfo | null;             // the reused search's model card
  // model card search step (source "Model card")
  repo?: string | null; card_status?: string; sampling?: SamplingAdvice[];
  found_by?: string | null;   // how the card was found without a name given: "matched by config.json" / the folder's README
  // search
  source?: string; terms?: string[]; found?: number; query?: string | null;
  queries?: { query: string; found: number }[]; issue_pages?: number; pr_pages?: number; perf_pages?: number;
  warning?: AgentError | null;        // e.g. GitHub refused the token, so the search ran without it
  // page
  n?: number; total?: number; url?: string; title?: string; updated?: string | null;
  matched?: string | null; match?: "model" | "family";   // the search term that found the page
  perf?: boolean;                     // found by the performance-report search
  files?: string[];                   // a pull request's changed files read with it (its launch commands)
  issues_ignored?: { error_text: string; why: string }[];  // errors too vague to explain a failure
  status?: "reading" | "done" | "error"; seconds?: number; tokens?: number | null;
  candidate_ids?: number[]; issues?: { error_text: string; fix: string }[];
  // done / note
  queued?: number; note?: string; text?: string;
  error?: AgentError;
}

export interface ValidationReport {
  id: number;
  job_id: number;
  version: number;
  sections: Record<string, unknown>;
  final_command: string | null;
  verdict: Verdict;
  verdict_reasons: string[] | null;
  created_at: string | null;
}

export interface ExplorerRow {
  trial_id: number;
  job_id: number;
  trial_number: number;
  model_name: string;
  phase: string;
  source: string;
  status: string;
  config: Record<string, unknown>;
  tps_per_gpu: number | null;
  accuracy_delta_pp: number | null;
  accuracy_mode?: "full" | "quick" | null;
  finished_at: string | null;
  agent_source?: AgentSourceInfo | null;
  chosen?: boolean;              // the job's chosen config (not merely its fastest trial)
}

export interface MetricsSummary {
  week_start: string;
  gpu_util_pct: number | null;
  gpu_util_target: number;
  mfu_pct: number | null;
  daily_tokens_m: number | null;
  models_validated: number;
  models_conditional: number;
  models_validated_target: number;
  job_completion_pct: number | null;
  job_completion_target: number;
  input_mistakes?: number;           // failed because what was submitted was wrong — not counted in completion
}

export interface MetricsTrends {
  weekly: { week_start: string; label: string; gpu_util_pct: number | null; job_completion_pct: number | null;
    mfu_pct: number | null; daily_tokens_m: number | null; input_mistakes?: number }[];
  daily_tokens: { day: string; tokens_m: number | null }[];
  heatmap: { gpu: number; server?: string | null; label?: string; hours: (number | null)[] }[];
  validated_this_month: { release: number; conditional: number;
    models: { job_id: number; model_name: string; verdict: string; finished_at: string | null }[] };
  targets: { gpu_util_pct: number; job_completion_pct: number; models_validated: number; busy_threshold_pct: number };
}

export interface Report {
  id: number;
  type: "daily" | "weekly";
  period_start: string;
  period_end: string;
  summary: { metrics?: { name: string; value: string | number; target?: string }[]; jobs?: Record<string, unknown>[];
    notes?: string[] } | null;
}

/** One cookbook launch setting: which hardware / precision / strategy it is for, and its server flags. */
export interface RecipeCell {
  match: Record<string, string | number>;
  verified: boolean;
  flags?: string[];
  [key: string]: unknown;
}

export interface Recipe {
  id: number;
  model_family: string;
  source: string;
  source_ref: string | null;
  match: { hf_names?: string[]; architectures?: string[] } | null;
  cells: RecipeCell[] | null;
  docker_images: Record<string, string> | null;
  status: "active" | "draft" | "rejected";
  fetched_at: string | null;
}

===== FILE: src/ModelEval/api/models.ts =====
// Types of the Models page (known issues, what helped) and of the recipe agent's reading test.

export interface KnownIssue {
  id: number; model_family: string | null; error_text: string | null; fix: string | null; source: string | null;
  hits: number; learned: boolean; changes: Record<string, unknown> | null; gpu: string | null;
  flags: string | null; usable: boolean; created_at: string | null;
  refused?: boolean; image?: string | null;
}

export interface JobEffect { job_id: number; outcome: string; gain_pct: number | null; trial: number }

export interface SettingEffect {
  model_family: string; gpu: string | null; goal: string; prompts?: string; change_key: string; label: string;
  change: Record<string, unknown>; helped: number; same: number; hurt: number; failed: number;
  avg_gain_pct: number | null; jobs: JobEffect[]; status: string; last_at: string | null;
}

export interface CaseResult {
  name: string; about: string; url: string; title: string; expect_nothing: boolean;
  expected: { setting: string; found: boolean }[]; found: number; unexpected: number;
  suggestions: string[]; no_quote: string[]; passed: boolean; error?: string; seconds: number; tokens?: number | null;
}

export interface ReadingResult {
  checked_at: string; llm_model: string | null; version: string; seconds: number; cases: CaseResult[];
  expected: number; found: number; pages: number; pages_passed: number; unexpected: number; no_quote: number;
  errors: number;
}

export interface ReadingOut {
  result: ReadingResult | null; out_of_date: string | null; pages: number; llm_set: boolean; enabled: boolean;
}

===== FILE: src/ModelEval/api/perf.ts =====
// AI Perf: workload profiles and per-profile results (match backend app/services/perf_profiles.py, routers/perf.py).
import type { Stats } from "./jobs";

/** How a profile's requests are built and sent. Each user count of the profile is one wave. */
export interface ProfileOptions {
  range_ratio: number;          // 1 = fixed lengths; 0.5 = lengths between half and the full length
  prefix_pct: number;           // share of each prompt shared with other requests (prefix cache); 0 = none
  requests_per_user: number;    // requests each user sends in a wave
  min_requests: number;         // at least this many requests in a wave
  warmup_requests: number;      // sent before each wave, not measured
  cooldown_s: number;           // pause between waves
}

export interface PerfProfile {
  id: number | null;
  key: string;
  name: string;
  description: string | null;
  isl: number;
  osl: number;
  concurrencies: number[];      // the waves: users at the same time
  options: ProfileOptions;
  builtin: boolean;
  exists?: boolean;             // generator preview: a profile with this key is already saved
}

export const DEFAULT_OPTIONS: ProfileOptions = {
  range_ratio: 1, prefix_pct: 0, requests_per_user: 5, min_requests: 8, warmup_requests: 1, cooldown_s: 20,
};

export interface PerfBench {
  concurrency: number; num_gpus: number | null; tps_total: number | null; tps_per_gpu: number | null;
  ttft_ms: Stats | null; tpot_ms: Stats | null; itl_ms: Stats | null; e2e_ms: Stats | null;
  accept_length: number | null;
  perf_metrics: { input_tps?: number; input_tps_per_gpu?: number; total_tps?: number; request_rate?: number;
    completed?: number; num_prompts?: number; duration_s?: number; cache_hit_pct?: number;
    kv_usage_peak_pct?: number; queue_peak?: number; peak_running?: number;
    isl_actual?: number; osl_actual?: number } | null;
  workload: Record<string, unknown>;
  tps_per_user_avg: number | null;      // AIPerf's Output Token Throughput Per User, avg
  latency_avg_ms: number | null;        // AIPerf's Request Latency, avg
  per_user_estimated: boolean;          // from the average time per token: a run from before it was measured
  has_csv: boolean;                     // AIPerf's CSV of this wave can be downloaded
}

export interface PerfProfileResult {
  key: string; name: string; isl: number; osl: number; concurrencies: number[]; options: Partial<ProfileOptions>;
  status: "pending" | "running" | "pass" | "partial" | "fail" | "skipped";
  reason: string | null; trial_id: number | null; trial_number: number | null; benches: PerfBench[];
  // the prompt file the waves replayed (made on the services machine with the model's tokenizer); error: not made
  dataset?: { name: string; rows?: number; isl_mean?: number; osl_mean?: number; tokens?: string; error?: string } | null;
  // the server's readings over the profile's waves, one after the other with the cooldowns between them
  timeline?: Timeline | null;
}

export interface TimelinePoint {
  t: number; users: number; running?: number; queued?: number; kv_pct?: number; tps_per_gpu?: number; gpu_util_pct?: number;
}
export interface Timeline { waves: { users: number; start: number; end: number }[]; points: TimelinePoint[]; cooldown_s: number }

/** What the server is doing now (while the job runs): a wave and its last reading, or the cooldown before one. */
export type PerfLive =
  | { state: "wave"; profile: string; users: number; wave: number; waves: number; requests: number; t: number; at: string;
      running?: number; queued?: number; kv_pct?: number; tps_per_gpu?: number; gpu_util_pct?: number }
  | { state: "cooldown"; seconds: number; until: string; at: string;
      next: { profile: string; users: number; wave: number; waves: number } };

export interface PerfEndpoint {
  base_url: string; api?: string; model?: string; tokenizer?: string; gpus?: number; context_length?: number;
  metrics_url?: string; flush_cache?: boolean; has_key: boolean;
}

/** The unit of a speed: a deployed endpoint whose GPU count nobody gave has no per-GPU speeds, only its own. */
export const tpsUnit = (gpusKnown: boolean) => (gpusKnown ? "tok/s per GPU" : "tok/s");

export interface PerfResults {
  job_id: number;
  config: Record<string, unknown> | null;
  config_source: string | null;
  image: string | null;
  source: { job_id: number; trial_number: number; model_name?: string | null; verdict?: string | null } | null;
  checklist: string[];
  summary: string | null;
  profiles: PerfProfileResult[];
  notes?: string[];             // limits of what was measured (single run, draft model, another server …)
  live?: PerfLive | null;
  endpoint?: PerfEndpoint | null;   // AI Perf on a deployed endpoint (never its key: only whether there is one)
  server_time?: string | null;  // the server's clock when read: live times are compared with it, not the browser's
}

/** "32k" / "1,000" */
export const tokens = (n: number) => (n >= 1024 && n % 1024 === 0 ? `${n / 1024}k` : n.toLocaleString());

/** "10 → 20 → 40 users · 5 req/user · 3 warm-up · 4 s cooldown" */
/** The load as two lines: the waves ("10 → 20 → 40 users") and how each is sent ("5 req/user · 1 warm-up · …"). */
export function loadLines(p: { concurrencies: number[]; options: Partial<ProfileOptions> }): [string, string] {
  const o = { ...DEFAULT_OPTIONS, ...p.options };
  const rest = [`${o.requests_per_user} req/user`];
  if (o.warmup_requests) rest.push(`${o.warmup_requests} warm-up`);
  if (o.cooldown_s) rest.push(`${o.cooldown_s} s cooldown`);
  return [`${p.concurrencies.join(" → ")} user${p.concurrencies.length === 1 && p.concurrencies[0] === 1 ? "" : "s"}`, rest.join(" · ")];
}

export function loadText(p: { concurrencies: number[]; options: Partial<ProfileOptions> }): string {
  return loadLines(p).join(" · ");
}

/** "50% shared prefix · lengths 50–100%" or "unique prompts, fixed lengths" */
export function shapeText(o: Partial<ProfileOptions>): string {
  const x = { ...DEFAULT_OPTIONS, ...o };
  return [x.prefix_pct ? `${x.prefix_pct}% shared prefix` : "unique prompts",
    x.range_ratio < 1 ? `lengths ${Math.round(x.range_ratio * 100)}–100%` : "fixed lengths"].join(" · ");
}

/** The profile's prompt file name (long → long.jsonl; one JSON line per request). */
export const datasetName = (key: string) => `${key}.jsonl`;

===== FILE: src/ModelEval/api/profiles.ts =====
// Models → Profiles: model profiles with the automatic daily checks (Hugging Face, OpenRouter, SGLang).

/** A profile's status in plain words, the same on every page and in the report. */
export const profileStatus = (status: string) => (status === "approved" ? "verified" : "not yet verified");

export type Effect = "none" | "may" | "affects";
export type UpdateKind = "auto" | "pending" | "accepted" | "kept" | "superseded";

export interface Finding {
  source: "huggingface" | "openrouter" | "sglang";
  kind: "note" | "update" | "decision";
  effect: Effect;
  title: string;
  detail?: string;
  url?: string | null;
  diff?: string | null;
  update_id?: number;
  state?: string;
}

export interface ProfileCheck {
  id: number;
  checked_at: string;
  ok: boolean;
  errors: string[];
  findings: Finding[];
}

export interface ProfileUpdate {
  id: number;
  kind: UpdateKind;
  profile_version: number;
  effect: Effect;
  source: string;
  title: string;
  detail: string | null;
  changes: Record<string, unknown>;
  before: Record<string, unknown> | null;
  url: string | null;
  diff: string | null;
  created_at: string;
  decided_at: string | null;
}

export interface ProfileSummary {
  name: string;
  display_name: string;
  org: string | null;
  status: string;
  version: number;
  updated: string | null;
  hf_repo: string | null;
  openrouter_model: string | null;
  precision: string | null;
  last_check: ProfileCheck | null;
  pending: number;
  auto_updates: number;
  accepted: number;
  recent_auto: number;
  jobs: number;
}

export interface ProfileList {
  enabled: boolean;
  check_every_hours: number;
  last_checked_at: string | null;
  profiles: ProfileSummary[];
}

export interface ProfileJob {
  id: number;
  model_name: string;
  status: string;
  verdict: string | null;
  created_at: string;
  reference: number | null;
  accuracy: number | null;
  profile_version: number | null;
}

export interface ProfileDetail extends ProfileSummary {
  identity: Record<string, unknown>;
  template_versions: string[];
  accuracy: {
    thinking: string;          // "on · effort high" / "off" / "model default"
    request: Record<string, unknown> | null;
    sampling: Record<string, unknown>;
    never_send: string[];
    reasoning_parser: string | null;
    tool_call_parser: string | null;
    benchmark: string | null;
    runs: number | null;
  };
  reference: {
    model: string | null;
    assumed: Record<string, unknown>;
    providers: string | null;
    try_if_mismatch: Record<string, unknown>[];
    vendor_verifier: string | null;
    do_not_use: string[];
  };
  serving: {
    image: string | null;
    required_flags: Record<string, unknown>;
    start_flags?: Record<string, unknown>;
    keep: Record<string, unknown>;
    forced_by_sglang: Record<string, unknown>;
    avoid_for_accuracy: string[];
    recipes: { name: string; gpu: string | null; flags: Record<string, unknown> }[];     // whole setups the search tries first
    speculative: (string | boolean)[];      // false: speculative decoding off
    speculative_note: string | null;
    known_issues: string[];
  };
  verify: string[];
  applied: { id: number; kind: string; title: string }[];
  warnings: string[];
  updates: ProfileUpdate[];
  checks: ProfileCheck[];
  job_list: ProfileJob[];
}

/** Plain words for an update's effect on the accuracy test. */
export const EFFECT: Record<Effect, { label: string; color: "success" | "warning" | "error" }> = {
  none: { label: "no effect on test", color: "success" },
  may: { label: "may affect test", color: "warning" },
  affects: { label: "affects test", color: "error" },
};

export const SOURCE_LABEL: Record<string, string> = {
  huggingface: "Hugging Face", openrouter: "OpenRouter", sglang: "SGLang",
};

===== FILE: src/ModelEval/api/types.ts =====
export interface User {
  id: number;
  username: string;
  display_name: string | null;
  role: "admin" | "submitter" | "viewer";
}

/** A process holding a GPU, traced to its container and start command by the server check. */
export interface GpuProc {
  pid: number | null; mem_gb: number | null; container: string | null; image: string | null;
  model: string | null; port: number | null; ours: boolean;
}

export interface GpuReading {
  index: number; name: string; util_pct: number | null; memory_used_gb: number; memory_total_gb?: number;
  temp_c: number | null;
  procs?: GpuProc[];               // older checks: not read
  idle_since?: string | null;      // holds memory but does no work, since then
}

/** One of our trials whose SGLang server is up now (live from the database). */
export interface RunningTrial {
  trial_id: number; trial_number: number; job_id: number; model_name: string; phase: string; gpus: number[];
  started_at: string | null;
}

export interface ServerCheck {
  ok: boolean;
  // a download machine's check has no time of its own (see last_check_at), GPU, driver, Docker or image readings
  checked_at?: string;
  gpu_count?: number;
  gpu_names?: string[];
  gpu_memory_gb?: number | null;
  driver?: string | null;
  cuda?: string | null;
  docker_version?: string | null;
  disk: { total_tb: number; free_tb: number } | null;
  busy_gpus?: number[];
  gpus?: GpuReading[];
  images?: { tag: string; size: string; sglang: boolean }[];
  errors: string[];
  // a download machine's check (kind "download"): the tools it needs and whether huggingface.co answers
  kind?: "download";
  hf?: string | null; xet?: string | null; tmux?: string | null; rsync?: string | null; scp?: boolean;
  internet?: boolean; models_folder?: string;
}

export interface ServerFields {
  name: string;
  host: string;
  ssh_port: number;
  ssh_user: string;
  ssh_key_name: string;
  role: "test" | "production" | "disabled" | "download";
  allowed_gpus: string;
  port_range: string;
  metrics_port: number;
  work_folder: string;
  grafana_url: string | null;
  default_image: string | null;
  image_map: Record<string, string> | null;
  enabled: boolean;
  models_folder: string;               // where model folders live on this machine
  transfer_key_path: string | null;    // download machine: the key (a path there) it copies models with
}

export interface Server extends ServerFields {
  id: number;
  last_check: ServerCheck | null;
  last_check_at: string | null;
  running_trials?: RunningTrial[];
  busy_today?: (number | null)[];   // 24 local hours of today: average GPU busy % (null = no reading)
}

export interface Task {
  id: number;
  type: string;
  status: "queued" | "running" | "done" | "failed";
  result: Record<string, unknown> | null;
  error: string | null;
}

export type SettingsSection = Record<string, unknown>;
export type AllSettings = Record<string, SettingsSection>;

===== FILE: src/ModelEval/components/agent/modelCard.tsx =====
// The maker's model card (read by the recipe agent) and the small animated pieces the Agent tab, the Overview
// and the Trial page share: count-up numbers, bars that grow in once, and the card's sampling advice.
import { useEffect, useState } from "react";
import { Tooltip, UrlLink } from "../../ui";
import { useQuery } from "@tanstack/react-query";
import { jobsApi } from "../../api/endpoints/jobs";
import type { AgentCandidate, AgentRun, CardInfo, SamplingAdvice, Trial } from "../../api/jobs";

const HF = "https://huggingface.co/";

/** The agent runs of a job (same query as the Agent tab, so it is fetched once). */
export function useAgentRuns(jobId: number | undefined) {
  return useQuery({
    queryKey: ["agent", jobId], queryFn: () => jobsApi.agentRuns(jobId!), enabled: !!jobId,
    staleTime: 30_000,
  });
}

/** The model card the latest agent run read (or reused from an earlier search), or null. */
export function cardOf(runs: AgentRun[] | undefined): CardInfo | null {
  for (const run of [...(runs ?? [])].reverse()) {
    for (const e of run.events) {
      if (e.kind === "search" && e.source === "Model card") return { repo: e.repo, url: e.url, card_status: e.card_status, sampling: e.sampling ?? [] };
      if (e.kind === "cache" && e.card) return e.card;
    }
  }
  return null;
}

export const fromCard = (c: AgentCandidate) => (c.source_url ?? "").startsWith(HF);

/** An agent idea is kept when its settings are in the final (best) config: its own trial won, or a later trial
 *  that won was built on top of it (e.g. MTP tried in trial 4, the job picked trial 13 which still has MTP). */
export function isKept(c: AgentCandidate, trial: Trial | undefined, best: { trial_number: number; config: Record<string, unknown> } | null | undefined): boolean {
  if (!trial || !best || trial.status !== "pass") return false;
  if (trial.number === best.trial_number) return true;
  const flags = Object.entries(c.flags ?? {});
  return c.validation?.ok === true && flags.length > 0
    && flags.every(([k, v]) => best.config[k] !== undefined && String(best.config[k]) === String(v));
}

/** Whether a test ran with thinking, from what was sent (same rule as the backend's thinking_of): the form's
 *  switch, the template's enable_thinking / thinking_mode, or a reasoning effort (only a thinking run sends one).
 *  null when nothing says. */
export function testThinking(settings: Record<string, unknown> | null | undefined): "on" | "off" | null {
  const st = settings ?? {};
  const ctk = (st.chat_template_kwargs ?? {}) as Record<string, unknown>;
  const effort = st.reasoning_effort ?? ctk.reasoning_effort;
  if (st.thinking === "off" || ctk.enable_thinking === false || ctk.thinking_mode === "chat" || (typeof effort === "string" && effort.toLowerCase() === "none")) return "off";
  if (st.thinking === "on" || ctk.enable_thinking === true || (effort !== undefined && effort !== null && effort !== "")) return "on";
  return null;
}

/** The card's advice that matches how the test ran: the text mode for thinking on / off, else the first one. */
export function pickAdvice(sampling: SamplingAdvice[] | null | undefined, thinking: string | null): SamplingAdvice | null {
  const list = sampling ?? [];
  if (!list.length) return null;
  const text = (m: string) => /text|general|chat/i.test(m) || !/vl|vision|video|coding|webdev/i.test(m);
  const nonThinking = (m: string) => /non[- ]?thinking|instruct/i.test(m);
  const want = list.find((a) => text(a.mode) && (thinking === "on" ? /thinking/i.test(a.mode) && !nonThinking(a.mode) : nonThinking(a.mode)));
  return want ?? list[0];
}

export const ADVICE_KEYS: [keyof SamplingAdvice, string][] = [["temperature", "temperature"], ["top_p", "top_p"],
  ["top_k", "top_k"], ["min_p", "min_p"], ["presence_penalty", "presence penalty"], ["repetition_penalty", "repetition penalty"]];

/** Settings where the test differs from the card's advice: [label, card value, test value]. */
export function adviceDiff(advice: SamplingAdvice | null, used: Record<string, unknown> | null | undefined): [string, number, unknown][] {
  if (!advice) return [];
  return ADVICE_KEYS.flatMap(([k, label]) => {
    const card = advice[k];
    if (typeof card !== "number") return [];
    const mine = used?.[k as string];
    return mine === undefined || mine === null || Number(mine) !== card ? [[label, card, mine ?? "server default"]] : [];
  });
}

/** A number that counts up once when it first appears. */
export function useCountUp(target: number, ms = 1100): number {
  const [v, setV] = useState(0);
  useEffect(() => {
    let raf = 0;
    const t0 = performance.now();
    const step = (t: number) => {
      const p = Math.min(1, (t - t0) / ms);
      setV(target * (1 - Math.pow(1 - p, 3)));
      if (p < 1) raf = requestAnimationFrame(step);
    };
    raf = requestAnimationFrame(step);
    return () => cancelAnimationFrame(raf);
  }, [target, ms]);
  return v;
}

/** A horizontal bar that grows to `pct` once, with an explaining tooltip. */
export function GrowBar({ pct, color, tip, height = 14, marker }: { pct: number; color: string; tip: React.ReactNode; height?: number; marker?: number | null }) {
  const [w, setW] = useState(0);
  useEffect(() => { const id = setTimeout(() => setW(Math.max(0, Math.min(100, pct))), 80); return () => clearTimeout(id); }, [pct]);
  return (
    <Tooltip title={tip} block>
      <div className="growbar" style={{ height }}>
        <div className="growbar-fill" style={{ width: `${w}%`, background: color }} />
        {marker !== undefined && marker !== null && (
          <div className="growbar-marker" style={{ left: `${Math.max(0, Math.min(100, marker))}%` }} />
        )}
      </div>
    </Tooltip>
  );
}

/** The card's sampling advice next to what the test used: reference only, differences in amber. */
export function AdviceLine({ advice, used, url }: { advice: SamplingAdvice; used: Record<string, unknown> | null | undefined; url?: string | null }) {
  const diff = new Set(adviceDiff(advice, used).map(([label]) => label));
  return (
    <p className="text-sm muted mt-4">
      Model card ({advice.mode}):{" "}
      {ADVICE_KEYS.filter(([k]) => typeof advice[k] === "number").map(([k, label], i) => (
        <span key={k} className={diff.has(label) ? "c-warning fw-600" : undefined}>
          {i ? " · " : ""}{label} {String(advice[k])}
        </span>
      ))}
      {" "}— reference only, never applied.{url && <> Card: <UrlLink href={url} /></>}
    </p>
  );
}

===== FILE: src/ModelEval/components/common/AgentSource.tsx =====
import { Tooltip, UrlLink } from "../../ui";
import type { AgentSourceInfo } from "../../api/jobs";

/** Only real web addresses become links (never javascript: or other schemes). */
export const safeUrl = (url: string | null | undefined) => (url && /^https?:\/\//i.test(url) ? url : null);

/** Where a recipe-agent idea came from, under its "from agent" chip: page kind and title, then the full
 *  link. The quote from the page shows on hover. Nothing for trials that did not come from the agent. */
export default function AgentSource({ s, maxWidth = 230 }: { s: AgentSourceInfo | null | undefined; maxWidth?: number | "none" }) {
  if (!s) return null;
  const text = `${s.kind}${s.title ? `: ${s.title}` : ""}`;
  const url = safeUrl(s.url);
  return (
    <Tooltip title={s.quote ? `“${s.quote}”` : ""} block>
      <div className="agent-src" style={{ minWidth: url && maxWidth !== "none" ? 190 : undefined, maxWidth }}>
        <span className="text-xs muted block">{text}</span>
        {url && <UrlLink className="text-xs block" href={url} onClick={(e) => e.stopPropagation()} />}
      </div>
    </Tooltip>
  );
}

/** A trial's reason without the idea's address in brackets, when the link is already shown beside it. */
export const reasonWithoutUrl = (reason: string | null | undefined, s: AgentSourceInfo | null | undefined) =>
  s?.url && reason ? reason.replace(` (${s.url})`, "") : reason ?? "";

===== FILE: src/ModelEval/components/common/BestResult.tsx =====
// The "best result" of a job, said in the job's own goal metric, the same way on the Jobs list and the Dashboard.
import type { Job } from "../../api/jobs";
import { num } from "../../utils/format";
import { metricText } from "./BestSoFarChart";

/** The best trial in the job's own goal metric ("812 ms TTFT p95"), with tok/s under it when the goal is a latency. */
export default function BestResult({ job: j }: { job: Job }) {
  if (j.verdict === "hold")
    return <span className="text-sm muted" title="The job ended on Hold: its best config did not pass the checks">none passed</span>;
  const b = j.best;
  if (!b) return <span className="faint">—</span>;
  const metric = j.goal?.metric ?? "tps_per_gpu";
  const v = metric === "ttft" ? b.ttft_p95_ms : metric === "tpot" ? b.tpot_p95_ms : b.tps_per_gpu;
  const running = j.status === "running" || j.status === "preparing";
  return (
    <div title={`Trial #${b.trial_number}${running ? ", best so far" : ""}`}>
      <div className="text-sm num">{v === null || v === undefined ? "—" : metricText(metric, v)}</div>
      {metric !== "tps_per_gpu" && b.tps_per_gpu !== null &&
        <div className="text-xs muted">{num(b.tps_per_gpu)} tok/s per GPU</div>}
    </div>
  );
}

===== FILE: src/ModelEval/components/common/BestSoFarChart.tsx =====
// Best-so-far curve (agreed design): each dot is one speed trial, numbered on the axis (what it tried is in the
// tooltip); re-tests of the top configs are grey diamonds; the orange stepped line is the best so far, as the job
// decided it. One plain sentence says what happened.
import { Box, Typography } from "../../ui/compat";
import { CartesianGrid, LabelList, Line, LineChart, ResponsiveContainer, Tooltip, XAxis, YAxis } from "recharts";
import type { Trial } from "../../api/jobs";
import { C, ChartLegend, TipBox, niceRange, pctChange, tickFormat, signed, useAxis, useFirstAnimation, type LegendItem } from "./chartKit";
import { msNum, num, pp } from "../../utils/format";
import { FS } from "../../theme/theme";

type Kind = "search" | "retest" | "failed";
export interface Point {
  n: number; label: string; full: string; value: number; kind: Kind;
  record: number; recordSet: boolean; recordTrial: number; prevRecord: number | null; of: number | null; gsm8k: number | null;
  note: string | null;             // the search's own word on it: "+3.1%, new best" / "… within measurement noise …"
  outside: string | null;          // which of your limits it breaks at the goal user count ("TTFT p95 2,410 ms > 2,000 ms")
}

/** Your limits at the goal user count (the job's goal): a config over one is never the search's best while
 *  another stays within them. */
export interface Limits { ttft_p95_ms?: number | null; tpot_p95_ms?: number | null }

function breaks(t: Trial, lim: Limits | undefined): string | null {
  const out: string[] = [];
  if (lim?.ttft_p95_ms && t.ttft_p95_ms != null && t.ttft_p95_ms > lim.ttft_p95_ms)
    out.push(`TTFT p95 ${msNum(t.ttft_p95_ms)} ms > ${msNum(lim.ttft_p95_ms)} ms`);
  if (lim?.tpot_p95_ms && t.tpot_p95_ms != null && t.tpot_p95_ms > lim.tpot_p95_ms)
    out.push(`TPOT p95 ${msNum(t.tpot_p95_ms)} ms > ${msNum(lim.tpot_p95_ms)} ms`);
  return out.length ? out.join(", ") : null;
}

/** The search's note on a trial, appended to its reason by the job ("; +3.1%, new best", "; … stays the best"). */
function searchNote(reason: string | null): string | null {
  const parts = (reason ?? "").split("; ");
  return parts.slice(1).reverse().find((s) => /new best|stays the best/.test(s)) ?? null;
}

// fmt: the number alone, at the precision the app uses everywhere (tok/s whole, latencies by msNum: 8.53 / 41.2 / 812)
const METRIC = {
  tps_per_gpu: { unit: "tok/s per GPU", higher: true, get: (t: Trial) => t.tps_per_gpu, fmt: (v: number) => num(v) },
  ttft: { unit: "ms TTFT p95", higher: false, get: (t: Trial) => t.ttft_p95_ms, fmt: msNum },
  tpot: { unit: "ms TPOT p95", higher: false, get: (t: Trial) => t.tpot_p95_ms, fmt: msNum },
} as const;
type MetricKey = keyof typeof METRIC;

/** A goal-metric value with its unit: "3,512 tok/s per GPU", "8.53 ms TPOT p95". */
export function metricText(metric: string, v: number): string {
  const M = METRIC[(metric in METRIC ? metric : "tps_per_gpu") as MetricKey];
  return `${M.fmt(v)} ${M.unit}`;
}

/** What a trial tried, in a few words (the full reason is in the tooltip). */
export function shortLabel(t: Trial): string {
  if (t.phase === "retest") {
    const m = /trial (\d+)/.exec(t.planner_reason ?? "");
    return m ? `re-test #${m[1]}` : "re-test";
  }
  if (t.search_group === "start") return "start";
  const r = (t.planner_reason ?? "").replace(/\s*\([^)]*\)/g, "").replace(/\s+—.*$/, "").replace(/;\s.*$/, "").trim();
  if (/^recipe agent/i.test(r)) return "agent idea";
  return r || (t.search_group ?? `trial ${t.number}`);
}

/** The trial the speed search started from: the last one when the first did not run and was started again. */
export function searchStart(trials: Trial[]): Trial | undefined {
  return trials.filter((t) => t.phase === "B" && t.search_group === "start").pop();
}

export function retestOf(t: Trial): number | null {
  const m = t.phase === "retest" ? /trial (\d+)/.exec(t.planner_reason ?? "") : null;
  return m ? Number(m[1]) : null;
}

/** The record line follows the search's own decisions (trial.new_best): your limits first, and a win must beat
 *  measurement noise — never a raw maximum, which would call a +0.5% wobble a "new record" the job did not take.
 *  An older server without new_best: the plain rule (a better passing value). */
export function bestSoFarPoints(trials: Trial[], metric: string, limits?: Limits): Point[] {
  const M = METRIC[(metric in METRIC ? metric : "tps_per_gpu") as MetricKey];
  const better = (a: number, b: number) => (M.higher ? a > b : a < b);
  const decided = trials.some((t) => t.phase === "B" && t.new_best !== undefined && t.new_best !== null);
  let record: number | null = null, recordTrial = 0;
  const out: Point[] = [];
  for (const t of trials) {
    if (t.phase !== "B" && t.phase !== "retest") continue;
    const v = M.get(t);
    if (v === null || v === undefined) continue;
    const kind: Kind = t.phase === "retest" ? "retest" : t.status === "fail" ? "failed" : "search";
    const prev = record;
    const set = kind === "search" && (decided ? t.new_best === true : record === null || better(v, record));
    if (set) {
      record = v; recordTrial = t.number;
    }
    out.push({ n: t.number, label: shortLabel(t), full: t.planner_reason ?? "", value: v, kind,
               record: record ?? v, recordSet: set, recordTrial, prevRecord: prev, of: retestOf(t),
               gsm8k: t.accuracy_delta_pp, note: kind === "search" ? searchNote(t.planner_reason) : null,
               outside: kind === "retest" ? null : breaks(t, limits) });
  }
  // no point before the first record has a record to draw: it starts at the first record
  const first = out.find((p) => p.recordSet);
  return first ? out.map((p) => (p.prevRecord === null && !p.recordSet && p.n < first.n ? { ...p, record: first.value } : p)) : out;
}

const NOISE_PCT = 2.5;   // as the backend's: a smaller gain is within measurement noise

/** One plain sentence: did anything beat the start, how many ideas were tried, did the re-tests agree. */
export function summary(points: Point[], metric: string, chosen?: number | null): string {
  const M = METRIC[(metric in METRIC ? metric : "tps_per_gpu") as MetricKey];
  const search = points.filter((p) => p.kind !== "retest");
  if (!search.length) return "";
  const start = search.find((p) => p.recordSet) ?? search[0];           // the first record: a failed trial never starts it
  const best = search.filter((p) => p.recordSet).slice(-1)[0] ?? start;
  const ideaCount = search.filter((p) => p.n > start.n).length;
  const word = M.higher ? "fastest" : "best";
  let s = best.n === start.n
    ? `The start config stayed the ${word}: ${ideaCount} idea${ideaCount === 1 ? "" : "s"} measured, none ${M.higher ? "faster" : "better"} by more than measurement noise.`
    : `Best: trial ${best.n} (${best.label}) at ${M.fmt(best.value)} ${M.unit}, ${signed(pctChange(best.value, start.value), 0)}% vs the start, `
      + `after ${ideaCount} measured idea${ideaCount === 1 ? "" : "s"}; ${search.filter((p) => p.recordSet).length - 1} became the new best.`;
  const pick = chosen !== undefined && chosen !== null ? points.find((p) => p.n === chosen && p.kind !== "retest") : undefined;
  if (pick && pick.n !== best.n) {
    // the final pick averages each top config over all its launches: the search run, the re-test and, in a close
    // call, the extra launches in turn (all are re-test points of that trial)
    const runs = (n: number) => points.filter((p) => p.n === n ? p.kind !== "retest" : p.kind === "retest" && p.of === n)
      .map((p) => p.value);
    const ra = runs(pick.n), rb = runs(best.n);
    const mean = (v: number[]) => v.reduce((x, y) => x + y, 0) / v.length;
    const a = ra.length >= 2 ? mean(ra) : null, r = rb.length >= 2 ? mean(rb) : null;
    // not adopted during the search (a gain within noise), then among the top configs launched again at the end
    const ahead = M.higher ? pick.value > best.value : pick.value < best.value;
    const small = Math.abs(pctChange(pick.value, best.value)) < NOISE_PCT;
    const close = ra.length > 2 || rb.length > 2;          // the close call decided it (its rule is in the checklist)
    const why = a !== null && r !== null
      ? close
        ? `after a close call (${ra.length} and ${rb.length} launches, on average ${M.fmt(a)} vs ${M.fmt(r)} ${M.unit}); the report checklist says how it was decided`
        : (M.higher ? a >= r : a <= r)
          ? `it was ${M.higher ? "faster" : "better"} on average over its two launches (${M.fmt(a)} vs ${M.fmt(r)} ${M.unit})`
          : `averaged over two launches it was within ${Math.abs(pctChange(a, r)).toFixed(1)}% of trial ${best.n} and is the simpler config`
      : r === null && a !== null && ahead && small
        ? `it measured slightly better (${M.fmt(pick.value)} vs ${M.fmt(best.value)} ${M.unit}), within measurement noise, and was launched again at the end to confirm it`
        : "see the report checklist for why";
    s += ` The job picked trial ${pick.n} (${pick.label}) as the final config: ${why}.`;
  }
  const re = points.filter((p) => p.kind === "retest" && p.of !== null);
  const diffs = re.map((p) => {
    const orig = points.find((q) => q.n === p.of);
    return orig ? Math.abs(pctChange(p.value, orig.value)) : null;
  }).filter((x): x is number => x !== null);
  if (diffs.length)
    s += ` Re-tests matched their first run within ${Math.max(...diffs).toFixed(1)}%.`;
  return s;
}

function Dot(props: { cx?: number; cy?: number; payload?: Point; r?: number; surface: string; chosen?: number | null }) {
  const { cx, cy, payload: p, surface, chosen } = props;
  if (cx === undefined || cy === undefined || !p) return <g />;
  if (chosen === p.n && p.kind !== "retest")
    return (
      <g>
        <circle cx={cx} cy={cy} r={10} fill="none" stroke={C.orange} strokeWidth={2} />
        <circle cx={cx} cy={cy} r={5} fill={C.blue} stroke={surface} strokeWidth={2} />
      </g>
    );
  if (p.kind === "retest")
    return <rect x={cx - 5} y={cy - 5} width={10} height={10} fill={C.grey} stroke={surface} strokeWidth={1.5}
                 transform={`rotate(45 ${cx} ${cy})`} />;
  if (p.kind === "failed")
    return <circle cx={cx} cy={cy} r={5} fill={surface} stroke={C.red} strokeWidth={2} />;
  if (p.outside)
    return <circle cx={cx} cy={cy} r={5} fill={surface} stroke={C.blue} strokeWidth={2} />;
  return <circle cx={cx} cy={cy} r={p.recordSet ? 6 : 5} fill={C.blue} stroke={surface} strokeWidth={2} />;
}

/** The x-axis: trial numbers only (what each tried is in the tooltip), so no label is ever cut short. */
function Tick({ x, y, payload, ink, many }: { x?: number; y?: number; payload?: { value: number }; ink: string; many: boolean }) {
  if (x === undefined || y === undefined || payload === undefined) return <g />;
  return <text x={x} y={y + 12} textAnchor="middle" fontSize={FS.tiny} fill={ink}>{many ? "" : "#"}{payload.value}</text>;
}

/** Which side of its dot a value label goes: away from the orange record line, so a number is never printed on
 *  it. A dot under the line: below; over it: above. A dot that sets the record: away from the step into it (the
 *  line climbs to a new tok/s record from below, so the number goes above; a latency record steps down from
 *  above, so below). On the line with no step (a tie): above. */
export function labelSide(p: Point): "above" | "below" {
  if (p.recordSet)
    return p.prevRecord === null || p.prevRecord <= p.value ? "above" : "below";
  return p.value < p.record ? "below" : "above";
}

function ValueLabel({ x, y, index, points, fmt, ink, chosen }: {
  x?: number | string; y?: number | string; index?: number; points: Point[]; fmt: (v: number) => string; ink: string;
  chosen: number | null;
}) {
  const p = index !== undefined ? points[index] : undefined;
  if (x === undefined || y === undefined || !p) return null;
  const below = labelSide(p) === "below";
  // clear of the dot: 5 px, a record 6 px, the chosen config's ring 10 px (+ a 5 px gap; text sits on its baseline)
  const r = chosen === p.n && p.kind !== "retest" ? 10 : p.recordSet ? 6 : 5;
  return (
    <text x={Number(x)} y={Number(y) + (below ? r + 14 : -(r + 5))} textAnchor="middle" fontSize={FS.tiny} fill={ink}>
      {fmt(p.value)}
    </text>
  );
}

export default function BestSoFarChart({ trials, metric = "tps_per_gpu", height = 300, compact = false, chosen = null, limits }: {
  trials: Trial[]; metric?: string; height?: number; compact?: boolean;
  chosen?: number | null;              // the trial the job picked as its final config (ringed)
  limits?: Limits;                     // your TTFT / TPOT limits at the goal user count
}) {
  const ax = useAxis();
  const animate = useFirstAnimation();
  const M = METRIC[(metric in METRIC ? metric : "tps_per_gpu") as MetricKey];
  const points = bestSoFarPoints(trials, metric, limits);
  if (!points.length) return null;
  const labels = !compact && points.length <= 14;
  const vals = points.flatMap((p) => [p.value, p.record]);
  const lo = Math.min(...vals), hi = Math.max(...vals);
  // room for a value label above the highest dot and below the lowest one (about a sixth of the plot each way)
  const pad = labels ? Math.max(hi - lo, Math.abs(hi) * 0.02) * 0.18 : 0;
  // 4 equal round steps around the data (3,000 / 3,500 / 4,000 …), never uneven marks; decimals only when a step needs them
  const { domain, ticks } = niceRange(Math.max(0, lo - pad), hi + pad);
  const legend: LegendItem[] = [
    { label: "Best so far", color: C.orange, shape: "line" },
    { label: "Speed trial", color: C.blue, shape: "dot" },
  ];
  if (chosen !== null && points.some((p) => p.n === chosen)) legend.push({ label: "Chosen config", color: C.orange, shape: "ring" });
  if (points.some((p) => p.kind === "retest")) legend.push({ label: "Re-test of a top config", color: C.grey, shape: "diamond" });
  if (points.some((p) => p.kind === "failed")) legend.push({ label: "Failed its GSM8K check", color: C.red, shape: "dot" });
  if (points.some((p) => p.outside && p.kind === "search")) legend.push({ label: "Over your limits", color: C.blue, shape: "ring" });

  return (
    <Box>
      {!compact && <ChartLegend items={legend} />}
      <ResponsiveContainer width="100%" height={height}>
        <LineChart data={points} margin={{ top: compact ? 8 : 22, right: 16, bottom: compact ? 0 : 4, left: 4 }}>
          <CartesianGrid {...ax.grid} />
          <XAxis dataKey="n" type="category" interval={0} axisLine={false} tickLine={false} height={24}
                 padding={labels ? { left: 24, right: 12 } : undefined}       // the first value clears the axis numbers
                 tick={(p: object) => <Tick {...p} ink={ax.c.ink} many={points.length > 14} />} />
          <YAxis domain={domain} ticks={ticks} interval={0} tick={ax.tick} axisLine={false} tickLine={false} width={56}
                 tickFormatter={tickFormat(ticks)} />
          <Tooltip cursor={{ stroke: ax.c.grid }} content={({ active, payload }) => {
            const p = active && payload?.length ? (payload[0].payload as Point) : null;
            if (!p) return null;
            const lines: string[] = [`${M.fmt(p.value)} ${M.unit}`];
            if (p.kind === "retest" && p.of !== null) {
              const orig = points.find((q) => q.n === p.of);
              if (orig) lines.push(`Second launch of #${p.of}: ${signed(pctChange(p.value, orig.value))}% vs its first run`);
            } else if (p.kind === "failed") {
              lines.push("Failed its GSM8K check, so it cannot be the best");
            } else if (p.recordSet && p.prevRecord === null) {
              lines.push("Starting point: the first best");
            } else if (p.recordSet) {
              lines.push(`New best: ${signed(pctChange(p.value, p.prevRecord!))}% vs the previous best`
                + (p.note && /within your limits/.test(p.note) ? " (the first within your limits)" : ""));
            } else if (p.prevRecord === null) {
              lines.push("Before the first best: not counted");
            } else {
              const d = pctChange(p.value, p.record);
              const gain = M.higher ? d > 0 : d < 0;
              lines.push(`${gain ? "Not taken" : d === 0 ? "Same as the best" : "Worse"}: ${signed(d)}% vs the best (#${p.recordTrial})`);
              if (gain && p.note && /noise/.test(p.note)) lines.push("Within measurement noise, so the best stayed");
            }
            if (p.outside && p.kind !== "retest") lines.push(`Over your limits: ${p.outside}`);
            if (chosen === p.n && p.kind !== "retest") lines.push("The job's chosen config");
            if (p.gsm8k !== null && p.kind !== "retest") lines.push(`GSM8K ${pp(p.gsm8k)} vs base`);
            // the change tried; the search's own note is said in the lines above, not twice
            const title = p.note ? p.full.split("; ").filter((x) => x !== p.note).join("; ") : p.full;
            return <TipBox title={`#${p.n} · ${title || p.label}`} lines={lines} />;
          }} />
          <Line type="stepAfter" dataKey="record" stroke={C.orange} strokeWidth={2} dot={false} activeDot={false}
                isAnimationActive={animate} animationDuration={700} />
          <Line dataKey="value" stroke="none" isAnimationActive={false}
                dot={(p: object) => {
                  const { key, ...rest } = p as { key?: string | number };   // React wants the key passed directly
                  return <Dot key={key} {...rest} surface={ax.c.surface} chosen={chosen} />;
                }}
                activeDot={{ r: 7, fill: C.blue, stroke: ax.c.surface, strokeWidth: 2 }}>
            {labels && (
              <LabelList dataKey="value"
                         content={(lp: object) => <ValueLabel {...(lp as object)} points={points} fmt={M.fmt} ink={ax.c.ink} chosen={chosen} />} />
            )}
          </Line>
        </LineChart>
      </ResponsiveContainer>
      {!compact && <Typography variant="body2" sx={{ mt: 0.5 }}>{summary(points, metric, chosen)}</Typography>}
    </Box>
  );
}

===== FILE: src/ModelEval/components/common/Chips.tsx =====
import { Badge, type Tone } from "../../ui";

const STATUS: Record<string, [Tone, string]> = {
  queued: ["neutral", "Queued"], preparing: ["info", "Preparing"], running: ["info", "Running"],
  done: ["success", "Done"], partial: ["warning", "Partial"], failed: ["error", "Failed"],
  alerted: ["error", "Alerted"], cancelled: ["neutral", "Cancelled"],
  pass: ["success", "Pass"], fail: ["error", "Fail"], pending: ["neutral", "Pending"], skipped: ["neutral", "Skipped"],
};

export function StatusChip({ status }: { status: string }) {
  const [tone, label] = STATUS[status] ?? ["neutral", status];
  return <Badge tone={tone} variant={tone === "neutral" ? "outline" : "soft"} label={label} />;
}

const VERDICT: Record<string, [Tone, string]> = {
  release: ["success", "Release"], conditional: ["warning", "Conditional release"], hold: ["error", "Hold"],
};

export function VerdictChip({ verdict }: { verdict: string | null | undefined }) {
  if (!verdict) return <span className="faint">—</span>;
  const [tone, label] = VERDICT[verdict] ?? ["neutral", verdict];
  return <Badge tone={tone} label={label} />;
}

const SOURCE: Record<string, Tone> = { cookbook: "primary", agent: "accent", profile: "info", reused: "neutral", learned: "success" };

export function SourceChip({ source }: { source: string }) {
  return <Badge variant={source === "agent" ? "soft" : "outline"} tone={SOURCE[source] ?? "neutral"}
    label={source === "agent" ? "from agent" : source} />;
}

===== FILE: src/ModelEval/components/common/CopyButton.tsx =====
import { useState } from "react";
import { Button } from "../../ui/compat";
import { copyText } from "../../utils/format";

export default function CopyButton({ text, label = "Copy", variant = "outlined" }: { text: string; label?: string; variant?: "outlined" | "contained" }) {
  const [copied, setCopied] = useState(false);
  return (
    <Button size="small" variant={variant} sx={{ whiteSpace: "nowrap", flexShrink: 0 }} onClick={() => {
      void copyText(text).then((ok) => { if (ok) { setCopied(true); setTimeout(() => setCopied(false), 1500); } });
    }}>{copied ? "Copied" : label}</Button>
  );
}

===== FILE: src/ModelEval/components/common/DiffView.tsx =====
// A unified diff shown in the app (the office network cannot open Hugging Face): added lines green, removed red.
export default function DiffView({ diff, maxHeight = 360 }: { diff: string; maxHeight?: number }) {
  const lines = diff.split("\n");
  return (
    <pre className="diffview" style={{ maxHeight }}>
      {lines.map((l, i) => {
        const add = l.startsWith("+") && !l.startsWith("+++");
        const del = l.startsWith("-") && !l.startsWith("---");
        const head = l.startsWith("@@") || l.startsWith("+++") || l.startsWith("---") || l.startsWith("… ");
        return <span key={i} className={head ? "dv-head" : add ? "dv-add" : del ? "dv-del" : undefined}>{l || " "}</span>;
      })}
    </pre>
  );
}

===== FILE: src/ModelEval/components/common/Fold.tsx =====
// Long text in a table cell: the first lines, and "Show all" only when something is really hidden, so one long
// error or fix does not push every other row off the screen.
import { useLayoutEffect, useRef, useState, type ReactNode } from "react";
import { Box, Link } from "../../ui/compat";
import { FS } from "../../theme/theme";

export function Fold({ lines = 4, children }: { lines?: number; children: ReactNode }) {
  const ref = useRef<HTMLDivElement>(null);
  const [open, setOpen] = useState(false);
  const [long, setLong] = useState(false);
  useLayoutEffect(() => {
    const el = ref.current;
    if (!el || open) return;
    const check = () => setLong(el.scrollHeight > el.clientHeight + 1);
    check();
    const ro = new ResizeObserver(check);            // a narrower column wraps into more lines
    ro.observe(el);
    return () => ro.disconnect();
  }, [open, children]);
  return (
    <Box>
      <Box ref={ref} sx={{ overflowWrap: "anywhere", ...(open ? {} : { display: "-webkit-box", WebkitBoxOrient: "vertical", WebkitLineClamp: lines, overflow: "hidden" }) }}>
        {children}
      </Box>
      {(long || open) && <Link component="button" type="button" onClick={() => setOpen(!open)} aria-expanded={open}
        sx={{ fontSize: FS.small, mt: 0.25 }}>{open ? "Show less" : "Show all"}</Link>}
    </Box>
  );
}

===== FILE: src/ModelEval/components/common/GpuTiles.tsx =====
// The GPUs of a server, in words: what holds each one. "ours" comes live from the database; the rest from the
// server's last automatic check (processes traced to their container and start command).
import { useState } from "react";
import { Link, cx } from "../../ui";
import type { GpuReading, RunningTrial, Server } from "../../api/types";
import { phaseLabel } from "../../utils/format";

export type GpuState = "ours" | "other" | "idle" | "free";
const IDLE_AFTER_MIN = 5;          // a GPU holding a model with no work for this long counts as idle
const HOLD_GB = 1;                 // less memory than this in use (GiB): free

export interface GpuView {
  g: GpuReading;
  state: GpuState;
  forJobs: boolean;
  title: string;                   // model (or what we know)
  sub: string;                     // job · trial, container · port, idle for …
  trial?: RunningTrial;
  totalGb: number | null;
}

const minutesSince = (iso: string | null | undefined, now: number) =>
  iso ? Math.max(0, (now - Date.parse(iso)) / 60000) : 0;
export const ago = (min: number) => {
  if (min < 1) return "just now";
  const m = Math.round(min);                 // rounded once: never "60 min" or "1 h 60 min"
  return m < 60 ? `${m} min` : `${Math.floor(m / 60)} h${m % 60 && m < 600 ? ` ${m % 60} min` : ""}`;
};

/** One GPU in words and a state. Pure, so the rules can be tested apart from the drawing. */
export function viewOf(g: GpuReading, trials: RunningTrial[], allowed: Set<number> | null, fallbackTotal: number | null | undefined,
                       now: number): GpuView {
  const forJobs = allowed?.has(g.index) ?? true;
  const totalGb = g.memory_total_gb ?? fallbackTotal ?? null;
  const base = { g, forJobs, totalGb };
  const trial = trials.find((t) => t.gpus.includes(g.index));
  if (trial) {
    return { ...base, state: "ours", trial, title: trial.model_name, sub: `our job #${trial.job_id}` };
  }
  const procs = g.procs ?? [];
  const named = procs.find((p) => p.model) ?? procs.find((p) => p.container) ?? procs[0];
  if (procs.some((p) => p.ours)) {      // our container, but its trial is not running (a leftover being cleaned up)
    return { ...base, state: "ours", title: named?.model ?? "Our test server", sub: "our test, finishing" };
  }
  if (procs.length === 0 && (g.memory_used_gb ?? 0) < HOLD_GB) {
    return { ...base, state: "free", title: "Free", sub: "" };
  }
  const idleMin = minutesSince(g.idle_since, now);
  const title = named?.model ?? named?.container ?? "Unnamed program";
  const where = named?.container ? `${named.container}${named.port ? ` :${named.port}` : ""}` : named?.port ? `port ${named.port}` : "";
  if (g.idle_since && idleMin >= IDLE_AFTER_MIN) {
    return { ...base, state: "idle", title, sub: `idle ${ago(idleMin)}` };
  }
  return { ...base, state: "other", title, sub: where };
}

/** "0-3,6" → {0,1,2,3,6}; null when every GPU may be used (or the text cannot be read). */
export function allowedSet(text: string | undefined): Set<number> | null {
  const out = new Set<number>();
  for (const part of (text ?? "").replace(/\s/g, "").split(",")) {
    const m = /^(\d+)(?:-(\d+))?$/.exec(part);
    if (!m) { if (part) return null; continue; }
    for (let i = Number(m[1]); i <= Number(m[2] ?? m[1]); i++) out.add(i);
  }
  return out.size ? out : null;
}

/** One line of the list: a model (or program) and the GPUs it holds. */
export interface GpuGroup { key: string; state: GpuState; title: string; sub: string; trial?: RunningTrial; views: GpuView[] }

/** GPUs running the same thing become one line, in GPU order. Free GPUs are left out (they go in the footer). */
export function groupViews(views: GpuView[]): GpuGroup[] {
  const groups: GpuGroup[] = [];
  for (const v of views) {
    if (v.state === "free") continue;
    const key = v.trial ? `trial:${v.trial.trial_id}` : `${v.state}:${v.title}:${v.sub}`;
    const hit = groups.find((x) => x.key === key);
    if (hit) hit.views.push(v);
    else groups.push({ key, state: v.state, title: v.title, sub: v.sub, trial: v.trial, views: [v] });
  }
  return groups;
}

/** GPU numbers, with runs shortened: [0,1,2,3,6] → "0–3, 6". */
export function list(ns: number[]): string {
  const s = [...new Set(ns)].sort((a, b) => a - b);
  const out: string[] = [];
  for (let i = 0; i < s.length; i++) {
    let j = i;
    while (j + 1 < s.length && s[j + 1] === s[j] + 1) j++;
    out.push(j - i >= 2 ? `${s[i]}–${s[j]}` : j > i ? `${s[i]}, ${s[j]}` : `${s[i]}`);
    i = j;
  }
  return out.join(", ");
}

// Words in nvidia-smi names that say how the card is built, not what it is ("NVIDIA H100 80GB HBM3" → "H100").
const FORM = /^(nvidia|tesla|sxm\d*|pcie|nvl|hbm\d*e?|ac|oam|\d+\s?gb)$/i;

/** A GPU's short type from its nvidia-smi name, by rule (no list of known GPUs): "NVIDIA B300 SXM6 AC" → "B300". */
export function shortGpuName(name: string | null | undefined): string {
  const words = (name ?? "").replace(/-(\d+GB)\b/i, " $1").split(/\s+/).filter((w) => w && !FORM.test(w));
  return words.join(" ") || (name ?? "").trim() || "GPU";
}

/** "8 × B300 · 269 GiB each" (nvidia-smi's MiB / 1024), or "6 × H100 + 2 × A100" for a mixed server; read from the last check, so new or
 *  swapped GPUs show up by themselves. */
export function gpuTypes(gpus: GpuReading[], fallbackGb: number | null = null): string {
  const named = gpus.map((g) => ({ n: shortGpuName(g.name), gb: g.memory_total_gb ?? fallbackGb }));
  if (!named.length) return "";
  const counts = new Map<string, number>();
  for (const g of named) counts.set(g.n, (counts.get(g.n) ?? 0) + 1);
  const kinds = [...counts].map(([n, c]) => `${c} × ${n}`).join(" + ");
  const gbs = new Set(named.map((g) => (g.gb ? Math.round(g.gb) : null)));
  const gb = gbs.size === 1 ? [...gbs][0] : null;
  return gb && counts.size === 1 ? `${kinds} · ${gb} GiB each` : kinds;
}

/** The four GPU colours in words, shown once above the server list. */
export function GpuLegend() {
  const items: [GpuState, string][] = [["ours", "our test"], ["other", "other program"], ["idle", "idle, holding memory"], ["free", "free"]];
  return (
    <span className="gpu-legend">
      {items.map(([k, label]) => (
        <span key={k} className="gpu-legend-i"><span className={cx("gpu-sq", k !== "free" && k)} />{label}</span>
      ))}
    </span>
  );
}

/** The GPUs one trial ran on, among those its job may use: squares, then "4 · GPU 0–3" under a "GPUs" heading (stacked) or
 *  "4 of 8 GPUs · GPU 0–3" on its own. A dash when it never started a server. */
export function TrialGpus({ gpus, all, stacked = false }: { gpus?: number[]; all?: number[]; stacked?: boolean }) {
  if (!gpus?.length) return <span className="muted" title="No server was started">—</span>;
  const every = [...new Set([...(all ?? []), ...gpus])].sort((a, b) => a - b);
  const of = `${gpus.length} of ${every.length} GPU${every.length === 1 ? "" : "s"}`;
  return (
    <span className={cx("trial-gpus", stacked && "is-stacked")} title={`Ran on ${gpus.length} of the ${every.length} GPU${every.length === 1 ? "" : "s"} jobs may use`}>
      <span className="gpu-squares" aria-hidden>{every.map((i) => <span key={i} className={cx("gpu-sq sm", gpus.includes(i) && "ours")} />)}</span>
      <span className="text-xs muted nowrap">{stacked ? gpus.length : of} · GPU {list(gpus)}</span>
    </span>
  );
}

export default function GpuTiles({ server, now = Date.now() }: { server: Server; now?: number }) {
  const c = server.last_check!;
  const [sel, setSel] = useState<string | null>(null);
  const allowed = allowedSet(server.allowed_gpus);
  const views = (c.gpus ?? []).map((g) => viewOf(g, server.running_trials ?? [], allowed, c.gpu_memory_gb, now));
  const groups = groupViews(views);
  const all = views.map((v) => v.g.index);
  const free = views.filter((v) => v.state === "free" && v.forJobs).map((v) => v.g.index);
  const locked = views.filter((v) => !v.forJobs).map((v) => v.g.index);
  const footer = [
    free.length && (free.length === views.length ? `All ${views.length} GPUs free` : `GPU ${list(free)} free`),
    locked.length && `GPU ${list(locked)} not for jobs`,
  ].filter(Boolean).join(" · ");

  return (
    <div className="gpu-list">
      {groups.map((gr) => {
        const mine = new Set(gr.views.map((v) => v.g.index));
        const open = sel === gr.key;
        return (
          <div key={gr.key} className="gpu-row">
            <button type="button" className="gpu-row-btn" onClick={() => setSel(open ? null : gr.key)}
              aria-expanded={open} aria-label={`${gr.title} on GPU ${list([...mine])}`}>
              <span className="gpu-squares" aria-hidden>
                {all.map((i) => <span key={i} className={cx("gpu-sq", mine.has(i) && gr.state)} />)}
              </span>
              <span className="grow minw0" style={{ overflowWrap: "anywhere" }}>
                <span className="text-sm fw-700" style={{ display: "block", lineHeight: 1.35 }}>{gr.title}</span>
                {gr.sub && <span className={cx("text-xs gpu-sub", gr.state)} style={{ display: "block" }}>{gr.sub}</span>}
              </span>
              <span className="text-xs muted nowrap">GPU {list([...mine])}</span>
            </button>
            {open && <GroupDetail gr={gr} />}
          </div>
        );
      })}
      {footer && <div className={cx("text-xs muted gpu-foot", groups.length > 0 && "has-rule")}>{footer}</div>}
    </div>
  );
}

function GroupDetail({ gr }: { gr: GpuGroup }) {
  const seen = new Set<string>();
  const procs = gr.views.flatMap((v) => v.g.procs ?? []).filter((p) => {
    const k = `${p.pid}:${p.container}`;
    if (seen.has(k)) return false;
    seen.add(k);
    return true;
  });
  return (
    <div className="gpu-detail">
      {gr.trial && (
        <p className="text-sm muted">
          Job #{gr.trial.job_id}, trial {gr.trial.trial_number} ({phaseLabel(gr.trial.phase)}) ·{" "}
          <Link to={`/trials/${gr.trial.trial_id}`}>Open trial</Link>
        </p>
      )}
      {!gr.trial && procs.map((p, i) => (
        <p key={i} className="text-sm muted">
          {p.container ? `Container ${p.container}` : "Process outside Docker"}{p.port ? ` · port ${p.port}` : ""}
          {p.pid ? ` · process ${p.pid}` : ""}{p.image ? ` · ${p.image}` : ""}
        </p>
      ))}
      {!gr.trial && procs.length === 0 && (
        <p className="text-sm muted">Memory is in use by a process we cannot see (another user's, or outside Docker without access).</p>
      )}
      {gr.views.map((v) => (
        <div key={v.g.index} className="text-xs faint num">
          GPU {v.g.index} · {shortGpuName(v.g.name)} · {v.g.util_pct != null ? `${v.g.util_pct}% busy` : "busy % not read"} ·{" "}
          {v.totalGb ? `${Math.round(v.g.memory_used_gb ?? 0)} of ${Math.round(v.totalGb)} GiB` : `${Math.round(v.g.memory_used_gb ?? 0)} GiB used`}
          {v.g.temp_c != null ? ` · ${v.g.temp_c} °C` : ""}{v.forJobs ? "" : " · not for jobs"}
        </div>
      ))}
    </div>
  );
}

===== FILE: src/ModelEval/components/common/JobStepper.tsx =====
import { Tooltip, cx, useMediaQuery } from "../../ui";
import { CheckIcon, InfoIcon } from "../../ui/icons";
import type { Job, Trial } from "../../api/jobs";

export const STEPS = ["Checks", "Baseline", "Phase A · accuracy", "Phase B · performance", "Confirm top 2",
  "Stability", "Report"];

/** Single-trial jobs: your Docker command, run once — no baseline, search, re-tests or stability test. */
export const SINGLE_STEPS = ["Checks", "Single trial", "Report"];
const isSingle = (job: { kind?: Job["kind"] }) => job.kind === "single_trial";
export const stepsOf = (job: { kind?: Job["kind"] }) => (isSingle(job) ? SINGLE_STEPS : STEPS);

/** What each step does, shown on hover / focus of the small info icon next to the step. */
export function stepInfo(i: number, stabilityMinutes = 30): string {
  return [
    "Checks the model path, its files and the container image on the GPU server before anything runs. The recipe agent "
      + "meanwhile looks up known serving recipes (GitHub, LMSYS). The job waits here until the server is free.",
    "Runs the model once with the safest config. Its GSM8K accuracy and speed are the reference every later trial is compared with.",
    "Accuracy loop: tries settings that can change the model's answers and keeps only those whose GSM8K score stays close to the baseline.",
    "Performance search: tries known recipes and GPU layouts first, then a guided search changes one or two settings at a "
      + "time around the best setups until its time is up.",
    "Re-tests the two fastest configs from scratch, with the full GSM8K set, so a single lucky run cannot win.",
    `Runs the winner under steady load for ${stabilityMinutes} minutes to make sure it does not crash or slow down over time.`,
    "Writes the validation report and the proposed deployment command for the best config.",
  ][i] ?? "";
}

const VERIFY_INFO = (job: string) =>
  `Re-checks the best config of ${job ? `job #${job}` : "an earlier job"} (same model and setup) instead of searching again. `
  + "If it still passes, Phase A, Phase B and Top 2 are skipped.";

/** Small info icon with a hover / focus tooltip; also used by the "What happens next" list on Submit job. */
export function StepInfo({ text, label, size = 13 }: { text: string; label: string; size?: number }) {
  if (!text) return null;
  return (
    <Tooltip title={text} className="info-tip-anchor">
      <span className="info-tip" tabIndex={0} role="img" aria-label={`About ${label}: ${text}`}>
        <InfoIcon size={size} />
      </span>
    </Tooltip>
  );
}

const TRIAL_STEP: Record<string, number> = { baseline: 1, A: 2, verify: 1, B: 3, retest: 4, stability: 5, fallback: 5 };

/** "Verify only": the job re-checked an earlier job's best config instead of searching (same model and setup).
 *  Returns that job's number ("" when the reason does not name it), or null for a normal job. A single-trial job
 *  also runs its one trial in the "verify" phase, but it verified nothing: always null. */
export function verifiedJobOf(trials: Pick<Trial, "phase" | "planner_reason">[] | undefined,
                              kind?: Job["kind"]): string | null {
  if (kind === "single_trial") return null;
  const ts = trials ?? [];
  const v = ts.find((t) => t.phase === "verify");
  if (!v || ts.some((t) => ["baseline", "A", "B"].includes(t.phase))) return null;   // failed verify → full search
  return /job #(\d+)/.exec(v.planner_reason ?? "")?.[1] ?? "";
}

/** The step a job is on — for a stopped job, the step it stopped at: from its trials when they are known
 *  (most precise), else from the phase line ("Stopped at the checks"), else none. */
export function activeStep(job: Pick<Job, "status" | "phase"> & { kind?: Job["kind"] },
                           trials?: Pick<Trial, "phase">[]): number {
  if (["done", "partial"].includes(job.status)) return stepsOf(job).length;
  const p = (job.phase ?? "").toLowerCase();
  const ended = ["failed", "alerted", "cancelled"].includes(job.status);
  if (isSingle(job)) {
    if (ended) return trials?.length ? 1 : trials || p.includes("check") ? 0 : -1;
    if (job.status === "queued" || p.includes("check") || p.includes("waiting")) return 0;
    return p.includes("report") ? 2 : 1;
  }
  if (ended && trials) {
    const last = [...trials].reverse().find((t) => t.phase in TRIAL_STEP);
    if (last) return TRIAL_STEP[last.phase];
    if (job.status === "alerted") return 1;                   // alerted = the baseline failed GSM8K
    if (!p.startsWith("stopped at") || p.includes("check")) return 0;   // no trial ran: it stopped in the checks
  }
  if (ended && (p === "stopped" || p === "cancelled")) return -1;    // where is not known: no step is marked
  if (job.status === "queued" || p.includes("check") || p.includes("waiting")) return 0;
  if (p.includes("baseline")) return 1;
  if (p.includes("re-test")) return 4;
  if (p.includes("phase a") || p.includes("accuracy")) return 2;
  if (p.includes("phase b")) return 3;
  if (p.includes("confirm") || p.includes("re-test")) return 4;
  if (p.includes("stability")) return 5;
  if (p.includes("report")) return 6;
  return 2;
}

// Short labels for narrow places (dashboard card): same steps, fits without a scrollbar.
const SHORT = ["Checks", "Baseline", "Phase A", "Phase B", "Top 2", "Stability", "Report"];

const SINGLE_INFO = [
  "Checks the model path, its files and the container image on the GPU server before anything runs.",
  "Runs your Docker command once, exactly as given: GSM8K accuracy, then speed at each user count.",
  "Writes the report for this one configuration.",
];

export default function JobStepper({ job, compact = false, trials }: {
  job: Pick<Job, "status" | "phase"> & Partial<Pick<Job, "stability_minutes" | "kind">>; compact?: boolean;
  trials?: Pick<Trial, "phase" | "planner_reason">[];
}) {
  const single = isSingle(job);
  const steps = stepsOf(job);
  const verified = verifiedJobOf(trials, job.kind);
  const done = ["done", "partial"].includes(job.status);
  const running = !["failed", "alerted", "cancelled"].includes(job.status);
  // verify only: the verify trial is the baseline step; while it runs the phase line still says "Phase A"
  const active = verified !== null && running && !done && activeStep(job, trials) === 2 ? 1 : activeStep(job, trials);
  const failed = ["failed", "alerted"].includes(job.status);
  compact = useMediaQuery("(max-width: 599px)") || compact;   // phones always get the short labels
  const label = (s: string, i: number) =>
    // no line break inside "top 2" or "30 min" (a lone "2" or "min" on the next line)
    (single ? s : compact ? SHORT[i] : s === "Stability" ? `Stability ${job.stability_minutes ?? 30} min` : s)
      .replace(/(\S) (\d)/g, "$1\u00a0$2").replace(/(\d) (min)/g, "$1\u00a0$2");
  return (
    <div className={cx("stepper", compact && "compact")} role="list">
      {steps.map((s, i) => {
        const isDone = active > i || active >= steps.length;
        const isError = failed && i === active;
        const isActive = !isError && i === active;
        return (
          <div key={s} role="listitem" aria-current={isActive ? "step" : undefined}
            className={cx("step", isDone && "is-done", isActive && "is-active", isError && "is-error")}>
            <span className="step-dot">{isDone ? <CheckIcon size={compact ? 13 : 15} /> : isError ? "!" : i + 1}</span>
            <span className="step-label">
              {verified !== null && i === 1 ? (compact ? "Verify" : `Verify ${verified ? `job #${verified}` : "earlier"} config`) : label(s, i)}
              {!compact && <StepInfo label={s}
                text={single ? SINGLE_INFO[i] : verified !== null && i === 1 ? VERIFY_INFO(verified) : stepInfo(i, job.stability_minutes ?? 30)} />}
            </span>
            {verified !== null && done && i >= 2 && i <= 4 && !compact && <span className="step-opt">skipped</span>}
          </div>
        );
      })}
    </div>
  );
}

===== FILE: src/ModelEval/components/common/PageErrorBoundary.tsx =====
// A page that throws while drawing shows this box instead of blanking the whole app; the menu stays usable.
// AppShell keys it by the page address, so opening another page starts clean.
import { Component, type ErrorInfo, type ReactNode } from "react";
import { Alert, Button } from "../../ui";

interface Props { children: ReactNode; fallback?: ReactNode }      // fallback: shown instead of the box
interface State { error: Error | null }

export default class PageErrorBoundary extends Component<Props, State> {
  state: State = { error: null };

  static getDerivedStateFromError(error: Error): State {
    return { error };
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    console.error("page failed to draw", error, info.componentStack);
  }

  render() {
    const { error } = this.state;
    if (!error) return this.props.children;
    if (this.props.fallback !== undefined) return this.props.fallback;
    return (
      <Alert tone="error" title="This page could not be shown.">
        <div className="text-sm">Something in its data was not what the page expected. Other pages still work. Reload to try again.</div>
        <pre className="pre text-xs mt-8 mb-8" style={{ whiteSpace: "pre-wrap", overflowWrap: "anywhere", opacity: 0.8 }}>{error.message}</pre>
        <Button size="sm" variant="outline" onClick={() => window.location.reload()}>Reload</Button>
      </Alert>
    );
  }
}

===== FILE: src/ModelEval/components/common/Scale.tsx =====
// The app's signature: a ruler under a key figure that shows where it stands, against its limit or where it began.
// From 0 the value is a filled bar; a scale that starts elsewhere (GSM8K, a few points around its pass line) shows a
// pointer instead, because a bar's length would then say something false.
import { Box, Typography, useTheme } from "../../ui/compat";
import { useChartColors } from "./chartKit";

export default function Scale({ value, min = 0, max, color, mark, label }: {
  value: number; min?: number; max: number; color: string;
  mark?: { at: number; text?: string };   // the tall line: a limit, a target or the start, named under it
  label: string;                          // the whole reading in words, for hover and screen readers
}) {
  const c = useChartColors();
  const ink = useTheme().palette.text.primary;
  const pos = (v: number) => Math.max(0, Math.min(100, ((v - min) / (max - min || 1)) * 100));
  const at = pos(value);
  return (
    <Box role="img" aria-label={label} title={label} sx={{ width: "100%" }}>
      <Box sx={{ position: "relative", height: 16 }}>
        {/* 20 even divisions, every fifth one taller, standing on the ruler's edge */}
        <Box sx={{ position: "absolute", left: 0, right: 0, bottom: 0, height: 16, color: c.missed }}>
          <svg width="100%" height="16" aria-hidden="true" style={{ display: "block", overflow: "visible" }}>
            {Array.from({ length: 21 }, (_, i) => (
              <line key={i} x1={`${i * 5}%`} x2={`${i * 5}%`} y1={i % 5 ? 12 : 9} y2={16} stroke="currentColor" strokeWidth={1} />))}
          </svg>
        </Box>
        {min === 0
          ? <Box sx={{ position: "absolute", left: 0, top: 2, height: 5, width: `${at}%`, bgcolor: color, borderRadius: "1px" }} />
          : <Box sx={{ position: "absolute", left: `${at}%`, top: 0, ml: "-5px", width: 0, height: 0, borderLeft: "5px solid transparent", borderRight: "5px solid transparent", borderTop: "8px solid", borderTopColor: color }} />}
        {mark && <Box sx={{ position: "absolute", left: `${pos(mark.at)}%`, top: 0, height: 16, width: 2, ml: "-1px", bgcolor: ink }} />}
      </Box>
      {mark?.text && (
        <Box sx={{ position: "relative", height: 18 }}>
          <Typography variant="caption" color="text.secondary" component="div" sx={{ position: "absolute", whiteSpace: "nowrap", lineHeight: "18px",
            left: `${pos(mark.at)}%`, transform: `translateX(-${pos(mark.at)}%)` }}>{mark.text}</Typography>
        </Box>
      )}
    </Box>
  );
}

===== FILE: src/ModelEval/components/common/ServerLog.tsx =====
// Live progress of a trial's server: one plain sentence ("Preparing CUDA graphs (12 of 52)") and the last lines
// of its log. Before this the page said only "running": a 20-minute start looked the same as a hang.
import { useEffect, useRef, useState } from "react";
import { Badge, Button, Card, CardBody, CardHeader, cx } from "../../ui";
import { CheckIcon, CopyIcon } from "../../ui/icons";
import type { Trial } from "../../api/jobs";
import { copyText, secs } from "../../utils/format";

const STALE_S = 60;   // the worker reads the log every 10 s; much older means no news

function ago(iso: string | null | undefined, now: number): number | null {
  return iso ? Math.max(0, Math.round((now - new Date(iso).getTime()) / 1000)) : null;
}

function agoText(s: number): string {
  return s < 90 ? `${s} s` : secs(s);
}

function useNow(everyMs = 5000): number {
  const [now, setNow] = useState(Date.now());
  useEffect(() => {
    const id = setInterval(() => setNow(Date.now()), everyMs);
    return () => clearInterval(id);
  }, [everyMs]);
  return now;
}

// The steps a trial goes through, in order. "ready" sits between CUDA graphs and GSM8K.
const STEPS: [string, string[]][] = [
  ["Start", ["starting"]], ["Weights", ["weights"]], ["CUDA graphs", ["graphs"]],
  ["GSM8K", ["ready", "gsm8k"]], ["Speed test", ["bench"]],
];

// AI Perf measures speed only
const PERF_STEPS: typeof STEPS = [...STEPS.slice(0, 3), ["Speed test", ["ready", "bench"]]];

/** Start · Weights · CUDA graphs · GSM8K · Speed test, with the current step marked. Not shown on an error, nor for a
 *  model that was already running (AI Perf on an endpoint has no such steps). */
function StageStrip({ trial }: { trial: Trial }) {
  const steps = trial.phase === "perf" ? PERF_STEPS : STEPS;
  const at = trial.config.endpoint ? -1 : steps.findIndex(([, keys]) => keys.includes(trial.live_stage ?? ""));
  if (at < 0) return null;
  return (
    <div className="live-steps">
      {steps.map(([label], i) => (
        <span key={label} className={cx("live-step", i === at && "is-now", i < at && "is-done")}>{label}</span>
      ))}
    </div>
  );
}

/** 23 for "… (12 of 52)" or "… (23%, shard 12 of 52)"; undefined when the sentence has no count. */
function percentOf(text: string): number | undefined {
  const m = /(\d+) of (\d+)\)/.exec(text);
  if (m && Number(m[2]) > 0) return Math.min(100, (100 * Number(m[1])) / Number(m[2]));
  const p = /\((\d+)%\)/.exec(text);
  return p ? Math.min(100, Number(p[1])) : undefined;
}

/** "Trial 3: Preparing CUDA graphs (12 of 52) · updated 8 s ago" for a running trial. */
export function LiveLine({ trial, showTrial = false, className }: { trial: Trial; showTrial?: boolean; className?: string }) {
  const now = useNow();
  if (trial.status !== "running" || !trial.live_text) return null;
  const s = ago(trial.live_at, now);
  const stale = s !== null && s > STALE_S;
  const error = trial.live_stage === "error";
  const pct = ["starting", "weights", "graphs"].includes(trial.live_stage ?? "") ? percentOf(trial.live_text) : undefined;
  return (
    <div className={cx("live-line", className)}>
      <div className="row wrap" style={{ gap: 8, rowGap: 4, alignItems: "center" }}>
        <Badge tone={error ? "error" : "success"} size="sm" variant="solid">LIVE</Badge>
        <span className="text-sm fw-600">{showTrial ? `Trial ${trial.number}: ` : ""}{trial.live_text}</span>
        {s !== null && (
          <span className={cx("text-xs", stale ? "c-warning" : "muted")}>
            {stale ? `no news for ${agoText(s)}` : `updated ${agoText(s)} ago`}
          </span>
        )}
      </div>
      {!error && <StageStrip trial={trial} />}
      {!error && (pct === undefined ? <div className="live-bar" aria-hidden><span /></div>
        : <div className="lin mt-8" role="progressbar" aria-label="Progress of this step" aria-valuenow={Math.round(pct)}><span style={{ width: `${pct}%` }} /></div>)}
    </div>
  );
}

const ERROR = /Traceback|Error\b|Error:|OutOfMemory|out of memory|FAILED|\bfatal\b/i;
const WARN = /\bWARNING\b|\bWarning\b/;

/** The last server log lines: errors red, warnings amber; follows the end unless you scroll up. */
export function ServerLog({ text, logPath, live, className }: {
  text: string | null | undefined; logPath: string | null; live: boolean; className?: string;
}) {
  const box = useRef<HTMLPreElement>(null);
  const [follow, setFollow] = useState(true);
  const [copied, setCopied] = useState(false);
  useEffect(() => {
    if (follow && box.current) box.current.scrollTop = box.current.scrollHeight;
  }, [text, follow]);
  if (!text) return null;
  const lines = text.split("\n");
  return (
    <Card className={className}><CardBody>
      <CardHeader title={<span className="row" style={{ gap: 8, alignItems: "center" }}>Server log{live && <Badge tone="success" size="sm" variant="solid">LIVE</Badge>}</span>}
        right={<div className="row" style={{ gap: 6 }}>
          {!follow && <Button size="sm" onClick={() => setFollow(true)}>↓ Jump to latest</Button>}
          <Button size="sm" variant="outline" startIcon={copied ? <CheckIcon size={14} /> : <CopyIcon size={14} />} onClick={() => {
            void copyText(text).then((ok) => { if (ok) { setCopied(true); setTimeout(() => setCopied(false), 1500); } });
          }}>{copied ? "Copied" : "Copy"}</Button>
        </div>} />
      <pre ref={box} className="codebox dark server-log"
        onScroll={(e) => {
          const el = e.currentTarget;
          setFollow(el.scrollHeight - el.scrollTop - el.clientHeight < 24);
        }}>
        {lines.map((ln, i) => (
          <span key={i} className={ERROR.test(ln) ? "log-err" : WARN.test(ln) ? "log-warn" : undefined}>{ln}</span>
        ))}
      </pre>
      <p className="text-xs muted mt-8">
        Last {lines.length} lines{live ? ", refreshed while the trial runs" : ""}
        {logPath ? <>. Full log on the GPU server: <span className="mono">{logPath}</span></> : ""}
      </p>
    </CardBody></Card>
  );
}

===== FILE: src/ModelEval/components/common/StaleJobWarning.tsx =====
import { Alert } from "../../ui";
import type { Job } from "../../api/jobs";
import { duration } from "../../utils/format";

/** True when a running job's worker has not sent a heartbeat for longer than the worker's own recovery limit. */
export function isStale(job: Pick<Job, "status" | "heartbeat_at" | "stale_after_seconds">): boolean {
  if (!["running", "preparing"].includes(job.status) || !job.heartbeat_at) return false;
  return Date.now() - new Date(job.heartbeat_at).getTime() > job.stale_after_seconds * 1000;
}

/** "No sign of life" warning for a job that still says running but whose worker stopped responding. */
export default function StaleJobWarning({ job }: { job: Pick<Job, "status" | "heartbeat_at" | "stale_after_seconds"> }) {
  if (!isStale(job)) return null;
  return (
    <Alert tone="warning" className="my-8">
      No sign of life from the worker for {duration(job.heartbeat_at)} — this job may be stuck. A running worker
      re-queues or stops it by itself; if this stays, check the worker on the services machine (deploy/status.sh).
    </Alert>
  );
}

===== FILE: src/ModelEval/components/common/UsersChart.tsx =====
// One measured number by user count, one colour per trial or job: lines, or bars when there is a single user count.
import {
  Bar, BarChart, CartesianGrid, Cell, LabelList, Line, LineChart, ResponsiveContainer, Tooltip, XAxis, YAxis,
} from "recharts";
import { CATEGORICAL, TipBox, useAxis, usersAxis, yScale } from "./chartKit";
import { ms, num, usersText } from "../../utils/format";
import { FS } from "../../theme/theme";

export type CurveKey = "tps_per_gpu" | "ttft_p95_ms" | "tpot_p95_ms";
export interface CurvePoint { concurrency: number; tps_per_gpu: number | null; ttft_p95_ms: number | null; tpot_p95_ms: number | null }
/** name: short, unique ("#13"); what: said after it in the tooltip */
export interface CurveSeries { name: string; what: string; points: CurvePoint[] }

export const userCounts = (series: CurveSeries[]) =>
  [...new Set(series.flatMap((s) => s.points.map((p) => p.concurrency)))].sort((a, b) => a - b);

const color = (i: number) => CATEGORICAL[i % CATEGORICAL.length];

export default function UsersChart({ series, metric, height = 240 }: { series: CurveSeries[]; metric: CurveKey; height?: number }) {
  const ax = useAxis();
  const counts = userCounts(series);
  const text = (v: number) => (metric === "tps_per_gpu" ? num(v) : ms(v));
  const max = Math.max(0, ...series.flatMap((s) => s.points.map((p) => p[metric] ?? 0)));
  const y = <YAxis tick={ax.tick} axisLine={false} tickLine={false} width={56} {...yScale(max)} />;
  if (counts.length === 1)      // a line chart would be a stack of dots
    return (
      <ResponsiveContainer width="100%" height={height}>
        <BarChart data={series.map((s) => ({ n: s.name, v: s.points[0]?.[metric] ?? null }))} margin={{ top: 22, right: 16, bottom: 0, left: 0 }}>
          <CartesianGrid {...ax.grid} vertical={false} />
          <XAxis dataKey="n" tick={ax.tick} axisLine={false} tickLine={false} interval={0} />
          {y}
          <Bar dataKey="v" isAnimationActive={false} maxBarSize={56} radius={[3, 3, 0, 0]}>
            {series.map((s, i) => <Cell key={s.name} fill={color(i)} />)}
            <LabelList dataKey="v" position="top" fontSize={FS.tiny} fill={ax.c.ink} formatter={(v: number) => (v == null ? "" : text(v))} />
          </Bar>
        </BarChart>
      </ResponsiveContainer>
    );
  const rows = counts.map((c) => ({
    users: c, ...Object.fromEntries(series.map((s) => [s.name, s.points.find((p) => p.concurrency === c)?.[metric] ?? null])),
  }));
  return (
    <ResponsiveContainer width="100%" height={height}>
      <LineChart data={rows} margin={{ top: 8, right: 16, bottom: 0, left: 0 }}>
        <CartesianGrid {...ax.grid} />
        <XAxis {...usersAxis(ax.tick)} />
        {y}
        <Tooltip cursor={{ stroke: ax.c.grid }} content={({ active, payload, label }) => (active && payload?.length ? (
          <TipBox title={`${usersText(label)} at once`} lines={payload.map((p) =>
            `${p.dataKey} ${series.find((s) => s.name === p.dataKey)?.what ?? ""}: ${p.value === null || p.value === undefined ? "no data"
              : metric === "tps_per_gpu" ? `${num(p.value as number)} tok/s per GPU` : ms(p.value as number)}`)} />
        ) : null)} />
        {series.map((s, i) => <Line isAnimationActive={false} key={s.name} type="monotone"
          dataKey={s.name} stroke={color(i)} strokeWidth={2} connectNulls
          dot={{ r: 4, fill: color(i), stroke: ax.c.surface, strokeWidth: 2 }} />)}
      </LineChart>
    </ResponsiveContainer>
  );
}

===== FILE: src/ModelEval/components/common/chartKit.tsx =====
// One look for every chart (the agreed style): number tiles on top, values on the marks, a labelled dashed target
// line, colour with a meaning, faint horizontal grid only, small square legends, explaining tooltips, and a short
// grow-in animation the first time a chart appears (not on every live refresh).
import { useEffect, useRef, type ReactNode } from "react";
import { cx, useDark } from "../../ui";
import { PALETTE } from "../../theme/theme";

/** Colours with a meaning. Blue = the main series / target met, orange = highlight (record, this week),
 *  grey = context (missed target, re-tests), aqua / rose = second and third series. */
export const C = {
  blue: PALETTE.signalActive, orange: PALETTE.amber, aqua: PALETTE.sky, violet: PALETTE.violet, rose: PALETTE.rose, red: "var(--danger-text)",
  grey: "var(--ink-3)",
};
export const CATEGORICAL = [C.blue, C.orange, C.aqua, C.rose, PALETTE.emerald, C.grey, C.violet, C.red];

export function useChartColors() {
  const dark = useDark();
  return {
    dark,
    grid: "var(--line)",
    muted: "var(--ink-3)",
    ink: "var(--ink-2)",
    surface: "var(--card)",
    missed: "color-mix(in srgb, var(--ink-3) 55%, var(--card))",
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

/** Axis 0 → a round top with room above the highest point (so its value label stays inside the chart), in 4 equal
 *  steps: 1,302 → 0 / 400 / 800 / 1,200 / 1,600; 24.16 → 0 / 8 / 16 / 24 / 32. */
export function niceScale(max: number, headroom = 1.15): { top: number; ticks: number[] } {
  if (!(max > 0)) return { top: 1, ticks: [0, 1] };
  const raw = (max * headroom) / 4;
  const mag = 10 ** Math.floor(Math.log10(raw));
  const step = ([1, 1.5, 2, 2.5, 3, 4, 5, 6, 8, 10].find((m) => m * mag >= raw) ?? 10) * mag;
  const ticks = [0, 1, 2, 3, 4].map((i) => Number((i * step).toPrecision(12)));
  return { top: ticks[4], ticks };
}

/** An axis around lo..hi (not from 0) in 4 equal round steps, with a little room above and below. */
export function niceRange(lo: number, hi: number): { domain: [number, number]; ticks: number[] } {
  if (!Number.isFinite(lo) || !Number.isFinite(hi)) return { domain: [0, 1], ticks: [0, 1] };
  const span = Math.max(hi - lo, Math.abs(hi) * 0.05) || 1;   // all zero: marks 0 to 1, never 0 · 0 · 0 · 0
  for (const m of [1, 1.5, 2, 2.5, 3, 4, 5, 6, 8, 10, 15, 20, 25, 30, 40, 50, 60, 80, 100]) {
    const mag = 10 ** Math.floor(Math.log10((span * 1.3) / 4));
    const step = m * mag;
    const bottom = Math.max(0, Math.floor((lo - span * 0.1) / step) * step);
    if (bottom + 4 * step >= hi + span * 0.1) {
      const ticks = [0, 1, 2, 3, 4].map((i) => Number((bottom + i * step).toPrecision(12)));
      return { domain: [ticks[0], ticks[4]], ticks };
    }
  }
  return { domain: [0, hi], ticks: [0, hi] };
}

/** Axis-mark text with as many decimals as the step between marks needs (0.8 / 1.6 / 2.4, not 1 / 2 / 2),
 *  thousands separated (3,500). */
export function tickFormat(ticks: number[]): (v: number) => string {
  const step = ticks.length > 1 ? Math.abs(ticks[1] - ticks[0]) : 1;
  // fewest decimals (0-3) that show every mark exactly: step 0.25 → 2, 0.8 → 1, 500 → 0
  const digits = [0, 1, 2, 3].find((d) => Math.abs(step * 10 ** d - Math.round(step * 10 ** d)) < 1e-6) ?? 3;
  return (v: number) => v.toLocaleString("en-US", { maximumFractionDigits: digits, minimumFractionDigits: digits });
}

/** YAxis props for niceScale: domain and the 5 equal marks. `whole`: things that are counted (requests), so the
 *  marks are whole numbers: 0 / 1 / 2 / 3 / 4, never 0.6 of a request. */
export function yScale(max: number, whole = false) {
  let { top, ticks } = niceScale(max);
  if (whole) {
    const step = Math.max(1, Math.ceil(ticks[1] - 1e-9));
    ticks = [0, 1, 2, 3, 4].map((i) => i * step);
    top = ticks[4];
  }
  return { domain: [0, top] as [number, number], ticks, interval: 0 as const, tickFormatter: tickFormat(ticks) };
}

/** Even marks for a time axis in seconds (every 30 s, 1, 2, 5, 10, 15, 30 or 60 min): no odd last mark like 4:21. */
export function timeTicks(maxSec: number, most = 6): number[] {
  const steps = [15, 30, 60, 120, 300, 600, 900, 1800, 3600];
  const step = steps.find((s) => maxSec / s <= most) ?? 3600;
  const out: number[] = [];
  for (let t = 0; t <= maxSec + 0.001; t += step) out.push(t);
  return out;
}

/** X axis for "by number of users" charts: room at both ends so the first and last points and their labels do not
 *  touch the edges, and the axis name centred under the plot. When the numbers do not all fit side by side, every
 *  second (third, …) one is shown; the tooltip has them all. */
export function usersAxis(tick: object) {
  return {
    dataKey: "users", tick, axisLine: false as const, tickLine: false as const, interval: "equidistantPreserveStart" as const,
    minTickGap: 6, padding: { left: 18, right: 26 }, height: 44,
    label: { value: "users (requests at the same time)", position: "insideBottom" as const, offset: 6,
             fontSize: 11, fill: "var(--ink-3)" },
  };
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
      <div className={cx("stat-value", valueTone && TONE[valueTone])}>
        {value === "" || value === null || value === undefined ? <span className="text-sm muted fw-500">No data</span> : value}
      </div>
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

===== FILE: src/ModelEval/components/dashboard/MiniCharts.tsx =====
// Small charts for the Dashboard. They fill the width they are given, keep a fixed height so the page never jumps,
// refresh quietly on live updates (no replayed animation), and say in words what they show.
import { Line, LineChart, ResponsiveContainer, Tooltip, YAxis } from "recharts";
import type { Trial } from "../../api/jobs";
import { Tooltip as Tip, cx } from "../../ui";
import { bestSoFarPoints, metricText, type Point } from "../common/BestSoFarChart";
import { C, TipBox, useChartColors, useFirstAnimation } from "../common/chartKit";

/** Speed search so far: the step line is the best so far, each dot one trial (red ring = failed the accuracy check,
 *  hollow grey = re-test of a top config). */
export function SpeedSteps({ trials, metric, height = 56 }: { trials: Trial[]; metric: string; height?: number }) {
  const first = useFirstAnimation();
  const c = useChartColors();
  const pts = bestSoFarPoints(trials, metric);
  if (pts.length === 0) return null;
  const data = pts.map((p, i) => ({ ...p, i }));
  const values = pts.map((p) => p.value);
  const lo = Math.min(...values), hi = Math.max(...values);
  const pad = Math.max((hi - lo) * 0.15, hi * 0.02, 1);             // a flat search still gets a visible band
  const Dot = (props: { cx?: number; cy?: number; payload?: Point }) => {
    const { cx: x, cy: y, payload: p } = props;
    if (x === undefined || y === undefined || !p) return null;
    if (p.kind === "failed") return <circle cx={x} cy={y} r={2.8} fill="none" stroke={C.red} strokeWidth={1.3} />;
    if (p.kind === "retest") return <circle cx={x} cy={y} r={2.4} fill="none" stroke={c.missed} strokeWidth={1.3} />;
    return <circle cx={x} cy={y} r={p.recordSet ? 2.9 : 2.2} fill={p.recordSet ? C.orange : c.missed} />;
  };
  return (
    <div role="img" aria-label={`Speed search so far: ${pts.length} trials`} style={{ width: "100%", height }}>
      <ResponsiveContainer width="100%" height="100%">
        <LineChart data={data} margin={{ top: 5, right: 5, bottom: 5, left: 5 }}>
          <YAxis hide domain={[lo - pad, hi + pad]} />
          <Tooltip cursor={false} isAnimationActive={false} content={({ active, payload }) => {
            const p = active && (payload?.[0]?.payload as Point | undefined);
            return p ? <TipBox title={`Trial ${p.n} · ${metricText(metric, p.value)}`} lines={[p.label,
              p.kind === "failed" ? "failed the accuracy check" : p.recordSet ? "new best" : `best so far ${metricText(metric, p.record)}`]} /> : null;
          }} />
          <Line dataKey="record" type="stepAfter" stroke={C.orange} strokeWidth={1.8} dot={false} activeDot={false}
                isAnimationActive={first} />
          <Line dataKey="value" stroke="none" dot={<Dot />} activeDot={false} isAnimationActive={false} />
        </LineChart>
      </ResponsiveContainer>
    </div>
  );
}

/** 24 cells for today's hours, stronger = busier. Hours with no reading (or still to come) stay empty. */
export function HourStrip({ hours }: { hours: (number | null)[] }) {
  const cells = Array.from({ length: 24 }, (_, h) => hours[h] ?? null);
  return (
    <div className="hour-strip">
      <div className="hour-cells" role="img" aria-label="GPU busy by hour today">
        {cells.map((v, h) => (
          <Tip key={h} block title={`${String(h).padStart(2, "0")}:00 · ${v === null ? "no reading" : `${Math.round(v)}% busy`}`}>
            <span className={cx("hour-cell", v === null && "is-empty")}
                  style={v === null ? undefined : { ["--a" as string]: `${Math.round(12 + 0.88 * Math.min(100, Math.max(0, v)))}%` }} />
          </Tip>
        ))}
      </div>
      <div className="hour-axis">{["0h", "6h", "12h", "18h", "24h"].map((l) => <span key={l}>{l}</span>)}</div>
    </div>
  );
}

/** Seven thin segments for the job steps: done, the current one (amber when the job looks stuck), still to come. */
export function StepSegments({ steps, step, stale }: { steps: string[]; step: number; stale?: boolean }) {
  const at = Math.max(0, step);
  return (
    <div className="seg-steps" role="img" aria-label={`Step ${at + 1} of ${steps.length}: ${steps[at]}`}>
      {steps.map((s, i) => (
        <Tip key={s} block title={s} style={{ flex: 1 }}>
          <span className={cx("seg-step", i < step && "is-done", i === step && (stale ? "is-stale" : "is-now"))} />
        </Tip>
      ))}
    </div>
  );
}

===== FILE: src/ModelEval/components/dashboard/ServerBand.tsx =====
// One row per GPU server on the Dashboard: who it is | what it is doing now | what is on its GPUs.
// The three columns stack on narrow screens.
import { useQuery } from "@tanstack/react-query";
import { Badge, Link, cx } from "../../ui";
import { ArrowRightIcon, ExternalIcon, ServerIcon } from "../../ui/icons";
import { jobsApi } from "../../api/endpoints/jobs";
import type { Job } from "../../api/jobs";
import type { Server } from "../../api/types";
import GpuTiles, { allowedSet, groupViews, gpuTypes, viewOf } from "../common/GpuTiles";
import { activeStep, stepsOf } from "../common/JobStepper";
import { isStale } from "../common/StaleJobWarning";
import { bestSoFarPoints } from "../common/BestSoFarChart";
import { HourStrip, SpeedSteps, StepSegments } from "./MiniCharts";
import { duration, ms, num, ppCheck, secs } from "../../utils/format";

export const LOW_DISK_TB = 0.5;
const SHORT_STEP = ["Checks", "Baseline", "Phase A", "Phase B", "Top 2", "Stability", "Report"];

/** Bands go: servers running a job, then other test servers, then production. Disabled ones are listed apart; a
 *  download machine has no GPUs and runs no jobs: it is on the Model downloads page. */
export function bandOrder(servers: Server[], runningOn: Set<string>): Server[] {
  const rank = (s: Server) => (runningOn.has(s.name) ? 0 : s.role === "test" ? 1 : 2);
  return servers.filter((s) => (s.role === "test" || s.role === "production") && s.enabled !== false)
    .sort((a, b) => rank(a) - rank(b) || a.id - b.id);
}

const diskText = (tb: number) => (tb >= 1 ? `${tb} TB` : `${Math.round(tb * 1000)} GB`);

export default function ServerBand({ server, job, next, now }: { server: Server; job?: Job; next?: Job; now: number }) {
  const c = server.last_check;
  const lowDisk = !!c?.disk && c.disk.free_tb < LOW_DISK_TB;
  const state = !c ? "waiting" : !c.ok ? "problem" : server.role === "production" ? "prod" : job ? "busy" : "ready";
  return (
    <div className={cx("sband", `is-${state}`)}>
      <div className="sband-id">
        <div className="sband-name">
          <span className="server-ico"><ServerIcon size={17} /></span>
          <div className="minw0">
            <div className="sband-title">{server.name}</div>
            <div className="text-xs muted">IP {server.host}</div>
          </div>
        </div>
        {c && <div className="sband-hw">{gpuTypes(c.gpus ?? [], c.gpu_memory_gb) || `${c.gpu_count} GPUs`}</div>}
        <div className="sband-chips">
          {c && <Badge size="sm" tone={c.ok ? "success" : "warning"} label={c.ok ? "Healthy" : "Needs attention"} />}
          <Badge size="sm" variant="outline" label={server.role === "test" ? "Test" : "Production"} />
        </div>
        <div className="sband-meta">
          {c?.disk && <span className={cx(lowDisk && "c-warning fw-600")}>Disk {diskText(c.disk.free_tb)} free</span>}
          {server.last_check_at && <span>checked {duration(server.last_check_at)} ago</span>}
          {c && (c.driver || c.cuda) && <span>driver {c.driver ?? "?"} · CUDA {c.cuda ?? "?"}</span>}
        </div>
        {server.grafana_url && (
          <a className="sband-grafana" href={server.grafana_url} target="_blank" rel="noopener" title={server.grafana_url}>
            Grafana <ExternalIcon size={12} />
          </a>
        )}
      </div>

      <div className="sband-now">
        {c && !c.ok && (c.errors ?? []).length > 0 && (
          <div className="sband-errors">{(c.errors ?? []).map((e) => <div key={e}>{e}</div>)}</div>
        )}
        {!c ? <p className="text-sm muted">Waiting for the first automatic check.</p>
          : server.role === "production" ? <ProductionNow server={server} now={now} />
          : job ? <JobNow job={job} />
          : (
            <div>
              {/* the job runner does not wait for a passing check, so a failed check is not "ready" and not "blocked" */}
              <div className="sband-state">
                <span className={cx("live-dot", c.ok ? "ok" : "warn")} />
                {c.ok ? "Ready for jobs" : "No job of ours running; the last check found a problem"}
              </div>
              {!c.ok && <p className="text-xs muted mt-4">Queued jobs still start here; fix the problem above first.</p>}
              <p className="text-sm muted mt-4">
                {next ? <>Next: <Link to={`/jobs/${next.id}`}>#{next.id} {next.model_name}</Link></> : "Nothing queued for this server"}
              </p>
            </div>
          )}
      </div>

      <div className="sband-gpus">
        {c && (c.gpus ?? []).length > 0 ? <GpuTiles server={server} now={now} />
          : <p className="text-xs muted">{c ? "No GPUs read in the last check." : ""}</p>}
      </div>
    </div>
  );
}

/** Production server: what it serves (from the GPU check) and how busy it was each hour today. */
function ProductionNow({ server, now }: { server: Server; now: number }) {
  const c = server.last_check!;
  const views = (c.gpus ?? []).map((g) => viewOf(g, server.running_trials ?? [], allowedSet(server.allowed_gpus), c.gpu_memory_gb, now));
  const models = [...new Set(groupViews(views).filter((g) => g.state !== "free").map((g) => g.title))];
  const hours = server.busy_today ?? [];
  const read = hours.filter((v): v is number => v !== null);
  const peakAt = read.length ? hours.indexOf(Math.max(...read)) : -1;
  return (
    <div>
      <div className="sband-state"><span className="live-dot prod" />{models.length ? `Serving ${models.join(", ")}` : "Nothing serving now"}</div>
      <p className="text-xs muted mt-4 mb-8">Watched only. Jobs never run here.</p>
      {read.length > 0 ? (
        <>
          <HourStrip hours={hours} />
          <p className="text-xs muted mt-4">
            <b className="num" style={{ color: "var(--ink-1)" }}>{Math.round(read.reduce((a, b) => a + b, 0) / read.length)}%</b> busy on average today
            {peakAt >= 0 ? ` · peak ${Math.round(hours[peakAt]!)}% at ${String(peakAt).padStart(2, "0")}:00` : ""}
          </p>
        </>
      ) : <p className="text-xs muted">No busy readings yet today.</p>}
    </div>
  );
}

/** A running job, compact: name, the 7 steps as segments, where it is and how long is left, and the speed search. */
function JobNow({ job }: { job: Job }) {
  const { data } = useQuery({ queryKey: ["job", job.id], queryFn: () => jobsApi.get(job.id), refetchInterval: 10_000 });
  const trials = data?.trials ?? [];
  const STEPS = stepsOf(job);
  const step = activeStep(job, data?.trials);
  const metric = data?.goal?.metric ?? job.goal?.metric ?? "tps_per_gpu";
  const pts = bestSoFarPoints(trials, metric);
  const lastRecord = pts.map((p) => p.recordSet).lastIndexOf(true);
  const sinceRecord = lastRecord >= 0 ? pts.slice(lastRecord + 1).filter((p) => p.kind === "search").length : 0;
  const current = [...trials].reverse().find((t) => t.status === "running") ?? trials[trials.length - 1];
  const latency = metric === "ttft" || metric === "tpot";
  const bestV = !job.best ? null : metric === "ttft" ? job.best.ttft_p95_ms : metric === "tpot" ? job.best.tpot_p95_ms : job.best.tps_per_gpu;
  const startV = latency ? pts.find((p) => p.kind === "search")?.value ?? null : job.start_tps_per_gpu ?? null;
  const gain = bestV && startV ? Math.round((bestV / startV - 1) * 100) : null;     // latency: minus = faster
  const better = gain !== null && (latency ? gain < 0 : gain > 0);
  const stale = isStale(job);
  return (
    <div>
      <div className="row" style={{ gap: 8, alignItems: "baseline" }}>
        <div className="sband-state grow minw0" style={{ overflowWrap: "anywhere" }}>
          <span className={cx("live-dot", stale ? "warn" : "run")} />#{job.id} {job.model_name}
        </div>
        <Link to={`/jobs/${job.id}`} className="text-sm row nowrap" style={{ gap: 3 }}>Open <ArrowRightIcon size={13} /></Link>
      </div>
      <StepSegments steps={STEPS} step={step} stale={stale} />
      <p className="text-xs muted">
        <b style={{ color: "var(--ink-1)" }}>{(job.kind === "single_trial" ? STEPS : SHORT_STEP)[Math.max(0, step)] ?? ""}</b>{current ? ` · trial ${current.number}` : ""} · {duration(job.started_at)} in
        {job.left_seconds != null && !stale ? <> · <b style={{ color: "var(--ink-1)" }}>about {secs(job.left_seconds)} left</b></> : ""}
      </p>
      {stale && <p className="text-xs c-warning">No sign of life for {duration(job.heartbeat_at)}. It may be stuck.</p>}
      {pts.length > 0 ? (
        <div className="sband-speed">
          <div className="grow minw0"><SpeedSteps trials={trials} metric={metric} /></div>
          <div className="sband-best">
            <div className="sband-best-v num">{bestV === null ? "—" : latency ? ms(bestV) : num(bestV)}</div>
            <div className="text-xs muted">{metric === "ttft" ? "best TTFT p95" : metric === "tpot" ? "best TPOT p95" : "best tok/s per GPU"}</div>
            <div className="text-xs">
              {gain !== null && gain !== 0 && <span title="Change from the start of the speed search"
                className={better ? "c-success fw-600" : "c-error fw-600"}>{gain > 0 ? "+" : ""}{gain}% vs start </span>}
              {job.best && <span className="muted">· GSM8K {ppCheck(job.best.accuracy_delta_pp, job.best.accuracy_mode)}</span>}
            </div>
          </div>
        </div>
      ) : <p className="text-xs muted mt-4">The speed search starts in Phase B.</p>}
      {sinceRecord >= 3 && <p className="text-xs muted">No gain in the last {sinceRecord} trials.</p>}
    </div>
  );
}

===== FILE: src/ModelEval/components/job/Conditions.tsx =====
// What a trial ran on and how it was measured: a few lines anyone can read, anything unusual under them, and the
// few details that explain the numbers one click away. The same on a trial's page and in the validation report.
import { useState } from "react";
import { Box, Button, Typography } from "../../ui/compat";
import type { ConditionRow } from "../../api/jobs";

const MISSING = "not recorded";

/** The short version, put together from the recorded lines; what was not recorded is left out. */
export function shortConditions(rows: ConditionRow[]): [string, string][] {
  const all = (group: string, label: string) =>
    rows.filter((r) => r.group.startsWith(group) && r.label === label && r.value !== MISSING).map((r) => r.value);
  const one = (group: string, label: string) => all(group, label)[0] ?? "";
  const join = (...parts: string[]) => parts.filter(Boolean).join(" · ");
  const [driver, cuda] = one("Hardware", "Driver / CUDA").split(" / ").map((x) => (x === MISSING ? "" : x));
  const version = one("Software and model", "SGLang");
  const users = [...one("Speed test", "Requests per user count").matchAll(/(\d[\d,]*) users?:/g)].map((m) => m[1]);
  const questions = all("Accuracy test", "Questions");
  const lines: [string, string][] = [
    ["Hardware", join(one("Hardware", "GPUs").replace(/ \(GPU [\d, ]+\)$/, ""), one("Hardware", "Server"), driver && `driver ${driver}`, cuda && `CUDA ${cuda}`)],
    ["Software", join(version && `SGLang ${version}`, one("Software and model", "Image"))],
    ["Model", one("Software and model", "Model")],
    ["Speed test", join(one("Speed test", "Tokens per request") && `${one("Speed test", "Tokens per request")} tokens`,
      users.length ? `${users.join(", ")} user${users.length === 1 && users[0] === "1" ? "" : "s"}` : "", one("Speed test", "Prompts").split(",")[0])],
    ["Accuracy test", join(questions.length ? `GSM8K, ${questions.join(" and ")} questions` : "", ...new Set(all("Accuracy test", "Sampling")))],
    ["Time spent", one("Timing", "Time spent")],
  ];
  return lines.filter(([, v]) => v);
}

const Pair = ({ label, value, warn = false }: { label: string; value: string; warn?: boolean }) => (
  <Box sx={{ display: "contents" }}>
    <Typography component="dt" variant="body2" color="text.secondary">{label}</Typography>
    <Typography component="dd" variant="body2" sx={{ m: 0, overflowWrap: "anywhere", ...(warn ? { color: "warning.main", fontWeight: 600 } : {}) }}>{value}</Typography>
  </Box>
);
const PAIRS = { m: 0, display: "grid", gridTemplateColumns: "minmax(90px, 150px) minmax(0, 1fr)", gap: "6px 16px" } as const;

// Behind "Show details": only what decides or explains the numbers and is not above (or in the Configuration card).
// Everything else recorded is in "Copy as text" and the report's download. [heading, group, labels]
const DETAILS: [string, string, string[]][] = [
  ["GPUs", "Hardware", ["Memory per GPU", "Interconnect"]],
  ["GPUs", "GPUs during the speed test", ["Power (avg · limit)", "Throttled"]],
  ["Settings SGLang used", "Settings SGLang actually used", ["Memory fraction", "KV cache type", "KV cache capacity", "Max running requests", "Chunked prefill", "Attention backend", "MoE runner", "Requests in the server"]],
  ["Speed test", "Speed test", ["Requests per user count", "Warm-up · cache"]],
  ["Server log", "Server log", ["What the log showed"]],
];
const NOTHING = "nothing that points to a setting";

export default function Conditions({ rows }: { rows: ConditionRow[] }) {
  const [open, setOpen] = useState(false);
  const short = shortConditions(rows);
  const odd = rows.filter((r) => r.warn);                   // already shown, in orange, above the details
  const details = new Map<string, ConditionRow[]>();
  for (const [heading, group, labels] of DETAILS) {
    const mine = labels.flatMap((l) => rows.filter((r) => r.group.startsWith(group) && r.label.startsWith(l) && !r.warn && r.value !== MISSING && r.value !== NOTHING));
    if (mine.length) details.set(heading, [...(details.get(heading) ?? []), ...mine]);
  }
  return (
    <Box>
      <Box component="dl" sx={PAIRS}>
        {short.map(([k, v]) => <Pair key={k} label={k} value={v} />)}
        {odd.map((r) => <Pair key={`${r.group}${r.label}`} label={r.label} value={r.value} warn />)}
      </Box>
      {details.size > 0 && <Button size="small" onClick={() => setOpen(!open)} aria-expanded={open} sx={{ mt: 1, ml: -0.625 }}>{open ? "Hide details" : "Show details"}</Button>}
      {open && (
        <Box sx={{ mt: 1, pt: 2, borderTop: 1, borderColor: "divider", columnCount: { xs: 1, lg: 2 }, columnGap: 5 }}>
          {[...details].map(([heading, mine]) => (
            <Box key={heading} sx={{ breakInside: "avoid", pb: 2 }}>
              <Typography variant="body2" sx={{ fontWeight: 700, mb: 0.75 }}>{heading}</Typography>
              <Box component="dl" sx={PAIRS}>{mine.map((r) => <Pair key={r.label} label={r.label} value={r.value} />)}</Box>
            </Box>
          ))}
        </Box>
      )}
    </Box>
  );
}

===== FILE: src/ModelEval/components/job/FinalConfig.tsx =====
// The chosen setup: what the speed search changed, apart from what it kept from its starting point.
import { Box, Card, CardContent, Link, Typography } from "../../ui/compat";
import { Link as RouterLink } from "../../router";
import type { JobDetail } from "../../api/jobs";
import { searchStart } from "../common/BestSoFarChart";
import { TrialGpus } from "../common/GpuTiles";
import { FS, MONO } from "../../theme/theme";

export default function FinalConfig({ job, title, from }: { job: JobDetail; title: string; from: string | null }) {
  const b = job.best;
  const active = ["queued", "preparing", "running"].includes(job.status);
  const trial = job.trials.find((t) => t.number === b?.trial_number);
  const start = searchStart(job.trials)?.config;
  const same = (k: string) => JSON.stringify(start?.[k] ?? null) === JSON.stringify(b?.config[k] ?? null);
  const keys = Object.keys(b?.config ?? {});
  const changed = start ? keys.filter((k) => !same(k)) : [];
  const removed = start && b ? Object.keys(start).filter((k) => b.config[k] === undefined) : [];
  const kept = start ? keys.filter(same) : keys;
  const show = (v: unknown) => (v === undefined || v === null ? "not set" : String(v));
  return (
    <Card sx={{ height: "100%" }}><CardContent>
      <Typography sx={{ fontWeight: 700 }}>
        {title}{b && trial && <>: <Link component={RouterLink} to={`/trials/${trial.id}`}>trial {b.trial_number}</Link></>}
      </Typography>
      {from && <Typography variant="body2" color="text.secondary">Started from {from}</Typography>}
      {!!trial?.gpus?.length && <Box sx={{ mt: 0.75 }}><TrialGpus gpus={trial.gpus} all={job.job_gpus} /></Box>}
      {!b ? <Typography color="text.secondary" variant="body2" sx={{ mt: 1 }}>{active ? "Not yet: no trial has passed the speed test." : "None: no trial passed the speed test."}</Typography> : <>
        {(changed.length > 0 || removed.length > 0) && <Group title="Changed by the search">
          {changed.map((k) => <Row key={k} name={k} value={show(b.config[k])} was={show(start![k])} />)}
          {removed.map((k) => <Row key={k} name={k} value="not set" was={show(start![k])} />)}
        </Group>}
        {kept.length > 0 && <Group title={start ? changed.length || removed.length ? "Kept from the start" : "Same as the search start" : "Settings"}>
          {kept.map((k) => <Row key={k} name={k} value={show(b.config[k])} />)}
        </Group>}
      </>}
    </CardContent></Card>
  );
}

function Group({ title, children }: { title: string; children: React.ReactNode }) {
  return (
    <Box sx={{ mt: 1.5 }}>
      <Typography variant="caption" color="text.secondary" component="div" sx={{ fontWeight: 600, mb: 0.25 }}>{title}</Typography>
      {/* one column in the side card, more when the card has the whole row */}
      <Box sx={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(min(280px, 100%), 1fr))", columnGap: 4 }}>{children}</Box>
    </Box>
  );
}

function Row({ name, value, was }: { name: string; value: string; was?: string }) {
  return (
    <Box sx={{ display: "flex", flexWrap: "wrap", justifyContent: "space-between", columnGap: 2, py: 0.6, borderTop: 1, borderColor: "divider", fontFamily: MONO, fontSize: FS.control }}>
      <Box sx={{ color: "text.secondary" }}>{name}</Box>
      <Box sx={{ overflowWrap: "anywhere", minWidth: 0, fontWeight: was !== undefined ? 700 : 400 }}>
        {was !== undefined && <Box component="span" sx={{ color: "text.secondary", fontWeight: 400 }}>{was} → </Box>}{value}
      </Box>
    </Box>
  );
}

===== FILE: src/ModelEval/components/job/JobAnswer.tsx =====
// The job's answer, first on its page: can this setup be used, how fast and how accurate is it, and the command to
// deploy it. While a job runs: the best so far, said as such.
import { useState, type ReactNode } from "react";
import { useQuery } from "@tanstack/react-query";
import { Box, Button, Card, Stack, Typography } from "../../ui/compat";
import { CheckCircle, ErrorSolid as ErrorIcon, WarningAmber, Timelapse } from "../../ui/compat-icons";
import { jobsApi } from "../../api/endpoints/jobs";
import type { JobDetail } from "../../api/jobs";
import { searchStart } from "../common/BestSoFarChart";
import CopyButton from "../common/CopyButton";
import Scale from "../common/Scale";
import { C, signed, type Tone } from "../common/chartKit";
import { accPct, ms, num, pp, usersText } from "../../utils/format";
import { FS } from "../../theme/theme";
import { toCheck } from "./verdictReasons";

/** "+35% vs the search start"; a change that rounds to nothing is said in words. */
const vsStart = (d: number) => (Math.round(d) === 0 ? "same as the search start" : `${signed(d, 0)}% vs the search start`);
const ACTIVE = ["queued", "preparing", "running"];
const PALETTE: Record<Tone, string> = { good: "success", warn: "warning", bad: "error", neutral: "info" };
const ICON = { good: CheckCircle, warn: WarningAmber, bad: ErrorIcon, neutral: Timelapse };

function headline(job: JobDetail, issues: number): [Tone, string] {
  const n = job.best!.trial_number;
  if (ACTIVE.includes(job.status)) return ["neutral", `Best so far: trial ${n}`];
  if (job.verdict === "release") return ["good", "Release: this setup passed every check"];
  if (job.verdict === "conditional")
    return ["warn", issues ? `Conditional release: ${issues} thing${issues === 1 ? "" : "s"} to check first` : "Conditional release"];
  if (job.verdict === "hold") return ["bad", "Hold: do not deploy this setup"];
  return ["warn", `Not validated: the job ended early. Best measured: trial ${n}`];
}

function Figure({ label, value, unit, note, tone = "neutral", main = false, scale }: {
  label: string; value: string; unit?: string; note?: string; tone?: Tone; main?: boolean; scale?: ReactNode;
}) {
  return (
    <Box sx={{ minWidth: 0 }}>
      <Typography variant="body2" color="text.secondary">{label}</Typography>
      <Typography component="div" sx={{ fontSize: main ? FS.hero : FS.figure, fontWeight: 600, lineHeight: "52px", whiteSpace: "nowrap", fontVariantNumeric: "tabular-nums" }}>
        {value || "—"}{value && unit && <Box component="span" sx={{ fontSize: FS.body, fontWeight: 400, color: "text.secondary", ml: 0.75 }}>{unit}</Box>}
      </Typography>
      {scale && <Box sx={{ mb: 0.5, maxWidth: 420 }}>{scale}</Box>}
      {note && <Typography variant="body2" sx={{ color: tone === "neutral" ? "text.secondary" : `${PALETTE[tone]}.main` }}>{note}</Typography>}
    </Box>
  );
}

export default function JobAnswer({ job, onReport }: { job: JobDetail; onReport: () => void }) {
  const [open, setOpen] = useState(false);
  const active = ACTIVE.includes(job.status);
  const { data: report } = useQuery({
    queryKey: ["vreport", job.id], queryFn: () => jobsApi.validationReport(job.id), retry: false,
    enabled: !active && !!job.verdict,
  });
  const b = job.best;
  if (!b) return null;
  const issues = toCheck(report?.verdict_reasons);
  const [tone, title] = headline(job, issues.length);
  const Icon = ICON[tone];
  const at = usersText(job.goal?.concurrency || 64);
  const metric = job.goal?.metric ?? "tps_per_gpu";

  // the gain, in the job's own goal, over the setup its search started from (jobs without a search have none)
  const start = searchStart(job.trials);
  const than = (v: number | null, from: number | null | undefined) =>
    start && start.number !== b.trial_number && v !== null && from ? ((v - from) / from) * 100 : null;
  const searched = !!start && start.number !== b.trial_number;
  const speedUp = than(b.tps_per_gpu, start?.tps_per_gpu);
  const latency = (v: number | null, limit: number | null | undefined, goal: boolean, from: number | null | undefined) => {
    const d = goal ? than(v, from) : null;
    const over = !!limit && v !== null && v > limit;
    const note = [d !== null ? vsStart(d) : "", limit ? `${over ? "over" : "within"} your limit` : ""].filter(Boolean).join(" · ");
    const mark = limit ? { at: limit, text: `limit ${ms(limit)}` } : searched && from ? { at: from, text: `search start ${ms(from)}` } : null;
    const scale = v !== null && mark && <Scale value={v} max={Math.max(v, mark.at) * 1.1} color={over ? C.red : goal ? C.orange : C.blue} mark={mark}
      label={`${ms(v)}, ${mark.text}`} />;
    return { note, scale, tone: (over ? "bad" : limit || (d !== null && d < 0) ? "good" : "neutral") as Tone };
  };
  const limitPp = (job.accuracy_by_sampling ?? []).find((r) => r.this_job)?.limit_pp ?? null;
  const delta = b.accuracy_delta_pp;
  const passes = limitPp !== null ? job.base_accuracy - limitPp : null;
  const perf = report?.sections.performance as Record<string, unknown> | undefined;
  const spread = /\((±[\d.]+%); (\d+ measurements)/.exec(String(Object.entries(perf ?? {}).find(([k]) => k.startsWith("Spread at"))?.[1] ?? ""));

  const speed = <Figure key="tps" main={metric === "tps_per_gpu"} label={`Speed at ${at}`} value={num(b.tps_per_gpu)} unit="tok/s per GPU"
    note={[speedUp !== null ? vsStart(speedUp) : "", spread ? `${spread[1]} over ${spread[2]}` : ""].filter(Boolean).join(" · ")}
    tone={speedUp !== null && speedUp > 0 && metric === "tps_per_gpu" ? "good" : "neutral"}
    scale={searched && b.tps_per_gpu && start.tps_per_gpu ? <Scale value={b.tps_per_gpu} max={Math.max(b.tps_per_gpu, start.tps_per_gpu) * 1.1} color={metric === "tps_per_gpu" ? C.orange : C.blue}
      mark={{ at: start.tps_per_gpu, text: `search start ${num(start.tps_per_gpu)}` }} label={`${num(b.tps_per_gpu)} tok/s per GPU, search start ${num(start.tps_per_gpu)}`} /> : null} />;
  const ttft = <Figure key="ttft" main={metric === "ttft"} label="Time to first token, p95" value={ms(b.ttft_p95_ms)} {...latency(b.ttft_p95_ms, job.goal?.ttft_p95_ms, metric === "ttft", start?.ttft_p95_ms)} />;
  const tpot = <Figure key="tpot" main={metric === "tpot"} label="Time per output token, p95" value={ms(b.tpot_p95_ms)} {...latency(b.tpot_p95_ms, job.goal?.tpot_p95_ms, metric === "tpot", start?.tpot_p95_ms)} />;
  const accuracy = <Figure key="acc" label={`GSM8K${b.accuracy_mode === "quick" ? " (quick check)" : ""}`} value={accPct(b.accuracy)}
    note={delta === null ? "not checked" : `${pp(delta)} vs base ${accPct(job.base_accuracy)}`}
    tone={delta === null || passes === null || b.accuracy_mode !== "full" ? "neutral" : delta >= -limitPp! ? "good" : "bad"}
    scale={b.accuracy != null && passes !== null && limitPp! > 0 && b.accuracy_mode === "full"
      ? <Scale value={b.accuracy} min={Math.min(passes - 2 * limitPp!, b.accuracy)} max={Math.max(job.base_accuracy + limitPp!, b.accuracy)}
          color={b.accuracy >= passes ? C.aqua : C.red} mark={{ at: passes, text: `needs ${accPct(passes)}` }}
          label={`GSM8K ${accPct(b.accuracy)}, needs ${accPct(passes)}, base ${accPct(job.base_accuracy)}`} /> : null} />;
  // the job's goal comes first
  const figures = metric === "ttft" ? [ttft, accuracy, speed, tpot] : metric === "tpot" ? [tpot, accuracy, speed, ttft] : [speed, accuracy, ttft, tpot];
  const command = job.verdict && job.verdict !== "hold" ? report?.final_command : null;

  return (
    <Card>
      <Box sx={{ px: 3, pt: 2.5, pb: 2.5 }}>
        <Stack direction="row" spacing={1.25} alignItems="center">
          <Icon sx={{ color: `${PALETTE[tone]}.main` }} />
          <Typography component="h2" sx={{ fontSize: FS.stat, fontWeight: 700, lineHeight: 1.3, flex: 1, minWidth: 0 }}>{title}</Typography>
          {report && <Button size="small" onClick={onReport} sx={{ whiteSpace: "nowrap" }}>Full report</Button>}
        </Stack>
        {issues.length > 0 && (
          <Box component="ul" sx={{ m: 0, mt: 1, pl: 5.5, maxWidth: 1000 }}>
            {issues.map((r) => <Typography component="li" variant="body2" key={r} sx={{ py: 0.25, overflowWrap: "anywhere" }}>{r}</Typography>)}
          </Box>
        )}
        <Box sx={{ display: "grid", gridTemplateColumns: { xs: "1fr", sm: "1fr 1fr", lg: "1.45fr 1.25fr 1fr 1fr" }, columnGap: 5, rowGap: 3, mt: 2.5 }}>{figures}</Box>
      </Box>
      {command && (
        <Box sx={{ borderTop: 1, borderColor: "divider", bgcolor: "action.hover", px: 3, py: 1.5 }}>
          <Stack direction="row" spacing={1.5} alignItems="center">
            <Typography variant="body2" sx={{ fontWeight: 600, whiteSpace: "nowrap" }}>Deploy command</Typography>
            <Box component="code" sx={{ flex: 1, minWidth: 0, fontSize: FS.small, color: "text.secondary", ...(open ? {} : { overflow: "hidden", textOverflow: "ellipsis", whiteSpace: "nowrap" }) }}>
              {open ? "" : command}</Box>
            <Button size="small" onClick={() => setOpen(!open)} aria-expanded={open}>{open ? "Hide" : "Show"}</Button>
            <CopyButton text={command} variant="contained" />
          </Stack>
          {open && <>
            <Box component="pre" sx={{ m: 0, mt: 1, fontSize: FS.small, whiteSpace: "pre-wrap", overflowWrap: "anywhere" }}>{command}</Box>
            <Typography variant="caption" color="text.secondary" component="div" sx={{ mt: 1 }}>Check the container name, port and GPU numbers for the server you deploy on.</Typography>
          </>}
        </Box>
      )}
    </Card>
  );
}

===== FILE: src/ModelEval/components/job/ReportView.tsx =====
// The validation report, read as a document: the decision and what it rests on, then the evidence, then how it was
// tested. Everything here comes from the stored report itself (never from the live job), so it says the same as its
// downloads. A line this page does not know is still shown, as label and text.
import { useState, type ReactNode } from "react";
import { useQuery } from "@tanstack/react-query";
import { Alert, Box, Button, Card, CircularProgress, Stack, Table, TableBody, TableCell, TableContainer, TableHead, TableRow, Typography } from "../../ui/compat";
import { Check, CheckCircle, ErrorSolid as ErrorIcon, WarningAmber } from "../../ui/compat-icons";
import { ApiError } from "../../../api/axiosInstance1";
import { jobFiles, jobsApi } from "../../api/endpoints/jobs";
import type { ConditionRow, JobDetail } from "../../api/jobs";
import { SourceChip } from "../common/Chips";
import CopyButton from "../common/CopyButton";
import Scale from "../common/Scale";
import { C } from "../common/chartKit";
import { dateTime, usersText } from "../../utils/format";
import { FS, MONO } from "../../theme/theme";
import Conditions from "./Conditions";
import { GOOD_REASONS, isNote, toCheck } from "./verdictReasons";

type Dict = Record<string, unknown>;
const dict = (v: unknown): Dict => (v && typeof v === "object" && !Array.isArray(v) ? (v as Dict) : {});
const rowsOf = (v: unknown): Dict[] => (Array.isArray(v) ? v.filter((x) => x && typeof x === "object") : []);
const text = (v: unknown): string => (v === null || v === undefined ? "" : Array.isArray(v) ? v.map(text).join(" ") : typeof v === "object" ? JSON.stringify(v) : String(v).replace(/^-(?=\d)/, "−"));   // a true minus sign, as on every page
/** The number a report line starts with: "2,664 tok/s per GPU" → 2664, "90.78%" → 90.78. */
const lead = (v: unknown): number | null => {
  const m = /^[−-]?[\d,]+(\.\d+)?/.exec(text(v));
  return m ? Number(m[0].replace(/,/g, "").replace("−", "-")) : null;
};

const VERDICT = {
  release: { icon: CheckCircle, color: "success.main", title: "Release", line: "This setup passed every check." },
  conditional: { icon: WarningAmber, color: "warning.main", title: "Conditional release", line: "This setup can be used once the points below are checked." },
  hold: { icon: ErrorIcon, color: "error.main", title: "Hold", line: "Do not deploy this setup." },
} as const;

function Section({ id, title, sub, children }: { id: string; title: string; sub?: ReactNode; children: ReactNode }) {
  return (
    <Box component="section" id={`report-${id}`} sx={{ px: 3, py: 3, borderTop: 1, borderColor: "divider", scrollMarginTop: 72 }}>
      <Typography component="h3" sx={{ fontSize: FS.page, fontWeight: 700 }}>{title}</Typography>
      {sub && <Typography variant="body2" color="text.secondary" sx={{ mt: 0.25 }}>{sub}</Typography>}
      <Box sx={{ mt: 1.5 }}>{children}</Box>
    </Box>
  );
}

/** Label and text, one line each. */
function Pairs({ items, label = 190 }: { items: [string, unknown][]; label?: number }) {
  return (
    <Box component="dl" sx={{ m: 0, display: "grid", gridTemplateColumns: `minmax(90px, ${label}px) minmax(0, 1fr)`, gap: "5px 16px" }}>
      {items.map(([k, v]) => (
        <Box key={k} sx={{ display: "contents" }}>
          <Typography component="dt" variant="body2" color="text.secondary">{k}</Typography>
          <Typography component="dd" variant="body2" sx={{ m: 0, overflowWrap: "anywhere" }}>{text(v)}</Typography>
        </Box>
      ))}
    </Box>
  );
}

/** One piece of evidence under the verdict: what was measured, the figure, where it stands. */
function Evidence({ label, value, unit, scale, note }: { label: string; value: string; unit?: string; scale?: ReactNode; note?: string }) {
  return (
    <Box sx={{ minWidth: 0 }}>
      <Typography variant="body2" color="text.secondary">{label}</Typography>
      <Typography component="div" sx={{ fontSize: FS.figure, fontWeight: 600, lineHeight: 1.45 }}>
        {value}{unit && <Box component="span" sx={{ fontSize: FS.body, fontWeight: 400, color: "text.secondary", ml: 0.75 }}>{unit}</Box>}
      </Typography>
      {scale && <Box sx={{ maxWidth: 320, mb: 0.5 }}>{scale}</Box>}
      {note && <Typography variant="body2" color="text.secondary">{note}</Typography>}
    </Box>
  );
}

const TWO_COLUMNS = { columnCount: { xs: 1, lg: 2 }, columnGap: "40px" } as const;

/** Speed by number of users: the report's own lines ("2,664 tok/s per GPU · TTFT p95 570 ms · TPOT p95 15.2 ms") as columns. */
function SpeedTable({ rows, goal }: { rows: { users: number; parts: string[] }[]; goal: number }) {
  const max = Math.max(...rows.map((r) => lead(r.parts[0]) ?? 0), 1);
  return (
    <TableContainer><Table size="small" sx={{ mb: 2 }}>
      <TableHead><TableRow>
        <TableCell sx={{ width: 130 }}>Users at once</TableCell><TableCell align="right" sx={{ width: 120 }}>tok/s per GPU</TableCell><TableCell />
        <TableCell align="right" sx={{ width: 130 }}>TTFT p95</TableCell><TableCell align="right" sx={{ width: 130 }}>TPOT p95</TableCell>
      </TableRow></TableHead>
      <TableBody>{rows.map(({ users, parts: [speed, ttft, tpot] }) => {
        const mine = users === goal;
        const cell = { fontWeight: mine ? 700 : 400, whiteSpace: "nowrap" } as const;
        return (
          <TableRow key={users}>
            <TableCell sx={cell}>{users.toLocaleString("en-US")}{mine && <Box component="span" sx={{ color: "text.secondary", fontWeight: 400 }}> · the goal</Box>}</TableCell>
            <TableCell align="right" sx={cell}>{speed.replace(" tok/s per GPU", "")}</TableCell>
            <TableCell><Box aria-hidden sx={{ height: 8, borderRadius: "1px", width: `${((lead(speed) ?? 0) / max) * 100}%`, bgcolor: mine ? C.orange : C.blue }} /></TableCell>
            <TableCell align="right" sx={cell}>{ttft.replace("TTFT p95 ", "")}</TableCell>
            <TableCell align="right" sx={cell}>{tpot.replace("TPOT p95 ", "")}</TableCell>
          </TableRow>
        );
      })}</TableBody>
    </Table></TableContainer>
  );
}

/** Every setting, its value, and who set it; neighbours set for the same reason share one explanation. */
function SetupTable({ flags }: { flags: Dict[] }) {
  const same = (a?: Dict, b?: Dict) => !!a && !!b && !!a.reason && a.reason === b.reason && a.source === b.source;
  return (
    <TableContainer><Table size="small">
      <TableHead><TableRow><TableCell>Setting</TableCell><TableCell>Value</TableCell><TableCell>Set by</TableCell><TableCell>Why</TableCell></TableRow></TableHead>
      <TableBody>{flags.map((f, i) => {
        const first = !same(flags[i - 1], f);
        let n = 1;
        while (first && same(f, flags[i + n])) n += 1;
        return (
          <TableRow key={text(f.setting)}>
            <TableCell sx={{ fontFamily: MONO, fontSize: FS.control, overflowWrap: "anywhere" }}>{text(f.setting)}</TableCell>
            <TableCell sx={{ fontFamily: MONO, fontSize: FS.control, fontWeight: 600, overflowWrap: "anywhere" }}>{text(f.value)}</TableCell>
            {first && <TableCell rowSpan={n} sx={{ verticalAlign: "top" }}><SourceChip source={text(f.source)} /></TableCell>}
            {first && <TableCell rowSpan={n} sx={{ verticalAlign: "top", overflowWrap: "anywhere" }}>{text(f.reason)}</TableCell>}
          </TableRow>
        );
      })}</TableBody>
    </Table></TableContainer>
  );
}

/** The report's stored lines ("Hardware: Server", "(!)" after a value to check) as the trial page has them. */
const conditionRows = (rows: Dict[]): ConditionRow[] => rows.map((r) => {
  const m = /^(.+?): (.+)$/.exec(text(r.what)), v = text(r.value);
  return { group: m ? m[1] : "Other", label: m ? m[2] : text(r.what), value: v.replace(/ \(!\)$/, ""), warn: v.endsWith(" (!)") };
});

/** A command that wraps between its words, never inside a flag ("-" / "v"); selecting it copies it unchanged. */
function Command({ text: cmd }: { text: string }) {
  return <>{cmd.split(/(\s+)/).map((w, i) => (w.length < 60 && w.trim() ? <Box component="span" key={i} sx={{ whiteSpace: { xs: "normal", md: "nowrap" } }}>{w}</Box> : w))}</>;
}

function Lines({ items, warn, columns }: { items: unknown[]; warn?: (s: string) => boolean; columns?: boolean }) {
  return (
    <Box component="ul" sx={{ m: 0, pl: 0, listStyle: "none", ...(columns ? TWO_COLUMNS : {}) }}>
      {items.map((x, i) => {
        const bad = warn?.(text(x));
        return (
          <Box component="li" key={i} sx={{ display: "flex", gap: 1, breakInside: "avoid", pb: 0.75 }}>
            {bad ? <WarningAmber sx={{ fontSize: FS.title, color: "warning.main", mt: "2px", flexShrink: 0 }} />
                 : <Box aria-hidden sx={{ width: 5, height: 5, borderRadius: "1px", bgcolor: "text.disabled", mt: "8px", mx: "5.5px", flexShrink: 0 }} />}
            <Typography variant="body2" sx={{ minWidth: 0, overflowWrap: "anywhere" }}>{text(x)}</Typography>
          </Box>
        );
      })}
    </Box>
  );
}

export default function ReportView({ job }: { job: JobDetail }) {
  const { data, isLoading, error } = useQuery({
    queryKey: ["vreport", job.id], queryFn: () => jobsApi.validationReport(job.id), retry: false,
  });
  const [at, setAt] = useState("result");
  if (isLoading) return <CircularProgress />;
  if (error) return <Alert severity="info">{error instanceof ApiError && error.status === 404 ? error.message : (error as Error).message}</Alert>;
  if (!data) return null;

  const s = data.sections;
  const model = dict(s.model_overview), perf = dict(s.performance), acc = dict(s.accuracy), stab = dict(s.stability);
  const tooling = dict(s.tooling), cond = dict(s.test_conditions);
  const flags = rowsOf(dict(s.serving_recipe).Flags);
  const reasons = data.verdict_reasons ?? [];
  const check = toCheck(reasons), good = reasons.filter((r) => GOOD_REASONS.has(r)), notes = reasons.filter(isNote);
  const v = VERDICT[data.verdict as keyof typeof VERDICT] ?? { icon: WarningAmber, color: "text.secondary", title: "No verdict", line: "" };
  const goal = job.goal?.concurrency || 64;

  // "64 users": "a · b · c" lines become the table; every other line stays a line
  const speed: { users: number; parts: string[] }[] = [], more: [string, unknown][] = [];
  for (const [k, line] of Object.entries(perf)) {
    const users = /^([\d,]+) users?$/.exec(k), parts = text(line).split(" · ");
    if (users && parts.length === 3 && parts[0].endsWith(" tok/s per GPU") && parts[1].startsWith("TTFT p95 ") && parts[2].startsWith("TPOT p95 "))
      speed.push({ users: Number(users[1].replace(/,/g, "")), parts });
    else more.push([k, line]);
  }
  const atGoal = speed.find((r) => r.users === goal);
  const bench = rowsOf(acc.Benchmarks), gsm = bench[0];
  const ours = lead(gsm?.ours), base = lead(gsm?.base);
  const stable = text(stab.Result);

  const problems = tooling["Issues found & fixes"], checklist = tooling.Checklist;
  const differed = cond["Trials that differed"];
  const nav: [string, string][] = [["result", "Result"], ["speed", "Speed"], ["accuracy", "Accuracy"], ["stability", "Stability"], ["setup", "Setup"],
    ...(data.final_command ? [["command", "Deploy command"] as [string, string]] : []),
    ...(s.test_conditions ? [["conditions", "Test conditions"] as [string, string]] : []), ["checks", "Checks and problems"]];
  const go = (id: string) => { setAt(id); document.getElementById(`report-${id}`)?.scrollIntoView({ block: "start" }); };
  const dl = (f: string) => jobFiles.validationReport(job.id, f);

  return (
    <Box sx={{ display: "grid", gridTemplateColumns: { xs: "minmax(0, 1fr)", lg: "150px minmax(0, 1fr)" }, gap: 3, alignItems: "start" }}>
      <Box component="nav" aria-label="Report sections" sx={{ display: { xs: "none", lg: "block" }, position: "sticky", top: 88 }}>
        {nav.map(([id, label]) => (
          <Button key={id} size="small" fullWidth onClick={() => go(id)} aria-current={at === id || undefined}
            sx={{ justifyContent: "flex-start", textAlign: "left", fontWeight: at === id ? 600 : 400, color: at === id ? "text.primary" : "text.secondary", borderRadius: 0, border: 0, boxShadow: "none",
                  borderLeft: 2, borderColor: at === id ? "primary.main" : "divider", pl: 1.5, py: 0.5 }}>{label}</Button>
        ))}
      </Box>

      <Card sx={{ maxWidth: 1300 }}>
        <Box component="section" id="report-result" sx={{ px: 3, py: 3, scrollMarginTop: 72 }}>
          <Stack direction="row" spacing={2} alignItems="flex-start" sx={{ flexWrap: "wrap", rowGap: 1.5 }}>
            <Box sx={{ flex: 1, minWidth: 260 }}>
              <Typography variant="body2" color="text.secondary">Validation report v{data.version} · job #{job.id} · {dateTime(data.created_at)}</Typography>
              <Typography component="h2" sx={{ fontSize: FS.stat, fontWeight: 700, lineHeight: 1.35, overflowWrap: "anywhere" }}>{text(model.Model) || job.model_name}</Typography>
            </Box>
            <Stack direction="row" spacing={1} alignItems="center">
              <Typography variant="body2" color="text.secondary">Download</Typography>
              {[["md", "Markdown"], ["xlsx", "Excel"], ["json", "JSON"]].map(([f, name]) => <Button key={f} size="small" variant="outlined" href={dl(f)}>{name}</Button>)}
            </Stack>
          </Stack>

          <Stack direction="row" spacing={1.5} sx={{ mt: 2.5 }}>
            <v.icon sx={{ color: v.color, fontSize: 30, mt: "2px" }} />
            <Box sx={{ minWidth: 0 }}>
              <Typography component="div" sx={{ fontSize: FS.figure, fontWeight: 700, lineHeight: 1.25, color: v.color }}>{v.title}</Typography>
              {v.line && (data.verdict !== "conditional" || check.length > 0) && <Typography variant="body2" color="text.secondary">{v.line}</Typography>}
              <Box sx={{ mt: 1.25 }}>
                {check.map((r) => <Typography key={r} variant="body2" sx={{ fontWeight: 600, py: 0.25, overflowWrap: "anywhere" }}>{r}</Typography>)}
                {good.map((r) => <Stack key={r} direction="row" spacing={0.75} alignItems="center" sx={{ py: 0.25 }}>
                  <Check sx={{ fontSize: FS.title, color: "success.main" }} /><Typography variant="body2">{r}</Typography></Stack>)}
                {notes.map((r) => <Typography key={r} variant="body2" color="text.secondary" sx={{ py: 0.25, overflowWrap: "anywhere" }}>{r}</Typography>)}
              </Box>
            </Box>
          </Stack>

          <Box sx={{ display: "grid", gridTemplateColumns: { xs: "1fr", md: "repeat(3, minmax(0, 1fr))" }, columnGap: 5, rowGap: 3, mt: 3 }}>
            <Evidence label={`Speed at ${usersText(goal)}`} value={atGoal ? atGoal.parts[0].replace(" tok/s per GPU", "") : "Not measured"} unit={atGoal && "tok/s per GPU"}
              note={atGoal ? `${atGoal.parts[1]} · ${atGoal.parts[2]}` : undefined} />
            <Evidence label={text(gsm?.dataset) || "Accuracy"} value={text(gsm?.ours) || "Not measured"}
              scale={ours !== null && base !== null ? <Scale value={ours} min={Math.floor(Math.min(ours, base) - 2)} max={Math.min(100, Math.ceil(Math.max(ours, base) + 1))}
                color={text(gsm.result) === "pass" ? C.aqua : C.red} mark={{ at: base, text: `base ${text(gsm.base)}` }} label={`${text(gsm.dataset)} ${text(gsm.ours)}, base ${text(gsm.base)}`} /> : null}
              note={gsm ? `${text(gsm.delta)} vs base · ${text(gsm.result)}` : undefined} />
            <Evidence label="Stability" value={stable ? stable[0].toUpperCase() + stable.slice(1) : "Not run"} note={text(stab.Duration) || undefined} />
          </Box>
        </Box>

        <Section id="speed" title="Speed" sub={perf.Workload ? text(perf.Workload) : undefined}>
          {speed.length > 0 && <SpeedTable rows={speed} goal={goal} />}
          <Pairs items={more.filter(([k]) => k !== "Workload")} />
        </Section>

        <Section id="accuracy" title="Accuracy">
          {bench.length > 0 && (
            <TableContainer><Table size="small" sx={{ mb: 2 }}>
              <TableHead><TableRow><TableCell>Test</TableCell><TableCell align="right">Ours</TableCell><TableCell align="right">Base</TableCell><TableCell align="right">Difference</TableCell><TableCell>Result</TableCell><TableCell>Measured with</TableCell></TableRow></TableHead>
              <TableBody>{bench.map((b, i) => (
                <TableRow key={i}>
                  <TableCell>{text(b.dataset)}</TableCell><TableCell align="right" sx={{ fontWeight: 700 }}>{text(b.ours)}</TableCell><TableCell align="right">{text(b.base)}</TableCell>
                  <TableCell align="right">{text(b.delta)}</TableCell><TableCell sx={{ color: text(b.result) === "pass" ? "success.main" : "error.main", fontWeight: 600 }}>{text(b.result)}</TableCell>
                  <TableCell sx={{ overflowWrap: "anywhere" }}>{text(b.harness)}</TableCell>
                </TableRow>))}</TableBody>
            </Table></TableContainer>)}
          <Pairs items={Object.entries(acc).filter(([k]) => !(k === "Benchmarks" && bench.length))} />
        </Section>

        <Section id="stability" title="Stability"><Pairs items={Object.entries(stab)} /></Section>

        <Section id="setup" title="Setup" sub="Every setting of the validated configuration, and what put it there.">
          {flags.length > 0 && <SetupTable flags={flags} />}
          <Box sx={{ mt: 2.5, ...TWO_COLUMNS, "& > *": { breakInside: "avoid", pb: "5px" } }}>
            {Object.entries(model).map(([k, x]) => <Box key={k}><Pairs items={[[k, x]]} label={170} /></Box>)}
          </Box>
        </Section>

        {data.final_command && (
          <Section id="command" title="Deploy command" sub="The validated configuration, exactly as tested, without the test-only parts (trial folder, datasets, labels). Check the container name, port and GPU numbers for the server you deploy on.">
            <Box sx={{ position: "relative", bgcolor: "action.hover", borderRadius: 1, p: 1.5 }}>
              <Box sx={{ float: "right", ml: 2, mb: 0.5 }}><CopyButton text={data.final_command} variant="contained" /></Box>
              <Box component="code" sx={{ display: "block", fontSize: FS.small, lineHeight: 1.65, whiteSpace: "pre-wrap", overflowWrap: "anywhere" }}><Command text={data.final_command} /></Box>
            </Box>
          </Section>
        )}

        {!!s.test_conditions && (
          <Section id="conditions" title="Test conditions" sub={cond["Measured on"] ? `Measured on ${text(cond["Measured on"])}.` : undefined}>
            {rowsOf(cond.Conditions).length > 0 && <Box sx={{ mb: 2 }}><Conditions rows={conditionRows(rowsOf(cond.Conditions))} /></Box>}
            <Pairs items={Object.entries(cond).filter(([k, x]) => !["Measured on", "Conditions"].includes(k) && !(k === "Trials that differed" && rowsOf(x).length))} />
            {rowsOf(differed).length > 0 && <>
              <Typography variant="body2" sx={{ fontWeight: 700, mb: 0.5 }}>Trials that ran under different conditions</Typography>
              <TableContainer><Table size="small">
                <TableHead><TableRow><TableCell>Trial</TableCell><TableCell>What</TableCell><TableCell>In that trial</TableCell><TableCell>In the final trial</TableCell></TableRow></TableHead>
                <TableBody>{rowsOf(differed).map((r, i) => (
                  <TableRow key={i}>{["trial", "what", "value", "final trial"].map((k) => <TableCell key={k} sx={{ overflowWrap: "anywhere" }}>{text(r[k])}</TableCell>)}</TableRow>))}</TableBody>
              </Table></TableContainer>
            </>}
          </Section>
        )}

        <Section id="checks" title="Checks and problems">
          {problems !== undefined && <Box sx={{ mb: 2.5 }}>
            <Typography variant="body2" sx={{ fontWeight: 700, mb: 0.75 }}>Problems met during the job</Typography>
            <Lines items={Array.isArray(problems) ? problems : [problems]} /></Box>}
          {checklist !== undefined && <Box sx={{ mb: 1 }}>
            <Typography variant="body2" sx={{ fontWeight: 700, mb: 0.75 }}>What the job checked and decided, in order</Typography>
            <Lines items={Array.isArray(checklist) ? checklist : [checklist]} warn={(x) => check.includes(x)} columns /></Box>}
          <Pairs items={Object.entries(tooling).filter(([k]) => k !== "Checklist" && k !== "Issues found & fixes")} />
        </Section>
      </Card>
    </Box>
  );
}

===== FILE: src/ModelEval/components/job/SearchStory.tsx =====
// "What the search tried": one row per area, every idea as a mark on one shared scale (its change against the best
// setup at that moment), and what came of it.
import { Box, Card, CardContent, Tooltip, Typography } from "../../ui/compat";
import { Link as RouterLink } from "../../router";
import type { JobDetail } from "../../api/jobs";
import { C, ChartLegend, ChartTitle, useChartColors, type LegendItem } from "../common/chartKit";
import { pct, searchStory, type Idea } from "./story";
import { FS } from "../../theme/theme";

const NOISE = 2.5;                         // as the search's: a smaller gain does not replace the best
const COLS = "minmax(130px, 190px) 70px minmax(240px, 1.2fr) minmax(0, 1fr)";

export default function SearchStory({ job }: { job: JobDetail }) {
  const c = useChartColors();
  const areas = searchStory(job.trials, job.goal?.metric ?? "tps_per_gpu", job.goal ?? undefined);
  if (!areas.length) return null;
  const lower = { ttft: "TTFT p95", tpot: "TPOT p95" }[job.goal?.metric ?? ""];
  const all = areas.flatMap((a) => a.ideas);
  const changes = all.map((i) => i.change).filter((x): x is number => x !== null);
  // one scale for every row, round to 5%; a far slower idea sits on the left edge (its number is in the tooltip)
  const lo = -Math.min(50, Math.max(5, Math.ceil(-Math.min(0, ...changes) / 5) * 5));
  const hi = Math.max(5, Math.ceil(Math.max(0, ...changes) / 5) * 5);
  const at = (v: number) => ((Math.max(lo, v) - lo) / (hi - lo)) * 100;
  const won = all.filter((i) => i.result === "adopted").length;
  const legend: LegendItem[] = [{ label: "Became the new best", color: C.orange, shape: "dot" }, { label: "Tried, not taken", color: C.blue, shape: "dot" }];
  if (all.some((i) => i.result === "accuracy")) legend.push({ label: "Failed its GSM8K check", color: C.red, shape: "dot" });
  const line = { borderTop: 1, borderColor: "divider" } as const;

  return (
    <Card><CardContent>
      <ChartTitle title="What the search tried"
        sub={`${won} of ${all.length} idea${all.length === 1 ? "" : "s"} replaced the best setup. Each mark is one measured trial, compared with the best setup at that moment; right of 0 is better${lower ? ` (a lower ${lower})` : ""}.`} />
      <ChartLegend items={[...legend, { label: `Measurement noise (under ${NOISE}%)`, color: c.grid }]} />
      <Box sx={{ overflowX: "auto" }}>
        <Box sx={{ display: "grid", gridTemplateColumns: COLS, minWidth: 660, alignItems: "stretch" }}>
          <Head>Area</Head><Head>Trials</Head>
          <Box sx={{ position: "relative", height: 24, mx: 3 }}>
            {[lo, 0, hi].map((v) => (
              <Typography key={v} variant="caption" color="text.secondary" sx={{ position: "absolute", left: `${at(v)}%`, transform: "translateX(-50%)", whiteSpace: "nowrap" }}>
                {v > 0 ? "+" : v < 0 ? "−" : ""}{Math.abs(v)}%
              </Typography>
            ))}
          </Box>
          <Head pad>Outcome</Head>
          {areas.map((a) => {
            const failed = a.ideas.filter((i) => i.result === "failed").length;
            return (
              <Box key={a.key} sx={{ display: "contents" }}>
                <Typography variant="body2" sx={{ ...line, py: 1.25, fontWeight: 600 }}>{a.label}</Typography>
                <Typography variant="body2" color="text.secondary" sx={{ ...line, py: 1.25 }}>{a.ideas.length}</Typography>
                <Box sx={{ ...line, position: "relative", minHeight: 44 }}>
                  <Box sx={{ position: "absolute", inset: 0, mx: 3 }}>
                    <Box sx={{ position: "absolute", top: 0, bottom: 0, left: `${at(-NOISE)}%`, width: `${at(NOISE) - at(-NOISE)}%`, bgcolor: c.grid, opacity: c.dark ? 1 : 0.55 }} />
                    <Box sx={{ position: "absolute", top: 0, bottom: 0, left: `${at(0)}%`, borderLeft: `1px solid ${c.muted}` }} />
                    {a.ideas.filter((i) => i.change !== null).map((i) => <Mark key={i.trial.id} idea={i} left={at(i.change!)} surface={c.surface} />)}
                  </Box>
                </Box>
                <Typography variant="body2" component="div" sx={{ ...line, py: 1.25, pl: 1.5, overflowWrap: "anywhere", fontWeight: a.helped ? 600 : 400, color: a.helped ? "text.primary" : "text.secondary" }}>
                  {a.outcome}
                  {failed > 0 && a.outcome !== "No speed result" && (
                    <Box component="span" sx={{ color: "text.secondary", fontWeight: 400 }}> · {failed} gave no speed result</Box>)}
                </Typography>
              </Box>
            );
          })}
        </Box>
      </Box>
    </CardContent></Card>
  );
}

const Head = ({ children, pad = false }: { children: string; pad?: boolean }) => (
  <Typography variant="caption" color="text.secondary" sx={{ fontWeight: 600, height: 24, pl: pad ? 1.5 : 0 }}>{children}</Typography>
);

function Mark({ idea: i, left, surface }: { idea: Idea; left: number; surface: string }) {
  const color = i.result === "adopted" ? C.orange : i.result === "accuracy" ? C.red : C.blue;
  const size = i.result === "adopted" ? 14 : 11;
  const text = `#${i.trial.number} ${i.label}: ${pct(i.change!)}, ${i.note}`;
  return (
    <Tooltip title={text} arrow>
      <Box component={RouterLink} to={`/trials/${i.trial.id}`} aria-label={text}
        sx={{ position: "absolute", left: `${left}%`, top: "50%", width: size, height: size, borderRadius: "50%", bgcolor: color, border: `2px solid ${surface}`,
              boxSizing: "content-box", transform: "translate(-50%, -50%)", zIndex: i.result === "adopted" ? 1 : 0, fontSize: FS.tiny,
              "&:hover, &:focus-visible": { outline: `2px solid ${color}`, zIndex: 2 } }} />
    </Tooltip>
  );
}

===== FILE: src/ModelEval/components/job/story.ts =====
// The speed search as a story: per area, what was tried, how each idea compared with the best setup at that moment,
// and what the search decided. Only the job's own decisions and measurements; nothing is judged again here.
import type { Trial } from "../../api/jobs";
import { bestSoFarPoints, shortLabel, type Limits } from "../common/BestSoFarChart";
import { signed } from "../common/chartKit";
import { GROUP_LABEL } from "../../utils/format";

export type IdeaResult = "adopted" | "noise" | "behind" | "limits" | "accuracy" | "failed" | "open";
export interface Idea { trial: Trial; label: string; change: number | null; result: IdeaResult; note: string }
export interface Area { key: string; label: string; ideas: Idea[]; outcome: string; helped: boolean }

export const pct = (v: number) => (Math.abs(v) < 0.05 ? "0.0%" : `${signed(v)}%`);

/** Better is positive, for speed and for latency goals alike. */
function gain(v: number, best: number, metric: string): number {
  const d = ((v - best) / Math.abs(best)) * 100;
  return metric === "ttft" || metric === "tpot" ? -d : d;
}

/** Agent ideas are named by the page they came from ("Recipe agent: [Perf] Qwen3 …"), without its address. */
function ideaLabel(t: Trial): string {
  if (t.source !== "agent") return shortLabel(t);
  return t.agent_source?.title || t.agent_source?.kind || "agent idea";
}

export function searchStory(trials: Trial[], metric: string, limits?: Limits): Area[] {
  const points = new Map(bestSoFarPoints(trials, metric, limits).map((p) => [p.n, p]));
  const areas = new Map<string, Idea[]>();
  for (const t of trials) {
    if (t.phase !== "B" || t.search_group === "start") continue;
    const p = points.get(t.number);
    // the search's own figure when it wrote one (a close call is judged by the mean of two runs), else measured
    const said = /(?:^|; )\+([0-9.]+)%/.exec(t.planner_reason ?? "");
    const change = p && p.prevRecord !== null ? (said ? Number(said[1]) : gain(p.value, p.prevRecord, metric)) : null;
    const result: IdeaResult = ["running", "pending"].includes(t.status) ? "open"
      : !p ? "failed" : t.status === "fail" ? "accuracy" : p.recordSet ? "adopted"
      : p.outside ? "limits" : change !== null && change > 0 ? "noise" : "behind";
    const note = { adopted: p?.note && /within your limits/.test(p.note) ? "new best: the first within your limits" : "became the new best",
      noise: "better, but within measurement noise", behind: "not better", limits: `over your limits: ${p?.outside}`,
      accuracy: "failed its GSM8K check", failed: t.status === "skipped" ? "skipped" : t.failure_reason || "gave no speed result",
      open: "running now" }[result];
    const g = t.source === "agent" ? "agent" : (t.search_group ?? "").startsWith("speculative") ? "speculative" : t.search_group ?? "other";
    areas.set(g, [...(areas.get(g) ?? []), { trial: t, label: ideaLabel(t), change, result, note }]);
  }
  return [...areas].map(([key, ideas]) => ({
    key, label: key === "agent" ? "Recipe agent ideas" : GROUP_LABEL[key] ?? "Other", ideas,
    helped: ideas.some((i) => i.result === "adopted"), outcome: outcomeOf(ideas),
  }));
}

function outcomeOf(ideas: Idea[]): string {
  const won = ideas.filter((i) => i.result === "adopted");
  if (won.length)
    return won.map((i) => (/within your limits/.test(i.note) ? `${i.label}: the first within your limits`
      : `${i.label}${i.change !== null ? `: ${pct(i.change)}` : ""}`)).join(" · ");
  if (ideas.every((i) => i.result === "open")) return "Running now";
  const measured = ideas.filter((i) => i.change !== null && ["noise", "behind"].includes(i.result));
  if (!measured.length) {
    const left = ideas.filter((i) => i.result !== "open");
    if (left.every((i) => i.result === "limits")) return "Over your limits";
    if (left.every((i) => i.result === "accuracy")) return "Failed the GSM8K check";
    if (left.every((i) => i.result === "failed")) return "No speed result";
    return "None could replace the best";
  }
  const top = measured.reduce((a, b) => (b.change! > a.change! ? b : a));
  return `None better. Closest: ${pct(top.change!)}${top.result === "noise" ? ", within measurement noise" : ""}`;
}

===== FILE: src/ModelEval/components/job/verdictReasons.ts =====
// Verdict reasons that only say something went well, and notes about the search, never need action.
export const GOOD_REASONS = new Set(["Accuracy within the tolerance", "Stability test passed", "All tooling checks passed"]);
export const isNote = (r: string) => r.startsWith("Note: ");
export const toCheck = (reasons: string[] | null | undefined) => (reasons ?? []).filter((r) => !GOOD_REASONS.has(r) && !isNote(r));

===== FILE: src/ModelEval/components/layout/AttentionBell.tsx =====
// The bell in the top bar: what needs a person right now (a stuck job, a broken server, idle GPUs, changes waiting),
// counted on the icon and listed when clicked, on every page.
import { useState } from "react";
import { Link as RouterLink } from "../../router";
import { useQuery } from "@tanstack/react-query";
import { Badge, Box, IconButton, Link, Popover, Stack, Tooltip, Typography } from "../../ui/compat";
import { NotificationsNone as NotificationsNoneOutlined, NotificationsActive as NotificationsActiveOutlined, CheckCircleOutline } from "../../ui/compat-icons";
import { jobsApi } from "../../api/endpoints/jobs";
import { profilesApi } from "../../api/endpoints/profiles";
import { recipesApi } from "../../api/endpoints/recipes";
import { serversApi } from "../../api/endpoints/servers";
import { settingsApi } from "../../api/endpoints/settings";
import type { Job } from "../../api/jobs";
import type { Server } from "../../api/types";
import type { ProfileSummary } from "../../api/profiles";
import { isStale } from "../common/StaleJobWarning";
import { allowedSet, viewOf } from "../common/GpuTiles";
import { LOW_DISK_TB } from "../dashboard/ServerBand";
import { duration } from "../../utils/format";
import { FS } from "../../theme/theme";

const DAY_MS = 24 * 3600_000;
const IDLE_ALERT_MIN = 60;

export interface Attention { key: string; text: string; to: string; kind?: string; server?: string; since?: string }

// Most serious first: a broken server or a stuck job before a reminder.
const RANK = ["bad", "stale", "end", "disk", "idle", "old", "prof", "drafts"];

/** Everything that needs a person, one line each. Empty when all is well. */
export function attentionItems(jobs: Job[], servers: Server[], drafts: number, everyMin: number, now: number,
  profiles: ProfileSummary[] = []): Attention[] {
  const out: Attention[] = [];
  for (const j of jobs) {
    if (isStale(j)) out.push({ key: `stale${j.id}`, to: `/jobs/${j.id}`,
      kind: "stale", text: `Job #${j.id} ${j.model_name}: no sign of life for ${duration(j.heartbeat_at)}, it may be stuck` });
    if (["alerted", "failed"].includes(j.status) && j.finished_at && now - Date.parse(j.finished_at) < DAY_MS)
      out.push({ key: `end${j.id}`, to: `/jobs/${j.id}`, kind: "end",
        text: `Job #${j.id} ${j.model_name} ended ${j.status === "alerted" ? "Alerted" : "Failed"} ${duration(j.finished_at)} ago` });
  }
  for (const s of servers) {
    if (s.role === "disabled" || s.enabled === false) continue;
    const c = s.last_check;
    if (c && !c.ok) out.push({ key: `bad${s.id}`, to: "/settings", kind: "bad", text: `${s.name}: ${c.errors?.[0] ?? "needs attention"}` });
    // a download machine is only checked when someone clicks Test connection: an old check there is normal
    if (s.role !== "download" && s.last_check_at && now - Date.parse(s.last_check_at) > Math.max(3 * everyMin, 15) * 60_000)
      out.push({ key: `old${s.id}`, to: "/settings", kind: "old", server: s.name, since: s.last_check_at,
        text: `${s.name}: not checked for ${duration(s.last_check_at)}` });
    if (c?.disk && c.disk.free_tb < LOW_DISK_TB)
      out.push({ key: `disk${s.id}`, to: "/settings", kind: "disk", text: `${s.name}: only ${Math.round(c.disk.free_tb * 1000)} GB disk free` });
    // idle GPUs only count where jobs could use them: on test servers, and not on GPUs the server keeps away
    // from jobs (another team's server on them is not ours to act on)
    if (c && s.role === "test") {
      const idle = (c.gpus ?? []).map((g) => viewOf(g, s.running_trials ?? [], allowedSet(s.allowed_gpus), c.gpu_memory_gb, now))
        .filter((v) => v.forJobs && v.state === "idle" && v.g.idle_since
          && now - Date.parse(v.g.idle_since) >= IDLE_ALERT_MIN * 60_000);
      if (idle.length) {
        const gb = Math.round(idle.reduce((a, v) => a + (v.g.memory_used_gb ?? 0), 0));
        out.push({ key: `idle${s.id}`, to: "/", kind: "idle", text: `${s.name} GPU ${idle.map((v) => v.g.index).join(", ")}: `
          + `idle for over ${IDLE_ALERT_MIN} min while holding ${gb} GiB` });
      }
    }
  }
  if (drafts) out.push({ key: "drafts", to: "/recipes", kind: "drafts", text: `${drafts} recipe${drafts === 1 ? "" : "s"} waiting for approval` });
  for (const p of profiles) {
    if (p.pending) out.push({ key: `prof${p.name}`, to: `/models?p=${encodeURIComponent(p.name)}`, kind: "prof",
      text: `${p.display_name}: ${p.pending} profile change${p.pending === 1 ? "" : "s"} waiting for Accept or Keep current` });
  }
  return tidy(out);
}

/** Same kind on several servers or profiles becomes one line; then most serious first. */
export function tidy(items: Attention[]): Attention[] {
  const old = items.filter((i) => i.kind === "old");
  const prof = items.filter((i) => i.kind === "prof");
  const rest = items.filter((i) => !(old.length > 1 && i.kind === "old") && !(prof.length > 1 && i.kind === "prof"));
  if (old.length > 1) {
    const oldest = old.map((i) => i.since!).sort()[0];
    rest.push({ key: "old", kind: "old", to: "/settings",
      text: `${old.length} servers not checked recently, the longest for ${duration(oldest)} (${old.map((i) => i.server).join(", ")})` });
  }
  if (prof.length > 1) {
    rest.push({ key: "prof", kind: "prof", to: "/models",
      text: `${prof.length} model profiles have changes waiting for Accept or Keep current` });
  }
  const rank = (i: Attention) => { const r = RANK.indexOf(i.kind ?? ""); return r < 0 ? RANK.length : r; };
  return rest.map((i, n) => ({ i, n })).sort((a, b) => rank(a.i) - rank(b.i) || a.n - b.n).map((x) => x.i);
}

/** The things that need a person, from the same queries the Dashboard reads (shared cache, no extra load there).
 *  `known` is false while jobs or servers have not loaded: an empty list then is not "all good". */
export function useAttention(): { items: Attention[]; known: boolean } {
  const { data: jobs } = useQuery({ queryKey: ["jobs", "all"], queryFn: () => jobsApi.list({ status: "all" }), refetchInterval: 10_000 });
  const { data: servers } = useQuery({ queryKey: ["servers"], queryFn: () => serversApi.list(), refetchInterval: 30_000 });
  const { data: checks } = useQuery({ queryKey: ["settings", "server_checks"], queryFn: () => settingsApi.section("server_checks") });
  const { data: recipes } = useQuery({ queryKey: ["recipes"], queryFn: () => recipesApi.list(), refetchInterval: 300_000 });
  const { data: profiles } = useQuery({ queryKey: ["profiles"], queryFn: () => profilesApi.list(), refetchInterval: 300_000 });
  const items = attentionItems(jobs ?? [], servers ?? [], (recipes ?? []).filter((r) => r.status === "draft").length,
    Number(checks?.check_every_minutes ?? 2), Date.now(), profiles?.profiles ?? []);
  return { items, known: jobs !== undefined && servers !== undefined };
}

export default function AttentionBell() {
  const { items, known } = useAttention();
  const [anchor, setAnchor] = useState<HTMLElement | null>(null);
  const serious = items.some((i) => i.kind === "bad" || i.kind === "stale");
  const n = items.length;
  const label = !known ? "Notifications" : n ? `${n} thing${n === 1 ? " needs" : "s need"} you` : "Nothing needs you";
  return (
    <>
      <Tooltip title={label}>
        <IconButton aria-label={label} onClick={(e) => setAnchor(e.currentTarget)}>
          <Badge badgeContent={n} color={serious ? "error" : "warning"} max={99}>
            {n ? <NotificationsActiveOutlined /> : <NotificationsNoneOutlined />}
          </Badge>
        </IconButton>
      </Tooltip>
      <Popover open={!!anchor} anchorEl={anchor} onClose={() => setAnchor(null)}
               anchorOrigin={{ vertical: "bottom", horizontal: "right" }} transformOrigin={{ vertical: "top", horizontal: "right" }}
               slotProps={{ paper: { sx: { width: 420, maxWidth: "calc(100vw - 32px)", maxHeight: "70vh", overflowY: "auto" } } }}>
        <Typography variant="body2" sx={{ fontWeight: 700, fontSize: FS.body, px: 2, pt: 1.5, pb: 1 }}>{known ? label : "Loading…"}</Typography>
        {known && !n && (
          <Stack direction="row" spacing={0.75} alignItems="center" sx={{ px: 2, pb: 1.75, color: "success.main" }}>
            <CheckCircleOutline sx={{ fontSize: FS.title }} />
            <Typography variant="body2">All good right now.</Typography>
          </Stack>
        )}
        {items.map((i) => (
          <Link key={i.key} component={RouterLink} to={i.to} underline="none" color="inherit" onClick={() => setAnchor(null)}
                sx={{ display: "flex", gap: 1.25, alignItems: "baseline", px: 2, py: 1, borderTop: 1, borderColor: "divider",
                      "&:hover": { bgcolor: "action.hover" } }}>
            <Box component="span" sx={{ width: 8, height: 8, borderRadius: "50%", flexShrink: 0, transform: "translateY(-1px)",
                  bgcolor: i.kind === "bad" || i.kind === "stale" ? "error.main" : "warning.main" }} />
            <Typography variant="body2" sx={{ flex: 1, minWidth: 0, overflowWrap: "break-word" }}>{i.text}</Typography>
            <Typography variant="body2" color="primary" sx={{ flexShrink: 0 }}>Open</Typography>
          </Link>
        ))}
      </Popover>
    </>
  );
}

===== FILE: src/ModelEval/components/layout/Logo.tsx =====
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

===== FILE: src/ModelEval/components/layout/ModelEvalLayout.tsx =====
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
        {!phone && <span className="ph-logo"><LogoMark size={52} animated={false} /></span>}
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

===== FILE: src/ModelEval/components/layout/ModelEvalNav.module.scss =====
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

===== FILE: src/ModelEval/components/layout/ModelEvalNav.tsx =====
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

===== FILE: src/ModelEval/components/layout/ThemeToggle.tsx =====
// Sun / moon switch for light and dark mode in SemcoEval's sidebar (styles in styles/toggle.scss).
import { MoonIcon, SunIcon } from "../../ui/icons";
import { useTheme } from "../../theme/theme";
import "../../styles/toggle.scss";

export default function ThemeToggle() {
  const [theme, toggle] = useTheme();
  const dark = theme === "dark";
  const label = dark ? "Switch to light mode" : "Switch to dark mode";
  return (
    <button type="button" className={`me-theme-toggle${dark ? " is-dark" : ""}`} onClick={toggle} title={label} aria-label={label}>
      <span className="me-tt-knob">
        <SunIcon size={14} className="me-tt-sun" />
        <MoonIcon size={14} className="me-tt-moon" />
      </span>
    </button>
  );
}

===== FILE: src/ModelEval/components/layout/nav.tsx =====
// The pages of Model Eval, in menu order: used by the "Model Eval" group in SemcoEval's sidebar (ModelEvalNav.tsx) and by
// the menu on phones (ModelEvalLayout.tsx). `also` lists other paths that belong to the same page.
import type { ReactNode } from "react";
import {
  AddCircleIcon, BookIcon, CloudDownloadIcon, CompareIcon, DashboardIcon, DocumentIcon, ExploreIcon, InsightsIcon, ListIcon, SettingsIcon,
} from "../../ui/icons";

export type NavItem = { to: string; label: string; icon: (s: number) => ReactNode; also?: string[] };
export const NAV: { group: string; items: NavItem[] }[] = [
  { group: "Overview", items: [{ to: "/", label: "Dashboard", icon: (s) => <DashboardIcon size={s} /> }] },
  {
    group: "Evaluate",
    items: [
      { to: "/submit", label: "Submit job", icon: (s) => <AddCircleIcon size={s} /> },
      { to: "/jobs", label: "Jobs", icon: (s) => <ListIcon size={s} /> },
      { to: "/compare", label: "Compare jobs", icon: (s) => <CompareIcon size={s} /> },
      { to: "/explorer", label: "Trial explorer", icon: (s) => <ExploreIcon size={s} /> },
    ],
  },
  {
    group: "Insights",
    items: [
      { to: "/metrics", label: "Metrics", icon: (s) => <InsightsIcon size={s} /> },
      { to: "/reports", label: "Reports", icon: (s) => <DocumentIcon size={s} /> },
      { to: "/models", label: "Models", icon: (s) => <BookIcon size={s} />, also: ["/recipes", "/known-issues", "/what-helped"] },
      { to: "/downloads", label: "Model downloads", icon: (s) => <CloudDownloadIcon size={s} /> },
    ],
  },
  { group: "Admin", items: [{ to: "/settings", label: "Settings", icon: (s) => <SettingsIcon size={s} /> }] },
];

/** Is this the menu line of the page at `path`? */
export const isAt = (it: NavItem, path: string) =>
  it.to === "/" ? path === "/" : [it.to, ...(it.also ?? [])].some((p) => path === p || path.startsWith(`${p}/`));

===== FILE: src/ModelEval/config.ts =====
// The two places where Model Eval is attached to SemcoEval.

/** Where its pages live (the route in routes/AppRoutes.tsx). */
export const MODEL_EVAL_BASE = "/app/model-eval";

/** Where its backend answers. SemcoEval's own backend already uses /api, so Model Eval has its own prefix; the dev
 *  server (vite.config.ts) and nginx forward it to the /api of the Model Eval backend. Set VITE_MODEL_EVAL_API_URL to change it. */
export const API_BASE: string = (import.meta.env.VITE_MODEL_EVAL_API_URL as string | undefined) || "/model-eval-api";

/** Sent on `window` when the Model Eval session is over: queryClient.ts then forgets what was loaded. */
export const SIGNED_OUT = "model-eval:signed-out";

===== FILE: src/ModelEval/hooks/useAuth.ts =====
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { ApiError } from "../../api/axiosInstance1";
import { authApi } from "../api/endpoints/auth";
import { signedOut } from "../queryClient";
import type { User } from "../api/types";

export function useMe() {
  return useQuery<User | null>({
    queryKey: ["me"],
    queryFn: async () => {
      try {
        return await authApi.me();
      } catch (e) {
        if (e instanceof ApiError && e.status === 401) return null;
        throw e;
      }
    },
    staleTime: 60_000,
  });
}

export function useLogin() {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: (body: { username: string; password: string }) => authApi.login(body),
    onSuccess: (user) => {
      signedOut();                         // nothing of an earlier user stays
      qc.setQueryData(["me"], user);
    },
  });
}

export function useLogout() {
  return useMutation({ mutationFn: authApi.logout, onSuccess: signedOut });
}

===== FILE: src/ModelEval/index.tsx =====
// Model Eval inside SemcoEval: its data cache, its time zone and its styles around its pages (App.tsx).
import { useEffect, useState } from "react";
import { QueryClientProvider } from "@tanstack/react-query";
import App from "./App";
import { healthApi } from "./api/endpoints/health";
import { queryClient } from "./queryClient";
import { setTimeZone } from "./utils/format";
import { Loading } from "./ui";
import "./styles/index.scss";

// After an update, a tab that was open before still asks for the old version's page files, which are gone: reload
// once to get the new version. Once a minute at most, so a file that is really missing cannot loop.
window.addEventListener("vite:preloadError", (e) => {
  const key = "reloaded-for-update";
  try {
    if (Date.now() - Number(sessionStorage.getItem(key) ?? 0) < 60_000) return;
    sessionStorage.setItem(key, String(Date.now()));
  } catch { return; }          // no storage: the page's own error box offers a reload
  e.preventDefault();
  window.location.reload();
});

// times are shown in the servers' zone: ask the backend which one before the first page (default Asia/Seoul;
// never wait more than 2 s, and go on if the call fails). Asked once.
let zone: Promise<void> | null = null;
let zoneReady = false;
function loadTimeZone(): Promise<void> {
  zone ??= healthApi.get()
    .then((h) => setTimeZone(h?.time_zone))
    .catch(() => { /* keep the default */ })
    .finally(() => { zoneReady = true; });
  return zone;
}

export default function ModelEval() {
  const [ready, setReady] = useState(zoneReady);
  useEffect(() => {
    let on = true;
    void loadTimeZone().then(() => { if (on) setReady(true); });
    return () => { on = false; };
  }, []);
  return (
    <div id="model-eval">
      {ready ? <QueryClientProvider client={queryClient}><App /></QueryClientProvider> : <Loading full />}
    </div>
  );
}

===== FILE: src/ModelEval/pages/Compare/CompareJobsPage.tsx =====
// Jobs side by side: each job's best setup, measured at the same number of users, with what differs between them.
// The first job is the reference; the others say how far they are from it.
import { useState } from "react";
import { Link as RouterLink, useSearchParams } from "../../router";
import { useQueries, useQuery } from "@tanstack/react-query";
import {
  Alert, Autocomplete, Box, Button, Card, CardContent, CircularProgress, FormControlLabel, IconButton, Link, Stack,
  Switch, Table, TableBody, TableCell, TableContainer, TableHead, TableRow, TextField, ToggleButton, ToggleButtonGroup, Typography,
} from "../../ui/compat";
import { Close } from "../../ui/compat-icons";
import { jobsApi } from "../../api/endpoints/jobs";
import { trialsApi } from "../../api/endpoints/trials";
import type { Job, JobDetail, TrialDetail } from "../../api/jobs";
import { StatusChip, VerdictChip } from "../../components/common/Chips";
import UsersChart, { type CurveKey } from "../../components/common/UsersChart";
import { CATEGORICAL, ChartLegend, ChartTitle, pctChange, signed } from "../../components/common/chartKit";
import { accPct, dateOnly, goalText, ms, num, ppCheck, usersText, workloadText } from "../../utils/format";
import { DISPLAY, FS, MONO } from "../../theme/theme";

const MOST = 4;
const NOISE = 2.5;                       // as the speed search: a smaller difference is within measurement noise
const comparable = (j: Job) => j.kind !== "ai_perf" && !!j.best;
type Col = { job: JobDetail; trial: TrialDetail };

export default function CompareJobsPage() {
  const [params, setParams] = useSearchParams();
  const ids = [...new Set((params.get("jobs") ?? "").split(",").map(Number).filter((n) => Number.isInteger(n) && n > 0))].slice(0, MOST);
  const setIds = (v: number[]) => setParams(v.length ? { jobs: v.join(",") } : {}, { replace: true });
  const { data: all, error: listError } = useQuery({ queryKey: ["jobs", "all", "all"], queryFn: () => jobsApi.list({ status: "all" }) });
  const jobs = useQueries({ queries: ids.map((id) => ({ queryKey: ["job", id], queryFn: () => jobsApi.get(id), retry: false })) });
  const bestId = (j: JobDetail | undefined) => j?.trials.find((t) => t.number === j.best?.trial_number)?.id;
  const trials = useQueries({ queries: jobs.map((q) => ({
    queryKey: ["trial", bestId(q.data)], queryFn: () => trialsApi.get(bestId(q.data)!), enabled: !!bestId(q.data), retry: false })) });

  const cols: Col[] = ids.flatMap((_, i) => (jobs[i].data && trials[i].data ? [{ job: jobs[i].data!, trial: trials[i].data! }] : []));
  const missing = ids.filter((_, i) => jobs[i].isError || (jobs[i].data && !bestId(jobs[i].data)) || trials[i].isError);
  const loading = jobs.some((q) => q.isLoading) || trials.some((q) => q.isLoading);
  const options = (all ?? []).filter((j) => comparable(j) && !ids.includes(j.id));

  return (
    <Box>
      <Stack direction="row" spacing={2} alignItems="center" sx={{ mb: 2, flexWrap: "wrap", rowGap: 1 }}>
        <Autocomplete options={options} value={null} blurOnSelect clearOnBlur key={ids.join()} disabled={ids.length >= MOST}
          sx={{ width: 460, maxWidth: "100%" }} getOptionLabel={(j) => `#${j.id} · ${j.model_name}`} isOptionEqualToValue={(a, b) => a.id === b.id}
          onChange={(_, j) => j && setIds([...ids, j.id])}
          renderOption={(props, j) => (
            <Box component="li" {...props} key={j.id}>
              <Box sx={{ minWidth: 0 }}>
                <Typography variant="body2" sx={{ fontWeight: 600, overflowWrap: "anywhere" }}>#{j.id} · {j.model_name}</Typography>
                <Typography variant="caption" color="text.secondary">{dateOnly(j.finished_at ?? j.created_at)} · {goalText(j.goal)} · {num(j.best!.tps_per_gpu)} tok/s per GPU</Typography>
              </Box>
            </Box>)}
          renderInput={(p) => <TextField {...p} label={ids.length >= MOST ? `${MOST} jobs is the most at once` : ids.length ? "Add a job" : "Choose the first job"} />} />
        <Typography variant="body2" color="text.secondary">Each job is shown by its best setup. The first job is the reference.</Typography>
      </Stack>
      {listError && <Alert severity="error" sx={{ mb: 2 }}>{(listError as Error).message}</Alert>}
      {missing.length > 0 && !loading && (
        <Alert severity="warning" sx={{ mb: 2 }} action={<Button color="inherit" size="small" onClick={() => setIds(ids.filter((i) => !missing.includes(i)))}>Remove</Button>}>
          Nothing to compare for job {missing.map((i) => `#${i}`).join(", ")}: it does not exist, or no setup passed its speed test.
        </Alert>)}
      {loading && <CircularProgress />}
      {!loading && cols.length < 2 && (
        <Card><CardContent sx={{ textAlign: "center", py: 6 }}>
          <Typography sx={{ fontWeight: 700 }}>{cols.length ? `Add a job to compare with #${cols[0].job.id}` : "Compare finished jobs side by side"}</Typography>
          <Typography variant="body2" color="text.secondary" sx={{ mt: 0.5 }}>For example two versions of a model, or the same model on 4 and on 2 GPUs.</Typography>
        </CardContent></Card>)}
      {!loading && cols.length >= 2 && <Result cols={cols} onRemove={(id) => setIds(ids.filter((i) => i !== id))} onFirst={(id) => setIds([id, ...ids.filter((i) => i !== id)])} />}
    </Box>
  );
}

const prompts = (c: Col) => c.trial.conditions?.find((r) => r.group === "Speed test" && r.label === "Prompts")?.value;
const p95 = (s: { p95?: number } | null | undefined) => s?.p95 ?? null;

function Result({ cols, onRemove, onFirst }: { cols: Col[]; onRemove: (id: number) => void; onFirst: (id: number) => void }) {
  const [picked, setPicked] = useState<number | null>(null);
  const [onlyDiff, setOnlyDiff] = useState(true);
  const counts = cols.map((c) => c.trial.benches.map((b) => b.concurrency));
  const shared = counts[0].filter((n) => counts.every((c) => c.includes(n))).sort((a, b) => a - b);
  const goal = cols[0].job.goal?.concurrency || 64;
  const users = picked !== null && shared.includes(picked) ? picked : shared.includes(goal) ? goal : shared[shared.length - 1] ?? null;
  const bench = (c: Col) => c.trial.benches.find((b) => b.concurrency === users);
  const series = cols.map((c) => ({ name: `#${c.job.id}`, what: c.job.model_name, points: c.trial.benches.map((b) => ({
    concurrency: b.concurrency, tps_per_gpu: b.tps_per_gpu, ttft_p95_ms: p95(b.ttft_ms), tpot_p95_ms: p95(b.tpot_ms) })).sort((a, b) => a.concurrency - b.concurrency) }));

  // what makes the numbers not like for like, said before anyone reads them
  const differ = (f: (c: Col) => unknown) => new Set(cols.map((c) => JSON.stringify(f(c) ?? null))).size > 1;
  const warnings = [
    differ((c) => c.job.workload ?? "random-8k-1k") && `the request lengths differ (${cols.map((c) => `#${c.job.id}: ${workloadText(c.job.workload)}`).join("; ")}), so the speeds are not comparable`,
    // only prompts that were recorded: an older trial that did not say is not "different"
    new Set(cols.map(prompts).filter(Boolean)).size > 1 && "their speed tests sent different kinds of prompts, so the speeds are not comparable",
    differ((c) => c.job.server_name) && "they ran on different servers",
    differ((c) => bench(c)?.num_gpus) && `they use different numbers of GPUs, so ${users} users in total is a different load on each GPU`,
    differ((c) => c.job.base_accuracy) && "their base accuracies differ, so compare the GSM8K scores, not the differences from base",
    differ((c) => c.job.best?.accuracy_mode) && "some GSM8K scores are from a quick check, not the full test",
  ].filter((x): x is string => !!x);

  const speedRows: [string, (c: Col) => number | null | undefined, (v: number) => string, boolean][] = [
    ["tok/s per GPU", (c) => bench(c)?.tps_per_gpu, (v) => num(v), true],
    ["tok/s, all GPUs", (c) => bench(c)?.tps_total, (v) => num(v), true],
    ["TTFT p95", (c) => p95(bench(c)?.ttft_ms), ms, false],
    ["TPOT p95", (c) => p95(bench(c)?.tpot_ms), ms, false],
  ];
  const charts: [CurveKey, string, string][] = [["tps_per_gpu", "Speed", "tok/s per GPU, higher is better"],
    ["ttft_p95_ms", "Time to first token", "p95 in ms, lower is better"], ["tpot_p95_ms", "Time per output token", "p95 in ms, lower is better"]];

  const keys = [...new Set(cols.flatMap((c) => Object.keys(c.job.best!.config)))].sort();
  const setting = (c: Col, k: string) => c.job.best!.config[k];
  const configRows = keys.map((k) => ({ label: k, values: cols.map((c) => (setting(c, k) === undefined || setting(c, k) === null ? null : String(setting(c, k)))), mono: true }));
  // the recorded test conditions, line by line; the server's own settings are the table above in other words
  const conditionKeys = [...new Map(cols.flatMap((c) => c.trial.conditions ?? []).filter((r) => !/^Settings SGLang/.test(r.group)).map((r) => [`${r.group}\n${r.label}`, r])).values()];
  const conditionRows = conditionKeys.map((r) => ({ group: r.group, label: r.label, mono: false,
    values: cols.map((c) => c.trial.conditions?.find((x) => x.group === r.group && x.label === r.label)?.value ?? null) }));

  const headCell = { verticalAlign: "top", minWidth: 190, whiteSpace: "normal", textTransform: "none", letterSpacing: 0, fontSize: FS.control } as const;
  return (
    <Stack spacing={2}>
      {warnings.length > 0 && <Alert severity="warning"><b>Not like for like:</b> {warnings.join("; ")}.</Alert>}
      <Card>
        <Stack direction="row" alignItems="center" spacing={1.5} sx={{ px: 2, pt: 2, flexWrap: "wrap", rowGap: 1 }}>
          <Typography sx={{ fontWeight: 700, flex: 1 }}>Results</Typography>
          {shared.length > 1 && <>
            <Typography variant="body2" color="text.secondary">Speed measured with</Typography>
            <ToggleButtonGroup size="small" exclusive value={users} onChange={(_, v) => v && setPicked(v)} aria-label="Number of users">
              {shared.map((n) => <ToggleButton key={n} value={n}>{usersText(n)}</ToggleButton>)}
            </ToggleButtonGroup></>}
        </Stack>
        <TableContainer>
          <Table size="small" sx={{ mt: 1 }}>
            <TableHead><TableRow>
              <TableCell sx={{ width: 150 }} />
              {cols.map((c, i) => (
                <TableCell key={c.job.id} sx={headCell}>
                  <Stack direction="row" alignItems="flex-start" spacing={1}>
                    <Box sx={{ width: 10, height: 10, mt: 0.6, borderRadius: "50%", flexShrink: 0, bgcolor: CATEGORICAL[i] }} />
                    <Box sx={{ flex: 1, minWidth: 0 }}>
                      <Link component={RouterLink} to={`/jobs/${c.job.id}`} sx={{ fontSize: FS.body, fontWeight: 700, overflowWrap: "anywhere" }}>#{c.job.id} · {c.job.model_name}</Link>
                      <Typography variant="caption" color="text.secondary" component="div">{dateOnly(c.job.finished_at ?? c.job.created_at)} · trial {c.job.best!.trial_number}</Typography>
                      {i === 0 ? <Typography variant="caption" component="div" sx={{ fontWeight: 600 }}>Reference</Typography>
                        : <Link component="button" type="button" variant="caption" onClick={() => onFirst(c.job.id)}>Make reference</Link>}
                    </Box>
                    <IconButton size="small" aria-label={`Remove job ${c.job.id}`} onClick={() => onRemove(c.job.id)}><Close sx={{ fontSize: FS.title }} /></IconButton>
                  </Stack>
                </TableCell>))}
            </TableRow></TableHead>
            <TableBody>
              <TableRow><TableCell>Verdict</TableCell>{cols.map((c) => <TableCell key={c.job.id}>{c.job.verdict ? <VerdictChip verdict={c.job.verdict} /> : <StatusChip status={c.job.status} />}</TableCell>)}</TableRow>
              {users === null ? (
                <TableRow><TableCell>Speed</TableCell><TableCell colSpan={cols.length}>These jobs were not measured at any common number of users.</TableCell></TableRow>
              ) : speedRows.map(([label, f, show, higher], r) => {
                const vals = cols.map((c) => f(c) ?? null);
                const ref = vals[0];
                return (
                  <TableRow key={label}>
                    <TableCell sx={{ fontWeight: r === 0 ? 700 : 400 }}>{label}</TableCell>
                    {vals.map((v, i) => {
                      const d = i > 0 && v !== null && ref ? pctChange(v, ref) : null;
                      const good = d !== null && (higher ? d > 0 : d < 0);
                      return (
                        <TableCell key={cols[i].job.id}>
                          <Box component="span" sx={{ fontWeight: r === 0 ? 600 : 400, fontSize: r === 0 ? FS.stat : FS.body, fontFamily: r === 0 ? DISPLAY : undefined }}>{v === null ? "—" : show(v)}</Box>
                          {d !== null && <Box component="span" title={Math.abs(d) <= NOISE ? `Under ${NOISE}%: within measurement noise` : undefined}
                            sx={{ ml: 1, color: Math.abs(d) <= NOISE ? "text.secondary" : good ? "success.main" : "error.main" }}>
                            {Math.abs(d) < 0.05 ? "same" : `${signed(d)}%`}{Math.abs(d) >= 0.05 && Math.abs(d) <= NOISE ? " (noise)" : ""}</Box>}
                        </TableCell>);
                    })}
                  </TableRow>);
              })}
              <TableRow><TableCell>GPUs used</TableCell>{cols.map((c) => <TableCell key={c.job.id}>{bench(c)?.num_gpus ?? c.trial.benches[0]?.num_gpus ?? "—"}</TableCell>)}</TableRow>
              <TableRow><TableCell>GSM8K</TableCell>{cols.map((c) => {
                const b = c.job.best!;
                return <TableCell key={c.job.id}><b>{accPct(b.accuracy) || "not checked"}</b>
                  {b.accuracy_delta_pp !== null && <Box component="span" sx={{ ml: 1, color: "text.secondary" }}>{ppCheck(b.accuracy_delta_pp, b.accuracy_mode)} vs base {accPct(c.job.base_accuracy)}</Box>}</TableCell>;
              })}</TableRow>
              <TableRow><TableCell>Goal</TableCell>{cols.map((c) => <TableCell key={c.job.id}>{goalText(c.job.goal)}</TableCell>)}</TableRow>
              <TableRow><TableCell>Image</TableCell>{cols.map((c) => <TableCell key={c.job.id} sx={{ overflowWrap: "anywhere" }}>{c.job.image ?? "default"}</TableCell>)}</TableRow>
            </TableBody>
          </Table>
        </TableContainer>
      </Card>
      <Box sx={{ display: "grid", gap: 2, gridTemplateColumns: { xs: "minmax(0, 1fr)", md: "repeat(3, minmax(0, 1fr))" } }}>
        {charts.map(([k, title, sub]) => (
          <Card key={k}><CardContent>
            <ChartTitle title={title} sub={sub} />
            <ChartLegend items={cols.map((c, i) => ({ label: `#${c.job.id}`, color: CATEGORICAL[i] }))} />
            <UsersChart series={series} metric={k} />
          </CardContent></Card>))}
      </Box>
      <Card>
        <Stack direction="row" alignItems="center" sx={{ px: 2, pt: 1.5 }}>
          <Typography sx={{ fontWeight: 700, flex: 1 }}>{onlyDiff ? "What differs" : "All settings and conditions"}</Typography>
          <FormControlLabel control={<Switch size="small" checked={onlyDiff} onChange={(e) => setOnlyDiff(e.target.checked)} />}
            label={<Typography variant="body2">Only differences</Typography>} />
        </Stack>
        <DiffTable cols={cols} onlyDiff={onlyDiff} sections={[{ title: "Settings", rows: configRows },
          ...[...new Set(conditionRows.map((r) => r.group))].map((g) => ({ title: g, rows: conditionRows.filter((r) => r.group === g) }))]} />
      </Card>
    </Stack>
  );
}

interface DiffRow { label: string; values: (string | null)[]; mono: boolean }

function DiffTable({ cols, sections, onlyDiff }: { cols: Col[]; sections: { title: string; rows: DiffRow[] }[]; onlyDiff: boolean }) {
  const differs = (r: DiffRow) => new Set(r.values).size > 1;
  const shown = sections.map((s) => ({ ...s, rows: onlyDiff ? s.rows.filter(differs) : s.rows })).filter((s) => s.rows.length);
  const same = sections.flatMap((s) => s.rows).filter((r) => !differs(r)).length;
  return (
    <TableContainer>
      <Table size="small" sx={{ tableLayout: "fixed", minWidth: 240 + cols.length * 180 }}>
        <TableHead><TableRow><TableCell sx={{ width: 240 }} />{cols.map((c) => <TableCell key={c.job.id}>#{c.job.id}</TableCell>)}</TableRow></TableHead>
        <TableBody>
          {!shown.length && <TableRow><TableCell colSpan={cols.length + 1}>Nothing: the same settings and test conditions.</TableCell></TableRow>}
          {shown.flatMap((s) => [
            <TableRow key={s.title}><TableCell colSpan={cols.length + 1} sx={{ fontWeight: 700, bgcolor: "action.hover" }}>{s.title}</TableCell></TableRow>,
            ...s.rows.map((r) => (
              <TableRow key={`${s.title} ${r.label}`}>
                <TableCell sx={{ color: "text.secondary", overflowWrap: "anywhere", ...(r.mono ? { fontFamily: MONO, fontSize: FS.control } : {}) }}>{r.label}</TableCell>
                {r.values.map((v, i) => (
                  <TableCell key={cols[i].job.id} sx={{ overflowWrap: "anywhere", ...(r.mono ? { fontFamily: MONO, fontSize: FS.control } : {}),
                    ...(v !== null && i > 0 && v !== r.values[0] ? { fontWeight: 700 } : {}) }}>
                    {v ?? <Box component="span" sx={{ color: "text.secondary", fontFamily: "fontFamily" }}>{r.mono ? "default" : "not recorded"}</Box>}</TableCell>))}
              </TableRow>))])}
          {onlyDiff && same > 0 && shown.length > 0 && <TableRow><TableCell colSpan={cols.length + 1} sx={{ color: "text.secondary" }}>{same} more {same === 1 ? "is" : "are"} the same in every job.</TableCell></TableRow>}
        </TableBody>
      </Table>
    </TableContainer>
  );
}

===== FILE: src/ModelEval/pages/Dashboard/DashboardPage.tsx =====
// The first page: is anything wrong · how this week is going · what is running and next · what each server is doing ·
// the latest results.
import { useState, type ReactNode } from "react";
import { useNavigate } from "../../router";
import { useQuery } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, CardBody, CardHeader, Empty, Link, Table, Tooltip, cx } from "../../ui";
import {
  AddCircleIcon, ArrowRightIcon, BoltIcon, BookIcon, CheckCircleIcon, ChevronRightIcon, ClockIcon, DocumentIcon, DownloadIcon, ErrorIcon,
  GaugeIcon, InsightsIcon, LayersIcon, ListIcon, MemoryIcon, PlayCircleIcon, RefreshIcon, ServerIcon, TrophyIcon,
  VerifiedIcon, WarningIcon,
} from "../../ui/icons";
import { useMe } from "../../hooks/useAuth";
import { jobsApi } from "../../api/endpoints/jobs";
import { metricsApi } from "../../api/endpoints/metrics";
import { profilesApi } from "../../api/endpoints/profiles";
import { recipesApi } from "../../api/endpoints/recipes";
import { reportFile, reportsApi } from "../../api/endpoints/reports";
import { serversApi } from "../../api/endpoints/servers";
import { settingsApi } from "../../api/endpoints/settings";
import type { Job, MetricsTrends, Report } from "../../api/jobs";
import { StatusChip, VerdictChip } from "../../components/common/Chips";
import JobStepper from "../../components/common/JobStepper";
import StaleJobWarning, { isStale } from "../../components/common/StaleJobWarning";
import BestSoFarChart, { bestSoFarPoints, metricText } from "../../components/common/BestSoFarChart";
import BestResult from "../../components/common/BestResult";
import { StatRow, StatTile, type Tone } from "../../components/common/chartKit";
import { GpuLegend } from "../../components/common/GpuTiles";
import ServerBand, { bandOrder } from "../../components/dashboard/ServerBand";
import { attentionItems, type Attention } from "../../components/layout/AttentionBell";
import { clockTime, dateOnly, duration, num, ppCheck, secs } from "../../utils/format";

const ACTIVE = ["running", "preparing"];
export const SHOWN = 3;

// ---------------------------------------------------------------- things that need a person

type Sev = "error" | "warning" | "info";
const KIND: Record<string, { sev: Sev; label: string; icon: ReactNode }> = {
  bad: { sev: "error", label: "Server", icon: <ServerIcon size={15} /> },
  stale: { sev: "error", label: "Stuck job", icon: <ClockIcon size={15} /> },
  end: { sev: "error", label: "Job ended", icon: <ErrorIcon size={15} /> },
  disk: { sev: "warning", label: "Disk", icon: <LayersIcon size={15} /> },
  idle: { sev: "warning", label: "Idle GPUs", icon: <MemoryIcon size={15} /> },
  old: { sev: "info", label: "Not checked", icon: <RefreshIcon size={15} /> },
  prof: { sev: "info", label: "Profile", icon: <BookIcon size={15} /> },
  drafts: { sev: "info", label: "Recipes", icon: <DocumentIcon size={15} /> },
};
const kindOf = (i: Attention) => KIND[i.kind ?? ""] ?? { sev: "info" as Sev, label: "Note", icon: <WarningIcon size={15} /> };

/** A calm, collapsed bar: how many things need a person and the most serious one in a line. It opens into the
 *  full list on a click, so the page does not greet everyone with a wall of red. */
function AttentionPanel({ items, loading, partial }: { items: Attention[]; loading: boolean; partial: boolean }) {
  const [open, setOpen] = useState(false);
  const [all, setAll] = useState(false);
  if (loading) return null;
  if (!items.length && partial) return null;   // jobs or servers did not load: "all good" would be a guess
  if (!items.length) {
    return (
      <div className="attn-ok">
        <span className="attn-ok-ico"><CheckCircleIcon size={15} /></span>
        <span><b>All good.</b> Nothing needs you right now.</span>
      </div>
    );
  }
  const count = (s: Sev) => items.filter((i) => kindOf(i).sev === s).length;
  const urgent = count("error"), warn = count("warning"), info = count("info");
  const top: Sev = urgent ? "error" : warn ? "warning" : "info";
  const shown = all ? items : items.slice(0, SHOWN);
  return (
    <section className={cx("attn-panel", `sev-${top}`, open && "is-open")} aria-label="Things that need you">
      <button type="button" className="attn-head" onClick={() => setOpen(!open)} aria-expanded={open}>
        <span className="attn-head-ico"><WarningIcon size={16} /></span>
        <span className="attn-head-text">
          <span className="attn-title">{items.length} thing{items.length === 1 ? " needs" : "s need"} your attention</span>
          {!open && <span className="attn-sub">{items[0].text}</span>}
        </span>
        <span className="attn-counts">
          {urgent > 0 && <span className="attn-count sev-error"><i />{urgent} urgent</span>}
          {warn > 0 && <span className="attn-count sev-warning"><i />{warn} warning{warn === 1 ? "" : "s"}</span>}
          {info > 0 && <span className="attn-count sev-info"><i />{info} to review</span>}
        </span>
        <span className="attn-toggle">{open ? "Hide" : "Review"}<ChevronRightIcon size={15} className="attn-chev" /></span>
      </button>
      {open && (
        <div className="attn-body">
          <ul className="attn-list">
            {shown.map((i) => {
              const k = kindOf(i);
              return (
                <li key={i.key} className={cx("attn-item", `sev-${k.sev}`)}>
                  <span className="attn-ico">{k.icon}</span>
                  <span className="attn-kind">{k.label}</span>
                  <span className="attn-text">{i.text}</span>
                  <Link to={i.to} className="attn-open">Open <ArrowRightIcon size={13} /></Link>
                </li>
              );
            })}
          </ul>
          {items.length > SHOWN && (
            <button type="button" className="attn-more" onClick={() => setAll(!all)}>
              {all ? "Show fewer" : `Show ${items.length - SHOWN} more`}
            </button>
          )}
        </div>
      )}
    </section>
  );
}

// ---------------------------------------------------------------- this week

type Week = MetricsTrends["weekly"][number];

const tone = (v: number | null | undefined, target: number, below: Tone = "warn"): Tone =>
  v === null || v === undefined ? "neutral" : v >= target ? "good" : below;
const vsTarget = (v: number | null | undefined, target: number, unit = "") =>
  `target ${target}${unit}${v === null || v === undefined ? "" : v >= target ? " · on target" : " · below"}`;

/** "▲ 5.5 pts" against last week: green / amber when the number has a target, grey when it has none. */
function Delta({ v, last, unit = "", judged }: { v: number | null | undefined; last: number | null | undefined; unit?: string; judged?: boolean }) {
  if (v == null || last == null) return null;
  const d = v - last;
  if (Math.abs(d) < 0.05) return null;
  return (
    <span className={cx("stat-delta", judged ? (d > 0 ? "up" : "down") : "flat")} title={`Last week: ${num(last, 1)}${unit}`}>
      {d > 0 ? "▲" : "▼"} {num(Math.abs(d), 1)}{unit === "%" ? " pts" : unit}
    </span>
  );
}

function SectionHead({ title, sub, right }: { title: ReactNode; sub?: ReactNode; right?: ReactNode }) {
  return (
    <div className="dash-sec">
      <div className="minw0">
        <h3 className="dash-sec-title">{title}</h3>
        {sub && <div className="dash-sec-sub">{sub}</div>}
      </div>
      {right && <div className="dash-sec-right">{right}</div>}
    </div>
  );
}

// ---------------------------------------------------------------- running job

function RunningJob({ job }: { job: Job }) {
  const { data } = useQuery({ queryKey: ["job", job.id], queryFn: () => jobsApi.get(job.id), refetchInterval: 10_000 });
  const metric = data?.goal?.metric ?? job.goal?.metric ?? "tps_per_gpu";
  const curve = bestSoFarPoints(data?.trials ?? [], metric);
  const latency = metric === "ttft" || metric === "tpot";
  const bestV = !job.best ? null : metric === "ttft" ? job.best.ttft_p95_ms : metric === "tpot" ? job.best.tpot_p95_ms : job.best.tps_per_gpu;
  const startV = latency ? curve.find((p) => p.kind === "search")?.value ?? null : job.start_tps_per_gpu ?? null;
  const gain = bestV && startV ? Math.round((bestV / startV - 1) * 100) : null;
  const better = gain !== null && (latency ? gain < 0 : gain > 0);
  const trials = data?.trials ?? [];
  const current = [...trials].reverse().find((t) => t.status === "running") ?? trials[trials.length - 1];
  const stale = isStale(job);
  return (
    <Card className="h100 dash-card"><CardBody>
      <CardHeader title="Running job" icon={<PlayCircleIcon size={19} />} sub="Live progress and the best result so far"
        right={<Link to={`/jobs/${job.id}`} className="row text-sm" style={{ gap: 4 }}>Open <ArrowRightIcon size={14} /></Link>} />
      <div className="rj-head">
        <div className="minw0 grow">
          <div className="rj-model">{job.model_name}</div>
          <div className="text-xs muted">#{job.id} · {job.server_name ?? "—"} · started {duration(job.started_at)} ago{current ? ` · trial ${current.number}` : ""}</div>
        </div>
        <StatusChip status={job.status} />
      </div>
      <div className="rj-kpis">
        <div className="rj-kpi">
          <div className="rj-kpi-l">Best so far</div>
          <div className="rj-kpi-v num">{bestV == null ? "—" : metricText(metric, bestV).split(" ")[0]}</div>
          <div className="rj-kpi-s">{bestV == null ? "no result yet" : metricText(metric, bestV).split(" ").slice(1).join(" ")}</div>
        </div>
        <div className="rj-kpi">
          <div className="rj-kpi-l">vs start</div>
          <div className={cx("rj-kpi-v num", gain !== null && gain !== 0 && (better ? "c-success" : "c-error"))}>
            {gain === null ? "—" : `${gain > 0 ? "+" : ""}${gain}%`}
          </div>
          <div className="rj-kpi-s">{job.best ? `trial ${job.best.trial_number}` : "speed search"}</div>
        </div>
        <div className="rj-kpi">
          <div className="rj-kpi-l">GSM8K</div>
          <div className="rj-kpi-v num">{job.best ? ppCheck(job.best.accuracy_delta_pp, job.best.accuracy_mode).replace(/\s*\(.*\)$/, "") : "—"}</div>
          <div className="rj-kpi-s">{job.best?.accuracy_mode ? `${job.best.accuracy_mode} set, vs baseline` : "vs baseline"}</div>
        </div>
        <div className="rj-kpi">
          <div className="rj-kpi-l">Time left</div>
          <div className={cx("rj-kpi-v num", stale && "c-warning")}>{stale ? "stuck?" : job.left_seconds != null ? `~${secs(job.left_seconds)}` : "—"}</div>
          <div className="rj-kpi-s">{stale ? `quiet for ${duration(job.heartbeat_at)}` : job.left_seconds != null ? "rough estimate" : "estimate not ready"}</div>
        </div>
      </div>
      <JobStepper job={job} trials={data?.trials} compact />
      <StaleJobWarning job={job} />
      {curve.length > 1 && data ? (
        <div className="rj-chart">
          <BestSoFarChart trials={data.trials} metric={metric} height={190} compact />
        </div>
      ) : <p className="text-sm muted mt-12">The best-so-far chart appears once the speed search (Phase B) has two results.</p>}
    </CardBody></Card>
  );
}

// ---------------------------------------------------------------- up next

function UpNext({ queued, report, when, failed }: { queued: Job[]; report?: Report; when: (j: Job) => string; failed: boolean }) {
  const navigate = useNavigate();
  return (
    <Card className="h100 dash-card"><CardBody className="col-body">
      <CardHeader title="Up next" icon={<ClockIcon size={19} />} iconTone="sky" sub="Jobs waiting for a GPU server"
        right={queued.length > 0 ? <Badge tone="info" label={`${queued.length} waiting`} /> : undefined} />
      <div className="grow">
        {failed ? <p className="text-sm c-error">Jobs could not be loaded.</p>
          : queued.length === 0 ? <Empty style={{ padding: "28px 16px" }}>Nothing waiting.</Empty>
          : (
            <ol className="q-list">
              {queued.map((j, i) => {
                const w = when(j);
                return (
                  <li key={j.id} className="q-item" onClick={() => navigate(`/jobs/${j.id}`)} tabIndex={0}
                      onKeyDown={(e) => { if (e.key === "Enter") navigate(`/jobs/${j.id}`); }}>
                    <span className="q-pos">{i + 1}</span>
                    <div className="minw0 grow">
                      <Tooltip title={j.model_name} block><div className="q-model truncate">{j.model_name}</div></Tooltip>
                      <div className="text-xs muted truncate">#{j.id} · {j.server_name ?? "any server"} · waiting {duration(j.created_at)}</div>
                    </div>
                    <span className={cx("q-when", w === "next" && "is-next")}>{w}</span>
                  </li>
                );
              })}
            </ol>
          )}
      </div>
      <div className="q-foot">
        <Button size="sm" variant="solid" to="/submit" startIcon={<AddCircleIcon size={14} />}>Submit job</Button>
        {report && (
          <Button size="sm" variant="outline" href={reportFile(report.id, "xlsx")} startIcon={<DownloadIcon size={14} />}>
            Latest {report.type} report ({dateOnly(report.period_start)})
          </Button>
        )}
      </div>
    </CardBody></Card>
  );
}

// ---------------------------------------------------------------- page

export default function DashboardPage() {
  const navigate = useNavigate();
  const { data: m } = useQuery({ queryKey: ["summary"], queryFn: () => metricsApi.summary(), refetchInterval: 60_000 });
  const { data: weeks } = useQuery({ queryKey: ["trends"], queryFn: () => metricsApi.trends(),
    refetchInterval: 300_000, select: (t) => t.weekly });
  const { data: jobs, dataUpdatedAt, error: jobsError } = useQuery({ queryKey: ["jobs", "all"], queryFn: () => jobsApi.list({ status: "all" }), refetchInterval: 10_000 });
  // the worker re-checks every server every 2–10 min (Settings → GPU servers); reading the result is cheap
  const { data: servers, error } = useQuery({ queryKey: ["servers"], queryFn: () => serversApi.list(), refetchInterval: 30_000 });
  const { data: checks } = useQuery({ queryKey: ["settings", "server_checks"], queryFn: () => settingsApi.section("server_checks") });
  const { data: recipes } = useQuery({ queryKey: ["recipes"], queryFn: () => recipesApi.list(), refetchInterval: 300_000 });
  const { data: profiles } = useQuery({ queryKey: ["profiles"], queryFn: () => profilesApi.list(), refetchInterval: 300_000 });
  const { data: reports } = useQuery({ queryKey: ["reports", "latest"], queryFn: () => reportsApi.list({ limit: 1 }), refetchInterval: 300_000 });
  const every = Number(checks?.check_every_minutes ?? 2);
  const now = Date.now();
  const all = jobs ?? [];
  const runningAll = all.filter((j) => ACTIVE.includes(j.status));
  const running = runningAll[0];
  const queued = all.filter((j) => j.status === "queued")
    .sort((a, b) => (a.starts_in_seconds ?? Infinity) - (b.starts_in_seconds ?? Infinity) || b.priority - a.priority || a.id - b.id);
  const recent = all.filter((j) => ["done", "partial", "alerted", "failed"].includes(j.status)).slice(0, 6);
  const runningOn = new Map(runningAll.map((j) => [j.server_name ?? "", j]));
  const bands = bandOrder(servers ?? [], new Set(runningOn.keys()));
  const off = (servers ?? []).filter((s) => s.role === "disabled" || s.enabled === false);
  const jobsFailed = jobs === undefined && !!jobsError;
  const loading = (jobs === undefined && !jobsError) || (servers === undefined && !error);
  const items = attentionItems(all, servers ?? [], (recipes ?? []).filter((r) => r.status === "draft").length, every, now,
    profiles?.profiles ?? []);
  const report = reports?.[0];
  const prev: Week | undefined = weeks && weeks.length >= 2 ? weeks[weeks.length - 2] : undefined;   // the last full week
  const when = (j: Job) => {
    if (j.starts_in_seconds === 0) return "next";
    if (j.starts_in_seconds != null) return `in about ${secs(j.starts_in_seconds)}`;
    const ahead = runningOn.get(j.server_name ?? "");
    return ahead ? `after #${ahead.id}` : "waiting";   // no estimate yet: say what it waits for
  };

  const { data: me } = useMe();
  const hour = new Date().getHours();
  const greeting = hour < 12 ? "Good morning" : hour < 18 ? "Good afternoon" : "Good evening";
  const name = (me?.display_name || me?.username || "").split(" ")[0];

  return (
    <div className="dash">
      <section className="welcome">
        <div className="welcome-text">
          <h2>{greeting}{name ? `, ${name}` : ""}</h2>
          <p>
            {runningAll.length > 1 ? <><b>{runningAll.length} jobs</b> are running.</>
              : running ? <>Job <b>#{running.id} · {running.model_name}</b> is {running.status}.</> : "No job is running right now."}
            {" "}{queued.length > 0 ? `${queued.length} waiting in the queue.` : "The queue is empty."}
          </p>
        </div>
        <div className="row" style={{ gap: 10, flexWrap: "wrap" }}>
          <Button variant="solid" size="lg" to="/submit" startIcon={<AddCircleIcon size={17} />}>Submit job</Button>
          <Button variant="outline" size="lg" to="/jobs" startIcon={<ListIcon size={17} />}>View jobs</Button>
        </div>
      </section>

      {jobsError && <Alert tone="error" className="mb-16">Jobs could not be loaded: {(jobsError as Error).message}</Alert>}

      <SectionHead title="This week" sub={m?.week_start ? `Week of ${dateOnly(m.week_start)} · arrows compare with last week` : undefined}
        right={<>
          {m && m.mfu_pct == null && <Link to="/settings" className="text-sm">Set up MFU</Link>}
          <Link to="/metrics" className="text-sm row" style={{ gap: 4 }}><InsightsIcon size={14} />All numbers by week</Link>
        </>} />
      <StatRow>
        <StatTile icon={<GaugeIcon size={17} />} label="GPU utilization · this week"
          value={m?.gpu_util_pct != null ? <>{m.gpu_util_pct}%<Delta v={m.gpu_util_pct} last={prev?.gpu_util_pct} unit="%" judged /></> : "—"}
          tone={tone(m?.gpu_util_pct, m?.gpu_util_target ?? 70, "bad")} note={vsTarget(m?.gpu_util_pct, m?.gpu_util_target ?? 70, "%")} />
        <StatTile icon={<BoltIcon size={17} />} label="MFU · this week"
          value={m?.mfu_pct != null ? <>{m.mfu_pct}%<Delta v={m.mfu_pct} last={prev?.mfu_pct} unit="%" /></> : "—"}
          note={m?.mfu_pct != null ? "of peak compute, while serving" : "needs the GPU peak (Settings → Utilization)"} />
        <StatTile icon={<ClockIcon size={17} />} label="Tokens a day · this week"
          value={m?.daily_tokens_m != null ? <>{m.daily_tokens_m} M<Delta v={m.daily_tokens_m} last={prev?.daily_tokens_m} unit=" M" /></> : "—"}
          note="average of the days with jobs" />
        <StatTile icon={<VerifiedIcon size={17} />} label="Models validated · this month" value={m ? String(m.models_validated) : "—"}
          tone={tone(m?.models_validated, m?.models_validated_target ?? 2)}
          note={`target ≥ ${m?.models_validated_target ?? 2}${m?.models_conditional ? ` · ${m.models_conditional} conditional not counted` : ""}`} />
        <StatTile icon={<CheckCircleIcon size={17} />} label="Job completion · this week"
          value={m?.job_completion_pct != null ? <>{m.job_completion_pct}%<Delta v={m.job_completion_pct} last={prev?.job_completion_pct} unit="%" judged /></> : "—"}
          tone={tone(m?.job_completion_pct, m?.job_completion_target ?? 90)}
          note={`${vsTarget(m?.job_completion_pct, m?.job_completion_target ?? 90, "%")}${m?.input_mistakes ? ` · ${m.input_mistakes} input mistake${m.input_mistakes === 1 ? "" : "s"} not counted` : ""}`} />
      </StatRow>

      <AttentionPanel items={items} loading={loading} partial={jobsFailed || (servers === undefined && !!error)} />

      <div className="dash-grid">
        <div className="dash-main">
          {runningAll.length > 0 ? runningAll.map((j) => <RunningJob key={j.id} job={j} />) : (
            <Card className="h100 dash-card"><CardBody>
              <CardHeader title="Running job" icon={<PlayCircleIcon size={19} />} sub="Live progress and the best result so far" />
              <Empty style={{ padding: "40px 16px" }}>
                <div className="stack" style={{ alignItems: "center", gap: 12 }}>
                  <span>{jobsFailed ? "Jobs could not be loaded." : "No job is running."}</span>
                  <Button variant="solid" to="/submit" startIcon={<AddCircleIcon size={16} />}>Submit job</Button>
                </div>
              </Empty>
            </CardBody></Card>
          )}
        </div>
        <div className="dash-side">
          <UpNext queued={queued} report={report} when={when} failed={jobsFailed} />
        </div>
      </div>

      <SectionHead title="GPU servers" sub="What each server is doing now and what holds its GPUs"
        right={<>
          {bands.some((s) => (s.last_check?.gpus ?? []).length > 0) && <GpuLegend />}
          {dataUpdatedAt > 0 && <span className="dash-updated"><span className="live-dot run" />Updated {clockTime(dataUpdatedAt)}</span>}
        </>} />
      {error && <Alert tone="error" className="mb-16">GPU servers could not be loaded: {(error as Error).message}</Alert>}
      <Card className="dash-card sband-card">
        {/* wait for the jobs too, or a busy server shows "Ready for jobs" for a moment */}
        {loading && <div className="sband-msg"><span className="skel" /><span className="skel" /></div>}
        {!loading && bands.length === 0 && servers && (
          <p className="sband-msg text-sm muted">No active GPU servers. <Link to="/settings">Add one in Settings</Link>.</p>
        )}
        {!loading && jobsFailed && bands.length > 0 && (
          <p className="sband-msg text-sm muted">Server status is shown once the job list loads (without it a busy server would look free).</p>
        )}
        {!loading && !jobsFailed && bands.map((s) => (
          <ServerBand key={s.id} server={s} job={runningOn.get(s.name)} now={now} next={queued.find((q) => q.server_name === s.name)} />
        ))}
        {off.length > 0 && (
          <div className="sband-off">
            {off.map((s) => `${s.name} (IP ${s.host})`).join(", ")}: disabled, not checked · <Link to="/settings">Settings</Link>
          </div>
        )}
      </Card>

      <Card className="dash-card mt-section"><CardBody>
        <CardHeader title="Recent results" icon={<TrophyIcon size={19} />} iconTone="gold" sub="The latest finished evaluations"
          right={<Link to="/jobs" className="row text-sm" style={{ gap: 4 }}>All jobs <ArrowRightIcon size={14} /></Link>} />
        {jobsFailed ? <p className="text-sm c-error">Jobs could not be loaded.</p>
          : recent.length === 0 ? <Empty style={{ padding: "28px 16px" }}>No finished jobs yet.</Empty> : (
          <Table dense hover className="rr-table">
            <thead><tr>
              <th style={{ width: 64 }}>#</th><th>Model</th><th>Server</th>
              <th className="right" title="Best trial in the job's goal metric">Best result</th>
              <th className="right">GSM8K</th><th className="right">Took</th><th>Finished</th><th>Verdict</th>
            </tr></thead>
            <tbody>{recent.map((j) => (
              <tr key={j.id} onClick={() => navigate(`/jobs/${j.id}`)}>
                <td className="muted num">{j.id}</td>
                <td className="fw-600">{j.model_name}</td>
                <td className="muted nowrap">{j.server_name ?? "—"}</td>
                <td className="right fw-600 nowrap"><BestResult job={j} /></td>
                <td className="right num nowrap">{ppCheck(j.best?.accuracy_delta_pp, j.best?.accuracy_mode)}</td>
                <td className="right muted nowrap">{j.started_at && j.finished_at ? secs((Date.parse(j.finished_at) - Date.parse(j.started_at)) / 1000) : "—"}</td>
                <td className="muted nowrap">{j.finished_at ? `${duration(j.finished_at)} ago` : "—"}</td>
                <td>{j.verdict ? <VerdictChip verdict={j.verdict} /> : <StatusChip status={j.status} />}</td>
              </tr>
            ))}</tbody>
          </Table>
        )}
      </CardBody></Card>
    </div>
  );
}

===== FILE: src/ModelEval/pages/Downloads/DownloadDialog.tsx =====
// The one form that starts a download, wherever it is opened from: the model, the version (GGUF) and the servers it is
// copied to. Everything else has a default (Settings → Model downloads) and is under "More options".
import { useEffect, useState, type ReactNode } from "react";
import { Link as RouterLink } from "../../router";
import { useMutation } from "@tanstack/react-query";
import {
  Alert, Box, Button, Checkbox, CircularProgress, Collapse, Dialog, DialogActions, DialogContent, DialogTitle, FormControlLabel,
  Link, MenuItem, Stack, TextField, ToggleButton, ToggleButtonGroup, Typography,
} from "../../ui/compat";
import { ExpandMore } from "../../ui/compat-icons";
import { downloadsApi } from "../../api/endpoints/downloads";
import { watchesApi } from "../../api/endpoints/huggingFace";
import { bytes, patterns, type Machine, type ModelDetails, type ModelDownload } from "../../api/downloads";
import { FS, MONO } from "../../theme/theme";
import { useDownloadDefaults, useMachines, useModelDetails, useRefreshDownloads } from "./hooks";
import { parseModel, testServer, versionAt, versionFiles, versionLabels } from "./state";

const mono = { sx: { fontFamily: MONO, fontSize: FS.small, height: 40 } } as const;       // as tall as the other fields
const ALL = "*";
type Method = "rsync" | "scp";

export function MoreOptions({ open, onToggle, children }: { open: boolean; onToggle: () => void; children: ReactNode }) {
  return (
    <Box>
      <Button size="small" onClick={onToggle} aria-expanded={open} sx={{ ml: -0.75 }}
        endIcon={<ExpandMore sx={{ transform: open ? "rotate(180deg)" : undefined }} />}>More options</Button>
      <Collapse in={open} unmountOnExit><Stack spacing={2} sx={{ pt: 1.5 }}>{children}</Stack></Collapse>
    </Box>
  );
}

function ServerChoice({ machines, except, value, onChange, folderOn }: {
  machines: Machine[]; except?: number; value: number[]; onChange: (ids: number[]) => void; folderOn: (m: Machine) => string;
}) {
  const targets = machines.filter((m) => m.role !== "download" && m.id !== except);
  const test = testServer(machines);
  if (!targets.length) return <Typography variant="body2" color="text.secondary">No other server. Add one in Settings → GPU servers.</Typography>;
  return (
    <Stack>
      {targets.map((t) => (
        <FormControlLabel key={t.id} sx={{ alignItems: "flex-start", mr: 0 }}
          control={<Checkbox size="small" sx={{ py: 0.5 }} checked={value.includes(t.id)}
            onChange={(_, v) => onChange(v ? [...value, t.id] : value.filter((x) => x !== t.id))} />}
          label={<Box sx={{ pt: 0.25, minWidth: 0 }}>
            {t.name}{t.id === test?.id && <Typography component="span" variant="caption" color="text.secondary"> · jobs run here</Typography>}
            <Typography variant="caption" component="div" color="text.secondary" sx={{ fontFamily: MONO, overflowWrap: "anywhere" }}>{folderOn(t)}</Typography>
          </Box>} />
      ))}
    </Stack>
  );
}

function CopyHow({ dest, setDest, method, setMethod }: { dest: string; setDest: (v: string) => void; method: Method; setMethod: (m: Method) => void }) {
  return (
    <Stack direction="row" spacing={2} alignItems="flex-start">
      <TextField label="Copy to folder" value={dest} onChange={(e) => setDest(e.target.value)} InputProps={mono}
        helperText="The same folder on every server ticked; empty = the folder shown under each" />
      <ToggleButtonGroup size="small" exclusive value={method} onChange={(_, v) => v && setMethod(v)} aria-label="Copy with">
        <ToggleButton value="rsync">rsync</ToggleButton><ToggleButton value="scp">scp</ToggleButton>
      </ToggleButtonGroup>
    </Stack>
  );
}

const servers = (n: number) => `${n} server${n === 1 ? "" : "s"}`;
const trim = (folder: string) => folder.trim().replace(/\/+$/, "");
const last = (folder: string) => trim(folder).split("/").pop() ?? "";

/** What is known about the model's files, in one line under its name. */
function FilesLine({ d, busy, error }: { d: ModelDetails | null | undefined; busy: boolean; error: string | null }) {
  if (!d && busy) return (
    <Stack direction="row" spacing={1} alignItems="center" sx={{ px: 1.75 }}><CircularProgress size={12} />
      <Typography variant="caption" color="text.secondary">Reading its size from Hugging Face</Typography></Stack>);
  if (!d) return error ? <Typography variant="caption" color="warning.main" component="div" sx={{ px: 1.75, overflowWrap: "anywhere" }}>
    Its size could not be read: {error}. You can still download it.</Typography> : null;
  if ((d.gguf_versions?.length ?? 0) > 1) return null;                         // the version list has the sizes
  return (
    <Typography variant="caption" color="text.secondary" component="div" sx={{ px: 1.75 }}>
      {d.total_bytes ? `${bytes(d.total_bytes)} · ` : ""}{d.file_count ?? 0} files
      {d.other_weight_bytes ? `. ${bytes(d.other_weight_bytes)} of that is other weight files, usually a second copy of the model (original/ or consolidated.*): leave them out with More options → Not these files` : ""}
    </Typography>
  );
}

/** repoId: a model picked elsewhere (its name is fixed); without: the name or address is typed here.
 *  watchModelId: that model in a watched organization. */
export function DownloadDialog({ repoId, watchModelId, onClose }: { repoId?: string; watchModelId?: number; onClose: (started?: ModelDownload) => void }) {
  const refresh = useRefreshDownloads();
  const { data: machines } = useMachines();
  const { data: dflt } = useDownloadDefaults();
  const [typed, setTyped] = useState("");
  const { repo, revision: linkRevision, inside } = parseModel(repoId ?? typed);
  const [read, setRead] = useState(repoId ?? "");                                // the model whose files are read: a moment after the last key
  useEffect(() => {
    const t = setTimeout(() => setRead(/^[\w.-]+\/[\w.-]+$/.test(repo) ? repo : ""), repoId ? 0 : 600);
    return () => clearTimeout(t);
  }, [repo, repoId]);
  const details = useModelDetails(read === repo ? read : "");
  const known = details.out?.details;

  const [picked, setPicked] = useState("");
  const [copyTo, setCopyTo] = useState<number[]>([]);
  const [more, setMore] = useState(false);
  const [machineId, setMachineId] = useState<number | "">("");
  const [path, setPath] = useState("");
  const [rev, setRev] = useState("");
  const [include, setInclude] = useState("");
  const [exclude, setExclude] = useState("");
  const [copyDest, setCopyDest] = useState("");
  const [method, setMethod] = useState<Method>("rsync");
  const [verify, setVerify] = useState(true);
  useEffect(() => { setPicked(""); setPath(""); }, [repo]);                      // another model: its own version and folder

  const dl = (machines ?? []).filter((m) => m.role === "download" && m.enabled);
  const machine = dl.find((m) => m.id === (machineId || dflt?.machine_id)) ?? (dl.length === 1 ? dl[0] : undefined);
  const choose = dl.length > 1 && !dflt?.machine_id;                            // no default machine: a question of the form itself
  const baseOf = (m: Machine) => trim(m.id === dflt?.machine_id && dflt.download_dir ? dflt.download_dir : m.models_folder);
  const target = trim(path) || (machine && repo ? `${baseOf(machine)}/${last(repo)}` : "");
  const copyFolder = (m: Machine) => trim(copyDest) || `${trim(dflt?.copy_dir || m.models_folder)}${last(target) ? `/${last(target)}` : ""}`;

  const revision = rev.trim() || linkRevision || "main";
  const versions = known?.gguf_versions ?? [];
  const pick = versions.length > 1 && revision === "main" && !include.trim();    // the versions known are those of main
  const version = picked || versionAt(inside, versions);
  const labels = versionLabels(repo, versions);
  const files = include.trim() ? patterns(include) : pick && version && version !== ALL ? versionFiles(version) : [];

  const start = useMutation({
    mutationFn: () => {
      const body = { revision, include: files, exclude: patterns(exclude), server_id: machine?.id ?? null, dest_path: target || null, verify,
                     copy_to: copyTo, copy_method: method, copy_dest: trim(copyDest) || null };
      return watchModelId != null ? watchesApi.downloadModel(watchModelId, body)
        : downloadsApi.create({ ...body, repo_id: repo });
    },
    onSuccess: (d) => { refresh(); onClose(d); },
    onError: () => setMore(true),                                               // most answers name a field there
  });
  const machineField = (
    <TextField select label="Download machine" value={machine?.id ?? ""} onChange={(e) => { setMachineId(Number(e.target.value)); setPath(""); }}>
      {dl.map((m) => <MenuItem key={m.id} value={m.id}>{m.name} ({m.host})</MenuItem>)}
    </TextField>
  );
  const already = (details.out?.downloads ?? []).filter((x) => x.status === "done");
  return (
    <Dialog open onClose={() => onClose()} maxWidth="sm" fullWidth>
      <DialogTitle sx={{ overflowWrap: "anywhere" }}>{repoId ? `Download ${repoId}` : "Download a model"}</DialogTitle>
      <DialogContent>
        <Stack spacing={2} sx={{ pt: 1 }}>
          {machines && !dl.length && <Alert severity="warning">No download machine. Add a server with role “Download machine” in <Link component={RouterLink} to="/settings">Settings → GPU servers</Link>.</Alert>}
          <Box>
            {!repoId && <TextField autoFocus label="Model name or Hugging Face link" value={typed} onChange={(e) => setTyped(e.target.value)}
              placeholder="Qwen/Qwen3-235B-A22B" InputLabelProps={{ shrink: true }} InputProps={mono} sx={{ mb: 0.5 }} />}
            {read && read === repo && <FilesLine d={known} busy={details.busy || details.loading || details.refreshing} error={details.out?.error ?? (details.error as Error | null)?.message ?? null} />}
            {already.length > 0 && <Typography variant="caption" color="text.secondary" component="div" sx={{ px: 1.75, overflowWrap: "anywhere" }}>
              Downloaded before: {already.map((x) => `${x.machine ?? "a removed server"}, ${x.path}`).join("; ")}. Files already there are kept.</Typography>}
            {inside && !!known && !versionAt(inside, versions) && !files.length && <Typography variant="caption" color="text.secondary" component="div" sx={{ px: 1.75, overflowWrap: "anywhere" }}>
              The link points to “{inside}”, but the whole repository is downloaded. For one part of it, use More options → Only these files.</Typography>}
          </Box>
          {pick && (
            <TextField select label="Version" value={version} onChange={(e) => setPicked(e.target.value)}
              helperText={version === ALL ? "Every version of the model" : "Its config files and vision part (mmproj), when there are any, come with it"}>
              {versions.map((v) => <MenuItem key={v.name} value={v.name}>{labels[v.name]} · {bytes(v.bytes)}</MenuItem>)}
              <MenuItem value={ALL}>All {versions.length} versions{known?.total_bytes ? ` · ${bytes(known.total_bytes)}` : ""}</MenuItem>
            </TextField>
          )}
          {choose && machineField}
          <Box>
            <Typography variant="body2" color="text.secondary">Then copy it to</Typography>
            <ServerChoice machines={machines ?? []} value={copyTo} onChange={setCopyTo} folderOn={copyFolder} />
          </Box>
          <MoreOptions open={more} onToggle={() => setMore((x) => !x)}>
            {dl.length > 1 && !choose && machineField}
            <TextField label="Download to" value={path || target} onChange={(e) => setPath(e.target.value)} InputProps={mono}
              helperText={`The model's own folder on ${machine?.name ?? "the download machine"}; created if missing`} />
            {copyTo.length > 0 && <CopyHow dest={copyDest} setDest={setCopyDest} method={method} setMethod={setMethod} />}
            <TextField label="Revision" value={rev} onChange={(e) => setRev(e.target.value)} placeholder={linkRevision || "main"}
              InputLabelProps={{ shrink: true }} helperText="Branch, tag or commit" InputProps={mono} />
            <TextField label="Only these files" value={include} onChange={(e) => setInclude(e.target.value)} multiline
              placeholder="*.safetensors, *.json, tokenizer*" helperText="Patterns, comma or line separated; empty = every file" InputProps={mono} />
            <TextField label="Not these files" value={exclude} onChange={(e) => setExclude(e.target.value)} multiline
              placeholder="original/*, consolidated.*" helperText="For example, a second copy of the weights" InputProps={mono} />
            <Box><FormControlLabel sx={{ alignItems: "flex-start", mr: 0 }} control={<Checkbox size="small" sx={{ py: 0.5 }} checked={verify} onChange={(_, v) => setVerify(v)} />}
              label={<Box sx={{ pt: 0.25 }}>Check the files afterwards
                <Typography variant="caption" component="div" color="text.secondary">Every file against Hugging Face's hashes; a few minutes for a large model</Typography></Box>} /></Box>
          </MoreOptions>
          {start.isError && <Alert severity="error" sx={{ overflowWrap: "anywhere" }}>{(start.error as Error).message}</Alert>}
        </Stack>
      </DialogContent>
      <DialogActions sx={{ px: 3, pb: 2 }}>
        <Button onClick={() => onClose()}>Close</Button>
        <Button variant="contained" disabled={!repo || !machine || (pick && !version) || start.isPending} onClick={() => start.mutate()}>
          {pick && !version ? "Choose a version" : copyTo.length ? `Download and copy to ${servers(copyTo.length)}` : "Download"}
        </Button>
      </DialogActions>
    </Dialog>
  );
}

/** Copy a downloaded (or still downloading) model to more servers. */
export function CopyDialog({ d, machines, onClose }: { d: ModelDownload; machines: Machine[]; onClose: () => void }) {
  const refresh = useRefreshDownloads();
  const { data: dflt } = useDownloadDefaults();
  const test = testServer(machines);
  const has = (id: number) => id === d.server_id || d.transfers.some((t) => t.server_id === id && t.status !== "failed" && t.status !== "cancelled");
  const [ids, setIds] = useState<number[]>(test && !has(test.id) ? [test.id] : []);        // what a job needs
  const [dest, setDest] = useState("");
  const [method, setMethod] = useState<Method>("rsync");
  const [more, setMore] = useState(false);
  const add = useMutation({
    mutationFn: () => downloadsApi.copyTo(d.id, { server_ids: ids, method, dest_path: trim(dest) || null }),
    onSuccess: () => { refresh(); onClose(); },
    onError: () => setMore(true),
  });
  return (
    <Dialog open onClose={onClose} maxWidth="sm" fullWidth>
      <DialogTitle sx={{ overflowWrap: "anywhere" }}>Copy {last(d.path)} to</DialogTitle>
      <DialogContent>
        <Stack spacing={1.5}>
          <ServerChoice machines={machines} except={d.server_id} value={ids} onChange={setIds}
            folderOn={(m) => trim(dest) || `${trim(dflt?.copy_dir || m.models_folder)}/${last(d.path)}`} />
          <MoreOptions open={more} onToggle={() => setMore((x) => !x)}>
            <CopyHow dest={dest} setDest={setDest} method={method} setMethod={setMethod} />
          </MoreOptions>
          {add.isError && <Alert severity="error" sx={{ overflowWrap: "anywhere" }}>{(add.error as Error).message}</Alert>}
        </Stack>
      </DialogContent>
      <DialogActions sx={{ px: 3, pb: 2 }}>
        <Button onClick={onClose}>Close</Button>
        <Button variant="contained" disabled={!ids.length || add.isPending} onClick={() => add.mutate()}>{ids.length ? `Copy to ${servers(ids.length)}` : "Copy"}</Button>
      </DialogActions>
    </Dialog>
  );
}

===== FILE: src/ModelEval/pages/Downloads/DownloadList.tsx =====
// The downloads: one line each (what it is, where it stands, the one thing to do next). Folders, files, output, the
// tmux command and each copy are under "Details".
import { useState } from "react";
import { Link as RouterLink } from "../../router";
import { useMutation, useQuery } from "@tanstack/react-query";
import {
  Alert, Box, Button, Card, Collapse, IconButton, LinearProgress, Link, Stack, Table, TableBody, TableCell, TableContainer,
  TableHead, TableRow, Tooltip, Typography,
} from "../../ui/compat";
import { CheckCircleOutline, ContentCopy as ContentCopyIcon } from "../../ui/compat-icons";
import { copiesApi, downloadsApi } from "../../api/endpoints/downloads";
import { ACTIVE, bytes, type Machine, type ModelCopy, type ModelDownload } from "../../api/downloads";
import { StatusChip } from "../../components/common/Chips";
import { FS, MONO } from "../../theme/theme";
import { copyText, dateTime } from "../../utils/format";
import { CopyDialog } from "./DownloadDialog";
import RowMenu from "./RowMenu";
import { useRefreshDownloads, useTimeLeft } from "./hooks";
import { jobPath, rowState, testServer, type MainAction } from "./state";

const mono = { fontFamily: MONO, fontSize: FS.small, overflowWrap: "anywhere" } as const;

function Command({ text }: { text: string }) {
  const [done, setDone] = useState<boolean | null>(null);                        // copied / could not be copied
  return (
    <Stack direction="row" alignItems="center" spacing={0.5} sx={{ minWidth: 0 }}>
      <Box component="code" sx={{ ...mono, bgcolor: "action.hover", px: 0.75, py: 0.25, borderRadius: 1 }}>{text}</Box>
      <Tooltip title={done ? "Copied" : done === false ? "Could not copy: select the text instead" : "Copy"}>
        <IconButton size="small" aria-label={`copy ${text}`} onClick={async () => { setDone(await copyText(text)); setTimeout(() => setDone(null), 1500); }}>
          <ContentCopyIcon sx={{ fontSize: 15 }} /></IconButton>
      </Tooltip>
    </Stack>
  );
}

const Output = ({ text }: { text: string | null | undefined }) => (
  <Box component="pre" sx={{ ...mono, bgcolor: "grey.900", color: "grey.100", p: 1.5, borderRadius: 1, maxHeight: 320, overflow: "auto", m: 0, mt: 1, whiteSpace: "pre-wrap" }}>
    {text || "(no output yet)"}
  </Box>
);

function Fact({ label, children }: { label: string; children: React.ReactNode }) {
  return (<>
    <Typography variant="caption" color="text.secondary" sx={{ lineHeight: 1.7 }}>{label}</Typography>
    <Box sx={{ fontSize: FS.small, lineHeight: 1.7, minWidth: 0, overflowWrap: "anywhere" }}>{children}</Box>
  </>);
}

function CopyRow({ t, log, canEdit, act }: { t: ModelCopy; log: string | null | undefined; canEdit: boolean; act: (run: () => Promise<unknown>) => void }) {
  const [open, setOpen] = useState(false);
  const going = ACTIVE.includes(t.status);
  return (
    <TableRow sx={{ verticalAlign: "top" }}>
      <TableCell sx={{ overflowWrap: "anywhere" }}>{t.server_name ?? "a removed server"}</TableCell>
      <TableCell sx={mono}>
        {t.dest_path}
        {t.message && <Typography variant="caption" component="div" color={t.status === "failed" ? "error" : "text.secondary"}>{t.message}</Typography>}
        {t.attach && <Box sx={{ mt: 0.5 }}><Command text={t.attach} /></Box>}
        {open && <Output text={log} />}
      </TableCell>
      <TableCell>{t.method}</TableCell>
      <TableCell sx={{ whiteSpace: "nowrap" }}>
        <StatusChip status={t.status} />
        {t.status !== "queued" && <Typography variant="caption" component="div" color="text.secondary">
          {t.status === "done" ? bytes(t.bytes_total ?? t.bytes_done) : `${bytes(t.bytes_done)} of ${bytes(t.bytes_total)}${t.percent != null ? ` · ${t.percent}%` : ""}`}</Typography>}
      </TableCell>
      <TableCell align="right" sx={{ whiteSpace: "nowrap" }}>
        <RowMenu of={`the copy to ${t.server_name ?? "a removed server"}`} actions={[
          { label: open ? "Hide output" : "Show output", onClick: () => setOpen(!open) },
          canEdit && going && { label: "Cancel copy", onClick: () => act(() => copiesApi.cancel(t.id)) },
          canEdit && ["failed", "cancelled"].includes(t.status) && { label: "Retry copy", onClick: () => act(() => copiesApi.retry(t.id)) },
          canEdit && !going && { label: "Remove from list", hint: "The files stay on the server", onClick: () => act(() => copiesApi.remove(t.id)) },
        ]} />
      </TableCell>
    </TableRow>
  );
}

function Details({ d, canEdit, act }: { d: ModelDownload; canEdit: boolean; act: (run: () => Promise<unknown>) => void }) {
  const busy = ACTIVE.includes(d.status) || d.transfers.some((t) => ACTIVE.includes(t.status));
  // the list leaves the output out: this one download with it
  const { data } = useQuery({ queryKey: ["download", d.id], queryFn: () => downloadsApi.get(d.id), refetchInterval: busy ? 3000 : false });
  const [log, setLog] = useState(false);
  const v = d.verify_result, bad = v?.state === "failed" ? v.bad ?? [] : [], missing = v?.state === "failed" ? v.missing ?? [] : [];
  return (
    <Box sx={{ px: 2, pb: 2 }}>
      <Box sx={{ display: "grid", gridTemplateColumns: "max-content minmax(0, 1fr)", columnGap: 2, rowGap: 0.25 }}>
        <Fact label="Folder"><Box component="span" sx={mono}>{d.path}</Box> on {d.server_name ?? "a removed server"}</Fact>
        <Fact label="Hugging Face"><Link href={`https://huggingface.co/${d.repo_id}`} target="_blank" rel="noreferrer">{d.repo_id}</Link>, revision <Box component="span" sx={mono}>{d.revision}</Box>
          {d.commit_sha ? <>, commit <Box component="span" sx={mono}>{d.commit_sha.slice(0, 10)}</Box></> : null}</Fact>
        {d.include?.length ? <Fact label="Only these files"><Box component="span" sx={mono}>{d.include.join(", ")}</Box></Fact> : null}
        {d.exclude?.length ? <Fact label="Not these files"><Box component="span" sx={mono}>{d.exclude.join(", ")}</Box></Fact> : null}
        <Fact label="Started">#{d.id}{d.created_by ? ` by ${d.created_by}` : ""}{d.created_at ? `, ${dateTime(d.created_at)}` : ""}{d.attempts > 1 ? `, attempt ${d.attempts}` : ""}</Fact>
        {d.finished_at && !ACTIVE.includes(d.status) && <Fact label="Ended">{dateTime(d.finished_at)}</Fact>}
        {d.message && <Fact label="Last message">{d.message}</Fact>}
        {d.attach && <Fact label="Watch it live"><Command text={d.attach} />
          <Typography variant="caption" color="text.secondary">Opens its tmux session, read-only; Ctrl-b, then d, to leave</Typography></Fact>}
      </Box>
      {bad.length + missing.length > 0 && (
        <Alert severity="error" sx={{ mt: 1.5 }}>
          {bad.length + missing.length === 1 ? "This file does" : `These ${bad.length + missing.length} files do`} not match Hugging Face:
          <Box component="ul" sx={{ m: 0, mt: 0.5, pl: 2.5, ...mono }}>
            {bad.slice(0, 10).map((b) => <li key={b.file}>{b.file}: {b.why}</li>)}
            {missing.slice(0, 10).map((m) => <li key={m}>{m}: missing</li>)}
            {(bad.length > 10 || missing.length > 10) && <li>and {Math.max(0, bad.length - 10) + Math.max(0, missing.length - 10)} more</li>}
          </Box>
        </Alert>
      )}
      <Button size="small" onClick={() => setLog(!log)} sx={{ mt: 1, ml: -0.75 }}>{log ? "Hide output" : "Show output"}</Button>
      {log && <Output text={data ? data.log_tail : "Loading"} />}
      {d.transfers.length > 0 && (
        <TableContainer sx={{ mt: 1 }}>
          <Table size="small" sx={{ tableLayout: "fixed", minWidth: 760 }}>
            <TableHead><TableRow><TableCell sx={{ width: "22%" }}>Copy to</TableCell><TableCell>Folder</TableCell><TableCell sx={{ width: 90 }}>With</TableCell><TableCell sx={{ width: 190 }}>Status</TableCell><TableCell sx={{ width: 66 }} /></TableRow></TableHead>
            <TableBody>{d.transfers.map((t) => <CopyRow key={t.id} t={t} log={data ? data.transfers.find((x) => x.id === t.id)?.log_tail : "Loading"} canEdit={canEdit} act={act} />)}</TableBody>
          </Table>
        </TableContainer>
      )}
    </Box>
  );
}

const TONE = { plain: "text.primary", good: "text.primary", bad: "error.main", warn: "warning.main" } as const;

function DownloadRow({ d, machines, canEdit }: { d: ModelDownload; machines: Machine[]; canEdit: boolean }) {
  const refresh = useRefreshDownloads();
  const run = useMutation({ mutationFn: (f: () => Promise<unknown>) => f(), onSettled: refresh });
  const act = (f: () => Promise<unknown>) => run.mutate(f);
  const [open, setOpen] = useState(false);
  const [copying, setCopying] = useState(false);
  const left = useTimeLeft(d);
  const test = testServer(machines), at = jobPath(d, test), s = rowState(d, test);
  const [org, name] = d.repo_id.includes("/") ? d.repo_id.split("/") : ["", d.repo_id];
  const folder = d.path.split("/").pop() ?? "";
  const going = d.transfers.filter((t) => ACTIVE.includes(t.status)), ended = d.transfers.filter((t) => ["failed", "cancelled"].includes(t.status));
  const many = (n: number) => (n > 1 ? "copies" : "copy");
  const use = at ? `/submit?model_name=${encodeURIComponent(folder)}&model_path=${encodeURIComponent(at)}` : undefined;
  const all = (xs: ModelCopy[], what: "cancel" | "retry") => () => Promise.all(xs.map((t) => what === "cancel" ? copiesApi.cancel(t.id) : copiesApi.retry(t.id)));
  const MAIN: Record<MainAction, { label: string; onClick?: () => void; to?: string }> = {
    cancel: { label: "Cancel", onClick: () => act(() => downloadsApi.cancel(d.id)) },
    retry: { label: "Retry", onClick: () => act(() => downloadsApi.retry(d.id)) },
    "cancel-copies": { label: `Cancel ${many(going.length)}`, onClick: () => act(all(going, "cancel")) },
    "retry-copies": { label: `Retry ${many(ended.length)}`, onClick: () => act(all(ended, "retry")) },
    use: { label: "Use in a job", to: use },
    copy: { label: "Copy to a server", onClick: () => setCopying(true) },
  };
  const main = MAIN[s.action];
  const downloaded = d.status === "done";
  return (
    <Box sx={{ borderTop: 1, borderColor: "divider", "&:first-of-type": { borderTop: 0 } }} data-download={d.id}>
      <Box sx={{ display: "grid", gridTemplateColumns: { xs: "minmax(0, 1fr) auto auto", md: "minmax(0, 5fr) minmax(0, 6fr) 148px 34px" }, columnGap: 2, rowGap: 0.5, alignItems: "center", px: 2, py: 1.5 }}>
        <Box sx={{ minWidth: 0, gridColumn: { xs: "1 / -1", md: "auto" } }}>
          <Link component="button" underline="hover" color="inherit" onClick={() => setOpen(!open)} aria-expanded={open}
            sx={{ fontWeight: 700, fontSize: FS.body, textAlign: "left", overflowWrap: "anywhere" }}>{name}</Link>
          <Typography variant="caption" color="text.secondary" component="div" sx={{ overflowWrap: "anywhere" }}>
            {[org, d.revision !== "main" && `revision ${d.revision}`, d.include?.length ? "selected files" : "", d.created_at && dateTime(d.created_at)].filter(Boolean).join(" · ")}
          </Typography>
        </Box>
        <Box sx={{ minWidth: 0 }}>
          {s.percent !== undefined && <LinearProgress variant={s.percent == null ? "indeterminate" : "determinate"} value={s.percent ?? 0} aria-label={`Progress of ${name}`} sx={{ height: 5, borderRadius: 3, mb: 0.75 }} />}
          <Stack direction="row" spacing={0.75} alignItems="flex-start">
            {s.tone === "good" && <CheckCircleOutline color="success" sx={{ fontSize: 17, mt: 0.25 }} />}
            <Box sx={{ fontSize: FS.control, color: TONE[s.tone], minWidth: 0, overflowWrap: "anywhere", fontVariantNumeric: "tabular-nums" }}>{s.text}{left ? ` · ${left}` : ""}</Box>
          </Stack>
          {s.note && <Box sx={{ fontSize: FS.small, color: "text.secondary", overflowWrap: "anywhere" }}>{s.note}</Box>}
        </Box>
        <Box>
          {canEdit && <Button fullWidth size="small" variant="outlined" disabled={run.isPending} color={s.action.startsWith("cancel") ? "inherit" : "primary"} sx={s.action.startsWith("cancel") ? { borderColor: "divider" } : undefined}
            {...(main.to ? { component: RouterLink, to: main.to } : { onClick: main.onClick })}>{main.label}</Button>}
        </Box>
        <RowMenu of={name} actions={[
          { label: open ? "Hide details" : "Details", onClick: () => setOpen(!open) },
          canEdit && downloaded && s.action !== "use" && test && { label: "Use in a job", to: use, disabled: !at, hint: at ? undefined : `Copy it to ${test.name} first: jobs run there` },
          canEdit && !["failed", "cancelled"].includes(d.status) && s.action !== "copy" && { label: "Copy to servers", onClick: () => setCopying(true) },
          canEdit && downloaded && !going.length && { label: "Check the files again", hint: "Compares each with Hugging Face; downloads nothing", onClick: () => act(() => downloadsApi.verify(d.id)) },
          { label: "Open on Hugging Face", href: `https://huggingface.co/${d.repo_id}` },
          canEdit && !ACTIVE.includes(d.status) && !going.length && { label: "Remove from list", hint: "The files stay on the machines", onClick: () => act(() => downloadsApi.remove(d.id)) },
        ]} />
      </Box>
      {run.isError && <Alert severity="error" sx={{ mx: 2, mb: 1.5 }}>{(run.error as Error).message}</Alert>}
      <Collapse in={open} unmountOnExit><Details d={d} canEdit={canEdit} act={act} /></Collapse>
      {copying && <CopyDialog d={d} machines={machines} onClose={() => setCopying(false)} />}
    </Box>
  );
}

export default function DownloadList({ machines, canEdit }: { machines: Machine[]; canEdit: boolean }) {
  const { data, isLoading, error } = useQuery({
    queryKey: ["downloads"], queryFn: () => downloadsApi.list(),
    // faster while something runs
    refetchInterval: (q) => (q.state.data ?? []).some((d) => ACTIVE.includes(d.status) || d.transfers.some((t) => ACTIVE.includes(t.status))) ? 3000 : 15000,
  });
  return (
    <>
      {isLoading && <LinearProgress />}
      {error && <Alert severity="error" sx={{ mb: 2 }}>{(error as Error).message}</Alert>}
      {data && !data.length && <Typography color="text.secondary">No downloads yet.</Typography>}
      {!!data?.length && <Card>{data.map((d) => <DownloadRow key={d.id} d={d} machines={machines} canEdit={canEdit} />)}</Card>}
    </>
  );
}

===== FILE: src/ModelEval/pages/Downloads/DownloadsPage.tsx =====
// Model downloads: a model goes from Hugging Face to the download machine, then to the GPU servers. /downloads lists the
// downloads, /downloads/new-models what appeared in the organizations watched on Hugging Face.
import { useState } from "react";
import { Link as RouterLink, useLocation, useNavigate } from "../../router";
import { Alert, Box, Button, Chip, Link, Tab, Tabs } from "../../ui/compat";
import { Add } from "../../ui/compat-icons";
import { useMe } from "../../hooks/useAuth";
import { FS } from "../../theme/theme";
import { DownloadDialog } from "./DownloadDialog";
import DownloadList from "./DownloadList";
import NewModelsTab, { AddWatchDialog } from "./NewModelsTab";
import { useMachines, useWatchNewCount } from "./hooks";

export default function DownloadsPage() {
  const tab = useLocation().pathname.startsWith("/downloads/new-models") ? "new" : "list";
  const navigate = useNavigate();
  const me = useMe().data;
  const canEdit = me?.role === "admin" || me?.role === "submitter";
  const { data: machines } = useMachines();
  const fresh = useWatchNewCount().data?.new ?? 0;
  const [adding, setAdding] = useState(false);
  const ready = !!machines?.some((m) => m.role === "download" && m.enabled);
  return (
    <Box>
      <Box sx={{ display: "flex", alignItems: "center", flexWrap: "wrap", gap: 1.25, pb: 1.25, borderBottom: 1, borderColor: "divider", mb: 2 }}>
        <Tabs value={tab} onChange={(_, v) => navigate(v === "new" ? "/downloads/new-models" : "/downloads")}
          sx={{ minHeight: 40, "& .MuiTab-root": { minHeight: 40, textTransform: "none", fontWeight: 600 } }}>
          <Tab value="list" label="Downloads" />
          <Tab value="new" iconPosition="end" label="New models" icon={fresh ? <Chip size="small" color="info" label={fresh} sx={{ height: 18, fontSize: FS.tiny }} /> : undefined} />
        </Tabs>
        {canEdit && <Button size="small" variant="contained" startIcon={<Add />} sx={{ ml: "auto" }} disabled={tab === "list" && !ready} onClick={() => setAdding(true)}>
          {tab === "list" ? "Download a model" : "Watch an organization"}</Button>}
      </Box>
      {machines && !ready && <Alert severity="info" sx={{ mb: 2 }}>
        No download machine yet. Add the machine with internet access in <Link component={RouterLink} to="/settings">Settings → GPU servers</Link> with
        role <b>Download machine</b>, then click “Test connection”: it checks everything a download needs.
      </Alert>}
      {tab === "list" ? <DownloadList machines={machines ?? []} canEdit={canEdit} /> : <NewModelsTab canEdit={canEdit} />}
      {adding && (tab === "list" ? <DownloadDialog onClose={() => setAdding(false)} /> : <AddWatchDialog onClose={() => setAdding(false)} />)}
    </Box>
  );
}

===== FILE: src/ModelEval/pages/Downloads/ModelDetailsDrawer.tsx =====
// One Hugging Face model in detail (Model downloads → a watched organization → a model): how big it is, its readable
// files as they are (README, config.json, generation_config.json, the tokenizer's settings, the chat template) and
// its quantized variants on Hugging Face. The worker reads it from Hugging Face when it is opened (the services
// machine reaches Hugging Face; the browser may not) and keeps it, so the next look is instant; Refresh reads it again.
import { useMemo, useState } from "react";
import { Link as RouterLink } from "../../router";
import {
  Alert, Box, Button, Chip, CircularProgress, Divider, Drawer, IconButton, Link, List, ListItemButton, ListItemText,
  Stack, Table, TableBody, TableCell, TableHead, TableRow, Tooltip, Typography,
} from "../../ui/compat";
import { Close, ArrowBack } from "../../ui/compat-icons";
import ReactMarkdown from "react-markdown";
import remarkGfm from "remark-gfm";
import { bytes, count, type ModelDetails, type ModelDownload } from "../../api/downloads";
import { dateTime } from "../../utils/format";
import { FS, MONO } from "../../theme/theme";
import { DownloadDialog } from "./DownloadDialog";
import { useModelDetails } from "./hooks";

const HF = "https://huggingface.co";
const mono = { fontFamily: MONO, fontSize: FS.small } as const;

function Stat({ label, value, sub }: { label: string; value: React.ReactNode; sub?: React.ReactNode }) {
  return (
    <Box sx={{ minWidth: 120 }}>
      <Typography variant="caption" color="text.secondary">{label}</Typography>
      <Typography sx={{ fontWeight: 700, fontSize: FS.title }}>{value}</Typography>
      {sub && <Typography variant="caption" color="text.secondary" component="div">{sub}</Typography>}
    </Box>
  );
}

function Summary({ d }: { d: ModelDetails }) {
  const gguf = d.gguf_versions ?? [];
  const dtypes = Object.entries(d.parameters_by_dtype ?? {}).sort((a, b) => b[1] - a[1]).map(([k]) => k).join(", ");
  return (
    <Box>
      <Stack direction="row" sx={{ flexWrap: "wrap", gap: 3, mt: 2 }}>
        {gguf.length ? (
          <Stat label="Model size" value={gguf.length > 1 ? `${bytes(d.model_bytes_min)} – ${bytes(d.model_bytes_max)}` : bytes(d.model_bytes_min)}
            sub={`per GGUF version (${gguf.length} version${gguf.length > 1 ? "s" : ""})`} />
        ) : (
          <Stat label="Model size" value={d.model_bytes ? bytes(d.model_bytes) : "—"}
            sub={d.weight_format ? `${d.weight_format} weights, ${d.weight_rule ?? ""}`.replace(/, $/, "") : undefined} />
        )}
        <Stat label="Safetensors files" value={d.safetensors_files ?? 0} />
        <Stat label="Parameters" value={count(d.parameters)} sub={dtypes || undefined} />
        <Stat label="Whole repository" value={d.total_bytes ? bytes(d.total_bytes) : "—"} sub={`${d.file_count ?? 0} files`} />
      </Stack>
      {d.other_weight_bytes ? (
        <Typography variant="caption" color="text.secondary" component="div" sx={{ mt: 1 }}>
          Also in the repository: {bytes(d.other_weight_bytes)} of other weight files (usually another copy of the same
          weights, e.g. original/ or consolidated.*). A download of everything takes {bytes(d.total_bytes)}; leave them out
          with Download → More options → Not these files.
        </Typography>
      ) : null}
      {gguf.length > 1 && (
        <Box sx={{ mt: 1.5, maxHeight: 260, overflow: "auto", border: 1, borderColor: "divider", borderRadius: 1 }}>
          <Table size="small" stickyHeader>
            <TableHead><TableRow><TableCell>GGUF version</TableCell><TableCell align="right">Files</TableCell><TableCell align="right">Size</TableCell></TableRow></TableHead>
            <TableBody>
              {gguf.map((g) => (
                <TableRow key={g.name}><TableCell sx={mono}>{g.name}</TableCell><TableCell align="right">{g.files}</TableCell>
                  <TableCell align="right">{bytes(g.bytes)}</TableCell></TableRow>
              ))}
            </TableBody>
          </Table>
          <Typography variant="caption" color="text.secondary" sx={{ px: 1 }}>Download lets you choose one version.</Typography>
        </Box>
      )}
      <Stack direction="row" sx={{ flexWrap: "wrap", gap: 0.75, mt: 1.5 }}>
        {[d.pipeline_tag, d.library_name, d.license && `license: ${d.license}`].filter(Boolean).map((t) => <Chip key={t} size="small" variant="outlined" label={t} />)}
        {d.quantization && <Chip size="small" color="secondary" variant="outlined" label={`quantized: ${d.quantization}`} />}
        {d.gated ? <Chip size="small" color="warning" variant="outlined" label={`gated (${d.gated === true ? "yes" : d.gated})`} /> : null}
        {d.private && <Chip size="small" variant="outlined" label="private" />}
        {d.created_at && <Chip size="small" variant="outlined" label={`made ${dateTime(d.created_at)}`} />}
      </Stack>
    </Box>
  );
}

/** README as it reads on Hugging Face, Markdown only: raw HTML in it (badges, banners) is left out entirely
 *  (skipHtml), images become links (nothing loads from elsewhere), relative links go to the repository. */
function Markdown({ d, text }: { d: ModelDetails; text: string }) {
  const href = (h?: string) => !h ? undefined : /^(https?:|mailto:|#)/.test(h) ? h : `${HF}/${d.repo_id}/blob/${d.sha ?? "main"}/${h.replace(/^\.?\//, "")}`;
  return (
    <Box sx={{
      fontSize: FS.body, lineHeight: 1.6, overflowWrap: "anywhere",
      "& h1": { fontSize: FS.title * 1.25, mt: 2, mb: 1 }, "& h2": { fontSize: FS.title * 1.1, mt: 2, mb: 1 },
      "& h3, & h4": { fontSize: FS.title, mt: 1.5, mb: 0.5 },
      "& pre": { p: 1.5, bgcolor: "action.hover", borderRadius: 1, overflowX: "auto", fontSize: FS.small },
      "& code": { fontFamily: MONO, fontSize: FS.small },
      "& table": { borderCollapse: "collapse", display: "block", overflowX: "auto", my: 1, fontSize: FS.small },
      "& th, & td": { border: 1, borderColor: "divider", px: 1, py: 0.5, textAlign: "left" },
      "& blockquote": { borderLeft: 3, borderColor: "divider", m: 0, pl: 1.5, color: "text.secondary" },
    }}>
      <ReactMarkdown remarkPlugins={[remarkGfm]} skipHtml components={{
        a: ({ href: h, children }) => <Link href={href(h)} target="_blank" rel="noreferrer">{children}</Link>,
        img: ({ src, alt }) => <Link href={href(src)} target="_blank" rel="noreferrer">[image{alt ? `: ${alt}` : ""}]</Link>,
      }}>{text}</ReactMarkdown>
    </Box>
  );
}

/** The file as it is. Only JSON written on one line is indented to be readable (parsing it can rewrite numbers:
 *  1e-06, very large integers), so a file that already has lines is never touched. */
function shown(name: string, text: string): string {
  if (!name.toLowerCase().endsWith(".json") || text.trim().includes("\n")) return text;
  try { return JSON.stringify(JSON.parse(text), null, 2); } catch { return text; }
}

function FilesView({ d }: { d: ModelDetails }) {
  const files = d.files ?? [];
  const [open, setOpen] = useState(files[0]?.name ?? "");
  const f = files.find((x) => x.name === open) ?? files[0];
  const text = useMemo(() => (f ? shown(f.name, f.text) : ""), [f]);
  if (!files.length) return <Typography variant="body2" color="text.secondary">No readable files were read.</Typography>;
  return (
    <Stack direction={{ xs: "column", sm: "row" }} spacing={2} alignItems="flex-start">
      <List dense disablePadding sx={{ width: { sm: 220 }, flexShrink: 0, border: 1, borderColor: "divider", borderRadius: 1, maxHeight: 520, overflowY: "auto" }}>
        {files.map((x) => (
          <ListItemButton key={x.name} selected={x.name === f?.name} onClick={() => setOpen(x.name)}>
            <ListItemText primary={x.name} secondary={x.size != null ? bytes(x.size) : undefined}
              primaryTypographyProps={{ sx: { ...mono, overflowWrap: "anywhere" } }} />
          </ListItemButton>
        ))}
        {(d.files_refused ?? []).map((n) => (
          <Tooltip key={n} title="Gated: accept the model's terms on huggingface.co with the token's account">
            <ListItemText primary={n} secondary="not readable (gated)" sx={{ px: 2, py: 0.5, opacity: 0.6 }}
              primaryTypographyProps={{ sx: { ...mono, overflowWrap: "anywhere" } }} />
          </Tooltip>
        ))}
        {(d.files_not_read ?? []).map((x) => (
          <ListItemText key={x.name} primary={<Link href={`${HF}/${d.repo_id}/blob/${d.sha ?? "main"}/${x.name}`} target="_blank" rel="noreferrer">{x.name}</Link>}
            secondary={x.why} sx={{ px: 2, py: 0.5 }} primaryTypographyProps={{ sx: { ...mono, overflowWrap: "anywhere" } }} />
        ))}
      </List>
      <Box sx={{ flex: 1, minWidth: 0, width: "100%" }}>
        {f && /\.md$/i.test(f.name)
          ? <Markdown d={d} text={f.text} />
          : <Box component="pre" sx={{ m: 0, p: 1.5, bgcolor: "action.hover", borderRadius: 1, overflow: "auto", maxHeight: 640, ...mono, whiteSpace: "pre" }}>{text}</Box>}
        {f?.cut && <Alert severity="info" sx={{ mt: 1 }}>Only the first 512 KB is shown: <Link href={`${HF}/${d.repo_id}/blob/${d.sha ?? "main"}/${f.name}`} target="_blank" rel="noreferrer">the whole file on Hugging Face</Link>.</Alert>}
      </Box>
    </Stack>
  );
}

function Variants({ d, canEdit, onOpen, onDownload }: {
  d: ModelDetails; canEdit: boolean; onOpen: (repo: string) => void; onDownload: (repo: string) => void;
}) {
  const v = d.variants ?? [];
  if (!v.length) return <Typography variant="body2" color="text.secondary">None on Hugging Face (no model names this one as the base it quantizes).</Typography>;
  return (
    <Box sx={{ maxHeight: 420, overflow: "auto" }}>
      <Table size="small" stickyHeader>
        <TableHead><TableRow><TableCell>Variant</TableCell><TableCell>Kind</TableCell><TableCell align="right">Downloads</TableCell><TableCell /></TableRow></TableHead>
        <TableBody>
          {v.map((x) => (
            <TableRow key={x.repo_id} hover>
              <TableCell sx={mono}>
                <Link component="button" onClick={() => onOpen(x.repo_id)} underline="hover" sx={{ ...mono, textAlign: "left" }}>{x.repo_id}</Link>
                {x.official && <Chip size="small" color="primary" variant="outlined" label="same organization" sx={{ ml: 1, height: 18 }} />}
                {x.gated ? <Chip size="small" variant="outlined" label="gated" sx={{ ml: 0.5, height: 18 }} /> : null}
              </TableCell>
              <TableCell sx={{ whiteSpace: "nowrap" }}>{x.kind ?? "—"}</TableCell>
              <TableCell align="right">{(x.downloads ?? 0).toLocaleString()}</TableCell>
              <TableCell align="right" sx={{ whiteSpace: "nowrap" }}>
                <Button size="small" onClick={() => onOpen(x.repo_id)}>Details</Button>
                {canEdit && <Button size="small" onClick={() => onDownload(x.repo_id)}>Download</Button>}
              </TableCell>
            </TableRow>
          ))}
        </TableBody>
      </Table>
    </Box>
  );
}

function Section({ title, sub, children }: { title: string; sub?: string; children: React.ReactNode }) {
  return (
    <Box sx={{ mt: 3 }}>
      <Stack direction="row" spacing={1} alignItems="baseline" sx={{ mb: 1 }}>
        <Typography sx={{ fontWeight: 700 }}>{title}</Typography>
        {sub && <Typography variant="caption" color="text.secondary">{sub}</Typography>}
      </Stack>
      {children}
    </Box>
  );
}

function ModelView({ repoId, watchModelId, canEdit, onOpen, onDownload, back, onClose }: {
  repoId: string; watchModelId?: number; canEdit: boolean; onOpen: (repo: string) => void;
  onDownload: (m: { repo_id: string; id?: number }) => void; back?: () => void; onClose: () => void;
}) {
  const { out, loading, error, busy, refresh, refreshing } = useModelDetails(repoId);
  const d = out?.details;
  const downloaded = (out?.downloads ?? []).some((x) => x.status !== "failed" && x.status !== "cancelled");
  return (
    <Box sx={{ p: 2.5 }}>
      <Stack direction="row" alignItems="flex-start" spacing={1}>
        {back && <IconButton size="small" onClick={back} aria-label="Back"><ArrowBack fontSize="small" /></IconButton>}
        <Box sx={{ flex: 1, minWidth: 0 }}>
          <Typography sx={{ fontWeight: 700, fontFamily: MONO, fontSize: FS.title, overflowWrap: "anywhere" }}>{repoId}</Typography>
          <Typography variant="caption" color="text.secondary">
            <Link href={`${HF}/${repoId}`} target="_blank" rel="noreferrer">Open on Hugging Face</Link>
            {out?.fetched_at && ` · read ${dateTime(out.fetched_at)}`}
          </Typography>
        </Box>
        <Button size="small" disabled={busy || refreshing} onClick={refresh}>{busy ? "Reading" : "Refresh"}</Button>
        {canEdit && <Button size="small" variant="contained" onClick={() => onDownload({ repo_id: repoId, id: watchModelId })}>
          {downloaded ? "Download again" : "Download"}</Button>}
        <IconButton size="small" onClick={onClose} aria-label="Close"><Close fontSize="small" /></IconButton>
      </Stack>
      {error && <Alert severity="error" sx={{ mt: 1.5 }}>{(error as Error).message}</Alert>}
      {out?.error && <Alert severity="warning" sx={{ mt: 1.5 }}>The last read failed: {out.error}{d ? " (showing what was read before)" : ""}</Alert>}
      {(loading || (busy && !d)) && (
        <Stack direction="row" spacing={1.5} alignItems="center" sx={{ my: 4 }}>
          <CircularProgress size={20} />
          <Typography variant="body2" color="text.secondary">Reading the model from Hugging Face (its files, README, config.json, quantized variants)</Typography>
        </Stack>
      )}
      {(() => {
        const all = out?.downloads ?? [];
        const done = all.filter((x) => x.status === "done");
        const going = all.filter((x) => x.status === "queued" || x.status === "running");
        const ended = all.filter((x) => x.status === "failed" || x.status === "cancelled");
        const line = (xs: typeof all) => xs.map((x) => `#${x.id} on ${x.machine ?? "?"}: ${x.path}`).join("; ");
        if (!all.length) return null;
        return (
          <Alert severity={done.length ? "success" : "info"} sx={{ mt: 1.5 }}>
            {done.length > 0 && <div>Downloaded here: {line(done)}.</div>}
            {going.length > 0 && <div>Downloading now: {line(going)}.</div>}
            {ended.length > 0 && <div>Earlier attempts that did not finish: {ended.map((x) => `#${x.id} ${x.status}`).join(", ")}.</div>}
            <Link component={RouterLink} to="/downloads">Model downloads</Link>
          </Alert>
        );
      })()}
      {d && (
        <>
          <Summary d={d} />
          {d.missing?.length ? <Alert severity="info" sx={{ mt: 1.5 }}>{d.missing.join(" · ")}</Alert> : null}
          <Divider sx={{ mt: 2.5 }} />
          <Section title="Files" sub="README, config.json and the other readable files, as they are">
            <FilesView key={repoId} d={d} />
          </Section>
          <Section title={`Quantized variants (${d.variants?.length ?? 0})`} sub="on Hugging Face, made from this model; same organization first, then most downloaded">
            <Variants d={d} canEdit={canEdit} onOpen={onOpen} onDownload={(r) => onDownload({ repo_id: r })} />
          </Section>
        </>
      )}
    </Box>
  );
}

/** The drawer: a model, and the variants opened from it (Back returns to the one before). */
export default function ModelDetailsDrawer({ repoId, watchModelId, canEdit, onClose }: {
  repoId: string; watchModelId?: number; canEdit: boolean; onClose: () => void;
}) {
  const [stack, setStack] = useState<string[]>([repoId]);
  const [downloading, setDownloading] = useState<{ repo_id: string; id?: number } | null>(null);
  const [started, setStarted] = useState<ModelDownload | null>(null);
  const top = stack[stack.length - 1];
  return (
    <Drawer anchor="right" open onClose={onClose} PaperProps={{ sx: { width: { xs: "100%", md: 860 } } }}>
      {downloading && <DownloadDialog repoId={downloading.repo_id} watchModelId={downloading.id} onClose={(x) => { setDownloading(null); if (x) setStarted(x); }} />}
      {started && <Alert severity="success" sx={{ m: 2.5, mb: 0 }} onClose={() => setStarted(null)}>
        {started.repo_id} is in the queue. <Link component={RouterLink} to="/downloads">See it under Downloads</Link>.
      </Alert>}
      <ModelView key={top} repoId={top} watchModelId={stack.length === 1 ? watchModelId : undefined} canEdit={canEdit}
        onOpen={(r) => setStack((s) => [...s, r])} onDownload={setDownloading}
        back={stack.length > 1 ? () => setStack((s) => s.slice(0, -1)) : undefined} onClose={onClose} />
    </Drawer>
  );
}

===== FILE: src/ModelEval/pages/Downloads/NewModelsTab.tsx =====
// New models in the Hugging Face organizations being watched: the worker looks at each one now and then and lists the
// models that appeared since (the first look only notes what is there).
import { useState } from "react";
import { Link as RouterLink } from "../../router";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import {
  Alert, Box, Button, Card, CardContent, Chip, Dialog, DialogActions, DialogContent, DialogTitle, Link, MenuItem, Stack, Table,
  TableBody, TableCell, TableHead, TableRow, TextField, Tooltip, Typography,
} from "../../ui/compat";
import { watchesApi } from "../../api/endpoints/huggingFace";
import { patterns, WATCH_INTERVALS, type ModelDownload, type Watch, type WatchModel } from "../../api/downloads";
import { dateTime } from "../../utils/format";
import { FS, MONO } from "../../theme/theme";
import { DownloadDialog } from "./DownloadDialog";
import ModelDetailsDrawer from "./ModelDetailsDrawer";
import RowMenu from "./RowMenu";

const mono = { fontFamily: MONO, fontSize: FS.small } as const;
const field = { sx: { ...mono, height: 40 } } as const;
const every = (min: number) => WATCH_INTERVALS.find(([m]) => m === min)?.[1] ?? `${min} min`;

function ago(iso: string | null): string {
  if (!iso) return "never";
  const min = Math.max(0, Math.round((Date.now() - Date.parse(iso)) / 60000));
  return min < 1 ? "just now" : min < 60 ? `${min} min ago` : min < 1440 ? `${Math.round(min / 60)} h ago` : `${Math.round(min / 1440)} d ago`;
}

export function AddWatchDialog({ onClose }: { onClose: () => void }) {
  const qc = useQueryClient();
  const [org, setOrg] = useState("");
  const [interval, setInterval] = useState(60);
  const [match, setMatch] = useState("");
  const add = useMutation({
    mutationFn: () => watchesApi.create({ org: org.trim(), interval_minutes: interval, match: patterns(match) }),
    onSuccess: () => { qc.invalidateQueries({ queryKey: ["hf-watches"] }); onClose(); },
  });
  return (
    <Dialog open onClose={onClose} maxWidth="sm" fullWidth>
      <DialogTitle>Watch an organization</DialogTitle>
      <DialogContent>
        <Stack spacing={2} sx={{ pt: 1 }}>
          <TextField autoFocus label="Organization or user on Hugging Face" value={org} onChange={(e) => setOrg(e.target.value)}
            placeholder="deepseek-ai" helperText="Its name or link. Models it publishes from now on are listed here" InputProps={field} />
          <TextField select label="Look every" value={interval} onChange={(e) => setInterval(Number(e.target.value))}>
            {WATCH_INTERVALS.map(([m, l]) => <MenuItem key={m} value={m}>{l}</MenuItem>)}
          </TextField>
          <TextField label="Only names like" value={match} onChange={(e) => setMatch(e.target.value)}
            placeholder="*Instruct*, *-FP8" helperText="Optional: name patterns; empty = every new model" InputProps={field} />
          {add.isError && <Alert severity="error">{(add.error as Error).message}</Alert>}
        </Stack>
      </DialogContent>
      <DialogActions sx={{ px: 3, pb: 2 }}>
        <Button onClick={onClose}>Close</Button>
        <Button variant="contained" disabled={!org.trim() || add.isPending} onClick={() => add.mutate()}>Watch</Button>
      </DialogActions>
    </Dialog>
  );
}

function Status({ m }: { m: WatchModel }) {
  if (m.status === "new") return m.matched ? <Chip size="small" color="info" label="new" />
    : <Tooltip title="Does not fit this organization's name filter"><Chip size="small" variant="outlined" label="new · not in filter" /></Tooltip>;
  return <Chip size="small" variant="outlined" label={m.status !== "downloaded" ? m.status : m.download_id ? `download #${m.download_id}` : "downloaded"} />;
}

function Organization({ w, canEdit, onDownload, onOpen }: {
  w: Watch; canEdit: boolean; onDownload: (m: WatchModel) => void; onOpen: (m: WatchModel) => void;
}) {
  const qc = useQueryClient();
  const run = useMutation({ mutationFn: (f: () => Promise<unknown>) => f(), onSettled: () => qc.invalidateQueries({ queryKey: ["hf-watches"] }) });
  const [earlier, setEarlier] = useState(false);
  const fresh = w.models.filter((m) => m.status === "new"), others = w.models.filter((m) => m.status !== "new");
  const shown = earlier ? [...fresh, ...others] : fresh;
  return (
    <Card sx={{ mb: 2 }} data-watch={w.org}>
      <CardContent>
        <Stack direction="row" spacing={1.5} alignItems="center">
          <Box sx={{ flex: 1, minWidth: 0 }}>
            <Stack direction="row" spacing={1} alignItems="center">
              <Typography sx={{ fontSize: FS.title, fontWeight: 700, overflowWrap: "anywhere" }}>{w.org}</Typography>
              {!w.enabled && <Chip size="small" variant="outlined" label="paused" />}
            </Stack>
            <Typography variant="caption" color="text.secondary" component="div">
              {w.check_now ? "Looking now" : w.last_checked_at ? `Looked ${ago(w.last_checked_at)}` : "Not looked yet"}, every {every(w.interval_minutes)}
              {w.match?.length ? <> · only names like <Box component="span" sx={mono}>{w.match.join(", ")}</Box></> : null}
              {!w.baseline_done ? " · the first look only notes the models already there" : null}
            </Typography>
          </Box>
          <Button size="small" component={RouterLink} to={`/downloads/orgs/${w.id}`} disabled={!w.baseline_done}>
            {w.baseline_done ? `Browse all ${w.models_seen.toLocaleString()} models` : "Browse all models"}</Button>
          <RowMenu of={w.org} actions={[
            canEdit && { label: "Look now", disabled: !w.enabled || w.check_now, onClick: () => run.mutate(() => watchesApi.checkNow(w.id)) },
            canEdit && { label: w.enabled ? "Pause" : "Resume", onClick: () => run.mutate(() => watchesApi.setEnabled(w.id, !w.enabled)) },
            canEdit && fresh.length > 0 && { label: "Dismiss all new models", onClick: () => run.mutate(() => watchesApi.dismissAll(w.id)) },
            others.length > 0 && { label: earlier ? "Hide earlier models" : `Show ${others.length} earlier model${others.length === 1 ? "" : "s"}`, hint: "Downloaded or dismissed", onClick: () => setEarlier(!earlier) },
            { label: "Open on Hugging Face", href: `https://huggingface.co/${w.org}` },
            canEdit && { label: "Stop watching", hint: "Downloaded models stay", onClick: () => run.mutate(() => watchesApi.remove(w.id)) },
          ]} />
        </Stack>
        {w.last_error && <Alert severity="warning" sx={{ mt: 1 }}>Last look failed: {w.last_error}</Alert>}
        {run.isError && <Alert severity="error" sx={{ mt: 1 }}>{(run.error as Error).message}</Alert>}
        {!shown.length && w.baseline_done && <Typography variant="body2" color="text.secondary" sx={{ mt: 1 }}>No new models.</Typography>}
        {shown.length > 0 && (
          <Box sx={{ mt: 1, overflowX: "auto" }}>
            <Table size="small" sx={{ tableLayout: "fixed", minWidth: 860 }}>
              <TableHead><TableRow><TableCell>Model</TableCell><TableCell sx={{ width: 180 }}>Made on Hugging Face</TableCell><TableCell sx={{ width: "22%" }}>Kind</TableCell><TableCell sx={{ width: 130 }}>Status</TableCell><TableCell sx={{ width: 200 }} /></TableRow></TableHead>
              <TableBody>
                {shown.map((m) => (
                  <TableRow key={m.id}>
                    <TableCell>
                      <Link component="button" onClick={() => onOpen(m)} underline="hover" sx={{ ...mono, textAlign: "left", overflowWrap: "anywhere" }}>{m.repo_id.split("/").slice(1).join("/")}</Link>
                      {m.info?.gated ? <Chip size="small" label="gated" variant="outlined" sx={{ ml: 1, height: 18 }} /> : null}
                      {m.info?.private ? <Chip size="small" label="private" variant="outlined" sx={{ ml: 0.5, height: 18 }} /> : null}
                      {m.info?.base_model && <Typography variant="caption" component="div" color="text.secondary" sx={{ overflowWrap: "anywhere" }}>from {m.info.base_model}</Typography>}
                    </TableCell>
                    <TableCell sx={{ whiteSpace: "nowrap" }}>{m.created_at_hf ? dateTime(m.created_at_hf) : "—"}</TableCell>
                    <TableCell sx={{ fontSize: FS.small }}>{[m.info?.pipeline_tag, m.info?.library_name].filter(Boolean).join(" · ") || "—"}</TableCell>
                    <TableCell><Status m={m} /></TableCell>
                    <TableCell align="right" sx={{ whiteSpace: "nowrap" }}>
                      {canEdit && m.status === "new" && <Button size="small" color="inherit" onClick={() => run.mutate(() => watchesApi.dismissModel(m.id))}>Dismiss</Button>}
                      {canEdit && m.status !== "downloaded" && <Button size="small" onClick={() => onDownload(m)}>Download</Button>}
                    </TableCell>
                  </TableRow>
                ))}
              </TableBody>
            </Table>
          </Box>
        )}
      </CardContent>
    </Card>
  );
}

export default function NewModelsTab({ canEdit }: { canEdit: boolean }) {
  const { data, error } = useQuery({
    queryKey: ["hf-watches"], queryFn: () => watchesApi.list(),
    refetchInterval: (q) => ((q.state.data ?? []).some((w) => w.check_now || (w.enabled && !w.last_checked_at)) ? 3000 : 60_000),
  });
  const [picked, setPicked] = useState<WatchModel | null>(null);
  const [opened, setOpened] = useState<WatchModel | null>(null);
  const [started, setStarted] = useState<ModelDownload | null>(null);
  return (
    <>
      {error && <Alert severity="error" sx={{ mb: 2 }}>{(error as Error).message}</Alert>}
      {started && <Alert severity="success" sx={{ mb: 2 }} onClose={() => setStarted(null)}>
        {started.repo_id} is in the queue. <Link component={RouterLink} to="/downloads">See it under Downloads</Link>.</Alert>}
      {data && !data.length && <Typography color="text.secondary">
        No organization watched yet. Watch one, such as Qwen or deepseek-ai, and the models it publishes from then on are listed here.</Typography>}
      {(data ?? []).map((w) => <Organization key={w.id} w={w} canEdit={canEdit} onDownload={setPicked} onOpen={setOpened} />)}
      {picked && <DownloadDialog repoId={picked.repo_id} watchModelId={picked.id} onClose={(d) => { setPicked(null); if (d) setStarted(d); }} />}
      {opened && <ModelDetailsDrawer repoId={opened.repo_id} watchModelId={opened.id} canEdit={canEdit} onClose={() => setOpened(null)} />}
    </>
  );
}

===== FILE: src/ModelEval/pages/Downloads/OrgBrowsePage.tsx =====
// Every model of a watched Hugging Face organization (Model downloads → a watched organization → Browse): searchable,
// filtered and sorted, from what the watch recorded (no request to Hugging Face). A model opens in the details drawer.
// The search, filters, sort and page live in the address, so a view can be bookmarked or sent.
import { useEffect, useState } from "react";
import { Link as RouterLink, useParams, useSearchParams } from "../../router";
import { useQuery } from "@tanstack/react-query";
import {
  Alert, Box, Card, CardContent, Chip, Grid, Link, MenuItem, Stack, Table, TableBody, TableCell, TableHead,
  TablePagination, TableRow, TextField, Typography,
} from "../../ui/compat";
import { watchesApi } from "../../api/endpoints/huggingFace";
import type { WatchModel } from "../../api/downloads";
import { useMe } from "../../hooks/useAuth";
import { dateTime } from "../../utils/format";
import { FS, MONO } from "../../theme/theme";
import ModelDetailsDrawer from "./ModelDetailsDrawer";

const mono = { fontFamily: MONO, fontSize: FS.small } as const;
const SORTS: [string, string][] = [["newest", "Newest first"], ["oldest", "Oldest first"], ["downloads", "Most downloaded"],
  ["likes", "Most liked"], ["name", "Name"]];
const STATUS: [string, string][] = [["", "Any"], ["new", "New"], ["seen", "Known (seen)"], ["downloaded", "Downloaded here"], ["dismissed", "Dismissed"]];

function Status({ m }: { m: WatchModel }) {
  if (m.status === "new") return <Chip size="small" color="info" label={m.matched ? "new" : "new · not in filter"} />;
  if (m.status === "downloaded") return <Chip size="small" color="success" variant="outlined" label="downloaded" />;
  if (m.status === "dismissed") return <Chip size="small" variant="outlined" label="dismissed" />;
  return null;
}

export default function OrgBrowsePage() {
  const watchId = Number(useParams().watchId);
  const [params, setParams] = useSearchParams();
  const { data: me } = useMe();
  const canEdit = me?.role === "admin" || me?.role === "submitter";
  const q = params.get("q") ?? "";
  const [typed, setTyped] = useState(q);
  const set = (k: string, v: string, keepPage = false) => setParams((p) => {
    const n = new URLSearchParams(p);
    if (v) n.set(k, v); else n.delete(k);
    if (!keepPage) n.delete("page");
    return n;
  }, { replace: true });
  useEffect(() => {                                    // search as you type, a moment after the last key
    const t = setTimeout(() => { if (typed !== q) set("q", typed); }, 300);
    return () => clearTimeout(t);
  }, [typed]);   // eslint-disable-line react-hooks/exhaustive-deps
  const asked = Number(params.get("page") ?? 0);
  const page = Number.isInteger(asked) && asked > 0 ? asked : 0;          // not a number, or negative: the first page
  const [rows, setRows] = useState(50);
  const filters = { q, status: params.get("status") ?? "", task: params.get("task") ?? "", library: params.get("library") ?? "",
                    sort: params.get("sort") ?? "newest" };
  const query = new URLSearchParams({ ...filters, offset: String(page * rows), limit: String(rows) });
  const { data, error, isFetching, isPlaceholderData } = useQuery({
    queryKey: ["hf-watch-browse", watchId, query.toString()], queryFn: () => watchesApi.models(watchId, query),
    placeholderData: (prev) => prev,
  });
  // a page past the end (an old bookmark, or fewer results than before): the last page that has models
  const last = data && !isPlaceholderData ? Math.max(0, Math.ceil(data.total / rows) - 1) : null;
  useEffect(() => {
    if (last != null && page > last) set("page", last ? String(last) : "", true);
  }, [last, page]);   // eslint-disable-line react-hooks/exhaustive-deps
  const [open, setOpen] = useState<WatchModel | null>(null);
  return (
    <Box>
      <Link component={RouterLink} to="/downloads/new-models" underline="hover" variant="body2">← New models</Link>
      <Stack direction="row" alignItems="baseline" spacing={1.5} sx={{ mt: 1, mb: 2, flexWrap: "wrap" }}>
        <Typography sx={{ fontSize: FS.title * 1.25, fontWeight: 700 }}>{data?.org ?? " "}</Typography>
        {data && <Typography variant="body2" color="text.secondary">
          {data.all.toLocaleString()} models recorded{data.statuses.new ? ` · ${data.statuses.new} new` : ""}
          {data.statuses.downloaded ? ` · ${data.statuses.downloaded} downloaded here` : ""}
        </Typography>}
        {data && <Link href={`https://huggingface.co/${data.org}`} target="_blank" rel="noreferrer" variant="body2">on Hugging Face</Link>}
      </Stack>
      {error && <Alert severity="error" sx={{ mb: 2 }}>{(error as Error).message}</Alert>}
      <Card>
        <CardContent>
          <Grid container spacing={1.5} sx={{ mb: 1 }}>
            <Grid item xs={12} md={4}>
              <TextField label="Search" value={typed} onChange={(e) => setTyped(e.target.value)} placeholder="e.g. instruct fp8"
                helperText="Words in the model's name" InputProps={{ sx: mono }} />
            </Grid>
            <Grid item xs={6} md={2}>
              <TextField select label="Task" value={filters.task} onChange={(e) => set("task", e.target.value)} helperText=" ">
                <MenuItem value="">Any</MenuItem>
                {(data?.tasks ?? []).map((t) => <MenuItem key={t.name} value={t.name}>{t.name} ({t.count})</MenuItem>)}
              </TextField>
            </Grid>
            <Grid item xs={6} md={2}>
              <TextField select label="Library" value={filters.library} onChange={(e) => set("library", e.target.value)} helperText=" ">
                <MenuItem value="">Any</MenuItem>
                {(data?.libraries ?? []).map((t) => <MenuItem key={t.name} value={t.name}>{t.name} ({t.count})</MenuItem>)}
              </TextField>
            </Grid>
            <Grid item xs={6} md={2}>
              <TextField select label="Status" value={filters.status} onChange={(e) => set("status", e.target.value)} helperText=" ">
                {STATUS.map(([v, l]) => <MenuItem key={v} value={v}>{l}{v && data?.statuses[v] ? ` (${data.statuses[v]})` : ""}</MenuItem>)}
              </TextField>
            </Grid>
            <Grid item xs={6} md={2}>
              <TextField select label="Sort" value={filters.sort} onChange={(e) => set("sort", e.target.value)} helperText=" ">
                {SORTS.map(([v, l]) => <MenuItem key={v} value={v}>{l}</MenuItem>)}
              </TextField>
            </Grid>
          </Grid>
          <Box sx={{ overflowX: "auto", opacity: isFetching ? 0.7 : 1 }}>
            <Table size="small">
              <TableHead><TableRow>
                <TableCell>Model</TableCell><TableCell>Made on Hugging Face</TableCell><TableCell>Task · library</TableCell>
                <TableCell align="right">Downloads</TableCell><TableCell align="right">Likes</TableCell><TableCell />
              </TableRow></TableHead>
              <TableBody>
                {(data?.items ?? []).map((m) => (
                  <TableRow key={m.id} hover sx={{ cursor: "pointer" }} onClick={() => setOpen(m)}>
                    <TableCell sx={{ ...mono, minWidth: 180 }}>
                      <Link component="button" underline="hover" sx={{ ...mono, textAlign: "left" }}>{m.repo_id.split("/").slice(1).join("/")}</Link>
                      {m.info?.gated ? <Chip size="small" label="gated" variant="outlined" sx={{ ml: 1, height: 18 }} /> : null}
                      {m.info?.private ? <Chip size="small" label="private" variant="outlined" sx={{ ml: 0.5, height: 18 }} /> : null}
                      {m.info?.base_model && <Typography variant="caption" component="div" color="text.secondary">from {m.info.base_model}</Typography>}
                    </TableCell>
                    <TableCell sx={{ whiteSpace: "nowrap" }}>{m.created_at_hf ? dateTime(m.created_at_hf) : "—"}</TableCell>
                    <TableCell sx={{ fontSize: FS.small }}>{[m.info?.pipeline_tag, m.info?.library_name].filter(Boolean).join(" · ") || "—"}</TableCell>
                    <TableCell align="right">{(m.info?.downloads ?? 0).toLocaleString()}</TableCell>
                    <TableCell align="right">{(m.info?.likes ?? 0).toLocaleString()}</TableCell>
                    <TableCell align="right"><Status m={m} /></TableCell>
                  </TableRow>
                ))}
                {data && !data.items.length && (
                  <TableRow><TableCell colSpan={6}><Typography variant="body2" color="text.secondary" sx={{ py: 2 }}>
                    {data.all ? "No model fits the search and filters." : "Nothing recorded yet: the watch takes stock at its first look."}
                  </Typography></TableCell></TableRow>
                )}
              </TableBody>
            </Table>
          </Box>
          <TablePagination component="div" count={data?.total ?? 0} page={Math.min(page, Math.max(0, Math.ceil((data?.total ?? 0) / rows) - 1))}
            rowsPerPage={rows} rowsPerPageOptions={[25, 50, 100, 200]}
            onPageChange={(_, p) => set("page", p ? String(p) : "", true)}
            onRowsPerPageChange={(e) => { setRows(Number(e.target.value)); set("page", ""); }} />
          <Typography variant="caption" color="text.secondary">
            Downloads (last 30 days) and likes are as of the watch's look that last listed the model; open a model for its files,
            README, config and quantized variants.
          </Typography>
        </CardContent>
      </Card>
      {open && <ModelDetailsDrawer repoId={open.repo_id} watchModelId={open.id} canEdit={canEdit} onClose={() => setOpen(null)} />}
    </Box>
  );
}

===== FILE: src/ModelEval/pages/Downloads/RowMenu.tsx =====
// The "⋮" of a row: everything that is not its main action.
import { useState } from "react";
import { Link as RouterLink } from "../../router";
import { IconButton, ListItemText, Menu, MenuItem } from "../../ui/compat";
import { MoreVert } from "../../ui/compat-icons";

export interface RowAction { label: string; hint?: string; disabled?: boolean; to?: string; href?: string; onClick?: () => void }

export default function RowMenu({ of, actions }: { of: string; actions: (RowAction | false | null | undefined)[] }) {
  const [at, setAt] = useState<HTMLElement | null>(null);
  const shown = actions.filter(Boolean) as RowAction[];
  return (
    <>
      <IconButton size="small" aria-label={`More actions for ${of}`} aria-haspopup="menu" onClick={(e) => setAt(e.currentTarget)}><MoreVert fontSize="small" /></IconButton>
      <Menu anchorEl={at} open={!!at} onClose={() => setAt(null)} anchorOrigin={{ vertical: "bottom", horizontal: "right" }} transformOrigin={{ vertical: "top", horizontal: "right" }}>
        {shown.map((a) => (
          <MenuItem key={a.label} dense disabled={a.disabled} onClick={() => { setAt(null); a.onClick?.(); }}
            {...(a.to ? { component: RouterLink, to: a.to } : a.href ? { component: "a", href: a.href, target: "_blank", rel: "noreferrer" } : {})}>
            <ListItemText primary={a.label} secondary={a.hint} />
          </MenuItem>
        ))}
      </Menu>
    </>
  );
}

===== FILE: src/ModelEval/pages/Downloads/hooks.ts =====
// What the Model downloads pages read from the server.
import { useEffect, useRef, useState } from "react";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { downloadsApi } from "../../api/endpoints/downloads";
import { hfModelsApi, watchesApi } from "../../api/endpoints/huggingFace";
import { tasksApi } from "../../api/endpoints/tasks";
import type { ModelDownload } from "../../api/downloads";

export const useMachines = () => useQuery({ queryKey: ["download-machines"], queryFn: () => downloadsApi.machines() });

export const useDownloadDefaults = () =>
  useQuery({ queryKey: ["download-defaults"], queryFn: () => downloadsApi.defaults() });

/** New models in watched organizations: the badge in the menu and on the tab. */
export const useWatchNewCount = () =>
  useQuery({ queryKey: ["hf-watches", "new"], queryFn: () => watchesApi.newCount(), refetchInterval: 60_000 });

/** After a download or copy was started or changed: everything that shows it. */
export function useRefreshDownloads() {
  const qc = useQueryClient();
  return () => ["downloads", "download", "hf-watches", "hf-watch-browse", "hf-model-details"].forEach((k) => qc.invalidateQueries({ queryKey: [k] }));
}

/** What Hugging Face says about a model: the kept details at once; a read by the worker when there are none or they
 *  are a day old. An empty repoId reads nothing. */
export function useModelDetails(repoId: string) {
  const qc = useQueryClient();
  const key = ["hf-model-details", repoId];
  const details = useQuery({ queryKey: key, enabled: !!repoId, queryFn: () => hfModelsApi.details(repoId) });
  const read = useMutation({
    mutationFn: (x: { repo: string; refresh: boolean }) => hfModelsApi.readDetails({ repo_id: x.repo, refresh: x.refresh }),
    onSuccess: (d, x) => qc.setQueryData(["hf-model-details", x.repo], d),
  });
  const taskId = (repoId && details.data?.task_id) || null;
  const task = useQuery({
    queryKey: ["task", taskId], enabled: taskId != null, queryFn: () => tasksApi.get(taskId!),
    refetchInterval: (q) => (q.state.data && !["queued", "running"].includes(q.state.data.status) ? false : 1500),
  });
  const ended = !!task.data && !["queued", "running"].includes(task.data.status);
  useEffect(() => { if (ended) qc.invalidateQueries({ queryKey: key }); }, [ended]);   // eslint-disable-line react-hooks/exhaustive-deps
  const [asked, setAsked] = useState("");                                             // the model read when it was not kept
  useEffect(() => {
    if (repoId && asked !== repoId && details.data && !details.data.fresh && details.data.task_id == null) {
      setAsked(repoId); read.mutate({ repo: repoId, refresh: false });
    }
  }, [asked, repoId, details.data]);   // eslint-disable-line react-hooks/exhaustive-deps
  const mine = read.variables?.repo === repoId;                                       // not an earlier model's read
  return { out: repoId ? details.data : undefined, loading: details.isLoading, error: details.error ?? (mine ? read.error : null),
           busy: taskId != null && !ended, refresh: () => read.mutate({ repo: repoId, refresh: true }), refreshing: mine && read.isPending };
}

/** "about 53 min left", from the speed seen while the page is open (nothing until it has watched for 20 s). */
export function useTimeLeft(d: ModelDownload): string | null {
  const seen = useRef<{ t: number; b: number }[]>([]);
  const running = d.status === "running" && d.action === "download" && d.verify_result?.state !== "running";
  const last = seen.current[seen.current.length - 1];
  if (!running || (last && (d.bytes_done ?? 0) < last.b)) seen.current = [];
  else if (d.bytes_done != null && (!last || d.bytes_done > last.b)) seen.current = [...seen.current, { t: Date.now(), b: d.bytes_done }].slice(-40);
  const first = seen.current[0], now = seen.current[seen.current.length - 1];
  if (!running || !d.bytes_total || !first || now.t - first.t < 20_000 || Date.now() - now.t > 60_000) return null;
  const min = (d.bytes_total - now.b) / ((now.b - first.b) / (now.t - first.t)) / 60_000;
  return min < 1 ? "less than a minute left" : min < 90 ? `about ${Math.round(min)} min left` : `about ${(min / 60).toFixed(1)} h left`;
}

===== FILE: src/ModelEval/pages/Downloads/state.ts =====
// What a download's row says: one sentence, one bar, one main action. Kept apart from the page so it can be tested.
import { ACTIVE, bytes, type Machine, type ModelCopy, type ModelDownload } from "../../api/downloads";

export type MainAction = "cancel" | "retry" | "cancel-copies" | "retry-copies" | "use" | "copy";
export interface RowState {
  text: string; note?: string; tone: "plain" | "good" | "bad" | "warn";
  percent?: number | null;                 // a bar: null = working, how far is not known
  action: MainAction;
}

const names = (xs: (string | null)[]) => {
  const n = xs.map((x) => x ?? "a removed server");
  return n.length > 1 ? `${n.slice(0, -1).join(", ")} and ${n[n.length - 1]}` : n[0] ?? "";
};

/** The server jobs run on: the first enabled one with role "test" (the same rule as the Submit page and the API). */
export const testServer = (machines: Machine[]) =>
  [...machines].sort((a, b) => a.id - b.id).find((m) => m.enabled && m.role === "test");

/** The model's folder on the test server, or null when it is not (completely) there: only then can a job use it. */
export function jobPath(d: ModelDownload, test: Machine | undefined): string | null {
  if (!test) return null;
  if (d.server_id === test.id) return d.status === "done" ? d.path : null;
  return d.transfers.find((t) => t.server_id === test.id && t.status === "done")?.dest_path ?? null;
}

const of = (done: number | null, total: number | null, pct: number | null) =>
  total ? `${bytes(done ?? 0)} of ${bytes(total)}${pct != null ? ` · ${pct}%` : ""}` : done ? `${bytes(done)} so far` : "Starting";

function checked(d: ModelDownload): { text: string; warn: boolean } {
  const v = d.verify_result;
  // a check asked for later that did not run or was stopped: the message says why
  if (/^Integrity check (not run|cancelled)/.test(d.message ?? "")) return { text: d.message!, warn: true };
  if (v?.state === "ok") return { text: "files checked", warn: false };
  if (v?.state === "unavailable") return { text: `files not checked: ${v.reason ?? "Hugging Face lists no hashes for them"}`, warn: true };
  return { text: d.verify ? "" : "files not checked", warn: false };
}

/** The app's messages start small ("the disk is full"): a sentence of its own starts with a capital. */
const cap = (x: string) => x.charAt(0).toUpperCase() + x.slice(1);

export function rowState(d: ModelDownload, test: Machine | undefined): RowState {
  const s = said(d, test);
  return { ...s, text: cap(s.text), note: s.note && cap(s.note) };
}

function said(d: ModelDownload, test: Machine | undefined): RowState {
  const going = d.transfers.filter((t) => ACTIVE.includes(t.status));
  const ended = d.transfers.filter((t) => t.status === "failed" || t.status === "cancelled");
  const ready = d.transfers.filter((t) => t.status === "done");
  const then = going.length ? `Then copied to ${names(going.map((t) => t.server_name))}` : undefined;
  if (d.status === "queued") return { text: d.message || "Queued", note: then, tone: "plain", action: "cancel" };
  if (d.status === "running") {
    const v = d.verify_result;
    if (d.action === "verify" || v?.state === "running") {
      const pct = v?.bytes_total ? Math.round((100 * (v.bytes_done ?? 0)) / v.bytes_total) : null;
      return { text: `Checking the files against Hugging Face${pct != null ? ` · ${pct}%` : ""}`, note: then, tone: "plain", percent: pct, action: "cancel" };
    }
    const word = /^(cannot look at|Cancelling)/.test(d.message ?? "") ? d.message! : undefined;     // not the tool's own progress line
    return { text: of(d.bytes_done, d.bytes_total, d.percent), note: word ?? then, tone: "plain", percent: d.percent, action: "cancel" };
  }
  const far = d.bytes_done && d.bytes_total && d.bytes_done < d.bytes_total ? `at ${of(d.bytes_done, d.bytes_total, null)}` : "";
  if (d.status === "failed") return { text: d.message || "The download failed", note: far && `Stopped ${far}`, tone: "bad", action: "retry" };
  if (d.status === "cancelled") return { text: `Cancelled ${far}`.trim(), tone: "plain", action: "retry" };

  // downloaded: what its copies do decides
  const failed = ended.filter((t) => t.status === "failed");
  const problem = failed.length
    ? `The copy to ${names(failed.map((t) => t.server_name))} failed${failed.length === 1 && failed[0].message ? `: ${failed[0].message}` : ""}`
    : ended.length ? `The copy to ${names(ended.map((t) => t.server_name))} was cancelled` : undefined;
  if (going.length) {
    const sum = (f: (t: ModelCopy) => number | null) => going.reduce((n, t) => n + (f(t) ?? 0), 0);
    const known = going.every((t) => t.bytes_total);
    const pct = known ? Math.round((1000 * sum((t) => t.bytes_done)) / sum((t) => t.bytes_total)) / 10 : null;
    const started = going.some((t) => t.status === "running");
    const word = going.map((t) => t.message ?? "").find((m) => /^(cannot look at|waiting:|Cancelling)/.test(m));
    return { text: `Downloaded. ${started ? "Copying to" : "Waiting to copy to"} ${names(going.map((t) => t.server_name))}${started && pct != null ? ` · ${pct}%` : ""}`,
             note: problem ?? word, tone: "plain", percent: started ? pct : undefined, action: "cancel-copies" };
  }
  const size = bytes(d.bytes_total ?? d.bytes_done), c = checked(d);
  const where = ready.length ? `Ready on ${names(ready.map((t) => t.server_name))}` : `On ${d.server_name ?? "a removed server"} only`;
  const text = [where, size, c.warn ? "" : c.text].filter(Boolean).join(" · ");
  if (problem) return { text: problem, note: text, tone: failed.length ? "bad" : "warn", action: "retry-copies" };
  return { text, note: c.warn ? c.text : undefined, tone: c.warn ? "warn" : ready.length ? "good" : "plain", action: jobPath(d, test) ? "use" : "copy" };
}

// ---------------------------------------------------------------- the form: a pasted address, and GGUF versions

export interface ParsedModel { repo: string; revision: string; inside: string }

/** Qwen/Qwen3-0.6B, or any huggingface.co address of the model: its page, a branch, a folder or one file in it. */
export function parseModel(text: string): ParsedModel {
  const t = text.trim();
  const isLink = /^(https?:\/\/)?(www\.)?(huggingface\.co|hf\.co)\//i.test(t);
  if (!isLink) return { repo: t.replace(/\/+$/, ""), revision: "", inside: "" };
  const parts = t.replace(/^(https?:\/\/)?(www\.)?(huggingface\.co|hf\.co)\/(models\/)?/i, "").replace(/[?#].*$/, "").split("/").filter(Boolean)
    .map((p) => { try { return decodeURIComponent(p); } catch { return p; } });
  const at = parts.findIndex((p, i) => i > 0 && ["tree", "blob", "resolve"].includes(p));
  if (at < 0) return { repo: parts.slice(0, 2).join("/"), revision: "", inside: "" };
  return { repo: parts.slice(0, at).join("/"), revision: parts[at + 1] ?? "", inside: parts.slice(at + 2).join("/") };
}

export interface GgufVersion { name: string; bytes: number; files: number }
const stem = (name: string) => name.replace(/\.gguf$/i, "");
const base = (name: string) => name.split("/").pop() ?? name;

/** Short names for a repository's versions: "Qwen4-35B-A3B-UD-Q6_K_XL.gguf" of Qwen4-35B-A3B-GGUF is "UD-Q6_K_XL". */
export function versionLabels(repo: string, versions: GgufVersion[]): Record<string, string> {
  const model = base(repo).replace(/[-_.]gguf$/i, "").toLowerCase();
  const short = (n: string) => {
    const s = stem(base(n));
    const rest = s.toLowerCase().startsWith(model) ? s.slice(model.length).replace(/^[-_.]+/, "") : s;
    return rest || s;
  };
  const all = versions.map((v) => short(v.name));
  return Object.fromEntries(versions.map((v, i) => [v.name, all.filter((x) => x === all[i]).length > 1 ? stem(v.name) : all[i]]));
}

/** The files of one version, whole or split in parts, and the small ones that go with any version. Exact names: "Q4_K"
 *  must not also fetch "Q4_K_M". */
export function versionFiles(name: string): string[] {
  const s = stem(name).replace(/\[/g, "[[]"), ext = name.slice(-5);
  return [`${s}${ext}`, `${s}-?????-of-?????${ext}`, "*mmproj*", "*.json", "*.jinja"];
}

/** The version a pasted address points into: its folder, its file, or one part of it. */
export function versionAt(inside: string, versions: GgufVersion[]): string {
  const x = inside.toLowerCase().replace(/-\d{5}-of-\d{5}(?=\.gguf$)/, "");
  if (!x) return "";
  const hits = versions.filter((v) => v.name.toLowerCase() === x || v.name.toLowerCase().startsWith(`${x}/`));
  return hits.length === 1 ? hits[0].name : "";
}

===== FILE: src/ModelEval/pages/Explorer/ExplorerPage.tsx =====
import { Fragment, useLayoutEffect, useMemo, useRef, useState } from "react";
import { useNavigate } from "../../router";
import { useQuery } from "@tanstack/react-query";
import { Alert, Button, Card, CardBody, Col, Grid, IconButton, Loading, Segmented, Select, Table, TextField, cx } from "../../ui";
import AgentSource from "../../components/common/AgentSource";
import { ArrowRightIcon, CheckIcon, CopyIcon, ExpandLessIcon, ExpandMoreIcon, ExploreIcon, SearchIcon, TrophyIcon } from "../../ui/icons";
import { trialsApi } from "../../api/endpoints/trials";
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
  const { data, isLoading, error } = useQuery({ queryKey: ["explorer", qs], queryFn: () => trialsApi.search(new URLSearchParams(qs)) });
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
                const best = !!r.chosen;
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
                          {best && <span className="tx-best" title={`The configuration job #${r.job_id} chose`}><TrophyIcon size={14} /></span>}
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
          <div><span>tok/s/GPU</span><b className="num">{num(r.tps_per_gpu)}{best && <em className="tx-best-l">chosen by the job</em>}</b></div>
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

===== FILE: src/ModelEval/pages/Jobs/AccuracySampling.tsx =====
// Overview: this job's GSM8K next to the same model's GSM8K at other sampling settings (earlier jobs), against
// the target, with the maker's sampling advice from the model card for reference. It answers "did the sampling
// settings cost accuracy?" — e.g. the card's chat settings (temperature 1.0, presence penalty 2.0) vs ours (0, 0).
import { DISPLAY } from "../../theme/theme";
import { Badge, Card, CardBody, Link, UrlLink, useUp } from "../../ui";
import { InfoIcon } from "../../ui/icons";
import type { JobDetail, SamplingRun } from "../../api/jobs";
import { C, ChartTitle } from "../../components/common/chartKit";
import { GrowBar, adviceDiff, cardOf, pickAdvice, useAgentRuns, useCountUp } from "../../components/agent/modelCard";
import { accPct, pp } from "../../utils/format";

const fmt = (v: number | null) => (v === null ? "default" : String(+v.toFixed(2)));
const settingsText = (r: SamplingRun) => `temp ${fmt(r.temperature)} · presence ${fmt(r.presence_penalty)}${r.top_k !== null ? ` · top-k ${r.top_k}` : ""}`;

export default function AccuracySampling({ job }: { job: JobDetail }) {
  const { data: runs } = useAgentRuns(job.id);
  const rows = job.accuracy_by_sampling ?? [];
  const mine = rows.find((r) => r.this_job) ?? null;
  const card = cardOf(runs);
  const ev = job.eval_settings ?? {};
  // how this job's test actually ran (a profile can turn thinking on while the form says "model default")
  const advice = pickAdvice(card?.sampling, mine?.thinking ?? (ev.thinking === "on" ? "on" : "off"));
  const shown = useCountUp(mine?.accuracy ?? 0);
  const wide = useUp("md");
  if (!mine) return null;

  const base = job.base_accuracy;
  const trial = job.trials.find((t) => t.number === mine.trial_number);
  const passed = trial?.status === "pass";
  const used = { temperature: mine.temperature, presence_penalty: mine.presence_penalty, ...(mine.top_k !== null ? { top_k: mine.top_k } : {}) };
  const diff = adviceDiff(advice, used).filter(([label]) => ["temperature", "presence penalty", "top_k"].includes(label)
    && (label !== "top_k" || mine.top_k !== null));
  const cardRun = advice ? rows.find((r) => !r.this_job && r.temperature === (advice.temperature ?? null)
    && r.presence_penalty === (advice.presence_penalty ?? null)) : undefined;
  // the pass line: the reference minus this job's tolerance (an older result without it: the reference itself)
  const needs = mine.limit_pp != null ? base - mine.limit_pp : null;
  const line = needs ?? base;
  const values = [...rows.map((r) => r.accuracy), base, line];
  const lo = Math.max(0, Math.floor(Math.min(...values) - 8)), hi = Math.min(100, Math.ceil(Math.max(...values) + 4));
  const at = (v: number) => ((v - lo) / (hi - lo || 1)) * 100;

  return (
    <Card><CardBody>
      <ChartTitle title="Accuracy and sampling settings"
        sub={`This job's first full GSM8K next to the same model at other sampling settings (earlier jobs). Dashed line = ${needs !== null ? "the pass line (the reference minus the tolerance)" : "the reference score"}.`} />
      <div style={{ display: "grid", gridTemplateColumns: wide ? "220px minmax(0,1fr)" : "1fr", gap: 24, alignItems: "center", marginTop: 8 }}>
        <div>
          <div className="row" style={{ gap: 10, alignItems: "baseline" }}>
            <span className="num" style={{ fontFamily: DISPLAY, fontSize: 38, fontWeight: 650, letterSpacing: "-0.03em", lineHeight: 1.1 }}>{accPct(shown)}</span>
            {trial && <Badge label={passed ? "Pass" : trial.status === "fail" ? "Below target" : trial.status}
              tone={passed ? "success" : trial.status === "fail" ? "error" : "neutral"} />}
          </div>
          <p className="text-sm muted mt-4">
            GSM8K · reference {accPct(base)} · {pp(mine.accuracy - base)}{needs !== null ? ` · needs ≥ ${accPct(needs)}` : ""}
          </p>
          <p className="text-sm muted">{settingsText(mine)}</p>
        </div>
        <div style={{ display: "grid", gridTemplateColumns: "minmax(110px,170px) minmax(0,1fr) 56px", gap: "12px 14px", alignItems: "center" }}>
          {rows.map((r) => {
            const good = r.this_job ? passed : r.passed ?? r.accuracy >= base;
            const isCard = cardRun && r.job_id === cardRun.job_id;
            return (
              <div key={r.job_id} className="contents">
                <div className="minw0">
                  <div className={`text-sm truncate ${r.this_job ? "fw-700" : ""}`}>
                    {r.this_job ? "This test" : <Link to={`/jobs/${r.job_id}`}>Job #{r.job_id}</Link>}
                    {isCard && <Badge size="sm" variant="outline" label="card's settings" className="ml-8" />}
                  </div>
                  <div className="text-xs muted truncate">{settingsText(r)}</div>
                </div>
                <GrowBar pct={at(r.accuracy)} color={good ? C.aqua : C.red} marker={at(line)} height={10}
                  tip={`${r.this_job ? "This job" : `Job #${r.job_id}`}, trial ${r.trial_number} · GSM8K ${accPct(r.accuracy)} · ${settingsText(r)}`} />
                <div className={`text-sm right num ${r.this_job ? "fw-700" : ""}`}>{accPct(r.accuracy)}</div>
              </div>
            );
          })}
        </div>
      </div>
      {advice && (diff.length ? (
        <div className="alert alert-warning mt-16">
          <InfoIcon size={18} className="alert-icon" />
          <div className="alert-body">
            The model card suggests {diff.map(([label, v]) => `${label} ${v}`).join(", ")} ({advice.mode.toLowerCase()}).
            {cardRun ? ` With those settings this model scored ${accPct(cardRun.accuracy)} on GSM8K (job #${cardRun.job_id}).` : ""}
            {" "}This test keeps its own settings; the card's advice is shown for reference, never applied.
            {card?.url && <> Card: <UrlLink href={card.url} /></>}
          </div>
        </div>
      ) : (
        <p className="text-sm muted mt-12">
          This test's temperature and presence penalty match the model card's advice ({advice.mode.toLowerCase()}).
        </p>
      ))}
    </CardBody></Card>
  );
}

===== FILE: src/ModelEval/pages/Jobs/AgentHighlights.tsx =====
// Agent tab, top of the newest run: what the agent's ideas did, in one glance — the headline with the speed gain
// and two bars, one card per command from the maker's model card, and where the ideas came from. The step-by-step
// log below stays exactly as it was.
import { DISPLAY } from "../../theme/theme";
import { pct } from "../../components/job/story";
import { Badge, UrlLink, cx, useUp, type Tone as BadgeTone } from "../../ui";
import {
  ArticleIcon, BuildIcon, ChevronRightIcon, ColumnsIcon, GitHubIcon, LightbulbIcon, MemoryIcon, RocketIcon, TuneIcon,
  VerifiedIcon,
} from "../../ui/icons";
import type { AgentCandidate, AgentRun, JobDetail, Trial } from "../../api/jobs";
import { C } from "../../components/common/chartKit";
import { GrowBar, cardOf, fromCard, isKept, useCountUp } from "../../components/agent/modelCard";
import { num, ppCheck } from "../../utils/format";

const ACTIVE = ["queued", "preparing", "running"];
type Tone = "ok" | "bad" | "neutral" | "live";
const TONE_BADGE: Record<Tone, BadgeTone> = { ok: "success", bad: "error", neutral: "neutral", live: "info" };

/** What kind of idea a flag set is: a name and an icon for its card. */
export function ideaKind(c: AgentCandidate): { name: string; icon: JSX.Element } {
  const f = c.validation?.ok ? c.flags : {};
  const raw = String(c.validation?.raw ?? "");
  const keys = Object.keys(f);
  const algo = String(f.speculative_algorithm ?? "").toUpperCase();
  if (algo) return { name: ["NEXTN", "MTP", "EAGLE"].includes(algo) ? "MTP speculative" : `${algo} speculative`, icon: <RocketIcon size={17} /> };
  if (/tool-call-parser|tool_call_parser/.test(raw)) return { name: "Tool use", icon: <BuildIcon size={17} /> };
  if (keys.length && keys.every((k) => ["tp", "dp", "ep", "pp", "mem_fraction_static"].includes(k)))
    return { name: "Basic launch", icon: <ColumnsIcon size={17} /> };
  if (keys.some((k) => /mem_fraction|max_running|chunked_prefill|max_total/.test(k))) return { name: "Memory and batching", icon: <MemoryIcon size={17} /> };
  if (keys.some((k) => /^(tp|dp|ep|pp)$|dp_attention/.test(k))) return { name: "Parallelism", icon: <ColumnsIcon size={17} /> };
  return { name: keys.length ? "Server setting" : "Suggestion", icon: <TuneIcon size={17} /> };
}

const pctGain = (score: number | null, base: number | null | undefined) => (score !== null && base ? ((score - base) / base) * 100 : null);

/** One command's fate: the chip on its card. */
function fate(c: AgentCandidate, trial: Trial | undefined, kept: boolean, base: number | null, finished: boolean,
  verified: boolean): [Tone, string] {
  const v = c.validation;
  if (!v?.ok) {
    const why = (v?.reasons ?? []).join(" ");
    return ["neutral", /nothing left|changes what the server does/.test(why) ? "Not a speed setting" : "Rejected"];
  }
  if (trial) {
    if (trial.status === "fail") return ["bad", "Failed"];
    if (["pending", "running"].includes(trial.status)) return ["live", "Running"];
    const g = pctGain(trial.tps_per_gpu, base);
    const gTxt = g !== null ? pct(g) : "";
    return kept ? ["ok", `${gTxt} · ${finished ? "kept" : "best so far"}`] : ["neutral", `${gTxt} · not kept`.replace(/^ · /, "")];
  }
  if (v.result) return ["neutral", /same as a configuration/.test(v.result) ? "Same as tried" : "Skipped"];
  if (verified) return ["neutral", "Not tried · verify only"];
  return finished ? ["neutral", "Not tried"] : ["live", "Queued"];
}

function short(flags: string, n = 70) {
  return flags.length > n ? `${flags.slice(0, n - 1)}…` : flags;
}

export default function AgentHighlights({ run, job, flagText, fallback }: { run: AgentRun; job: JobDetail;
  flagText: (f: Record<string, unknown>) => string; fallback: React.ReactNode }) {
  const finished = !ACTIVE.includes(job.status);
  const trialById = new Map(job.trials.map((t) => [t.id, t]));
  const bestNumber = job.best?.trial_number ?? null;
  const base = job.start_tps_per_gpu ?? null;
  const card = cardOf([run]);
  const verify = job.trials.find((t) => t.phase === "verify");
  const verified = !!verify && !job.trials.some((t) => t.phase === "B");
  const verifiedJob = verified ? /job #(\d+)/.exec(verify!.planner_reason ?? "")?.[1] : undefined;

  const cardCands = run.candidates.filter(fromCard);
  const tried = run.candidates.filter((c) => c.tried_trial_id && trialById.has(c.tried_trial_id));
  // kept = in the final config; the card's idea first, then the biggest gain
  const keptAll = tried.filter((c) => isKept(c, trialById.get(c.tried_trial_id!), job.best))
    .sort((a, b) => Number(fromCard(b)) - Number(fromCard(a))
      || (trialById.get(b.tried_trial_id!)!.tps_per_gpu ?? 0) - (trialById.get(a.tried_trial_id!)!.tps_per_gpu ?? 0));
  const kept = keptAll[0];
  const triedCard = tried.filter(fromCard);
  const okCard = cardCands.filter((c) => c.validation?.ok);

  // the headline story, most important first
  let story: { title: string; sub: React.ReactNode; cand?: AgentCandidate; trial?: Trial; tone: Tone } | null = null;
  const source = (c: AgentCandidate) => fromCard(c) ? <>from the <b>{card?.repo ?? "maker's"}</b> model card</> : c.source_url ? <>from {c.validation?.title || "a public page"} (<UrlLink href={c.source_url} />)</> : <>from {c.validation?.title || "a public page"}</>;
  if (kept) {
    const t = trialById.get(kept.tried_trial_id!)!;
    const built = bestNumber !== null && t.number !== bestNumber ? `; the chosen trial ${bestNumber} builds on it` : "";
    story = { title: fromCard(kept) ? "The maker's tip paid off" : "An agent idea paid off", cand: kept, trial: t, tone: "ok",
      sub: <>{ideaKind(kept).name}, {source(kept)} · trial {t.number}, {finished ? "in the final config" : "in the best config so far"}{built}</> };
  } else if (triedCard.length) {
    const c = triedCard[0], t = trialById.get(c.tried_trial_id!)!;
    story = { title: "The maker's tip was tried", cand: c, trial: t, tone: "neutral",
      sub: <>{ideaKind(c).name}, {source(c)} · trial {t.number}: other settings were faster</> };
  } else if (tried.length) {
    const c = tried[0], t = trialById.get(c.tried_trial_id!)!;
    story = { title: "An agent idea was tried", cand: c, trial: t, tone: "neutral",
      sub: <>{ideaKind(c).name}, {source(c)} · trial {t.number}: other settings were faster</> };
  } else if (okCard.length) {
    const n = okCard.length;
    story = { title: `The maker suggests ${n} speed setting${n > 1 ? "s" : ""}`, tone: "neutral",
      sub: verified ? <>Not tried: this job only re-checked the best config of {verifiedJob ? `job #${verifiedJob}` : "an earlier job"}. Choose Fresh search to try {n > 1 ? "them" : "it"}.</>
        : !finished ? <>Queued for the speed search (Phase B), tried early.</> : <>Not tried in this job: the speed test did not reach {n > 1 ? "them" : "it"}.</> };
  }

  const pages = run.events.filter((e) => e.kind === "page");
  const ghPages = pages.filter((p) => p.source === "issue" || p.source === "pr").length;
  const blogPages = pages.filter((p) => p.source === "blog").length;
  const reused = run.events.find((e) => e.kind === "cache");      // an earlier search: its pages, not listed one by one
  const reusedPages = reused?.pages ?? 0;
  const nonCardTried = tried.filter((c) => !fromCard(c)).length;
  const summary = <div className="text-sm mt-12">{fallback}</div>;
  if (!story && !card) return summary;

  return (
    <div className="mt-12">
      {story ? <Hero story={story} base={base} flagText={flagText} /> : summary}
      {cardCands.length > 0 && (
        <div className="idea-grid">
          {cardCands.slice(0, 6).map((c) => {
            const t = c.tried_trial_id ? trialById.get(c.tried_trial_id) : undefined;
            const [tone, label] = fate(c, t, isKept(c, t, job.best), base, finished, verified);
            const k = ideaKind(c);
            const flags = c.validation?.ok ? flagText(c.flags) : String(c.validation?.raw ?? flagText(c.flags));
            return (
              <div key={c.id} title={flags} className={cx("idea", tone === "ok" && "is-kept")}>
                <div className="row" style={{ gap: 7 }}>
                  <span className={tone === "ok" ? "c-success" : "muted"} style={{ display: "flex" }}>{k.icon}</span>
                  <span className="text-sm fw-600 truncate grow">{k.name}</span>
                  <Badge size="sm" tone={TONE_BADGE[tone]} variant={tone === "neutral" ? "soft" : "solid"} label={label} />
                </div>
                <div className="mono muted break mt-4" style={{ fontSize: 11.5 }}>{short(flags)}</div>
              </div>
            );
          })}
        </div>
      )}
      <div className="row wrap mt-12" style={{ gap: 6, rowGap: 6 }}>
        <span className="overline" style={{ marginRight: 4 }}>Sources</span>
        <SourceChip icon={<VerifiedIcon size={14} />} accent={card?.card_status === "read"}
          label={`Model card · ${cardLabel(card?.card_status, cardCands, okCard.length, triedCard.length, !!kept && fromCard(kept))}`} />
        <ChevronRightIcon size={15} className="faint" />
        {reused ? <SourceChip icon={<ArticleIcon size={14} />}
          label={`Earlier search · ${reusedPages} page${reusedPages === 1 ? "" : "s"}${nonCardTried ? ` · ${nonCardTried} tried` : ""}`} /> : <>
        <SourceChip icon={<GitHubIcon size={13} />} label={`GitHub · ${ghPages} page${ghPages === 1 ? "" : "s"}${nonCardTried ? ` · ${nonCardTried} tried` : ""}`} />
        <ChevronRightIcon size={15} className="faint" />
        <SourceChip icon={<ArticleIcon size={14} />} label={`Blog · ${blogPages} page${blogPages === 1 ? "" : "s"}`} /></>}
      </div>
    </div>
  );
}

function cardLabel(status: string | undefined, _cands: AgentCandidate[], ok: number, tried: number, kept: boolean): string {
  if (status === "gated") return "gated, needs a login";
  if (status === "not_found") return "no card";
  if (status === "no_name") return "no public name";
  if (status === "error") return "could not be read";
  if (!status) return "not read";
  if (kept) return "1 kept";
  if (tried) return `${tried} tried`;
  if (ok) return `${ok} speed setting${ok > 1 ? "s" : ""}`;
  return "no speed settings";
}

function SourceChip({ icon, label, accent = false }: { icon: JSX.Element; label: string; accent?: boolean }) {
  return <Badge tone={accent ? "info" : "neutral"} variant={accent ? "soft" : "outline"}>{icon}{label}</Badge>;
}

function Hero({ story, base, flagText }: { story: { title: string; sub: React.ReactNode; cand?: AgentCandidate; trial?: Trial; tone: Tone };
  base: number | null; flagText: (f: Record<string, unknown>) => string }) {
  const score = story.trial?.tps_per_gpu ?? null;
  const g = pctGain(score, base);
  const shown = useCountUp(Math.abs(g ?? 0));
  const wide = useUp("sm");
  const max = Math.max(base ?? 0, score ?? 0) * 1.15 || 1;
  const kept = story.tone === "ok";
  return (
    <div className={cx("hero", kept && "is-kept")}>
      <div style={{ display: "grid", gridTemplateColumns: wide ? "minmax(0,1fr) auto" : "1fr", gap: 14, alignItems: "center" }}>
        <div className="row minw0" style={{ gap: 14 }}>
          <span className={cx("hero-icon", kept && "is-kept")}>
            {story.cand && fromCard(story.cand) ? <VerifiedIcon size={22} /> : <LightbulbIcon size={22} />}
          </span>
          <div className="minw0">
            <div className="title">{story.title}</div>
            <div className="text-sm muted">{story.sub}</div>
          </div>
        </div>
        {g !== null && (
          <div style={{ textAlign: wide ? "right" : "left" }}>
            <div className={cx("num", g >= 0 ? (kept ? "c-success" : undefined) : "c-error")}
              style={{ fontFamily: DISPLAY, fontSize: 34, fontWeight: 650, letterSpacing: "-0.03em", lineHeight: 1.1 }}>
              {pct(g >= 0 ? shown : -shown)}
            </div>
            <div className="text-xs muted">tok/s per GPU vs the start config</div>
          </div>
        )}
      </div>
      {score !== null && base !== null && (
        <div style={{ marginTop: 16, display: "grid", gridTemplateColumns: "130px minmax(0,1fr) 64px", gap: 10, alignItems: "center" }}>
          <span className="text-sm muted">Start config</span>
          <GrowBar pct={(base / max) * 100} color={C.grey} tip={`Start config · ${num(base)} tok/s per GPU`} height={12} />
          <span className="text-sm right num">{num(base)}</span>
          <span className="text-sm fw-600 truncate">+ {story.cand ? ideaKind(story.cand).name : "idea"}</span>
          <GrowBar pct={(score / max) * 100} color={kept ? C.aqua : C.blue} height={12}
            tip={<>Trial {story.trial!.number} · {num(score)} tok/s per GPU{story.trial!.accuracy_delta_pp !== null ? ` · GSM8K ${ppCheck(story.trial!.accuracy_delta_pp, story.trial!.accuracy_mode)}` : ""}<br />{story.cand ? flagText(story.cand.flags) : ""}</>} />
          <span className="text-sm right num fw-600">{num(score)}</span>
        </div>
      )}
    </div>
  );
}

===== FILE: src/ModelEval/pages/Jobs/AgentTab.tsx =====
// Agent tab: a live, step-by-step feed of the recipe agent (search → read each page → check → speed test).
import { pct } from "../../components/job/story";
import { useEffect, useMemo, useState } from "react";
import { useQuery } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, CardBody, Collapse, Link, Loading, Row, Spacer, Spinner, Stack, Text, Tooltip, UrlLink, cx, type Tone as BadgeTone } from "../../ui";
import {
  CancelIcon, CheckCircleIcon, ChevronRightIcon, ExpandLessIcon, ExpandMoreIcon, FlagIcon, HistoryIcon, InfoIcon, PlayCircleIcon,
  RemoveCircleIcon, RobotIcon, SearchIcon, TrophyIcon, VerifiedIcon, WarningIcon,
} from "../../ui/icons";
import { jobsApi } from "../../api/endpoints/jobs";
import type { AgentCandidate, AgentError, AgentRun, AgentStep, JobDetail, Trial } from "../../api/jobs";
import { copyText, dateTime, num, ppCheck } from "../../utils/format";
import AgentHighlights from "./AgentHighlights";
import { isKept } from "../../components/agent/modelCard";

type Tone = "ok" | "bad" | "warn" | "neutral" | "live";
type Filter = "all" | "suggestions" | "rejected" | "problems" | "trials";
interface Row {
  key: string; t: number | null; icon: JSX.Element; text: React.ReactNode; result: [Tone, string];
  detail?: React.ReactNode; tags: Filter[]; openByDefault?: boolean;
}

const ACTIVE = ["queued", "preparing", "running"];
const SETTINGS_LINK = "/settings?tab=agent";

/** {cuda_graph_max_bs: 256, enable_x: true} → "--cuda-graph-max-bs 256 --enable-x" */
export function flagText(flags: Record<string, unknown>, env?: Record<string, string> | null): string {
  if (typeof flags.raw === "string") return flags.raw;
  const vars = Object.entries(env ?? {}).map(([k, v]) => `${k}=${v}`);
  return [...vars, ...Object.entries(flags)
    .filter(([, v]) => v !== false && v !== null && v !== undefined)
    .map(([k, v]) => k.startsWith("env:") ? `${k.slice(4)}=${v}`
      : `--${k.replace(/_/g, "-")}${v === true ? "" : ` ${typeof v === "object" ? JSON.stringify(v) : v}`}`)]
    .join(" ");
}

/** 75.4 → "1:15" */
export function clock(t: number | null | undefined): string {
  if (t === null || t === undefined) return "—";
  const s = Math.max(0, Math.floor(t));
  return `${Math.floor(s / 60)}:${String(s % 60).padStart(2, "0")}`;
}

/** 1 → "1st", 2 → "2nd", 11 → "11th" */
export function ordinal(n: number): string {
  const s = n % 100 >= 11 && n % 100 <= 13 ? "th" : ({ 1: "st", 2: "nd", 3: "rd" } as Record<number, string>)[n % 10] ?? "th";
  return `${n}${s}`;
}

function gain(score: number | null, base: number | null | undefined): number | null {
  return score !== null && base ? ((score - base) / base) * 100 : null;
}

const TONE_BADGE: Record<Tone, BadgeTone> = { ok: "success", bad: "error", warn: "warning", neutral: "neutral", live: "info" };
function ResultChip({ tone, label }: { tone: Tone; label: string }) {
  return <Badge tone={TONE_BADGE[tone]} label={label} className="result-chip" />;
}

const ICON = {
  ok: <CheckCircleIcon size={17} className="c-success" />, bad: <CancelIcon size={17} className="c-error" />,
  warn: <WarningIcon size={17} className="c-warning" />, info: <InfoIcon size={17} className="c-info" />,
  search: <SearchIcon size={17} className="c-info" />, none: <RemoveCircleIcon size={17} className="faint" />,
  live: <Spinner size={15} />, play: <PlayCircleIcon size={17} className="c-info" />,
  won: <TrophyIcon size={17} className="c-success" />, flag: <FlagIcon size={17} className="c-info" />,
  cache: <HistoryIcon size={17} className="c-info" />, card: <VerifiedIcon size={17} className="c-info" />,
};

function Mono({ children }: { children: React.ReactNode }) {
  return <span className="mono" style={{ fontSize: 12.5, wordBreak: "break-word" }}>{children}</span>;
}

function CopyButton({ text }: { text: string }) {
  const [done, setDone] = useState(false);
  return (
    <button type="button" className="copy-mini"
      onClick={(e) => {
        e.stopPropagation();
        void copyText(text).then((ok) => { if (ok) { setDone(true); setTimeout(() => setDone(false), 1200); } });
      }}>
      {done ? "Copied" : "Copy"}
    </button>
  );
}

function SettingsButton({ action }: { action?: AgentError["action"] }) {
  if (!action) return null;
  return (
    <Button size="sm" variant="outline" to={SETTINGS_LINK}>
      {action === "github_token" ? "Add GitHub token" : action === "github_token_change" ? "Change GitHub token" : "Open Settings"}
    </Button>
  );
}

function ErrorDetail({ error }: { error: AgentError }) {
  return (
    <div>
      <Text size="sm">{error.message}{error.hint ? `. ${error.hint}` : ""}</Text>
      {error.detail && error.detail !== error.message && (
        <Text size="xs" tone="muted" className="mono" style={{ wordBreak: "break-word" }}>{error.detail}</Text>
      )}
      {error.action && <div className="mt-4"><SettingsButton action={error.action} /></div>}
    </div>
  );
}

// ---------------------------------------------------------------- the tab

export default function AgentTab({ job }: { job: JobDetail }) {
  const active = ACTIVE.includes(job.status);
  const { data, isLoading, error } = useQuery({
    queryKey: ["agent", job.id], queryFn: () => jobsApi.agentRuns(job.id),
    // every 2 s while the agent works, every 10 s while the job tries its suggestions, then stop
    refetchInterval: (q) => (q.state.data?.some((r) => r.status === "running") ? 2000 : active ? 10_000 : false),
  });
  if (isLoading) return <Loading />;
  if (error) return <Alert tone="error">{(error as Error).message}</Alert>;
  if (!data?.length) {
    return <Alert tone="info">The recipe agent has not run for this job. It starts when a job is submitted, if it is turned on in Settings → Recipe agent.</Alert>;
  }
  const runs = [...data].reverse();                 // newest first
  return <Stack gap={16}>{runs.map((r, i) => <RunCard key={r.id} run={r} job={job} older={i > 0} />)}</Stack>;
}

function useNow(enabled: boolean) {
  const [now, setNow] = useState(Date.now());
  useEffect(() => {
    if (!enabled) return undefined;
    const id = setInterval(() => setNow(Date.now()), 1000);
    return () => clearInterval(id);
  }, [enabled]);
  return now;
}

function RunCard({ run, job, older }: { run: AgentRun; job: JobDetail; older: boolean }) {
  const running = run.status === "running";
  const now = useNow(running);
  const [filter, setFilter] = useState<Filter>("all");
  const [open, setOpen] = useState<Record<string, boolean>>({});
  const [expanded, setExpanded] = useState(!older);

  const model = useMemo(() => buildModel(run, job), [run, job]);
  const startedMs = run.created_at ? new Date(run.created_at).getTime() : null;
  const elapsed = startedMs ? ((run.finished_at ? new Date(run.finished_at).getTime() : now) - startedMs) / 1000 : null;

  const header = (
    <Row gap={10} wrap style={{ rowGap: 6 }}>
      <span className="feature-icon"><RobotIcon size={19} /></span>
      <span className="card-title">Recipe agent</span>
      <RunStatus run={run} model={model} />
      <Spacer />
      <Text size="sm" tone="muted" className="num">
        {[run.llm_model ? `LLM: ${run.llm_model}` : null, model.pagesTotal ? `${model.pagesTotal} pages` : null,
          model.tokens ? `${num(model.tokens / 1000, 1)}k tokens` : null,
          elapsed !== null ? clock(elapsed) : null].filter(Boolean).join(" · ")}
      </Text>
      {older && <Button size="sm" onClick={() => setExpanded((v) => !v)}>{expanded ? "Hide" : "Show"} earlier run</Button>}
    </Row>
  );

  // off / skipped / failed before any step: one clear card
  if (["off", "skipped"].includes(run.status) || (run.status === "failed" && !run.events.length)) {
    const text = run.status === "off" ? "The recipe agent is turned off, so this job runs without it."
      : run.status === "skipped" ? "No LLM is set up for the recipe agent, so this job runs without it."
        : `The recipe agent failed: ${run.error ?? "unknown error"}. The job runs without it.`;
    return (
      <Card><CardBody>
        {header}
        <Alert tone={run.status === "failed" ? "error" : "info"} className="mt-12">
          <Row gap={12} wrap justify="space-between">
            <span>{text}</span>
            <Button size="sm" variant="outline" to={SETTINGS_LINK}>{run.status === "skipped" ? "Set up LLM" : "Open Settings"}</Button>
          </Row>
        </Alert>
      </CardBody></Card>
    );
  }

  const rows = model.rows.filter((r) => filter === "all" || r.tags.includes(filter));
  const isOpen = (r: Row) => open[r.key] ?? !!r.openByDefault;
  return (
    <Card><CardBody>
      {header}
      <Collapse open={expanded}>
        {model.attention.length > 0 && (
          <Alert tone="warning" className="mt-12">
            <Row gap={12} wrap justify="space-between" align="flex-start">
              <div>{model.attention.map((a) => <div key={a.message}>{a.message}{a.hint ? `. ${a.hint}` : ""}</div>)}</div>
              <SettingsButton action={model.attention.find((a) => a.action)?.action} />
            </Row>
          </Alert>
        )}
        {older || running ? <Text size="sm" className="mt-12">{model.outcome}</Text>
          : <AgentHighlights run={run} job={job} flagText={flagText} fallback={model.outcome} />}
        <Funnel model={model} />
        <Text size="xs" tone="muted" className="mt-8">
          The agent only adds speed-test candidates; it never changes accuracy settings.
          {model.passed > 0 && <> · <Link to="/recipes">Draft recipe saved, review it on the Recipes page</Link></>}
        </Text>
        <CookbookNote job={job} />

        <Row gap={6} wrap className="mt-16" style={{ rowGap: 6 }}>
          {(["all", "suggestions", "rejected", "problems", "trials"] as Filter[]).map((f) => {
            const n = f === "all" ? model.rows.length : model.rows.filter((r) => r.tags.includes(f)).length;
            if (f !== "all" && !n) return null;
            return (
              <button key={f} type="button" className={cx("pill", filter === f && "is-active")} onClick={() => setFilter(f)}>
                {FILTER_LABEL[f]} <span className="pill-n">{n}</span>
              </button>
            );
          })}
        </Row>

        <div className="feed mt-12">
          <div className="feed-row feed-head">
            <span>Time</span><span /><span>Step</span><span className="right">Result</span><span />
          </div>
          {rows.map((r) => {
            const sep = filter === "all" ? model.separators[r.key] : undefined;
            return (
              <div key={r.key}>
                {sep && <div className="feed-sep">{sep}</div>}
                <div className="feed-item">
                  <div className={cx("feed-row", !!r.detail && "is-clickable")}
                    onClick={() => r.detail && setOpen((o) => ({ ...o, [r.key]: !isOpen(r) }))}>
                    <Tooltip title={r.t !== null && startedMs ? dateTime(new Date(startedMs + r.t * 1000).toISOString()) : ""}>
                      <span className="mono muted" style={{ fontSize: 12 }}>{clock(r.t)}</span>
                    </Tooltip>
                    <span style={{ display: "flex" }}>{r.icon}</span>
                    <span className="truncate" style={{ fontSize: 13.5 }}>{r.text}</span>
                    <span className="right minw0"><ResultChip tone={r.result[0]} label={r.result[1]} /></span>
                    <span className="muted" style={{ display: "flex" }}>{r.detail ? (isOpen(r) ? <ExpandLessIcon size={16} /> : <ExpandMoreIcon size={16} />) : null}</span>
                  </div>
                  {r.detail && <Collapse open={isOpen(r)}>
                    <div className="feed-detail">{r.detail}</div>
                  </Collapse>}
                </div>
              </div>
            );
          })}
          {!rows.length && <Text size="sm" tone="muted" style={{ padding: 12 }}>Nothing to show for this filter.</Text>}
        </div>
        <Text size="xs" tone="muted" className="mt-8">
          Time is minutes:seconds since the agent started; hover a time for the date.{running ? " Updates every 2 seconds." : ""}
        </Text>
      </Collapse>
    </CardBody></Card>
  );
}

const FILTER_LABEL: Record<Filter, string> = { all: "All", suggestions: "Suggestions", rejected: "Rejected", problems: "Problems", trials: "Trials" };

function RunStatus({ run, model }: { run: AgentRun; model: Model }) {
  if (run.status === "running") {
    return (
      <Badge tone="info">
        <Spinner size={11} style={{ borderWidth: 1.5 }} />
        {model.reading ? `Running · page ${model.reading.n} of ${model.reading.total}` : "Running"}
      </Badge>
    );
  }
  const map: Record<string, [BadgeTone, string]> = {
    done: ["success", "Finished"], failed: ["error", "Failed"], off: ["neutral", "Off"], skipped: ["neutral", "Skipped"],
  };
  const [color, label] = map[run.status] ?? ["neutral", run.status];
  return <Badge tone={color} label={model.cached ? `${label} · reused` : label} />;
}

function Funnel({ model }: { model: Model }) {
  const steps: [number, string, boolean][] = [
    [model.pagesRead, `${model.pagesRead === 1 ? "page" : "pages"} read${model.cached ? " (reused)" : ""}`, false],
    [model.suggestions, model.suggestions === 1 ? "suggestion" : "suggestions", false], [model.passed, "passed", false],
    [model.tried, "tried", false],
  ];
  if (model.tried) steps.push([model.kept, model.keptGain !== null && model.kept ? `kept, ${pct(model.keptGain)}` : "kept", model.kept > 0]);
  return (
    <div className="row wrap mt-12" style={{ rowGap: 6, gap: 2 }}>
      {steps.map(([n, label, good], i) => (
        <span key={label} className="row" style={{ gap: 2 }}>
          {i > 0 && <ChevronRightIcon size={15} className="faint" />}
          <Badge tone={good ? "success" : "neutral"} variant={good ? "soft" : "outline"}>
            <b className="num" style={{ color: good ? undefined : "var(--ink-1)" }}>{n}</b> {label}
          </Badge>
        </span>
      ))}
    </div>
  );
}

// ---------------------------------------------------------------- data → rows

interface Model {
  rows: Row[]; separators: Record<string, string>; attention: AgentError[]; outcome: React.ReactNode;
  pagesTotal: number; pagesRead: number; suggestions: number; passed: number; tried: number; kept: number;
  keptGain: number | null; tokens: number; reading: AgentStep | null; cached: boolean;
}

function buildModel(run: AgentRun, job: JobDetail): Model {
  const byId = new Map(run.candidates.map((c) => [c.id, c]));
  const trialById = new Map(job.trials.map((t) => [t.id, t]));
  const base = job.start_tps_per_gpu ?? null;
  const finished = !ACTIVE.includes(job.status);
  const firstB = job.trials.filter((t) => t.phase === "B" && t.started_at).map((t) => new Date(t.started_at!).getTime());
  const phaseBStart = firstB.length ? Math.min(...firstB) : null;
  // "verify only": the job re-checked an earlier job's best config instead of searching, so nothing is tried
  const verify = job.trials.find((t) => t.phase === "verify");
  const verifiedJob = verify && phaseBStart === null ? (/job #(\d+)/.exec(verify.planner_reason ?? "")?.[1] ?? "") : null;

  const ok = run.candidates.filter((c) => c.validation?.ok);
  const triedCands = run.candidates.filter((c) => c.tried_trial_id && trialById.has(c.tried_trial_id));
  const keptCands = triedCands.filter((c) => isKept(c, trialById.get(c.tried_trial_id!), job.best));
  const keptIds = new Set(keptCands.map((c) => c.id));
  const keptTrial = keptCands.length ? trialById.get(keptCands[0].tried_trial_id!)! : null;
  const keptGain = keptTrial ? gain(keptTrial.tps_per_gpu, base) : null;

  const rows: Row[] = [];
  const separators: Record<string, string> = {};
  const attention: AgentError[] = [];
  const note = (e?: AgentError) => {
    if (e && e.action && !attention.some((a) => a.message === e.message)) attention.push(e);
  };
  const pages = run.events.filter((e) => e.kind === "page");
  let tokens = 0;

  run.events.forEach((e, i) => {
    const key = `s${i}`;
    if (e.kind === "model") {
      const unknownGpu = e.gpu_known === false;
      rows.push({ key, t: e.t, icon: unknownGpu ? ICON.warn : ICON.info, tags: unknownGpu ? ["problems"] : [],
        text: `Model: ${e.architecture}, ${e.moe ? "MoE" : "dense"}${e.size_gb ? `, ${num(e.size_gb, 1)} GB` : ""}`,
        result: unknownGpu ? ["warn", `${e.gpus ?? "?"} GPUs · ${e.gpu} assumed`]
          : ["neutral", e.gpu ? `${e.gpus ?? "?"}× ${e.gpu} allowed` : `${e.gpus ?? "?"} GPUs allowed`],
        openByDefault: unknownGpu,
        detail: unknownGpu ? <Text size="sm">This server's GPU type is not known yet, so the agent searched
          for {e.gpu} settings. Run <b>Test connection</b> for this server in Settings → GPU servers, and the next
          search uses its real GPU.</Text> : undefined });
    } else if (e.kind === "cache") {
      rows.push({ key, t: e.t, icon: ICON.cache, tags: ["suggestions"], openByDefault: true,
        text: `${reusedText(e)}${e.pages ? ` · ${e.pages} page${e.pages === 1 ? "" : "s"} read` : ""}`,
        result: e.passed ? ["ok", `${e.passed} passed`] : ["neutral", "Nothing usable"],
        detail: run.candidates.length ? <CandidateList cands={run.candidates} trialById={trialById} keptIds={keptIds} base={base} finished={finished} /> : undefined });
    } else if (e.kind === "search" && e.source === "Model card") {
      note(e.error);
      const [tone, label] = CARD_RESULT[e.card_status ?? ""] ?? ["neutral", "Not read"];
      rows.push({ key, t: e.t, icon: e.error ? ICON.warn : ICON.card, tags: e.error ? ["problems"] : [],
        text: `${e.repo ? `Model card: ${e.repo}` : "Model card"}${e.found_by ? ` (${e.found_by})` : ""}`,
        result: e.card_status === "read" ? ["neutral", `${e.found} page${e.found === 1 ? "" : "s"} found`] : [tone, label],
        detail: <CardDetail step={e} /> });
    } else if (e.kind === "search") {
      note(e.error);
      note(e.warning ?? undefined);
      const problem = !!e.error || !!e.warning;
      rows.push({ key, t: e.t, icon: problem ? ICON.warn : ICON.search, tags: problem ? ["problems"] : [],
        text: `Search ${e.source}${e.gpu && e.source !== "LMSYS blog" ? ` (${e.gpu} reports)` : ""}${e.terms?.length ? `: ${e.terms.map((t) => `"${t}"`).join(", ")}` : ""}`,
        result: e.error ? ["warn", "Skipped"] : ["neutral", foundText(e)],
        detail: <SearchDetail step={e} /> });
    } else if (e.kind === "page") {
      tokens += e.tokens ?? 0;
      note(e.error);
      const cands = (e.candidate_ids ?? []).map((id) => byId.get(id)).filter((c): c is AgentCandidate => !!c);
      const passed = cands.filter((c) => c.validation?.ok).length;
      const rejected = cands.length - passed;
      const issues = e.issues ?? [];
      const label = `[${e.n}/${e.total}] ${KIND_SHORT[e.source ?? ""] ?? "Page"}${e.perf ? " (mentions speed)" : ""} · ${e.title ?? e.url}`;
      let icon = ICON.none, result: [Tone, string] = ["neutral", "Nothing found"];
      if (e.status === "reading") { icon = ICON.live; result = ["live", "Reading…"]; }
      else if (e.status === "error") { icon = ICON.warn; result = ["warn", pageErrorLabel(e.error)]; }
      else if (passed) { icon = ICON.ok; result = ["ok", `${passed} passed${issues.length ? ` · ${issues.length} issue${issues.length > 1 ? "s" : ""}` : ""}`]; }
      else if (rejected) { icon = ICON.bad; result = ["bad", `${rejected} rejected`]; }
      else if (issues.length) { icon = ICON.info; result = ["neutral", `${issues.length} known issue${issues.length > 1 ? "s" : ""}`]; }
      const tags: Filter[] = [];
      if (passed || issues.length) tags.push("suggestions");
      if (rejected) tags.push("rejected");
      if (e.status === "error") tags.push("problems");
      rows.push({ key, t: e.t, icon, tags, text: label, result, openByDefault: passed > 0,
        detail: <PageDetail step={e} cands={cands} trialById={trialById} keptIds={keptIds} base={base} finished={finished} /> });
    } else if (e.kind === "done") {
      const doneAt = run.finished_at ? new Date(run.finished_at).getTime() : null;
      let timing: [Tone, string] = ["neutral", "Speed test not started"];
      if (e.queued) {
        if (phaseBStart !== null && doneAt !== null) timing = doneAt <= phaseBStart ? ["ok", "In time"] : ["neutral", "Late, tried at the end"];
        else if (finished) timing = ["neutral", "No speed test"];
      } else timing = ["neutral", "Nothing to try"];
      rows.push({ key, t: e.t, icon: ICON.flag, tags: [],
        text: e.note ? `Agent done: ${e.note}` : `Agent done: ${e.queued} setting${e.queued === 1 ? "" : "s"} queued for the speed test`,
        result: timing });
    } else if (e.kind === "failed") {
      note(e.error);
      rows.push({ key, t: e.t, icon: ICON.bad, tags: ["problems"], text: `Agent stopped: ${e.error?.message ?? "error"}`,
        result: ["bad", "Failed"], detail: e.error ? <ErrorDetail error={e.error} /> : undefined, openByDefault: true });
    } else if (e.kind === "note") {
      rows.push({ key, t: e.t, icon: ICON.info, tags: [], text: e.text ?? e.note ?? "", result: ["neutral", "Note"] });
    }
  });

  // speed-test rows: every agent suggestion that ran as a trial
  const trialRows = triedCands
    .map((c) => ({ c, t: trialById.get(c.tried_trial_id!)! }))
    .sort((a, b) => a.t.number - b.t.number);
  trialRows.forEach(({ c, t }, i) => {
    const won = keptIds.has(c.id);
    const g = gain(t.tps_per_gpu, base);
    const at = t.started_at && run.created_at ? (new Date(t.started_at).getTime() - new Date(run.created_at).getTime()) / 1000 : null;
    const result = trialResult(t, won, g, finished);
    const key = `trial${t.id}`;
    if (i === 0) separators[key] = "Speed test (Phase B)";
    rows.push({ key, t: at, icon: won ? ICON.won : t.status === "fail" ? ICON.bad : ICON.play, tags: ["trials"], openByDefault: won,
      text: <>Trial {t.number} · <Mono>{flagText(c.flags)}</Mono></>, result,
      detail: <TrialDetail trial={t} won={won} base={base} finished={finished} /> });
  });

  const reading = pages.find((p) => p.status === "reading") ?? null;
  const cacheStep = run.events.find((e) => e.kind === "cache");
  const pagesFailed = pages.filter((p) => p.status === "error").length;
  const pagesRead = cacheStep ? cacheStep.pages ?? 0 : pages.filter((p) => p.status === "done").length;
  return {
    rows, separators, attention, tokens, reading, cached: run.events.some((e) => e.kind === "cache"),
    pagesTotal: pages.length ? Math.max(...pages.map((p) => p.total ?? 0)) : 0, pagesRead,
    suggestions: run.candidates.length, passed: ok.length, tried: triedCands.length, kept: keptCands.length, keptGain,
    outcome: outcome({ run, ok, triedCands, keptTrial, keptGain, phaseBStart, finished, pagesRead, pagesFailed, cacheStep, verifiedJob }),
  };
}

function trialResult(t: Trial, won: boolean, g: number | null, finished: boolean): [Tone, string] {
  if (t.status === "fail") return ["bad", "Failed"];
  if (["pending", "running"].includes(t.status)) return ["live", "Running…"];
  if (t.status !== "pass" || t.tps_per_gpu === null) return ["neutral", t.status === "skipped" ? "Skipped" : "No speed result"];
  const pctTxt = g !== null ? `${pct(g)}, ` : "";
  if (won) return ["ok", `${pctTxt}${finished ? "kept" : "best so far"}`];
  return ["neutral", `${pctTxt}not kept`];
}

function outcome(args: {
  run: AgentRun; ok: AgentCandidate[]; triedCands: AgentCandidate[]; keptTrial: Trial | null;
  keptGain: number | null; phaseBStart: number | null; finished: boolean; pagesRead: number; pagesFailed: number;
  cacheStep: AgentStep | undefined; verifiedJob: string | null;
}): React.ReactNode {
  const { run, ok, cacheStep } = args;
  if (!cacheStep || run.status === "running" || run.status === "failed") return searchOutcome(args);
  const reused = `${reusedText(cacheStep)}${cacheStep.pages ? ` (${cacheStep.pages} page${cacheStep.pages === 1 ? "" : "s"} read)` : ""}. `;
  const again = " To search again now, set Recipe cache age to 0 in Settings → Recipe agent.";
  if (!run.candidates.length) return `${reused}It found no usable server settings for this model.${again}`;
  if (!ok.length) return `${reused}None of its ${run.candidates.length} suggestion${run.candidates.length > 1 ? "s" : ""} fit this job; the reasons are below.${again}`;
  return <>{reused}{searchOutcome(args)}</>;
}

function searchOutcome({ run, ok, triedCands, keptTrial, keptGain, phaseBStart, finished, pagesRead, pagesFailed, verifiedJob }: {
  run: AgentRun; ok: AgentCandidate[]; triedCands: AgentCandidate[]; keptTrial: Trial | null;
  keptGain: number | null; phaseBStart: number | null; finished: boolean; pagesRead: number; pagesFailed: number;
  verifiedJob: string | null;
}): React.ReactNode {
  if (run.status === "running") return "The agent is reading pages. Settings that pass our checks are tried in the speed test.";
  if (run.status === "failed") return "The agent stopped early. The job runs without it.";
  if (keptTrial) {
    const c = triedCands.find((x) => x.tried_trial_id === keptTrial.id)!;
    return <>An agent suggestion is in the {finished ? "final config" : "best config so far"}: <Mono>{flagText(c.flags)}</Mono>{keptGain !== null ? `, ${pct(keptGain)} vs the start config` : ""}.</>;
  }
  if (triedCands.length) return `${triedCands.length} agent suggestion${triedCands.length > 1 ? "s were" : " was"} tried; none beat the other settings.`;
  if (ok.length) {
    if (!finished) return `${ok.length} setting${ok.length > 1 ? "s" : ""} passed our checks and ${ok.length > 1 ? "are" : "is"} queued for the speed test.`;
    if (verifiedJob !== null) {
      const n = ok.length, they = n > 1 ? "they were" : "it was";
      return `${n} setting${n > 1 ? "s" : ""} passed our checks, but ${they} not tried: this job only re-checked the best config of ${verifiedJob ? `job #${verifiedJob}` : "an earlier job"} (the model and setup were unchanged), so no speed search ran. To try ${n > 1 ? "them" : "it"}, submit the job with "If this model was tested before" set to Fresh search.`;
    }
    if (phaseBStart === null) return `${ok.length} setting${ok.length > 1 ? "s" : ""} passed our checks, but the job stopped before the speed test, so ${ok.length > 1 ? "they were" : "it was"} not tried.`;
    return `${ok.length} setting${ok.length > 1 ? "s" : ""} passed our checks but ${ok.length > 1 ? "were" : "was"} not tried (limit per job, or the search stopped early).`;
  }
  if (run.candidates.length) return `All ${run.candidates.length} suggestions were rejected by our checks.`;
  if (!pagesRead) {
    const searches = run.events.filter((e) => e.kind === "search");
    const failed = searches.filter((e) => e.error);
    const pageErrors = run.events.filter((e) => e.kind === "page" && e.status === "error");
    if (pageErrors.length) return "No page could be read, so nothing was found. Open the rows below to see why.";
    if (searches.length && failed.length === searches.length) return `The search could not run (${failed[0].error!.message}), so nothing was found.`;
    return "The search found no pages about this model.";
  }
  return `No usable server settings for this model on the ${pagesRead} page${pagesRead === 1 ? "" : "s"} read.${pagesFailed
    ? ` ${pagesFailed} more page${pagesFailed === 1 ? "" : "s"} could not be read: see Problems below.` : ""}`;
}

function CookbookNote({ job }: { job: JobDetail }) {
  const nums = job.trials.filter((t) => t.source === "cookbook").map((t) => t.number).sort((x, y) => x - y);
  if (!nums.length) return null;
  const list = nums.length === 1 ? `trial ${nums[0]}` : `trials ${nums.slice(0, -1).join(", ")} and ${nums[nums.length - 1]}`;
  return (
    <Text size="xs" tone="muted" className="mt-4">
      SGLang cookbook: the recipe for this model is already used in this job ({list}). The agent looks for settings beyond it.
    </Text>
  );
}

/** "Reused the search from job #15, 2 days ago" */
function reusedText(e: AgentStep): string {
  const age = e.days !== null && e.days !== undefined ? `, ${e.days === 0 ? "today" : `${e.days} day${e.days === 1 ? "" : "s"} ago`}` : "";
  return `Reused the search from ${e.from_job ? `job #${e.from_job}` : `agent run #${e.from_run}`}${age}`;
}

/** Short result chip for a page the LLM could not handle. */
function pageErrorLabel(e?: AgentError | null): string {
  const m = e?.message ?? "";
  if (m.includes("answer length while thinking")) return "Thought too long";
  if (m.includes("could not be read")) return "No JSON answer";
  if (m.includes("took too long")) return "LLM timed out";
  return m.startsWith("The LLM") || m.startsWith("Couldn't reach the LLM") ? "LLM error" : "Error";
}

const KIND_SHORT: Record<string, string> = { issue: "Issue", pr: "Pull request", blog: "Blog", card: "Model card" };
const KIND_LONG: Record<string, string> = { issue: "GitHub issue", pr: "GitHub pull request", blog: "LMSYS blog",
  card: "The maker's model card (Hugging Face)" };

const CARD_RESULT: Record<string, [Tone, string]> = {
  gated: ["neutral", "Gated model"], not_found: ["neutral", "No model card"], no_name: ["neutral", "Not read"],
  error: ["warn", "Could not read"],
};

function CardDetail({ step }: { step: AgentStep }) {
  const why: Record<string, string> = {
    read: "The maker's own page is read first: its SGLang commands are official and go through the same checks as every other suggestion.",
    gated: "This model's page needs a Hugging Face login (a gated model), so the card could not be read.",
    not_found: "This model has no model card on Hugging Face.",
    no_name: "No card was found: the job gave no Hugging Face name, no model profile names one, the model folder has no README.md, and its config.json matched no public repo. Add the Hugging Face ID on the Submit page to use it.",
  };
  return (
    <div>
      {step.error && <div className="mb-8"><ErrorDetail error={step.error} /></div>}
      <Text size="sm" tone="muted">{why[step.card_status ?? ""] ?? ""}</Text>
      {(step.sampling ?? []).length > 0 && (
        <Text size="sm" tone="muted" className="mt-4">
          Sampling advice on the card: {(step.sampling ?? []).map((a) => a.mode).join(" · ")} — shown with the accuracy results for reference, never applied.
        </Text>
      )}
      {step.url && step.card_status !== "no_name" && <Text size="sm" tone="muted">Model card: <UrlLink href={step.url} onClick={(ev) => ev.stopPropagation()} /></Text>}
    </div>
  );
}

function foundText(e: AgentStep): string {
  const n = e.found ?? 0;
  return n ? `${n} page${n === 1 ? "" : "s"} found` : "Nothing found";
}

/** "1 speed report, 2 issues, 1 PR" (null when there is no breakdown) */
function breakdown(e: AgentStep): string | null {
  if (e.issue_pages !== undefined && (e.pr_pages || e.perf_pages)) {
    const perf = e.perf_pages ?? 0, other = e.issue_pages - perf, prs = e.pr_pages ?? 0;
    return [perf ? `${perf} speed report${perf === 1 ? "" : "s"}` : null, other ? `${other} issue${other === 1 ? "" : "s"}` : null,
      prs ? `${prs} pull request${prs === 1 ? "" : "s"}` : null].filter(Boolean).join(", ");
  }
  return null;
}

function SearchDetail({ step }: { step: AgentStep }) {
  const queries = step.queries?.length ? step.queries : step.query ? [{ query: step.query, found: -1 }] : [];
  return (
    <div>
      {step.error && <div className="mb-8"><ErrorDetail error={step.error} /></div>}
      {step.warning && <div className="mb-8"><ErrorDetail error={step.warning} /></div>}
      {breakdown(step) && <Text size="sm" className="mb-4">Found: {breakdown(step)}.</Text>}
      {step.source === "GitHub issues" && !step.error && (
        <Text size="sm" tone="muted" className="mb-4">
          {step.gpu ? `First issues that report speed (throughput, benchmark, tok/s) on ${step.gpu}, then other issues that mention ${step.gpu} or a GPU of the same generation, then pull requests.`
            : "Issues come first (people reporting how they ran a model); pull requests only fill the remaining places."}
        </Text>
      )}
      {queries.map((q, i) => (
        <Text size="sm" tone="muted" key={i}>
          <Mono>{q.query}</Mono>{q.found >= 0 ? ` → ${q.found === 0 ? "nothing new" : `${q.found} new page${q.found === 1 ? "" : "s"}`}` : ""}
        </Text>
      ))}
    </div>
  );
}

// ---------------------------------------------------------------- details

function CandidateLine({ c, trialById, keptIds, base, finished }: {
  c: AgentCandidate; trialById: Map<number, Trial>; keptIds: Set<number>; base: number | null; finished: boolean;
}) {
  const v = c.validation;
  const flags = flagText(c.flags, v?.env);
  const trial = c.tried_trial_id ? trialById.get(c.tried_trial_id) : undefined;
  let status: React.ReactNode;
  if (!v?.ok) status = <Text as="span" size="sm" tone="error"> · {(v?.reasons ?? []).join("; ") || "rejected"}</Text>;
  else if (trial) {
    const [tone, label] = trialResult(trial, keptIds.has(c.id), gain(trial.tps_per_gpu, base), finished);
    status = <> · <Link to={`/trials/${trial.id}`} onClick={(e) => e.stopPropagation()}>trial {trial.number}</Link>: <Text as="span" size="sm" tone={tone === "ok" ? "success" : tone === "bad" ? "error" : "muted"}>{label}</Text></>;
  } else if (v.result) status = <Text as="span" size="sm" tone="muted"> · not tried: {v.result}</Text>;
  else status = finished
    ? <Text as="span" size="sm" tone="muted"> · passed our checks, not tried in this job</Text>
    : <Text as="span" size="sm" tone="success"> · queued for the speed test</Text>;
  const meta = [v?.gpu === "any" ? "official, for any GPU" : v?.gpu ? `reported on ${v.gpu}` : "GPU not stated", c.sglang_version ? `SGLang ${c.sglang_version}` : null,
    v?.reported_result ? `reported: ${v.reported_result}` : null].filter(Boolean).join(" · ");
  return (
    <div className="mb-8">
      <div>
        {v?.ok ? <CheckCircleIcon size={15} className="c-success" style={{ verticalAlign: "-3px", marginRight: 5 }} />
          : <CancelIcon size={15} className="c-error" style={{ verticalAlign: "-3px", marginRight: 5 }} />}
        {(c.source_url ?? "").startsWith("https://huggingface.co/") && <Badge size="sm" tone="info" variant="outline" label="Official" style={{ marginRight: 6 }} />}
        <Mono>{flags}</Mono><CopyButton text={flags} />{status}
        {v?.ok && v.rank && (
          <Tooltip title={`Ideas are tried in this order, the most likely to help the job's goal first: ${v.rank.why}`}>
            <Badge size="sm" variant="outline" label={`${ordinal(v.rank.place)} to try of ${v.rank.of}`} style={{ marginLeft: 6 }} />
          </Tooltip>
        )}
      </div>
      {v?.adapted && (
        <Text size="sm" tone="muted" style={{ marginBlock: 2 }}>
          Adapted from a {v.adapted.from_gpus}-GPU setup: <Mono>{flagText(v.adapted.removed)}</Mono> left out (this server
          allows fewer GPUs), the other settings run with this job's own GPU layout.
        </Text>
      )}
      {Object.entries(v?.hints ?? {}).map(([k, x]) => (
        <Text key={k} size="sm" tone="muted" style={{ marginBlock: 2 }}>
          <Mono>--{k.replace(/_/g, "-")} {x}</Mono> from this page is tried by the speed search's MoE engine step instead,
          with a GSM8K check, because it can change results.
        </Text>
      ))}
      {v?.quote && <div className="quote text-sm">“{v.quote}”</div>}
      {!v?.quote && v?.why && <Text size="sm" tone="muted" style={{ marginBlock: 2 }}>Why: {v.why}</Text>}
      <Text size="xs" tone="muted">{meta}</Text>
      {/^https?:\/\//.test(c.source_url ?? "") && (
        <Text size="xs" tone="muted">
          Source: <UrlLink href={c.source_url!} onClick={(e) => e.stopPropagation()} />
        </Text>
      )}
    </div>
  );
}

function CandidateList(props: { cands: AgentCandidate[]; trialById: Map<number, Trial>; keptIds: Set<number>; base: number | null; finished: boolean }) {
  const place = (c: AgentCandidate) => c.validation?.rank?.place ?? Number.MAX_SAFE_INTEGER;
  const sorted = [...props.cands].sort((a, b) => Number(!!b.validation?.ok) - Number(!!a.validation?.ok) || place(a) - place(b));
  return <div>{sorted.map((c) => <CandidateLine key={c.id} c={c} {...props} />)}</div>;
}

function PageDetail({ step, cands, ...rest }: {
  step: AgentStep; cands: AgentCandidate[]; trialById: Map<number, Trial>; keptIds: Set<number>; base: number | null; finished: boolean;
}) {
  const meta = [KIND_LONG[step.source ?? ""] ?? "GitHub issue",
    step.matched ? `found by "${step.matched}"${step.perf ? " with speed words" : ""}${step.match === "family" ? " (the model family's name)" : ""}` : null,
    step.updated ? `updated ${dateTime(step.updated)}` : null,
    step.seconds !== undefined ? `LLM took ${step.seconds < 1 ? "under 1" : num(step.seconds, 0)} s` : null,
    step.tokens ? `${num(step.tokens / 1000, 1)}k tokens` : null].filter(Boolean).join(" · ");
  return (
    <div>
      {step.status === "error" && step.error && <div className="mb-8"><ErrorDetail error={step.error} /></div>}
      {step.status === "reading" && <Text size="sm" tone="muted" className="mb-8">Waiting for the LLM…</Text>}
      {(step.files ?? []).length > 0 && (
        <Text size="sm" tone="muted" className="mb-8">
          Also read the launch commands in its changed files: {(step.files ?? []).map((f) => f.split("/").pop()).join(", ")}.
        </Text>
      )}
      {cands.length > 0 && <CandidateList cands={cands} {...rest} />}
      {(step.issues ?? []).map((k) => (
        <div key={k.error_text} className="mb-8">
          <Badge size="sm" tone="warning" variant="outline" label="Known issue" style={{ marginRight: 8 }} />
          <Mono>{k.error_text}</Mono>
          {k.fix && <Text size="sm" tone="muted">Fix: {k.fix} · used to explain failed trials</Text>}
        </div>
      ))}
      {(step.issues_ignored ?? []).map((k) => (
        <div key={k.error_text} className="mb-8">
          <Badge size="sm" variant="outline" label="Ignored" style={{ marginRight: 8 }} />
          <Mono>{k.error_text}</Mono>
          <Text size="sm" tone="muted">Not kept as a known issue: {k.why}, so it could explain the wrong failure.</Text>
        </div>
      ))}
      {step.status === "done" && !cands.length && !(step.issues ?? []).length && !(step.issues_ignored ?? []).length && (
        <Text size="sm" tone="muted" className="mb-8">Nothing about this model's server settings on this page.</Text>
      )}
      <Text size="xs" tone="muted">
        {meta}{step.url && <> · <UrlLink href={step.url} onClick={(e) => e.stopPropagation()} /></>}
      </Text>
    </div>
  );
}

function TrialDetail({ trial, won, base, finished }: { trial: Trial; won: boolean; base: number | null; finished: boolean }) {
  return (
    <Row gap={8} wrap style={{ rowGap: 4 }}>
      <Text size="sm">
        {trial.tps_per_gpu !== null ? `${num(trial.tps_per_gpu)} tok/s per GPU vs ${num(base)} for the start config` : trial.failure_reason ?? "No speed result yet"}
        {trial.accuracy_delta_pp !== null ? ` · GSM8K ${ppCheck(trial.accuracy_delta_pp, trial.accuracy_mode)}` : ""}
      </Text>
      {won && <Badge tone="primary" label={finished ? "In final config" : "Best so far"} />}
      <Link to={`/trials/${trial.id}`} className="text-sm" onClick={(e) => e.stopPropagation()}>open trial {trial.number} ↗</Link>
    </Row>
  );
}

===== FILE: src/ModelEval/pages/Jobs/BatchUpload.tsx =====
// "Upload YAML" tab of the Submit job page: check a jobs file, fill in missing base accuracy, submit all or none.
import { useRef, useState } from "react";
import { useNavigate } from "../../router";
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { Alert, Button, Row, Table, TextField, cx } from "../../ui";
import { CheckCircleIcon, DocumentIcon, DownloadIcon, ErrorIcon, UploadIcon } from "../../ui/icons";
import { ApiError } from "../../../api/axiosInstance1";
import { jobFiles, jobsApi } from "../../api/endpoints/jobs";
import type { BatchCheck, BatchIssue, BatchRow } from "../../api/jobs";

const MAX_BYTES = 256 * 1024;

const accError = (v: string) => {
  if (!v.trim()) return "Enter the GSM8K base accuracy";
  const n = Number(v);
  return Number.isNaN(n) || n <= 0 || n > 100 ? "A number greater than 0 and up to 100" : null;
};
const at = (i: BatchIssue) => (i.line ? `Line ${i.line}: ` : "");

export default function BatchUpload() {
  const [fileName, setFileName] = useState<string | null>(null);
  const [text, setText] = useState<string | null>(null);
  const [check, setCheck] = useState<BatchCheck | null>(null);
  const [acc, setAcc] = useState<Record<number, string>>({});
  const [message, setMessage] = useState<string | null>(null);
  const [dragging, setDragging] = useState(false);
  const input = useRef<HTMLInputElement>(null);
  const navigate = useNavigate();
  const qc = useQueryClient();

  const runCheck = useMutation({
    mutationFn: (yaml: string) => jobsApi.checkBatch(yaml),
    onSuccess: (c) => {
      setCheck(c);
      setAcc(Object.fromEntries(c.jobs.map((r) => [r.index, r.base_accuracy == null ? "" : String(r.base_accuracy)])));
    },
  });

  const submit = useMutation({
    mutationFn: () => jobsApi.createBatch({
      yaml: text!,
      base_accuracy: Object.fromEntries(Object.entries(acc).filter(([, v]) => !accError(v)).map(([k, v]) => [k, Number(v)])),
    }),
    onSuccess: () => { qc.invalidateQueries({ queryKey: ["jobs"] }); navigate("/jobs"); },
    onError: (e) => {
      const d = e instanceof ApiError ? (e.detail as { message?: string; check?: BatchCheck } | undefined) : undefined;
      if (d?.check) setCheck(d.check);
      setMessage(d?.message ? `${d.message[0].toUpperCase()}${d.message.slice(1)}.` : (e as Error).message);
    },
  });

  const load = async (file: File | undefined) => {
    if (!file) return;
    setMessage(null); setCheck(null); runCheck.reset(); submit.reset();
    setFileName(file.name);
    if (!/\.ya?ml$/i.test(file.name)) { setText(null); setMessage("Choose a .yaml or .yml file."); return; }
    if (file.size > MAX_BYTES) { setText(null); setMessage("The file is larger than 256 KB."); return; }
    const t = await file.text();
    setText(t);
    runCheck.mutate(t);
  };

  const clear = () => {
    setFileName(null); setText(null); setCheck(null); setAcc({}); setMessage(null);
    runCheck.reset(); submit.reset();
    if (input.current) input.current.value = "";
  };

  // base-accuracy errors are fixed in the table; every other error must be fixed in the file
  const otherErrors = (r: BatchRow) => r.errors.filter((e) => e.field !== "base_accuracy");
  const rowProblems = (r: BatchRow) => {
    const a = accError(acc[r.index] ?? "");
    return [...(a ? [{ message: a, field: "base_accuracy", line: null }] : []), ...otherErrors(r)];
  };
  const rows = check?.jobs ?? [];
  const ready = rows.filter((r) => rowProblems(r).length === 0).length;
  const fileOk = !!check && check.file_errors.length === 0;
  const allReady = fileOk && rows.length > 0 && ready === rows.length;

  const onSubmit = () => {
    setMessage(null);
    if (!allReady) { setMessage("Fix the errors first. No jobs were created."); return; }
    submit.mutate();
  };

  return (
    <div>
      <div
        onDragOver={(e) => { e.preventDefault(); setDragging(true); }}
        onDragLeave={() => setDragging(false)}
        onDrop={(e) => { e.preventDefault(); setDragging(false); load(e.dataTransfer.files[0]); }}
        className={cx("dropzone", dragging && "is-over")}>
        <span className={cx("dropzone-icon", fileName && "is-set")}><DocumentIcon size={22} /></span>
        <div className="grow">
          <div className="fw-600 truncate">{fileName ?? "Drop a jobs file here"}</div>
          <div className="text-sm muted">
            {check ? `${rows.length} job${rows.length === 1 ? "" : "s"} · drop another file to replace it`
              : "YAML file with one entry per model, up to 20 jobs"}
          </div>
        </div>
        <input ref={input} type="file" accept=".yaml,.yml" hidden onChange={(e) => load(e.target.files?.[0])} />
        <Button variant="outline" startIcon={<UploadIcon size={16} />} onClick={() => input.current?.click()}>Choose file</Button>
      </div>
      <Button size="sm" startIcon={<DownloadIcon size={15} />} href={jobFiles.batchSample()} download className="mt-8">
        Download sample YAML
      </Button>

      {runCheck.isPending && <Alert tone="info" className="mt-16">Checking the file…</Alert>}
      {runCheck.isError && <Alert tone="error" className="mt-16">{(runCheck.error as Error).message}</Alert>}

      {check && check.file_errors.length > 0 && (
        <Alert tone="error" className="mt-16" title="The file can't be used yet. Fix it and upload it again.">
          <ul>
            {check.file_errors.map((e, i) => <li key={i}>{at(e)}{e.message}</li>)}
          </ul>
        </Alert>
      )}

      {fileOk && rows.length > 0 && (
        <Alert tone={allReady ? "success" : "warning"} className="mt-16">
          {allReady ? `All ${rows.length} jobs are ready to submit.`
            : `${ready} of ${rows.length} jobs ready. Enter missing base accuracy in the table; fix other errors in the file and upload it again.`}
        </Alert>
      )}

      {rows.length > 0 && (
        <div className="panel mt-16" style={{ overflow: "hidden", background: "var(--card)" }}>
          <Table dense>
            <thead>
              <tr>
                <th style={{ width: 36 }}>#</th>
                <th>Model name</th>
                <th>Model path</th>
                <th style={{ width: 90 }}>Docker cmd</th>
                <th style={{ width: 130 }}>Base acc. (%)</th>
                <th style={{ width: 110 }}>Check</th>
              </tr>
            </thead>
            <tbody>
              {rows.map((r) => {
                const problems = rowProblems(r);
                return (
                  <tr key={r.index}>
                    <td className="top muted">{r.index}</td>
                    <td className="top">
                      {r.model_name ?? <span className="faint">missing</span>}
                      {problems.length > 0 && (
                        <ul className="c-error text-xs" style={{ margin: "4px 0 0", paddingLeft: 16 }}>
                          {problems.map((e, i) => <li key={i}>{at(e)}{e.message}</li>)}
                        </ul>
                      )}
                      {r.warnings.map((w, i) => (
                        <div key={i} className="c-warning text-xs mt-4">{w}</div>
                      ))}
                    </td>
                    <td className="top mono break">{r.model_path ?? "Not given"}</td>
                    <td className="top">{r.has_docker_command ? "Yes" : "No"}</td>
                    <td className="top">
                      <TextField size="sm" value={acc[r.index] ?? ""} placeholder="Required" fullWidth={false}
                        error={!!accError(acc[r.index] ?? "")}
                        onChange={(e) => { setAcc((s) => ({ ...s, [r.index]: e.target.value })); setMessage(null); }}
                        inputMode="decimal" aria-label={`Base accuracy for job ${r.index}`}
                        style={{ width: 100 }} />
                    </td>
                    <td className="top">
                      {problems.length === 0
                        ? <Row gap={4} className="c-success text-sm fw-600"><CheckCircleIcon size={16} /><span>Ready</span></Row>
                        : <Row gap={4} className="c-error text-sm fw-600"><ErrorIcon size={16} /><span>{problems.length} error{problems.length === 1 ? "" : "s"}</span></Row>}
                    </td>
                  </tr>
                );
              })}
            </tbody>
          </Table>
        </div>
      )}

      {message && <Alert tone="error" className="mt-16">{message}</Alert>}
      <Row gap={8} wrap className="mt-16">
        <p className="text-sm muted grow">
          {rows.length > 0 ? "All jobs are created together, or none are. They wait in the queue in file order; a higher priority runs first." : ""}
        </p>
        {fileName && <Button onClick={clear}>Clear</Button>}
        {rows.length > 0 && (
          <Button variant="solid" onClick={onSubmit} disabled={submit.isPending}>
            {submit.isPending ? "Submitting…" : `Submit all (${rows.length} job${rows.length === 1 ? "" : "s"})`}
          </Button>
        )}
      </Row>
    </div>
  );
}

===== FILE: src/ModelEval/pages/Jobs/JobDetailPage.tsx =====
import { useState } from "react";
import { Link as RouterLink, useParams } from "../../router";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import {
  Alert, Badge, Button, Card, CardBody, CardHeader, Checkbox, Col, Grid, Link, LinkButton, Loading, Row, Segmented, Spacer,
  Table, Tabs, Tooltip as UiTooltip, UrlLink, cx,
} from "../../ui";
import { ChevronLeftIcon, CompareIcon } from "../../ui/icons";
import { ApiError } from "../../../api/axiosInstance1";
import { jobsApi } from "../../api/endpoints/jobs";
import type { JobDetail, Trial } from "../../api/jobs";
import AgentTab from "./AgentTab";
import { SourceChip, StatusChip, VerdictChip } from "../../components/common/Chips";
import JobStepper from "../../components/common/JobStepper";
import StaleJobWarning from "../../components/common/StaleJobWarning";
import { LiveLine } from "../../components/common/ServerLog";
import BestSoFarChart, { bestSoFarPoints, retestOf, shortLabel } from "../../components/common/BestSoFarChart";
import { CATEGORICAL, ChartLegend, ChartTitle, NoData } from "../../components/common/chartKit";
import UsersChart, { userCounts, type CurveKey } from "../../components/common/UsersChart";
import { TrialGpus } from "../../components/common/GpuTiles";
import FinalConfig from "../../components/job/FinalConfig";
import JobAnswer from "../../components/job/JobAnswer";
import SearchStory from "../../components/job/SearchStory";
import ReportView from "../../components/job/ReportView";
import { profileStatus } from "../../api/profiles";
import { PerfConfigTab, PerfResultsTab } from "../Perf/PerfResults";
import { PerfRunsLine, StartPerfButton } from "../Perf/StartPerfDialog";
import AgentSource, { reasonWithoutUrl } from "../../components/common/AgentSource";
import { useMe } from "../../hooks/useAuth";
import { accPct, dateTime, duration, goalText, GROUP_LABEL, ms, num, phaseLabel, ppCheck, usersText, workloadText } from "../../utils/format";
import { cardOf, useAgentRuns } from "../../components/agent/modelCard";
import AccuracySampling from "./AccuracySampling";
import { verifiedJobOf } from "../../components/common/JobStepper";

const TABS = [["overview", "Overview"], ["trials", "Trials"], ["compare", "Compare trials"], ["agent", "Agent candidates"],
  ["log", "Log"], ["report", "Validation report"]] as const;
const PERF_TABS = [["overview", "Results"], ["config", "Configuration & checks"], ["log", "Log"]] as const;

export default function JobDetailPage() {
  const id = Number(useParams().id);
  const { data: me } = useMe();
  const canRun = me?.role === "admin" || me?.role === "submitter";     // the server refuses others
  const [tab, setTab] = useState<string>("overview");
  const [selected, setSelected] = useState<number[]>([]);
  const qc = useQueryClient();
  const { data: job, isLoading, error } = useQuery({
    queryKey: ["job", id], queryFn: () => jobsApi.get(id),
    refetchInterval: (q) => (q.state.data && ["queued", "preparing", "running"].includes(q.state.data.status) ? 5000 : false),
  });
  const cancel = useMutation({
    mutationFn: () => jobsApi.cancel(id),
    onSuccess: () => { qc.invalidateQueries({ queryKey: ["job", id] }); qc.invalidateQueries({ queryKey: ["jobs"] }); },
  });

  if (isLoading) return <Loading />;
  // a 422 here means the address has no valid number (e.g. /jobs/abc): for the reader that is "not found"
  if (error || !job) return <Alert tone="error">{error && !(error instanceof ApiError && error.status === 422) ? (error as Error).message : "Job not found"}</Alert>;
  const benchTrials = job.trials.filter((t) => t.tps_per_gpu !== null);
  const sel = selected.length ? selected : defaultSelection(job);
  const active = ["queued", "preparing", "running"].includes(job.status);
  const perf = job.kind === "ai_perf";
  const finished = job.status === "done";
  const stop = job.stop_reason && !/^(Verify only|Single trial: your configuration, no search)/.test(job.stop_reason) ? job.stop_reason : null;
  const facts: (readonly [string, string | JSX.Element])[] = perf
    ? [["Workflow", "AI Perf"], ["Profiles", (job.perf_profiles ?? []).join(", ")],
       ...(job.source_job_id ? [["Config from", <Link to={`/jobs/${job.source_job_id}`}>job #{job.source_job_id}</Link>] as const] : []),
       ...((job.server_name ?? "").startsWith("endpoint ")     // a deployed endpoint: no image, no folder of ours
         ? [["Endpoint", job.model_path] as const]
         : [["Server", job.server_name ?? ""] as const, ["Image", job.image ?? "default"] as const, ["Model folder", job.model_path] as const])]
    : [["Goal", goalText(job.goal)], ["Workload", workloadText(job.workload)], ["Base GSM8K", `${job.base_accuracy}%`],
       ["Server", job.server_name ?? ""], ["Image", job.image ?? "default"], ["Model folder", job.model_path]];

  return (
    <div>
      <Link to="/jobs" className="row text-sm" style={{ gap: 2, display: "inline-flex" }}><ChevronLeftIcon size={16} /> Jobs</Link>
      <Card className="mt-12">
        <CardBody>
          <div className="job-head">
            <div className="grow">
              <h2 className="title-lg">#{job.id} · {job.model_name}</h2>
              {/* labelled facts instead of one long run-on line */}
              <div className="job-facts">
                {facts.filter(([, v]) => v).map(([k, v]) => (
                  <div key={k} className="minw0">
                    <div className="text-xs muted">{k}</div>
                    <div className={k === "Model folder" || k === "Image" || k === "Endpoint" ? "text-sm mono" : "text-sm"} style={{ overflowWrap: "anywhere" }}>{v}</div>
                  </div>
                ))}
              </div>
              {!perf && <ProfileTag job={job} />}
              {!perf && <PerfRunsLine job={job} />}
            </div>
            <Row gap={8} wrap className="job-acts">
              <StatusChip status={job.status} />
              {job.verdict && <VerdictChip verdict={job.verdict} />}
              {!perf && job.best && !active && (
                <Button size="sm" variant="outline" to={`/compare?jobs=${job.id}`} startIcon={<CompareIcon size={15} />}>Compare with…</Button>)}
              <StartPerfButton job={job} canRun={canRun} />
              {active && canRun && (
                <Button size="sm" variant="outline" className="c-error" onClick={() => cancel.mutate()} disabled={cancel.isPending || job.cancel_requested}>
                  {job.cancel_requested ? "Cancelling…" : "Cancel job"}
                </Button>
              )}
            </Row>
          </div>
          {/* a finished job leads with its answer; the steps matter while it runs, or to see where it stopped */}
          {!perf && !finished && <>
            <div className="divider" style={{ margin: "16px 0 4px" }} />
            <JobStepper job={job} trials={job.trials} />
          </>}
          {active && (() => {
            const now = [...job.trials].reverse().find((t) => t.status === "running");
            return now ? (
              <RouterLink to={`/trials/${now.id}`} style={{ color: "inherit", textDecoration: "none", display: "block" }}>
                <LiveLine trial={now} showTrial />
              </RouterLink>
            ) : null;
          })()}
          <StaleJobWarning job={job} />
          {active && job.cancel_requested && (
            <Alert tone="info" className="mt-8">
              Cancel requested. The worker stops this job: the running trial is closed, the job's containers on the
              server are removed, and the status changes to Cancelled. Trials that already finished stay on this page.
            </Alert>
          )}
          {!perf && <VerifyNotice job={job} />}
          {job.kind === "single_trial" && <SingleNotice job={job} />}
          {finished && (
            <p className="text-sm muted mt-12">
              Finished {dateTime(job.finished_at)}{job.started_at ? ` · took ${duration(job.started_at, job.finished_at)}` : ""}{stop ? ` · ${perf ? "" : "Why the search ended: "}${stop}` : ""}
            </p>
          )}
          {stop && !finished && (
            <Alert tone={job.status === "alerted" || job.status === "failed" ? "error" : "info"} className="mt-8">
              {job.failure_kind === "input" && <b>Input problem: fix the job and submit it again. </b>}
              {stop}
            </Alert>
          )}
          {cancel.isError && <Alert tone="error" className="mt-8">{(cancel.error as Error).message}</Alert>}
        </CardBody>
      </Card>

      <Tabs value={tab} onChange={setTab} className="mt-24" items={(perf ? PERF_TABS : TABS).map(([k, l]) => ({ value: k as string, label: l }))} />

      {perf && tab === "overview" && <PerfResultsTab job={job} />}
      {perf && tab === "config" && <PerfConfigTab job={job} />}
      {perf && tab === "log" && <Log job={job} />}
      {!perf && <>
      {tab === "overview" && <Overview job={job} onReport={() => setTab("report")} />}
      {tab === "trials" && <Trials job={job} selected={sel} onToggle={(n) => setSelected((s) => {
        const base = s.length ? s : sel;
        return base.includes(n) ? base.filter((x) => x !== n) : [...base, n];
      })} onCompare={() => setTab("compare")} canRun={canRun} />}
      {tab === "compare" && <Compare jobId={job.id} gpus={job.job_gpus} trials={benchTrials} selected={sel} users={job.goal?.concurrency || 64 /* as the backend: goal_concurrency */} onPick={() => setTab("trials")} />}
      {tab === "agent" && <AgentTab job={job} />}
      {tab === "log" && <Log job={job} />}
      {tab === "report" && <ReportView job={job} />}
      </>}
    </div>
  );
}

function defaultSelection(job: JobDetail): number[] {
  const b = job.trials.filter((t) => t.tps_per_gpu !== null);
  const best = job.best?.trial_number;
  const picks = [b[0]?.number, b[Math.floor(b.length / 3)]?.number, b[Math.floor((2 * b.length) / 3)]?.number, best];
  return [...new Set(picks.filter((x): x is number => typeof x === "number"))];
}

function Overview({ job, onReport }: { job: JobDetail; onReport: () => void }) {
  const metric = job.goal?.metric ?? "tps_per_gpu";
  const hasCurve = bestSoFarPoints(job.trials, metric).length > 0;
  const label = metric === "tps_per_gpu" ? "tok/s per GPU" : `${metric.toUpperCase()} p95 (ms)`;
  // a single trial and a verify-only job have no speed search and no accuracy loop: their one trial is the accuracy check
  const oneTrial = job.kind === "single_trial" || verifiedJobOf(job.trials, job.kind) !== null;
  const accuracy = job.trials.filter((t) => (oneTrial ? t.phase === "verify" : t.phase === "A" || t.phase === "baseline"));
  const active = ["queued", "preparing", "running"].includes(job.status);
  return (
    <Grid>
      {job.best && <Col xs={12}><JobAnswer job={job} onReport={onReport} /></Col>}
      {!oneTrial && <Col xs={12} md={8}>
        <Card className="h100">
          <CardBody>
            <ChartTitle title={`Best-so-far curve · ${label} at ${usersText(job.goal?.concurrency ?? 64)}`}
              sub="Each dot is one speed trial; the orange line is the best so far. Hover a dot for what it tried." />
            {!hasCurve ? <NoData height={280} text={active
                ? "No speed trials yet. They start after the accuracy phase."
                : "No speed trials: the job ended before the speed search."} />
              : <BestSoFarChart trials={job.trials} metric={metric} limits={job.goal ?? undefined} chosen={["done", "partial", "alerted"].includes(job.status) ? job.best?.trial_number ?? null : null} />}
          </CardBody>
        </Card>
      </Col>}
      <Col xs={12} md={oneTrial ? 12 : 4}>
        <FinalConfig job={job} from={startSource(job)}
          title={oneTrial ? "Configuration" : !job.best || active ? "Best setup so far"
            : job.verdict === "hold" ? "Fastest measured, did not pass" : job.verdict ? "Chosen setup" : "Best measured"} />
      </Col>
      {!oneTrial && <Col xs={12} className="hide-empty"><SearchStory job={job} /></Col>}
      {(job.accuracy_by_sampling ?? []).some((r) => r.this_job) && <Col xs={12}><AccuracySampling job={job} /></Col>}
      <Col xs={12}>
        <Card>
          <CardBody>
            <CardHeader title={oneTrial ? "Accuracy check (full GSM8K)" : "Accuracy loop (Phase A)"} />
            {accuracy.length === 0 ? <p className="muted">{active ? "Not started yet." : "Did not run: the job ended before the accuracy checks."}</p> : (
              <Table dense>
                <thead><tr><th>#</th><th>Change and reason</th><th className="right">GSM8K</th><th className="right">vs base</th><th>Result</th></tr></thead>
                <tbody>
                  {accuracy.map((t) => (
                    <tr key={t.id}>
                      <td className="muted num">{t.number}</td><td>{t.planner_reason}</td>
                      <td className="right nowrap num fw-600">{accPct(t.accuracy)}</td>
                      <td className="right nowrap num">{ppCheck(t.accuracy_delta_pp, t.accuracy_mode)}</td><td><StatusChip status={t.status} /></td>
                    </tr>
                  ))}
                </tbody>
              </Table>
            )}
          </CardBody>
        </Card>
      </Col>
    </Grid>
  );
}

const ACCURACY_PHASES = ["baseline", "A", "verify", "fallback"];

/** A latency at the goal user count; over your limit it is orange and says so on hover. */
function LatencyCell({ v, limit, name }: { v: number | null | undefined; limit?: number | null; name: string }) {
  const over = !!limit && v != null && v > limit;
  return <td className={cx("right nowrap num", over && "c-warning fw-600")} title={over ? `Over your limit: ${name} ≤ ${ms(limit)}` : undefined}>{ms(v)}</td>;
}

/** Which filter a trial belongs to: accuracy steps, one filter per speed-search group, re-tests and stability. */
function filterOf(t: Trial): string {
  if (ACCURACY_PHASES.includes(t.phase)) return "accuracy";
  if (t.phase === "retest" || t.phase === "stability") return "final";
  const g = t.search_group ?? "";
  return g.startsWith("speculative") ? "speculative" : g || "other";
}

const FILTER_LABEL: Record<string, string> = { all: "All", accuracy: "Accuracy", final: "Re-tests & stability",
  agent: "Agent ideas", other: "Other", ...GROUP_LABEL };

function Trials({ job, selected, onToggle, onCompare, canRun }: { canRun: boolean; job: JobDetail; selected: number[]; onToggle: (n: number) => void; onCompare: () => void }) {
  const [group, setGroup] = useState("all");
  // only the filters this job has trials for, in the order the job runs them
  const present = [...new Set(job.trials.map(filterOf))];
  const filters = ["all", ...present.filter((f) => f !== "final"), ...(job.trials.some((t) => t.source === "agent") ? ["agent"] : []),
    ...(present.includes("final") ? ["final"] : [])];
  const rows = job.trials.filter((t) => group === "all" || (group === "agent" ? t.source === "agent" : filterOf(t) === group));
  return (
    <div>
      <Row gap={10} wrap className="mb-12" style={{ rowGap: 10 }}>
        <Segmented size="sm" value={group} onChange={setGroup} items={filters.map((g) => ({ value: g, label: FILTER_LABEL[g] ?? g }))} />
        <Spacer />
        <span className="text-xs muted">tok/s, TTFT and TPOT at {usersText(job.goal?.concurrency || 64)} (the goal); all user counts are on each trial's page{job.goal?.ttft_p95_ms || job.goal?.tpot_p95_ms ? "; orange: over your limit" : ""}</span>
        <span className="text-sm muted">{selected.length} selected</span>
        <Button size="sm" variant="solid" onClick={onCompare} disabled={selected.length < 1}>Compare selected</Button>
        <StartPerfButton job={job} canRun={canRun} />
      </Row>
      <Card>
        <Table dense>
          <thead>
            <tr>
              <th style={{ width: 40 }} /><th>#</th><th>Phase</th><th>Change and reason</th>
              <th>Source</th><th>GPUs</th><th className="right">GSM8K vs base</th><th className="right">tok/s per GPU</th>
              <th className="right">TTFT p95</th><th className="right">TPOT p95</th><th>Status</th>
            </tr>
          </thead>
          <tbody>
            {rows.map((t) => {
              const isBest = job.best?.trial_number === t.number;
              return (
                <tr key={t.id} className={cx(isBest && "is-selected")}>
                  <td>
                    <Checkbox checked={selected.includes(t.number)} disabled={t.tps_per_gpu === null}
                      onChange={() => onToggle(t.number)} aria-label={`select trial ${t.number}`} />
                  </td>
                  <td><Link to={`/trials/${t.id}`} className="num">{t.number}</Link></td>
                  <td className="nowrap">{phaseLabel(t.phase)}{isBest && <Badge size="sm" tone="primary" label="best" className="ml-8" />}</td>
                  <td style={{ minWidth: 260 }}>{reasonWithoutUrl(t.planner_reason, t.agent_source)}
                    <AgentSource s={t.agent_source} maxWidth="none" /></td>
                  <td><SourceChip source={t.source} /></td>
                  <td><TrialGpus gpus={t.gpus} all={job.job_gpus} stacked /></td>
                  <td className="right nowrap num">{ppCheck(t.accuracy_delta_pp, t.accuracy_mode)}</td>
                  <td className="right num fw-600">{num(t.tps_per_gpu)}</td>
                  <LatencyCell v={t.ttft_p95_ms} limit={job.goal?.ttft_p95_ms} name="TTFT p95" />
                  <LatencyCell v={t.tpot_p95_ms} limit={job.goal?.tpot_p95_ms} name="TPOT p95" />
                  <td><StatusChip status={t.status} /></td>
                </tr>
              );
            })}
          </tbody>
        </Table>
      </Card>
    </div>
  );
}

function Compare({ jobId, gpus, trials, selected, users, onPick }: { jobId: number; gpus?: number[]; trials: Trial[]; selected: number[]; users: number | null; onPick: () => void }) {
  const { data } = useQuery({ queryKey: ["curves", jobId], queryFn: () => jobsApi.curves(jobId) });
  const chosen = (data?.trials ?? []).filter((c) => selected.includes(c.number));
  const cfgs = trials.filter((t) => selected.includes(t.number));
  const keys = [...new Set(cfgs.flatMap((t) => Object.keys(t.config)))].sort();
  const differs = keys.filter((k) => new Set(cfgs.map((t) => JSON.stringify(t.config[k] ?? null))).size > 1);
  /** "re-test of #2" for confirm re-runs (same settings as the original), else what the trial tried */
  const what = (n: number) => {
    const t = trials.find((x) => x.number === n);
    if (!t) return "";
    const of = retestOf(t);
    return of !== null ? `re-test of #${of}` : shortLabel(t);
  };
  const series = chosen.map((t) => ({ name: `#${t.number}`, what: what(t.number), points: t.points }));
  const concs = userCounts(series);
  const at = users ? <span className="muted" style={{ fontWeight: 400 }}> at {usersText(users)}</span> : null;   // the job's goal user count
  // TPOT only when a chosen trial measured it (older runs did not)
  const curveCharts: (readonly [CurveKey, string, string])[] = [
    ["tps_per_gpu", "Throughput (tok/s per GPU)", "higher is better"],
    ["ttft_p95_ms", "Time to first token (TTFT, p95)", "ms, lower is better"],
    ...(chosen.some((t) => t.points.some((p) => p.tpot_p95_ms !== null))
      ? [["tpot_p95_ms", "Time per output token (TPOT, p95)", "ms, lower is better"] as const] : []),
  ];

  return (
    <div>
      <Alert tone="info" className="mb-16">
        Comparing {chosen.length} trial{chosen.length === 1 ? "" : "s"}. Tick trials in the <LinkButton onClick={onPick}>Trials</LinkButton> tab to change the selection.
        {cfgs.some((t) => retestOf(t) !== null) && " A re-test is the same config launched a second time, so its settings match the original."}
      </Alert>
      <Grid>
        {curveCharts.map(([k, title, sub]) => (
          <Col xs={12} md={(12 / curveCharts.length) as 4 | 6} key={k}>
            <Card className="h100"><CardBody>
              <ChartTitle title={title} sub={concs.length === 1 ? `${sub}, at ${usersText(concs[0])}` : `${sub}, by number of users`} />
              <ChartLegend items={chosen.map((t, i) => ({ label: `#${t.number} ${what(t.number)}`, color: CATEGORICAL[i % CATEGORICAL.length] }))} />
              <UsersChart series={series} metric={k} />
            </CardBody></Card>
          </Col>
        ))}
        <Col xs={12}>
          <Card><CardBody>
            <CardHeader title="What differs" />
            <Table dense>
              <thead><tr><th>Setting</th>{cfgs.map((t) => <th key={t.id}>#{t.number}</th>)}</tr></thead>
              <tbody>
                <tr><td className="fw-600">What it was</td>{cfgs.map((t) => <td key={t.id}>{what(t.number)}</td>)}</tr>
                {differs.map((k) => (
                  <tr key={k}><td className="mono">{k}</td>{cfgs.map((t) => <td key={t.id} className="mono">{t.config[k] === undefined
                    ? <span className="muted" title="Not set in this trial, so the engine default applies">default</span> : String(t.config[k])}</td>)}</tr>
                ))}
                <tr><td>GPUs</td>{cfgs.map((t) => <td key={t.id}><TrialGpus gpus={t.gpus} all={gpus} stacked /></td>)}</tr>
                <tr><td className="fw-600">tok/s per GPU{at}</td>{cfgs.map((t) => <td key={t.id} className="fw-700 num">{num(t.tps_per_gpu)}</td>)}</tr>
                <tr><td>TTFT p95{at}</td>{cfgs.map((t) => <td key={t.id} className="num">{ms(t.ttft_p95_ms)}</td>)}</tr>
                {cfgs.some((t) => t.tpot_p95_ms !== null) && <tr><td>TPOT p95{at}</td>{cfgs.map((t) => <td key={t.id} className="num">{ms(t.tpot_p95_ms)}</td>)}</tr>}
                <tr><td>GSM8K</td>{cfgs.map((t) => <td key={t.id} className="num">{t.accuracy_delta_pp === null ? <span className="muted">not checked</span> : ppCheck(t.accuracy_delta_pp, t.accuracy_mode)}</td>)}</tr>
              </tbody>
            </Table>
          </CardBody></Card>
        </Col>
      </Grid>
    </div>
  );
}

/** What a trial tried, without the error a failed one has at its end ("why:" shows it on its own line). */
function plan(t: Trial): string {
  const text = t.planner_reason ?? "", error = t.status === "fail" && t.failure_reason ? `; ${t.failure_reason}` : "";
  return error && text.endsWith(error) ? text.slice(0, -error.length) : text;
}

function Log({ job }: { job: JobDetail }) {
  // one row per trial in even columns (when · trial · step · result · what it tried); long text wraps in its own column
  const lines = job.trials.map((t) => ({
    id: t.id, when: t.started_at ? dateTime(t.started_at) : "not started", n: `trial ${t.number}`,
    step: `${t.phase}${t.search_group ? `/${t.search_group}` : ""}`, status: t.status.toUpperCase(), tone: t.status === "fail" ? "log-bad" : t.status === "pass" ? "log-ok" : undefined,
    text: `${plan(t)}${t.tps_per_gpu ? ` → ${num(t.tps_per_gpu)} tok/s per GPU` : ""}${t.accuracy_delta_pp !== null
      ? ` · ${t.phase === "stability" ? "final full GSM8K" : "GSM8K"} ${ppCheck(t.accuracy_delta_pp, t.accuracy_mode)}` : ""}`,
    why: t.status === "fail" && t.failure_reason ? t.failure_reason : null,
  }));
  const checks = job.kind === "ai_perf" ? [] : job.checklist ?? [];   // AI Perf shows its own under Configuration & checks
  const active = ["queued", "preparing", "running"].includes(job.status);
  return (
    <>
      {checks.length > 0 && (
        <Card className="mb-16"><CardBody>
          <CardHeader title="Checklist" sub={`What the job decided and why (draft models found or skipped, settings added, history used)${active ? ", updated at each phase and trial." : "; also in the validation report."}`} />
          <ol className="text-sm checklist">{checks.map((c, i) => <li key={i}>{c}</li>)}</ol>
        </CardBody></Card>
      )}
      <Card><CardBody>
        <CardHeader title="Planner log" />
        <div className="codebox dark">
          {!lines.length && "No trials yet."}
          <div className="plan-log">
            {lines.map((l) => (
              <div key={l.id} className="contents">
                <span className="dim">{l.when}</span><span className="tr">{l.n}</span><span className="dim">[{l.step}]</span><b className={l.tone}>{l.status}</b>
                <span className="what">{l.text}{l.why && <div className="log-bad">why: {l.why}</div>}</span>
              </div>
            ))}
          </div>
          {job.stop_reason && <div className={lines.length ? "mt-12" : undefined}>Stop: {job.stop_reason}</div>}
        </div>
        <p className="text-sm muted mt-8">Full server logs per trial are on the trial pages.</p>
      </CardBody></Card>
    </>
  );
}

const PROFILE_HELP: Record<string, string> = {
  approved: "Settings for this exact model, verified on this server.",
  researched: "Settings for this exact model from public sources; not yet verified on this server.",
  checked: "Settings for this exact model from public sources, checked by this job on this server: the profile check question found nothing wrong and GSM8K with these settings is within the tolerance.",
  family: "Same model family, different model: only the family-wide parts (parsers, required flags, never-change list) are used.",
};

/** A job that only re-checks an earlier job's best config says so plainly, with what was skipped and how to
 *  run a full search instead. */
function VerifyNotice({ job }: { job: JobDetail }) {
  const n = verifiedJobOf(job.trials, job.kind);
  if (n === null) return null;
  const earlier = n ? <Link to={`/jobs/${n}`}>job #{n}</Link> : "an earlier job";
  const done = ["done", "partial"].includes(job.status);
  return (
    <Alert tone="info" className="mt-8">
      <b>Verify only.</b> This model and setup were already tested in {earlier}, so this job {done ? "re-checked" : "re-checks"} that
      job's best config (one full GSM8K and speed test, then the stability test) instead of searching again.
      Phase A, Phase B and the re-tests are skipped, and the recipe agent's ideas are not tried.
      To search again, submit the job with <i>If this model was tested before</i> set to <b>Fresh search</b>.
    </Alert>
  );
}

/** A single-trial job says what it did and did not do. */
function SingleNotice({ job }: { job: JobDetail }) {
  const done = ["done", "partial"].includes(job.status);
  return (
    <Alert tone="info" className="mt-8">
      <b>Single trial.</b> This job {done ? "ran" : "runs"} your Docker command once: one full GSM8K and the
      speed test, then the report. Only what the model needs to run correctly is added (such as its reasoning
      parser), and the checklist says so. There is no search, no fix if it cannot start, and no stability test, so the
      verdict is at most a Conditional release. For the best settings, submit a <b>Model eval</b> job.
    </Alert>
  );
}

/** Where the job's starting config came from: the baseline trial's reason, or the verified job. */
function startSource(job: JobDetail): string | null {
  if (job.kind === "single_trial") return "your Docker command (single trial)";
  const n = verifiedJobOf(job.trials, job.kind);
  if (n !== null) return `the best config of ${n ? `job #${n}` : "an earlier job"} (verify only)`;
  // the first trial on the starting config names where it came from ("Starting config — SGLang cookbook: …")
  for (const t of job.trials) {
    const r = t.planner_reason ?? "";
    const m = /^Starting config(?: — |: )(.*?)(?: — |; |$)/.exec(r) ?? /(?: —|,) starting config: (.*?)(?: — |; |$)/.exec(r);
    if (m) return m[1];
  }
  return null;
}

/** The model card's full address next to the profile, when the recipe agent found the maker's page for this model. */
function ModelCardLink({ jobId }: { jobId: number }) {
  const card = cardOf(useAgentRuns(jobId).data);
  if (!card?.url || !["read", "gated"].includes(card.card_status ?? "")) return null;
  return (
    <UiTooltip title={card.card_status === "gated" ? "The maker's page on Hugging Face (needs a login to read)" : "The maker's page on Hugging Face, read by the recipe agent"}>
      <span className="text-sm muted">Model card: <UrlLink href={card.url} /></span>
    </UiTooltip>
  );
}

function ProfileTag({ job }: { job: JobDetail }) {
  const status = job.profile_status ?? "";
  const name = job.profile_display_name ?? job.profile_name;
  // profile_line is empty until the job has chosen; a job that stopped before that has no profile, not "none fits"
  const undecided = !job.profile_name && !job.profile_line;
  const active = ["queued", "preparing", "running"].includes(job.status);
  const label = undecided ? (active ? "chosen when the job starts" : "not chosen (stopped before)")
    : !job.profile_name ? "none (generic settings)"
    : status === "family" ? `${name} (same family only)`
    : `${name} v${job.profile_version ?? 1} (${status === "checked" ? "checked by this job" : profileStatus(status)})`;
  const color = !job.profile_name ? "neutral" : status === "approved" || status === "checked" ? "success" : status === "family" ? "info" : "warning";
  const help = undecided
    ? active ? "The model profile is picked when the job starts." : "The job ended before it picked a model profile."
    : !job.profile_name ? "No profile fits this model: generic settings are used."
    : `${PROFILE_HELP[status] ?? ""} Profile file: ${job.profile_name}.`;
  return (
    <Row gap={8} wrap className="mt-8">
      <span className="text-sm muted">Model profile</span>
      <UiTooltip title={help}>
        <Badge variant="outline" tone={color} label={label} />
      </UiTooltip>
      <ModelCardLink jobId={job.id} />
    </Row>
  );
}

===== FILE: src/ModelEval/pages/Jobs/JobsPage.tsx =====
import {
  AddCircleIcon, BoltIcon, CancelIcon, CheckCircleIcon, ChevronRightIcon, CompareIcon, ClockIcon, ErrorIcon, GaugeIcon, HistoryIcon, ListIcon,
  PlayCircleIcon, SearchIcon, ServerIcon, WarningIcon,
} from "../../ui/icons";
import { useMemo, useState, type ReactNode } from "react";
import { useNavigate } from "../../router";
import { useQuery } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, Checkbox, cx, Empty, Loading, Segmented, Spacer } from "../../ui";
import { jobsApi } from "../../api/endpoints/jobs";
import type { Job } from "../../api/jobs";
import { StatusChip, VerdictChip } from "../../components/common/Chips";
import { isStale } from "../../components/common/StaleJobWarning";
import { dateTime, duration, goalText, msNum, num } from "../../utils/format";

/** "#80" = job 80 only; a plain number matches that job id exactly; other text matches the model name, model folder,
 *  server or status, case-insensitive. */
const matches = (j: Job, q: string) => {
  const t = q.trim().toLowerCase();
  if (!t) return true;
  if (/^#\d+$/.test(t)) return String(j.id) === t.slice(1);
  return String(j.id) === t || [j.model_name, j.model_path, j.server_name ?? "", j.status].some((v) => (v ?? "").toLowerCase().includes(t));
};

/** The best trial in the job's own goal metric: [value, unit, tok/s line when the goal is a latency]. */
function bestInGoal(j: Job): [string, string, string | null] {
  const b = j.best;
  const metric = j.goal?.metric ?? "tps_per_gpu";
  if (!b) return ["—", metric === "ttft" ? "best TTFT p95" : metric === "tpot" ? "best TPOT p95" : "best tok/s/GPU", null];
  if (metric === "ttft" || metric === "tpot") {
    const v = metric === "ttft" ? b.ttft_p95_ms : b.tpot_p95_ms;
    return [v === null || v === undefined ? "—" : msNum(v), `ms ${metric === "ttft" ? "TTFT" : "TPOT"} p95`,
      b.tps_per_gpu !== null ? `${num(b.tps_per_gpu)} tok/s/GPU` : null];
  }
  return [num(b.tps_per_gpu), "best tok/s/GPU", null];
}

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

const KINDS = [{ value: "all", label: "All kinds" }, { value: "model_eval", label: "Model eval" },
  { value: "single_trial", label: "Single trial" }, { value: "ai_perf", label: "AI Perf" }];

/** Row colour and icon for each job status. */
const LOOK: Record<string, [string, ReactNode]> = {
  running: ["run", <BoltIcon size={18} />], preparing: ["run", <BoltIcon size={18} />], queued: ["wait", <ClockIcon size={18} />],
  done: ["ok", <CheckCircleIcon size={18} />], partial: ["warn", <WarningIcon size={18} />],
  failed: ["bad", <ErrorIcon size={18} />], alerted: ["bad", <ErrorIcon size={18} />], cancelled: ["off", <CancelIcon size={18} />],
};

export default function JobsPage() {
  const [filter, setFilter] = useState<string>("all");
  const [kind, setKind] = useState<string>("all");
  const [q, setQ] = useState("");
  const [picked, setPicked] = useState<number[]>([]);          // jobs ticked to compare
  const navigate = useNavigate();
  const { data, isLoading, error } = useQuery({
    queryKey: ["jobs", filter, kind],
    queryFn: () => jobsApi.list({ status: filter, kind: kind === "all" ? undefined : kind }), refetchInterval: 10_000,
  });
  // counts for the tiles come from the full list (the same cached query the dashboard and menu use)
  const { data: all } = useQuery({ queryKey: ["jobs", "all"], queryFn: () => jobsApi.list({ status: "all" }), refetchInterval: 10_000 });
  const count = (k: string) => (all ? all.filter((j) => !GROUPS[k] || GROUPS[k]!.includes(j.status)).length : null);

  const shown = useMemo(() => {
    if (!data || !q.trim()) return data;
    return data.filter((j) => matches(j, q));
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
            <input className="input input-sm" placeholder="Search #id, model, folder, server" value={q}
              onChange={(e) => setQ(e.target.value)} aria-label="Search jobs" />
          </label>
          {shown && <span className="jl-count"><b>{shown.length}</b> {shown.length === 1 ? "job" : "jobs"}</span>}
          <Segmented size="sm" value={kind} onChange={setKind} items={KINDS} />
          <Spacer />
          {picked.length > 0 && <Button variant="outline" disabled={picked.length < 2} startIcon={<CompareIcon size={16} />}
            onClick={() => navigate(`/compare?jobs=${picked.join(",")}`)}>{picked.length < 2 ? "Tick another to compare" : `Compare ${picked.length} jobs`}</Button>}
          <Button variant="outline" to="/submit?kind=perf" startIcon={<GaugeIcon size={16} />}>AI Perf</Button>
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
              const [bestV, bestL, bestSub] = bestInGoal(j);
              const running = j.status === "running" || j.status === "preparing";
              return (
                <li key={j.id} className={cx("jl-row", cls)} style={{ animationDelay: `${Math.min(i, 12) * 0.03}s` }}
                  role="link" tabIndex={0} onClick={open} onKeyDown={(e) => { if (e.key === "Enter") open(); }}>
                  <span className="jl-lead">
                    <span className="jl-ico">{icon}</span>
                    {j.kind !== "ai_perf" && j.best && (
                      <span title="Tick to compare" onClick={(e) => e.stopPropagation()} onKeyDown={(e) => e.stopPropagation()}>
                        <Checkbox checked={picked.includes(j.id)} disabled={!picked.includes(j.id) && picked.length >= 4} aria-label={`compare job ${j.id}`}
                          onChange={() => setPicked((p) => (p.includes(j.id) ? p.filter((x) => x !== j.id) : [...p, j.id]))} />
                      </span>)}
                  </span>
                  <div className="jl-main">
                    <div className="jl-top">
                      <span className="jl-name" title={j.model_name}>{j.model_name}</span>
                      <span className="jl-id">#{j.id}</span>
                      {j.kind === "ai_perf" && <Badge tone="accent" variant="outline" size="sm" label="AI Perf" />}
                      {j.kind === "single_trial" && <Badge variant="outline" size="sm" label="Single trial" />}
                      {isStale(j) && <Badge tone="warning" variant="outline" size="sm" label="no sign of life" />}
                      {j.failure_kind === "input" && <Badge tone="error" variant="outline" size="sm" label="input problem"
                        title="What was submitted is wrong (e.g. the model folder). Fix the job and submit it again" />}
                    </div>
                    <div className="jl-path" title={j.model_path}>{j.model_path}</div>
                    {j.profile_line && <div className="jl-profile">{j.profile_line}</div>}
                    <div className="jl-meta">
                      <span><GaugeIcon size={14} />{j.kind === "ai_perf"
                        ? <>Profiles <b>{(j.perf_profiles ?? []).join(", ")}</b>{j.source_job_id ? ` · config of job #${j.source_job_id}` : ""}</>
                        : <>Goal <b>{goalText(j.goal)}</b></>}</span>
                      <span><ServerIcon size={14} />{j.server_name ?? "—"}</span>
                      <span><ClockIcon size={14} />{dateTime(j.created_at)}</span>
                      {j.started_at && <span title={j.finished_at ? "ran for" : "running for"}><HistoryIcon size={14} />{j.finished_at ? "ran for" : "running for"} {duration(j.started_at, j.finished_at)}</span>}
                      {j.phase && <span className="jl-phase" title={j.stop_reason ? `${j.phase}: ${j.stop_reason}` : j.phase}>{j.phase}</span>}
                    </div>
                  </div>
                  <div className="jl-side">
                    {j.kind !== "ai_perf" && <div className={cx("jl-best", j.best && j.verdict !== "hold" && "has", j.verdict === "hold" && "is-hold")}
                      title={j.verdict === "hold" ? "The job ended on Hold: its best config did not pass the checks"
                        : j.best ? `Trial #${j.best.trial_number}${running ? ", best so far" : ""}${bestSub ? ` · ${bestSub}` : ""}` : undefined}>
                      <b>{j.verdict === "hold" ? "none passed" : bestV}</b>
                      <small>{bestL}</small>
                    </div>}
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

===== FILE: src/ModelEval/pages/Jobs/ModelProfileLine.tsx =====
// Submit page, under "Model folder": the model profile a job on this folder would use, with its main settings.
import { useEffect, useState } from "react";
import { useQuery } from "@tanstack/react-query";
import { Box } from "../../ui/compat";
import { Check as CheckIcon } from "../../ui/compat-icons";
import { jobsApi } from "../../api/endpoints/jobs";
import { tasksApi } from "../../api/endpoints/tasks";

const sleep = (ms: number) => new Promise((r) => setTimeout(r, ms));
const TRIES = 60;          // × 0.8 s: a little longer than the worker's own limit for reading the folder

interface Found { found: boolean; profile?: string | null; line: string; settings?: string[] }

async function lookUp(path: string, signal: AbortSignal): Promise<Found> {
  let task = await jobsApi.findModelProfile(path);
  for (let i = 0; i < TRIES && (task.status === "queued" || task.status === "running"); i++) {
    await sleep(800);
    signal.throwIfAborted();           // the folder was changed, or the page was left: stop asking
    task = await tasksApi.get(task.id);
  }
  if (task.status !== "done" || !task.result) throw new Error(task.error ?? "No answer from the worker");
  return task.result as unknown as Found;
}

export default function ModelProfileLine({ path }: { path: string }) {
  const [asked, setAsked] = useState(path);
  useEffect(() => {                    // ask once typing has stopped, not at every letter
    const t = setTimeout(() => setAsked(path), 600);
    return () => clearTimeout(t);
  }, [path]);
  const { data, isError } = useQuery({
    queryKey: ["model-profile", asked], queryFn: ({ signal }) => lookUp(asked, signal),
    staleTime: 60_000, retry: false, refetchOnWindowFocus: false,
  });
  if (asked === path && isError) return <>Couldn't check the profile now. The job picks it when it starts</>;
  if (asked !== path || !data) return <>Checking the model folder…</>;
  if (!data.found) return <Box component="span" sx={{ color: "warning.main" }}>{data.line}</Box>;
  if (!data.profile) return <>{data.line}</>;
  return (<>
    <Box component="span" sx={{ display: "flex", alignItems: "center", gap: 0.5 }}>
      <CheckIcon sx={{ fontSize: 16, color: "success.main" }} />
      <Box component="span">Profile: <Box component="span" sx={{ fontWeight: 600, color: "text.primary" }}>{data.line.replace(/^Profile: /, "")}</Box></Box>
    </Box>
    {!!data.settings?.length && <Box component="span" sx={{ display: "block", pl: 2.5 }}>{data.settings.join(" · ")}</Box>}
  </>);
}

===== FILE: src/ModelEval/pages/Jobs/SubmitJobPage.tsx =====
import { MONO } from "../../theme/theme";
import { useEffect, useRef, useState, type ReactNode } from "react";
import { useNavigate, useSearchParams } from "../../router";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { Alert, Button, Card, CardBody, CardHeader, Col, cx, Grid, Row, Select, Tabs, TextArea, TextField } from "../../ui";
import {
  ArticleIcon, CheckCircleIcon, CheckIcon, ClockIcon, CopyIcon, DocumentIcon, EditIcon, FlagIcon, GaugeIcon, InsightsIcon, PlayCircleIcon, RocketIcon, SearchIcon, UploadIcon,
  VerifiedIcon,
} from "../../ui/icons";
import BatchUpload from "./BatchUpload";
import ModelProfileLine from "./ModelProfileLine";
import PerfSubmitForm from "../Perf/PerfSubmitForm";
import { StepInfo, stepInfo } from "../../components/common/JobStepper";
import { jobsApi } from "../../api/endpoints/jobs";
import { serversApi } from "../../api/endpoints/servers";
import { settingsApi } from "../../api/endpoints/settings";
import { copyText, serverLabel } from "../../utils/format";
import { gpuTypes } from "../../components/common/GpuTiles";
import { useMe } from "../../hooks/useAuth";

interface Form {
  model_name: string; model_path: string; base_accuracy: string; docker_command: string; image: string;
  thinking: string; max_tokens: string; temperature: string; presence_penalty: string; top_k: string;
  metric: string; concurrency: string; ttft_p95_ms: string; tpot_p95_ms: string; workload: string;
  isl: string; osl: string;
  fp8: string; bf16: string; nvfp4: string; draft: string; hf_model_id: string; pin: string; exclude: string;
  history_mode: string; priority: string;
}

const EMPTY: Form = {
  model_name: "", model_path: "", base_accuracy: "", docker_command: "", image: "",
  thinking: "recipe", max_tokens: "", temperature: "", presence_penalty: "", top_k: "",
  metric: "tps_per_gpu", concurrency: "64", ttft_p95_ms: "", tpot_p95_ms: "", workload: "random-8k-1k",
  isl: "", osl: "",
  fp8: "", bf16: "", nvfp4: "", draft: "", hf_model_id: "", pin: "", exclude: "", history_mode: "", priority: "0",
};

type Errors = Partial<Record<keyof Form, string>>;
const isModelFolder = (p: string) => isAbs(p.trim()) && p.trim().length > 1;
const isAbs = (p: string) => p.startsWith("/") && !p.split("/").includes("..");

function validate(f: Form, single = false): Errors {
  const e: Errors = {};
  if (single && !f.docker_command.trim()) e.docker_command = "A single trial runs exactly this command: enter it";
  if (!f.model_name.trim()) e.model_name = "Enter a job name";
  if (!f.model_path.trim()) e.model_path = "Enter the model folder on the GPU server";
  else if (!isAbs(f.model_path.trim())) e.model_path = "Use an absolute path, e.g. /data/models/my-model";
  const acc = Number(f.base_accuracy);
  if (!f.base_accuracy.trim()) e.base_accuracy = "Enter the GSM8K base accuracy";
  else if (Number.isNaN(acc) || acc <= 0 || acc > 100) e.base_accuracy = "A number between 0 and 100";
  for (const k of ["fp8", "bf16", "nvfp4", "draft"] as const) {
    if (f[k].trim() && !isAbs(f[k].trim())) e[k] = "Use an absolute path";
  }
  for (const k of ["ttft_p95_ms", "tpot_p95_ms"] as const) {
    if (f[k].trim() && !(Number(f[k]) > 0)) e[k] = "Enter a number above 0";
  }
  if (f.workload === "custom") {
    for (const [k, max] of [["isl", 262144], ["osl", 65536]] as const) {
      const n = Number(f[k]);
      if (!f[k].trim() || !Number.isInteger(n) || n < 1 || n > max) e[k] = `A whole number from 1 to ${max.toLocaleString()}`;
    }
  }
  // same limits as the server checks
  const maxTok = Number(f.max_tokens);
  if (f.max_tokens.trim() && (!Number.isInteger(maxTok) || maxTok < 16 || maxTok > 262144)) e.max_tokens = "A whole number from 16 to 262,144";
  const temp = Number(f.temperature);
  if (f.temperature.trim() && !(temp >= 0 && temp <= 2)) e.temperature = "Between 0 and 2";
  const pres = Number(f.presence_penalty);
  if (f.presence_penalty.trim() && (Number.isNaN(pres) || pres < -2 || pres > 2)) e.presence_penalty = "Between -2 and 2";
  const topK = Number(f.top_k);
  if (f.top_k.trim() && (!Number.isInteger(topK) || topK === 0 || topK < -1 || topK > 1000)) e.top_k = "-1 (off) or 1 to 1000";
  return e;
}

const opt = (v: string) => (v.trim() ? v.trim() : null);
const optNum = (v: string) => (v.trim() ? Number(v) : null);

/** The job as one entry of a jobs YAML file (Upload YAML tab), leaving out what is empty or default. */
export function specYaml(f: Form, single = false): string {
  const val = (v: string | number) => {
    if (typeof v === "number") return String(v);
    const plain = /^[A-Za-z0-9_./-]+$/.test(v) && !/^(on|off|yes|no|true|false|null|~|-?\d[\d.]*)$/i.test(v);
    return plain ? v : JSON.stringify(v);
  };
  const lines: string[] = [];
  const add = (indent: number, k: string, v: string | number | null | undefined) => {
    if (v === null || v === undefined || v === "") return;
    lines.push(`${"  ".repeat(indent)}${k}: ${val(v)}`);
  };
  const group = (name: string, entries: [string, string | number | null][]) => {
    const kept = entries.filter(([, v]) => v !== null && v !== "");
    if (!kept.length) return;
    lines.push(`    ${name}:`);
    kept.forEach(([k, v]) => add(3, k, v));
  };
  lines.push("jobs:");
  lines.push(`  - model_name: ${val(f.model_name.trim() || "<model name>")}`);
  add(2, "model_path", f.model_path.trim() || "<model folder>");
  add(2, "base_accuracy", f.base_accuracy.trim() ? Number(f.base_accuracy) : "<GSM8K %>");
  add(2, "image", opt(f.image));
  add(2, "docker_command", opt(f.docker_command));
  add(2, "hf_model_id", opt(f.hf_model_id));
  add(2, "workload", f.workload === "custom" ? `custom-${f.isl || "<in>"}-${f.osl || "<out>"}` : f.workload);
  group("goal", [["metric", f.metric], ["concurrency", Number(f.concurrency || 64)],
                 ["ttft_p95_ms", optNum(f.ttft_p95_ms)], ["tpot_p95_ms", optNum(f.tpot_p95_ms)]]);
  group("eval", [["thinking", f.thinking === "recipe" ? null : f.thinking], ["max_tokens", optNum(f.max_tokens)],
                 ["temperature", optNum(f.temperature)], ["presence_penalty", optNum(f.presence_penalty)], ["top_k", optNum(f.top_k)]]);
  group("extra_paths", single ? [["draft", opt(f.draft)]]
    : [["fp8", opt(f.fp8)], ["bf16", opt(f.bf16)], ["nvfp4", opt(f.nvfp4)], ["draft", opt(f.draft)]]);
  if (!single) group("pins", [["pin", opt(f.pin)], ["exclude", opt(f.exclude)]]);
  if (single) lines.push("    single_trial: true");
  else add(2, "history_mode", opt(f.history_mode));
  add(2, "priority", Number(f.priority || 0) || null);
  return lines.join("\n");
}

type NextStep = { n: number; icon: ReactNode; title: string; desc: string; info: string; final?: boolean };

/** "What happens next" on Submit job: the job's steps in three stages, each with its info tooltip. */
function nextStages(server: string, stabilityMin: number, searchHours: number): { label: string; steps: NextStep[] }[] {
  return [
    { label: "Prepare", steps: [
      { n: 1, icon: <SearchIcon size={16} />, title: "Checks", info: stepInfo(0),
        desc: `Path, files and image on ${server}; the recipe agent searches GitHub and LMSYS` },
      { n: 2, icon: <ClockIcon size={16} />, title: "Waiting", desc: "Waits until the server is free",
        info: "One job runs on a GPU server at a time. This job starts as soon as the server is free; until then it shows as queued." },
    ] },
    { label: "Search", steps: [
      { n: 3, icon: <FlagIcon size={16} />, title: "Baseline", desc: "The safest config sets the reference", info: stepInfo(1) },
      { n: 4, icon: <CheckCircleIcon size={16} />, title: "Phase A · accuracy", desc: "GSM8K accuracy loop", info: stepInfo(2) },
      { n: 5, icon: <GaugeIcon size={16} />, title: "Phase B · performance", desc: searchHours > 0
        ? `Known recipes, GPU layouts, then a guided search (about ${searchHours} h)` : "Speed search, stops on plateau", info: stepInfo(3) },
    ] },
    { label: "Confirm and deliver", steps: [
      { n: 6, icon: <VerifiedIcon size={16} />, title: "Re-test and stability",
        desc: `Top 2 re-tested · full GSM8K · ${stabilityMin}-min stability test`,
        info: `${stepInfo(4)} ${stepInfo(5, stabilityMin)}` },
      { n: 7, icon: <ArticleIcon size={16} />, title: "Report", final: true,
        desc: "Validation report and the proposed deployment command", info: stepInfo(6) },
    ] },
  ];
}

const WAIT: Omit<NextStep, "n"> = { icon: <ClockIcon size={16} />, title: "Waiting", desc: "Waits until the server is free",
  info: "One job runs on a GPU server at a time. This job starts as soon as the server is free; until then it shows as queued." };

/** The same for a single trial: your command, run once. */
const singleStages = (server: string): { label: string; steps: NextStep[] }[] => [
  { label: "Prepare", steps: [
    { n: 1, icon: <SearchIcon size={16} />, title: "Checks", desc: `Path, files, image on ${server}, and your command's flags`,
      info: "The model folder, its files and the image are checked, and the flags in your Docker command are read, before anything starts." },
    { n: 2, ...WAIT },
  ] },
  { label: "Measure", steps: [
    { n: 3, icon: <PlayCircleIcon size={16} />, title: "One trial", desc: "Your Docker command, started once",
      info: "The server is started with your settings. If it fails to start, the job ends: nothing is changed or tried again." },
    { n: 4, icon: <GaugeIcon size={16} />, title: "GSM8K, then speed", desc: "Full GSM8K, then the speed test at every user count",
      info: "All 1,319 GSM8K questions are asked first; then the speed is measured at every user count from Settings." },
  ] },
  { label: "Deliver", steps: [
    { n: 5, icon: <ArticleIcon size={16} />, title: "Report", final: true, desc: "Validation report (no search, no stability test)",
      info: "Without the stability test the verdict is at most a Conditional release." },
  ] },
];

/** The same for AI Perf, on our GPU server or on an endpoint that is already running. */
const perfStages = (server: string, endpoint: boolean): { label: string; steps: NextStep[] }[] => [
  { label: "Prepare", steps: endpoint ? [
    { n: 1, icon: <SearchIcon size={16} />, title: "Checks", desc: "The endpoint answers, the key, its model and API",
      info: "Nothing is started or stopped, and no GPU server of ours is used." },
  ] : [
    { n: 1, icon: <SearchIcon size={16} />, title: "Checks", desc: `Model folder, image and context length on ${server}`,
      info: "The context length must fit the longest profile you chose." },
    { n: 2, ...WAIT },
    { n: 3, icon: <PlayCircleIcon size={16} />, title: "Start", desc: "Starts the server once", info: "One configuration is measured, so the server is started one time." },
  ] },
  { label: "Measure", steps: [
    { n: endpoint ? 2 : 4, icon: <GaugeIcon size={16} />, title: "Workload profiles",
      desc: endpoint ? "Waves of users from the services machine, with warm-up and cooldown" : "Each profile's waves of users, with warm-up and cooldown",
      info: "Each profile sends its own prompt and answer lengths, in waves with more and more users." },
  ] },
  { label: "Deliver", steps: [
    { n: endpoint ? 3 : 5, icon: <InsightsIcon size={16} />, title: "Results", final: true,
      desc: endpoint ? "Per profile: throughput, TTFT, TPOT and live readings" : "Per profile: throughput, prefill, TTFT, TPOT, prefix cache",
      info: "The results appear on the job page, profile by profile, while the job runs." },
  ] },
];

const WORKFLOWS = [
  { value: "eval", title: "Model eval", sub: "Best-parameter search, accuracy-checked", icon: <RocketIcon size={18} /> },
  { value: "single", title: "Single trial", sub: "Your Docker command, run once", icon: <PlayCircleIcon size={18} /> },
  { value: "perf", title: "AI Perf", sub: "One config on long-context load profiles", icon: <GaugeIcon size={18} /> },
];

export default function SubmitJobPage() {
  const { data: me } = useMe();
  const [params, setParams] = useSearchParams();
  // ?model_path=…&model_name=… (e.g. "Use in a job" on a copied model) fills the model fields
  const [f, setF] = useState<Form>(() => ({ ...EMPTY, model_name: params.get("model_name") ?? "",
    model_path: params.get("model_path") ?? "" }));
  const [perfWhere, setPerfWhere] = useState<"ours" | "endpoint">("ours");   // AI Perf: our GPU server or an endpoint
  const [copied, setCopied] = useState(false);
  const [errors, setErrors] = useState<Errors>({});
  const navigate = useNavigate();
  const mode = params.get("mode") === "yaml" ? "yaml" : "form";
  // model eval (best params), single trial (exactly your command, once) or AI Perf
  const workflow = params.get("kind") === "perf" ? "perf" : params.get("kind") === "single" ? "single" : "eval";
  const single = workflow === "single";
  const qc = useQueryClient();
  const { data: servers } = useQuery({ queryKey: ["servers"], queryFn: () => serversApi.list() });
  const { data: perf } = useQuery({ queryKey: ["settings", "performance"], queryFn: () => settingsApi.section("performance") });
  const stabilityMin = Number(perf?.stability_minutes ?? 30);
  const searchHours = Number(perf?.search_hours ?? 4);
  // Goal fields start from Settings → Performance defaults, once they load, unless the user already changed them
  const touched = useRef(new Set<keyof Form>());
  useEffect(() => {
    if (!perf) return;
    const d: Partial<Form> = {};
    if (["tps_per_gpu", "ttft", "tpot"].includes(String(perf.default_goal))) d.metric = String(perf.default_goal);
    const c = Number(perf.default_concurrency);
    if (Number.isInteger(c) && c >= 1 && c <= 4096) d.concurrency = String(c);
    if (["random-8k-1k", "chat-1k-1k", "reasoning-1k-8k"].includes(String(perf.default_workload))) d.workload = String(perf.default_workload);
    setF((s) => ({ ...s, ...Object.fromEntries(Object.entries(d).filter(([k]) => !touched.current.has(k as keyof Form))) }));
  }, [perf]);
  // the user counts every job measures (Settings → Performance → User counts measured), plus the chosen target
  // (the worker measures a target that is not in the list as well)
  const measured = (Array.isArray(perf?.concurrencies) ? (perf!.concurrencies as unknown[]) : [1, 16, 64, 256])
    .map(Number).filter((c) => Number.isInteger(c) && c >= 1).map(String);
  const concurrencies = Array.from(new Set([...measured, f.concurrency])).sort((a, b) => Number(a) - Number(b));
  const target = servers?.find((s) => s.enabled && s.role === "test");
  const gpus = target?.last_check?.gpus?.length ? gpuTypes(target.last_check.gpus, target.last_check.gpu_memory_gb) : "";
  const images = (target?.last_check?.images ?? []).filter((i) => i.sglang).map((i) => i.tag);

  const set = (k: keyof Form) => (e: { target: { value: string } }) => {
    touched.current.add(k);
    setF((s) => ({ ...s, [k]: e.target.value }));
    if (errors[k]) setErrors((x) => ({ ...x, [k]: undefined }));
  };
  type Extra = { hint?: ReactNode; placeholder?: string; inputMode?: "decimal" | "numeric"; multiline?: boolean };
  const field = (k: keyof Form, label: string, { hint, multiline, ...extra }: Extra = {}) => multiline
    ? <TextArea label={label} value={f[k]} onChange={set(k)} error={!!errors[k]} helperText={errors[k] ?? hint} rows={3}
        inputStyle={{ fontFamily: MONO, fontSize: 13 }} {...extra} />
    : <TextField label={label} value={f[k]} onChange={set(k)} error={!!errors[k]} helperText={errors[k] ?? hint} {...extra} />;
  const select = (k: keyof Form, label: string, options: { value: string; label: string }[], hint?: string) => (
    <Select label={label} value={f[k]} onChange={set(k)} helperText={hint} options={options} />
  );

  const submit = useMutation({
    mutationFn: () => jobsApi.create({
      model_name: f.model_name.trim(), model_path: f.model_path.trim(), base_accuracy: Number(f.base_accuracy),
      docker_command: opt(f.docker_command), image: opt(f.image),
      eval_settings: {
        thinking: f.thinking, max_tokens: optNum(f.max_tokens), temperature: optNum(f.temperature),
        presence_penalty: optNum(f.presence_penalty), top_k: optNum(f.top_k),
      },
      goal: { metric: f.metric, concurrency: Number(f.concurrency || 64), ttft_p95_ms: optNum(f.ttft_p95_ms),
        tpot_p95_ms: optNum(f.tpot_p95_ms) },
      workload: f.workload === "custom" ? `custom-${Number(f.isl)}-${Number(f.osl)}` : f.workload,
      hf_model_id: opt(f.hf_model_id),
      extra_paths: single ? { draft: opt(f.draft) } : { fp8: opt(f.fp8), bf16: opt(f.bf16), nvfp4: opt(f.nvfp4), draft: opt(f.draft) },
      history_mode: single ? null : f.history_mode || null, priority: Number(f.priority || 0),
      pins: single ? { pin: null, exclude: null } : { pin: opt(f.pin), exclude: opt(f.exclude) },
      ...(single ? { single_trial: true } : {}),
    }),
    onSuccess: (job) => { qc.invalidateQueries({ queryKey: ["jobs"] }); navigate(`/jobs/${job.id}`); },
  });

  const onSubmit = () => {
    const e = validate(f, single);
    setErrors(e);
    if (Object.keys(e).length === 0) submit.mutate();
  };

  if (me && me.role !== "admin" && me.role !== "submitter")
    return <Alert tone="info">Your account is view-only, so it cannot submit jobs. Ask an admin for submit access.</Alert>;

  const yaml = specYaml(f, single);
  const where = target ? serverLabel(target) : "the GPU server";
  const endpoint = workflow === "perf" && perfWhere === "endpoint";
  const stages = single ? singleStages(where) : workflow === "perf" ? perfStages(where, endpoint) : nextStages(where, stabilityMin, searchHours);
  const steps = stages.reduce((n, s) => n + s.steps.length, 0);
  const section = (n: number, t: string, note?: string) => (
    <div className="row" style={{ gap: 10, margin: "28px 0 14px", alignItems: "baseline" }}>
      <span className="overline" style={{ color: "var(--signal-active)" }}>{String(n).padStart(2, "0")}</span>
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
            <div className="wf" role="radiogroup" aria-label="Workflow">
              {WORKFLOWS.map((w) => (
                <button key={w.value} type="button" role="radio" aria-checked={workflow === w.value} className={cx("wf-opt", workflow === w.value && "is-on")}
                  onClick={() => setParams(w.value === "eval" ? {} : { kind: w.value }, { replace: true })}>
                  <span className="wf-ico">{w.icon}</span>
                  <span><b>{w.title}</b><small>{w.sub}</small></span>
                </button>
              ))}
            </div>
            {workflow === "perf" ? <PerfSubmitForm onWhere={setPerfWhere} /> : (<>
            {single && <Alert tone="info">
              Runs your Docker command once: full GSM8K and the speed test, then the report. No search, no fixes if it
              fails to start and no stability test, so the verdict is at most a Conditional release.
            </Alert>}
            {!single && <Tabs value={mode} onChange={(v) => setParams(v === "yaml" ? { mode: "yaml" } : {}, { replace: true })}
              items={[
                { value: "form", label: "Single job", icon: <EditIcon size={16} /> },
                { value: "yaml", label: "Upload YAML", icon: <UploadIcon size={16} /> },
              ]} />}
            {mode === "yaml" && !single ? <BatchUpload /> : (<>
            {section(1, "Model")}
            <Grid gap={G}>
              <Col xs={12} sm={6}>{field("model_name", "Job name *")}</Col>
              <Col xs={12} sm={6}>{field("base_accuracy", "Base accuracy (GSM8K %) *", { inputMode: "decimal" })}</Col>
              <Col xs={12}>{field("model_path", `Model path on ${target ? serverLabel(target) : "the GPU server"} *`, { hint: isModelFolder(f.model_path) ? <ModelProfileLine path={f.model_path.trim()} /> : "Folder with config.json, tokenizer and safetensors weights", placeholder: "/data/models/my-model" })}</Col>
            </Grid>

            {section(2, "Launch command", single ? undefined : "optional")}
            <Grid gap={G}>
              <Col xs={12}>{field("docker_command", single ? "Docker command *" : "Docker command", { multiline: true, placeholder: single ? "docker run … python3 -m sglang.launch_server --model-path … --tp 8 …" : "docker run … sglang serve …   (empty = the setup that last worked for this model, else the SGLang cookbook)", hint: `Your values are kept. The system sets GPUs, port, container name, restart and metrics, and adds ${single
                ? "only what the model needs to run correctly (such as its reasoning parser)" : "settings from the model's profile that your command leaves out"}.` })}</Col>
              <Col xs={12}>
                {select("image", "SGLang image", [
                  { value: "", label: f.docker_command.trim() ? "From your Docker command" : `Default: ${target?.default_image ?? "server default"}` },
                  ...images.filter((i) => i !== target?.default_image).map((i) => ({ value: i, label: i })),
                ])}
              </Col>
            </Grid>

            {section(3, "Evaluation settings", "optional · empty = the model profile's values, else the defaults")}
            <Grid gap={G}>
              <Col xs={12} sm={4}>
                {select("thinking", "Thinking", [{ value: "recipe", label: "From the profile" }, { value: "on", label: "On" }, { value: "off", label: "Off" }])}
              </Col>
              <Col xs={12} sm={4}>{field("max_tokens", "Max tokens", { placeholder: "from profile" })}</Col>
              <Col xs={12} sm={4}>{field("temperature", "Temperature", { placeholder: "from profile" })}</Col>
              <Col xs={12} sm={4}>{field("presence_penalty", "Presence penalty", { placeholder: "from profile", hint: "-2 to 2; discourages repeating. High values can lower GSM8K (it penalises numbers too)", inputMode: "decimal" })}</Col>
              <Col xs={12} sm={4}>{field("top_k", "Top-k", { placeholder: "from profile", hint: "-1 = off", inputMode: "numeric" })}</Col>
            </Grid>

            {section(4, "Goal")}
            <Grid gap={G}>
              <Col xs={12} sm={4}>
                {select("metric", single ? "Main result" : "Optimize for", [
                  { value: "tps_per_gpu", label: "Highest throughput (tok/s per GPU)" }, { value: "ttft", label: "Lowest TTFT p95" }, { value: "tpot", label: "Lowest TPOT p95" },
                ], f.metric === "tps_per_gpu" ? "Highest throughput per GPU" : "Lowest latency at the target concurrency")}
              </Col>
              <Col xs={12} sm={4}>
                {select("concurrency", "Target concurrency", concurrencies.map((c) => ({ value: c, label: `${c} users` })),
                  `Users at the same time; all ${measured.length} counts are measured`)}
              </Col>
              <Col xs={12} sm={4}>
                {select("workload", "Workload", [
                  { value: "random-8k-1k", label: "8k in / 1k out (cookbook)" }, { value: "chat-1k-1k", label: "Chat 1k / 1k" },
                  { value: "reasoning-1k-8k", label: "Reasoning 1k / 8k" }, { value: "custom", label: "Custom (your traffic)" },
                ], "Input → output tokens per request")}
              </Col>
              {f.workload === "custom" && (<>
                <Col xs={12} sm={6}>{field("isl", "Input length (ISL, tokens) *", { placeholder: "2000", hint: "Typical prompt of your traffic", inputMode: "numeric" })}</Col>
                <Col xs={12} sm={6}>{field("osl", "Output length (OSL, tokens) *", { placeholder: "300", hint: "Typical answer", inputMode: "numeric" })}</Col>
              </>)}
              <Col xs={12} sm={6}>{field("ttft_p95_ms", "Limit: TTFT p95 (ms, optional)", { placeholder: "none", hint: single ? "The report says how many users fit within your limits" : "Setups within your limits win; the report says how many users fit", inputMode: "numeric" })}</Col>
              <Col xs={12} sm={6}>{field("tpot_p95_ms", "Limit: TPOT p95 (ms, optional)")}</Col>
            </Grid>

            {section(5, "Extra files", "optional")}
            <Grid gap={G}>
              {!single && <>{/* other checkpoints are only alternatives for the search */}
              <Col xs={12} sm={4}>{field("fp8", "FP8 checkpoint path")}</Col>
              <Col xs={12} sm={4}>{field("bf16", "BF16 checkpoint path")}</Col>
              <Col xs={12} sm={4}>{field("nvfp4", "NVFP4 checkpoint path")}</Col>
              </>}
              <Col xs={12} sm={6}>{field("draft", "Draft model path (speculative decoding)", { placeholder: "/data/models/my-model-eagle3", hint: single ? "Mounted into the container; used only if your command names it" : "Mounted into the container and tried as the speculative draft" })}</Col>
              <Col xs={12} sm={6}>{field("hf_model_id", "Hugging Face model ID", { hint: "To download missing tokenizer files" })}</Col>
            </Grid>

            {section(6, single ? "Queue" : "Advanced", single ? "optional" : undefined)}
            <Grid gap={G}>
              {!single && <>
              <Col xs={12} sm={6}>{field("pin", "Always use (pin)", { placeholder: "e.g. --tp 8" })}</Col>
              <Col xs={12} sm={6}>{field("exclude", "Never use (exclude)", { placeholder: "e.g. --kv-cache-dtype fp8_e4m3" })}</Col>
              <Col xs={12} sm={6}>
                {/* an empty choice runs as "verify", so the two are one option */}
                {select("history_mode", "Tested before?", [
                  { value: "", label: "Automatic (re-check an earlier best)" },
                  { value: "reuse", label: "Search again, reuse history" }, { value: "fresh", label: "Fresh search" },
                ], f.history_mode === "reuse" ? "Searches again; settings that failed before are skipped"
                  : f.history_mode === "fresh" ? "Searches from the cookbook; nothing from earlier jobs is used"
                  : "Same model and setup as an earlier job: re-checks its best; otherwise a full search")}
              </Col>
              </>}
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
              <Button variant="solid" onClick={onSubmit} disabled={submit.isPending}>{submit.isPending ? "Submitting…" : single ? "Submit single trial" : "Submit job"}</Button>
            </Row>
            </>)}
            </>)}
          </CardBody>
        </Card>
      </Col>
      <Col xs={12} lg={4}>
        <div style={{ position: "sticky", top: 84 }}>
        <Card>
          <CardBody>
            <CardHeader icon={<RocketIcon size={18} />} title="What happens next"
              sub={endpoint ? "Runs on the deployed endpoint, from the services machine" : target ? `Runs on ${where}` : `${steps} steps, fully automatic`} />
            {gpus && !endpoint && <p className="text-xs muted" style={{ marginTop: -6, marginBottom: 18 }}>{gpus} · GPUs {target?.allowed_gpus ?? "all"}</p>}
            <div className="nx">
              {stages.map((stage) => (
                <div className="nx-stage" key={stage.label}>
                  <div className="nx-stage-label">{stage.label}</div>
                  <ol className="nx-list">
                    {stage.steps.map((s) => (
                      <li key={s.n} className={s.final ? "nx-step is-final" : "nx-step"}>
                        <span className="nx-ico" aria-hidden>{s.icon}</span>
                        <div className="nx-body">
                          <div className="nx-title">
                            <span className="nx-num">{String(s.n).padStart(2, "0")}</span>
                            {s.title}
                            <StepInfo label={s.title} text={s.info} />
                          </div>
                          <div className="nx-desc">{s.desc}</div>
                        </div>
                      </li>
                    ))}
                  </ol>
                </div>
              ))}
            </div>
            <div className="nx-foot">
              <InsightsIcon size={15} />
              <span>Follow each step live on the job page.</span>
            </div>
            {!target && servers && !endpoint && <Alert tone="warning" className="mt-16">No GPU server with role “test”. Add one in Settings.</Alert>}
          </CardBody>
        </Card>
        {(single || (mode === "form" && workflow === "eval")) && (
          <Card className="mt-16">
            <CardBody>
              <CardHeader icon={<DocumentIcon size={18} />} title="Job spec" sub="Live YAML of this form"
                right={<Button size="sm" variant="outline" startIcon={copied ? <CheckIcon size={14} /> : <CopyIcon size={14} />}
                  onClick={() => void copyText(yaml).then((ok) => { if (ok) { setCopied(true); setTimeout(() => setCopied(false), 1500); } })}>
                  {copied ? "Copied" : "Copy YAML"}</Button>} />
              <pre className="codebox" style={{ margin: 0, maxHeight: 320 }}>{yaml}</pre>
              <p className="text-xs muted mt-8">
                The same format as Upload YAML: paste several of these under one <code className="mono">jobs:</code> list to submit a batch.
              </p>
            </CardBody>
          </Card>
        )}
        </div>
      </Col>
    </Grid>
  );
}

===== FILE: src/ModelEval/pages/Login/LoginPage.tsx =====
import { useState, type FormEvent } from "react";
import { Navigate, useNavigate, useSearchParams } from "../../router";
import { Alert, Button, TextField } from "../../ui";
import Logo, { APP_NAME } from "../../components/layout/Logo";
import { useLogin, useMe } from "../../hooks/useAuth";

export default function LoginPage() {
  const { data: me } = useMe();
  const login = useLogin();
  const navigate = useNavigate();
  // back to the page the user was on when the session ended; only a path inside this app
  const [params] = useSearchParams();
  const asked = params.get("next") ?? "";
  const next = asked.startsWith("/") && !asked.startsWith("//") && !asked.startsWith("/login") ? asked : "/";
  const [username, setUsername] = useState("");
  const [password, setPassword] = useState("");
  const [touched, setTouched] = useState(false);

  if (me) return <Navigate to={next} replace />;

  const missing = touched && (!username.trim() || !password);
  const submit = (e: FormEvent) => {
    e.preventDefault();
    setTouched(true);
    if (!username.trim() || !password) return;
    login.mutate({ username: username.trim(), password }, { onSuccess: () => navigate(next, { replace: true }) });
  };

  return (
    <div className="login">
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
    </div>
  );
}

===== FILE: src/ModelEval/pages/Metrics/MetricsPage.tsx =====
import { useQuery } from "@tanstack/react-query";
import { Alert, Badge, Card, CardBody, Col, Grid, Link, Loading, Table, Tooltip as UiTooltip } from "../../ui";
import { Bar, BarChart, CartesianGrid, Cell, LabelList, ReferenceLine, ResponsiveContainer, Tooltip, XAxis, YAxis } from "recharts";
import { metricsApi } from "../../api/endpoints/metrics";
import type { MetricsTrends } from "../../api/jobs";
import { VerdictChip } from "../../components/common/Chips";
import { dateOnly, num, timeZoneLabel } from "../../utils/format";
import {
  C, ChartLegend, ChartTitle, NoData, StatRow, StatTile, TipBox, niceScale, tickFormat, useAxis, useFirstAnimation,
} from "../../components/common/chartKit";

/** Weekly bars (agreed style): blue = target met, grey = missed, orange = this week; dashed labelled target line,
 *  the value on every bar, a tooltip that says how far from the target. */
function WeeklyBars({ title, data, dataKey, target, unit, note }: {
  title: string; data: MetricsTrends["weekly"]; dataKey: "gpu_util_pct" | "job_completion_pct" | "mfu_pct"; target?: number;
  unit: string; note: string;
}) {
  const ax = useAxis();
  const animate = useFirstAnimation();
  const rows = data.map((d) => ({ label: d.label, v: d[dataKey] }));
  const lastRow = [...rows].reverse().find((d) => d.v !== null);
  const last = lastRow?.v ?? null;
  // one precision for the whole chart: 31.0% next to 34.9%, never 31% next to 34.9%
  const dec = rows.some((r) => r.v !== null && !Number.isInteger(r.v)) ? 1 : 0;
  const f = (v: number) => `${v.toFixed(dec)}${unit}`;
  const ok = target === undefined || last === null ? null : last >= target;
  const lastIdx = rows.length - 1;
  const color = (v: number | null, i: number) =>
    i === lastIdx ? C.orange : target === undefined || (v !== null && v >= target) ? C.blue : ax.c.missed;
  return (
    <Card className="h100"><CardBody>
      <ChartTitle title={title} sub={note} right={last !== null && (
        <Badge tone={ok === null ? "neutral" : ok ? "success" : "warning"}
              label={`${lastRow?.label === rows[rows.length - 1]?.label ? "" : `${lastRow?.label}: `}${f(last)}${target !== undefined ? (ok ? " · on target" : " · below target") : ""}`} />)} />
      {last === null ? <NoData text="No data yet. It appears once jobs have run on the GPU server." height={220} /> : (
        <>
          <ChartLegend items={[
            ...(target !== undefined ? [{ label: "target met", color: C.blue }, { label: "below target", color: ax.c.missed }] : [{ label: "week", color: C.blue }]),
            { label: "this week", color: C.orange },
            ...(target !== undefined ? [{ label: `target ${target}${unit}`, color: ax.c.muted, shape: "dash" as const }] : []),
          ]} />
          <ResponsiveContainer width="100%" height={220}>
            <BarChart data={rows} margin={{ top: 18, right: target !== undefined ? 64 : 8, bottom: 0, left: 0 }}>
              <CartesianGrid {...ax.grid} />
              <XAxis dataKey="label" tick={ax.tick} axisLine={false} tickLine={false} />
              <YAxis domain={unit === "%" ? [0, 100] : [0, "auto"]} tick={ax.tick} axisLine={false} tickLine={false} width={44}
                     tickFormatter={(v: number) => `${v}${unit}`} ticks={unit === "%" ? [0, 25, 50, 75, 100] : undefined} />
              <Tooltip cursor={{ fill: ax.c.grid, opacity: 0.4 }} content={({ active, payload }) => {
                const p = active && payload?.length ? (payload[0].payload as { label: string; v: number | null }) : null;
                if (!p) return null;
                if (p.v === null) return <TipBox title={`Week ${p.label}`} lines={["no data this week"]} />;
                const lines = [f(p.v)];
                const im = dataKey === "job_completion_pct" ? data.find((d) => d.label === p.label)?.input_mistakes ?? 0 : 0;
                if (im) lines.push(`${im} input mistake${im === 1 ? "" : "s"} not counted`);
                if (target !== undefined) lines.push(p.v >= target ? `on target (${target}${unit})` : `${(target - p.v).toFixed(1)} points below the ${target}${unit} target`);
                return <TipBox title={`Week ${p.label}`} lines={lines} />;
              }} />
              {target !== undefined && <ReferenceLine y={target} stroke={ax.c.muted} strokeDasharray="5 4"
                label={{ value: `target ${target}${unit}`, position: "right", fontSize: 11, fill: ax.c.ink }} />}
              <Bar dataKey="v" maxBarSize={24} radius={[4, 4, 0, 0]} isAnimationActive={animate} animationDuration={700}>
                {rows.map((r, i) => <Cell key={r.label} fill={color(r.v, i)} />)}
                <LabelList dataKey="v" position="top" fontSize={11} fill={ax.c.ink}
                           formatter={(v: number | null) => (v === null ? "" : f(v))} />
              </Bar>
            </BarChart>
          </ResponsiveContainer>
        </>
      )}
    </CardBody></Card>
  );
}

/** Tokens per day (one bar per day): how much text the test server processed. */
function DailyTokens({ days }: { days: { day: string; tokens: number | null }[] }) {
  const ax = useAxis();
  const yTok = niceScale(Math.max(0, ...days.map((d) => d.tokens ?? 0)));
  const tokFmt = tickFormat(yTok.ticks);
  const animate = useFirstAnimation();
  return (
    <Card className="h100"><CardBody>
      <ChartTitle title="Daily tokens (millions)" sub="Tokens processed per day on the GPU servers (prompts read + answers written). Empty days = no jobs ran." />
      {!days.some((d) => d.tokens) ? <NoData text="No data yet. It appears once jobs have run on the GPU server." height={220} /> : (
        <ResponsiveContainer width="100%" height={220}>
          <BarChart data={days} margin={{ top: 18, right: 8, bottom: 0, left: 0 }}>
            <CartesianGrid {...ax.grid} />
            <XAxis dataKey="day" tick={ax.tick} axisLine={false} tickLine={false} interval="equidistantPreserveStart" minTickGap={6} height={24} />
            <YAxis tick={ax.tick} axisLine={false} tickLine={false} width={52} domain={[0, yTok.top]} ticks={yTok.ticks} interval={0}
                   tickFormatter={(v: number) => `${tokFmt(v)}M`} />
            <Tooltip cursor={{ fill: ax.c.grid, opacity: 0.4 }} content={({ active, payload }) => {
              const p = active && payload?.length ? (payload[0].payload as { day: string; tokens: number | null }) : null;
              return p ? <TipBox title={p.day} lines={[p.tokens === null ? "no jobs ran" : `${num(p.tokens, 1)} M tokens`]} /> : null;
            }} />
            <Bar dataKey="tokens" fill={C.blue} maxBarSize={24} radius={[4, 4, 0, 0]} isAnimationActive={animate} animationDuration={700}>
              {/* five-digit values would run into each other: the tooltip has them */}
              {days.length <= 14 && yTok.top < 10_000 && <LabelList dataKey="tokens" position="top" fontSize={10.5} fill={ax.c.ink}
                         formatter={(v: number | null) => (v ? (v >= 100 ? Math.round(v).toLocaleString("en-US") : v.toFixed(1)) : "")} />}
            </Bar>
          </BarChart>
        </ResponsiveContainer>
      )}
    </CardBody></Card>
  );
}

function Heatmap({ rows }: { rows: MetricsTrends["heatmap"] }) {
  if (!rows.length) return <p className="muted">No GPU data this week yet.</p>;
  const several = new Set(rows.map((r) => r.server)).size > 1;      // the server's name once, above its GPUs
  return (
    <div style={{ overflowX: "auto" }}>
      <div style={{ display: "grid", gridTemplateColumns: "max-content repeat(24, minmax(14px, 1fr))", columnGap: 3, rowGap: 3, minWidth: 420 }}>
        {rows.map((r, i) => (
          <div key={r.label ?? r.gpu} className="contents">
            {several && r.server !== rows[i - 1]?.server && (
              <span className="text-xs fw-600" style={{ gridColumn: "1 / -1", marginTop: i ? 8 : 0, overflowWrap: "anywhere" }}>{r.server}</span>)}
            <span className="text-xs muted nowrap" style={{ alignSelf: "center", paddingRight: 6 }}>GPU {r.gpu}</span>
            {r.hours.map((v, h) => (
              <UiTooltip key={h} block title={`${r.label ?? `GPU ${r.gpu}`}, ${String(h).padStart(2, "0")}:00 ${timeZoneLabel()}: ${v === null ? "no data" : `${v}% busy`}`}>
                <div className="heat" style={v === null ? { background: "var(--ink-wash)" } : { background: C.blue, opacity: 0.1 + (v / 100) * 0.9 }} />
              </UiTooltip>
            ))}
          </div>
        ))}
        <div />
        {Array.from({ length: 24 }, (_, h) => <span key={h} className="text-2xs faint tc">{h % 3 === 0 ? `${h}h` : ""}</span>)}
      </div>
    </div>
  );
}

export default function MetricsPage() {
  const { data, isLoading, error } = useQuery({ queryKey: ["trends"], queryFn: () => metricsApi.trends() });
  if (isLoading) return <Loading />;
  if (error || !data) return <Alert tone="error">{(error as Error)?.message}</Alert>;
  const t = data.targets;
  const days = data.daily_tokens.map((d) => ({ day: `${d.day.slice(8, 10)}/${d.day.slice(5, 7)}`, tokens: d.tokens_m }));
  const recent = [...data.weekly].reverse();
  // the latest week with data; named when it is not this week (this week may have no GPU readings yet)
  const latest = (k: "gpu_util_pct" | "job_completion_pct") => recent.find((w) => w[k] !== null);
  const weekOf = (w: MetricsTrends["weekly"][number] | undefined) => (!w || w === recent[0] ? "this week" : `week ${w.label}`);
  const utilW = latest("gpu_util_pct"), doneW = latest("job_completion_pct");
  const util = utilW?.gpu_util_pct ?? null, done = doneW?.job_completion_pct ?? null;
  const mistakes = data.weekly[data.weekly.length - 1]?.input_mistakes ?? 0;
  const dayVals = days.map((d) => d.tokens).filter((x): x is number => x !== null);
  const avgTokens = dayVals.length ? dayVals.reduce((x, y) => x + y, 0) / dayVals.length : null;
  const rel = data.validated_this_month.release;
  return (
    <div>
      <StatRow>
        <StatTile label={`GPU utilization · ${weekOf(utilW)}`} value={util !== null ? `${util}%` : "—"}
          tone={util === null ? "neutral" : util >= t.gpu_util_pct ? "good" : "bad"}
          note={`target ${t.gpu_util_pct}%${util === null ? "" : util >= t.gpu_util_pct ? " · on target" : " · below"}`} />
        <StatTile label={`Job completion · ${weekOf(doneW)}`} value={done !== null ? `${done}%` : "—"}
          tone={done === null ? "neutral" : done >= t.job_completion_pct ? "good" : "warn"}
          note={`target ${t.job_completion_pct}%${done === null ? "" : done >= t.job_completion_pct ? " · on target" : " · below"}${mistakes ? ` · ${mistakes} input mistake${mistakes === 1 ? "" : "s"} not counted` : ""}`} />
        <StatTile label={dayVals.length ? `Daily tokens · ${dayVals.length}-day average` : "Daily tokens"} value={avgTokens !== null ? `${num(avgTokens, 1)} M` : "—"}
          note="days with jobs" />
        <StatTile label="Models validated · this month" value={String(rel)}
          tone={rel >= t.models_validated ? "good" : "warn"} note={`target ≥ ${t.models_validated}`} />
      </StatRow>
    <Grid>
      <Col xs={12} md={6}><WeeklyBars title="GPU utilization % per week" data={data.weekly} dataKey="gpu_util_pct" target={t.gpu_util_pct} unit="%" note={`Share of GPU-hours that were busy (above ${t.busy_threshold_pct}% utilization), per week. Only the GPUs jobs may use count (Settings → GPU servers).`} /></Col>
      <Col xs={12} md={6}><WeeklyBars title="Job completion % per week" data={data.weekly} dataKey="job_completion_pct" target={t.job_completion_pct} unit="%" note="Jobs that produced a validation report ÷ jobs run. Not counted: cancelled jobs, and jobs stopped by an input mistake (no model folder, an image that does not exist)." /></Col>
      <Col xs={12} md={6}>
        <Card className="h100"><CardBody>
          <ChartTitle title="GPU utilization by hour, this week" sub={`Average over this week's days, hours in ${timeZoneLabel()}, the GPUs jobs may use. Stronger blue = busier; a GPU-hour counts as used above ${t.busy_threshold_pct}%.`} />
          <Heatmap rows={data.heatmap} />
        </CardBody></Card>
      </Col>
      <Col xs={12} md={6}><DailyTokens days={days} /></Col>
      <Col xs={12} md={6}><WeeklyBars title="MFU % (weekly average)" data={data.weekly} dataKey="mfu_pct" unit="%" note="Share of the GPU's peak BF16 compute used while serving (SGLang's FLOP count ÷ the peak in Settings → Utilization metrics)." /></Col>
      <Col xs={12} md={6}>
        <Card className="h100"><CardBody>
          <ChartTitle title="Models validated this month" right={
            <Badge tone={data.validated_this_month.release >= t.models_validated ? "success" : "warning"}
              label={`${data.validated_this_month.release} · target ≥ ${t.models_validated}`} />} />
          {data.validated_this_month.models.length === 0 ? <p className="muted">None yet this month.</p> : (
            <Table dense>
              <thead><tr><th>Model</th><th>Job</th><th>Verdict</th><th>Finished</th></tr></thead>
              <tbody>{data.validated_this_month.models.map((m) => (
                <tr key={m.job_id}><td className="fw-500">{m.model_name}</td><td><Link to={`/jobs/${m.job_id}`}>#{m.job_id}</Link></td>
                  <td><VerdictChip verdict={m.verdict} /></td><td className="muted nowrap">{dateOnly(m.finished_at)}</td></tr>
              ))}</tbody>
            </Table>
          )}
          <p className="text-sm muted mt-12">
            Counted: models with a Release verdict ({data.validated_this_month.release}). Conditional releases ({data.validated_this_month.conditional}) are listed but not counted; a model tested twice counts once.
          </p>
        </CardBody></Card>
      </Col>
    </Grid>
    </div>
  );
}

===== FILE: src/ModelEval/pages/Models/KnownIssuesTab.tsx =====
// Models → Known issues: server errors with the change that fixes them. Two kinds:
//  - learned: a start that failed and then started after a change (our own jobs); reused at once next time
//  - from a page: an error and fix the recipe agent read on GitHub or a blog; used to explain failed trials
import { useState } from "react";
import { Link as RouterLink } from "../../router";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import {
  Alert, Box, Button, Card, CardContent, Chip, CircularProgress, Dialog, DialogActions, DialogContent, DialogTitle,
  Link, Stack, Table, TableBody, TableCell, TableContainer, TableHead, TableRow, TextField, ToggleButton,
  ToggleButtonGroup, Tooltip, Typography,
} from "../../ui/compat";
import { knownIssuesApi } from "../../api/endpoints/knownIssues";
import type { KnownIssue } from "../../api/models";
import { Fold } from "../../components/common/Fold";
import { dateOnly, num } from "../../utils/format";
import { useMe } from "../../hooks/useAuth";
import { FS, MONO } from "../../theme/theme";

/** {"--moe-a2a-backend": "none", "SGLANG_X": "1", "--flag": null} → "--moe-a2a-backend none SGLANG_X=1 no --flag" */
function changesText(c: Record<string, unknown>): string {
  return Object.entries(c).map(([k, v]) => (k.startsWith("--") ? (v === null ? `no ${k}` : v === true ? k : `${k} ${v}`)
    : `${k}=${v}`)).join(" ");
}

function Source({ k }: { k: KnownIssue }) {
  const job = /^job #(\d+)/.exec(k.source ?? "")?.[1];
  if (job) return <Link component={RouterLink} to={`/jobs/${job}`}>job #{job}</Link>;
  if (/^https?:\/\//.test(k.source ?? "")) {
    return <Link href={k.source!} target="_blank" rel="noopener">{shortUrl(k.source!)} ↗</Link>;
  }
  return <>{k.source ?? "—"}</>;
}

function shortUrl(u: string): string {
  const m = /github\.com\/([^/]+\/[^/]+)\/(issues|pull)\/(\d+)/.exec(u);
  if (m) return `${m[1]} ${m[2] === "pull" ? "PR" : "issue"} ${m[3]}`;
  return u.replace(/^https?:\/\//, "").slice(0, 50);
}

type Kind = "learned" | "refused" | "page";
const KIND: Record<Kind, string> = { learned: "Learned", refused: "Refused", page: "From a page" };
const kindOf = (k: KnownIssue): Kind => (k.learned ? "learned" : k.refused ? "refused" : "page");

export default function KnownIssuesTab() {
  const qc = useQueryClient();
  const { data: me } = useMe();
  const { data, isLoading, error } = useQuery({ queryKey: ["known-issues"], queryFn: () => knownIssuesApi.list() });
  const [confirm, setConfirm] = useState<KnownIssue | null>(null);
  const del = useMutation({
    mutationFn: (id: number) => knownIssuesApi.remove(id),
    onSuccess: () => { setConfirm(null); qc.invalidateQueries({ queryKey: ["known-issues"] }); },
  });
  const admin = me?.role === "admin";
  const rows = data ?? [];
  const [find, setFind] = useState("");
  const [kind, setKind] = useState<Kind | "all">("all");
  const q = find.trim().toLowerCase();
  const found = rows.filter((k) => !q || [k.error_text, k.fix, k.model_family ?? "any", k.source, k.changes && changesText(k.changes)]
    .some((x) => String(x ?? "").toLowerCase().includes(q)));
  const count = (x: Kind) => found.filter((k) => kindOf(k) === x).length;
  const shown = found.filter((k) => kind === "all" || kindOf(k) === kind);

  return (
    <Box>
      <Typography variant="body2" color="text.secondary" sx={{ mb: 1.5, maxWidth: 900 }}>
        Server errors with the change that fixes them. <b>Learned</b>: a job's server did not start, and started after a
        change the recipe agent's LLM read from the error; the next job of that model with the same error makes the same
        change at once, without asking the LLM. <b>From a page</b>: an error and fix the recipe agent read online; it
        explains a failed trial when the same error is in the server log. <b>Refused</b>: settings SGLang refused to start
        with in a job's trial; later trials of that model with the same image skip them before launch.
      </Typography>
      {isLoading && <CircularProgress />}
      {error && <Alert severity="error">{(error as Error).message}</Alert>}
      {data && !rows.length && <Alert severity="info">No known issues yet.</Alert>}
      {rows.length > 0 && (
        <Stack direction="row" spacing={2} alignItems="center" flexWrap="wrap" useFlexGap sx={{ mb: 1.5 }}>
          <TextField size="small" label="Find an error, fix or model" value={find} onChange={(e) => setFind(e.target.value)} sx={{ width: 280 }} />
          <ToggleButtonGroup size="small" exclusive value={kind} onChange={(_, v) => v && setKind(v)} aria-label="Kind of known issue">
            <ToggleButton value="all" sx={{ px: 1.5 }}>All {found.length}</ToggleButton>
            {(Object.keys(KIND) as Kind[]).map((x) => <ToggleButton key={x} value={x} sx={{ px: 1.5 }}>{KIND[x]} {count(x)}</ToggleButton>)}
          </ToggleButtonGroup>
        </Stack>
      )}
      {rows.length > 0 && !shown.length && <Alert severity="info">No known issue matches.</Alert>}
      {shown.length > 0 && (
        <Card><CardContent sx={{ p: 0, "&:last-child": { pb: 0 } }}>
          <TableContainer className="table-inset">
            <Table size="small">
              <TableHead>
                <TableRow>
                  <TableCell>Error</TableCell><TableCell>Fix</TableCell><TableCell>Found by</TableCell>
                  <TableCell>Model</TableCell><TableCell align="right">Used</TableCell>
                  {admin && <TableCell />}
                </TableRow>
              </TableHead>
              <TableBody>
                {shown.map((k) => (
                  <TableRow key={k.id} sx={{ verticalAlign: "top", opacity: k.usable ? 1 : 0.6 }}>
                    <TableCell sx={{ minWidth: 165, maxWidth: 420 }}>
                      <Fold><Box component="span" sx={{ fontFamily: MONO, fontSize: FS.small }}>{k.error_text}</Box></Fold>
                      {!k.usable && (
                        <Tooltip title="Many unrelated failures print this text, so it is never used to explain or fix one.">
                          <Chip size="small" variant="outlined" label="too generic, not used" sx={{ mt: 0.5, height: 20, fontSize: FS.tiny }} />
                        </Tooltip>
                      )}
                    </TableCell>
                    <TableCell sx={{ minWidth: 150, maxWidth: 380, overflowWrap: "anywhere" }}>
                      {k.learned && k.changes && (
                        <Box sx={{ fontFamily: MONO, fontSize: FS.small, wordBreak: "break-word", mb: 0.25 }}>{changesText(k.changes)}</Box>
                      )}
                      <Fold><Typography variant="body2" component="span" color={k.learned ? "text.secondary" : "text.primary"}>
                        {k.learned ? (k.fix ?? "").replace(/^[^:]*:\s*/, "") : k.fix}
                      </Typography></Fold>
                    </TableCell>
                    <TableCell sx={{ minWidth: 130, maxWidth: 210, overflowWrap: "anywhere" }}>
                      <Stack spacing={0.5} alignItems="flex-start">
                        <Chip size="small" color={k.learned ? "success" : k.refused ? "warning" : "default"}
                          variant={k.learned ? "filled" : "outlined"}
                          label={KIND[kindOf(k)]} sx={{ height: 20, fontSize: FS.tiny }} />
                        <Typography variant="body2"><Source k={k} /></Typography>
                        {k.gpu && <Typography variant="caption" color="text.secondary">on {k.gpu}</Typography>}
                        {k.refused && k.image && <Typography variant="caption" color="text.secondary" sx={{ wordBreak: "break-word" }}>image {k.image}</Typography>}
                        <Typography variant="caption" color="text.secondary">added {dateOnly(k.created_at)}</Typography>
                      </Stack>
                    </TableCell>
                    <TableCell sx={{ minWidth: 104, maxWidth: 170, wordBreak: "break-word" }}>{k.model_family ?? "any"}</TableCell>
                    <TableCell align="right">
                      <Tooltip title={k.learned ? "Times it was reused to start a server" : k.refused
                        ? "Times it explained a failed trial; trials it skipped are listed in each job's checklist"
                        : "Times it explained a failed trial"}>
                        <span>{num(k.hits)}×</span>
                      </Tooltip>
                    </TableCell>
                    {admin && (
                      <TableCell>
                        <Button size="small" color="error" onClick={() => setConfirm(k)}>Delete</Button>
                      </TableCell>
                    )}
                  </TableRow>
                ))}
              </TableBody>
            </Table>
          </TableContainer>
        </CardContent></Card>
      )}
      <Dialog open={!!confirm} onClose={() => setConfirm(null)} maxWidth="sm" fullWidth>
        <DialogTitle>Delete this known issue?</DialogTitle>
        <DialogContent>
          <Box sx={{ fontFamily: MONO, fontSize: FS.small, wordBreak: "break-word", mb: 1 }}>{confirm?.error_text}</Box>
          <Typography variant="body2">
            {confirm?.learned
              ? "Jobs will no longer make this change by themselves when this error appears; the recipe agent's LLM is asked again instead. This cannot be undone, but a job that fixes the same error again saves it again."
              : confirm?.refused
                ? "Later trials of this model will no longer skip these settings before launch. This cannot be undone, but if SGLang refuses them again, they are saved again."
                : "Failed trials with this error will no longer show this fix. This cannot be undone, but the agent may find it again on the page."}
          </Typography>
          {del.error && <Alert severity="error" sx={{ mt: 1 }}>{(del.error as Error).message}</Alert>}
        </DialogContent>
        <DialogActions>
          <Button onClick={() => setConfirm(null)}>Cancel</Button>
          <Button color="error" variant="contained" disabled={del.isPending} onClick={() => confirm && del.mutate(confirm.id)}>Delete</Button>
        </DialogActions>
      </Dialog>
    </Box>
  );
}

===== FILE: src/ModelEval/pages/Models/ModelsPage.tsx =====
// Models: the model profiles (how each model is tested fairly, kept current by the daily check) and the recipe
// library (cookbook launch settings) and the known issues (errors with their fix, found online or learned from our own
// jobs) and what each speed setting did in earlier jobs. /models opens Profiles, /recipes Recipes, /known-issues Known
// issues, /what-helped What helped.
import { useLocation, useNavigate } from "../../router";
import { Tabs } from "../../ui";
import ProfilesTab, { CheckedLine } from "./ProfilesTab";
import RecipesTab from "./RecipesTab";
import KnownIssuesTab from "./KnownIssuesTab";
import SettingEffectsTab from "./SettingEffectsTab";

type TabKey = "profiles" | "recipes" | "issues" | "helped";
const PATHS: Record<TabKey, string> = { profiles: "/models", recipes: "/recipes", issues: "/known-issues", helped: "/what-helped" };

export default function ModelsPage() {
  const { pathname } = useLocation();
  const navigate = useNavigate();
  const tab: TabKey = pathname.startsWith("/recipes") ? "recipes" : pathname.startsWith("/known-issues") ? "issues"
    : pathname.startsWith("/what-helped") ? "helped" : "profiles";
  return (
    <div>
      <div className="md-tabs">
        <Tabs<TabKey> value={tab} onChange={(v) => navigate(PATHS[v] ?? "/models")} items={[
          { value: "profiles", label: "Profiles" }, { value: "recipes", label: "Recipes" },
          { value: "issues", label: "Known issues" }, { value: "helped", label: "What helped" },
        ]} />
        {tab === "profiles" && <CheckedLine />}
      </div>
      {tab === "profiles" ? <ProfilesTab /> : tab === "recipes" ? <RecipesTab /> : tab === "issues" ? <KnownIssuesTab />
        : <SettingEffectsTab />}
    </div>
  );
}

===== FILE: src/ModelEval/pages/Models/ProfilesTab.tsx =====
// Models → Profiles: each model profile, what the daily check found (with the changed text shown here, since the
// office network cannot open Hugging Face), decisions waiting for Accept / Keep current, and the profile itself.
import { useState, type ReactNode } from "react";
import { useSearchParams } from "../../router";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, Link, LinkButton, Loading, Spinner, Table, cx } from "../../ui";
import {
  BugIcon, CheckCircleIcon, CheckIcon, CircleIcon, CloudOffIcon, DocumentIcon, ErrorIcon, GlobeIcon, HistoryIcon,
  RefreshIcon, ServerIcon, ShieldIcon, SparkleIcon, TargetIcon,
} from "../../ui/icons";
import { profilesApi } from "../../api/endpoints/profiles";
import {
  EFFECT, SOURCE_LABEL, type Effect, type Finding, type ProfileDetail, type ProfileList, type ProfileSummary,
  type ProfileUpdate,
} from "../../api/profiles";
import { StatusChip } from "../../components/common/Chips";
import DiffView from "../../components/common/DiffView";
import { useMe } from "../../hooks/useAuth";
import { accPct, shortDateTime } from "../../utils/format";

const SHOW_ROWS = 4;
const IS = 16;   // icon size

// ------------------------------------------------------------------ small parts

const TONE = { success: "success", warning: "warning", error: "error" } as const;

function EffectTag({ effect }: { effect: Effect }) {
  const e = EFFECT[effect] ?? EFFECT.may;
  return <Badge size="sm" variant="outline" tone={TONE[e.color]} label={e.label} style={{ marginLeft: "auto", flexShrink: 0 }} />;
}

function StatusTag({ status }: { status: string }) {
  return <Badge size="sm" variant="outline" tone={status === "approved" ? "success" : "warning"} label={status} />;
}

function CardTitle({ icon, children, right }: { icon: ReactNode; children: ReactNode; right?: ReactNode }) {
  return (
    <div className="md-ctitle">
      {icon}<b>{children}</b>
      {right && <span className="md-right">{right}</span>}
    </div>
  );
}

/** Label / value rows. */
function KV({ rows }: { rows: [string, ReactNode][] }) {
  const shown = rows.filter(([, v]) => v !== null && v !== undefined && v !== "");
  return (
    <div className="md-kv">
      {shown.map(([k, v]) => <div key={k} className="contents"><div className="k">{k}</div><div className="v">{v}</div></div>)}
    </div>
  );
}

const Mono = ({ children }: { children: ReactNode }) => <span className="mono-sm">{children}</span>;

function value(v: unknown): string {
  if (v === null || v === undefined) return "not set";
  if (typeof v === "boolean") return v ? "on" : "off";          // YAML reads "off" as false
  if (typeof v === "string" && /^[0-9a-f]{64}$/.test(v)) return `${v.slice(0, 12)}…`;   // a file hash
  if (Array.isArray(v)) return v.map(value).join(", ");
  if (typeof v === "object") {
    const o = v as Record<string, unknown>;
    if ("$add" in o) return `add ${value(o.$add)}`;
    return Object.entries(o).map(([k, x]) => `${k} ${value(x)}`).join(" · ");
  }
  return String(v);
}

/** "sampling.top_p" → "top_p · accuracy test". */
function where(path: string): string {
  if (path === "identity.template_sha256") return "known template versions";
  const key = path.split(".").slice(-1)[0];
  if (path.startsWith("sampling.") || path.startsWith("thinking.")) return `${key} · accuracy test`;
  if (path.startsWith("reference.")) return `${key} · OpenRouter reference`;
  return key;
}

const flag = (k: string, v: unknown) => `--${k.replace(/_/g, "-")}${v === true ? "" : ` ${value(v)}`}`;

// ------------------------------------------------------------------ list

interface RowState { text: string; tone: "" | "is-error" | "is-primary"; icon: ReactNode; rank: number }

function rowState(p: ProfileSummary): RowState {
  const c = p.last_check;
  if (p.pending) return { rank: 0, tone: "is-error", icon: <ErrorIcon size={IS} />,
    text: `${p.pending} decision${p.pending === 1 ? "" : "s"} waiting` };
  if (c && !c.ok) {
    const src = (c.errors[0] ?? "A source").split(":")[0];
    const retry = shortDateTime(new Date(Date.parse(c.checked_at) + 3600_000).toISOString()).split(" ").pop();
    return { rank: 1, tone: "", icon: <CloudOffIcon size={IS} />, text: `${src} didn't answer, retry ${retry}` };
  }
  if (!c) return { rank: 3, tone: "", icon: <CircleIcon size={IS} />, text: "Not checked yet" };
  if (p.recent_auto) return { rank: 2, tone: "is-primary", icon: <SparkleIcon size={IS} />,
    text: `${p.recent_auto} automatic update${p.recent_auto === 1 ? "" : "s"}` };
  return { rank: 4, tone: "", icon: <CheckIcon size={IS} className="ok" />, text: "Up to date" };
}

function ProfileListCard({ data, selected, onPick }: { data: ProfileList; selected: string; onPick: (n: string) => void }) {
  const [all, setAll] = useState(false);
  const rows = data.profiles.map((p) => ({ p, s: rowState(p) }))
    .sort((a, b) => a.s.rank - b.s.rank || a.p.display_name.localeCompare(b.p.display_name));
  const needs = rows.filter((r) => r.s.rank < 3).length;
  const cut = Math.max(SHOW_ROWS, needs);
  const shown = all ? rows : rows.filter((r, i) => i < cut || r.p.name === selected);
  const rest = rows.length - shown.length;
  const restAllGood = rows.slice(cut).every((r) => r.s.rank === 4);
  return (
    <Card className="md-list">
      <div className="md-lrow md-lhead"><span>Model</span><span>Status</span><span>State</span></div>
      {shown.map(({ p, s }) => (
        <div key={p.name} onClick={() => onPick(p.name)} role="button" tabIndex={0}
          onKeyDown={(e) => { if (e.key === "Enter") onPick(p.name); }}
          className={cx("md-lrow is-btn", p.name === selected && "is-sel")}>
          <div className="truncate">
            <span className="fw-600 text-sm">{p.display_name}</span>
            {p.org && <span className="text-xs muted"> · {p.org}</span>}
          </div>
          <div><StatusTag status={p.status} /></div>
          <div className={cx("md-state", s.tone)}>{s.icon}<span className="truncate">{s.text}</span></div>
        </div>
      ))}
      {rest > 0 && (
        <div className="text-xs muted" style={{ padding: "6px 10px 4px" }}>
          {rest} more{restAllGood ? " · all up to date" : ""} · <LinkButton onClick={() => setAll(true)}>Show</LinkButton>
        </div>
      )}
    </Card>
  );
}

// ------------------------------------------------------------------ decisions

function DecisionCard({ u, admin, onDone }: { u: ProfileUpdate; admin: boolean; onDone: () => void }) {
  const [open, setOpen] = useState(false);
  const act = useMutation({ mutationFn: (a: "accept" | "keep") => profilesApi.decideUpdate(u.id, a), onSuccess: onDone });
  const paths = Object.keys(u.changes);
  return (
    <Card className="md-card md-decision">
      <div className="row" style={{ gap: 10, alignItems: "flex-start" }}>
        <span className="c-error" style={{ marginTop: 1 }}><ErrorIcon size={20} /></span>
        <div className="grow minw0">
          <div className="row" style={{ gap: 8 }}>
            <span className="fw-600 text-sm">{u.title}</span>
            <EffectTag effect={u.effect} />
          </div>
          <div className="md-decision-grid">
            {paths.map((p) => (
              <div key={p} className="contents">
                <div className="muted">{where(p)}</div>
                <div className="md-before">{value(u.before?.[p])}</div>
                <div className="md-after">→ {value(u.changes[p])}</div>
              </div>
            ))}
          </div>
          {u.detail && <div className="text-xs muted mt-8">{u.detail}</div>}
          {u.diff && <LinkButton className="text-xs mt-4" onClick={() => setOpen(!open)}>{open ? "Hide" : "Show what changed"}</LinkButton>}
          {open && u.diff && <DiffView diff={u.diff} />}
          {admin ? (
            <div className="row mt-12" style={{ gap: 8 }}>
              <Button size="sm" variant="solid" disabled={act.isPending} onClick={() => act.mutate("accept")}>Accept</Button>
              <Button size="sm" variant="outline" disabled={act.isPending} onClick={() => act.mutate("keep")}>Keep current</Button>
              <span className="text-xs muted">found {shortDateTime(u.created_at)}</span>
            </div>
          ) : <div className="text-xs muted mt-8">An admin can accept this or keep the current value.</div>}
          {act.isError && <Alert tone="error" className="mt-8">{(act.error as Error).message}</Alert>}
        </div>
      </div>
    </Card>
  );
}

// ------------------------------------------------------------------ what changed

interface Change {
  key: string; at: string; highlight: boolean; source: string; title: string; effect: Effect;
  detail?: string | null; diff?: string | null; note: string; url?: string | null;
}

const KIND_NOTE: Record<string, string> = {
  auto: "applied automatically", accepted: "accepted", kept: "kept current value", superseded: "no longer needed",
};

function changesOf(d: ProfileDetail): Change[] {
  const out: Change[] = d.updates.filter((u) => u.kind !== "pending").map((u) => ({
    key: `u${u.id}`, at: u.decided_at ?? u.created_at, highlight: u.kind === "auto" || u.kind === "accepted",
    source: u.source, title: u.title, effect: u.effect, diff: u.diff, url: u.url,
    // once decided, "Until accepted, jobs keep …" no longer applies
    detail: u.kind === "auto" ? u.detail : u.detail?.replace(/\s*Until accepted[^.]*(\.[^.]*may not match)?\.?$/, ""),
    note: (KIND_NOTE[u.kind] ?? u.kind) + (u.profile_version !== d.version ? ` · for profile v${u.profile_version}` : ""),
  }));
  for (const c of d.checks) {
    c.findings.filter((f: Finding) => f.kind === "note").forEach((f, i) => out.push({
      key: `c${c.id}-${i}`, at: c.checked_at, highlight: false, source: f.source, title: f.title, effect: f.effect,
      detail: f.detail, diff: f.diff, url: f.url, note: "note",
    }));
  }
  return out.sort((a, b) => Date.parse(b.at) - Date.parse(a.at));
}

const SRC_ICON: Record<string, ReactNode> = {
  huggingface: <DocumentIcon size={IS} />, openrouter: <GlobeIcon size={IS} />, sglang: <BugIcon size={IS} />,
};

function ChangeItem({ c }: { c: Change }) {
  const [open, setOpen] = useState(false);
  const more = c.highlight ? !!c.diff : !!(c.detail || c.diff);
  return (
    <div className={cx("md-change", c.highlight && "is-hl")}>
      <span className="md-ico">{c.highlight ? <SparkleIcon size={IS} /> : SRC_ICON[c.source]}</span>
      <div className="minw0">
        <div className="row" style={{ gap: 8 }}>
          <span className={c.highlight ? "text-sm fw-600" : "text-xs fw-500"} style={{ overflowWrap: "anywhere" }}>{c.title}</span>
          <EffectTag effect={c.effect} />
        </div>
        {(c.highlight || open) && c.detail && <div className="text-xs muted mt-4" style={{ lineHeight: 1.6 }}>{c.detail}</div>}
        {open && c.diff && <DiffView diff={c.diff} />}
        <div className="row mt-4" style={{ gap: 12 }}>
          {more && <LinkButton className="text-xs" onClick={() => setOpen(!open)}>{open ? "Hide" : c.diff ? "Show what changed" : "Details"}</LinkButton>}
          <span className="md-change-meta">{SOURCE_LABEL[c.source] ?? c.source} · {c.note} · {shortDateTime(c.at)}</span>
        </div>
      </div>
    </div>
  );
}

function WhatChanged({ d }: { d: ProfileDetail }) {
  const [all, setAll] = useState(false);
  const items = changesOf(d);
  const updates = items.filter((c) => c.highlight).length;
  const notes = items.length - updates;
  const shown = all ? items : items.slice(0, 5);
  const last = d.last_check;
  return (
    <Card className="md-card">
      <CardTitle icon={<HistoryIcon size={IS} />}
        right={<span className="text-xs muted">{last ? `checked ${shortDateTime(last.checked_at)}` : "not checked yet"}</span>}>
        What changed{items.length > 0 && <span className="text-xs muted" style={{ fontWeight: 400 }}>
          {" "}· {updates} update{updates === 1 ? "" : "s"} · {notes} note{notes === 1 ? "" : "s"}</span>}
      </CardTitle>
      {last && !last.ok && (
        <Alert tone="info" className="mb-8 text-xs">{last.errors.join(" · ")}. Tried again within an hour; jobs are not affected.</Alert>
      )}
      {items.length === 0 && <div className="text-sm muted">
        {last ? "Nothing changed since the profile was written." : "The first check runs within half an hour of the worker starting."}
      </div>}
      {shown.map((c) => <ChangeItem key={c.key} c={c} />)}
      {items.length > shown.length && <LinkButton className="text-xs" style={{ marginLeft: 12 }} onClick={() => setAll(true)}>
        Show {items.length - shown.length} older</LinkButton>}
    </Card>
  );
}

// ------------------------------------------------------------------ profile cards

function AccuracyCard({ d }: { d: ProfileDetail }) {
  const s = d.accuracy.sampling;
  const sampling = Object.entries(s).filter(([k]) => !["max_tokens", "chat_template_kwargs", "reasoning_effort"].includes(k))
    .map(([k, v]) => `${k} ${value(v)}`).join(" · ");
  const parsers = [d.accuracy.reasoning_parser, d.accuracy.tool_call_parser].filter(Boolean);
  const tmpl = d.identity.template_file as string | undefined;
  return (
    <Card className="md-card">
      <CardTitle icon={<TargetIcon size={IS} />}>Accuracy test</CardTitle>
      <KV rows={[
        ["Thinking", d.accuracy.thinking],
        ["Sampling", sampling || "model default"],
        ["Max tokens", typeof s.max_tokens === "number" ? s.max_tokens.toLocaleString("en-US") : null],
        ["Parsers", parsers.length ? <Mono>{[...new Set(parsers)].join(" · ")}</Mono> : null],
        ["Never send", d.accuracy.never_send.length ? `effort ${d.accuracy.never_send.join(", ")}` : null],
        ["Prompt file", d.template_versions.length
          ? `${tmpl ?? "template"} · ${d.template_versions.length} version${d.template_versions.length === 1 ? "" : "s"} known` : null],
        ["Benchmark", d.accuracy.benchmark ? `${d.accuracy.benchmark.toUpperCase()}${d.accuracy.runs ? ` · average of ${d.accuracy.runs} runs` : ""}` : null],
      ]} />
    </Card>
  );
}

function ReferenceCard({ d }: { d: ProfileDetail }) {
  const a = d.reference.assumed ?? {};
  const r = (a.reasoning ?? {}) as Record<string, unknown>;
  const known = (v: unknown) => (v === null || v === undefined ? "unknown" : value(v));
  const defaults = [r.effort !== undefined ? `effort ${known(r.effort)}` : null,
    "top_p" in a ? `top_p ${known(a.top_p)}` : null,
    "temperature" in a ? `temperature ${known(a.temperature)}` : null].filter(Boolean).join(" · ");
  const tries = d.reference.try_if_mismatch.map((t) => value(t)).join(" → ");
  return (
    <Card className="md-card">
      <CardTitle icon={<GlobeIcon size={IS} />}>OpenRouter reference</CardTitle>
      <KV rows={[
        ["Model", d.reference.model ? <Mono>{d.reference.model}</Mono> : "none"],
        ["Defaults", defaults || null],
        ["Providers", d.reference.providers],
        ["If scores differ, try", tries || null],
      ]} />
      {d.reference.vendor_verifier && <div className="text-xs muted mt-8" style={{ lineHeight: 1.5 }}>{d.reference.vendor_verifier}</div>}
    </Card>
  );
}

function ServingCard({ d }: { d: ProfileDetail }) {
  const s = d.serving;
  const req = Object.entries(s.required_flags).map(([k, v]) => flag(k, v));
  const start = Object.entries(s.start_flags ?? {}).map(([k, v]) => flag(k, v));
  const keep = Object.entries(s.keep).map(([k, v]) => `${k.replace(/_/g, " ")} ${value(v)}`);
  const forced = Object.entries(s.forced_by_sglang).map(([k, v]) => `${k} ${value(v)}`);
  return (
    <Card className="md-card">
      <CardTitle icon={<ServerIcon size={IS} />}>Serving</CardTitle>
      <KV rows={[
        ["Image", s.image ? <Mono>{s.image}</Mono> : null],
        ["Always added", req.length ? <Mono>{req.join(" ")}</Mono> : null],
        ["First start uses", start.length ? <Mono>{start.join(" ")}</Mono> : null],
        ["Never change", keep.length ? keep.join(" · ") : null],
        ["Set by SGLang", forced.length ? forced.join(" · ") : null],
        ["Known recipes", s.recipes?.length ? s.recipes.map((r) => (
          <div key={r.name} className="md-recipe">{r.name}{r.gpu ? ` · ${r.gpu}` : ""}
            <div>{Object.entries(r.flags).map(([k, v]) => <span key={k} style={{ display: "inline-block", marginRight: 8 }}><Mono>{flag(k, v)}</Mono></span>)}</div>
          </div>)) : null],
        ["Speed-ups tried", s.speculative.length ? s.speculative.map((x) => value(x)).join(" · ") : null],
        ["Not for accuracy", s.avoid_for_accuracy.length ? s.avoid_for_accuracy.join(" · ") : null],
        ["Known issues", s.known_issues.length ? <ul>{s.known_issues.map((k) => <li key={k}>{k}</li>)}</ul> : null],
      ]} />
    </Card>
  );
}

function ServerChecksCard({ d }: { d: ProfileDetail }) {
  return (
    <Card className="md-card">
      <CardTitle icon={<ShieldIcon size={IS} />} right={<span className="text-xs muted">{d.verify.length} to confirm</span>}>
        Checks on our server</CardTitle>
      {d.verify.length === 0 && <div className="text-sm muted">None listed.</div>}
      {d.verify.map((v) => (
        <div key={v} className="md-verify"><CircleIcon size={14} /><span style={{ overflowWrap: "anywhere" }}>{v}</span></div>
      ))}
    </Card>
  );
}

function JobsCard({ d }: { d: ProfileDetail }) {
  return (
    <Card className="md-card">
      <CardTitle icon={<HistoryIcon size={IS} />}>Jobs with this profile</CardTitle>
      {d.job_list.length === 0 ? (
        <div className="text-sm muted">None yet. Each job will show its GSM8K next to the OpenRouter reference score.</div>
      ) : (
        <Table dense>
          <thead><tr><th>Job</th><th>Status</th><th>Our GSM8K</th><th>OpenRouter reference</th><th>Started</th></tr></thead>
          <tbody>
            {d.job_list.map((j) => (
              <tr key={j.id}>
                <td><Link to={`/jobs/${j.id}`}>#{j.id}</Link> {j.model_name}</td>
                <td><StatusChip status={j.status} /></td>
                <td className="num">{j.accuracy === null ? "—" : accPct(j.accuracy)}</td>
                <td className="num">{j.reference === null ? "—" : accPct(j.reference)}</td>
                <td className="nowrap">{shortDateTime(j.created_at)}</td>
              </tr>
            ))}
          </tbody>
        </Table>
      )}
    </Card>
  );
}

// ------------------------------------------------------------------ detail

function ProfileDetailView({ name, admin }: { name: string; admin: boolean }) {
  const qc = useQueryClient();
  const { data: d, isLoading, error } = useQuery({
    queryKey: ["profile", name], queryFn: () => profilesApi.get(name),
  });
  const refresh = () => {
    qc.invalidateQueries({ queryKey: ["profile", name] });
    qc.invalidateQueries({ queryKey: ["profiles"] });
  };
  const check = useMutation({ mutationFn: () => profilesApi.check(name), onSuccess: refresh });
  if (isLoading) return <Loading pad={24} />;
  if (error || !d) return <Alert tone="error">{(error as Error)?.message}</Alert>;
  const pending = d.updates.filter((u) => u.kind === "pending" && u.profile_version === d.version);
  return (
    <div>
      <div className="row wrap mb-12" style={{ gap: 10 }}>
        <span className="fw-700" style={{ fontSize: 18 }}>{d.display_name}</span>
        <Badge size="sm" variant="outline" tone={d.status === "approved" ? "success" : "warning"}
          label={d.status === "approved" ? "approved · verified on our server" : `${d.status} · not yet verified on our server`} />
        <span className="text-xs muted" style={{ marginLeft: "auto" }}>
          {[d.precision?.toUpperCase(), d.hf_repo, `profile v${d.version}${d.applied.length ? ` + ${d.applied.length} update${d.applied.length === 1 ? "" : "s"}` : ""}`]
            .filter(Boolean).join(" · ")}
        </span>
        {admin && (
          <Button size="sm" variant="outline" startIcon={check.isPending ? <Spinner size={14} /> : <RefreshIcon size={14} />}
            disabled={check.isPending} onClick={() => check.mutate()}>Check now</Button>
        )}
      </div>
      {check.isError && <Alert tone="error" className="mb-12">{(check.error as Error).message}</Alert>}
      {d.warnings.length > 0 && <Alert tone="warning" className="mb-12">{d.warnings.join(" · ")}</Alert>}
      {pending.map((u) => <DecisionCard key={u.id} u={u} admin={admin} onDone={refresh} />)}
      <WhatChanged d={d} />
      <div className="md-grid2"><AccuracyCard d={d} /><ReferenceCard d={d} /></div>
      <div className="md-grid2"><ServingCard d={d} /><ServerChecksCard d={d} /></div>
      <JobsCard d={d} />
    </div>
  );
}

// ------------------------------------------------------------------ tab

export default function ProfilesTab() {
  const { data: me } = useMe();
  const [params, setParams] = useSearchParams();
  const { data, isLoading, error } = useQuery({ queryKey: ["profiles"], queryFn: () => profilesApi.list() });
  if (isLoading) return <Loading />;
  if (error || !data) return <Alert tone="error">{(error as Error)?.message}</Alert>;
  if (!data.profiles.length) return <Alert tone="info">No model profiles found. They come with the backend image (rules/profiles).</Alert>;
  const ranked = [...data.profiles].sort((a, b) => rowState(a).rank - rowState(b).rank || a.display_name.localeCompare(b.display_name));
  const wanted = params.get("p");
  const selected = data.profiles.some((p) => p.name === wanted) ? wanted! : ranked[0].name;
  return (
    <div>
      {!data.enabled && <Alert tone="info" className="mb-12">Automatic profile checks are off (Settings → Model profiles).</Alert>}
      <ProfileListCard data={data} selected={selected} onPick={(n) => setParams({ p: n }, { replace: true })} />
      <ProfileDetailView key={selected} name={selected} admin={me?.role === "admin"} />
    </div>
  );
}

export function CheckedLine() {
  const { data } = useQuery({ queryKey: ["profiles"], queryFn: () => profilesApi.list() });
  if (!data) return null;
  const every = data.check_every_hours === 24 ? "daily" : `every ${data.check_every_hours} h`;
  return (
    <span className="md-checked text-xs muted">
      {data.enabled ? <RefreshIcon size={14} /> : <CheckCircleIcon size={14} />}
      <span>{data.enabled ? `Checked ${every}` : "Automatic checks off"}
        {data.last_checked_at ? ` · last ${shortDateTime(data.last_checked_at)}` : ""}</span>
    </span>
  );
}

===== FILE: src/ModelEval/pages/Models/RecipesTab.tsx =====
// Models → Recipes: the SGLang cookbook launch settings we keep (and approved recipe-agent finds), shown in full
// here, because the office network cannot open the cookbook. Click a row to see every launch setting.
import { Fragment, useState } from "react";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, CardBody, CardHeader, Col, Grid, IconButton, Link, LinkButton, Loading, Row, Table, Tooltip } from "../../ui";
import { recipesApi } from "../../api/endpoints/recipes";
import type { Recipe, RecipeCell } from "../../api/jobs";
import { SourceChip } from "../../components/common/Chips";
import { copyText, dateTime } from "../../utils/format";
import { BookIcon, CheckIcon, ChevronRightIcon, CopyIcon, ExpandMoreIcon, SearchIcon } from "../../ui/icons";
import { useMe } from "../../hooks/useAuth";

const CACHE_DAYS = 7;          // as the backend's RECIPE_CACHE_DAYS
const MATCH_ORDER = ["hw", "quant", "strategy", "nodes"];

/** Up to two letters for the family badge: "Llama-3.1" → "LL", "Kimi-K2" → "KK". */
const initials = (family: string) => {
  const words = family.replace(/[^A-Za-z0-9]+/g, " ").trim().split(" ");
  const two = words.length > 1 && /^[A-Za-z]/.test(words[1]) ? words[0][0] + words[1][0] : family.replace(/[^A-Za-z]/g, "").slice(0, 2);
  return two.toUpperCase() || "?";
};

/** The environment variables a setting needs (["A=1"] or {A: "1"}), as "A=1" lines. */
function cellEnv(cell: RecipeCell): string[] {
  const env = cell.env;
  if (Array.isArray(env)) return env.map(String);
  return env && typeof env === "object" ? Object.entries(env).map(([k, v]) => `${k.replace(/^env:/, "")}=${v}`) : [];
}

/** Where a recipe came from: a job, a web page, or a cookbook file (its whole path is in the tooltip). */
function RecipeSource({ from }: { from: string }) {
  const job = /^job #(\d+)$/.exec(from)?.[1];
  if (job) return <Link to={`/jobs/${job}`}>{from}</Link>;
  if (/^https?:\/\//.test(from)) return <Link href={from} style={{ wordBreak: "break-all" }}>{from}</Link>;
  return <span title={from}>{from.split(/[\\/]/).pop()}</span>;
}

/** The cell's flags as a launch command, one flag per line (templated values like {{model}} are left as is). */
export function cellCommand(cell: RecipeCell): string {
  const flags = (cell.flags ?? []).filter((f) => typeof f === "string" && f.trim());
  // an agent idea is a few settings added to the running configuration, not a whole command
  if (cell.match?.strategy === "agent") return [...cellEnv(cell), ...flags].join("\n");
  return [...cellEnv(cell), "python -m sglang.launch_server", ...flags].join(" \\\n  ");
}

function CopyButton({ text }: { text: string }) {
  const [done, setDone] = useState(false);
  return (
    <IconButton size="sm" label={done ? "Copied" : "Copy"}
      onClick={async (e) => { e.stopPropagation(); setDone(await copyText(text)); setTimeout(() => setDone(false), 1500); }}>
      {done ? <CheckIcon size={14} /> : <CopyIcon size={14} />}
    </IconButton>
  );
}

function CellBlock({ cell }: { cell: RecipeCell }) {
  const m = cell.match ?? {};
  const idea = m.strategy === "agent";
  const url = typeof cell.source_url === "string" ? cell.source_url : null;
  const keys = idea ? MATCH_ORDER.slice(0, 2).filter((k) => m[k] !== undefined) : [...MATCH_ORDER.filter((k) => m[k] !== undefined), ...Object.keys(m).filter((k) => !MATCH_ORDER.includes(k))];
  const cmd = cellCommand(cell);
  const hasFlags = (cell.flags ?? []).length > 0;
  return (
    <div className="rc-cell">
      <Row gap={6} wrap>
        {keys.map((k) => <Badge key={k} variant="outline" size="sm" label={`${k} ${m[k]}`} />)}
        {!idea && <Badge size="sm" tone={cell.verified ? "success" : "neutral"} variant={cell.verified ? "soft" : "outline"}
          label={cell.verified ? "verified" : "not verified"} />}
        {idea && url && <span className="text-xs"><RecipeSource from={url} /></span>}
        <span className="grow" />
        {hasFlags && <CopyButton text={cmd} />}
      </Row>
      {hasFlags ? <pre className="codebox">{cmd}</pre>
        : <div className="text-xs muted mt-8">{cell.redirect ? "No command: SGLang does not offer this setup." : "No launch flags stored for this setting."}</div>}
      {typeof cell.warn === "string" && cell.warn && (
        <div className="text-sm c-warning mt-8" style={{ overflowWrap: "anywhere" }}>{cell.warn.replace(/\[([^\]]+)\]\([^)]*\)/g, "$1").replace(/`/g, "")}</div>
      )}
    </div>
  );
}

function RecipeRow({ r, i }: { r: Recipe; i: number }) {
  const [open, setOpen] = useState(false);
  const cells = r.cells ?? [];
  const ok = cells.filter((c) => c.verified).length;
  const pct = cells.length ? Math.round((ok / cells.length) * 100) : 0;
  const images = Object.entries(r.docker_images ?? {});
  const image = images.length ? images[0][1] : null;
  const [date, time] = dateTime(r.fetched_at).split(", ");
  return (
    <Fragment>
      <tr className={[r.status === "active" ? "" : "is-off", "rc-row", open ? "is-open" : ""].join(" ").trim()}
        style={{ animationDelay: `${Math.min(i, 12) * 0.04}s` }} onClick={() => setOpen(!open)} aria-expanded={open}>
        <td style={{ width: 28, paddingRight: 0 }} className="muted">{open ? <ExpandMoreIcon size={16} /> : <ChevronRightIcon size={16} />}</td>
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
          <div className="rt-meter" title={`${ok} of ${cells.length} launch settings verified`}>
            <div className="rt-meter-t"><b className="num">{ok}</b><span>/ {cells.length} verified</span></div>
            <div className="rt-track"><i style={{ width: `${pct}%` }} /></div>
          </div>
        </td>
        <td><span className={image ? "rt-image" : "rt-image is-default"} title={image ?? "default image"}>
          {image ?? "default"}{images.length > 1 ? ` +${images.length - 1}` : ""}</span></td>
        <td><Badge tone={r.status === "active" ? "success" : r.status === "rejected" ? "error" : "neutral"} label={r.status} /></td>
        <td className="right"><div className="rt-date">{date}</div>{time && <div className="rt-sub">{time}</div>}</td>
      </tr>
      {open && (
        <tr className="rc-detail">
          <td colSpan={7}>
            <div className="collapse-in" style={{ padding: "6px 4px 4px" }}>
              {images.length > 0 && (
                <div className="mb-12">
                  <div className="text-xs muted mb-4">Images</div>
                  {images.map(([hw, img]) => (
                    <div key={hw} className="rc-img">
                      <span className="k">{hw}</span><span className="mono-sm">{img}</span><CopyButton text={img} />
                    </div>
                  ))}
                </div>
              )}
              <div className="text-xs muted mb-8">Launch settings ({cells.length}){r.source_ref && r.source !== "agent" && <> · from <RecipeSource from={r.source_ref} /></>}</div>
              {cells.length === 0 && <div className="text-sm muted">No launch settings stored.</div>}
              {cells.map((c, k) => <CellBlock key={k} cell={c} />)}
            </div>
          </td>
        </tr>
      )}
    </Fragment>
  );
}

export default function RecipesTab() {
  const qc = useQueryClient();
  const { data: me } = useMe();
  const admin = me?.role === "admin";
  const [find, setFind] = useState("");
  const [empty, setEmpty] = useState(false);          // also list the models the cookbook has no launch settings for
  const { data, isLoading, error } = useQuery({ queryKey: ["recipes"], queryFn: () => recipesApi.list() });
  const act = useMutation({
    mutationFn: ({ id, action }: { id: number; action: "approve" | "reject" }) => recipesApi.decide(id, action),
    onSuccess: () => qc.invalidateQueries({ queryKey: ["recipes"] }),
  });
  if (isLoading) return <Loading />;
  if (error || !data) return <Alert tone="error">{(error as Error)?.message}</Alert>;
  const drafts = data.filter((r) => r.status === "draft");
  const q = find.trim().toLowerCase();
  const all = data.filter((r) => r.status !== "draft");
  const found = all.filter((r) => !q || [r.model_family, r.source, ...(r.match?.hf_names ?? []), ...Object.values(r.docker_images ?? {})]
    .some((x) => String(x).toLowerCase().includes(q)));
  const library = found.filter((r) => empty || (r.cells ?? []).length > 0);
  const hidden = found.length - library.length;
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
              <div className="text-xs muted">{library.length} {library.length === 1 ? "recipe" : "recipes"} · {verifiedTotal} of {cellTotal} launch settings verified on our GPU</div>
            </div>
          </div>
          <div className="rt-find">
            <label className="jl-search"><SearchIcon size={16} />
              <input className="input input-sm" placeholder="Find a model" aria-label="Find a model" value={find} onChange={(e) => setFind(e.target.value)} /></label>
            <span className="text-sm muted">
              {library.length} recipe{library.length === 1 ? "" : "s"}
              {hidden > 0 && <> · {hidden} more without launch settings · <LinkButton onClick={() => setEmpty(true)}>Show</LinkButton></>}
              {empty && <> · <LinkButton onClick={() => setEmpty(false)}>Hide the ones without launch settings</LinkButton></>}
            </span>
          </div>
          <Table className="rt">
            <thead><tr><th /><th>Model family</th><th>Source</th><th>Launch settings</th><th>Image</th><th>Status</th><th className="right">Updated</th></tr></thead>
            <tbody>
              {library.map((r, i) => <RecipeRow key={r.id} r={r} i={i} />)}
              {library.length === 0 && (
                <tr><td colSpan={7} className="tc muted" style={{ padding: 32 }}>{all.length ? "No recipe matches." : "No recipes yet. They arrive from the SGLang cookbook when a job starts."}</td></tr>
              )}
            </tbody>
          </Table>
        </Card>
        <p className="text-sm muted mt-12">
          <b>cookbook</b>: SGLang's own recipes, refreshed when a job starts, at most every {CACHE_DAYS} days. <b>learned</b>: the
          last setup that started that model on that GPU type; the next job without a Docker command starts from it.{" "}
          <b>from agent</b>: approved ideas, tried in the speed search. Click a row to see every launch setting in full.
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
                  <div className="text-sm fw-600 mb-8" style={{ overflowWrap: "anywhere" }}>{r.match?.hf_names?.[0] ?? r.model_family} · {(r.cells ?? []).length} idea{(r.cells ?? []).length === 1 ? "" : "s"}</div>
                  {(r.cells ?? []).map((c, k) => <CellBlock key={k} cell={c} />)}
                  {admin ? (
                    <Row gap={8} wrap className="mt-12">
                      <Tooltip title="Adds it to the recipe library for good">
                        <Button size="sm" variant="solid" disabled={act.isPending} onClick={() => act.mutate({ id: r.id, action: "approve" })}>Approve</Button>
                      </Tooltip>
                      <Button size="sm" disabled={act.isPending} onClick={() => act.mutate({ id: r.id, action: "reject" })}>Reject</Button>
                    </Row>
                  ) : <div className="text-xs muted mt-8">An admin can approve or reject it.</div>}
                </div>
              ))}
            </div>
          )}
          {act.isError && <Alert tone="error" className="mb-12">{(act.error as Error).message}</Alert>}
          <p className="text-sm muted">Ideas the recipe agent found online. The job that found them can try them without approval. Once approved, the speed search of every later job of that model on the same GPU type tries them too, up to the limit of agent ideas per job in Settings.</p>
        </CardBody></Card>
      </Col>
    </Grid>
  );
}

===== FILE: src/ModelEval/pages/Models/SettingEffectsTab.tsx =====
// Models → What helped: what each speed-search change did in earlier jobs, per model family, GPU type and goal.
// The next job of the family tries what helped first and skips what was slower in 2+ jobs (and never helped).
import { Fragment, useState } from "react";
import { Link as RouterLink } from "../../router";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import {
  Alert, Box, Button, Card, CardContent, Chip, CircularProgress, Dialog, DialogActions, DialogContent, DialogTitle,
  Link, Stack, Table, TableBody, TableCell, TableContainer, TableHead, TableRow, TextField, ToggleButton,
  ToggleButtonGroup, Tooltip, Typography,
} from "../../ui/compat";
import { settingEffectsApi } from "../../api/endpoints/settingEffects";
import type { SettingEffect } from "../../api/models";
import { dateOnly } from "../../utils/format";
import { useMe } from "../../hooks/useAuth";
import { FS, MONO } from "../../theme/theme";

const GOALS: Record<string, string> = { tps_per_gpu: "throughput", ttft: "lowest TTFT", tpot: "lowest TPOT" };
/** Which speed-test requests the jobs measured with: learned effects of one kind are never used for the other. */
const PROMPTS: Record<string, string> = { chat: "real chat requests", random: "SGLang random prompts" };
const OUTCOME: Record<string, string> = { helped: "helped", same: "no change", hurt: "slower", failed: "failed" };

/** {"moe_runner_backend": "flashinfer_mxfp4", "dp": null} → "--moe-runner-backend flashinfer_mxfp4, no --dp" */
function changeText(c: Record<string, unknown>): string {
  return Object.entries(c).map(([k, v]) => {
    const env = k.startsWith("env:") ? k.slice(4) : null;
    if (env) return `${env}=${v}`;
    const flag = `--${k.replace(/_/g, "-")}`;
    return v === null ? `no ${flag}` : v === true ? flag : `${flag} ${v}`;
  }).join(", ");
}

/** The stored gain is "better by x%" for every goal (latency goals are negated). Said as what the engineer measures:
 *  "+13.5% tok/s" for throughput, "−13.5% TTFT p95" for a latency goal (lower latency = a minus). */
const gainText = (v: number | null, goal: string) => {
  if (v === null) return "—";
  const lat = goal === "ttft" ? "TTFT p95" : goal === "tpot" ? "TPOT p95" : null;
  const x = lat ? -v : v;
  const s = Math.abs(x).toFixed(1);
  return `${s === "0.0" ? "" : x > 0 ? "+" : "−"}${s}% ${lat ?? "tok/s"}`;
};

const FEW = 3;          // jobs listed before "more"
/** "helped 3 · slower 1": how often each result came out, for a change tried in several jobs. */
const countsText = (e: SettingEffect) => ([["helped", e.helped], ["no change", e.same], ["slower", e.hurt], ["failed", e.failed]] as const)
  .filter(([, n]) => n > 0).map(([k, n]) => `${k} ${n}`).join(" · ");

/** What the change did in each job, newest first; many jobs fold behind "more". */
function JobResults({ e }: { e: SettingEffect }) {
  const [open, setOpen] = useState(false);
  const jobs = [...e.jobs].reverse();
  const hidden = jobs.length - FEW;
  return (
    <Stack spacing={0.25} alignItems="flex-start">
      {jobs.length > 1 && <Typography variant="body2" sx={{ fontWeight: 600 }}>{countsText(e)}</Typography>}
      {(open ? jobs : jobs.slice(0, FEW)).map((j) => (
        <Typography key={j.job_id} variant="body2">
          <Link component={RouterLink} to={`/jobs/${j.job_id}`}>job #{j.job_id}</Link>
          {` trial ${j.trial}: ${OUTCOME[j.outcome] ?? j.outcome}`}{j.gain_pct !== null && <Box component="span" sx={{ whiteSpace: "nowrap" }}>{` (${gainText(j.gain_pct, e.goal)})`}</Box>}
        </Typography>
      ))}
      {hidden > 0 && <Link component="button" type="button" onClick={() => setOpen(!open)} aria-expanded={open} sx={{ fontSize: FS.small }}>
        {open ? "Show less" : `${hidden} earlier job${hidden === 1 ? "" : "s"}`}</Link>}
      <Typography variant="caption" color="text.secondary">last tried {dateOnly(e.last_at)}</Typography>
    </Stack>
  );
}

const STATUSES = ["tried first", "normal order", "skipped"];

export default function SettingEffectsTab() {
  const qc = useQueryClient();
  const { data: me } = useMe();
  const { data, isLoading, error } = useQuery({ queryKey: ["setting-effects"], queryFn: () => settingEffectsApi.list() });
  const [confirm, setConfirm] = useState<SettingEffect | null>(null);
  const forget = useMutation({
    mutationFn: (e: SettingEffect) => settingEffectsApi.forget(e),
    onSuccess: () => { setConfirm(null); qc.invalidateQueries({ queryKey: ["setting-effects"] }); },
  });
  const admin = me?.role === "admin";
  const rows = data ?? [];
  // one heading per model, GPU, goal and kind of prompts, instead of the same words on every row
  const groups = new Map<string, SettingEffect[]>();
  const [find, setFind] = useState("");
  const [status, setStatus] = useState("all");
  const q = find.trim().toLowerCase();
  const found = rows.filter((e) => !q || [e.model_family, e.gpu, e.label, changeText(e.change)].some((x) => String(x ?? "").toLowerCase().includes(q)));
  const shown = found.filter((e) => status === "all" || e.status === status);
  for (const e of shown) {
    const title = `${e.model_family} · ${e.gpu ?? "unknown GPU"} · ${GOALS[e.goal] ?? e.goal}${e.prompts ? ` · ${PROMPTS[e.prompts] ?? e.prompts}` : ""}`;
    groups.set(title, [...(groups.get(title) ?? []), e]);
  }

  return (
    <Box>
      <Typography variant="body2" color="text.secondary" sx={{ mb: 1.5, maxWidth: 900 }}>
        What each speed-search change did in earlier jobs, for a model family on a GPU type and goal. The change is
        compared with the best configuration at that moment: <b>helped</b> (at least 2.5% better), <b>slower</b>,
        no change, or failed (did not start, or failed the accuracy check). The next job of the same family, GPU and
        goal tries what helped first and skips what was slower in two or more jobs and never helped. A fresh search
        (job form → Advanced) ignores this list.
      </Typography>
      {isLoading && <CircularProgress />}
      {error && <Alert severity="error">{(error as Error).message}</Alert>}
      {data && !rows.length && <Alert severity="info">Nothing learned yet: the list fills as jobs finish their speed search.</Alert>}
      {rows.length > 0 && (
        <Stack direction="row" spacing={2} alignItems="center" flexWrap="wrap" useFlexGap sx={{ mb: 1.5 }}>
          <TextField size="small" label="Find a model or setting" value={find} onChange={(e) => setFind(e.target.value)} sx={{ width: 280 }} />
          <ToggleButtonGroup size="small" exclusive value={status} onChange={(_, v) => v && setStatus(v)} aria-label="What the next job does">
            <ToggleButton value="all" sx={{ px: 1.5 }}>All {found.length}</ToggleButton>
            {STATUSES.map((s) => <ToggleButton key={s} value={s} sx={{ px: 1.5 }}>{s[0].toUpperCase() + s.slice(1)} {found.filter((e) => e.status === s).length}</ToggleButton>)}
          </ToggleButtonGroup>
        </Stack>
      )}
      {rows.length > 0 && !shown.length && <Alert severity="info">No setting matches.</Alert>}
      {shown.length > 0 && (
        <Card><CardContent sx={{ p: 0, "&:last-child": { pb: 0 } }}>
          <TableContainer className="table-inset">
            <Table size="small">
              <TableHead>
                <TableRow>
                  <TableCell>Change</TableCell>
                  <TableCell>Result per job</TableCell><TableCell align="right">Average</TableCell>
                  <TableCell>Next job</TableCell>
                  {admin && <TableCell />}
                </TableRow>
              </TableHead>
              <TableBody>
                {[...groups].map(([title, effects]) => (
                  <Fragment key={title}>
                  <TableRow>
                    <TableCell colSpan={admin ? 5 : 4} sx={{ bgcolor: "action.hover", fontWeight: 600, overflowWrap: "anywhere" }}>{title}</TableCell>
                  </TableRow>
                  {effects.map((e) => (
                  <TableRow key={`${e.model_family}|${e.gpu}|${e.goal}|${e.prompts}|${e.change_key}`} sx={{ verticalAlign: "top" }}>
                    <TableCell sx={{ minWidth: 175, maxWidth: 380, overflowWrap: "anywhere" }}>
                      <Typography variant="body2">{e.label}</Typography>
                      <Box sx={{ fontFamily: MONO, fontSize: FS.small, color: "text.secondary", wordBreak: "break-word" }}>
                        {changeText(e.change)}
                      </Box>
                    </TableCell>
                    <TableCell sx={{ minWidth: 160 }}>
                      <JobResults e={e} />
                    </TableCell>
                    <TableCell align="right" sx={{ whiteSpace: "nowrap" }}>{gainText(e.avg_gain_pct, e.goal)}</TableCell>
                    <TableCell sx={{ whiteSpace: "nowrap" }}>
                      <Tooltip title={e.status === "tried first" ? "Helped in more jobs than it was slower"
                        : e.status === "skipped" ? "Slower in two or more jobs and never helped" : "Not enough evidence either way"}>
                        <Chip size="small" label={e.status} variant={e.status === "normal order" ? "outlined" : "filled"}
                          color={e.status === "tried first" ? "success" : e.status === "skipped" ? "warning" : "default"}
                          sx={{ height: 20, fontSize: FS.tiny }} />
                      </Tooltip>
                    </TableCell>
                    {admin && (
                      <TableCell><Button size="small" onClick={() => setConfirm(e)}>Forget</Button></TableCell>
                    )}
                  </TableRow>
                  ))}
                  </Fragment>
                ))}
              </TableBody>
            </Table>
          </TableContainer>
        </CardContent></Card>
      )}
      <Dialog open={!!confirm} onClose={() => setConfirm(null)} maxWidth="sm" fullWidth>
        <DialogTitle>Forget what this change did?</DialogTitle>
        <DialogContent>
          <Typography variant="body2" sx={{ mb: 1, overflowWrap: "anywhere" }}>{confirm?.label}</Typography>
          <Typography variant="body2">
            The next {confirm?.model_family} job on {confirm?.gpu ?? "this GPU"} tries it in its normal order again.
            The jobs and their trials are kept; only this learned result is removed.
          </Typography>
          {forget.error && <Alert severity="error" sx={{ mt: 1 }}>{(forget.error as Error).message}</Alert>}
        </DialogContent>
        <DialogActions>
          <Button onClick={() => setConfirm(null)}>Cancel</Button>
          <Button variant="contained" disabled={forget.isPending} onClick={() => confirm && forget.mutate(confirm)}>Forget</Button>
        </DialogActions>
      </Dialog>
    </Box>
  );
}

===== FILE: src/ModelEval/pages/Perf/PerfResults.tsx =====
// An AI Perf job's results: for every profile, each wave of users with throughput (output and prefill), latency
// and prefix-cache use; charts across profiles; the configuration measured and the checks.
import { Link as RouterLink } from "../../router";
import { createContext, useContext, useEffect, useRef, useState } from "react";
import { useQuery, useQueryClient } from "@tanstack/react-query";
import {
  Alert, Box, Button, Card, CardContent, CircularProgress, Grid, Link, Stack, Table, TableBody, TableCell,
  TableContainer, TableHead, TableRow, Typography,
} from "../../ui/compat";
import { CartesianGrid, Line, LineChart, ReferenceArea, ResponsiveContainer, Tooltip, XAxis, YAxis } from "recharts";
import { jobFiles, jobsApi } from "../../api/endpoints/jobs";
import type { JobDetail } from "../../api/jobs";
import { loadText, shapeText, tokens, tpsUnit, type PerfEndpoint, type PerfLive, type PerfProfileResult, type Timeline } from "../../api/perf";
import { StatusChip } from "../../components/common/Chips";
import { C, CATEGORICAL, ChartLegend, ChartTitle, NoData, StatRow, StatTile, TipBox, timeTicks, useAxis, usersAxis, yScale } from "../../components/common/chartKit";
import { dur, ms, num, usersText } from "../../utils/format";
import { FS, MONO } from "../../theme/theme";

const ACTIVE = ["queued", "preparing", "running"];

export function usePerfResults(job: JobDetail) {
  const qc = useQueryClient();
  const active = ACTIVE.includes(job.status);
  const was = useRef(active);
  // the job ended between two reads: read the results once more (the last wave, the summary)
  useEffect(() => {
    if (was.current && !active) qc.invalidateQueries({ queryKey: ["perf", job.id] });
    was.current = active;
  }, [active, job.id, qc]);
  return useQuery({
    queryKey: ["perf", job.id], queryFn: () => jobsApi.perf(job.id),
    refetchInterval: active ? 5000 : false,
  });
}

/** "tok/s per GPU", or "tok/s" for a whole endpoint whose GPU count is not known. */
const Unit = createContext(tpsUnit(true));

type Key = "per_user" | "latency" | "tps_per_gpu" | "input_tps_per_gpu" | "ttft" | "tpot";
const value = (b: PerfProfileResult["benches"][number], k: Key): number | null =>
  k === "per_user" ? b.tps_per_user_avg : k === "latency" ? (b.latency_avg_ms == null ? null : b.latency_avg_ms / 1000)
    : k === "tps_per_gpu" ? b.tps_per_gpu : k === "input_tps_per_gpu" ? b.perf_metrics?.input_tps_per_gpu ?? null
    : k === "ttft" ? b.ttft_ms?.p95 ?? null : b.tpot_ms?.p95 ?? null;

/** tok/s of one user: small numbers, so one decimal below 100. */
const speed = (v: number | null | undefined) => (v == null ? null : v < 100 ? v.toFixed(1) : num(v));
const PER_USER = "Average speed at which one user's answer is written, once it has begun (AIPerf: Output Token Throughput Per User, avg). ≈: worked out from the average time per token (an older run)";
const LATENCY = "Average time from sending a request to its last token (AIPerf: Request Latency, avg)";
const perUser = (b: PerfProfileResult["benches"][number] | null | undefined) =>
  (b?.tps_per_user_avg == null ? null : `${b.per_user_estimated ? "≈ " : ""}${speed(b.tps_per_user_avg)}`);

function ProfileChart({ profiles, k, title, sub }: { profiles: PerfProfileResult[]; k: Key; title: string; sub: string }) {
  const ax = useAxis();
  const unit = useContext(Unit);
  const shown = profiles.filter((p) => p.benches.some((b) => value(b, k) !== null));
  const users = [...new Set(shown.flatMap((p) => p.benches.map((b) => b.concurrency)))].sort((a, b) => a - b);
  const rows = users.map((u) => ({ users: u, ...Object.fromEntries(shown.map((p) => {
    const b = p.benches.find((x) => x.concurrency === u);
    return [p.key, b ? value(b, k) : null];
  })) }));
  const isMs = k === "ttft" || k === "tpot";
  const max = Math.max(0, ...rows.flatMap(({ users: _u, ...v }) => Object.values(v).map(Number).filter(Number.isFinite)));
  return (
    <Card sx={{ height: "100%" }}><CardContent>
      <ChartTitle title={title} sub={sub} />
      {!shown.length ? <NoData height={220} text="Not measured yet." /> : (<>
        <ChartLegend items={shown.map((p, i) => ({ label: p.name, color: CATEGORICAL[i % CATEGORICAL.length] }))} />
        <ResponsiveContainer width="100%" height={220}>
          <LineChart data={rows} margin={{ top: 8, right: 16, bottom: 0, left: 0 }}>
            <CartesianGrid {...ax.grid} />
            <XAxis {...usersAxis(ax.tick)} />
            <YAxis tick={ax.tick} axisLine={false} tickLine={false} width={60} {...yScale(max)} />
            <Tooltip cursor={{ stroke: ax.c.grid }} content={({ active, payload, label }) => (active && payload?.length ? (
              <TipBox title={`${usersText(label)} at once`} lines={payload.map((p) => {
                const prof = shown.find((x) => x.key === p.dataKey);
                const v = p.value as number | null | undefined;
                return `${prof?.name ?? p.dataKey}: ${v === null || v === undefined ? "not measured" : isMs ? ms(v) : k === "latency" ? dur(v * 1000)
                  : k === "per_user" ? `${speed(v)} tok/s per user` : `${num(v)} ${unit}`}`;
              })} />
            ) : null)} />
            {shown.map((p, i) => <Line key={p.key} isAnimationActive={false} type="monotone" dataKey={p.key}
              stroke={CATEGORICAL[i % CATEGORICAL.length]} strokeWidth={2} connectNulls
              dot={{ r: 4, fill: CATEGORICAL[i % CATEGORICAL.length], stroke: ax.c.surface, strokeWidth: 2 }} />)}
          </LineChart>
        </ResponsiveContainer>
      </>)}
    </CardContent></Card>
  );
}

// ---------------------------------------------------------------- live: what the server does now

const mmss = (s: number) => { const r = Math.round(s); return `${Math.floor(r / 60)}:${String(r % 60).padStart(2, "0")}`; };

function useNow(every = 1000) {
  const [now, setNow] = useState(Date.now());
  useEffect(() => { const t = setInterval(() => setNow(Date.now()), every); return () => clearInterval(t); }, [every]);
  return now;
}

/** While the job runs: the wave on the server and its last reading (running, waiting, KV cache, speed), or the
 *  cooldown before the next wave, counting down. */
export function LiveNow({ live, offset = 0, endpoint = false }: { live: PerfLive; offset?: number; endpoint?: boolean }) {
  const now = useNow() + offset;              // the server's clock (offset: server minus browser)
  const speed = useContext(Unit);
  const age = Math.max(0, Math.round((now - Date.parse(live.at)) / 1000));
  if (live.state === "cooldown") {
    const left = Math.max(0, Math.ceil((Date.parse(live.until) - now) / 1000));
    return (
      <Card><CardContent>
        <ChartTitle title="Now: cooldown" sub={`${live.seconds} s between waves, so each wave starts on a settled server`} />
        <Typography sx={{ fontSize: FS.stat, fontWeight: 600, fontVariantNumeric: "tabular-nums" }}>
          {left > 0 ? `next wave in ${left} s` : "starting the next wave…"}
        </Typography>
        <Typography variant="body2" color="text.secondary">
          Next: {live.next.profile}, wave {live.next.wave} of {live.next.waves}, {usersText(live.next.users)}
        </Typography>
      </CardContent></Card>
    );
  }
  const waited = (live.queued ?? 0) > 0;
  return (
    <Card><CardContent>
      <ChartTitle title={`Now: ${live.profile}, wave ${live.wave} of ${live.waves} · ${usersText(live.users)}`}
        sub={`${live.requests.toLocaleString()} requests in this wave · ${mmss(live.t)} in · reading ${age} s ago`} />
      <StatRow>
        <StatTile label="Running" value={live.running != null ? live.running.toLocaleString() : ""}
          note={live.running != null ? `of ${usersText(live.users)}` : undefined}
          tone={live.running != null && live.running < 0.9 * live.users && waited ? "warn" : "neutral"} />
        <StatTile label="Waiting" value={live.queued != null ? live.queued.toLocaleString() : ""}
          note={waited ? "queued on the server" : undefined} tone={waited ? "warn" : "neutral"} valueTone={waited ? "warn" : undefined} />
        <StatTile label="KV cache" value={live.kv_pct != null ? `${live.kv_pct.toFixed(0)}%` : ""} />
        {/* an endpoint never reports its GPUs, and only some servers report their speed */}
        {(!endpoint || live.tps_per_gpu != null) &&
          <StatTile label={`Output ${speed}`} value={live.tps_per_gpu != null ? num(live.tps_per_gpu) : ""} />}
        {!endpoint && <StatTile label="GPU busy" value={live.gpu_util_pct != null ? `${live.gpu_util_pct.toFixed(0)}%` : ""} />}
      </StatRow>
    </CardContent></Card>
  );
}

// ---------------------------------------------------------------- timeline: the readings over a profile's waves

type TKey = "running" | "queued" | "tps_per_gpu" | "kv_pct";

/** The readings as chart rows (each with its wave's user count), with an empty row after each wave so a line does
 *  not bridge the cooldown. */
function timelineRows(tl: Timeline) {
  const rows: Record<string, number | null>[] = [];
  tl.waves.forEach((w, i) => {
    tl.points.filter((p) => p.users === w.users).forEach((p) =>
      rows.push({ t: p.t, users: w.users, running: p.running ?? null, queued: p.queued ?? null, tps_per_gpu: p.tps_per_gpu ?? null, kv_pct: p.kv_pct ?? null }));
    if (i < tl.waves.length - 1) rows.push({ t: w.end + tl.cooldown_s / 2, users: null, running: null, queued: null, tps_per_gpu: null, kv_pct: null });
  });
  return rows;
}

function TimelineChart({ tl, keys, title, unit, pct, whole }: {
  tl: Timeline; keys: [TKey, string, string][]; title: string; unit: (k: TKey, v: number) => string;
  pct?: TKey;                      // this line on its own 0–100% axis (right)
  whole?: boolean;                 // counted things (requests): whole numbers on the axis
}) {
  const ax = useAxis();
  const rows = timelineRows(tl);
  const end = Math.max(0, ...tl.waves.map((w) => w.end));
  const max = Math.max(0, ...rows.flatMap((r) => keys.filter(([k]) => k !== pct).map(([k]) => r[k] ?? 0)));
  return (
    <Box>
      <ChartTitle title={title} />
      <ChartLegend items={keys.map(([, label, color]) => ({ label, color }))} />
      <ResponsiveContainer width="100%" height={200}>
        <LineChart data={rows} margin={{ top: 20, right: 16, bottom: 0, left: 0 }}>
          <CartesianGrid {...ax.grid} />
          {tl.waves.map((w) => (
            <ReferenceArea key={w.users} yAxisId="main" x1={w.start} x2={w.end} fill={ax.c.grid} fillOpacity={0.35} ifOverflow="extendDomain"
              label={{ value: tl.waves.length > 4 ? String(w.users) : usersText(w.users), position: "top", fontSize: FS.tiny, fill: ax.c.muted }} />
          ))}
          <XAxis dataKey="t" type="number" domain={[0, end]} ticks={timeTicks(end)} tickFormatter={mmss} tick={ax.tick}
            axisLine={false} tickLine={false} />
          <YAxis yAxisId="main" tick={ax.tick} axisLine={false} tickLine={false} width={52} {...yScale(max, whole)} />
          {pct && <YAxis yAxisId="pct" orientation="right" domain={[0, 100]} ticks={[0, 25, 50, 75, 100]}
            tickFormatter={(v: number) => `${v}%`} tick={ax.tick} axisLine={false} tickLine={false} width={40} />}
          <Tooltip cursor={{ stroke: ax.c.grid }} content={({ active, payload, label }) => {
            const shown = (payload ?? []).filter((p) => p.value != null);
            const users = (payload?.[0]?.payload as { users?: number | null } | undefined)?.users;
            return active && shown.length && users != null ? (
              <TipBox title={`${mmss(Number(label))} · ${usersText(users)}`}
                lines={shown.map((p) => `${keys.find(([k]) => k === p.dataKey)?.[1]}: ${unit(p.dataKey as TKey, p.value as number)}`)} />
            ) : null;
          }} />
          {keys.map(([k, , color]) => <Line key={k} yAxisId={k === pct ? "pct" : "main"} isAnimationActive={false} animationDuration={600} type="monotone" dataKey={k}
            stroke={color} strokeWidth={2} dot={false} connectNulls={false} />)}
        </LineChart>
      </ResponsiveContainer>
    </Box>
  );
}

function ProfileTimeline({ tl }: { tl: Timeline }) {
  const speed = useContext(Unit);
  const reportsSpeed = tl.points.some((p) => p.tps_per_gpu != null);      // vLLM does not
  return (
    <Box sx={{ mt: 2.5 }}>
      <Typography variant="body2" color="text.secondary" sx={{ mb: 1.5 }}>
        Server readings during the waves. Each shaded block is one wave, labelled with its number of users; the gaps
        are the {tl.cooldown_s} s cooldowns (not to scale).
      </Typography>
      <Grid container spacing={2}>
        <Grid item xs={12} md={6}>
          <TimelineChart tl={tl} title="Requests on the server" whole
            keys={[["running", "running", C.blue], ["queued", "waiting", C.orange]]} unit={(_, v) => v.toLocaleString()} />
        </Grid>
        <Grid item xs={12} md={6}>
          {!reportsSpeed ? <TimelineChart tl={tl} title="KV cache"
            keys={[["kv_pct", "KV cache %", C.rose]]} unit={(_, v) => `${v.toFixed(0)}%`} /> : <TimelineChart tl={tl} title="Output speed and KV cache"
            keys={[["tps_per_gpu", `${speed}, as the server reports it`, C.aqua], ["kv_pct", "KV cache % (right)", C.rose]]} pct="kv_pct"
            unit={(k, v) => (k === "kv_pct" ? `${v.toFixed(0)}%` : `${num(v)} ${speed}`)} />}
        </Grid>
      </Grid>
    </Box>
  );
}

// ---------------------------------------------------------------- tables

type Bench = PerfProfileResult["benches"][number];
type Column = { label: string; title?: string; bold?: boolean; show: (b: Bench) => string | null | undefined };

/** Others had to wait and no reading shows all users running (same 90% rule as the backend's conditions.capped;
 *  unknown running counts too). Waiting while the first prompts are prefilled is normal. */
const capped = (b: Bench) => {
  const m = b.perf_metrics ?? {};
  return (m.queue_peak ?? 0) > 0 && (m.peak_running == null || m.peak_running < 0.9 * b.concurrency);
};
/** The cause, only when the readings show it (the backend's conditions.limit_reached). */
const fullKv = (b: Bench) => {
  const kv = b.perf_metrics?.kv_usage_peak_pct;
  return kv != null && kv >= 95 ? `; its KV cache was full (${kv.toFixed(0)}%)` : "";
};
const pctText = (v: number | null | undefined) => (v == null ? null : `${v.toFixed(0)}%`);

/** The wave table's columns, in groups. A column nobody measured in this profile (accept length, prefix cache) is
 *  left out, and so are per-GPU speeds when the GPU count is not known. */
function waveColumns(benches: Bench[]): { group: string; columns: Column[] }[] {
  const has = (f: (b: Bench) => unknown) => benches.some((b) => f(b) != null);
  return [
    { group: "Average per user", columns: [
      { label: "Tok/s per user", title: PER_USER, bold: true, show: perUser },
      { label: "Latency", title: LATENCY, bold: true, show: (b) => dur(b.latency_avg_ms) },
    ] },
    { group: "Requests", columns: [
      { label: "Total", title: "Measured requests in the wave (finished of sent, when some failed)", show: (b) => {
        const { completed: c, num_prompts: n } = b.perf_metrics ?? {};
        return c != null && n != null && c !== n ? `${num(c)} of ${num(n)}` : num(n);
      } },
      { label: "Peak run", title: "The most requests the server ran at the same time in its readings", show: (b) => num(b.perf_metrics?.peak_running) },
      { label: "Peak wait", title: "The most requests waiting on the server in its readings", show: (b) => num(b.perf_metrics?.queue_peak) },
    ] },
    { group: "Tokens/s", columns: [
      ...(has((b) => b.num_gpus) ? [
        { label: "Output", title: "Output tokens per second, all GPUs", show: (b: Bench) => num(b.tps_total) },
        { label: "Out/GPU", title: "Output tokens per second per GPU", bold: true, show: (b: Bench) => num(b.tps_per_gpu) },
        { label: "Prefill/GPU", title: "Prompt (prefill) tokens per second per GPU", show: (b: Bench) => num(b.perf_metrics?.input_tps_per_gpu) },
      ] : [
        { label: "Output", title: "Output tokens per second, the whole endpoint", bold: true, show: (b: Bench) => num(b.tps_total) },
        { label: "Prefill", title: "Prompt (prefill) tokens per second, the whole endpoint", show: (b: Bench) => num(b.perf_metrics?.input_tps) },
      ]),
    ] },
    { group: "Latency", columns: [
      { label: "TTFT p95", title: "Time to first token, 95th percentile", show: (b) => dur(b.ttft_ms?.p95) },
      { label: "TPOT p95", title: "Time per output token, 95th percentile", show: (b) => ms(b.tpot_ms?.p95) },
    ] },
    { group: "Server", columns: [
      ...(has((b) => b.accept_length) ? [{ label: "Accept", title: "Speculative decoding: accept length, tokens per step", show: (b: Bench) => b.accept_length?.toFixed(2) }] : []),
      ...(has((b) => b.perf_metrics?.cache_hit_pct) ? [{ label: "Cache", title: "Share of prompt tokens served from the prefix cache", show: (b: Bench) => pctText(b.perf_metrics?.cache_hit_pct) }] : []),
      { label: "KV peak", title: "Highest KV cache use during the wave", show: (b) => pctText(b.perf_metrics?.kv_usage_peak_pct) },
    ] },
  ];
}

const dash = <Box component="span" sx={{ color: "text.secondary" }}>—</Box>;
/** Numbers in columns: same-width digits, a line before each group, and the first column stays when it scrolls. */
const TABLE_SX = {
  fontVariantNumeric: "tabular-nums",
  "& td, & th": { whiteSpace: "nowrap", px: 0.75 },
  "& .first": { position: "sticky", left: 0, zIndex: 1, bgcolor: "background.paper", backgroundImage: "inherit" },
  "& .group": { borderLeft: 1, borderLeftColor: "divider" },
} as const;

function WaveTable({ benches, csv }: { benches: Bench[]; csv: (users: number) => string }) {
  const groups = waveColumns(benches);
  const anyCsv = benches.some((b) => b.has_csv);
  return (
    <TableContainer>
      <Table size="small" sx={{ ...TABLE_SX, "& td, & th": { ...TABLE_SX["& td, & th"], fontSize: FS.control }, "& th": { letterSpacing: 0, textTransform: "none" } }}>
        <TableHead>
          <TableRow sx={{ "& th": { borderBottom: 0, pb: 0, color: "text.secondary", fontSize: FS.small, fontWeight: 400 } }}>
            <TableCell className="first" />
            {groups.map((g) => <TableCell key={g.group} className="group" colSpan={g.columns.length}>{g.group}</TableCell>)}
            {anyCsv && <TableCell />}
          </TableRow>
          <TableRow>
            <TableCell className="first" align="right">Users</TableCell>
            {groups.map((g) => g.columns.map((c, i) => (
              <TableCell key={g.group + c.label} align="right" title={c.title} className={i ? undefined : "group"}>{c.label}</TableCell>)))}
            {anyCsv && <TableCell />}
          </TableRow>
        </TableHead>
        <TableBody>
          {benches.map((b) => {
            const waited = b.perf_metrics?.queue_peak ?? 0;
            const full = capped(b);
            return (
              <TableRow key={b.concurrency}>
                <TableCell className="first" align="right">{num(b.concurrency)}</TableCell>
                {groups.map((g) => g.columns.map((c, i) => {
                  const peak = c.label === "Peak run" || c.label === "Peak wait";
                  return (
                    <TableCell key={g.group + c.label} align="right" className={i ? undefined : "group"}
                      title={!peak || !waited ? undefined : full
                        ? `No reading shows all ${num(b.concurrency)} running at once; up to ${num(waited)} waited, so TTFT includes waiting${fullKv(b)}`
                        : `Up to ${num(waited)} waited at some point in this wave (normal while the first prompts are prefilled)`}
                      sx={peak && full ? { color: "warning.main", fontWeight: 700 } : c.bold ? { fontWeight: 700 } : undefined}>
                      {c.show(b) || dash}
                    </TableCell>
                  );
                }))}
                {anyCsv && <TableCell align="right">{b.has_csv
                  ? <Link href={csv(b.concurrency)} title={`AIPerf's own CSV of this wave (${usersText(b.concurrency)})`}>CSV</Link> : dash}</TableCell>}
              </TableRow>
            );
          })}
        </TableBody>
      </Table>
    </TableContainer>
  );
}

const anchor = (key: string) => `profile-${key}`;

/** All profiles at a glance: each one's fastest wave (the fewest users that reach the highest output speed). */
function Overview({ profiles }: { profiles: PerfProfileResult[] }) {
  const unit = useContext(Unit);
  return (
    <Card><CardContent>
      <ChartTitle title="At a glance" sub={`Each profile at its fastest wave: the highest output ${unit}. Click a profile for all its waves.`} />
      <TableContainer>
        <Table size="small" sx={TABLE_SX}>
          <TableHead>
            <TableRow>
              <TableCell>Profile</TableCell><TableCell>Tokens</TableCell>
              <TableCell align="right" title={PER_USER}>Tok/s per user (avg)</TableCell><TableCell align="right" title={LATENCY}>Latency (avg)</TableCell>
              <TableCell align="right">Waves</TableCell>
              <TableCell className="group" align="right">Output {unit}</TableCell><TableCell align="right">at users</TableCell>
              <TableCell align="right">TTFT p95</TableCell><TableCell align="right">TPOT p95</TableCell><TableCell align="right">Status</TableCell>
            </TableRow>
          </TableHead>
          <TableBody>
            {profiles.map((p) => {
              const best = p.benches.reduce<Bench | null>((a, b) =>
                (b.tps_per_gpu != null && (a?.tps_per_gpu == null || b.tps_per_gpu > a.tps_per_gpu) ? b : a), null);
              return (
                <TableRow key={p.key}>
                  <TableCell sx={{ "&&": { whiteSpace: "normal" }, minWidth: 130, overflowWrap: "anywhere" }}>
                    <Link component="button" type="button" sx={{ textAlign: "left", fontSize: "inherit" }}
                      onClick={() => document.getElementById(anchor(p.key))?.scrollIntoView({ behavior: "smooth" })}>{p.name}</Link>
                  </TableCell>
                  <TableCell>{tokens(p.isl)} → {tokens(p.osl)}</TableCell>
                  <TableCell align="right" sx={{ fontWeight: 700 }}>{perUser(best) || dash}</TableCell>
                  <TableCell align="right" sx={{ fontWeight: 700 }}>{dur(best?.latency_avg_ms) || dash}</TableCell>
                  <TableCell align="right">{p.benches.length} of {p.concurrencies.length}</TableCell>
                  <TableCell className="group" align="right" sx={{ fontWeight: 700 }}>{num(best?.tps_per_gpu) || dash}</TableCell>
                  <TableCell align="right">{num(best?.concurrency) || dash}</TableCell>
                  <TableCell align="right">{dur(best?.ttft_ms?.p95) || dash}</TableCell>
                  <TableCell align="right">{ms(best?.tpot_ms?.p95) || dash}</TableCell>
                  <TableCell align="right"><StatusChip status={p.status} /></TableCell>
                </TableRow>
              );
            })}
          </TableBody>
        </Table>
      </TableContainer>
    </CardContent></Card>
  );
}

function ProfileCard({ p, endpoint, jobId }: { p: PerfProfileResult; endpoint: boolean; jobId: number }) {
  return (
    <Card id={anchor(p.key)} sx={{ scrollMarginTop: 80 }}>
      <CardContent>
        <Stack direction={{ xs: "column", sm: "row" }} spacing={1} alignItems={{ sm: "center" }} sx={{ mb: 1 }}>
          <Box sx={{ flex: 1, minWidth: 0 }}>
            <Typography sx={{ fontWeight: 700 }}>
              {p.name} <Box component="span" sx={{ fontFamily: MONO, fontSize: FS.small, color: "text.secondary", fontWeight: 400 }}>{tokens(p.isl)} → {tokens(p.osl)} tokens</Box>
            </Typography>
            <Typography variant="caption" color="text.secondary">{shapeText(p.options)} · {loadText(p)}</Typography>
            {p.dataset && <Typography variant="caption" component="div" color={p.dataset.error ? "warning.main" : "text.secondary"}>
              {p.dataset.error
                ? <>Prompt file {p.dataset.name} not made ({p.dataset.error}); profile not measured</>
                : <>Prompt file <Box component="span" sx={{ fontFamily: MONO }}>{p.dataset.name}</Box>: {p.dataset.rows} requests,
                  {" "}{tokens(p.dataset.isl_mean ?? 0)} → {tokens(p.dataset.osl_mean ?? 0)} tokens on average ·
                  {" "}{p.dataset.tokens?.startsWith("words ") ? p.dataset.tokens : `counted with the ${p.dataset.tokens}`}</>}
            </Typography>}
          </Box>
          {p.trial_id && <Link component={RouterLink} to={`/trials/${p.trial_id}`} variant="body2">trial {p.trial_number}: {endpoint ? "charts" : "server log and live charts"}</Link>}
          <StatusChip status={p.status} />
        </Stack>
        {p.reason && <Alert severity={p.status === "fail" ? "error" : p.status === "pass" ? "info" : "warning"} sx={{ mb: 1 }}>{p.reason}</Alert>}
        {p.benches.length > 0 && <WaveTable benches={p.benches}
          csv={(users) => jobFiles.aiperfWave(jobId, p.key, users)} />}
        {p.timeline && p.timeline.points.length > 0 && <ProfileTimeline tl={p.timeline} />}
        {!p.benches.length && !p.reason && <Typography variant="body2" color="text.secondary">{p.status === "running" ? "Running now." : "Not run yet."}</Typography>}
      </CardContent>
    </Card>
  );
}

export function PerfResultsTab({ job }: { job: JobDetail }) {
  const { data, isLoading, error, dataUpdatedAt } = usePerfResults(job);
  if (isLoading) return <CircularProgress />;
  if (error || !data) return <Alert severity="error">{(error as Error)?.message ?? "No results"}</Alert>;
  const unit = tpsUnit(!data.endpoint || !!data.endpoint.gpus);
  return (
    <Unit.Provider value={unit}><Grid container spacing={2}>
      <Grid item xs={12}>
        <Stack direction="row" alignItems="center" spacing={1}>
          <Typography variant="body2" color="text.secondary" sx={{ flex: 1 }}>
            {ACTIVE.includes(job.status) ? "Measuring… " : ""}Each row is one wave: that many users at the same time, after its warm-up requests.
          </Typography>
          <Button size="small" href={jobFiles.perfSummary(job.id)} title="One row per wave, the main numbers">Summary CSV</Button>
          {data.profiles.some((p) => p.benches.some((b) => b.has_csv)) && (
            <Button size="small" variant="outlined" href={jobFiles.aiperf(job.id)}
              title="AIPerf's CSV: every metric with avg, min, max, sum, p1 to p99 and std, for every wave">Full AIPerf CSV</Button>)}
        </Stack>
      </Grid>
      {data.live && ACTIVE.includes(job.status) && <Grid item xs={12}><LiveNow live={data.live} endpoint={!!data.endpoint}
        offset={data.server_time ? Date.parse(data.server_time) - dataUpdatedAt : 0} /></Grid>}
      <Grid item xs={12}><Overview profiles={data.profiles} /></Grid>
      <Grid item xs={12} md={6}><ProfileChart profiles={data.profiles} k="per_user" title="Output speed per user (tok/s, average)" sub="higher is better, by number of users" /></Grid>
      <Grid item xs={12} md={6}><ProfileChart profiles={data.profiles} k="latency" title="Request latency (seconds, average)" sub="lower is better, by number of users" /></Grid>
      <Grid item xs={12} md={6}><ProfileChart profiles={data.profiles} k="tps_per_gpu" title={`Output throughput (${unit})`} sub="higher is better, by number of users" /></Grid>
      <Grid item xs={12} md={6}><ProfileChart profiles={data.profiles} k="input_tps_per_gpu" title={`Prefill throughput (prompt ${unit})`} sub="higher is better, by number of users" /></Grid>
      <Grid item xs={12} md={6}><ProfileChart profiles={data.profiles} k="ttft" title="Time to first token (TTFT, p95)" sub="ms, lower is better, by number of users" /></Grid>
      <Grid item xs={12} md={6}><ProfileChart profiles={data.profiles} k="tpot" title="Time per output token (TPOT, p95)" sub="ms, lower is better, by number of users" /></Grid>
      {data.profiles.map((p) => <Grid item xs={12} key={p.key}><ProfileCard p={p} endpoint={!!data.endpoint} jobId={job.id} /></Grid>)}
      {(data.notes ?? []).length > 0 && <Grid item xs={12}>
        <Card><CardContent>
          <Typography sx={{ fontWeight: 700, mb: 0.5 }}>About these numbers</Typography>
          <Box component="ul" sx={{ m: 0, pl: 2.5, color: "text.secondary", "& li": { mb: 0.5 } }}>
            {(data.notes ?? []).map((n, i) => <Typography component="li" variant="body2" key={i}>{n}</Typography>)}
          </Box>
        </CardContent></Card>
      </Grid>}
    </Grid></Unit.Provider>
  );
}

function EndpointCard({ ep }: { ep: PerfEndpoint }) {
  const rows: [string, string][] = [
    ["URL", ep.base_url],
    ["API key", ep.has_key ? "given (stored encrypted, not shown)" : "none"],
    ["Model", ep.model ?? "the first /v1/models lists"],
    ["API", ep.api === "chat" ? "/v1/chat/completions" : ep.api === "completions" ? "/v1/completions" : "auto"],
    ["Tokenizer", ep.tokenizer ?? "none: sized with the endpoint's count"],
    ["GPUs", ep.gpus ? String(ep.gpus) : "not given: numbers for the whole endpoint"],
    ...(ep.context_length ? [["Context length", ep.context_length.toLocaleString()] as [string, string]] : []),
    ["Metrics", ep.metrics_url ?? "<endpoint>/metrics"],
    ["Cache emptied before waves", ep.flush_cache ? "yes (/flush_cache)" : "no: each wave sends new prompts"],
  ];
  return (
    <Box sx={{ mb: 2 }}>
      <Typography sx={{ fontWeight: 700 }}>Deployed endpoint</Typography>
      <Typography variant="caption" color="text.secondary" component="div" sx={{ mb: 1 }}>
        Not started or stopped by Model Eval: the waves go from the services machine to it
      </Typography>
      <Box sx={{ display: "grid", gridTemplateColumns: "auto 1fr", gap: "6px 14px", alignItems: "baseline" }}>
        {rows.map(([k, v]) => (
          <Box key={k} sx={{ display: "contents" }}>
            <Typography variant="body2" color="text.secondary">{k}</Typography>
            <Typography variant="body2" sx={{ fontFamily: MONO, fontSize: FS.small, overflowWrap: "anywhere" }}>{v}</Typography>
          </Box>
        ))}
      </Box>
    </Box>
  );
}

export function PerfConfigTab({ job }: { job: JobDetail }) {
  const { data, isLoading } = usePerfResults(job);
  if (isLoading) return <CircularProgress />;
  return (
    <Grid container spacing={2}>
      <Grid item xs={12} md={6}>
        <Card sx={{ height: "100%" }}><CardContent>
          {data?.endpoint && <EndpointCard ep={data.endpoint} />}
          <Typography sx={{ fontWeight: 700 }}>{data?.endpoint ? "Measured" : "Configuration measured"}</Typography>
          <Typography variant="caption" color="text.secondary" component="div" sx={{ mb: 1 }}>
            {data?.source ? <>Best configuration of <Link component={RouterLink} to={`/jobs/${data.source.job_id}`}>job #{data.source.job_id}</Link> (trial {data.source.trial_number})</>
              : data?.config_source ?? "Chosen when the job starts"}
          </Typography>
          {data?.config ? (
            <Box sx={{ display: "grid", gridTemplateColumns: "auto 1fr", gap: "6px 14px", alignItems: "baseline" }}>
              {Object.entries(data.config).map(([k, v]) => (
                <Box key={k} sx={{ display: "contents" }}>
                  <Typography variant="body2" color="text.secondary">{k}</Typography>
                  <Typography variant="body2" sx={{ fontFamily: MONO, fontSize: FS.small, overflowWrap: "anywhere" }}>{typeof v === "object" ? JSON.stringify(v) : String(v)}</Typography>
                </Box>
              ))}
            </Box>
          ) : <Typography variant="body2" color="text.secondary">Not chosen yet.</Typography>}
          {data?.image && <Typography variant="body2" sx={{ mt: 1 }}>Image <Box component="code" sx={{ fontSize: FS.small }}>{data.image}</Box></Typography>}
        </CardContent></Card>
      </Grid>
      <Grid item xs={12} md={6}>
        <Card sx={{ height: "100%" }}><CardContent>
          <Typography sx={{ fontWeight: 700, mb: 1 }}>Checks</Typography>
          {data?.checklist.length ? (
            <Box component="ul" sx={{ m: 0, pl: 2.5, "& li": { mb: 0.5 } }}>
              {data.checklist.map((c, i) => <Typography component="li" variant="body2" key={i}>{c}</Typography>)}
            </Box>
          ) : <Typography variant="body2" color="text.secondary">Not run yet.</Typography>}
        </CardContent></Card>
      </Grid>
    </Grid>
  );
}

===== FILE: src/ModelEval/pages/Perf/PerfSubmitForm.tsx =====
// Submit an AI Perf job: one serving configuration (your Docker command, else the cookbook / template start)
// measured on long-context workload profiles. To measure a model-eval job's best configuration, use
// "Start AI Perf" on that job's page instead.
import { useState } from "react";
import { useNavigate, useSearchParams } from "../../router";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { Alert, Box, Button, FormControlLabel, Grid, MenuItem, Stack, Switch, TextField, ToggleButton, ToggleButtonGroup,
  Typography } from "../../ui/compat";
import { perfApi } from "../../api/endpoints/perf";
import { serversApi } from "../../api/endpoints/servers";
import ProfilePicker from "./ProfilePicker";
import { FS, MONO as CODE_FACE } from "../../theme/theme";

const MONO = { fontFamily: CODE_FACE, fontSize: FS.small };
const MONO_INPUT = { ...MONO, "& input": { height: `${FS.title * 1.4375}px` },   // as tall as the other fields
  "& .MuiSelect-select.MuiInputBase-input": { minHeight: `${FS.title * 1.4375}px`, lineHeight: `${FS.title * 1.4375}px` } };
const isAbs = (p: string) => p.startsWith("/") && !p.split("/").includes("..");

const isUrl = (u: string) => /^https?:\/\/[A-Za-z0-9.\-[\]:]+(\/[A-Za-z0-9._~%/-]*)?$/.test(u.trim());

export default function PerfSubmitForm({ onWhere }: { onWhere?: (w: "ours" | "endpoint") => void }) {
  const [where, setWhereState] = useState<"ours" | "endpoint">("ours");
  const setWhere = (w: "ours" | "endpoint") => { setWhereState(w); onWhere?.(w); };
  return (
    <Box>
      <Stack direction="row" spacing={2} alignItems="center" sx={{ mb: 2 }}>
        <Typography sx={{ fontSize: FS.title, fontWeight: 700 }}>Where the model runs</Typography>
        <ToggleButtonGroup exclusive size="small" value={where} aria-label="Where the model runs" onChange={(_, v) => v && setWhere(v)}>
          <ToggleButton value="ours">On our GPU server</ToggleButton>
          <ToggleButton value="endpoint">Already deployed (endpoint)</ToggleButton>
        </ToggleButtonGroup>
      </Stack>
      {where === "ours" ? <OurServerForm /> : <EndpointForm />}
    </Box>
  );
}

// AI Perf on a model already deployed anywhere the services machine can reach: only the URL is needed
function EndpointForm() {
  const navigate = useNavigate();
  const qc = useQueryClient();
  const [url, setUrl] = useState("");
  const [key, setKey] = useState("");
  const [model, setModel] = useState("");
  const [name, setName] = useState("");
  const [api, setApi] = useState("auto");
  const [tokenizer, setTokenizer] = useState("");
  const [gpus, setGpus] = useState("");
  const [ctx, setCtx] = useState("");
  const [metrics, setMetrics] = useState("");
  const [flush, setFlush] = useState(false);
  const [priority, setPriority] = useState("0");
  const [profiles, setProfiles] = useState<string[]>(["long", "longer", "extreme"]);
  const [tried, setTried] = useState(false);
  const num = (v: string) => (v.trim() ? Number(v) : null);
  const errors = {
    url: !url.trim() ? "Enter the endpoint's URL" : !isUrl(url) ? "A URL like http://10.0.0.5:30000 or https://llm.example.com/v1" : undefined,
    tokenizer: tokenizer.trim() && !/^[\w.-]+\/[\w.-]+$/.test(tokenizer.trim()) ? "A Hugging Face id like Qwen/Qwen3-8B" : undefined,
    gpus: gpus.trim() && !(Number.isInteger(Number(gpus)) && Number(gpus) >= 1) ? "A whole number, 1 or more" : undefined,
    ctx: ctx.trim() && !(Number.isInteger(Number(ctx)) && Number(ctx) >= 256) ? "Tokens, 256 or more" : undefined,
    metrics: metrics.trim() && !isUrl(metrics) ? "A URL like http://10.0.0.5:30000/metrics" : undefined,
    profiles: profiles.length ? undefined : "Choose at least one profile",
  };
  const ok = Object.values(errors).every((e) => !e);
  const submit = useMutation({
    mutationFn: () => perfApi.createEndpointJob({
      base_url: url.trim(), api_key: key || null, model: model.trim() || null, name: name.trim() || null, api,
      tokenizer: tokenizer.trim() || null, gpus: num(gpus), context_length: num(ctx), metrics_url: metrics.trim() || null,
      flush_cache: flush, profiles, priority: Number(priority),
    }),
    onSuccess: (job) => { qc.invalidateQueries({ queryKey: ["jobs"] }); navigate(`/jobs/${job.id}`); },
  });
  const show = (k: keyof typeof errors) => (tried ? errors[k] : undefined);
  return (
    <Box>
      <Alert severity="info" sx={{ mb: 2 }}>
        Measures a model that is already serving (SGLang, vLLM or any OpenAI-compatible API): the waves go from the
        services machine to its URL. Nothing is started or stopped and no GPU server of ours is used. Only the URL is
        needed; everything else is found from the endpoint or left out.
      </Alert>
      <Section title="Endpoint">
        <Grid container columnSpacing={2} rowSpacing={2}>
          <Grid item xs={12} md={8}>
            <TextField label="Endpoint URL *" value={url} onChange={(e) => setUrl(e.target.value)} error={!!show("url")}
              helperText={show("url") ?? "Its root or …/v1: /v1/models and /v1/completions (or chat) are used"}
              InputProps={{ sx: MONO_INPUT }} placeholder="http://10.0.0.5:30000" />
          </Grid>
          <Grid item xs={12} md={4}>
            <TextField label="API key" type="password" value={key} onChange={(e) => setKey(e.target.value)} autoComplete="new-password"
              helperText="Optional · stored encrypted" />
          </Grid>
          <Grid item xs={12} md={4}>
            <TextField label="Model" value={model} onChange={(e) => setModel(e.target.value)} InputProps={{ sx: MONO_INPUT }}
              helperText="Optional: the first /v1/models lists" />
          </Grid>
          <Grid item xs={12} md={4}>
            <TextField label="Name in the job list" value={name} onChange={(e) => setName(e.target.value)}
              helperText="Optional: the model, else the host" />
          </Grid>
          <Grid item xs={12} md={4}>
            <TextField select label="API" value={api} onChange={(e) => setApi(e.target.value)}
              helperText="Auto: completions, else chat">
              <MenuItem value="auto">Auto</MenuItem>
              <MenuItem value="completions">/v1/completions</MenuItem>
              <MenuItem value="chat">/v1/chat/completions</MenuItem>
            </TextField>
          </Grid>
        </Grid>
      </Section>
      <Section title="Optional details" sub="better numbers when given; found or left out when not">
        <Grid container columnSpacing={2} rowSpacing={2}>
          <Grid item xs={12} md={4}>
            <TextField label="Tokenizer (HF id)" value={tokenizer} onChange={(e) => setTokenizer(e.target.value)}
              error={!!show("tokenizer")} InputProps={{ sx: MONO_INPUT }} placeholder="Qwen/Qwen3-8B"
              helperText={show("tokenizer") ?? "Exact prompt lengths. Required if the endpoint sends no token counts"} />
          </Grid>
          <Grid item xs={12} md={4}>
            <TextField label="GPUs behind it" value={gpus} onChange={(e) => setGpus(e.target.value)} error={!!show("gpus")}
              helperText={show("gpus") ?? "For per-GPU numbers; else for the whole endpoint"} inputProps={{ inputMode: "numeric" }} />
          </Grid>
          <Grid item xs={12} md={4}>
            <TextField label="Context length (tokens)" value={ctx} onChange={(e) => setCtx(e.target.value)} error={!!show("ctx")}
              helperText={show("ctx") ?? "Longer profiles are skipped; else as the endpoint says"} inputProps={{ inputMode: "numeric" }} />
          </Grid>
          <Grid item xs={12} md={8}>
            <TextField label="Metrics URL" value={metrics} onChange={(e) => setMetrics(e.target.value)} error={!!show("metrics")}
              InputProps={{ sx: MONO_INPUT }} helperText={show("metrics") ?? "Live running / waiting requests and KV cache; default <endpoint>/metrics"} />
          </Grid>
          <Grid item xs={12} md={4}>
            <FormControlLabel control={<Switch size="small" checked={flush} onChange={(e) => setFlush(e.target.checked)} />}
              label={<Typography variant="body2">Empty its cache before each wave</Typography>} />
            <Typography variant="caption" color="text.secondary" component="div">
              SGLang /flush_cache: only on an endpoint nobody else uses. Off: each wave sends new prompts instead
            </Typography>
          </Grid>
        </Grid>
      </Section>
      <Section title="Workload profiles" sub="each runs its waves of users against the endpoint">
        <ProfilePicker selected={profiles} onChange={setProfiles} />
        {show("profiles") && <Alert severity="error" sx={{ mt: 1 }}>{errors.profiles}</Alert>}
      </Section>
      <Section title="Queue">
        <TextField select label="Priority" value={priority} onChange={(e) => setPriority(e.target.value)} sx={{ maxWidth: 260 }}
          helperText="Runs beside GPU jobs; one job per endpoint at a time">
          {[0, 1, 2, 3, 5, 10].map((p) => <MenuItem key={p} value={String(p)}>{p === 0 ? "Normal (0)" : p}</MenuItem>)}
        </TextField>
      </Section>
      <Box sx={{ pt: 2, borderTop: 1, borderColor: "divider" }}>
        {tried && !ok && <Alert severity="error" sx={{ mb: 2 }}>Please fix the highlighted fields.</Alert>}
        {submit.isError && <Alert severity="error" sx={{ mb: 2 }}>{(submit.error as Error).message}</Alert>}
        <Stack direction="row" spacing={1} justifyContent="flex-end">
          <Button onClick={() => navigate("/jobs")}>Cancel</Button>
          <Button variant="contained" disabled={submit.isPending} onClick={() => { setTried(true); if (ok) submit.mutate(); }}>
            {submit.isPending ? "Submitting…" : `Submit AI Perf on the endpoint (${profiles.length} profile${profiles.length === 1 ? "" : "s"})`}
          </Button>
        </Stack>
      </Box>
    </Box>
  );
}

function OurServerForm() {
  const navigate = useNavigate();
  const qc = useQueryClient();
  const { data: servers } = useQuery({ queryKey: ["servers"], queryFn: () => serversApi.list() });
  const target = servers?.find((s) => s.enabled && s.role === "test");
  const images = (target?.last_check?.images ?? []).filter((i) => i.sglang).map((i) => i.tag);
  const [params] = useSearchParams();
  const [name, setName] = useState(params.get("model_name") ?? "");
  const [path, setPath] = useState(params.get("model_path") ?? "");
  const [image, setImage] = useState("");
  const [command, setCommand] = useState("");
  const [priority, setPriority] = useState("0");
  const [profiles, setProfiles] = useState<string[]>(["long", "longer", "extreme"]);
  const [tried, setTried] = useState(false);
  const errors = {
    name: name.trim() ? undefined : "Enter a model name",
    path: !path.trim() ? "Enter the model folder on the GPU server" : !isAbs(path.trim()) ? "Use an absolute path, e.g. /data/models/my-model" : undefined,
    profiles: profiles.length ? undefined : "Choose at least one profile",
  };
  const ok = Object.values(errors).every((e) => !e);
  const submit = useMutation({
    mutationFn: () => perfApi.createJob({
      model_name: name.trim(), model_path: path.trim(), image: image || null, docker_command: command.trim() || null,
      profiles, priority: Number(priority),
    }),
    onSuccess: (job) => { qc.invalidateQueries({ queryKey: ["jobs"] }); navigate(`/jobs/${job.id}`); },
  });
  const show = (k: keyof typeof errors) => (tried ? errors[k] : undefined);

  return (
    <Box>
      <Alert severity="info" sx={{ mb: 2 }}>
        AI Perf measures one serving configuration on long-context workloads: no accuracy check and no search. To
        measure the best configuration a model eval found, open that job and use <b>Start AI Perf</b>.
      </Alert>
      <Section title="Model">
        <Grid container columnSpacing={2} rowSpacing={2}>
          <Grid item xs={12}>
            <TextField label="Model name *" value={name} onChange={(e) => setName(e.target.value)} error={!!show("name")}
              helperText={show("name") ?? " "} placeholder="e.g. qwen3-235b-a22b-instruct" />
          </Grid>
          <Grid item xs={12}>
            <TextField label="Model folder *" value={path} onChange={(e) => setPath(e.target.value)} error={!!show("path")}
              helperText={show("path") ?? "config.json, tokenizer and safetensors on the GPU server"} InputProps={{ sx: MONO_INPUT }}
              placeholder="/data/models/my-model" />
          </Grid>
        </Grid>
      </Section>
      <Section title="Serving" sub="empty = the setup that last worked for this model, else the SGLang cookbook">
        <Grid container columnSpacing={2} rowSpacing={2}>
          <Grid item xs={12}>
            <TextField select label="SGLang image" value={image} onChange={(e) => setImage(e.target.value)} helperText=" "
              SelectProps={{ displayEmpty: true }} InputLabelProps={{ shrink: true }} InputProps={{ sx: MONO_INPUT }}>
              <MenuItem value="" sx={MONO}>{command.trim() ? "from your Docker command" : `${target?.default_image ?? "server default"} (default)`}</MenuItem>
              {images.filter((i) => i !== target?.default_image).map((i) => <MenuItem key={i} value={i} sx={MONO}>{i}</MenuItem>)}
            </TextField>
          </Grid>
          <Grid item xs={12}>
            <TextField label="Docker command" value={command} onChange={(e) => setCommand(e.target.value)} multiline minRows={3}
              InputProps={{ sx: MONO }} placeholder="docker run … python3 -m sglang.launch_server --model-path … --tp 8 …"
              helperText="The configuration measured, used as written. A --context-length too short for a profile is raised to fit it." />
          </Grid>
        </Grid>
      </Section>
      <Section title="Workload profiles" sub="each runs its waves of users on the same server">
        <ProfilePicker selected={profiles} onChange={setProfiles} />
        {show("profiles") && <Alert severity="error" sx={{ mt: 1 }}>{errors.profiles}</Alert>}
      </Section>
      <Section title="Queue">
        <TextField select label="Priority" value={priority} onChange={(e) => setPriority(e.target.value)} sx={{ maxWidth: 260 }}
          helperText="Higher runs first among waiting jobs">
          {[0, 1, 2, 3, 5, 10].map((p) => <MenuItem key={p} value={String(p)}>{p === 0 ? "Normal (0)" : p}</MenuItem>)}
        </TextField>
      </Section>
      <Box sx={{ pt: 2, borderTop: 1, borderColor: "divider" }}>
        {tried && !ok && <Alert severity="error" sx={{ mb: 2 }}>Please fix the highlighted fields.</Alert>}
        {submit.isError && <Alert severity="error" sx={{ mb: 2 }}>{(submit.error as Error).message}</Alert>}
        <Stack direction="row" spacing={1} justifyContent="flex-end">
          <Button onClick={() => navigate("/jobs")}>Cancel</Button>
          <Button variant="contained" disabled={submit.isPending} onClick={() => { setTried(true); if (ok) submit.mutate(); }}>
            {submit.isPending ? "Submitting…" : `Submit AI Perf (${profiles.length} profile${profiles.length === 1 ? "" : "s"})`}
          </Button>
        </Stack>
      </Box>
    </Box>
  );
}

function Section({ title, sub, children }: { title: string; sub?: string; children: React.ReactNode }) {
  return (
    <Box component="section" sx={{ py: 2.5, borderTop: 1, borderColor: "divider", "&:first-of-type": { borderTop: 0, pt: 1 } }}>
      <Stack direction="row" spacing={1.5} alignItems="baseline" sx={{ mb: 1.75 }}>
        <Typography sx={{ fontSize: FS.title, fontWeight: 700 }}>{title}</Typography>
        {sub && <Typography variant="body2" color="text.secondary">{sub}</Typography>}
      </Stack>
      {children}
    </Box>
  );
}

===== FILE: src/ModelEval/pages/Perf/ProfilePicker.tsx =====
// AI Perf workload profiles: pick the ones a job runs, add your own (by hand, as a copy of another, or generated
// for several input lengths with and without prefix reuse), each with its load: waves of users, requests per user,
// warm-up requests and a cooldown between waves.
import { useState, type ReactNode } from "react";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import {
  Alert, Box, Button, Checkbox, Chip, CircularProgress, Dialog, DialogActions, DialogContent, DialogTitle,
  FormControlLabel, Grid, IconButton, InputAdornment, Stack, Table, TableBody, TableCell, TableContainer, TableHead,
  TableRow, TextField, ToggleButton, ToggleButtonGroup, Tooltip, Typography,
} from "../../ui/compat";
import { ContentCopy as ContentCopyIcon, DeleteOutline as DeleteOutlineIcon, FileDownloadOutlined as DownloadIcon } from "../../ui/compat-icons";
import { datasetUrl, perfApi } from "../../api/endpoints/perf";
import { DEFAULT_OPTIONS, datasetName, loadLines, shapeText, tokens, type PerfProfile, type ProfileOptions } from "../../api/perf";
import { FS, MONO as CODE_FACE } from "../../theme/theme";
import { usersText } from "../../utils/format";

const MONO = { fontFamily: CODE_FACE, fontSize: FS.small };
const MONO_INPUT = { ...MONO, "& input": { height: `${FS.title * 1.4375}px` } };   // as tall as the other fields

/** The waves on one line, how each is sent under it (no four-line wrap in a narrow column). */
function LoadCell({ p }: { p: { concurrencies: number[]; options: Partial<ProfileOptions> } }) {
  const [users, rest] = loadLines(p);
  return (<>
    <Box component="div">{users}</Box>
    <Box component="div" sx={{ color: "text.secondary", fontSize: FS.small }}>{rest}</Box>
  </>);
}

export function useProfiles() {
  return useQuery({ queryKey: ["perf-profiles"], queryFn: () => perfApi.profiles() });
}

/** "32k" → 32768, "128K" → 131072, "2,000" → 2000; NaN when not a whole number. */
export function parseTokens(text: string): number {
  const t = text.trim().toLowerCase().replace(/,/g, "");
  const m = /^(\d+(?:\.\d+)?)(k)?$/.exec(t);
  if (!m) return NaN;
  const n = Number(m[1]) * (m[2] ? 1024 : 1);
  return Number.isInteger(n) ? n : NaN;
}

/** "10, 20, 40" → [10, 20, 40]; null when any part is not a user count. */
export function parseUsers(text: string): number[] | null {
  const parts = text.split(/[\s,→>]+/).filter(Boolean);
  if (!parts.length) return null;
  const n = parts.map(Number);
  return n.every((x) => Number.isInteger(x) && x >= 1 && x <= 4096) ? [...new Set(n)].sort((a, b) => a - b) : null;
}

function Field({ label, value, onChange, error, hint, unit, width, mono }: {
  label: string; value: string; onChange: (v: string) => void; error?: string; hint?: ReactNode; unit?: string;
  width?: number | string; mono?: boolean;
}) {
  return (
    <TextField label={label} value={value} onChange={(e) => onChange(e.target.value)} error={!!error}
      helperText={error ?? hint ?? " "} sx={width ? { width } : undefined} fullWidth={!width}
      InputProps={{ ...(unit ? { endAdornment: <InputAdornment position="end">{unit}</InputAdornment> } : {}),
        ...(mono ? { sx: MONO_INPUT } : {}) }} />
  );
}

// ---------------------------------------------------------------- the load (shared by both dialogs)

interface LoadForm { requests_per_user: string; min_requests: string; warmup_requests: string; cooldown_s: string }
const loadForm = (o: Partial<ProfileOptions>): LoadForm => ({
  requests_per_user: String(o.requests_per_user ?? DEFAULT_OPTIONS.requests_per_user),
  min_requests: String(o.min_requests ?? DEFAULT_OPTIONS.min_requests),
  warmup_requests: String(o.warmup_requests ?? DEFAULT_OPTIONS.warmup_requests),
  cooldown_s: String(o.cooldown_s ?? DEFAULT_OPTIONS.cooldown_s),
});
const LOAD_LIMITS: Record<keyof LoadForm, [number, number]> = {
  requests_per_user: [1, 64], min_requests: [1, 1024], warmup_requests: [0, 16], cooldown_s: [0, 600],
};
function loadErrors(l: LoadForm): Partial<Record<keyof LoadForm, string>> {
  const e: Partial<Record<keyof LoadForm, string>> = {};
  for (const [k, [lo, hi]] of Object.entries(LOAD_LIMITS) as [keyof LoadForm, [number, number]][]) {
    const n = Number(l[k]);
    if (!l[k].trim() || !Number.isInteger(n) || n < lo || n > hi) e[k] = `${lo} to ${hi}`;
  }
  return e;
}
const loadValues = (l: LoadForm) => ({
  requests_per_user: Number(l.requests_per_user), min_requests: Number(l.min_requests),
  warmup_requests: Number(l.warmup_requests), cooldown_s: Number(l.cooldown_s),
});

function LoadFields({ users, setUsers, usersError, load, setLoad, errors }: {
  users: string; setUsers: (v: string) => void; usersError?: string; load: LoadForm; setLoad: (l: LoadForm) => void;
  errors: Partial<Record<keyof LoadForm, string>>;
}) {
  const waves = parseUsers(users);
  const per = Number(load.requests_per_user), min = Number(load.min_requests);
  const preview = waves && per > 0 && min > 0
    ? "Sends " + waves.map((c) => `${usersText(c)}, ${Math.max(min, per * c)} requests`).join("; then ")
    : "";
  return (
    <Box sx={{ p: 1.5, mt: 0.5, border: 1, borderColor: "divider", borderRadius: 1 }}>
      <Typography variant="body2" sx={{ fontWeight: 700, fontSize: FS.body, mb: 1.5 }}>Load</Typography>
      <Grid container columnSpacing={2} rowSpacing={1.75}>
        <Grid item xs={12}>
          <Field label="Waves: users at the same time *" value={users} onChange={setUsers} error={usersError} mono
            hint="One wave per number, smallest first, e.g. 10, 20, 40" />
        </Grid>
        <Grid item xs={6}><Field label="Requests per user" value={load.requests_per_user} error={errors.requests_per_user}
          onChange={(v) => setLoad({ ...load, requests_per_user: v })} hint="in each wave" /></Grid>
        <Grid item xs={6}><Field label="At least" value={load.min_requests} error={errors.min_requests} unit="req"
          onChange={(v) => setLoad({ ...load, min_requests: v })} hint="per wave" /></Grid>
        <Grid item xs={6}><Field label="Warm-up requests" value={load.warmup_requests} error={errors.warmup_requests}
          onChange={(v) => setLoad({ ...load, warmup_requests: v })} hint="before each wave, not measured" /></Grid>
        <Grid item xs={6}><Field label="Cooldown" value={load.cooldown_s} error={errors.cooldown_s} unit="s"
          onChange={(v) => setLoad({ ...load, cooldown_s: v })} hint="between waves" /></Grid>
      </Grid>
      {preview && <Typography variant="caption" color="text.secondary" component="div">{preview}</Typography>}
    </Box>
  );
}

// ---------------------------------------------------------------- one profile by hand

function ProfileDialog({ start, onClose }: { start: PerfProfile | null; onClose: (saved?: PerfProfile) => void }) {
  const qc = useQueryClient();
  const o = { ...DEFAULT_OPTIONS, ...(start?.options ?? {}) };
  const [name, setName] = useState(start ? `${start.name} (custom)` : "");
  const [isl, setIsl] = useState(start ? tokens(start.isl) : "");
  const [osl, setOsl] = useState(start ? tokens(start.osl) : "");
  const [users, setUsers] = useState(start ? start.concurrencies.join(", ") : "10, 20, 40");
  const [prefix, setPrefix] = useState(String(o.prefix_pct));
  const [spread, setSpread] = useState(String(Math.round(o.range_ratio * 100)));
  const [load, setLoad] = useState<LoadForm>(loadForm(o));
  const [tried, setTried] = useState(false);
  const e: Record<string, string | undefined> = {
    name: name.trim() ? undefined : "Enter a name",
    isl: parseTokens(isl) >= 1 && parseTokens(isl) <= 1048576 ? undefined : "Whole tokens, e.g. 32k or 2000",
    osl: parseTokens(osl) >= 1 && parseTokens(osl) <= 131072 ? undefined : "Whole tokens, e.g. 4k or 300",
    users: parseUsers(users) ? undefined : "User counts from 1 to 4,096, e.g. 10, 20, 40",
    prefix: Number.isInteger(Number(prefix)) && Number(prefix) >= 0 && Number(prefix) <= 95 ? undefined : "0 to 95",
    spread: Number.isInteger(Number(spread)) && Number(spread) >= 5 && Number(spread) <= 100 ? undefined : "5 to 100",
  };
  const le = loadErrors(load);
  const ok = Object.values(e).every((x) => !x) && !Object.keys(le).length;
  const save = useMutation({
    mutationFn: () => perfApi.createProfile({
      name: name.trim(), isl: parseTokens(isl), osl: parseTokens(osl), concurrencies: parseUsers(users),
      options: { prefix_pct: Number(prefix), range_ratio: Number(spread) / 100, ...loadValues(load) },
    }),
    onSuccess: (p) => { qc.invalidateQueries({ queryKey: ["perf-profiles"] }); onClose(p); },
  });
  const show = (k: string) => (tried ? e[k] : undefined);
  return (
    <Dialog open onClose={() => onClose()} maxWidth="sm" fullWidth>
      <DialogTitle>{start ? `New profile from ${start.name}` : "Add a profile"}</DialogTitle>
      <DialogContent>
        <Grid container columnSpacing={2} rowSpacing={1.75} sx={{ pt: 1 }}>
          <Grid item xs={12}><Field label="Name *" value={name} onChange={setName} error={show("name")} /></Grid>
          <Grid item xs={6}><Field label="Input length (ISL) *" value={isl} onChange={setIsl} error={show("isl")} unit="tokens" mono hint="32k = 32,768" /></Grid>
          <Grid item xs={6}><Field label="Output length (OSL) *" value={osl} onChange={setOsl} error={show("osl")} unit="tokens" mono /></Grid>
          <Grid item xs={6}><Field label="Shared prefix" value={prefix} onChange={setPrefix} error={show("prefix")} unit="%"
            hint="0 = unique prompts, every token prefilled" /></Grid>
          <Grid item xs={6}><Field label="Shortest request" value={spread} onChange={setSpread} error={show("spread")} unit="% of length"
            hint="100 = fixed lengths" /></Grid>
          <Grid item xs={12}><LoadFields users={users} setUsers={setUsers} usersError={show("users")} load={load} setLoad={setLoad}
            errors={tried ? le : {}} /></Grid>
        </Grid>
        {save.isError && <Alert severity="error" sx={{ mt: 2 }}>{(save.error as Error).message}</Alert>}
      </DialogContent>
      <DialogActions>
        <Button onClick={() => onClose()}>Cancel</Button>
        <Button variant="contained" disabled={save.isPending} onClick={() => { setTried(true); if (ok) save.mutate(); }}>
          {save.isPending ? "Saving…" : "Save profile"}
        </Button>
      </DialogActions>
    </Dialog>
  );
}

// ---------------------------------------------------------------- the generator

function GenerateDialog({ onClose }: { onClose: (saved?: PerfProfile[]) => void }) {
  const qc = useQueryClient();
  const [isls, setIsls] = useState("32k, 64k, 128k");
  const [answer, setAnswer] = useState<"ratio" | "fixed">("ratio");
  const [ratio, setRatio] = useState("8");
  const [osl, setOsl] = useState("4k");
  const [users, setUsers] = useState("10, 20, 40");
  const [noPrefix, setNoPrefix] = useState(true);
  const [withPrefix, setWithPrefix] = useState(false);   // without prefix by default
  const [prefix, setPrefix] = useState("50");
  const [fixed, setFixed] = useState(true);
  const [varied, setVaried] = useState(false);
  const [spread, setSpread] = useState("50");
  const [namePrefix, setNamePrefix] = useState("");
  const [load, setLoad] = useState<LoadForm>(loadForm({}));
  const [preview, setPreview] = useState<PerfProfile[] | null>(null);
  const [tried, setTried] = useState(false);

  const islList = isls.split(/[\s,]+/).filter(Boolean).map(parseTokens);
  const e: Record<string, string | undefined> = {
    isls: islList.length && islList.every((n) => n >= 1 && n <= 1048576) ? undefined : "Lengths in tokens, e.g. 32k, 64k, 128k",
    ratio: answer === "ratio" && !(Number(ratio) >= 0.25 && Number(ratio) <= 1000) ? "e.g. 8 (answer = input ÷ 8)" : undefined,
    osl: answer === "fixed" && !(parseTokens(osl) >= 1 && parseTokens(osl) <= 131072) ? "Whole tokens, e.g. 4k" : undefined,
    users: parseUsers(users) ? undefined : "User counts, e.g. 10, 20, 40",
    prefix: withPrefix && !(Number.isInteger(Number(prefix)) && Number(prefix) >= 1 && Number(prefix) <= 95) ? "1 to 95" : undefined,
    spread: varied && !(Number.isInteger(Number(spread)) && Number(spread) >= 5 && Number(spread) < 100) ? "5 to 99" : undefined,
    variants: (noPrefix || withPrefix) && (fixed || varied) ? undefined : "Tick at least one of each",
  };
  const le = loadErrors(load);
  const ok = Object.values(e).every((x) => !x) && !Object.keys(le).length;
  const body = (save: boolean) => ({
    isls: islList, ...(answer === "ratio" ? { osl_ratio: 1 / Number(ratio) } : { osl: parseTokens(osl) }),
    concurrencies: parseUsers(users),
    prefix_pcts: [...(noPrefix ? [0] : []), ...(withPrefix ? [Number(prefix)] : [])],
    range_ratios: [...(fixed ? [1] : []), ...(varied ? [Number(spread) / 100] : [])],
    name_prefix: namePrefix.trim(), ...loadValues(load), save,
  });
  const run = useMutation({
    mutationFn: (save: boolean) => perfApi.generateProfiles(body(save)),
    onSuccess: (r, save) => {
      if (save) { qc.invalidateQueries({ queryKey: ["perf-profiles"] }); onClose(r.profiles.filter((p) => !p.exists)); }
      else setPreview(r.profiles);
    },
  });
  const go = (save: boolean) => { setTried(true); if (ok) run.mutate(save); };
  const show = (k: string) => (tried ? e[k] : undefined);
  const count = islList.length * ((noPrefix ? 1 : 0) + (withPrefix ? 1 : 0)) * ((fixed ? 1 : 0) + (varied ? 1 : 0));

  return (
    <Dialog open onClose={() => onClose()} maxWidth="md" fullWidth>
      <DialogTitle>Generate profiles</DialogTitle>
      <DialogContent>
        <Typography variant="body2" color="text.secondary" sx={{ mb: 2 }}>
          One profile for every input length × prefix choice × length choice, all with the same load.
        </Typography>
        <Grid container columnSpacing={2} rowSpacing={1.75} sx={{ pt: 1 }}>
          <Grid item xs={12} sm={6}><Field label="Input lengths (ISL) *" value={isls} onChange={(v) => { setIsls(v); setPreview(null); }}
            error={show("isls")} mono hint="Comma separated; 32k = 32,768 tokens" /></Grid>
          <Grid item xs={12} sm={6}>
            <Stack direction="row" spacing={1} alignItems="flex-start">
              <ToggleButtonGroup size="small" exclusive value={answer} onChange={(_, v) => v && setAnswer(v)} sx={{ mt: 1, flexShrink: 0, "& .MuiToggleButton-root": { whiteSpace: "nowrap" } }}>
                <ToggleButton value="ratio" sx={{ textTransform: "none" }}>ISL ÷</ToggleButton>
                <ToggleButton value="fixed" sx={{ textTransform: "none" }}>fixed</ToggleButton>
              </ToggleButtonGroup>
              {answer === "ratio"
                ? <Field label="Output = input ÷" value={ratio} onChange={setRatio} error={show("ratio")} hint="8: 32k → 4k, 128k → 16k" />
                : <Field label="Output length (OSL)" value={osl} onChange={setOsl} error={show("osl")} unit="tokens" mono />}
            </Stack>
          </Grid>
          <Grid item xs={12} sm={6}>
            <Typography variant="caption" color="text.secondary">Prefix reuse (prefix cache)</Typography>
            <Stack>
              <FormControlLabel control={<Checkbox size="small" checked={noPrefix} onChange={(_, v) => setNoPrefix(v)} />}
                label="Without: unique prompts, cold prefill" />
              <Stack direction="row" alignItems="center" spacing={1}>
                <FormControlLabel sx={{ mr: 0 }} control={<Checkbox size="small" checked={withPrefix} onChange={(_, v) => setWithPrefix(v)} />} label="With" />
                <TextField size="small" value={prefix} onChange={(ev) => setPrefix(ev.target.value)} disabled={!withPrefix}
                  error={!!show("prefix")} sx={{ width: 150 }} InputProps={{ endAdornment: <InputAdornment position="end">% shared</InputAdornment> }} />
              </Stack>
            </Stack>
          </Grid>
          <Grid item xs={12} sm={6}>
            <Typography variant="caption" color="text.secondary">Request lengths</Typography>
            <Stack>
              <FormControlLabel control={<Checkbox size="small" checked={fixed} onChange={(_, v) => setFixed(v)} />} label="Fixed: every request exactly ISL / OSL" />
              <Stack direction="row" alignItems="center" spacing={1}>
                <FormControlLabel sx={{ mr: 0 }} control={<Checkbox size="small" checked={varied} onChange={(_, v) => setVaried(v)} />} label="Varied from" />
                <TextField size="small" value={spread} onChange={(ev) => setSpread(ev.target.value)} disabled={!varied}
                  error={!!show("spread")} sx={{ width: 160 }} InputProps={{ endAdornment: <InputAdornment position="end">% to 100%</InputAdornment> }} />
              </Stack>
            </Stack>
          </Grid>
          {show("variants") && <Grid item xs={12}><Alert severity="error">{e.variants}</Alert></Grid>}
          <Grid item xs={12} sx={{ mt: 1 }}><LoadFields users={users} setUsers={setUsers} usersError={show("users")} load={load}
            setLoad={setLoad} errors={tried ? le : {}} /></Grid>
          <Grid item xs={12} sm={6} sx={{ mt: 2 }}><Field label="Name prefix" value={namePrefix} onChange={setNamePrefix} hint="optional, e.g. RAG" /></Grid>
        </Grid>
        {preview && (
          <TableContainer sx={{ mt: 1 }}>
            <Table size="small">
              <TableHead><TableRow><TableCell>Profile</TableCell><TableCell>ISL → OSL</TableCell><TableCell>Prompts</TableCell><TableCell>Load</TableCell><TableCell /></TableRow></TableHead>
              <TableBody>
                {preview.map((p) => (
                  <TableRow key={p.key}>
                    <TableCell>{p.name}<Typography variant="caption" color="text.secondary" component="div" sx={MONO}>{p.key}</Typography></TableCell>
                    <TableCell sx={MONO}>{tokens(p.isl)} → {tokens(p.osl)}</TableCell>
                    <TableCell>{shapeText(p.options)}</TableCell>
                    <TableCell><LoadCell p={p} /></TableCell>
                    <TableCell>{p.exists && <Chip size="small" variant="outlined" label="already saved" />}</TableCell>
                  </TableRow>
                ))}
              </TableBody>
            </Table>
          </TableContainer>
        )}
        {run.isError && <Alert severity="error" sx={{ mt: 2 }}>{(run.error as Error).message}</Alert>}
      </DialogContent>
      <DialogActions>
        <Typography variant="body2" color="text.secondary" sx={{ flex: 1, pl: 2 }}>{ok ? `${count} profile${count === 1 ? "" : "s"}` : ""}</Typography>
        <Button onClick={() => onClose()}>Cancel</Button>
        <Button onClick={() => go(false)} disabled={run.isPending}>Preview</Button>
        <Button variant="contained" onClick={() => go(true)} disabled={run.isPending}>Save profiles</Button>
      </DialogActions>
    </Dialog>
  );
}

// ---------------------------------------------------------------- the picker

export default function ProfilePicker({ selected, onChange, canEdit = true }: {
  selected: string[]; onChange: (keys: string[]) => void; canEdit?: boolean;
}) {
  const qc = useQueryClient();
  const { data, isLoading, error } = useProfiles();
  const [dialog, setDialog] = useState<"add" | "generate" | PerfProfile | null>(null);
  const remove = useMutation({
    mutationFn: (key: string) => perfApi.removeProfile(key),
    onSuccess: (_, key) => { onChange(selected.filter((k) => k !== key)); qc.invalidateQueries({ queryKey: ["perf-profiles"] }); },
  });
  const toggle = (key: string) => onChange(selected.includes(key) ? selected.filter((k) => k !== key) : [...selected, key]);
  if (isLoading) return <CircularProgress size={24} />;
  if (error) return <Alert severity="error">{(error as Error).message}</Alert>;
  const all = data ?? [];
  return (
    <Box>
      <TableContainer className="table-inset" sx={{ border: 1, borderColor: "divider", borderRadius: 1 }}>
        <Table size="small" sx={{ "& th, & td": { px: 1 } }}>
          <TableHead>
            <TableRow>
              <TableCell padding="checkbox" /><TableCell>Profile</TableCell><TableCell>ISL → OSL · prompts</TableCell>
              <TableCell>Load</TableCell><TableCell />
            </TableRow>
          </TableHead>
          <TableBody>
            {all.map((p) => (
              <TableRow key={p.key} hover selected={selected.includes(p.key)} sx={{ cursor: "pointer" }} onClick={() => toggle(p.key)}>
                <TableCell padding="checkbox"><Checkbox size="small" checked={selected.includes(p.key)} inputProps={{ "aria-label": `run ${p.name}` }} /></TableCell>
                <TableCell sx={{ minWidth: 150, overflowWrap: "anywhere" }}>
                  <Typography variant="body2" component="div" sx={{ fontWeight: 600 }}>{p.name} {p.builtin && <Chip size="small" label="preset" variant="outlined" sx={{ ml: 0.5, height: 18 }} />}</Typography>
                  {p.description && <Typography variant="caption" color="text.secondary">{p.description}</Typography>}
                </TableCell>
                <TableCell sx={{ fontSize: FS.small, minWidth: 105 }}>
                  <Box component="div" sx={{ ...MONO, whiteSpace: "nowrap" }}>{tokens(p.isl)} → {tokens(p.osl)}</Box>
                  <Box component="div" sx={{ color: "text.secondary" }}>{shapeText(p.options)}</Box>
                </TableCell>
                <TableCell sx={{ fontSize: FS.small, minWidth: 165 }}><LoadCell p={p} /></TableCell>
                <TableCell align="right" sx={{ whiteSpace: "nowrap" }} onClick={(ev) => ev.stopPropagation()}>
                  {!p.id && !p.builtin ? null : <Tooltip title={`Download ${datasetName(p.key)}: its prompts, one JSON line per request (word counts; a job makes it with the model's tokenizer)`}>
                    <IconButton size="small" component="a" href={datasetUrl(p.key)} download={datasetName(p.key)} aria-label={`download ${datasetName(p.key)}`}><DownloadIcon fontSize="small" /></IconButton>
                  </Tooltip>}
                  {canEdit && <Tooltip title="New profile from this one (change its load, lengths or prompts)">
                    <IconButton size="small" onClick={() => setDialog(p)} aria-label={`copy ${p.name}`}><ContentCopyIcon fontSize="small" /></IconButton>
                  </Tooltip>}
                  {canEdit && !p.builtin && <Tooltip title="Delete this profile (jobs that ran it keep their copy)">
                    <IconButton size="small" onClick={() => remove.mutate(p.key)} disabled={remove.isPending} aria-label={`delete ${p.name}`}><DeleteOutlineIcon fontSize="small" /></IconButton>
                  </Tooltip>}
                </TableCell>
              </TableRow>
            ))}
          </TableBody>
        </Table>
      </TableContainer>
      {remove.isError && <Alert severity="error" sx={{ mt: 1 }}>{(remove.error as Error).message}</Alert>}
      {canEdit && (
        <Stack direction="row" spacing={1} sx={{ mt: 1 }}>
          <Button size="small" variant="outlined" onClick={() => setDialog("add")}>+ Add profile</Button>
          <Button size="small" variant="outlined" onClick={() => setDialog("generate")}>Generate profiles…</Button>
          <Box sx={{ flex: 1 }} />
          <Typography variant="body2" color="text.secondary" sx={{ alignSelf: "center" }}>{selected.length} selected</Typography>
        </Stack>
      )}
      {(dialog === "add" || (dialog && typeof dialog === "object")) && (
        <ProfileDialog start={typeof dialog === "object" ? dialog : null}
          onClose={(p) => { setDialog(null); if (p) onChange([...selected.filter((k) => k !== p.key), p.key]); }} />
      )}
      {dialog === "generate" && <GenerateDialog onClose={(ps) => {
        setDialog(null);
        if (ps?.length) onChange([...new Set([...selected, ...ps.map((p) => p.key)])]);
      }} />}
    </Box>
  );
}

===== FILE: src/ModelEval/pages/Perf/StartPerfDialog.tsx =====
// "Start AI Perf" on a model-eval job: measure the best configuration it found (same model, image, Docker options
// and settings) on long-context workload profiles. Queued like any job; it runs when the GPU server is free.
import { useState } from "react";
import { Link as RouterLink, useNavigate } from "../../router";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import {
  Alert, Box, Button, Dialog, DialogActions, DialogContent, DialogTitle, Link, MenuItem, Stack, TextField, Typography,
} from "../../ui/compat";
import { Speed as SpeedIcon } from "../../ui/compat-icons";
import { jobsApi } from "../../api/endpoints/jobs";
import type { JobDetail } from "../../api/jobs";
import ProfilePicker from "./ProfilePicker";
import { StatusChip } from "../../components/common/Chips";
import { FS, MONO } from "../../theme/theme";

const FINISHED = ["done", "partial", "alerted"];

/** Why the best configuration cannot be measured yet (null: it can). */
export function perfBlocked(job: JobDetail): string | null {
  if (job.kind === "ai_perf") return "This is an AI Perf job";
  if (!FINISHED.includes(job.status)) return ["queued", "preparing", "running"].includes(job.status)
    ? "Available when the job has finished: its best configuration is not final yet" : "The job did not finish";
  if (!job.best) return "The job has no measured best configuration";
  return null;
}

/** The AI Perf jobs started from this job (newest first). */
export function usePerfRuns(job: JobDetail) {
  return useQuery({
    queryKey: ["jobs", "ai_perf"], queryFn: () => jobsApi.list({ kind: "ai_perf", limit: 500 }),
    enabled: job.kind !== "ai_perf",
    select: (jobs) => jobs.filter((j) => j.source_job_id === job.id),
  });
}

export function StartPerfButton({ job, canRun, size = "small" }: { job: JobDetail; canRun: boolean; size?: "small" | "medium" }) {
  const [open, setOpen] = useState(false);
  if (!canRun || job.kind === "ai_perf") return null;
  const blocked = perfBlocked(job);
  return (
    <>
      <Button size={size} variant="outlined" startIcon={<SpeedIcon />} disabled={!!blocked} title={blocked ?? `Measure trial ${job.best?.trial_number} on long-context profiles`}
        onClick={() => setOpen(true)}>Start AI Perf</Button>
      {open && <StartPerfDialog job={job} onClose={() => setOpen(false)} />}
    </>
  );
}

export function PerfRunsLine({ job }: { job: JobDetail }) {
  const { data } = usePerfRuns(job);
  if (!data?.length) return null;
  return (
    <Stack direction="row" spacing={1} alignItems="center" sx={{ flexWrap: "wrap", rowGap: 0.5 }}>
      <Typography variant="body2" color="text.secondary">AI Perf of this job's config:</Typography>
      {data.map((j) => (
        <Stack key={j.id} direction="row" spacing={0.5} alignItems="center">
          <Link component={RouterLink} to={`/jobs/${j.id}`} variant="body2">#{j.id}</Link><StatusChip status={j.status} />
        </Stack>
      ))}
    </Stack>
  );
}

export default function StartPerfDialog({ job, onClose }: { job: JobDetail; onClose: () => void }) {
  const navigate = useNavigate();
  const qc = useQueryClient();
  const [profiles, setProfiles] = useState<string[]>(["long", "longer", "extreme"]);
  const [priority, setPriority] = useState("0");
  const best = job.best;
  const start = useMutation({
    mutationFn: () => jobsApi.startPerf(job.id, { profiles, priority: Number(priority) }),
    onSuccess: (j) => { qc.invalidateQueries({ queryKey: ["jobs"] }); navigate(`/jobs/${j.id}`); },
  });
  return (
    <Dialog open onClose={onClose} maxWidth="lg" fullWidth>
      <DialogTitle>Start AI Perf · job #{job.id}, trial {best?.trial_number}</DialogTitle>
      <DialogContent>
        <Typography variant="body2" color="text.secondary" sx={{ mb: 1 }}>
          Measures the best configuration of {job.model_name} on the profiles you choose: the same model folder, image,
          Docker options and settings. A context length shorter than a profile needs is raised to fit it.
        </Typography>
        {job.verdict === "hold" && <Alert severity="warning" sx={{ mb: 1 }}>This job's verdict is Hold: its fastest configuration did not pass the accuracy checks.</Alert>}
        {best && (
          <Box sx={{ mb: 2, p: 1.5, bgcolor: "action.hover", borderRadius: 1, fontFamily: MONO, fontSize: FS.small, overflowWrap: "anywhere" }}>
            {Object.entries(best.config).map(([k, v]) => `${k}=${typeof v === "object" ? JSON.stringify(v) : String(v)}`).join("  ")}
          </Box>
        )}
        <ProfilePicker selected={profiles} onChange={setProfiles} />
        <TextField select label="Priority" value={priority} onChange={(e) => setPriority(e.target.value)} sx={{ mt: 2, maxWidth: 240 }}
          helperText="Higher runs first among waiting jobs">
          {[0, 1, 2, 3, 5, 10].map((p) => <MenuItem key={p} value={String(p)}>{p === 0 ? "Normal (0)" : p}</MenuItem>)}
        </TextField>
        {start.isError && <Alert severity="error" sx={{ mt: 2 }}>{(start.error as Error).message}</Alert>}
      </DialogContent>
      <DialogActions>
        <Button onClick={onClose}>Cancel</Button>
        <Button variant="contained" disabled={!profiles.length || start.isPending} onClick={() => start.mutate()}>
          {start.isPending ? "Starting…" : `Start AI Perf (${profiles.length} profile${profiles.length === 1 ? "" : "s"})`}
        </Button>
      </DialogActions>
    </Dialog>
  );
}

===== FILE: src/ModelEval/pages/Reports/ReportsPage.tsx =====
// Reports: one card per report type (daily / weekly). Each row shows the period (date, weekday or week number), the report's
// headline numbers as small stat cells (with a thin meter for percentages and "done / total" values), and the four
// download formats as one capsule of short links. The newest report is marked "Latest" and can also be downloaded as Excel
// from the card header.
import { useState } from "react";
import { useQuery } from "@tanstack/react-query";
import { Alert, Button, Card, Empty, Loading, Table, Tabs, cx } from "../../ui";
import { ClockIcon, DocumentIcon, DownloadIcon, InfoIcon } from "../../ui/icons";
import { reportFile, reportsApi } from "../../api/endpoints/reports";
import type { Report } from "../../api/jobs";
import { dateOnly, timeZoneLabel } from "../../utils/format";

type Kind = "daily" | "weekly";
type Metric = NonNullable<NonNullable<Report["summary"]>["metrics"]>[number];

/** The download formats, in the order they are offered. `tag` is the short label shown in the download capsule. */
const FORMATS = [
  { id: "xlsx", label: "Excel", tag: "XLSX", hint: "Spreadsheet (.xlsx)" },
  { id: "md", label: "Markdown", tag: "MD", hint: "Text document (.md)" },
  { id: "csv", label: "CSV", tag: "CSV", hint: "Comma-separated values (.csv)" },
  { id: "json", label: "JSON", tag: "JSON", hint: "Raw data (.json)" },
] as const;
type Format = (typeof FORMATS)[number];

const downloadUrl = (id: number, f: Format["id"]) => reportFile(id, f);

/** A calendar day from "2026-12-03" or a full timestamp, read without time-zone shifts for plain dates. */
function parseDay(iso: string): Date | null {
  const m = /^(\d{4})-(\d{2})-(\d{2})/.exec(iso);
  const d = m ? new Date(Number(m[1]), Number(m[2]) - 1, Number(m[3])) : new Date(iso);
  return Number.isNaN(d.getTime()) ? null : d;
}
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

/** One capsule per row: a download icon, then the four formats as short links split by hairlines. Each link tints to its
 * format colour on hover; the full name is in its tooltip. */
function FormatLinks({ id, label }: { id: number; label: string }) {
  return (
    <div className="rp-capsule" role="group" aria-label={`Download ${label}`}>
      <span className="rp-capsule-ico" aria-hidden><DownloadIcon size={14} /></span>
      {FORMATS.map((f) => (
        <a key={f.id} className={cx("rp-capsule-i", `is-${f.id}`)} href={downloadUrl(id, f.id)} download
          title={`Download ${label} · ${f.hint}`} aria-label={`Download ${label} as ${f.label}`}>{f.tag}</a>
      ))}
    </div>
  );
}

export default function ReportsPage() {
  const [type, setType] = useState<Kind>("daily");
  const { data, isLoading, error } = useQuery({ queryKey: ["reports", type], queryFn: () => reportsApi.list({ type }) });
  const daily = type === "daily";
  const latest = data?.[0];

  return (
    <div className="rp">
      <div className="rp-bar">
        <Tabs value={type} onChange={setType}
          items={[{ value: "daily", label: "Daily reports" }, { value: "weekly", label: "Weekly reports" }]} />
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
                        <div className="minw0">
                          <div className="rp-name nowrap">
                            {title}
                            {i === 0 && <span className="rp-latest">Latest</span>}
                          </div>
                          <div className="rp-sub">{daily ? `${weekday(start)} · daily report` : `Week ${start ? isoWeek(start) : "–"} · ${spanDays(start, parseDay(r.period_end))}`}</div>
                        </div>
                      </div>
                    </td>
                    <td className="rp-td-stats"><Stats metrics={r.summary?.metrics ?? []} /></td>
                    <td className="right rp-td-dl"><FormatLinks id={r.id} label={`${daily ? "daily" : "weekly"} report ${title}`} /></td>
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

===== FILE: src/ModelEval/pages/Settings/ReadingCheckPanel.tsx =====
// Settings → Recipe agent: the reading test. Real pages the agent read, each with the settings a correct reading
// must give; the agent's LLM reads them with the agent's own prompt and gets a score.
import { useState } from "react";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, CardBody, Row, UrlLink, Spacer, Spinner } from "../../ui";
import { CancelIcon, CheckCircleIcon, ExpandLessIcon, ExpandMoreIcon } from "../../ui/icons";
import { agentApi } from "../../api/endpoints/agent";
import type { CaseResult, ReadingResult } from "../../api/models";
import { dateTime, num } from "../../utils/format";
import { useMe } from "../../hooks/useAuth";

export default function ReadingCheckPanel() {
  const qc = useQueryClient();
  const { data: me } = useMe();
  const { data } = useQuery({ queryKey: ["agent-reading"], queryFn: () => agentApi.readingCheck() });
  const run = useMutation({
    mutationFn: () => agentApi.runReadingCheck(),
    onSuccess: (d) => qc.setQueryData(["agent-reading"], d),
  });
  const r = data?.result ?? null;
  const admin = me?.role === "admin";

  return (
    <Card className="mt-16"><CardBody>
      <Row gap={8} wrap>
        <div className="card-title">Reading test</div>
        {/* no page answered = nothing measured: not a score of 0 */}
        {r && (r.errors >= r.pages && r.pages > 0
          ? <Badge tone="error" label="Not measured: the LLM could not be reached" />
          : <Badge tone={r.found === r.expected && !r.unexpected && !r.errors ? "success" : "warning"}
              label={`${r.found} of ${r.expected} settings found${r.errors ? ` · ${r.errors} page${r.errors === 1 ? "" : "s"} unanswered` : ""}`} />)}
        <Spacer />
        {admin && (
          <Button size="sm" variant="outline" disabled={run.isPending || !data?.llm_set}
            startIcon={run.isPending ? <Spinner size={14} /> : undefined} onClick={() => run.mutate()}>
            {run.isPending ? `Reading ${data?.pages ?? ""} pages…` : "Run reading test"}
          </Button>
        )}
      </Row>
      <p className="text-sm muted mt-8">
        {data?.pages ?? "Some"} real pages the agent has read, each with the settings a correct reading must give (or
        none, for a page with nothing to use). The agent's LLM reads them with the agent's own prompt. It runs by itself
        when the LLM model or the agent's prompt changes; a low score means the agent will miss settings on real pages.
      </p>
      {run.error && <Alert tone="error" className="mt-8">{(run.error as Error).message}</Alert>}
      {data && !data.llm_set && <Alert tone="info" className="mt-8">Set the LLM's model name and URL above to run the test.</Alert>}
      {data?.out_of_date && r && (
        <Alert tone="warning" className="mt-8">
          This result is out of date: {data.out_of_date}. {admin ? "Run the test again" : "The worker runs it again within the hour"}.
        </Alert>
      )}
      {!r && data?.llm_set && !run.isPending && (
        <p className="text-sm mt-8">Not run yet. The worker runs it within the hour{admin ? ", or run it now" : ""}.</p>
      )}
      {r && (
        <>
          <p className="text-sm mt-8">{summary(r)} · LLM {r.llm_model ?? "?"} · {dateTime(r.checked_at)} · took {num(r.seconds)} s</p>
          <div className="panel mt-8" style={{ overflow: "hidden" }}>
            {r.cases.map((c, i) => <CaseRow key={c.name} c={c} last={i === r.cases.length - 1} />)}
          </div>
        </>
      )}
    </CardBody></Card>
  );
}

function summary(r: ReadingResult): string {
  if (r.pages > 0 && r.errors >= r.pages) return `The LLM could not answer any of the ${r.pages} pages, so nothing was measured`;
  const parts = [`${r.pages_passed} of ${r.pages} pages read correctly`];
  if (r.unexpected) parts.push(`${r.unexpected} suggestion${r.unexpected === 1 ? "" : "s"} on pages with nothing to use`);
  if (r.no_quote) parts.push(`${r.no_quote} without a quote from the page`);
  if (r.errors) parts.push(`${r.errors} page${r.errors === 1 ? "" : "s"} the LLM could not answer`);
  return parts.join(" · ");
}

function CaseRow({ c, last }: { c: CaseResult; last: boolean }) {
  const [open, setOpen] = useState(false);
  const result = c.error ? "LLM error" : c.expect_nothing ? (c.unexpected ? `${c.unexpected} unexpected` : "Nothing, as expected")
    : `${c.found} of ${c.expected.length} found`;
  return (
    <div style={{ borderBottom: last ? 0 : "1px solid var(--line)" }}>
      <button type="button" className="rc-case" onClick={() => setOpen((v) => !v)} aria-expanded={open}>
        <span className={c.passed ? "c-success" : "c-error"}>{c.passed ? <CheckCircleIcon size={16} /> : <CancelIcon size={16} />}</span>
        <span className="grow truncate text-sm" style={{ textAlign: "left" }}>{c.about}</span>
        <span className={c.passed ? "text-sm c-success nowrap" : "text-sm muted nowrap"}>{result}</span>
        {open ? <ExpandLessIcon size={16} /> : <ExpandMoreIcon size={16} />}
      </button>
      {open && (
        <div className="collapse-in" style={{ padding: "0 12px 12px 40px" }}>
          {c.error && <Alert tone="warning" className="mb-8">{c.error}</Alert>}
          {c.expected.length > 0 && (
            <Row gap={6} wrap className="mb-8">
              {c.expected.map((e) => (
                <Badge key={e.setting} size="sm" variant="outline" mono tone={e.found ? "success" : "error"}
                  label={<>{e.found ? "✓" : "✗"} {e.setting}</>} />
              ))}
            </Row>
          )}
          <div className="text-sm muted">{c.suggestions.length ? `The LLM suggested (${c.suggestions.length}):` : "The LLM suggested nothing."}</div>
          {c.suggestions.map((s, i) => (
            <div key={i} className="mono-sm" style={{ wordBreak: "break-all", margin: "2px 0" }}>
              {s}{c.no_quote.includes(s) && <span className="text-xs c-warning"> · its quote is not on the page</span>}
            </div>
          ))}
          <div className="text-xs muted mt-8" style={{ wordBreak: "break-all" }}>
            {c.title} · {num(c.seconds, 1)} s{c.tokens ? ` · ${num(c.tokens / 1000, 1)}k tokens` : ""} ·{" "}
            <UrlLink href={c.url} />
          </div>
        </div>
      )}
    </div>
  );
}

===== FILE: src/ModelEval/pages/Settings/SectionForm.tsx =====
import { MONO } from "../../theme/theme";
import { useEffect, useState } from "react";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { Alert, Button, Card, CardBody, Col, Collapse, Grid, LinkButton, Select, Switch, TextArea, TextField } from "../../ui";
import { ExpandLessIcon, ExpandMoreIcon } from "../../ui/icons";
import { downloadsApi } from "../../api/endpoints/downloads";
import { settingsApi } from "../../api/endpoints/settings";
import type { SettingsSection } from "../../api/types";
import type { FieldDef, SectionDef } from "./sections";
import { useMe } from "../../hooks/useAuth";

const PRECISIONS = ["fp4", "fp8", "bf16"];
/** A saved secret the user asked to remove: sent as "" on Save (the server then forgets it). */
const REMOVE = Symbol("remove");

function toForm(def: SectionDef, data: SettingsSection): Record<string, unknown> {
  const out: Record<string, unknown> = {};
  for (const f of def.fields) {
    const v = data[f.key];
    if (f.type === "intlist") out[f.key] = Array.isArray(v) ? v.join(", ") : "";
    else if (f.type === "secret") out[f.key] = "";            // never prefilled
    else if (f.type === "tflops") out[f.key] = { ...(v as Record<string, number> | undefined) };
    else out[f.key] = v ?? "";
  }
  return out;
}

function fromForm(def: SectionDef, form: Record<string, unknown>): { body: Record<string, unknown>; error?: string } {
  const body: Record<string, unknown> = {};
  for (const f of def.fields) {
    const v = form[f.key];
    if (f.type === "number") {
      if (v === "" || v === null || v === undefined) { body[f.key] = null; continue; }
      const n = Number(v);
      if (Number.isNaN(n)) return { body, error: `${f.label}: enter a number` };
      body[f.key] = n;
    } else if (f.type === "intlist") {
      const parts = String(v).split(",").map((s) => s.trim()).filter(Boolean);
      const nums = parts.map(Number);
      if (!nums.length || nums.some((n) => !Number.isInteger(n) || n <= 0)) return { body, error: `${f.label}: use whole numbers like 1, 16, 64` };
      body[f.key] = nums;
    } else if (f.type === "secret") {
      if (v === REMOVE) body[f.key] = "";                      // remove the saved value
      else if (v) body[f.key] = v;                             // empty = keep current
    } else if (f.type === "tflops") {
      const entries = Object.entries((v as Record<string, unknown>) ?? {}).filter(([, x]) => x !== "" && x !== null);
      const obj: Record<string, number> = {};
      for (const [k, x] of entries) {
        const n = Number(x);
        if (Number.isNaN(n) || n <= 0) return { body, error: `${f.label} (${k}): enter a positive number` };
        obj[k] = n;
      }
      body[f.key] = obj;
    } else body[f.key] = v;
  }
  return { body };
}

function Field({ f, value, current, onChange }: { f: FieldDef; value: unknown; current: unknown; onChange: (v: unknown) => void }) {
  if (f.type === "bool") {
    return (
      <div className="panel" style={{ padding: "10px 12px", marginTop: 22 }}>
        <Switch checked={Boolean(value)} onChange={(e) => onChange(e.target.checked)} label={f.label} />
        {f.hint && <div className="field-help mt-4">{f.hint}</div>}
      </div>
    );
  }
  if (f.type === "select") {
    return (
      <Select label={f.label} value={String(value ?? "")} onChange={(e) => onChange(e.target.value)} helperText={f.hint}
        options={f.options!.map((o) => ({ value: o.value, label: o.label }))} />
    );
  }
  if (f.type === "tflops") {
    const obj = (value as Record<string, unknown>) ?? {};
    return (
      <div>
        <div className="field-label mb-8">{f.label}</div>
        <Grid gap={10}>
          {PRECISIONS.map((p) => (
            <Col xs={4} key={p}>
              <TextField label={p.toUpperCase()} value={String(obj[p] ?? "")} onChange={(e) => onChange({ ...obj, [p]: e.target.value })} inputMode="decimal" />
            </Col>
          ))}
        </Grid>
        {f.hint && <div className="field-help mt-8">{f.hint}</div>}
      </div>
    );
  }
  if (f.type === "secret") return <SecretField f={f} value={value} saved={current === "set"} onChange={onChange} />;
  if (f.type === "download_machine") return <MachineField f={f} value={value} onChange={onChange} />;
  if (f.type === "lines") return (
    <TextArea label={f.label} value={String(value ?? "")} rows={3} helperText={f.hint} inputStyle={{ fontFamily: MONO, fontSize: 13 }}
      onChange={(e) => onChange(e.target.value)} autoComplete="off" />
  );
  return (
    <TextField title={f.wide ? String(value ?? "") : undefined} label={f.label} value={String(value ?? "")} type="text"
      inputMode={f.type === "number" ? "decimal" : undefined}
      helperText={f.hint} onChange={(e) => onChange(e.target.value)} autoComplete="off" />
  );
}

/** The default download machine: one of the enabled servers with role "download", by name ("" = the only one). */
function MachineField({ f, value, onChange }: { f: FieldDef; value: unknown; onChange: (v: unknown) => void }) {
  const { data } = useQuery({ queryKey: ["download-machines"], queryFn: () => downloadsApi.machines() });
  const machines = (data ?? []).filter((m) => m.role === "download");
  const v = String(value ?? "");
  return (
    <Select label={f.label} value={v} onChange={(e) => onChange(e.target.value)} helperText={f.hint} options={[
      { value: "", label: machines.length === 1 ? `${machines[0].name} (the only one)` : "Not chosen" },
      ...machines.map((m) => ({ value: m.name, label: `${m.name} · ${m.host}${m.enabled ? "" : " (disabled)"}`, disabled: !m.enabled })),
      ...(v && !machines.some((m) => m.name === v) ? [{ value: v, label: `${v} (no such download machine)` }] : []),
    ]} />
  );
}

/** A password-style field whose saved value is never sent back: the status line says whether one is saved. */
function SecretField({ f, value, saved, onChange }: { f: FieldDef; value: unknown; saved: boolean; onChange: (v: unknown) => void }) {
  const removing = value === REMOVE;
  const typed = typeof value === "string" && value !== "" && !removing;
  let status: React.ReactNode;
  if (removing) status = <>Will be removed when you click Save · <LinkButton onClick={() => onChange("")}>Undo</LinkButton></>;
  else if (typed) status = saved ? "Replaces the saved value when you click Save" : "Saved when you click Save";
  else if (saved) status = <><span className="c-success fw-600">✓ Saved</span> (hidden for safety; type to replace) · <LinkButton onClick={() => onChange(REMOVE)}>Remove</LinkButton></>;
  else status = "Not set";
  return (
    <TextField label={f.label} value={removing ? "" : (value as string) ?? ""} type="password" disabled={removing}
      placeholder={saved && !removing ? "••••••••••••" : ""}
      onChange={(e) => onChange(e.target.value)} autoComplete="new-password"
      helperText={<>{status}{f.hint ? <span className="block">{f.hint}</span> : null}</>} />
  );
}

export default function SectionForm({ def, data }: { def: SectionDef; data: SettingsSection }) {
  const qc = useQueryClient();
  const admin = useMe().data?.role === "admin";   // the API saves only for admins: others see the values read-only
  const [form, setForm] = useState(() => toForm(def, data));
  const [localError, setLocalError] = useState<string>();
  const [advanced, setAdvanced] = useState(false);
  useEffect(() => setForm(toForm(def, data)), [def, data]);

  const save = useMutation({
    mutationFn: (body: Record<string, unknown>) => settingsApi.saveSection(def.key, body),
    onError: () => setAdvanced(true),
    onSuccess: (fresh) => {
      qc.setQueryData(["settings"], (old: Record<string, SettingsSection> | undefined) => ({ ...(old ?? {}), [def.key]: fresh }));
    },
  });

  const onSave = () => {
    const { body, error } = fromForm(def, form);
    setLocalError(error);
    if (error) setAdvanced(true);                              // the field it names may be there
    if (!error) save.mutate(body);
  };

  return (
    <Card>
      <CardBody>
        <p className="text-sm muted mb-24" style={{ maxWidth: 760 }}>{def.intro}</p>
        {[false, true].map((folded) => {
          const fields = def.fields.filter((f) => !!f.advanced === folded);
          if (!fields.length) return null;
          const grid = (
            <Grid gap={20} aria-disabled={!admin || undefined} style={admin ? undefined : { pointerEvents: "none" }}>
              {fields.map((f) => (
                <Col xs={12} sm={f.type === "tflops" || (f.wide && f.type === "bool") ? 12 : 6}
                  md={f.type === "tflops" ? 8 : f.wide ? (f.type === "bool" ? 12 : 6) : 4} key={f.key}>
                  <Field f={f} value={form[f.key]} current={data[f.key]} onChange={(v) => { setForm((s) => ({ ...s, [f.key]: v })); setLocalError(undefined); }} />
                </Col>
              ))}
            </Grid>);
          return folded ? (
            <div key="advanced" className="mt-16">
              <Button size="sm" onClick={() => setAdvanced(!advanced)} aria-expanded={advanced}
                endIcon={advanced ? <ExpandLessIcon size={16} /> : <ExpandMoreIcon size={16} />}>Advanced</Button>
              <Collapse open={advanced}><div style={{ paddingTop: 14 }}>{grid}</div></Collapse>
            </div>
          ) : <div key="main">{grid}</div>;
        })}
        {localError && <Alert tone="error" className="mt-16">{localError}</Alert>}
        {save.isError && <Alert tone="error" className="mt-16">{(save.error as Error).message}</Alert>}
        {save.isSuccess && !save.isPending && <Alert tone="success" className="mt-16">Saved.</Alert>}
        {admin && <>
          <div className="divider" style={{ marginTop: 24 }} />
          <Button variant="solid" onClick={onSave} disabled={save.isPending}>{save.isPending ? "Saving…" : "Save changes"}</Button>
        </>}
      </CardBody>
    </Card>
  );
}

===== FILE: src/ModelEval/pages/Settings/ServersPanel.tsx =====
import { useEffect, useState } from "react";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { Alert, Badge, Button, Card, CardBody, Col, Collapse, Grid, Loading, Radio, Row, Select, Spacer, Spinner, Table, TextField } from "../../ui";
import { ServerIcon } from "../../ui/icons";
import { serversApi } from "../../api/endpoints/servers";
import { settingsApi } from "../../api/endpoints/settings";
import { tasksApi } from "../../api/endpoints/tasks";
import type { Server, ServerFields } from "../../api/types";
import { dateTime, serverLabel } from "../../utils/format";
import { useMe } from "../../hooks/useAuth";

const EMPTY: ServerFields = {
  name: "", host: "", ssh_port: 22, ssh_user: "evalsvc", ssh_key_name: "id_ed25519", role: "test",
  allowed_gpus: "0-7", port_range: "30000-30100", metrics_port: 9400, work_folder: "/data/model-eval",
  grafana_url: "", default_image: null, image_map: {}, enabled: true, models_folder: "/data/models",
  transfer_key_path: null,
};

/** Only what this form edits: never the readings that come with a server (checks, running trials, busy hours). */
function pick(s: Server): ServerFields {
  const fields = Object.fromEntries((Object.keys(EMPTY) as (keyof ServerFields)[]).map((k) => [k, s[k]])) as unknown as ServerFields;
  return { ...fields, grafana_url: fields.grafana_url ?? "", image_map: fields.image_map ?? {},
    transfer_key_path: fields.transfer_key_path ?? "" };
}

const sleep = (ms: number) => new Promise((r) => setTimeout(r, ms));

function CheckSummary({ server }: { server: Server }) {
  const c = server.last_check;
  const busy = (c?.busy_gpus ?? []).length;
  if (!c) return <Alert tone="info">Not checked yet. Click “Test connection”.</Alert>;
  if (c.kind === "download") return (
    <Alert tone={c.ok ? "success" : "warning"}>
      <div>
        Last check {server.last_check_at ? dateTime(server.last_check_at) : ""} · Download machine ·
        Hugging Face CLI {c.hf ?? "missing"} · hf_xet {c.xet ?? "missing"} · {c.tmux ?? "tmux missing"} ·
        {" "}{c.rsync ? "rsync" : "no rsync"}{c.scp ? ", scp" : ""} · huggingface.co {c.internet ? "reachable" : "not reachable"}
        {c.disk ? ` · ${c.models_folder}: ${c.disk.free_tb} TB free of ${c.disk.total_tb} TB` : ""}
      </div>
      {(c.errors ?? []).map((e) => <div key={e}>⚠ {e}</div>)}
    </Alert>
  );
  return (
    <Alert tone={c.ok ? "success" : "warning"}>
      <div>
        Last check {server.last_check_at ? dateTime(server.last_check_at) : ""} ·{" "}
        {c.gpu_count ?? 0} GPUs{c.gpu_memory_gb ? ` (${c.gpu_memory_gb} GiB each)` : ""} · driver {c.driver ?? "?"} · CUDA {c.cuda ?? "?"} ·
        Docker {c.docker_version ?? "not available"}
        {c.disk ? ` · disk ${c.disk.free_tb} TB free of ${c.disk.total_tb} TB` : ""} · {busy} GPU{busy === 1 ? "" : "s"} busy
      </div>
      {(c.errors ?? []).map((e) => <div key={e}>⚠ {e}</div>)}
    </Alert>
  );
}

function ServerCard({ server, onSaved }: { server?: Server; onSaved: () => void }) {
  const qc = useQueryClient();
  const [form, setForm] = useState<ServerFields>(server ? pick(server) : EMPTY);
  // the list is read again every 30 seconds with new readings: only a change of the saved fields refills the form,
  // so what is being typed stays
  const saved = server ? JSON.stringify(pick(server)) : null;
  useEffect(() => { if (saved) setForm(JSON.parse(saved) as ServerFields); }, [saved]);
  const set = <K extends keyof ServerFields>(k: K, v: ServerFields[K]) => setForm((f) => ({ ...f, [k]: v }));
  // a saved server shows its check summary; its connection fields and images open on demand (a new one is open)
  const [open, setOpen] = useState(!server);
  const admin = useMe().data?.role === "admin";   // adding, saving and testing servers is admin-only in the API

  const save = useMutation({
    mutationFn: () => {
      const body = { ...form, grafana_url: form.grafana_url || null, transfer_key_path: form.transfer_key_path || null, ssh_port: Number(form.ssh_port), metrics_port: Number(form.metrics_port) };
      return server ? serversApi.update(server.id, body) : serversApi.create(body);
    },
    onSuccess: () => { qc.invalidateQueries({ queryKey: ["servers"] }); onSaved(); },
  });

  const test = useMutation({
    mutationFn: async () => {
      let task = await serversApi.test(server!.id);
      for (let i = 0; i < 60 && (task.status === "queued" || task.status === "running"); i++) {
        await sleep(1500);
        task = await tasksApi.get(task.id);
      }
      if (task.status === "failed") throw new Error(task.error ?? "check failed");
      if (task.status !== "done") throw new Error("No answer from the worker. Is the worker container running?");
      return task;
    },
    onSettled: () => qc.invalidateQueries({ queryKey: ["servers"] }),
  });

  const images = (server?.last_check?.images ?? []).filter((i) => i.sglang);
  const fields: [keyof ServerFields, string, string?][] = [
    ["name", "Name"], ["host", "Host / IP"], ["ssh_port", "SSH port"], ["ssh_user", "SSH user"],
    ["ssh_key_name", "SSH key file name", "File inside the worker's key folder"], ["allowed_gpus", "Allowed GPUs", "GPUs jobs may use, e.g. 0-7 or 0,1. The utilization metric counts only these"],
    ["port_range", "SGLang port range", "Ports Prometheus already scrapes"], ["metrics_port", "Metrics port"],
  ];
  // paths and links: half a row each, the whole value on hover
  const longFields: [keyof ServerFields, string, string?][] = [
    ["work_folder", "Work folder", "Only place cleanup may touch"], ["grafana_url", "Grafana dashboard link"],
    ["models_folder", "Models folder", "Where model folders live: downloads land here, copies go here"],
    ...(form.role === "download" ? [["transfer_key_path", "Copy key (on this machine)",
      "Key this machine copies models to the servers with; empty = its user's ~/.ssh"]] as [keyof ServerFields, string, string][] : []),
  ];

  return (
    <Card className="mb-16">
      <CardBody>
        <Row gap={10} wrap className="mb-16">
          <span className="feature-icon"><ServerIcon size={18} /></span>
          <div className="title">{server ? serverLabel(server) : "New GPU server"}</div>
          {server && <Badge variant="outline" label={server.role} />}
          {server?.last_check && <Badge tone={server.last_check.ok ? "success" : "warning"} label={server.last_check.ok ? "Healthy" : "Needs attention"} />}
          <Spacer />
          {server && (
            <Button onClick={() => setOpen((o) => !o)} aria-expanded={open}>{open ? "Hide settings" : admin ? "Edit settings" : "Show settings"}</Button>
          )}
          {server && admin && (
            <Button variant="outline" onClick={() => test.mutate()} disabled={test.isPending}
              startIcon={test.isPending ? <Spinner size={14} /> : undefined}>
              {test.isPending ? "Testing…" : "Test connection"}
            </Button>
          )}
        </Row>
        {server && <div className={open ? "mb-16" : undefined}><CheckSummary server={server} /></div>}
        {test.isError && <Alert tone="error" className={open ? "mt-16 mb-16" : "mt-16"}>{(test.error as Error).message}</Alert>}
        <Collapse open={open}>

        <Grid gap={18} aria-disabled={!admin || undefined} style={admin ? undefined : { pointerEvents: "none" }}>
          {fields.map(([k, label, hint]) => (
            <Col xs={12} sm={6} md={4} key={k}>
              <TextField label={label} value={String((form[k] as string | number | null) ?? "")} helperText={hint}
                onChange={(e) => set(k, e.target.value as never)} />
            </Col>
          ))}
          <Col xs={12} sm={6} md={4}>
            <Select label="Role" value={form.role} onChange={(e) => set("role", e.target.value as ServerFields["role"])}
              options={[
                { value: "test", label: "Test (jobs may run)" },
                { value: "production", label: "Production (never deploy)" },
                { value: "disabled", label: "Disabled" },
                { value: "download", label: "Download machine (internet; no jobs)" },
              ]} />
          </Col>
          {longFields.map(([k, label, hint]) => (
            <Col xs={12} md={6} key={k}>
              <TextField label={label} value={(form[k] as string | null) ?? ""} title={(form[k] as string | null) ?? ""} helperText={hint}
                onChange={(e) => set(k, e.target.value as never)} />
            </Col>
          ))}
        </Grid>

        {server && (
          <>
            <div className="subtitle mt-24 mb-8">SGLang images on this server</div>
            {images.length === 0 ? (
              <p className="text-sm muted">Run “Test connection” to list the images.</p>
            ) : (
              <div className="panel" style={admin ? { overflow: "hidden" } : { overflow: "hidden", pointerEvents: "none" }} aria-disabled={!admin || undefined}>
                <Table dense>
                  <thead><tr><th style={{ width: 70 }}>Default</th><th>Image</th><th className="right">Size</th><th>Use for model family</th></tr></thead>
                  <tbody>
                    {images.map((img) => {
                      const family = Object.entries(form.image_map ?? {}).find(([, t]) => t === img.tag)?.[0] ?? "";
                      return (
                        <tr key={img.tag}>
                          <td><Radio checked={form.default_image === img.tag} onChange={() => set("default_image", img.tag)} aria-label={`default image ${img.tag}`} /></td>
                          <td className="mono">{img.tag}</td>
                          <td className="muted right nowrap">{String(img.size ?? "").replace(/^([\d.]+)\s*([kKMGT]?B)$/, "$1 $2")}</td>
                          <td style={{ minWidth: 160 }}>
                            <TextField size="sm" placeholder="e.g. glm" value={family} onChange={(e) => {
                              const map = Object.fromEntries(Object.entries(form.image_map ?? {}).filter(([, t]) => t !== img.tag));
                              if (e.target.value.trim()) map[e.target.value.trim().toLowerCase()] = img.tag;
                              set("image_map", map);
                            }} />
                          </td>
                        </tr>
                      );
                    })}
                  </tbody>
                </Table>
              </div>
            )}
            {images.length > 0 && (
              <p className="text-xs muted mt-8">
                “Use for model family”: a job whose model type or architecture contains this name (e.g. glm) runs on
                this image, unless the job picks an image or its Docker command names one.
              </p>
            )}
          </>
        )}

        {save.isError && <Alert tone="error" className="mt-16">{(save.error as Error).message}</Alert>}
        {admin && <>
          <div className="divider" style={{ marginTop: 24 }} />
          <Button variant="solid" onClick={() => save.mutate()} disabled={save.isPending}>{save.isPending ? "Saving…" : server ? "Save changes" : "Add server"}</Button>
        </>}
        </Collapse>
      </CardBody>
    </Card>
  );
}

const CHECK_MINUTES = [2, 4, 6, 8, 10];

function AutoCheckInterval() {
  const qc = useQueryClient();
  const admin = useMe().data?.role === "admin";
  const { data } = useQuery({ queryKey: ["settings"], queryFn: () => settingsApi.all() });
  const current = Number(data?.server_checks?.check_every_minutes ?? 2);
  const save = useMutation({
    mutationFn: (minutes: number) => settingsApi.saveSection("server_checks", { check_every_minutes: minutes }),
    onSuccess: () => qc.invalidateQueries({ queryKey: ["settings"] }),
  });
  return (
    <Card className="mb-16"><CardBody>
      <Row gap={20} wrap align="flex-end">
        <Select label="Check servers automatically every" value={String(current)} style={{ width: 260 }} fullWidth={false}
          disabled={save.isPending || !admin} onChange={(e) => save.mutate(Number(e.target.value))}
          options={CHECK_MINUTES.map((m) => ({ value: m, label: `${m} minutes` }))} />
        <p className="text-sm muted grow" style={{ flexBasis: 280, paddingBottom: 8 }}>
          Runs the same check as Test connection on every enabled test and production server; the dashboard's GPU utilization updates by itself.
        </p>
      </Row>
      {save.isError && <Alert tone="error" className="mt-12">{(save.error as Error).message}</Alert>}
    </CardBody></Card>
  );
}

export default function ServersPanel() {
  const { data, isLoading, error } = useQuery({ queryKey: ["servers"], queryFn: () => serversApi.list() });
  const [adding, setAdding] = useState(false);
  const admin = useMe().data?.role === "admin";
  if (isLoading) return <Loading />;
  if (error) return <Alert tone="error">{(error as Error).message}</Alert>;
  return (
    <div>
      <AutoCheckInterval />
      {(data ?? []).map((s) => <ServerCard key={s.id} server={s} onSaved={() => undefined} />)}
      {adding ? <ServerCard onSaved={() => setAdding(false)} /> : admin && <Button variant="outline" onClick={() => setAdding(true)}>+ Add GPU server</Button>}
    </div>
  );
}

===== FILE: src/ModelEval/pages/Settings/SettingsPage.tsx =====
import { useState } from "react";
import { useSearchParams } from "../../router";
import { useQuery } from "@tanstack/react-query";
import { Alert, Loading, Tabs } from "../../ui";
import { settingsApi } from "../../api/endpoints/settings";
import { SECTIONS } from "./sections";
import SectionForm from "./SectionForm";
import ServersPanel from "./ServersPanel";
import ReadingCheckPanel from "./ReadingCheckPanel";
import { useMe } from "../../hooks/useAuth";

export default function SettingsPage() {
  const [params] = useSearchParams();               // /settings?tab=agent opens a section directly
  const [tab, setTab] = useState(() => {
    const t = params.get("tab");
    return t && SECTIONS.some((s) => s.key === t) ? t : "servers";
  });
  const { data, isLoading, error } = useQuery({ queryKey: ["settings"], queryFn: () => settingsApi.all() });
  const section = SECTIONS.find((s) => s.key === tab);
  const { data: me } = useMe();

  return (
    <div>
      <Tabs value={tab} onChange={setTab}
        items={[{ value: "servers", label: "GPU servers" }, ...SECTIONS.map((s) => ({ value: s.key, label: s.label }))]} />
      {me && me.role !== "admin" && (
        <Alert tone="info" className="mb-16">View only: only an admin can change settings or servers.</Alert>
      )}
      {tab === "servers" && <ServersPanel />}
      {section && isLoading && <Loading />}
      {section && error && <Alert tone="error">{(error as Error).message}</Alert>}
      {section && data && <SectionForm key={section.key} def={section} data={data[section.key] ?? {}} />}
      {tab === "agent" && <ReadingCheckPanel />}
      <p className="text-xs muted mt-16">
        Every change is saved with who and when; each job keeps a copy of the settings it used.
      </p>
    </div>
  );
}

===== FILE: src/ModelEval/pages/Settings/sections.ts =====
// Field definitions for the generic settings forms (names match the backend schemas).

export type FieldType = "number" | "text" | "bool" | "select" | "intlist" | "secret" | "tflops" | "download_machine" | "lines";

export interface FieldDef {
  key: string;
  label: string;
  type: FieldType;
  hint?: string;
  wide?: boolean;                // long values (names, addresses, keys): half the row instead of a third
  options?: { value: string; label: string }[];
  advanced?: boolean;            // rarely needed: folded under "Advanced"
}

export interface SectionDef {
  key: string;
  label: string;
  intro: string;
  fields: FieldDef[];
}

export const SECTIONS: SectionDef[] = [
  {
    key: "accuracy", label: "Accuracy loop",
    intro: "Phase A: precision ladders until GSM8K is within the tolerance of the base accuracy.",
    fields: [
      { key: "pass_tolerance_pp", label: "Pass tolerance (%p)", type: "number", hint: "Pass = base accuracy − this value or better" },
      { key: "baseline_mismatch_warn_pp", label: "Baseline mismatch warning (%p)", type: "number", hint: "The report gets a warning when the baseline's GSM8K is further than this from the base accuracy, above or below" },
    ],
  },
  {
    key: "performance", label: "Performance & stopping",
    intro: "Phase B tries known recipes, the most promising GPU layouts and speculative decoding first. Then the guided search changes one or two settings at a time around the best setups, the most promising first, until its time is up. The top 2 are re-tested, then the stability test runs.",
    fields: [
      { key: "search_hours", label: "Speed search time (hours)", type: "number", hint: "The guided search stops after this long. The first steps and at least 8 guided trials always run. 0 = no guided search: each setting is tried once" },
      { key: "max_hours", label: "Safety cap (hours)", type: "number" },
      { key: "max_trials", label: "Safety cap (speed-search trials)", type: "number", hint: "Trials the speed search chooses; the baseline, accuracy checks, starting point, re-tests and stability run are not counted (both caps are checked between speed-search trials; once one is reached, the re-tests and stability run still happen)" },
      { key: "stability_minutes", label: "Stability test (minutes)", type: "number" },
      { key: "default_goal", label: "Default goal", type: "select", options: [
        { value: "tps_per_gpu", label: "Highest throughput (tok/s per GPU)" }, { value: "ttft", label: "Lowest TTFT p95 (time to first token)" }, { value: "tpot", label: "Lowest TPOT p95 (time per output token)" }], hint: "Starting value on the Submit page; also used by jobs files and API calls that leave it out" },
      { key: "default_concurrency", label: "Default user count for the goal", type: "number", hint: "Starting value on the Submit page; also used by jobs files and API calls that leave it out" },
      { key: "concurrencies", label: "User counts measured", type: "intlist", hint: "Users (requests) at the same time; comma separated, e.g. 1, 16, 64, 256" },
      { key: "default_workload", label: "Default workload", type: "select", options: [
        { value: "random-8k-1k", label: "Long prompt 8k in / 1k out (cookbook lengths)" }, { value: "chat-1k-1k", label: "Chat 1k / 1k" }, { value: "reasoning-1k-8k", label: "Reasoning 1k / 8k" }], hint: "Starting value on the Submit page; also used by jobs files and API calls that leave it out" },
      { key: "max_agent_candidates", label: "Max recipe-agent candidates per job", type: "number", hint: "Ideas this job's agent search found. Approved recipes have the same limit, counted separately. 0 = none" },
    ],
  },
  {
    key: "agent", label: "Recipe agent",
    intro: "Searches GitHub and lmsys.org for serving recipes. Uses a self-hosted, OpenAI-compatible model.",
    fields: [
      { key: "enabled", label: "Recipe agent enabled", type: "bool", wide: true },
      { key: "llm_model_name", label: "Model name", type: "text", wide: true },
      { key: "llm_url", label: "Model URL", type: "text", wide: true, hint: "e.g. http://llm-host:8000/v1" },
      { key: "llm_api_key", label: "API key", type: "secret", wide: true, hint: "Stored encrypted." },
      { key: "github_token", label: "GitHub token (optional)", type: "secret", wide: true,
        hint: "Raises GitHub's search limit. Use a classic token with no scopes ticked, or a fine-grained one with \"Public repositories (read-only)\". Stored encrypted." },
    ],
  },
  {
    key: "profile_checks", label: "Model profiles",
    intro: "Every model profile is compared with Hugging Face, OpenRouter and SGLang's issues. Copied facts (a new prompt-file version, the OpenRouter provider count) are applied by themselves; a change to what the accuracy test sends waits for Accept or Keep current on the Models page. Jobs never wait for a check.",
    fields: [
      { key: "enabled", label: "Automatic profile checks", type: "bool" },
      { key: "check_every_hours", label: "Check every", type: "select", options: [
        { value: "6", label: "6 hours" }, { value: "12", label: "12 hours" }, { value: "24", label: "24 hours (daily)" }, { value: "48", label: "48 hours" }],
        hint: "A check that could not reach a source is tried again after an hour." },
    ],
  },
  {
    key: "utilization", label: "Utilization metrics",
    intro: "Weekly report metrics and their targets.",
    fields: [
      { key: "gpu_util_target_pct", label: "GPU utilization target (%)", type: "number", hint: "Share of GPU-hours that were busy (average use above 10%)" },
      { key: "models_validated_target_per_month", label: "Models validated target (per month)", type: "number" },
      { key: "job_completion_target_pct", label: "Job completion target (%)", type: "number" },
      { key: "peak_tflops", label: "GPU peak TFLOPS per GPU (for MFU)", type: "tflops", hint: "Dense (not sparse) tensor TFLOPS from NVIDIA's data sheet. MFU uses the BF16 value. H100, H200 and A100 always use their known value; this one is used for the other GPUs (B200, B300), so enter it here for those." },
    ],
  },
  {
    key: "eval_defaults", label: "Eval defaults",
    intro: "The last fallback: used only when neither the job form nor the model's profile sets a value. Thinking follows the model's own default unless the job form or the profile sets it; the seed is 42 and base models get 5 examples.",
    fields: [
      { key: "max_tokens", label: "Max tokens", type: "number", hint: "Empty = the model profile's value, else the server's limit" },
      { key: "temperature", label: "Temperature", type: "number" },
    ],
  },
  {
    key: "downloads", label: "Model downloads",
    intro: "Models go from Hugging Face to the download machine, then to the GPU servers. These are the defaults of every download.",
    fields: [
      { key: "hf_token", label: "Hugging Face token", type: "secret", hint: "Read access; needed for gated and private models. Stored encrypted; reaches the download machine only through a file it deletes at once" },
      { key: "hf_endpoint", advanced: true, label: "Hugging Face mirror", type: "text", hint: "Optional (HF_ENDPOINT), e.g. https://hf-mirror.example.com; empty = huggingface.co" },
      { key: "xet_high_performance", advanced: true, label: "Xet high-performance mode", type: "bool", hint: "HF_XET_HIGH_PERFORMANCE=1: faster on big links, uses more memory and CPU" },
      { key: "parallel_downloads", advanced: true, label: "Downloads at once (per download machine)", type: "number" },
      { key: "parallel_transfers", advanced: true, label: "Copies at once (per download machine)", type: "number" },
      { key: "keep_tmux_hours", advanced: true, label: "Keep finished tmux sessions (hours)", type: "number", hint: "To read the result in tmux afterwards; 0 = close at once" },
      { key: "download_machine", label: "Download machine", type: "download_machine", hint: "The server with internet access that downloads (role “Download machine”, Settings → GPU servers); empty = the only one" },
      { key: "download_dir", label: "Download folder", type: "text", hint: "On the download machine: each model goes to <this folder>/<model name>. Empty = the machine's models folder" },
      { key: "copy_dir", label: "Copy folder", type: "text", hint: "On the servers it is copied to: <this folder>/<model name>. Empty = each server's models folder" },
      { key: "https_proxy", advanced: true, label: "HTTPS proxy", type: "text", hint: "Optional, on the download machine: HTTPS_PROXY, e.g. http://proxy.example.com:3128" },
      { key: "http_proxy", advanced: true, label: "HTTP proxy", type: "text", hint: "Optional: HTTP_PROXY" },
      { key: "no_proxy", advanced: true, label: "No proxy for", type: "text", hint: "Optional: NO_PROXY, e.g. localhost,10.0.0.0/8,.internal" },
      { key: "ca_bundle", advanced: true, label: "CA bundle", type: "text", hint: "Optional: a file on the download machine, e.g. /etc/ssl/certs/ca-certificates.crt (sets SSL_CERT_FILE, REQUESTS_CA_BUNDLE, CURL_CA_BUNDLE)" },
      { key: "download_timeout_s", advanced: true, label: "Download timeout (seconds)", type: "number", hint: "Optional: HF_HUB_DOWNLOAD_TIMEOUT; empty = the Hugging Face CLI's own (10 s)" },
      { key: "disable_xet", advanced: true, label: "Turn off Xet (HF_HUB_DISABLE_XET=1)", type: "bool", hint: "Plain HTTP downloads, e.g. when a proxy blocks Xet" },
      { key: "use_sudo", advanced: true, label: "Run hf download with sudo", type: "bool", hint: "sudo -n -E: needs passwordless sudo; keeps the variables above and the token off the command line" },
      { key: "extra_env", advanced: true, label: "More environment variables", type: "lines", wide: true, hint: "Optional: one NAME=value per line, set for every download (e.g. HF_HUB_ETAG_TIMEOUT=60)" },
    ],
  },
];

===== FILE: src/ModelEval/pages/Trials/TrialDetailPage.tsx =====
// Trial page (agreed plan): a plain header, summary tiles, only the charts this trial actually measured, the
// accuracy table with what each check needed, then the configuration and launch command.
import { useState } from "react";
import { useParams } from "../../router";
import { useQuery } from "@tanstack/react-query";
import { Alert, Button, Card, CardBody, CardHeader, Col, Grid, Link, Loading, Row, Segmented, Table } from "../../ui";
import { CheckIcon, ChevronLeftIcon, CopyIcon } from "../../ui/icons";
import {
  Area, AreaChart, CartesianGrid, LabelList, Line, LineChart, ResponsiveContainer, Tooltip, XAxis, YAxis,
} from "recharts";
import { ApiError } from "../../../api/axiosInstance1";
import { trialsApi } from "../../api/endpoints/trials";
import AgentSource, { reasonWithoutUrl } from "../../components/common/AgentSource";
import type { ConditionRow, TrialDetail } from "../../api/jobs";
import { tpsUnit } from "../../api/perf";
import { TrialGpus } from "../../components/common/GpuTiles";
import Conditions from "../../components/job/Conditions";
import { SourceChip, StatusChip } from "../../components/common/Chips";
import {
  C, ChartLegend, ChartTitle, StatRow, StatTile, TipBox, niceRange, yScale, pctChange, tickFormat, signed, timeTicks, useAxis,
  useFirstAnimation, usersAxis, type Tone,
} from "../../components/common/chartKit";
import { copyText, accPct, dec, decText, ms, msNum, num, pp, usersText } from "../../utils/format";
import { AdviceLine, cardOf, pickAdvice, testThinking, useAgentRuns } from "../../components/agent/modelCard";
import { LiveLine, ServerLog } from "../../components/common/ServerLog";

type Ev = TrialDetail["evals"][number];

export default function TrialDetailPage() {
  const id = Number(useParams().id);
  const { data: t, isLoading, error } = useQuery({
    queryKey: ["trial", id], queryFn: () => trialsApi.get(id),
    // while it runs: live progress line and the server log tail
    refetchInterval: (q) => (q.state.data?.status === "running" ? 10000 : false),
  });
  if (isLoading) return <Loading />;
  // a 422 here means the address has no valid number (e.g. /trials/abc): for the reader that is "not found"
  if (error || !t) return <Alert tone="error">{error && !(error instanceof ApiError && error.status === 422) ? (error as Error).message : "Trial not found"}</Alert>;

  const isStability = t.phase === "stability";
  const isSpeed = t.benches.length > 0;
  const tpsSeries = t.series.find((s) => s.metric === "tps_per_gpu");
  const strip = t.series.find((s) => s.metric === "gpu_mem_used_gb") ?? t.series.find((s) => s.metric === "gpu_util_pct");

  return (
    <div>
      <Link to={`/jobs/${t.job_id}`} className="row text-sm" style={{ gap: 2, display: "inline-flex" }}>
        <ChevronLeftIcon size={16} /> Job #{t.job_id} · {t.job_model_name}
      </Link>
      <Card className="mt-12 mb-16">
        <CardBody>
          <Row gap={8} wrap style={{ rowGap: 8 }}>
            <h2 className="title-lg grow" style={{ minWidth: 200 }}>Trial {t.number} · {kindName(t)}</h2>
            <SourceChip source={t.source} /><StatusChip status={t.status} />
          </Row>
          <p className="text-sm muted mt-4">{whatItDid(t)}</p>
          {!!t.gpus?.length && <div className="mt-8"><TrialGpus gpus={t.gpus} all={t.job_gpus} /></div>}
          {t.agent_source && <div className="mt-4"><span className="text-xs muted">Idea found by the recipe agent on:</span>
            <AgentSource s={t.agent_source} maxWidth="none" /></div>}
          <LiveLine trial={t} />
          {t.failure_reason && <Alert tone="error" className="mt-12">{t.failure_reason}</Alert>}
          <ConditionWarnings rows={t.conditions ?? []} />
        </CardBody>
      </Card>

      <Tiles t={t} />

      {isStability && tpsSeries && (
        <Card className="mb-16"><CardBody>
          <SpeedOverTime title={minutesOf(t) ? `Speed during the ${minutesOf(t)} minutes` : "Speed during the run"}
            series={tpsSeries} strip={strip} averages />
        </CardBody></Card>
      )}

      {isSpeed ? <SpeedCharts t={t} /> : !isStability && <Alert tone="info" className="mb-16">{noSpeedYet(t)}</Alert>}

      {!isStability && tpsSeries && (
        <Card className="mb-16"><CardBody>
          <SpeedOverTime title={`During the run (${usersText(tpsSeries.concurrency ?? 64)}, every ${tpsSeries.interval_s} s)`}
            series={tpsSeries} strip={strip} averages={false} unit={unitOf(t)} />
        </CardBody></Card>
      )}

      {t.evals.length > 0 && <AccuracyCard t={t} />}

      <TestConditions t={t} />

      <Grid>
        <Col xs={12} md={5}>
          <Card className="h100"><CardBody>
            <CardHeader title="Configuration" />
            <dl className="kv" style={{ margin: 0 }}>
              {Object.entries(t.config).map(([k, v]) => {
                // the first trial has nothing to compare with: no "(was —)" on every line
                const changed = t.number > 1 && !!t.diff_from_previous && k in t.diff_from_previous;
                const was = changed ? t.diff_from_previous![k][0] : undefined;
                return (
                  <div key={k} className="contents">
                    <dt className="mono">{k}</dt>
                    <dd className={changed ? "fw-700" : undefined} style={{ wordBreak: "break-all" }}>
                      {String(v)}{changed && <span className="c-primary text-xs fw-500">{was === null || was === undefined ? "  (added)" : `  (was ${String(was)})`}</span>}
                    </dd>
                  </div>
                );
              })}
            </dl>
          </CardBody></Card>
        </Col>
        <Col xs={12} md={7}>
          <LaunchCommand command={t.command} deploy={t.deploy_command} logPath={t.log_path} />
        </Col>
      </Grid>

      <ServerLog text={t.log_tail} logPath={t.log_path} live={t.status === "running"} className="mt-16" />
    </div>
  );
}

// ---------------------------------------------------------------- words

function kindName(t: TrialDetail): string {
  if (t.phase === "baseline") return "accuracy baseline";
  if (t.phase === "A") return "accuracy check";
  if (t.phase === "stability") return "stability test";
  if (t.phase === "retest") return "re-test";
  if (t.phase === "fallback") return "fallback check";
  if (t.phase === "perf") return "AI Perf";
  if (t.phase === "B") return t.search_group === "start" ? "speed test · starting point" : `speed test · ${t.search_group === "guided" ? "guided search" : t.search_group ?? "search"}`;
  return t.phase;
}

function minutesOf(t: TrialDetail): number | null {
  const m = /(\d+)-min/.exec(t.planner_reason ?? "") ?? /(\d+) min/.exec(String(t.stability?.["Duration"] ?? ""));
  return m ? Number(m[1]) : null;
}

function whatItDid(t: TrialDetail): string {
  const full = reasonWithoutUrl(t.planner_reason, t.agent_source);
  // a failed trial's reason is appended to its plan ("…; failed during measurement: …") and shown in its own
  // red box, so the plan sentence leaves it out instead of wrapping the error inside a sentence
  const fail = t.failure_reason ? `; ${t.failure_reason}` : "";
  const r = fail && full.endsWith(fail) ? full.slice(0, -fail.length) : full;
  if (t.phase === "stability") {
    const m = /(\d+)-min stability test of trial (\d+)/.exec(r);
    const users = /(?:@ c|at )(\d+)/.exec(String(t.stability?.["Duration"] ?? ""))?.[1] ?? t.series[0]?.concurrency ?? 64;
    if (m) return `${m[1]} minutes at ${usersText(users)} on the winning config (trial ${m[2]}), then the final full GSM8K.`;
  }
  if (t.phase === "retest") return `${r}: the same config launched again, to check its speed number is real.`;
  if (t.phase === "baseline") return `${r}: the reference accuracy every faster config is compared with.`;
  return r;
}

/** Why a trial has no speed graphs: they are never just missing. */
function noSpeedYet(t: TrialDetail): string {
  if (t.phase === "baseline" || t.phase === "A")
    return "No speed graphs here: this trial checks accuracy only. Speed is measured in the speed search (Phase B).";
  if (["pending", "running"].includes(t.status)) return "No speed graphs yet: they appear when this trial's first speed test finishes.";
  if (t.status === "fail") return "No speed graphs: this trial ended before a speed test finished.";
  return "No speed graphs: this trial recorded no speed test.";
}

// ---------------------------------------------------------------- tiles

function evalNeeds(e: Ev, base: number | null): number | null {
  return e.limit_pp !== null && e.limit_pp !== undefined && base !== null ? base - e.limit_pp : null;
}

function evalTone(e: Ev): Tone {
  if (e.mode === "quick" && (e.limit_pp === null || e.limit_pp === undefined)) return "neutral";   // older result: rule unknown
  return e.passed === null ? "neutral" : e.passed ? "good" : "bad";
}

function cutTone(rate: number | null, limit: number | null): Tone {
  if (rate === null || limit === null) return "neutral";
  return rate > limit ? "bad" : rate >= 0.8 * limit ? "warn" : "good";
}

/** AI Perf on a model already running somewhere: Model Eval launched nothing. */
const onEndpoint = (t: TrialDetail) => !!t.command?.startsWith("deployed endpoint ");
/** Speeds are per GPU, except on a deployed endpoint whose GPU count nobody gave. */
const unitOf = (t: TrialDetail) => tpsUnit(!onEndpoint(t) || !!t.config.gpus);

function Tiles({ t }: { t: TrialDetail }) {
  const base = t.base_accuracy ?? null;
  const full = t.evals.find((e) => e.mode === "full");
  const main = full ?? t.evals[0];
  const cut = t.evals.map((e) => e.truncation_rate).filter((x): x is number => x !== null);
  const worstCut = cut.length ? Math.max(...cut) : null;
  const lim = t.truncation_limit ?? null;
  const tiles: JSX.Element[] = [];
  const st = t.stability;

  if (st) {
    const drift = parseFloat(String(st["TPS drift"]));
    const mem = parseFloat(String(st["GPU memory growth"]));
    // jobs before this rule have no second-half figure: they failed on the total alone, and keep that result
    const half = st["GPU memory growth, second half"];
    const levelled = !!st["GPU memory note"];
    const errors = Number(st["Errors / crashes"]);
    const ratio = Number(st["TTFT p95 ratio (end / start)"]);
    tiles.push(<StatTile key="res" label="Result" value={String(st["Result"]) === "pass" ? "Pass" : "Fail"}
      valueTone={String(st["Result"]) === "pass" ? "good" : "bad"} note={decText(String(st["Duration"] ?? ""))} />);
    tiles.push(<StatTile key="drift" label="Speed drift" value={decText(String(st["TPS drift"]))}
      tone={Math.abs(drift) > 10 ? "bad" : "good"} note={Math.abs(drift) > 10 ? "limit ±10%" : "steady (limit ±10%)"} />);
    tiles.push(<StatTile key="err" label="Errors / crashes" value={String(errors)} tone={errors ? "bad" : "good"}
      note={errors ? "must be 0" : "none"} />);
    tiles.push(<StatTile key="mem" label="GPU memory growth" value={decText(String(st["GPU memory growth"]))}
      tone={mem >= 4 && !levelled ? "bad" : "good"}
      note={mem < 4 ? "no leak (limit 4 GiB)" : levelled ? "rose early, then level" : half ? `${decText(String(half))} in the second half` : "limit under 4 GiB"} />);
    if (!Number.isNaN(ratio))
      tiles.push(<StatTile key="ttft" label="TTFT p95 end ÷ start" value={`${dec(ratio)}×`} tone={ratio > 1.2 ? "bad" : "good"}
        note="limit 1.2×" />);
  }
  if (t.benches.length) {
    const b = t.benches.find((x) => x.concurrency === t.goal_concurrency) ?? t.benches[t.benches.length - 1];
    tiles.push(<StatTile key="tps" label={`${unitOf(t)} · ${usersText(b.concurrency)}`} value={num(b.tps_per_gpu)} />);
    tiles.push(<StatTile key="ttftb" label={`TTFT p95 · ${usersText(b.concurrency)}`} value={ms(b.ttft_ms?.p95)} />);
    tiles.push(<StatTile key="tpot" label={`TPOT p95 · ${usersText(b.concurrency)}`} value={ms(b.tpot_ms?.p95)} />);
    if (b.accept_length != null) {
      // the speed test's made-up prompts are easier for a draft model than real text: show the real figure beside it
      const real = t.evals.find((e) => e.accept_length != null)?.accept_length ?? null;
      const over = real != null && b.accept_length >= 1.2 * real;
      tiles.push(<StatTile key="acc" label="Accept length · speed test" value={dec(b.accept_length)}
        tone={over ? "warn" : "neutral"}
        note={real == null ? undefined : over ? `${dec(real)} on GSM8K: speed likely overstated` : `${dec(real)} on GSM8K`} />);
    }
  }
  if (main && main.accuracy !== null) {
    const needs = evalNeeds(main, base);
    tiles.push(<StatTile key="gsm" label={main.mode === "full" ? (st ? "Final GSM8K" : "GSM8K · full") : "GSM8K · quick"}
      value={accPct(main.accuracy)} tone={evalTone(main)}
      note={needs !== null ? `needs ≥ ${accPct(needs)}` : main.delta_pp !== null ? `${pp(main.delta_pp)} vs base` : undefined} />);
  }
  if (worstCut !== null) {
    const tone = cutTone(worstCut, lim);
    tiles.push(<StatTile key="cut" label="Cut-off answers" value={`${(worstCut * 100).toFixed(1)}%`} tone={tone}
      note={lim !== null ? `limit ${(lim * 100).toFixed(0)}%${tone === "warn" ? " · close" : tone === "bad" ? " · over" : ""}` : undefined} />);
  }
  return tiles.length ? <StatRow>{tiles}</StatRow> : null;
}

// ---------------------------------------------------------------- charts

const mmssWords = (s: number) => (s >= 60 && s % 60 === 0 ? `${s / 60} min` : `${s} s`);
const mmss = (s: number) => { const r = Math.round(s); return `${Math.floor(r / 60)}:${String(r % 60).padStart(2, "0")}`; };
const avg = (xs: number[]) => xs.reduce((a, b) => a + b, 0) / (xs.length || 1);

function SpeedOverTime({ title, series, strip, averages, unit = tpsUnit(true) }: {
  title: string; series: TrialDetail["series"][number]; strip?: TrialDetail["series"][number]; averages: boolean; unit?: string;
}) {
  const ax = useAxis();
  const animate = useFirstAnimation();
  const raw = series.points.map(([sec, v]) => ({ sec, v }));
  if (raw.length < 2) {
    // one reading is not a line over time: say what was measured instead of drawing a lone dot
    return (
      <ChartTitle title={title} sub={raw.length
        ? `Only one reading was taken during the run (${num(raw[0].v)} ${unit}), too few to draw over time.`
        : "No readings were taken during the run."} />
    );
  }
  const k = Math.max(1, Math.round(120 / (series.interval_s || 10)));       // readings in ~2 minutes
  const showAvg = averages && raw.length >= 2 * k + 1;
  const start = showAvg ? avg(raw.slice(0, k).map((p) => p.v)) : null;
  const end = showAvg ? avg(raw.slice(-k).map((p) => p.v)) : null;
  const winMin = Math.round((k * (series.interval_s || 10)) / 60);
  // the average lines are drawn only over the readings they average (first / last window)
  const pts = raw.map((p, i) => ({ ...p, s: showAvg && i < k + (k === 1 ? 1 : 0) ? start : null,
                                    e: showAvg && i >= raw.length - k - (k === 1 ? 1 : 0) ? end : null }));
  const vals = pts.map((p) => p.v);
  // 4 equal round steps around the data, never uneven marks
  const yAxis = niceRange(Math.min(...vals), Math.max(...vals));
  const isMem = strip?.metric === "gpu_mem_used_gb";
  const stripPts = (strip?.points ?? []).map(([sec, v]) => ({ sec, v }));
  // stability: the memory axis is zoomed to the readings, so a rise of a few GiB can be seen (from 0 it looks flat)
  const zoom = isMem && showAvg && stripPts.length > 1;
  const stripLow = zoom ? Math.max(0, Math.floor((Math.min(...stripPts.map((p) => p.v)) - 2) / 5) * 5) : 0;
  const stripTop = zoom ? Math.ceil((Math.max(...stripPts.map((p) => p.v)) + 2) / 5) * 5 : isMem ? Math.max(1, Math.ceil(Math.max(...stripPts.map((p) => p.v), 0) * 1.15 / 10) * 10) : 100;
  const maxSec = Math.max(...pts.map((p) => p.sec), ...stripPts.map((p) => p.sec), 0);
  const ticks = timeTicks(maxSec);   // even time marks (every 30 s, 1, 2, 5 … min): no odd last mark
  const xProps = { dataKey: "sec", type: "number" as const, domain: [0, Math.max(maxSec, ticks[ticks.length - 1] ?? 0)],
                   ticks, tickFormatter: mmss, tick: ax.tick, axisLine: false, tickLine: false };
  const sub = showAvg
    ? <>{unit}, measured every {mmssWords(series.interval_s)}. Dashed lines = average of the first and last {winMin > 0 ? `${winMin} minute${winMin === 1 ? "" : "s"}` : "readings"}{start && end
        ? <> ({num(start)} → {num(end)}, <b>{signed(pctChange(end, start))}%</b>)</> : null}; close together means no slowdown.</>
    : <>{unit} while the benchmark ran, measured every {mmssWords(series.interval_s)}.</>;
  return (
    <div>
      <ChartTitle title={title} sub={sub} />
      <ChartLegend items={[{ label: unit, color: C.blue, shape: "line" },
        ...(showAvg ? [{ label: "start / end average", color: C.grey, shape: "dash" as const }] : []),
        ...(strip ? [{ label: isMem ? "GPU memory used (GiB)" : "GPUs busy (%)", color: C.aqua, shape: "square" as const }] : [])]} />
      <ResponsiveContainer width="100%" height={220}>
        <LineChart data={pts} margin={{ top: 16, right: 16, bottom: strip ? 10 : 0, left: 4 }} syncId={`t${series.metric}`}>
          <CartesianGrid {...ax.grid} />
          <XAxis {...xProps} hide={!!strip} />
          <YAxis domain={yAxis.domain} ticks={yAxis.ticks} interval={0} tick={ax.tick} axisLine={false} tickLine={false} width={56}
                 tickFormatter={tickFormat(yAxis.ticks)} />
          <Tooltip cursor={{ stroke: ax.c.grid }} content={({ active, payload }) => {
            const p = active && payload?.length ? (payload[0].payload as { sec: number; v: number }) : null;
            return p ? <TipBox title={`at ${mmss(p.sec)}`} lines={[`${num(p.v)} ${unit}`,
              start ? `${signed(pctChange(p.v, start))}% vs the start average` : ""]} /> : null;
          }} />
          {showAvg && <Line dataKey="s" stroke={C.grey} strokeWidth={1.5} strokeDasharray="5 4" dot={false} activeDot={false}
                isAnimationActive={false} connectNulls={false}>
            <LabelList dataKey="s" content={(p: { x?: number | string; y?: number | string; index?: number }) => (p.index === 0 && start !== null
              ? <text x={Number(p.x ?? 0) + 2} y={Number(p.y ?? 0) - 7} fontSize={11} fill={ax.c.ink}>start {num(start)}</text> : null)} />
          </Line>}
          {showAvg && <Line dataKey="e" stroke={C.grey} strokeWidth={1.5} strokeDasharray="5 4" dot={false} activeDot={false}
                isAnimationActive={false} connectNulls={false}>
            <LabelList dataKey="e" content={(p: { x?: number | string; y?: number | string; index?: number }) => (p.index === pts.length - 1 && end !== null
              ? <text x={Number(p.x ?? 0) - 2} y={Number(p.y ?? 0) - 7} fontSize={11} fill={ax.c.ink} textAnchor="end">end {num(end)}</text> : null)} />
          </Line>}
          <Line type="monotone" dataKey="v" stroke={C.blue} strokeWidth={2} activeDot={{ r: 5 }}
                dot={raw.length <= 30 ? { r: 3.5, fill: C.blue, stroke: ax.c.surface, strokeWidth: 1.5 } : false}
                isAnimationActive={animate} animationDuration={700} />
        </LineChart>
      </ResponsiveContainer>
      {strip && stripPts.length > 0 && (
        <ResponsiveContainer width="100%" height={90}>
          <AreaChart data={stripPts} margin={{ top: 8, right: 16, bottom: 0, left: 4 }} syncId={`t${series.metric}`}>
            <CartesianGrid {...ax.grid} />
            <XAxis {...xProps} />
            <YAxis domain={[stripLow, stripTop]} ticks={[stripLow, stripTop]} tick={ax.tick} axisLine={false} tickLine={false} width={56}
                   tickFormatter={(v: number) => (isMem ? num(Math.round(v)) : `${v}%`)} />
            <Tooltip cursor={{ stroke: ax.c.grid }} content={({ active, payload }) => {
              const p = active && payload?.length ? (payload[0].payload as { sec: number; v: number }) : null;
              return p ? <TipBox title={`at ${mmss(p.sec)}`} lines={[isMem ? `GPU memory used ${p.v.toFixed(1)} GiB` : `GPUs busy ${Math.round(p.v)}%`]} /> : null;
            }} />
            <Area type="monotone" dataKey="v" stroke={C.aqua} fill={C.aqua} fillOpacity={zoom ? 0 : 0.12} strokeWidth={1.5}
                  isAnimationActive={animate} animationDuration={700} />
          </AreaChart>
        </ResponsiveContainer>
      )}
    </div>
  );
}

function SpeedCharts({ t }: { t: TrialDetail }) {
  const ax = useAxis();
  const animate = useFirstAnimation();
  const unit = unitOf(t);
  const perGpu = unit === tpsUnit(true);
  const rows = t.benches.map((b) => ({ users: b.concurrency, tps: b.tps_per_gpu, ttft: b.ttft_ms?.p95 ?? null, tpot: b.tpot_ms?.p95 ?? null }));
  const hasAccept = t.benches.some((b) => b.accept_length !== null && b.accept_length !== undefined);
  const charts = [
    { key: "tps", title: `Throughput (${unit})`, sub: "higher is better", color: C.blue, fmt: (v: number) => num(v) },
    { key: "ttft", title: "Time to first token (TTFT, p95)", sub: "ms, lower is better", color: C.orange, fmt: (v: number) => msNum(v) },
    { key: "tpot", title: "Time per output token (TPOT, p95)", sub: "ms, lower is better", color: C.aqua, fmt: (v: number) => msNum(v) },
  ] as const;
  return (
    <>
      <Grid className="mb-16">
        {charts.map((c) => (
          <Col xs={12} md={4} key={c.key}>
            <Card className="h100"><CardBody>
              <ChartTitle title={c.title} sub={`${c.sub}, by number of users`} />
              <ResponsiveContainer width="100%" height={200}>
                <LineChart data={rows} margin={{ top: 18, right: 14, bottom: 0, left: 0 }}>
                  <CartesianGrid {...ax.grid} />
                  <XAxis {...usersAxis(ax.tick)} />
                  <YAxis tick={ax.tick} axisLine={false} tickLine={false} width={52}
                         {...yScale(Math.max(0, ...rows.map((r) => Number(r[c.key] ?? 0))))} />
                  <Tooltip cursor={{ stroke: ax.c.grid }} content={({ active, payload }) => {
                    const p = active && payload?.length ? (payload[0].payload as Record<string, number>) : null;
                    return p ? <TipBox title={`${usersText(p.users)} at once`} lines={[`${num(p.tps)} ${unit}`,
                      `TTFT p95 ${ms(p.ttft)}`, ...(p.tpot != null ? [`TPOT p95 ${ms(p.tpot)}`] : [])]} /> : null;
                  }} />
                  <Line type="monotone" dataKey={c.key} stroke={c.color} strokeWidth={2} connectNulls
                        dot={{ r: 4, fill: c.color, stroke: ax.c.surface, strokeWidth: 2 }}
                        isAnimationActive={animate} animationDuration={700}>
                    <LabelList dataKey={c.key} position="top" offset={8} fontSize={11} fill={ax.c.ink}
                               formatter={(v: number | null) => (v === null ? "" : c.fmt(v))} />
                  </Line>
                </LineChart>
              </ResponsiveContainer>
            </CardBody></Card>
          </Col>
        ))}
      </Grid>
      <Card className="mb-16"><CardBody>
        <CardHeader title="Benchmark numbers" />
        <Table dense>
          <thead><tr><th>Users</th>{perGpu && <th className="right">tok/s per GPU</th>}<th className="right">Total tok/s</th>
            <th className="right">TTFT p50 / p95</th><th className="right">TPOT p50 / p95</th>
            {hasAccept && <th className="right">Accept length</th>}</tr></thead>
          <tbody>{t.benches.map((b) => (
            <tr key={b.concurrency}><td>{b.concurrency}{perGpu && <span className="muted"> · {b.num_gpus} GPU{b.num_gpus === 1 ? "" : "s"}</span>}</td>
              {perGpu && <td className="right num fw-600">{num(b.tps_per_gpu)}</td>}<td className="right num">{num(b.tps_total)}</td>
              <td className="right num">{msNum(b.ttft_ms?.p50) || "?"} / {ms(b.ttft_ms?.p95)}</td>
              <td className="right num">{b.tpot_ms?.p50 != null || b.tpot_ms?.p95 != null ? `${msNum(b.tpot_ms?.p50) || "?"} / ${msNum(b.tpot_ms?.p95) || "?"} ms` : "—"}</td>
              {hasAccept && <td className="right num">{dec(b.accept_length)}</td>}</tr>
          ))}</tbody>
        </Table>
      </CardBody></Card>
    </>
  );
}

// ---------------------------------------------------------------- accuracy

/** The settings line: every sampling / thinking setting the check ran with, never cut off. */
export function settingsLine(harness: string | null, s: Record<string, unknown> | null | undefined): string {
  const parts: string[] = [];
  const tool = (harness ?? "").split(" + ")[0].trim();
  if (tool) parts.push(tool);
  const st = s ?? {};
  const names: [string, string][] = [["temperature", "temperature"], ["top_p", "top_p"], ["top_k", "top_k"], ["min_p", "min_p"],
    ["presence_penalty", "presence penalty"], ["repetition_penalty", "repetition penalty"], ["max_tokens", "max tokens"]];
  for (const [k, label] of names)
    if (st[k] !== undefined && st[k] !== null) parts.push(`${label} ${k === "max_tokens" ? num(Number(st[k])) : String(st[k])}`);
  const ctk = (st.chat_template_kwargs ?? {}) as Record<string, unknown>;
  const thinking = st.thinking === "on" || ctk.enable_thinking === true ? "on"
    : st.thinking === "off" || ctk.enable_thinking === false ? "off" : null;
  if (thinking) parts.push(`thinking ${thinking}`);
  const effort = st.reasoning_effort ?? ctk.reasoning_effort;
  if (effort) parts.push(`reasoning effort ${String(effort)}`);
  // every other chat-template field that was sent (e.g. DeepSeek's "thinking": false), as sent
  for (const [k, v] of Object.entries(ctk))
    if (!["enable_thinking", "reasoning_effort"].includes(k)) parts.push(`${k.replace(/_/g, " ")} ${typeof v === "object" ? JSON.stringify(v) : String(v)}`);
  if ((harness ?? "").startsWith("few_shot") && st.few_shot) parts.push(`${String(st.few_shot)}-shot`);
  if (st.temperature === undefined) parts.push("temperature: server default");
  return parts.join(" · ");
}

/** The maker's sampling advice from the model card, next to what this check sent (differences in amber). */
function CardAdvice({ jobId, settings }: { jobId: number; settings: Record<string, unknown> | null | undefined }) {
  const card = cardOf(useAgentRuns(jobId).data);
  const st = settings ?? {};
  const thinking = testThinking(st) ?? "off";
  const advice = pickAdvice(card?.sampling, thinking);
  return advice ? <AdviceLine advice={advice} used={st} url={card?.url} /> : null;
}

function AccuracyCard({ t }: { t: TrialDetail }) {
  const base = t.base_accuracy ?? null;
  const lim = t.truncation_limit ?? null;
  const hasInvalid = t.evals.some((e) => e.invalid_rate !== null);
  const lines = [...new Set(t.evals.map((e) => settingsLine(e.harness, e.settings)))];
  const near = t.evals.some((e) => e.truncation_rate !== null && lim !== null && e.truncation_rate >= 0.8 * lim);
  const color = (tone: Tone) => (tone === "good" ? "c-success" : tone === "bad" ? "c-error" : tone === "warn" ? "c-warning" : "");
  return (
    <Card className="mb-16"><CardBody>
      <ChartTitle title="Accuracy" sub={lines.join("  |  ")} />
      <CardAdvice jobId={t.job_id} settings={t.evals[0]?.settings} />
      <Table dense wrapClassName="mt-12">
        <thead><tr><th>Test</th><th className="right">Score</th><th className="right">Needs</th>
          <th className="right">vs base</th><th className="right">Cut-off</th>
          {hasInvalid && <th className="right">No answer</th>}</tr></thead>
        <tbody>{t.evals.map((e, i) => {
          const needs = evalNeeds(e, base);
          return (
            <tr key={i}>
              <td>{e.dataset.toUpperCase()} · {e.mode === "full" ? "full" : t.phase === "stability" ? "quick after the run" : "quick"} · {num(e.num_examples)}{e.harness?.includes("borderline") ? " (mean of 2 runs)" : ""}</td>
              <td className={`right nowrap num fw-600 ${color(evalTone(e))}`}>{accPct(e.accuracy)}</td>
              <td className="right nowrap num">{needs !== null ? `≥ ${accPct(needs)}` : "—"}</td>
              <td className="right nowrap num">{e.delta_pp !== null ? pp(e.delta_pp) : "—"}</td>
              <td className={`right nowrap num ${color(cutTone(e.truncation_rate, lim))}`}>{e.truncation_rate !== null ? `${(e.truncation_rate * 100).toFixed(1)}%` : "—"}</td>
              {hasInvalid && <td className="right num">{e.invalid_rate !== null ? `${(e.invalid_rate * 100).toFixed(1)}%` : "—"}</td>}
            </tr>
          );
        })}</tbody>
      </Table>
      {near && lim !== null && (
        <p className="text-sm c-warning mt-8">
          Cut-off answers are close to the {(lim * 100).toFixed(0)}% limit: answers that hit the token limit, usually the model repeating itself.
        </p>
      )}
      <p className="text-xs muted mt-8">
        Needs = the base score minus the allowed drop (full test: the tolerance; quick test: tolerance + a margin for its smaller sample).
      </p>
    </CardBody></Card>
  );
}

// ---------------------------------------------------------------- launch command

function LaunchCommand({ command, deploy, logPath }: { command: string | null; deploy?: string | null; logPath: string | null }) {
  const [copied, setCopied] = useState<string | null>(null);
  // what is shown is exactly what the button copies: the deploy form by default (no job / trial numbers, no
  // model-eval labels or test folders), or the command exactly as this trial ran
  const [which, setWhich] = useState<"deploy" | "exact">("deploy");
  const shown = which === "deploy" && deploy ? deploy : command;
  if (command?.startsWith("deployed endpoint ")) return (      // AI Perf on a model already running: nothing was launched
    <Card className="h100"><CardBody>
      <CardHeader title="Launch command" />
      <p className="text-sm muted">None: the model was already running, so Model Eval did not start it. Its server log stays with whoever runs it.</p>
    </CardBody></Card>
  );
  const copy = (text: string, key: string) => void copyText(text).then((ok) => {
    if (ok) { setCopied(key); setTimeout(() => setCopied(null), 1500); }
  });
  return (
    <Card className="h100"><CardBody>
      <CardHeader title="Launch command" right={shown && (
        <Row gap={8} wrap>
          {command && deploy && <Segmented size="sm" value={which} onChange={(v) => setWhich(v as "deploy" | "exact")}
            items={[{ value: "deploy", label: "To deploy" }, { value: "exact", label: "Exactly as tested" }]} />}
          <Button size="sm" variant="outline" startIcon={copied === which ? <CheckIcon size={14} /> : <CopyIcon size={14} />}
            onClick={() => copy(shown, which)}>{copied === which ? "Copied" : "Copy"}</Button>
        </Row>
      )} />
      <pre className="codebox dark" style={{ wordBreak: "break-all" }}>{shown ?? "Not available: the trial did not start a server."}</pre>
      {shown && (
        <p className="text-xs muted mt-8">
          {which === "deploy" && deploy
            ? "Every tested setting, with a container name and served model name of its own and port 30000; without this trial's number, its test folders and the model-eval labels. Check the GPU numbers for where you deploy."
            : "Exactly as this trial ran, for reproducing it: with its container name, labels and test folders, the Dashboard counts it as one of our tests while its job is still running. To deploy, use “To deploy”."}
        </p>
      )}
      {logPath && <p className="text-xs muted mt-8">Server log: <span className="mono">{logPath}</span></p>}
    </CardBody></Card>
  );
}

// ---------------------------------------------------------------- test conditions

/** Anything about the conditions that makes the numbers less trustworthy, at the top of the page. */
function ConditionWarnings({ rows }: { rows: ConditionRow[] }) {
  const warn = rows.filter((r) => r.warn);
  if (!warn.length) return null;
  return (
    <Alert tone="warning" className="mt-12">
      Check the test conditions: {warn.map((r) => `${r.label.toLowerCase()} ${r.value}`).join("; ")}.{" "}
      <Link href="#test-conditions">See below</Link>
    </Alert>
  );
}

/** What the trial ran on and how it was measured: hardware, software, the settings SGLang used, the speed and
 *  accuracy tests, timing. One wording with the report and "Copy as text" (built by the backend). */
function TestConditions({ t }: { t: TrialDetail }) {
  const [copied, setCopied] = useState(false);
  const rows = t.conditions ?? [];
  const settings = Object.entries(t.server_settings ?? {}).sort(([a], [b]) => a.localeCompare(b));
  // the page shows what matters; the copied text has every line recorded and every setting SGLang reported
  const everything = [t.conditions_text, settings.length > 0 && [`All ${settings.length} settings SGLang reported`,
    ...settings.map(([k, v]) => `  ${k} = ${v === null ? "None" : typeof v === "object" ? JSON.stringify(v) : String(v)}`)].join("\n")].filter(Boolean).join("\n\n");
  return (
    <Card className="mb-16" id="test-conditions"><CardBody>
      <CardHeader title="Test conditions"
        sub="What this trial ran on and how it was measured"
        right={t.conditions_text && (
          <Button size="sm" variant="outline" title="Every recorded detail, and every setting SGLang reported" startIcon={copied ? <CheckIcon size={14} /> : <CopyIcon size={14} />} onClick={() => {
            const text = `Trial ${t.number} · job #${t.job_id} · ${t.job_model_name}\n\n${everything}`;
            void copyText(text).then((ok) => { if (ok) { setCopied(true); setTimeout(() => setCopied(false), 1500); } });
          }}>{copied ? "Copied" : "Copy as text"}</Button>
        )} />
      {!rows.length ? (
        <p className="text-sm muted">Not recorded: this trial did not start a server.</p>
      ) : (
        <>
          {!t.conditions_full && (
            <Alert tone="info" className="mb-12">This trial ran before test conditions were recorded: only what was stored then is shown.</Alert>
          )}
          <Conditions rows={rows} />
        </>
      )}
    </CardBody></Card>
  );
}

===== FILE: src/ModelEval/portal.ts =====
// Dialogs, menus and tooltips are drawn at the end of <body>. They need Model Eval's styles too, so they go into one
// element with the id those styles are limited to (see styles/index.scss).
const ID = "model-eval-portal";

export function portalRoot(): HTMLElement {
  let el = document.getElementById(ID);
  if (!el) {
    el = document.createElement("div");
    el.id = ID;
    document.body.appendChild(el);
  }
  return el;
}

===== FILE: src/ModelEval/queryClient.ts =====
import { QueryClient } from "@tanstack/react-query";
import { SIGNED_OUT } from "./config";

export const queryClient = new QueryClient({
  defaultOptions: { queries: { retry: 1, refetchOnWindowFocus: false } },
});

/** The session ended: show the sign-in page and drop everything that was loaded for this user. */
export function signedOut(): void {
  queryClient.setQueryData(["me"], null);
  queryClient.removeQueries({ predicate: (q) => q.queryKey[0] !== "me" });
}

window.addEventListener(SIGNED_OUT, signedOut);

===== FILE: src/ModelEval/router.tsx =====
// Model Eval's pages link to each other by short paths ("/jobs/12"). Inside SemcoEval they live under MODEL_EVAL_BASE,
// so these versions of the react-router pieces add that prefix when a page links or navigates, and take it off when a
// page asks where it is. Pages import from this file instead of "react-router-dom".
import { forwardRef, useCallback, useMemo } from "react";
import * as RR from "react-router-dom";
import type { LinkProps, NavigateOptions, NavigateProps, To } from "react-router-dom";
import { MODEL_EVAL_BASE } from "./config";

export { Outlet, Route, Routes, useParams, useSearchParams } from "react-router-dom";

/** "/jobs/12" → "/app/model-eval/jobs/12"; relative paths ("?tab=x", "#part") stay as they are. */
export function inApp(to: To): To {
  if (typeof to !== "string") return to.pathname?.startsWith("/") ? { ...to, pathname: inApp(to.pathname) as string } : to;
  if (!to.startsWith("/")) return to;
  return to === "/" ? MODEL_EVAL_BASE : MODEL_EVAL_BASE + to;
}

export const Link = forwardRef<HTMLAnchorElement, LinkProps>(function Link({ to, ...rest }, ref) {
  return <RR.Link ref={ref} to={inApp(to)} {...rest} />;
});

export function Navigate({ to, ...rest }: NavigateProps) {
  return <RR.Navigate to={inApp(to)} {...rest} />;
}

export function useNavigate() {
  const navigate = RR.useNavigate();
  return useCallback((to: To, options?: NavigateOptions) => navigate(inApp(to), options), [navigate]);
}

/** The location with the prefix taken off: "/jobs/12" on /app/model-eval/jobs/12. */
export function useLocation() {
  const loc = RR.useLocation();
  return useMemo(() => ({ ...loc, pathname: loc.pathname.slice(MODEL_EVAL_BASE.length).replace(/\/+$/, "") || "/" }), [loc]);
}

===== FILE: src/ModelEval/session.ts =====
// Model Eval has its own sign-in (a session cookie of its backend). When the user logs out of SemcoEval, that session
// ends too, so the next person on this computer does not get it. Called from components/layout/Sidebar.tsx.
import { authApi } from "./api/endpoints/auth";
import { SIGNED_OUT } from "./config";

export function endModelEvalSession(): void {
  window.dispatchEvent(new Event(SIGNED_OUT));
  authApi.logout().catch(() => { /* backend not reachable: nothing to end */ });
}

===== FILE: src/ModelEval/styles/_app.scss =====
@use "variables" as *;
@use "helpers" as *;

/* ==========================================================================
   Base, layout helpers and components. Every colour, shadow and font comes from _variables.scss.
   ========================================================================== */

/* 2. Base ------------------------------------------------------------------ */
*, *::before, *::after { box-sizing: border-box; }
h1, h2, h3, h4, h5, h6, p { margin: 0; }
ul, ol { margin: 0; padding-left: 20px; }
button, input, select, textarea { font: inherit; color: inherit; }
b, strong { font-weight: 600; }
hr { border: 0; }
::selection { background: color-mix(in srgb, $signal-active 22%, transparent); color: $ink; }
:focus-visible { outline: 2px solid $signal-active; outline-offset: 2px; border-radius: 4px; }
code, pre, .mono { font-family: $font-mono; font-size: 0.85em; }
pre { margin: 0; }
svg.icon { flex: none; display: inline-block; vertical-align: middle; }

/* thin, quiet scrollbars */
* { scrollbar-width: thin; scrollbar-color: $ink-3 transparent; }
::-webkit-scrollbar { width: 10px; height: 10px; }
::-webkit-scrollbar-thumb { background: $ink-3; border-radius: 10px; border: 3px solid transparent; background-clip: content-box; }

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
.title-lg { font-family: $font-display; font-size: 24px; font-weight: 700; letter-spacing: -0.025em; line-height: 1.25; }
.title { font-family: $font-display; font-size: 16px; font-weight: 700; letter-spacing: -0.015em; line-height: 1.35; }
.subtitle { font-size: 13px; font-weight: 600; letter-spacing: 0.01em; }
.text { font-size: 14px; }
.text-sm { font-size: 13px; line-height: 1.55; }
.text-xs { font-size: 12px; line-height: 1.45; }
.text-2xs { font-size: 11px; line-height: 1.4; }
.overline { font-size: 11px; font-weight: 650; letter-spacing: 0.1em; text-transform: uppercase; color: $ink-3; }
.muted { color: $ink-2; }
.faint { color: $ink-3; }
.fw-500 { font-weight: 500; } .fw-600 { font-weight: 600; } .fw-700 { font-weight: 700; }
.num { font-variant-numeric: tabular-nums; }
.nowrap { white-space: nowrap; }
.truncate { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; min-width: 0; }
.break { word-break: break-word; overflow-wrap: anywhere; }
.right { text-align: right; }
.tc { text-align: center; }
.pre { white-space: pre-wrap; }
.c-primary { color: $signal-active; } .c-success { color: $ok; } .c-warning { color: $amber-ink; }
.c-error { color: $danger-text; } .c-info { color: $sky-text; } .c-accent { color: $sky-text; }

/* 4. Components ------------------------------------------------------------ */

/* card */
.card {
  position: relative;
  background: $card;
  border: 1px solid $line;
  border-radius: var(--radius-lg);
  box-shadow: $shadow-2;
  min-width: 0;
  transition: box-shadow 0.25s var(--ease), border-color 0.25s;
}
.card-flat { box-shadow: none; }
.card-body { padding: 22px 24px; }
.card-body > :last-child { margin-bottom: 0; }
@media (max-width: 599px) { .card-body { padding: 16px; } }
.card-head { margin-bottom: 16px; }
.card-title {
  font-family: $font-display; font-size: 15.5px; font-weight: 700; letter-spacing: -0.015em; line-height: 1.4;
  display: flex; align-items: center; gap: 9px;
}
.card-title::before {
  content: ""; width: 4px; height: 15px; border-radius: 4px; flex: none;
  background: $signal-active;
}
.panel { border: 1px solid $line; border-radius: var(--radius); background: $paper; }

.divider { height: 1px; background: $line; margin: 18px 0; }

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
.btn-solid { background: $ink-solid; color: #fff; border-color: $ink-solid; }
.btn-solid:hover { background: $ink-solid-hover; border-color: $ink-solid-hover; }
.btn-outline { background: $card; color: $ink; border-color: $line; box-shadow: $shadow-1; }
.btn-outline:hover { background: $paper; border-color: color-mix(in srgb, $signal-active 45%, $ink-3); color: $signal-active; }
.btn-ghost { background: transparent; color: $signal-active; }
.btn-ghost:hover { background: $wash; }
.btn-soft { background: $wash; color: $signal-active; }
.btn-soft:hover { background: color-mix(in srgb, $signal-active 18%, transparent); }
.btn-danger { background: $danger; color: #fff; box-shadow: none; }
.btn-danger:hover { filter: brightness(1.06); }
.btn:disabled, .btn.is-disabled { opacity: 0.5; cursor: not-allowed; box-shadow: none; filter: none; }

.btn-group { display: inline-flex; }
.btn-group > .btn { border-radius: 0; margin-left: -1px; }
.btn-group > .btn:first-child { border-radius: var(--radius-sm) 0 0 var(--radius-sm); margin-left: 0; }
.btn-group > .btn:last-child { border-radius: 0 var(--radius-sm) var(--radius-sm) 0; }
.btn-group > .btn:hover { position: relative; z-index: 1; }

.icon-btn {
  display: inline-grid; place-items: center; width: 38px; height: 38px; border-radius: 10px;
  border: 0; background: transparent; color: $ink-2; cursor: pointer; transition: background-color 0.15s, color 0.15s;
}
.icon-btn-sm { width: 30px; height: 30px; border-radius: 8px; }
.icon-btn:hover { background: $paper; color: $ink; }

/* links */
.link { color: $signal-active; text-decoration: none; font-weight: 550; cursor: pointer; border-radius: 3px; }
.link:hover { text-decoration: underline; text-underline-offset: 3px; text-decoration-thickness: 1px; }
.url-full { font-weight: 500; overflow-wrap: anywhere; word-break: break-word; }
.link-btn { background: none; border: 0; padding: 0; font: inherit; }

/* badges */
.badge {
  --c: #{$ink-2}; --tint: #{$ink-wash}; --edge-tint: #{$line};
  display: inline-flex; align-items: center; gap: 6px;
  height: 23px; padding: 0 10px; border-radius: 999px;
  font-family: $font-body; font-size: 12px; font-weight: 600; letter-spacing: 0; line-height: 1; white-space: nowrap; vertical-align: middle;
  color: var(--c); background: var(--tint); border: 1px solid color-mix(in srgb, var(--edge-tint) 60%, transparent);
}
.badge-sm { height: 19px; padding: 0 7px; font-size: 11px; gap: 4px; }
.badge.mono { font-family: $font-mono; font-size: 11px; font-weight: 500; letter-spacing: -0.01em; }
.badge-dot { width: 6px; height: 6px; border-radius: 50%; background: currentColor; box-shadow: 0 0 0 3px color-mix(in srgb, currentColor 18%, transparent); }
.badge-info .badge-dot { animation: me-pulse-dot 1.8s ease-in-out infinite; }
@keyframes me-pulse-dot { 50% { box-shadow: 0 0 0 4.5px color-mix(in srgb, currentColor 6%, transparent); } }
.badge-outline { background: transparent; border-color: var(--edge-tint); }
.badge-solid { background: var(--c); color: $card; }
.badge-primary { --c: #{$signal-active}; --tint: #{$wash}; --edge-tint: color-mix(in srgb, #{$signal-active} 40%, transparent); }
.badge-success { --c: #{$ok}; --tint: #{$ok-wash}; --edge-tint: #{$ok-line}; }
.badge-warning { --c: #{$amber-ink}; --tint: #{$amber-ink-wash}; --edge-tint: #{$amber-line}; }
.badge-error { --c: #{$danger-text}; --tint: #{$danger-wash}; --edge-tint: #{$danger-line}; }
.badge-info { --c: #{$sky-text}; --tint: #{$sky-ink-wash}; --edge-tint: #{$sky-line}; }
.badge-accent { --c: #{$sky-text}; --tint: #{$sky-ink-wash}; --edge-tint: #{$sky-line}; }

/* alerts */
.alert {
  --c: #{$sky-text}; --tint: #{$sky-ink-wash}; --edge-tint: #{$sky-line};
  position: relative; overflow: hidden;
  display: flex; gap: 11px; align-items: flex-start;
  padding: 12px 15px 12px 17px; border-radius: var(--radius);
  background: var(--tint); border: 1px solid var(--edge-tint); color: $ink;
  font-size: 13.5px; line-height: 1.55;
}
.alert::before { content: ""; position: absolute; left: 0; top: 0; bottom: 0; width: 3px; background: var(--c); }
.alert-icon { color: var(--c); margin-top: 1px; }
.alert-body { flex: 1; min-width: 0; }
.alert-title { font-weight: 650; margin-bottom: 2px; }
.alert-success { --c: #{$ok}; --tint: #{$ok-wash}; --edge-tint: #{$ok-line}; }
.alert-warning { --c: #{$amber-ink}; --tint: #{$amber-ink-wash}; --edge-tint: #{$amber-line}; }
.alert-error { --c: #{$danger-text}; --tint: #{$danger-wash}; --edge-tint: #{$danger-line}; }

/* spinner */
.spinner {
  display: inline-block; flex: none; border-radius: 50%;
  border: 2.5px solid color-mix(in srgb, $signal-active 16%, transparent);
  border-top-color: $signal-active;
  animation: me-spin 0.75s linear infinite;
}
@keyframes me-spin { to { transform: rotate(360deg); } }

.empty {
  display: grid; place-items: center; text-align: center; padding: 30px 16px;
  color: $ink-2; font-size: 13.5px;
  border: 1.5px dashed $line; border-radius: var(--radius);
  background: $paper;
}

/* tabs: a soft pill rail */
.tabs {
  display: flex; gap: 2px; overflow-x: auto; scrollbar-width: none; width: fit-content; max-width: 100%;
  padding: 4px; margin-bottom: 22px;
  background: $ink-wash; border: 1px solid $line; border-radius: 12px;
}
.tabs::-webkit-scrollbar { display: none; }
.tab {
  position: relative; display: inline-flex; align-items: center; gap: 7px;
  height: 34px; padding: 0 14px; border: 0; border-radius: 9px; background: none; cursor: pointer; white-space: nowrap;
  font-size: 13.5px; font-weight: 600; color: $ink-2; transition: color 0.15s, background-color 0.15s, box-shadow 0.2s;
}
.tab:hover { color: $ink; }
.tab.is-active { color: $signal-active; background: $card; box-shadow: $shadow-1, 0 0 0 1px $line; }

/* segmented control */
.segmented {
  display: inline-flex; padding: 3px; gap: 2px; border-radius: 11px;
  background: $ink-wash; border: 1px solid $line; max-width: 100%; overflow-x: auto;
}
.seg {
  border: 0; background: transparent; cursor: pointer; white-space: nowrap;
  height: 30px; padding: 0 13px; border-radius: 8px;
  font-size: 13px; font-weight: 600; color: $ink-2; transition: background-color 0.15s, color 0.15s, box-shadow 0.15s;
}
.seg:hover { color: $ink; }
.seg.is-active { background: $card; color: $signal-active; box-shadow: $shadow-1, 0 0 0 1px $line; }
.segmented-sm .seg { height: 26px; padding: 0 10px; font-size: 12.5px; }

/* fields */
.field { display: inline-flex; flex-direction: column; gap: 7px; min-width: 0; }
.field-block { display: flex; width: 100%; }
.field-label { font-size: 12.5px; font-weight: 650; color: $ink; letter-spacing: 0.005em; }
.field-help { font-size: 12px; color: $ink-2; line-height: 1.45; }
.has-error .field-help { color: $danger-text; }
.input {
  width: 100%; height: 40px; padding: 0 13px;
  background: $card; color: $ink;
  border: 1px solid $line; border-radius: 10px;
  font-size: 14px; outline: none; box-shadow: $shadow-1;
  transition: border-color 0.15s, box-shadow 0.2s, background-color 0.15s;
}
.input-sm { height: 33px; padding: 0 10px; font-size: 13px; border-radius: 8px; }
.input::placeholder { color: $ink-3; }
.input:hover { border-color: color-mix(in srgb, $signal-active 30%, $ink-3); }
.input:focus { border-color: $signal-active; box-shadow: $ring; }
.input:disabled { background: $ink-wash; color: $ink-3; cursor: not-allowed; }
.has-error .input, .input[aria-invalid="true"] { border-color: $danger-text; }
.has-error .input:focus { box-shadow: 0 0 0 3.5px color-mix(in srgb, $danger-text 18%, transparent); }
.textarea { height: auto; min-height: 92px; padding: 11px 13px; resize: vertical; line-height: 1.55; }
.select-wrap { position: relative; }
.select { appearance: none; padding-right: 36px; cursor: pointer; }
.select-wrap::after {
  content: ""; position: absolute; right: 15px; top: 50%; width: 7px; height: 7px; pointer-events: none;
  border-right: 1.7px solid $ink-2; border-bottom: 1.7px solid $ink-2;
  transform: translateY(-70%) rotate(45deg);
}

/* switch */
.switch { display: inline-flex; align-items: center; gap: 10px; cursor: pointer; font-size: 14px; user-select: none; }
.switch input, .check input { position: absolute; opacity: 0; width: 1px; height: 1px; pointer-events: none; }
.switch-track {
  position: relative; width: 38px; height: 22px; border-radius: 999px; flex: none;
  background: $ink-3; transition: background 0.2s;
  box-shadow: none;
}
.switch-thumb {
  position: absolute; top: 2px; left: 2px; width: 18px; height: 18px; border-radius: 50%;
  background: #fff; box-shadow: $shadow-2; transition: transform 0.22s var(--ease);
}
.switch input:checked + .switch-track { background: $signal; }
.switch input:checked + .switch-track .switch-thumb { transform: translateX(16px); }
.switch input:focus-visible + .switch-track { box-shadow: $ring; }
.switch.is-disabled { opacity: 0.5; cursor: not-allowed; }

/* checkbox / radio */
.check { position: relative; display: inline-flex; align-items: center; gap: 9px; cursor: pointer; font-size: 13.5px; }
.check-box {
  width: 18px; height: 18px; flex: none; border-radius: 6px;
  border: 1.5px solid $ink-3; background: $card;
  display: grid; place-items: center; transition: background 0.15s, border-color 0.15s;
}
.check:hover .check-box { border-color: $signal-active; }
.check-box::after {
  content: ""; width: 4.5px; height: 8.5px; margin-top: -2px;
  border-right: 2px solid #fff; border-bottom: 2px solid #fff;
  transform: rotate(45deg) scale(0); transition: transform 0.15s var(--ease);
}
.check input:checked + .check-box { background: $signal; border-color: $signal-active; }
.check input:checked + .check-box::after { transform: rotate(45deg) scale(1); }
.check input:focus-visible + .check-box { box-shadow: $ring; }
.check input:disabled + .check-box { opacity: 0.45; }
.radio .check-box { border-radius: 50%; }
.radio .check-box::after { width: 7px; height: 7px; margin: 0; border: 0; border-radius: 50%; background: #fff; transform: scale(0); }
.radio input:checked + .check-box::after { transform: scale(1); }

/* tooltip */
.tip-anchor { display: inline-flex; max-width: 100%; }
.tip-anchor-block { display: block; }
.tooltip {
  position: fixed; z-index: 1000; max-width: 320px; pointer-events: none;
  padding: 8px 11px; border-radius: 9px;
  background: $ink-solid; color: #fff; font-size: 12px; line-height: 1.5;
  border: 1px solid rgba(#fff, 0.08);
  box-shadow: $shadow-4;
  animation: me-tip-in 0.14s ease-out;
}
@keyframes me-tip-in { from { opacity: 0; transform: translateY(3px); } }
.tooltip.is-below { animation-name: me-tip-in-below; }
@keyframes me-tip-in-below { from { opacity: 0; transform: translateY(-3px); } }

/* collapse */
.collapse-in { animation: me-collapse-in 0.24s var(--ease); }
@keyframes me-collapse-in { from { opacity: 0; transform: translateY(-4px); } }

/* avatar */
.avatar {
  display: inline-grid; place-items: center; flex: none; border-radius: 50%;
  background: linear-gradient(140deg, transparent 40%, rgba($signal, 0.9) 140%), $ink-solid;
  color: #fff; font-weight: 700; letter-spacing: 0.02em;
  box-shadow: 0 0 0 2px $card, 0 0 0 3px color-mix(in srgb, $signal-active 30%, transparent);
}

/* table */
.table-wrap { overflow-x: auto; min-width: 0; }
.table { width: 100%; border-collapse: separate; border-spacing: 0; font-size: 13.5px; }
.table th {
  text-align: left; font-size: 11px; font-weight: 650; letter-spacing: 0.07em; text-transform: uppercase;
  color: $ink-3; padding: 11px 16px; border-bottom: 1px solid $line; white-space: nowrap;
  background: $paper;
}
.table td { padding: 13px 16px; border-bottom: 1px solid $line; vertical-align: middle; }
.table tbody tr:last-child td { border-bottom: 0; }
.table-dense th { padding: 9px 12px; }
.table-dense td { padding: 10px 12px; }
.table-hover tbody tr { cursor: pointer; transition: background-color 0.12s; }
.table-hover tbody tr:hover td { background: color-mix(in srgb, $signal-active 4%, transparent); }
.table .right, .table th.right { text-align: right; }
.table td.top { vertical-align: top; }
.card > .table-wrap .table th:first-child { border-top-left-radius: var(--radius-lg); }
.card > .table-wrap .table th:last-child { border-top-right-radius: var(--radius-lg); }
.table tr.is-selected td { background: $wash; }

/* drawer */
.drawer { position: fixed; inset: 0; z-index: 900; pointer-events: none; }
.drawer-backdrop { position: absolute; inset: 0; background: rgba(#000, 0.5); opacity: 0; transition: opacity 0.25s; backdrop-filter: blur(3px); }
.drawer-panel { position: absolute; top: 0; bottom: 0; left: 0; transform: translateX(-102%); transition: transform 0.32s var(--ease); box-shadow: $shadow-4; }
.drawer.is-open { pointer-events: auto; }
.drawer.is-open .drawer-backdrop { opacity: 1; }
.drawer.is-open .drawer-panel { transform: none; }

/* 5. App shell ------------------------------------------------------------- */

.main-col { flex: 1; min-width: 0; display: flex; flex-direction: column; }



/* login: one centred sign-in card */
.login {
  min-height: 100vh; display: grid; place-items: center; padding: 48px 20px;
  background: $paper;
}
.login-inner { width: 100%; max-width: 380px; display: flex; flex-direction: column; align-items: center; gap: 28px; }
.login-logo { display: flex; justify-content: center; }
.login-card {
  position: relative; width: 100%; padding: 36px 32px 32px; border-radius: 16px; overflow: hidden;
  background: $card; border: 1px solid $line;
  box-shadow: $shadow-2;
}
.login-card::before { content: ""; position: absolute; inset: 0 0 auto 0; height: 3px; background: $signal-active; }
.login-head { margin-bottom: 28px; }
.login-head h1 { font-family: $font-display; font-size: 24px; font-weight: 600; color: $ink; line-height: 1.25; }
.login-head p { margin-top: 6px; font-size: 14px; color: $ink-2; }
.login-fields { display: grid; gap: 18px; }
.login-fields .btn { margin-top: 4px; }
.login-foot { font-size: 12px; color: $ink-3; text-align: center; }

/* dashboard welcome banner: the solid ink surface with the signal sheen, as on the logo tile */
.welcome {
  position: relative; overflow: hidden; isolation: isolate;
  display: flex; align-items: center; gap: 24px; flex-wrap: wrap;
  padding: 28px 30px; margin-bottom: 22px; border-radius: var(--radius-xl);
  background: linear-gradient(140deg, transparent 40%, rgba($signal, 0.9) 140%), $ink-solid; border: 1px solid $line; color: rgba(#fff, 0.9);
  box-shadow: none;
}
.welcome-text { flex: 1; min-width: 260px; }
.welcome h2 { font-family: $font-display; font-size: 28px; font-weight: 750; letter-spacing: -0.03em; color: #fff; line-height: 1.15; }
.welcome p { margin-top: 6px; font-size: 14.5px; }
.welcome p b { color: #fff; }
.welcome .btn-solid { background: #fff; border-color: #fff; color: $ink-solid; box-shadow: none; }
.welcome .btn-solid:hover { filter: none; background: rgba(#fff, 0.9); }
.welcome .btn-outline { background: rgba(#fff, 0.14); color: #fff; border-color: rgba(#fff, 0.4); box-shadow: none; }
.welcome .btn-outline:hover { background: rgba(#fff, 0.24); color: #fff; border-color: rgba(#fff, 0.6); }

/* 6. Page pieces ----------------------------------------------------------- */

/* stat tiles: number cards with an icon chip */
.stat-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 14px; margin-bottom: 22px; }
.stat {
  --tone: #{$signal-active};
  position: relative; overflow: hidden; min-width: 0; padding: 18px 18px 16px;
  background: $card; border: 1px solid $line; border-radius: var(--radius-lg);
  box-shadow: $shadow-2;
  transition: transform 0.2s var(--ease), box-shadow 0.25s var(--ease), border-color 0.2s;
}
.stat::before {
  content: ""; position: absolute; inset: 0 0 auto 0; height: 3px;
  background: var(--tone);
}
.stat:hover { transform: translateY(-2px); box-shadow: $shadow-3; }
.stat.t-good { --tone: #{$ok}; } .stat.t-warn { --tone: #{$amber-ink}; } .stat.t-bad { --tone: #{$danger-text}; }
.card .stat, .stat-row.inset .stat { background: $paper; box-shadow: none; }
.card .stat:hover, .stat-row.inset .stat:hover { transform: none; }
.stat-top { display: flex; align-items: center; gap: 10px; }
.stat-ico {
  width: 32px; height: 32px; border-radius: 9px; flex: none; display: grid; place-items: center;
  color: var(--tone); background: color-mix(in srgb, var(--tone) 12%, transparent);
  border: 1px solid color-mix(in srgb, var(--tone) 18%, transparent);
}
.stat-label { font-size: 12.5px; color: $ink-2; font-weight: 550; line-height: 1.35; }
.stat-value {
  font-family: $font-display; font-size: 28px; font-weight: 750; letter-spacing: -0.03em; line-height: 1.2; margin-top: 10px;
  font-variant-numeric: tabular-nums; white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
}
.stat-value:not(.tone-good):not(.tone-warn):not(.tone-bad):not(.tone-neutral) { color: $ink;
}
.stat-note { font-size: 12px; line-height: 1.4; margin-top: 6px; display: flex; align-items: center; gap: 6px; }
.stat-note::before { content: ""; width: 6px; height: 6px; border-radius: 50%; background: currentColor; flex: none; box-shadow: 0 0 0 3px color-mix(in srgb, currentColor 18%, transparent); }
.tone-good { color: $ok; } .tone-warn { color: $amber-ink; } .tone-bad { color: $danger-text; } .tone-neutral { color: $ink-2; }
.stat-note.tone-neutral::before { display: none; }

/* chart bits */
.legend { display: flex; flex-wrap: wrap; column-gap: 16px; row-gap: 4px; margin-bottom: 8px; }
.legend-item { display: inline-flex; align-items: center; gap: 6px; font-size: 12px; color: $ink-2; }
.tipbox {
  background: color-mix(in srgb, $card 92%, transparent); border: 1px solid $line; border-radius: 11px;
  backdrop-filter: blur(8px); padding: 9px 12px; box-shadow: $shadow-4; max-width: 320px; font-size: 12px; line-height: 1.5;
}
.tipbox-title { font-weight: 650; color: $ink; }
.tipbox-line { color: $ink-2; }
.recharts-wrapper text { font-family: $font-body; }

/* bars that grow in */
.growbar { position: relative; background: $ink-wash; border-radius: 999px; }
.growbar-fill { height: 100%; border-radius: 999px; transition: width 1.1s var(--ease); }
.growbar-marker { position: absolute; top: -5px; bottom: -5px; border-left: 1.5px dashed $ink-2; }

/* stepper */
.stepper { display: flex; align-items: flex-start; padding: 10px 0 6px; overflow-x: auto; }
.step { flex: 1 1 0; min-width: 92px; display: flex; flex-direction: column; align-items: center; text-align: center; position: relative; padding: 0 4px; }
.stepper.compact .step { min-width: 0; padding: 0 2px; }
.step::before {
  content: ""; position: absolute; top: 13px; right: calc(50% + 18px); left: calc(-50% + 18px); height: 2px; border-radius: 2px;
  background: $line;
}
.step:first-child::before { display: none; }
.step.is-done::before, .step.is-active::before { background: $signal; }
.step-dot {
  position: relative; z-index: 1; width: 28px; height: 28px; border-radius: 50%;
  display: grid; place-items: center; font-size: 12px; font-weight: 650;
  background: $card; color: $ink-3; border: 1.5px solid $line;
  transition: all 0.25s;
}
.compact .step-dot { width: 24px; height: 24px; font-size: 11px; }
.compact .step::before { top: 11px; right: calc(50% + 15px); left: calc(-50% + 15px); }
.step.is-done .step-dot { background: $signal; border-color: transparent; box-shadow: none; color: #fff; }
.step.is-active .step-dot { border-color: $signal-active; color: $signal-active; box-shadow: 0 0 0 4px $wash; animation: me-step-glow 2s ease-in-out infinite; }
@keyframes me-step-glow { 50% { box-shadow: 0 0 0 7px color-mix(in srgb, $signal-active 8%, transparent); } }
.step.is-error .step-dot { border-color: $danger-text; background: $danger; color: #fff; box-shadow: 0 0 0 4px $danger-wash; }
.step-label { margin-top: 8px; font-size: 12.5px; color: $ink-2; line-height: 1.3; }
.compact .step-label { font-size: 11.5px; margin-top: 6px; }
.step.is-active .step-label { color: $ink; font-weight: 600; }
.step.is-done .step-label { color: $ink; }
.step.is-error .step-label { color: $danger-text; font-weight: 600; }
.step-opt { font-size: 11px; color: $ink-3; }

/* small info icon with a hover tooltip (stepper steps, "What happens next" list) */
.info-tip-anchor { vertical-align: -2px; margin-left: 4px; }
.info-tip {
  display: inline-grid; place-items: center; border-radius: 50%; color: $ink-3; cursor: help; outline: none;
  transition: color 0.15s, box-shadow 0.15s;
}
.info-tip:hover, .info-tip:focus-visible { color: $signal-active; }
.info-tip:focus-visible { box-shadow: 0 0 0 3px $wash; }
.step.is-error .info-tip { color: color-mix(in srgb, $danger-text 70%, transparent); }

/* GPU tiles */
.gpu {
  border: 1px solid $line; border-radius: 10px; padding: 8px 6px 7px; text-align: center; background: $paper;
  position: relative; overflow: hidden;
}
.gpu.is-off { opacity: 0.45; }

/* upload drop zone */
.dropzone {
  display: flex; align-items: center; gap: 16px; padding: 18px; border-radius: var(--radius);
  border: 1.5px dashed $line; background: $paper; transition: border-color 0.15s, background-color 0.15s;
}
.dropzone.is-over { border-color: $signal-active; background: $wash; }
.dropzone-icon { width: 42px; height: 42px; border-radius: 10px; display: grid; place-items: center; background: $card; border: 1px solid $line; color: $ink-3; flex: none; }
.dropzone-icon.is-set { color: $signal-active; }

/* code / logs */
.codebox {
  font-family: $font-mono; font-size: 12px; line-height: 1.6;
  background: $ink-wash; border: 1px solid $line; border-radius: var(--radius-sm);
  padding: 10px 12px; overflow: auto; white-space: pre-wrap; word-break: break-word; color: $ink;
}
.codebox.dark { background: $ink-solid; color: rgba(#fff, 0.88); border-color: $ink-solid; }

/* heatmap */
.heat { height: 18px; border-radius: 4px; transition: transform 0.12s; }
.heat:hover { transform: scale(1.15); }

/* timeline (agent runs) */
.timeline { position: relative; padding-left: 26px; }
.timeline::before { content: ""; position: absolute; left: 9px; top: 6px; bottom: 6px; width: 1.5px; background: $line; }
.tl-item { position: relative; padding: 4px 0 10px; }
.tl-icon { position: absolute; left: -26px; top: 3px; width: 20px; height: 20px; display: grid; place-items: center; background: $card; border-radius: 50%; }

/* feature tiles (agent highlights) */
.feature {
  display: flex; gap: 12px; padding: 14px; border: 1px solid $line; border-radius: var(--radius);
  background: $paper; min-width: 0; height: 100%;
}
.feature-icon { width: 36px; height: 36px; border-radius: 10px; display: grid; place-items: center; flex: none; background: $wash; color: $signal-active; }

/* key / value lists */
.kv { display: grid; grid-template-columns: max-content minmax(0, 1fr); column-gap: 18px; row-gap: 7px; font-size: 13.5px; }
.kv dt { color: $ink-2; }
.kv dd { margin: 0; min-width: 0; overflow-wrap: anywhere; }

.section-gap > * + * { margin-top: 16px; }

/* Submit job → "What happens next": a vertical timeline in three stages, one icon tile per step */
.nx { --nx-line: color-mix(in srgb, #{$signal-active} 32%, #{$line}); }
.nx-stage + .nx-stage { margin-top: 4px; }
.nx-stage-label {
  position: relative; display: flex; align-items: center; gap: 10px; margin: 0 0 10px 46px;
  font-size: 10.5px; font-weight: 650; letter-spacing: 0.12em; text-transform: uppercase; color: $ink-3;
}
.nx-stage-label::after { content: ""; flex: 1; height: 1px; background: $line; }
/* the spine: one short segment under each tile, carried through the stage labels, ending at the last step */
.nx-stage-label::before, .nx-step::before {
  content: ""; position: absolute; width: 1.5px; border-radius: 2px; background: var(--nx-line);
}
.nx-stage-label::before { left: -30.75px; top: -6px; bottom: -10px; }
.nx-stage:first-child .nx-stage-label::before { display: none; }
.nx-step::before { left: 15.25px; top: 32px; bottom: 0; }
.nx-stage:last-child .nx-step:last-child::before { display: none; }
.nx-list { list-style: none; margin: 0; padding: 0; }
.nx-step { position: relative; display: flex; align-items: flex-start; gap: 14px; padding-bottom: 16px; }
.nx-ico {
  position: relative; z-index: 1; flex: none; width: 32px; height: 32px; border-radius: 10px; display: grid; place-items: center;
  color: $signal-active; background: $wash;
  border: 1px solid color-mix(in srgb, $signal-active 22%, $line);
  box-shadow: 0 0 0 4px $card;
  transition: transform 0.2s var(--ease), box-shadow 0.2s var(--ease);
}
.nx-step:hover .nx-ico { transform: translateY(-1px); box-shadow: 0 0 0 4px $card; }
.nx-step.is-final .nx-ico {
  color: #fff; background: $signal; border-color: transparent;
  box-shadow: 0 0 0 4px $card;
}
.nx-body { min-width: 0; padding-top: 5px; }
.nx-title { display: flex; align-items: center; flex-wrap: wrap; font-size: 13.5px; font-weight: 600; line-height: 1.35; color: $ink; }
.nx-num { font-family: $font-mono; font-size: 10.5px; font-weight: 500; color: $ink-3; margin-right: 7px; letter-spacing: 0.02em; }
.nx-title .info-tip-anchor { vertical-align: 0; margin-left: 5px; }
.nx-desc { margin-top: 2px; font-size: 12.5px; line-height: 1.5; color: $ink-2; overflow-wrap: anywhere; }
.nx-stage:last-child .nx-step:last-child { padding-bottom: 0; }
.nx-foot {
  display: flex; align-items: center; gap: 9px; margin-top: 18px; padding: 10px 12px; border-radius: 11px;
  font-size: 12.5px; color: $ink-2; background: $paper; border: 1px solid $line;
}
.nx-foot .icon { color: $signal-active; }

/* tables that sit inside a padded card body line up with its text */
.card-body .table th { background: transparent; }
.card-body .table th:first-child, .card-body .table td:first-child { padding-left: 0; }
.card-body .table th:last-child, .card-body .table td:last-child { padding-right: 0; }
.card-body .table-hover tbody tr:hover td { background: transparent; }
.card-body .table-hover tbody tr:hover td:first-child { box-shadow: inset 2px 0 0 $signal-active; padding-left: 8px; }
.card-body .table-hover tbody td:first-child { transition: padding 0.15s var(--ease), box-shadow 0.15s; }
.card-body .panel .table th:first-child, .card-body .panel .table td:first-child { padding-left: 12px; }
.card-body .panel .table th:last-child, .card-body .panel .table td:last-child { padding-right: 12px; }
.card-body .panel .table th { background: $paper; }

/* agent highlights */
.hero { border: 1px solid $line; border-radius: var(--radius-lg); padding: 18px; background: $paper; }
.hero.is-kept {
  border-color: $ok-line;
  background: $ok-wash;
}
.hero-icon { width: 46px; height: 46px; border-radius: 12px; flex: none; display: grid; place-items: center; background: $sky-ink-wash; color: $sky-text; }
.hero-icon.is-kept { background: $ok-wash; color: $ok; }
.idea-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 10px; margin-top: 12px; }
@media (max-width: 599px) { .idea-grid { grid-template-columns: 1fr; } }
.idea {
  border: 1px solid $line; border-radius: var(--radius); padding: 11px 12px; background: $card;
  transition: transform 0.15s var(--ease), border-color 0.15s, box-shadow 0.15s;
}
.idea:hover { transform: translateY(-2px); border-color: $ink-3; box-shadow: $shadow-2; }
.idea.is-kept { border-color: $ok-line; }

/* job header + best card */
.job-head { display: flex; gap: 16px; align-items: flex-start; }
@media (max-width: 599px) { .job-head { flex-direction: column; } }
.best-figure { font-family: $font-display; font-size: 32px; font-weight: 750; letter-spacing: -0.03em; line-height: 1.1; display: flex; align-items: baseline; flex-wrap: wrap; }
.best-figure .text-sm { font-family: $font-body; letter-spacing: 0; font-weight: 500; margin-left: 6px; }
.btn-outline.c-error { color: $danger-text; border-color: $danger-line; }
.btn-outline.c-error:hover { background: $danger-wash; border-color: $danger-text; }

/* agent feed */
.pill {
  display: inline-flex; align-items: center; gap: 6px; height: 28px; padding: 0 11px; border-radius: 999px; cursor: pointer;
  border: 1px solid $line; background: $card; color: $ink-2; font-size: 12.5px; font-weight: 550;
  transition: all 0.15s;
}
.pill:hover { color: $ink; border-color: $ink-3; }
.pill.is-active { background: $signal; border-color: transparent; color: #fff; box-shadow: none; }
.pill-n { font-variant-numeric: tabular-nums; opacity: 0.7; font-weight: 500; }
.feed { border: 1px solid $line; border-radius: var(--radius); overflow: hidden; }
.feed-row {
  display: grid; align-items: center; gap: 8px; padding: 9px 12px;
  grid-template-columns: 38px 20px minmax(0, 1fr) minmax(0, 110px) 18px;
}
@media (min-width: 600px) { .feed-row { grid-template-columns: 46px 22px minmax(0, 1fr) 160px 18px; } }
.feed-head { padding-block: 8px; background: $paper; border-bottom: 1px solid $line; font-size: 11px; font-weight: 600; letter-spacing: 0.05em; text-transform: uppercase; color: $ink-3; }
.feed-item { border-bottom: 1px solid $line; }
.feed > div:last-child .feed-item, .feed-item:last-child { border-bottom: 0; }
.feed-row.is-clickable { cursor: pointer; transition: background-color 0.12s; }
.feed-row.is-clickable:hover { background: $paper; }
.feed-sep { padding: 5px 12px; font-size: 11px; font-weight: 600; letter-spacing: 0.04em; color: $ink-2; background: $ink-wash; border-bottom: 1px solid $line; }
.feed-detail { padding: 2px 12px 14px; font-size: 13.5px; }
@media (min-width: 600px) { .feed-detail { padding-left: 88px; } }
.result-chip { max-width: 100%; overflow: hidden; text-overflow: ellipsis; justify-content: center; }
@media (min-width: 600px) { .result-chip { min-width: 118px; } }
.copy-mini {
  border: 1px solid $line; background: $card; color: $ink-2; border-radius: 5px;
  font-size: 11px; font-weight: 550; padding: 1px 7px; margin-left: 6px; cursor: pointer; vertical-align: 1px;
}
.copy-mini:hover { color: $signal-active; border-color: $signal-active; }
.quote { border-left: 2px solid $line; padding-left: 10px; margin: 4px 0; color: $ink-2; font-style: italic; }

.feature { transition: border-color 0.2s, box-shadow 0.2s; }
.feature:hover { border-color: color-mix(in srgb, $signal-active 30%, $line); box-shadow: $shadow-1; }
.gpu { transition: transform 0.15s var(--ease), border-color 0.15s; }
.gpu:hover { transform: translateY(-1px); border-color: color-mix(in srgb, $signal-active 35%, $line); }
.dropzone:hover { border-color: color-mix(in srgb, $signal-active 45%, $ink-3); }

/* server cards on the dashboard */
.server-ico {
  width: 36px; height: 36px; border-radius: 10px; flex: none; display: grid; place-items: center;
  color: $signal-active; background: $wash; border: 1px solid color-mix(in srgb, $signal-active 18%, transparent);
}

/* 7. Logo (Model Eval) ------------------------------------------------------ */
.logo { display: inline-flex; align-items: center; gap: 0.6em; line-height: 1; }
.logo-text { display: flex; flex-direction: column; gap: 0.32em; }
.logo-word {
  font-family: $font-display; font-weight: 750; letter-spacing: -0.03em; white-space: nowrap;
  color: $ink;
}
.logo-tag { font-family: $font-body; font-size: 0.5em; font-weight: 600; letter-spacing: 0.14em; text-transform: uppercase; color: $ink-3; white-space: nowrap; }
@keyframes me-logo-bar { from { transform: scaleY(0.15); } }
@keyframes me-logo-spark { from { transform: scale(0); } }
@keyframes me-logo-twinkle { 0%, 88%, 100% { transform: scale(1); } 94% { transform: scale(1.3); } }
.logo-mark { transition: filter 0.2s ease, transform 0.2s var(--ease); }
.logo:hover .logo-mark { transform: rotate(-4deg); }


/* live trial status and server log */
.live-line { margin-top: 10px; }
.live-steps { display: flex; flex-wrap: wrap; align-items: center; gap: 4px 0; margin-top: 8px; font-size: 12px; }
.live-step { color: $ink-3; }
.live-step + .live-step::before { content: ""; display: inline-block; width: 14px; height: 1px; background: $ink-3; vertical-align: middle; margin: 0 7px; }
.live-step.is-done { color: $ink-2; }
.live-step.is-now { color: $signal-active; font-weight: 700; }
.live-bar { position: relative; height: 3px; margin-top: 8px; border-radius: 3px; background: $ink-wash; overflow: hidden; }
.live-bar > span { position: absolute; top: 0; bottom: 0; width: 35%; border-radius: 3px; background: $signal-active; animation: me-live-bar 1.6s var(--ease) infinite; }
@keyframes me-live-bar { from { left: -35%; } to { left: 100%; } }
.server-log { max-height: 360px; margin: 0; word-break: break-all; }
.server-log > span { display: block; }
.server-log .log-err { color: $red; }
.server-log .log-warn { color: $amber; }

/* jobs list: a Hold job has no passing config */
.jl-best.is-hold b { font-size: 14px; color: $ink-3; padding-top: 4px; }

/* GPU list (dashboard server card) */
.gpu-list { margin-top: 10px; }
.gpu-row { border-top: 1px solid $line; }
.gpu-row:first-child { border-top: 0; }
.gpu-row-btn { width: 100%; display: flex; align-items: center; gap: 10px; padding: 7px 6px; text-align: left; background: none; border: 0; font: inherit; color: inherit; cursor: pointer; border-radius: var(--radius-sm); }
.gpu-row-btn:hover { background: $paper; }
.gpu-row-btn:focus-visible { outline: none; box-shadow: $ring; }
.gpu-squares { display: flex; gap: 3px; flex: none; }
.gpu-sq { width: 10px; height: 10px; border-radius: 3px; background: $ink-wash; border: 1px solid $line; }
.gpu-sq.ours { background: $sky-text; border-color: $sky-text; }
.gpu-sq.other { background: $rose-ink; border-color: $rose-ink; }
.gpu-sq.idle { background: $amber-ink; border-color: $amber-ink; }
.gpu-sub.ours { color: $sky-text; }
.gpu-sub.idle { color: $amber-ink; }
.gpu-sub.other { color: $ink-2; }
.gpu-detail { margin: 0 0 8px 8px; padding: 2px 0 2px 12px; border-left: 2px solid $line; }
.gpu-foot { padding-top: 7px; }
.gpu-foot.has-rule { border-top: 1px solid $line; }

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.001ms !important; animation-iteration-count: 1 !important; transition-duration: 0.001ms !important; }
}

/* ---------- Trial page: test conditions ---------- */
.tc-groups { display: grid; grid-template-columns: 1fr; gap: 20px; }
@media (min-width: 900px) { .tc-groups { grid-template-columns: 1fr 1fr; } }
@media (min-width: 1536px) { .tc-groups { grid-template-columns: 1fr 1fr 1fr; } }
.tc-group { min-width: 0; }
.tc-group-title { font-size: 12px; font-weight: 700; letter-spacing: .04em; text-transform: uppercase; color: $ink-2; margin-bottom: 8px; }
.tc-settings { max-height: 360px; overflow-y: auto; display: grid; grid-template-columns: 1fr; column-gap: 24px; word-break: break-all; }
@media (min-width: 900px) { .tc-settings { grid-template-columns: 1fr 1fr; } }
/* report: a full-width card of plain lines shows two label/value columns on wide screens */
.kv.kv-2col { grid-template-columns: minmax(110px, max-content) minmax(0, 1fr); }
@media (min-width: 1200px) { .kv.kv-2col { grid-template-columns: minmax(110px, max-content) minmax(0, 1fr) minmax(110px, max-content) minmax(0, 1fr); } }

===== FILE: src/ModelEval/styles/_dashboard.scss =====
@use "variables" as *;
@use "helpers" as *;

/* ==========================================================================
   Dashboard. The welcome banner and the stat tiles are in _app.scss and _rich.scss.
   1. Section heads   2. Things that need you   3. Stat deltas   4. Running job / Up next
   5. GPU server bands   6. Recent results   7. Small screens
   ========================================================================== */

.dash { --sec-gap: 26px; }
.dash .mt-section { margin-top: var(--sec-gap); }

/* 1. Section heads ---------------------------------------------------------- */
.dash-sec { display: flex; align-items: flex-end; gap: 12px 20px; flex-wrap: wrap; margin: 4px 2px 12px; }
.dash-sec-title {
  display: flex; align-items: center; gap: 9px; margin: 0;
  font-family: $font-display; font-size: 16px; font-weight: 700; letter-spacing: -0.015em; color: $ink;
}
.dash-sec-title::before { content: ""; width: 4px; height: 16px; border-radius: 3px; background: $signal-active; }
.dash-sec-sub { font-size: 12.5px; color: $ink-2; margin-top: 3px; padding-left: 13px; }
.dash-sec-right { margin-left: auto; display: flex; align-items: center; gap: 8px 18px; flex-wrap: wrap; }
.dash-updated { display: inline-flex; align-items: center; gap: 7px; font-size: 12px; color: $ink-3; white-space: nowrap; }

.dash-grid + .dash-sec, .stat-row + .dash-grid { margin-top: 0; }
.dash-grid { display: grid; gap: 18px; grid-template-columns: minmax(0, 1.65fr) minmax(0, 1fr); margin-bottom: var(--sec-gap); align-items: stretch; }
.dash-main { display: flex; flex-direction: column; gap: 18px; min-width: 0; }
.dash-side { min-width: 0; }
.dash-card { border-radius: 18px; }

/* live dots */
.live-dot { width: 8px; height: 8px; border-radius: 50%; flex: none; display: inline-block; background: $ink-3; position: relative; }
.live-dot.ok { background: $ok; }
.live-dot.warn { background: $amber-ink; }
.live-dot.prod { background: $rose-ink; }
.live-dot.run { background: $signal-active; }
.live-dot.run::after, .live-dot.warn::after {
  content: ""; position: absolute; inset: -4px; border-radius: 50%; border: 2px solid currentColor; color: inherit;
  border-color: color-mix(in srgb, $signal-active 45%, transparent); animation: me-dash-ping 1.8s ease-out infinite;
}
.live-dot.warn::after { border-color: color-mix(in srgb, $amber-ink 50%, transparent); }
@keyframes me-dash-ping { from { transform: scale(0.6); opacity: 1; } to { transform: scale(1.6); opacity: 0; } }

/* 2. Things that need you: a calm bar under the week's numbers, closed by default ------------------------ */
.attn-panel {
  --sev: #{$amber-ink}; --sev-soft: #{$amber-ink-wash}; --sev-line: #{$amber-line};
  margin: -6px 0 22px; border-radius: 16px; overflow: hidden;
  background: $card; border: 1px solid $line; box-shadow: $shadow-1;
  transition: box-shadow 0.2s, border-color 0.2s;
}
.attn-panel:hover, .attn-panel.is-open { border-color: $ink-3; box-shadow: $shadow-2; }
.sev-error { --sev: #{$danger-text}; --sev-soft: #{$danger-wash}; --sev-line: #{$danger-line}; }
.sev-warning { --sev: #{$amber-ink}; --sev-soft: #{$amber-ink-wash}; --sev-line: #{$amber-line}; }
.sev-info { --sev: #{$sky-text}; --sev-soft: #{$sky-ink-wash}; --sev-line: #{$sky-line}; }

.attn-head {
  width: 100%; display: flex; align-items: center; gap: 12px; padding: 11px 16px; text-align: left; cursor: pointer;
  font: inherit; color: $ink; background: transparent; border: 0; outline: none;
}
.attn-head:hover { background: $paper; }
.attn-head:focus-visible { box-shadow: inset $ring; }
.attn-head-ico {
  width: 30px; height: 30px; border-radius: 9px; flex: none; display: grid; place-items: center;
  color: var(--sev); background: var(--sev-soft);
}
.attn-head-text { flex: 1; min-width: 0; display: flex; align-items: baseline; gap: 10px; }
.attn-title { font-size: 13.5px; font-weight: 650; color: $ink; white-space: nowrap; }
.attn-sub { font-size: 12.5px; color: $ink-2; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; min-width: 0; }
.attn-sub::before { content: "·"; margin-right: 8px; color: $ink-3; }
.attn-counts { display: flex; gap: 12px; flex: none; }
.attn-count { display: inline-flex; align-items: center; gap: 6px; font-size: 12px; font-weight: 600; color: $ink-2; white-space: nowrap; }
.attn-count i { width: 7px; height: 7px; border-radius: 50%; background: var(--sev); }
.attn-toggle {
  flex: none; display: inline-flex; align-items: center; gap: 4px; padding: 5px 8px 5px 12px; border-radius: 8px;
  font-size: 12.5px; font-weight: 650; color: $signal-active; border: 1px solid $line; background: $card;
}
.attn-chev { transition: transform 0.2s var(--ease); }
.attn-panel.is-open .attn-chev { transform: rotate(90deg); }
.attn-body { border-top: 1px solid $line; padding-top: 10px; animation: me-rise 0.3s var(--glide, ease) both; }

.attn-list { list-style: none; margin: 0; padding: 0 12px 8px 14px; display: grid; grid-template-columns: minmax(0, 1fr); gap: 4px; }
.attn-item {
  display: grid; grid-template-columns: 30px 96px minmax(0, 1fr) auto; align-items: center; gap: 12px;
  padding: 8px 10px 8px 8px; border-radius: 12px; font-size: 13.5px; color: $ink;
  background: color-mix(in srgb, $paper 70%, transparent); border: 1px solid transparent;
  transition: background-color 0.15s, border-color 0.15s, transform 0.15s var(--ease);
}
.attn-item:hover { background: color-mix(in srgb, var(--sev) 6%, $card); border-color: color-mix(in srgb, var(--sev-line) 70%, transparent); }
.attn-ico {
  width: 30px; height: 30px; border-radius: 9px; display: grid; place-items: center;
  color: var(--sev); background: var(--sev-soft); border: 1px solid color-mix(in srgb, var(--sev-line) 80%, transparent);
}
.attn-kind {
  font-size: 10.5px; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase; color: var(--sev);
  white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
}
.attn-text { min-width: 0; line-height: 1.45; overflow-wrap: anywhere; }
.attn-open {
  display: inline-flex; align-items: center; gap: 4px; padding: 5px 11px; border-radius: 8px; font-size: 12.5px; white-space: nowrap;
  border: 1px solid $line; background: $card; color: $ink; font-weight: 600; text-decoration: none;
  transition: border-color 0.15s, color 0.15s, background-color 0.15s;
}
.attn-open:hover { border-color: color-mix(in srgb, $signal-active 45%, $line); color: $signal-active; }
.attn-more {
  display: block; width: calc(100% - 26px); margin: 0 12px 12px 14px; padding: 7px; border-radius: 10px; cursor: pointer;
  font: inherit; font-size: 12.5px; font-weight: 650; color: $ink-2;
  background: transparent; border: 1px dashed $line; transition: color 0.15s, border-color 0.15s, background-color 0.15s;
}
.attn-more:hover { color: $signal-active; border-color: $signal-active; background: $wash; }

.attn-ok {
  display: flex; align-items: center; gap: 10px; margin: -6px 0 22px; padding: 10px 16px; border-radius: 14px; font-size: 13px;
  color: $ink-2; background: $card; border: 1px solid $line;
}
.attn-ok b { color: $ok; }
.attn-ok-ico { width: 26px; height: 26px; border-radius: 8px; display: grid; place-items: center; color: $ok; background: $card; border: 1px solid $ok-line; }

/* 3. Stat deltas (inside the value; the tile itself is unchanged) ----------- */
.stat-delta {
  display: inline-block; margin-left: 9px; vertical-align: 5px; padding: 2px 7px; border-radius: 999px;
  font-family: $font-body; font-size: 11.5px; font-weight: 650; letter-spacing: 0; line-height: 1.5;
  -webkit-text-fill-color: currentColor; background-clip: border-box; -webkit-background-clip: border-box;
}
.stat-delta.up { color: $ok; background: $ok-wash; }
.stat-delta.down { color: $amber-ink; background: $amber-ink-wash; }
.stat-delta.flat { color: $ink-2; background: $ink-wash; }

/* 4. Running job / Up next -------------------------------------------------- */
.rj-head { display: flex; align-items: center; gap: 12px; margin-bottom: 14px; }
.rj-model { font-family: $font-display; font-size: 17px; font-weight: 700; letter-spacing: -0.02em; overflow-wrap: anywhere; line-height: 1.3; }
.rj-kpis { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 10px; margin-bottom: 8px; }
.rj-kpi {
  padding: 11px 13px; border-radius: 12px; min-width: 0;
  background: $paper;
  border: 1px solid $line;
}
.rj-kpi-l { font-size: 11px; font-weight: 650; letter-spacing: 0.07em; text-transform: uppercase; color: $ink-3; }
.rj-kpi-v { font-family: $font-display; font-size: 20px; font-weight: 750; letter-spacing: -0.02em; margin-top: 3px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.rj-kpi-s { font-size: 11.5px; color: $ink-2; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.rj-chart { margin-top: 10px; padding: 12px 12px 4px; border-radius: 14px; border: 1px solid $line; background: $paper; }

.col-body { display: flex; flex-direction: column; height: 100%; }
.q-list { list-style: none; margin: 0; padding: 0; display: grid; grid-template-columns: minmax(0, 1fr); gap: 6px; }
.q-item {
  display: flex; align-items: center; gap: 12px; padding: 10px 12px; border-radius: 12px; cursor: pointer; outline: none;
  border: 1px solid $line; background: $paper;
  transition: border-color 0.15s, transform 0.15s var(--ease), box-shadow 0.2s, background-color 0.15s;
}
.q-item:hover, .q-item:focus-visible {
  border-color: color-mix(in srgb, $signal-active 40%, $line); background: $card;
  transform: translateY(-1px); box-shadow: $shadow-2;
}
.q-pos {
  width: 28px; height: 28px; border-radius: 9px; flex: none; display: grid; place-items: center;
  font-size: 12.5px; font-weight: 700; color: $sky-text; background: $sky-ink-wash; border: 1px solid $sky-line;
}
.q-item:first-child .q-pos { color: #fff; background: $signal; border-color: transparent; }
.q-model { font-size: 13.5px; font-weight: 650; color: $ink; }
.q-when {
  flex: none; font-size: 11.5px; font-weight: 650; padding: 4px 9px; border-radius: 999px; white-space: nowrap;
  color: $ink-2; background: $ink-wash; border: 1px solid $line;
}
.q-when.is-next { color: $ok; background: $ok-wash; border-color: $ok-line; }
.q-foot { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 16px; padding-top: 14px; border-top: 1px solid $line; }

/* 5. GPU server bands --------------------------------------------------------- */
.sband-card { overflow: hidden; margin-bottom: var(--sec-gap); }
.sband {
  --state: #{$ink-3};
  position: relative; display: grid; gap: 18px 22px; padding: 18px 22px 18px 26px;
  grid-template-columns: 230px minmax(0, 1.25fr) minmax(0, 1fr);
  transition: background-color 0.2s;
}
.sband + .sband { border-top: 1px solid $line; }
.sband::before {
  content: ""; position: absolute; left: 0; top: 14px; bottom: 14px; width: 4px; border-radius: 0 4px 4px 0;
  background: var(--state);
}
.sband:hover { background: color-mix(in srgb, $paper 60%, transparent); }
.sband.is-busy { --state: #{$signal-active}; }
.sband.is-ready { --state: #{$ok}; }
.sband.is-problem { --state: #{$amber-ink}; }
.sband.is-prod { --state: #{$rose-ink}; }

.sband-name { display: flex; align-items: center; gap: 11px; }
.sband-title { font-family: $font-display; font-size: 15px; font-weight: 700; letter-spacing: -0.015em; line-height: 1.3; overflow-wrap: anywhere; }
.sband-hw { font-size: 13px; font-weight: 600; margin-top: 10px; color: $ink; }
.sband-chips { display: flex; gap: 6px; flex-wrap: wrap; margin-top: 8px; }
.sband-meta { display: grid; gap: 2px; margin-top: 10px; font-size: 12px; color: $ink-2; }
.sband-grafana {
  display: inline-flex; align-items: center; gap: 5px; margin-top: 10px; padding: 4px 10px; border-radius: 8px;
  font-size: 12px; font-weight: 600; text-decoration: none; color: $signal-active;
  background: $wash; border: 1px solid color-mix(in srgb, $signal-active 25%, transparent);
}
.sband-grafana:hover { border-color: $signal-active; }

.sband-now {
  min-width: 0; align-self: start; padding: 14px 16px; border-radius: 14px;
  background: $paper; border: 1px solid $line;
}
.sband-state { display: flex; align-items: center; gap: 9px; font-size: 14px; font-weight: 700; color: $ink; line-height: 1.4; }
.sband-errors {
  margin-bottom: 10px; padding: 8px 11px; border-radius: 10px; font-size: 12.5px; line-height: 1.45;
  color: $amber-ink; background: $amber-ink-wash; border: 1px solid $amber-line;
}
.sband-speed { display: flex; align-items: center; gap: 14px; margin-top: 10px; padding-top: 10px; border-top: 1px dashed $line; }
.sband-best { flex: none; text-align: right; }
.sband-best-v { font-family: $font-display; font-size: 19px; font-weight: 750; letter-spacing: -0.02em; line-height: 1.2; }
.sband-gpus { min-width: 0; }
.sband-gpus .gpu-list { margin-top: 0; }
.sband-msg { display: grid; gap: 10px; padding: 20px 24px; margin: 0; }
.skel { display: block; height: 22px; border-radius: 8px; background: linear-gradient(90deg, $ink-wash, $paper, $ink-wash); background-size: 200% 100%; animation: me-skel 1.4s linear infinite; }
@keyframes me-skel { from { background-position: 200% 0; } to { background-position: -200% 0; } }
.sband-off { padding: 11px 26px; font-size: 12px; color: $ink-2; border-top: 1px solid $line; background: $paper; }

/* step segments and the hour strip */
.seg-steps { display: flex; gap: 3px; margin: 10px 0 7px; }
.seg-step { display: block; height: 6px; border-radius: 3px; background: $ink-wash; border: 1px solid $line; }
.seg-step.is-done { background: $signal; border-color: transparent; }
.seg-step.is-now { background: color-mix(in srgb, $sky-text 55%, $card); border-color: $sky-text; animation: me-seg-now 1.8s ease-in-out infinite; }
.seg-step.is-stale { background: $amber-ink; border-color: $amber-ink; }
@keyframes me-seg-now { 50% { opacity: 0.55; } }

.hour-cells { display: grid; grid-template-columns: repeat(24, minmax(0, 1fr)); gap: 2px; }
.hour-cell { display: block; height: 18px; border-radius: 3px; background: color-mix(in srgb, $rose-ink var(--a, 0%), transparent); }
.hour-cell.is-empty { background: transparent; border: 1px dashed $line; }
.hour-axis { display: flex; justify-content: space-between; margin-top: 3px; font-size: 10.5px; color: $ink-3; }

/* 6. Recent results ----------------------------------------------------------- */
.rr-table td { vertical-align: middle; }
.rr-table tbody tr { cursor: pointer; }

/* 7. Small screens ------------------------------------------------------------- */
@media (max-width: 1280px) {
  .sband { grid-template-columns: 200px minmax(0, 1fr); }
  .sband-gpus { grid-column: 1 / -1; }
}
@media (max-width: 1100px) {
  .dash-grid { grid-template-columns: minmax(0, 1fr); }
}
@media (max-width: 760px) {
  .rj-kpis { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .sband { grid-template-columns: minmax(0, 1fr); padding: 16px 16px 16px 20px; }
  .attn-item { grid-template-columns: 30px minmax(0, 1fr) auto; }
  .attn-kind { display: none; }
  .dash-sec-right { margin-left: 0; }
  .attn-sub, .attn-counts { display: none; }
}


/* a value with a week-over-week delta: the delta drops under the number when the tile is narrow, never cutting it off */
.stat-value:has(.stat-delta) { white-space: normal; overflow: visible; text-overflow: clip; }
.stat-value .stat-delta { white-space: nowrap; }

===== FILE: src/ModelEval/styles/_helpers.scss =====
// Combinations of the shared tokens that several stylesheets need. No new colours here: everything is built from
// _variables.scss, which stays identical to the design standard.
@use "variables" as *;

// status outlines, e.g. around a badge or an alert
$ok-line: rgba($ok, 0.28);
$amber-line: rgba($amber-ink, 0.32);
$danger-line: rgba($danger, 0.28);
$sky-line: rgba($sky-ink, 0.28);

// status text: the dark theme takes the lighter red and sky of the same palette, so small text stays readable
$danger-text: var(--danger-text);
$sky-text: var(--sky-text);

$shadow-1: 0 1px 2px rgba(0, 0, 0, 0.04);
$ring: 0 0 0 3px rgba($signal, 0.22);

===== FILE: src/ModelEval/styles/_menu.scss =====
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

===== FILE: src/ModelEval/styles/_models.scss =====
@use "variables" as *;
@use "helpers" as *;

/* Pieces brought over from the latest Model Eval code (Models page, diffs, dialogs, agent sources),
   drawn with the app's own tokens so they follow light and dark mode. */

/* dialog */
.dialog-wrap { position: fixed; inset: 0; z-index: 1300; display: grid; place-items: center; padding: 16px; }
.dialog-backdrop { position: absolute; inset: 0; background: rgba(#000, 0.5); backdrop-filter: blur(2px); animation: me-fadeIn .15s ease; }
.dialog {
  position: relative; width: 100%; background: $card; color: $ink;
  border: 1px solid $line; border-radius: var(--radius-lg); box-shadow: $shadow-4;
  max-height: calc(100vh - 32px); overflow: auto; animation: me-dialogIn .18s var(--ease, ease);
}
.dialog-title { font-weight: 700; font-size: 16px; padding: 18px 20px 6px; }
.dialog-body { padding: 6px 20px 14px; font-size: 13px; }
.dialog-actions { display: flex; justify-content: flex-end; gap: 8px; padding: 10px 20px 16px; }
@keyframes me-dialogIn { from { opacity: 0; transform: translateY(8px) scale(.98); } to { opacity: 1; transform: none; } }
@keyframes me-fadeIn { from { opacity: 0; } to { opacity: 1; } }

/* unified diff */
.diffview {
  margin: 8px 0 0; padding: 8px; overflow: auto; background: $paper; border: 1px solid $line;
  border-radius: var(--radius-sm); font-family: $font-mono; font-size: 12px; line-height: 1.5;
}
.diffview > span { display: block; padding: 0 4px; white-space: pre-wrap; word-break: break-all; color: $ink; }
.diffview .dv-add { background: $ok-wash; color: $ok; }
.diffview .dv-del { background: $danger-wash; color: $danger-text; }
.diffview .dv-head { color: $ink-3; }

/* agent source under a chip */
.agent-src { margin-top: 4px; }

/* Models page */
.md-tabs { display: flex; align-items: center; gap: 12px; flex-wrap: wrap; margin-bottom: 16px; }
.md-tabs .tabs { margin-bottom: 0; }
.md-checked { margin-left: auto; display: inline-flex; align-items: center; gap: 6px; }
.md-intro { max-width: 900px; margin: 0 0 14px; }
.md-card { padding: 16px; margin-bottom: 12px; }
.md-ctitle { display: flex; align-items: center; gap: 8px; margin-bottom: 10px; color: $ink-2; }
.md-ctitle b { color: $ink; font-size: 13px; font-weight: 650; }
.md-ctitle .md-right { margin-left: auto; }
.md-kv { display: grid; grid-template-columns: 136px minmax(0, 1fr); gap: 6px 12px; font-size: 12.5px; }
.md-kv > .k { color: $ink-3; }
.md-kv > .v { min-width: 0; overflow-wrap: anywhere; }
.md-kv ul { margin: 0; padding-left: 16px; }
.md-grid2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(320px, 100%), 1fr)); column-gap: 12px; }

.md-list { padding: 6px; margin-bottom: 16px; }
.md-lrow { display: grid; grid-template-columns: minmax(0, 1.7fr) 110px minmax(0, 1.3fr); gap: 10px; align-items: center; padding: 8px 10px; border-radius: var(--radius-sm); }
.md-lhead { font-size: 11px; color: $ink-3; padding-top: 4px; padding-bottom: 4px; }
.md-lrow.is-btn { cursor: pointer; transition: background .12s; }
.md-lrow.is-btn:hover { background: $paper; }
.md-lrow.is-sel, .md-lrow.is-sel:hover { background: $wash; }
.md-state { display: flex; align-items: center; gap: 6px; font-size: 12.5px; min-width: 0; color: $ink-3; }
.md-state.is-error { color: $danger-text; }
.md-state.is-primary { color: $signal-active; }
.md-state .icon.ok { color: $ok; }

.md-decision { border-color: $danger-line; }
.md-decision-grid { display: grid; grid-template-columns: auto auto minmax(0, 1fr); gap: 6px 14px; margin-top: 8px; font-size: 12.5px; align-items: baseline; }
.md-before { font-family: $font-mono; color: $ink-3; text-decoration: line-through; overflow-wrap: anywhere; }
.md-after { font-family: $font-mono; overflow-wrap: anywhere; }

.md-change { display: grid; grid-template-columns: 20px minmax(0, 1fr); gap: 10px; padding: 8px 12px; margin-bottom: 6px; border-radius: var(--radius-sm); }
.md-change.is-hl { background: $wash; padding-top: 10px; padding-bottom: 10px; }
.md-change .md-ico { color: $ink-3; padding-top: 2px; }
.md-change.is-hl .md-ico { color: $signal-active; }
.md-change-meta { margin-left: auto; font-size: 11px; color: $ink-3; }

.md-verify { display: grid; grid-template-columns: 18px minmax(0, 1fr); gap: 8px; padding: 4px 0; font-size: 12.5px; color: $ink-2; }
.md-verify .icon { color: $ink-3; margin-top: 1px; }

/* recipes: expandable rows with every launch setting */
.rc-row { cursor: pointer; }
.rc-row.is-open > td { border-bottom-color: transparent; }
.rc-detail > td { background: $paper; }
.rc-cell { border: 1px solid $line; border-radius: var(--radius); padding: 10px; margin-bottom: 8px; background: $card; }
.rc-cell pre { margin: 8px 0 0; }
.rc-img { display: flex; gap: 8px; align-items: center; }
.rc-img .k { width: 60px; color: $ink-3; font-size: 12px; }

.mono-sm { font-family: $font-mono; font-size: 12px; word-break: break-word; }
.tr-top > td { vertical-align: top; }
.is-dim { opacity: .6; }

/* Settings → reading test rows */
.rc-case { display: flex; align-items: center; gap: 8px; width: 100%; padding: 9px 12px; background: none; border: 0;
  color: inherit; font: inherit; cursor: pointer; }
.rc-case:hover { background: $paper; }
.c-warning { color: $amber-ink; }

/* GPU colour legend (dashboard) */
.gpu-legend { display: inline-flex; flex-wrap: wrap; gap: 4px 14px; align-items: center; font-size: 12px; color: $ink-3; }
.gpu-legend-i { display: inline-flex; align-items: center; gap: 6px; }

/* dashboard: things that need a person */
.attn-line { padding: 1px 0; }
.attn-ok { display: flex; align-items: center; gap: 6px; color: $ok; margin-bottom: 14px; font-size: 13px; }

/* job header facts */
.job-facts { display: flex; flex-wrap: wrap; column-gap: 24px; row-gap: 6px; margin: 6px 0 4px; max-width: 100%; }
.job-facts > div { max-width: 100%; }

===== FILE: src/ModelEval/styles/_page-header.scss =====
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
.ph-logo { flex-shrink: 0; align-self: center; margin: 0 -2px 0 -3px; }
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

===== FILE: src/ModelEval/styles/_reports.scss =====
@use "variables" as *;
@use "helpers" as *;

/* ==========================================================================
   Reports page.
   1. Top bar (tabs)   2. Card head and foot   3. Table
   5. Highlight stat cells             6. Download capsule  7. Dark mode   8. Small screens
   ========================================================================== */

/* every format has one hue, used when its link in the download capsule is hovered */
.rp { --fc-xlsx: #{$ok}; --fc-md: #{$signal-active}; --fc-csv: #{$sky-text}; --fc-json: #{$amber-ink}; }
.rp .is-xlsx { --fc: var(--fc-xlsx); }
.rp .is-md { --fc: var(--fc-md); }
.rp .is-csv { --fc: var(--fc-csv); }
.rp .is-json { --fc: var(--fc-json); }

/* 1. Top bar --------------------------------------------------------------- */
.rp-bar { display: flex; align-items: center; gap: 12px 20px; flex-wrap: wrap; margin-bottom: 18px; }
.rp-bar .tabs { margin-bottom: 0; }

/* 2. Card head and foot ---------------------------------------------------- */
.rp-card { overflow: hidden; }
.rp-head { display: flex; align-items: center; gap: 12px; padding: 16px 20px; border-bottom: 1px solid $line;
  background: $card; }
.rp-head-sub { display: flex; align-items: center; flex-wrap: wrap; gap: 4px 8px; margin-top: 2px; font-size: 12px; color: $ink-2; }
.rp-head-sub b { color: $ink; font-weight: 650; font-variant-numeric: tabular-nums; }
.rp-dot { width: 3px; height: 3px; border-radius: 50%; background: $ink-3; opacity: 0.7; }
.rp-tz { display: inline-flex; align-items: center; gap: 4px; color: $ink-3; }
.rp-head .btn { flex: none; }
.rp-foot { display: flex; align-items: flex-start; gap: 8px; padding: 12px 20px; font-size: 12px; line-height: 1.5; color: $ink-2;
  border-top: 1px solid $line; background: $paper; }
.rp-foot svg { flex: none; margin-top: 2px; color: $ink-3; }

/* 3. Table ----------------------------------------------------------------- */
.rp-table col.rp-c-period { width: 270px; }
.rp-table col.rp-c-dl { width: 1%; }
.table.rt.rp-table td { padding-top: 16px; padding-bottom: 16px; }
/* no zebra: rows are split by hairlines, the latest row carries a soft tint and a permanent accent edge */
.table.rt.rp-table tbody tr:nth-child(even) td { background: transparent; }
.table.rt.rp-table tbody tr.is-latest td { background: color-mix(in srgb, $signal-active 3.5%, $card); }
.table.rt.rp-table tbody tr.is-latest td:first-child::before { opacity: 1; transform: none; }
.table.rt.rp-table tbody tr:hover td { background: color-mix(in srgb, $signal-active 6%, $card); }

.rp-period { display: flex; align-items: center; gap: 14px; min-width: 0; }
.rp-name { display: flex; align-items: center; gap: 8px; font-weight: 650; font-size: 14px; color: $ink; font-variant-numeric: tabular-nums; }
.rp-sub { font-size: 12px; color: $ink-3; margin-top: 2px; }
.rp-latest { display: inline-flex; align-items: center; height: 18px; padding: 0 7px; border-radius: 999px; font-size: 10px; font-weight: 700;
  letter-spacing: 0.06em; text-transform: uppercase; color: $signal-active; background: $wash;
  border: 1px solid color-mix(in srgb, $signal-active 35%, transparent); }

/* 5. Highlights: label over value, a thin meter when the value is a % or "done / total" */
.rp-stats { display: flex; flex-wrap: wrap; gap: 12px 30px; }
.rp-stat { display: grid; align-content: start; gap: 3px; min-width: 76px; }
.rp-stat-k { font-size: 11px; font-weight: 550; color: $ink-3; white-space: nowrap; }
.rp-stat-v { font-family: $font-display; font-size: 15px; font-weight: 700; letter-spacing: -0.01em; color: $ink;
  white-space: nowrap; font-variant-numeric: tabular-nums; }
.rp-stat-t { font-size: 10.5px; color: $ink-3; white-space: nowrap; }
.rp-meter { display: block; width: 100%; max-width: 72px; height: 3px; border-radius: 99px; background: $ink-wash; overflow: hidden; }
.rp-meter i { display: block; height: 100%; border-radius: inherit; background: $signal-active; transform-origin: left;
  animation: me-rp-grow 0.9s var(--glide) 0.2s both; }
@keyframes me-rp-grow { from { transform: scaleX(0); } }

/* 6. Download capsule ------------------------------------------------------ */
.rp-capsule { display: inline-flex; align-items: center; height: 30px; padding: 0 4px 0 10px; border-radius: 999px; white-space: nowrap;
  border: 1px solid $line; background: $card; box-shadow: $shadow-1; }
.rp-capsule-ico { display: inline-flex; color: $ink-3; margin-right: 4px; }
.rp-capsule-i { position: relative; display: inline-flex; align-items: center; height: 22px; padding: 0 9px; border-radius: 999px;
  font-family: $font-mono; font-size: 11px; font-weight: 700; letter-spacing: 0.03em; color: $ink-2; text-decoration: none;
  transition: color 0.15s, background-color 0.15s; }
.rp-capsule-i + .rp-capsule-i::before { content: ""; position: absolute; left: -0.5px; top: 6px; bottom: 6px; width: 1px; background: $line;
  transition: opacity 0.15s; }
.rp-capsule-i:hover, .rp-capsule-i:focus-visible { color: var(--fc); background: color-mix(in srgb, var(--fc) 12%, $card); outline: none; }
.rp-capsule-i:hover::before, .rp-capsule-i:hover + .rp-capsule-i::before,
.rp-capsule-i:focus-visible::before, .rp-capsule-i:focus-visible + .rp-capsule-i::before { opacity: 0; }
.rp-capsule-i:focus-visible { box-shadow: 0 0 0 2px color-mix(in srgb, var(--fc) 40%, transparent); }


/* wide screens: all highlights on one line */
@media (min-width: 1600px) { .rp-stats { flex-wrap: nowrap; gap: 12px 26px; } }

/* 8. Smaller screens */
@media (max-width: 1599px) {
  .table.rt.rp-table td.rp-td-stats { min-width: 400px; }
}
@media (max-width: 1280px) {
  .table.rt.rp-table td.rp-td-stats { min-width: 300px; }
}
@media (max-width: 900px) {
  .rp-head { flex-wrap: wrap; }
  .rp-table col.rp-c-period { width: 220px; }
}
/* up to 1160px (tablets, phones) each report becomes a stacked card: period, highlights, then the download capsule */
@media (max-width: 1160px) {
  .table.rt.rp-table, .rp-table tbody, .rp-table tr, .rp-table td { display: block; width: 100%; }
  .rp-table colgroup, .rp-table thead { display: none; }
  .table.rt.rp-table tbody tr { position: relative; padding: 16px 20px; border-bottom: 1px solid $line; }
  .table.rt.rp-table tbody tr:last-child { border-bottom: 0; }
  .table.rt.rp-table td { padding: 0; border: 0; background: transparent !important; }
  .table.rt.rp-table tbody tr.is-latest { background: color-mix(in srgb, $signal-active 3.5%, $card); }
  .table.rt.rp-table tbody tr td:first-child { position: static; }
  .table.rt.rp-table tbody tr td:first-child::before { top: 14px; bottom: 14px; }
  .table.rt.rp-table td.rp-td-stats { margin-top: 14px; min-width: 0; }
  .table.rt.rp-table td.rp-td-dl { margin-top: 14px; text-align: left; }
}
@media (max-width: 700px) {
  .table.rt.rp-table tbody tr { padding: 14px 16px; }
    .rp-stats { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 12px 12px; }
  .rp-stat { min-width: 0; }
  .rp-stat-k { white-space: normal; line-height: 1.25; }
}

===== FILE: src/ModelEval/styles/_reset.scss =====
// SemcoEval's global.scss styles names Model Eval uses too (.btn, .card, .badge, .pill, …). Inside Model Eval every element
// starts again from the browser's defaults, so the look comes from the files after this one only. (Drawings are left
// out: their colours are attributes, which this would remove.)
*:where(:not(svg, svg *)), *:where(:not(svg, svg *))::before, *:where(:not(svg, svg *))::after { all: revert; }

===== FILE: src/ModelEval/styles/_rich.scss =====
@use "variables" as *;
@use "helpers" as *;

/* ==========================================================================
   Page motion, the jobs, recipes, reports and explorer tables, and the logo's motion.
   ========================================================================== */

/* 1. Motion & type --------------------------------------------------------- */

@keyframes me-pulse {
  0% { box-shadow: 0 0 0 0 rgba($signal, 0.45); }
  70% { box-shadow: 0 0 0 7px rgba($signal, 0); }
  100% { box-shadow: 0 0 0 0 rgba($signal, 0); }
}

/* 5. Page motion: each block glides up out of a soft blur, one after another */
@keyframes me-rise { from { opacity: 0; transform: translateY(8px); filter: blur(3px); } to { opacity: 1; transform: none; filter: none; } }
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
.card { border-color: $line; border-radius: 18px; box-shadow: $shadow-2; }
.card-flat { box-shadow: none; }
.card > .table-wrap .table th:first-child { border-top-left-radius: 18px; }
.card > .table-wrap .table th:last-child { border-top-right-radius: 18px; }
.card-head.has-ico { display: flex; align-items: center; gap: 12px; padding-bottom: 14px; margin-bottom: 16px; border-bottom: 1px solid $line; }
.card-head.has-ico .card-title::before { display: none; }
.card-ico {
  width: 36px; height: 36px; border-radius: 11px; flex: none; display: grid; place-items: center; color: $signal-active;
  background: $wash;
  border: 1px solid color-mix(in srgb, $signal-active 18%, transparent); box-shadow: none;
}
.card-ico.sky { color: $sky-text; background: $sky-ink-wash; border-color: $sky-line; box-shadow: none; }
.card-ico.gold { color: $amber-ink; background: $amber-ink-wash; border-color: $amber-line; box-shadow: none; }

.stat { border-color: $line; border-radius: 18px; box-shadow: $shadow-2; }
.stat:hover { box-shadow: $shadow-3; }
.stat-ico { width: 36px; height: 36px; border-radius: 11px; box-shadow: none; }
.stat-value { font-size: 30px; }

.welcome { border-radius: 22px; box-shadow: none; }

/* buttons */
.btn-outline { border-color: $line; box-shadow: $shadow-1; }
.btn-solid { overflow: hidden; box-shadow: none; }

/* inputs: soft inset, crisp focus */
.input { box-shadow: none; }
.input:focus { box-shadow: 0 0 0 4px rgba($signal, 0.14); }
.segmented, .tabs { background: $paper; box-shadow: none; border-color: $line; }
.seg.is-active, .tab.is-active { box-shadow: $shadow-2, 0 0 0 1px $line; }

/* tables: a signal tick on the hovered row */
.table-hover tbody tr td:first-child { position: relative; }
.table-hover tbody tr:hover td:first-child::before {
  content: ""; position: absolute; left: 0; top: 8px; bottom: 8px; width: 3px; border-radius: 0 3px 3px 0; background: $signal-active;
}
.card-body .table-hover tbody tr:hover td:first-child::before { display: none; }

/* GPU tiles light up with their load */
.gpu { border-color: $line; background: $paper; box-shadow: $shadow-1; }
.server-ico { width: 40px; height: 40px; border-radius: 12px; background: $wash; box-shadow: none; }

.empty {
  border-color: $line;
  background: $paper;
}

/* 7. Jobs list: status tiles that filter, rows with a coloured edge --------- */
.jt-stats { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 14px; margin-bottom: 18px; }
.jt-stat {
  --c: #{$signal-active}; --tint: #{$wash};
  position: relative; overflow: hidden; display: flex; align-items: center; gap: 14px; padding: 16px 18px; border-radius: 16px;
  border: 1px solid $line; background: $card; box-shadow: $shadow-1;
  cursor: pointer; text-align: left; font: inherit; color: $ink;
  transition: border-color 0.15s, box-shadow 0.2s, transform 0.2s var(--glide);
}
.jt-stat:hover { transform: translateY(-2px); box-shadow: $shadow-2; }
.jt-stat.on { border-color: var(--c); box-shadow: 0 0 0 1px var(--c); }
.jt-stat.run { --c: #{$sky-text}; --tint: #{$sky-ink-wash}; }
.jt-stat.ok { --c: #{$ok}; --tint: #{$ok-wash}; }
.jt-stat.bad { --c: #{$danger-text}; --tint: #{$danger-wash}; }
.jt-stat-ico { width: 40px; height: 40px; border-radius: 12px; display: grid; place-items: center; background: var(--tint); color: var(--c); flex: none; }
.jt-stat b { display: block; font-family: $font-display; font-size: 26px; font-weight: 700; line-height: 1.1; letter-spacing: -0.02em; font-variant-numeric: tabular-nums; }
.jt-stat small { font-size: 12.5px; color: $ink-2; font-weight: 550; }

.jl-card { overflow: hidden; }
.jl-bar { display: flex; align-items: center; gap: 10px; padding: 14px 18px; border-bottom: 1px solid $line; flex-wrap: wrap; background: $paper; }
.jl-search { position: relative; width: 280px; max-width: 100%; }
.jl-search .icon { position: absolute; left: 11px; top: 50%; transform: translateY(-50%); color: $ink-3; pointer-events: none; }
.jl-search .input { padding-left: 34px; }
.jl-count { font-size: 13px; color: $ink-2; }
.jl-count b { color: $ink; }

.jl-list { list-style: none; margin: 0; padding: 0; }
.jl-row {
  --c: #{$sky-text};
  position: relative; display: grid; grid-template-columns: auto minmax(0, 1fr) auto; gap: 16px; align-items: center;
  padding: 16px 18px 16px 20px; border-bottom: 1px solid $line; cursor: pointer; outline: none;
  animation: me-rise 0.4s var(--glide) both; transition: background-color 0.15s;
}
.jl-row:last-child { border-bottom: 0; }
.jl-row::before { content: ""; position: absolute; left: 0; top: 12px; bottom: 12px; width: 3.5px; border-radius: 0 4px 4px 0; background: var(--c); opacity: 0.9; transition: top 0.2s, bottom 0.2s; }
.jl-row:hover, .jl-row:focus-visible { background: color-mix(in srgb, var(--c) 4%, $card); }
.jl-row:hover::before, .jl-row:focus-visible::before { top: 6px; bottom: 6px; }
.jl-row.ok { --c: #{$ok}; }
.jl-row.warn { --c: #{$amber-ink}; }
.jl-row.bad { --c: #{$danger-text}; }
.jl-row.wait, .jl-row.off { --c: #{$ink-3}; }
.jl-ico {
  width: 40px; height: 40px; border-radius: 50%; display: grid; place-items: center; flex: none;
  color: var(--c); background: color-mix(in srgb, var(--c) 11%, $card);
  box-shadow: inset 0 0 0 1px color-mix(in srgb, var(--c) 22%, transparent);
}
.jl-row.wait .jl-ico, .jl-row.off .jl-ico { color: $ink-2; }
.jl-row.run .jl-ico { animation: me-pulse 1.6s infinite; }
.jl-main { display: grid; gap: 5px; min-width: 0; }
.jl-top { display: flex; align-items: center; gap: 8px; min-width: 0; flex-wrap: wrap; }
.jl-name { font-size: 15px; font-weight: 650; color: $ink; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; max-width: 420px; }
.jl-id { font-family: $font-mono; font-size: 11.5px; color: $ink-2; background: $ink-wash; padding: 1px 7px; border-radius: 6px; }
.jl-path { font-family: $font-mono; font-size: 11.5px; color: $ink-3; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.jl-meta { display: flex; flex-wrap: wrap; gap: 4px 16px; font-size: 12.5px; color: $ink-2; }
.jl-meta span { display: inline-flex; align-items: center; gap: 5px; min-width: 0; }
.jl-meta .icon { color: $ink-3; }
.jl-meta b { color: $ink; font-weight: 600; }
.jl-phase { max-width: 360px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; display: inline-block !important; }
.jl-side { display: flex; align-items: center; gap: 18px; }
.jl-best { text-align: right; width: 110px; }
.jl-best b { display: block; font-family: $font-display; font-size: 20px; font-weight: 700; letter-spacing: -0.02em; line-height: 1.15; font-variant-numeric: tabular-nums; }
.jl-best.has b { color: $ink; }
.jl-best small { font-size: 11px; color: $ink-3; white-space: nowrap; }
.jl-chips { display: grid; gap: 6px; justify-items: end; width: 150px; }
.jl-go { color: $ink-3; transition: transform 0.2s var(--glide), color 0.2s; }
.jl-row:hover .jl-go { transform: translateX(3px); color: $signal-active; }

/* 8. Small screens & reduced motion ---------------------------------------- */
@media (max-width: 899px) {
  .jt-stats { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .jl-row { grid-template-columns: auto minmax(0, 1fr); }
  .jl-side { grid-column: 2; justify-content: space-between; }
  .jl-go { display: none; }
}
@media (max-width: 599px) { .jl-best { text-align: left; } }

.login { min-height: calc(100 * var(--vh, 1vh)); }

/* 10. Logo "Peak M" motion (see Logo.tsx): a slow 9 s loop. The global reduced-motion rule in _app.scss stops it. */
.pm .pm-m { stroke-opacity: 0.92; }
.pm .pm-glow { stroke-opacity: 0; stroke-dasharray: 16 184; filter: drop-shadow(0 0 1.5px rgba(#fff, 0.9)); }
.pm .pm-spark, .pm .pm-ring { transform-box: fill-box; transform-origin: center; }
.pm .pm-ring { opacity: 0; }
.pm .pm-shine { transform-box: view-box; transform-origin: 0 0; transform: translateX(-10px) rotate(20deg); }

/* one 9 s cycle, repeated forever: draw the M, raise the line, pop the spark, hold (the spark breathes and a light
   glides along the M), then erase in reverse (spark, line, M) and draw again */
.pm.is-animated .pm-m { stroke-dasharray: 100; animation: me-pm-m 9s var(--glide) infinite both; }
.pm.is-animated .pm-rise { stroke-dasharray: 100; animation: me-pm-rise 9s ease-in-out infinite both; }
.pm.is-animated .pm-spark { animation: me-pm-spark 9s ease-in-out infinite both; }
.pm.is-animated .pm-ring { animation: me-pm-ring 9s ease-out infinite both; }
.pm.is-animated .pm-glow { animation: me-pm-glide 9s ease-in-out infinite both; }
.pm.is-animated .pm-shine { animation: me-pm-shine 9s ease-in-out 3s infinite both; }
@keyframes me-pm-m {
  0% { stroke-dashoffset: 100; }
  14%, 82% { stroke-dashoffset: 0; }
  96%, 100% { stroke-dashoffset: 100; }
}
@keyframes me-pm-rise {
  0%, 13% { stroke-dashoffset: 100; }
  19%, 76% { stroke-dashoffset: 0; }
  81%, 100% { stroke-dashoffset: 100; }
}
@keyframes me-pm-spark {
  0%, 18% { transform: scale(0); }
  22% { transform: scale(1.25); }
  25% { transform: scale(1); }
  40% { transform: scale(1.14); }
  55% { transform: scale(1); }
  68% { transform: scale(1.14); }
  72% { transform: scale(1); }
  76%, 100% { transform: scale(0); }
}
@keyframes me-pm-ring {
  0%, 24% { opacity: 0; transform: scale(1); }
  25% { opacity: 0.7; transform: scale(1); }
  45%, 100% { opacity: 0; transform: scale(2.3); }
}
@keyframes me-pm-glide {
  0%, 30% { stroke-dashoffset: 16; stroke-opacity: 0; }
  34% { stroke-opacity: 1; }
  62% { stroke-dashoffset: -100; stroke-opacity: 1; }
  66%, 100% { stroke-dashoffset: -100; stroke-opacity: 0; }
}
@keyframes me-pm-shine { 0% { transform: translateX(-10px) rotate(20deg); } 40%, 100% { transform: translateX(80px) rotate(20deg); } }

.logo:hover .logo-mark { transform: rotate(-3deg) scale(1.04); }

/* 11. Recipes page: "Waiting for approval" comes first as its own full-width card, with the recipes to approve
   laid out side by side; the library table follows at full width. */
.recipes-page > .col { grid-column: span 12; }
.recipes-page > .col:last-child { order: -1; }
.rt-drafts { display: grid; grid-template-columns: repeat(auto-fill, minmax(min(340px, 100%), 1fr)); gap: 12px; margin-bottom: 16px; }
.recipes-page .table td { vertical-align: middle; }
.recipes-page .panel .btn { flex: none; }

/* the recipe and report tables: a titled card, airy rows with a small badge, a verified-setups meter, image pills and a
   signal edge on the hovered row */
.rt-card { overflow: hidden; }
.rt-head { display: flex; align-items: center; gap: 12px; padding: 16px 20px; border-bottom: 1px solid $line;
  background: $card; }
.rt-title { font-family: $font-display; font-size: 15.5px; font-weight: 700; letter-spacing: -0.01em; }
.table.rt th { background: $paper; padding: 10px 16px; font-size: 10.5px; letter-spacing: 0.09em;
  color: $ink-2; border-bottom: 1px solid $line; }
.card > .table-wrap .table.rt th:first-child, .card > .table-wrap .table.rt th:last-child { border-radius: 0; }
.table.rt th:first-child, .table.rt td:first-child { padding-left: 20px; }
.table.rt th:last-child, .table.rt td:last-child { padding-right: 20px; }
.table.rt td { padding: 14px 16px; border-bottom: 1px solid color-mix(in srgb, $line 70%, transparent); transition: background-color 0.18s; }
.table.rt tbody tr { animation: me-rise 0.45s var(--glide) both; }
.table.rt tbody tr:nth-child(even) td { background: color-mix(in srgb, $paper 70%, transparent); }
.table.rt tbody tr:hover td { background: color-mix(in srgb, $signal-active 5%, $card); }
.table.rt tbody tr td:first-child { position: relative; }
.table.rt tbody tr td:first-child::before { content: ""; position: absolute; left: 0; top: 10px; bottom: 10px; width: 3px; border-radius: 0 3px 3px 0;
  background: $signal-active; opacity: 0; transform: scaleY(0.4); transition: opacity 0.2s, transform 0.25s var(--glide); }
.table.rt tbody tr:hover td:first-child::before { opacity: 1; transform: none; }
.table.rt tbody tr.is-off td { opacity: 0.6; }
.rt-fam { display: flex; align-items: center; gap: 12px; min-width: 0; }
.rt-mono { width: 30px; height: 30px; border-radius: 6px; flex: none; display: grid; place-items: center; font-family: $font-display;
  font-size: 11.5px; font-weight: 700; letter-spacing: 0.02em; color: #fff; background: $signal;
  box-shadow: none; transition: transform 0.3s var(--glide); }
.table.rt tbody tr:hover .rt-mono { transform: rotate(-4deg) scale(1.06); }
.rt-mono.sky { background: $sky-ink; }
.rt-name { font-weight: 650; font-size: 14px; color: $ink; max-width: 220px; }
.rt-sub { font-size: 11.5px; color: $ink-3; max-width: 220px; }
.rt-meter { display: grid; gap: 6px; min-width: 120px; }
.rt-meter-t { display: flex; align-items: baseline; gap: 5px; font-size: 12px; color: $ink-2; white-space: nowrap; }
.rt-meter-t b { font-size: 14px; color: $ink; }
.rt-track { height: 6px; border-radius: 99px; background: $ink-wash; overflow: hidden; box-shadow: none; }
.rt-track i { display: block; height: 100%; border-radius: 99px; background: $signal-active; transform-origin: left; animation: me-rt-grow 0.9s var(--glide) 0.2s both; }
@keyframes me-rt-grow { from { transform: scaleX(0); } }
.rt-image { display: inline-block; max-width: 230px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; vertical-align: middle;
  font-family: $font-mono; font-size: 11.5px; color: $ink; padding: 3px 9px; border-radius: 7px;
  background: $ink-wash; border: 1px solid $line; }
.rt-image.is-default { color: $ink-3; background: transparent; border-style: dashed; }
.rt-date { font-size: 13px; font-weight: 550; color: $ink; white-space: nowrap; font-variant-numeric: tabular-nums; }
.table.rt td.right .rt-sub { margin-left: auto; }

/* Reports: the summary of each report as plain, neutral pill chips ("GPU util 71%") that wrap neatly */
.rt-chips { display: flex; flex-wrap: wrap; gap: 6px; }
.rt-chip { display: inline-flex; align-items: center; gap: 4px; height: 24px; padding: 0 10px; border-radius: 999px; white-space: nowrap;
  font-size: 12px; color: $ink-2; background: $card; border: 1px solid $line; }
.rt-chip b { font-weight: 600; color: $ink; font-variant-numeric: tabular-nums; }
.rt-chip.mono { font-family: $font-mono; font-size: 11px; }
.rt-chip.more { border-style: dashed; color: $ink-3; }
.rt-big { font-family: $font-display; font-size: 15px; font-weight: 700; color: $ink; }
.table.rt.table-hover tbody tr:hover td:first-child::before { top: 10px; bottom: 10px; }
.table.rt td .btn-group { box-shadow: $shadow-1; border-radius: 9px; }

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
.table.rt.tx tbody tr.is-alt td { background: color-mix(in srgb, $paper 70%, transparent); }
.table.rt.tx tbody tr:not(.tx-detail):hover td { background: color-mix(in srgb, $signal-active 5%, $card); }
.table.rt.tx tbody tr.is-open td { border-bottom-color: transparent; background: color-mix(in srgb, $signal-active 4%, $card); }
.table.rt.tx tbody tr.is-open td:first-child::before { opacity: 1; transform: none; }

/* settings: one line, chips that do not fit are hidden and counted on the "+N" button */
.tx-line { display: flex; align-items: center; gap: 6px; min-width: 0; width: 100%; }
.tx-clip { position: relative; display: flex; gap: 6px; flex: 0 1 auto; min-width: 0; overflow: hidden; }
.tx-clip .rt-chip { flex: none; }
.tx-clip .rt-chip.is-out { position: absolute; left: 0; top: 0; visibility: hidden; pointer-events: none; }
.rt-chip.is-match { color: $signal-active; border-color: color-mix(in srgb, $signal-active 45%, $line); background: $wash; }
.rt-chip.is-match b { color: $signal-active; }
.tx-more { flex: none; cursor: pointer; font: inherit; font-size: 12px; font-weight: 600; transition: color 0.15s, border-color 0.15s, background-color 0.15s; }
.tx-more:hover, .tx-more.is-on { color: $signal-active; border-style: solid; border-color: color-mix(in srgb, $signal-active 45%, $line); background: $wash; }

/* result: tok/s/GPU over the accuracy check, a trophy for the best trial of its job */
.tx-perf { display: inline-flex; align-items: center; gap: 6px; }
.tx-best { display: inline-grid; place-items: center; width: 22px; height: 22px; border-radius: 7px; color: $ok;
  background: $ok-wash; border: 1px solid $ok-line; }
.tx-acc { font-size: 12px; font-weight: 600; color: $ink-2; margin-top: 3px; white-space: nowrap; }
.tx-acc.is-up, .tx-facts b.is-up { color: $ok; }
.tx-acc.is-dip, .tx-facts b.is-dip { color: $amber-ink; }
.tx-acc.is-down, .tx-facts b.is-down { color: $danger-text; }

/* open / close arrow */
.tx-chev { color: $ink-3; border: 1px solid transparent; }
.tx-chev svg { transition: transform 0.25s var(--glide); }
.tx-chev.is-on { color: $signal-active; background: $wash; border-color: color-mix(in srgb, $signal-active 30%, $line); }
.tx-chev.is-on svg { transform: rotate(180deg); }
.table.rt.tx tbody tr:hover .tx-chev:not(.is-on) { color: $ink; background: $paper; }

/* the opened row */
.table.rt.tx tbody tr.tx-detail { animation: none; cursor: default; }
.table.rt.tx tbody tr.tx-detail td { padding: 0 20px 16px; background: color-mix(in srgb, $signal-active 4%, $card); }
.table.rt.tx tbody tr.tx-detail td:first-child::before { display: none; }
.tx-panel { display: grid; grid-template-columns: minmax(0, 1fr) 320px; gap: 20px; padding: 16px 18px; border-radius: 12px;
  background: $card; border: 1px solid $line; box-shadow: $shadow-1; animation: me-tx-open 0.28s var(--glide) both; }
@keyframes me-tx-open { from { opacity: 0; transform: translateY(-4px); } }
.tx-sec-t { font-size: 10.5px; font-weight: 700; letter-spacing: 0.09em; text-transform: uppercase; color: $ink-2; margin-bottom: 10px; }
.tx-kv { display: grid; grid-template-columns: repeat(auto-fill, minmax(210px, 1fr)); gap: 6px; margin: 0; }
.tx-kv-i { display: flex; align-items: baseline; justify-content: space-between; gap: 10px; min-width: 0; padding: 6px 10px; border-radius: 8px;
  background: $paper; border: 1px solid color-mix(in srgb, $line 70%, transparent); font-family: $font-mono; font-size: 11.5px; }
.tx-kv-i dt { color: $ink-2; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; min-width: 0; }
.tx-kv-i dd { margin: 0; color: $ink; font-weight: 600; text-align: right; overflow-wrap: anywhere; font-variant-numeric: tabular-nums; }
.tx-kv-i.is-match { background: $wash; border-color: color-mix(in srgb, $signal-active 40%, $line); }
.tx-kv-i.is-match dt, .tx-kv-i.is-match dd { color: $signal-active; }
.tx-kv-i.is-off dd { color: $ink-3; font-weight: 500; }
.tx-side { display: grid; align-content: start; gap: 12px; padding-left: 20px; border-left: 1px solid $line; min-width: 0; }
.tx-facts { display: grid; gap: 7px; }
.tx-facts > div { display: flex; align-items: center; justify-content: space-between; gap: 12px; font-size: 12.5px; min-height: 24px; }
.tx-facts span { color: $ink-3; }
.tx-facts b { font-weight: 650; color: $ink; display: inline-flex; align-items: center; gap: 6px; }
.tx-best-l { font-style: normal; font-size: 11px; font-weight: 600; color: $ok; background: $ok-wash;
  border: 1px solid $ok-line; border-radius: 99px; padding: 1px 7px; }
.tx-agent { max-width: 680px; padding: 8px 10px; border-radius: 8px; background: $paper; border: 1px solid $line; }
.tx-actions { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
.tx-actions .icon-btn { margin-left: auto; border: 1px solid $line; }

/* narrower screens: source moves into the opened row, then settings, then status */
/* A hidden column keeps its cells (so the others stay in their columns): its <col> goes to zero width and its cells
   are emptied of padding and content. */
@media (max-width: 1280px) { .tx col.tx-c-src { width: 0; } .tx .tx-src { padding: 0 !important; overflow: hidden; font-size: 0; } .tx .tx-src > * { display: none; } }
@media (max-width: 1100px) { .tx-all { display: none; } .rt-card:has(.tx) .rt-head { flex-wrap: wrap; } }
@media (max-width: 1000px) { .tx-panel { grid-template-columns: 1fr; } .tx-side { padding-left: 0; border-left: 0; padding-top: 14px; border-top: 1px solid $line; } }
@media (max-width: 1000px) { .tx col.tx-c-set { width: 0; } .tx col.tx-c-trial { width: auto; }
  .tx .tx-set { padding: 0 !important; overflow: hidden; font-size: 0; } .tx .tx-set > * { display: none; } }
@media (max-width: 520px) { .tx col.tx-c-st { width: 0; } .tx .tx-st { padding: 0 !important; overflow: hidden; font-size: 0; } .tx .tx-st > * { display: none; }
  .tx col.tx-c-res { width: 104px; } .tx .rt-mono { display: none; }
  .table.rt.tx tbody tr.tx-detail td { padding: 0 10px 12px; } .tx-panel { padding: 14px; } }

/* reduced motion: the logo stands still, fully drawn */
@media (prefers-reduced-motion: reduce) {
  .pm.is-animated :is(.pm-m, .pm-rise, .pm-spark, .pm-ring, .pm-glow, .pm-shine) { animation: none; stroke-dasharray: none; }
}

===== FILE: src/ModelEval/styles/_root.scss =====
// The two elements Model Eval is drawn in: shape, motion and text defaults, and the few rules that depend on the theme.
@use "variables" as *;

$root: ":is(#model-eval, #model-eval-portal)";

#{$root} {
  color-scheme: light;
  --danger-text: #{$danger}; --sky-text: #{$sky-ink};     // used by _helpers.scss
  --radius-xl: 20px;
  --radius-lg: 16px;
  --radius: 12px;
  --radius-sm: 9px;
  --ease: cubic-bezier(0.2, 0.8, 0.2, 1);
  --glide: cubic-bezier(0.22, 1, 0.36, 1);

  font-family: $font-body;
  font-size: 14px;
  line-height: 1.55;
  letter-spacing: 0.003em;
  color: $ink;
  -webkit-text-size-adjust: 100%;
  text-size-adjust: 100%;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  font-feature-settings: "cv11", "ss01", "ss03";
  text-rendering: optimizeLegibility;
}
/* Model Eval scrolls by itself, so long pages get a scrollbar whatever the frame around it does (AppShell's <main> may
   scroll, or be a fixed-height column that cuts off what doesn't fit). It is as tall as that frame, never taller than
   the window. */
#model-eval {
  flex: 1 1 0%; width: 100%; min-width: 0; min-height: 0;
  height: 100%; max-height: calc(100 * var(--vh, 1vh));
  overflow: hidden auto;
  background: $paper;
}

[data-theme="dark"] #{$root} {
  color-scheme: dark; --danger-text: #{$red}; --sky-text: #{$sky};

  .btn-solid { border-color: $ink-3; }
  .welcome .btn-solid { border-color: #fff; }
  .attn-item { background: color-mix(in srgb, $paper 85%, transparent); }
  .rp-capsule { background: $paper; }
  .rp-foot { background: color-mix(in srgb, $paper 70%, $card); }
}

/* Large screens: wider than 1800px, everything is drawn 12% larger (text, spacing and icons together, so proportions
   stay the same). Change --zoom to tune it. --vh is one viewport-height unit in zoomed pixels. */
@media (min-width: 1800px) {
  #{$root} { --zoom: 1.12; zoom: var(--zoom); --vh: calc(1vh / var(--zoom)); --vw: calc(1vw / var(--zoom)); }
}

===== FILE: src/ModelEval/styles/_system.scss =====
@use "variables" as *;
@use "helpers" as *;

/* The building blocks of ui/compat.tsx (used by Model downloads, AI Perf, Compare jobs and a few job-page parts),
   and the pieces those pages added. Same tokens as _app.scss, so light and dark come from one place. */

/* text */
.ty { margin: 0; }
.ty-body1 { font-size: 15px; line-height: 1.5; }
.ty-body2 { font-size: 13.5px; line-height: 1.5; }
.ty-caption { font-size: 12px; line-height: 1.5; }
.ty-subtitle2 { font-size: 14px; font-weight: 650; }
.ty-h5 { font-size: 22px; font-weight: 700; letter-spacing: -0.015em; line-height: 1.25; }
.ty-h6 { font-size: 18px; font-weight: 700; letter-spacing: -0.01em; line-height: 1.3; }
.ty-overline { font-size: 11px; font-weight: 650; letter-spacing: 0.06em; text-transform: uppercase; }
hr.divider { border: 0; }

/* links & buttons */
.link-inherit { color: inherit; font-weight: inherit; }
.link-plain:hover { text-decoration: none; }
.btn-inherit { color: inherit; }
.btn-bare { background: none; border: 0; padding: 0; margin: 0; font: inherit; color: inherit; text-align: inherit; cursor: pointer; }
.btn-bare:focus-visible, .list-btn:focus-visible, .menu-item:focus-visible, .wf-opt:focus-visible { outline: none; box-shadow: $ring; }
a.icon-btn { text-decoration: none; }
.icon-btn:disabled { opacity: 0.4; cursor: default; pointer-events: none; }
.alert-split { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
.badge.is-clickable { cursor: pointer; }
.badge.is-clickable:hover { border-color: var(--c); }
.badge { max-width: 100%; }

/* a number on an icon or a menu line */
.count-wrap { position: relative; display: inline-flex; }
.count-dot {
  position: absolute; top: -6px; right: -7px; min-width: 14px; height: 14px; padding: 0 2px; border-radius: 9px; display: grid; place-items: center;
  font-size: 9.5px; font-weight: 700; line-height: 1; color: #fff; background: $signal; border: 1.5px solid $card; box-sizing: content-box;
}
.count-dot.is-error { background: $danger; }
.count-dot.is-warning { background: $amber-ink; }

/* progress */
.lin { position: relative; height: 6px; border-radius: 99px; background: $ink-wash; overflow: hidden; }
.lin > span { display: block; height: 100%; border-radius: inherit; background: $signal-active; transition: width 0.6s var(--ease); }
.lin.is-busy > span { width: 35%; animation: me-lin-busy 1.5s ease-in-out infinite; }
@keyframes me-lin-busy { from { transform: translateX(-100%); } to { transform: translateX(290%); } }

/* tables */
.table td.cell-check, .table th.cell-check { width: 44px; padding-right: 0; }
.table td.cell-bare, .table th.cell-bare { padding: 0; }
.pager { display: flex; align-items: center; justify-content: flex-end; flex-wrap: wrap; gap: 8px 12px; padding: 10px 16px; border-top: 1px solid $line; }
.pager-select { border: 1px solid $line; border-radius: 8px; background: $card; color: $ink; font: inherit; padding: 3px 6px; }

/* fields */
.input-box { position: relative; display: flex; align-items: center; gap: 8px; }
.input-box > .input { flex: 1; min-width: 0; }
.input-unit { font-size: 12.5px; color: $ink-2; flex: none; display: inline-flex; align-items: center; }
.textarea.input { height: auto; }
.fcl { display: inline-flex; align-items: center; }
.combo { position: relative; }
.combo-list {
  position: absolute; z-index: 20; left: 0; right: 0; top: calc(100% + 6px); max-height: 320px; overflow: auto; margin: 0; padding: 5px; list-style: none;
  background: $card; border: 1px solid $line; border-radius: 12px; box-shadow: $shadow-4;
}
.combo-item { padding: 8px 10px; border-radius: 8px; cursor: pointer; font-size: 13.5px; }
.combo-item.is-at { background: $wash; }
.combo-none { padding: 10px; font-size: 13px; color: $ink-2; }

/* windows: dialog with its own parts, side panel, menu */
.dialog.dialog-parts { width: 100%; display: flex; flex-direction: column; overflow: hidden; outline: none; }
.dialog-parts > .dialog-body { overflow: auto; flex: 1; min-height: 0; padding-top: 10px; }
.dialog-parts > .dialog-actions { border-top: 1px solid $line; padding: 12px 20px; }
.dialog-actions { flex-wrap: wrap; }
.sheet { position: fixed; inset: 0; z-index: 1200; }
.sheet-backdrop { position: absolute; inset: 0; background: rgba(#000, 0.5); backdrop-filter: blur(2px); animation: me-fadeIn 0.15s ease; }
.sheet-panel {
  position: absolute; top: 0; right: 0; bottom: 0; max-width: 100%; overflow: auto; outline: none;
  background: $card; border-left: 1px solid $line; box-shadow: $shadow-4; animation: me-sheet-in 0.26s var(--ease);
}
@keyframes me-sheet-in { from { transform: translateX(40px); opacity: 0; } to { transform: none; opacity: 1; } }
.pop-wrap { position: fixed; inset: 0; z-index: 1400; }
.pop-backdrop { position: absolute; inset: 0; }
.pop {
  position: absolute; max-width: calc(100% - 16px); max-height: calc(100% - 16px); overflow: auto; outline: none;
  background: $card; border: 1px solid $line; border-radius: 14px; box-shadow: $shadow-4; animation: me-dialogIn 0.14s var(--ease);
}
.pop.menu { padding: 5px; min-width: 190px; }
.menu-item {
  display: flex; align-items: center; gap: 9px; width: 100%; padding: 8px 11px; border: 0; border-radius: 9px; background: none; cursor: pointer;
  font: inherit; font-size: 13.5px; color: $ink; text-align: left; text-decoration: none;
}
.menu-item:hover { background: $paper; }
.menu-item:disabled { opacity: 0.45; cursor: default; }
.list-btn {
  display: block; width: 100%; padding: 9px 12px; border: 0; border-radius: 10px; background: none; cursor: pointer; font: inherit; color: $ink; text-align: left;
}
.list-btn:hover { background: $paper; }
.list-btn.is-on { background: $wash; }
.list-text { min-width: 0; }

/* job page */
.trial-gpus { display: inline-flex; align-items: center; gap: 8px; flex-wrap: wrap; }
.trial-gpus.is-stacked { flex-direction: column; align-items: flex-start; gap: 4px; }
.gpu-sq.sm { width: 8px; height: 8px; border-radius: 2.5px; }
.checklist { margin: 0; padding-left: 20px; }
.checklist li + li { margin-top: 5px; }
.checklist li::marker { color: $ink-3; font-size: 12px; }
.plan-log { display: grid; grid-template-columns: max-content max-content max-content max-content minmax(0, 1fr); gap: 5px 12px; align-items: baseline; }
.plan-log .dim { color: rgba(#fff, 0.55); } .plan-log .tr { color: $sky; } .plan-log .what { overflow-wrap: anywhere; }
.log-ok { color: $ink-solid-ok; } .log-bad { color: $red; }
@media (max-width: 700px) { .plan-log { grid-template-columns: max-content max-content max-content minmax(0, 1fr); } .plan-log .what { grid-column: 1 / -1; margin-bottom: 8px; } }
.hide-empty:empty { display: none; }
.md-recipe + .md-recipe { margin-top: 8px; }

/* submit: which workflow */
.wf { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 12px; margin-bottom: 22px; }
.wf-opt {
  display: flex; align-items: center; gap: 12px; padding: 13px 15px; border: 1px solid $line; border-radius: 14px; background: $card;
  color: $ink; font: inherit; text-align: left; cursor: pointer; transition: border-color 0.15s, box-shadow 0.2s, background-color 0.15s;
}
.wf-opt b { display: block; font-size: 14px; font-weight: 700; }
.wf-opt small { display: block; font-size: 12px; line-height: 1.35; color: $ink-2; margin-top: 1px; }
.wf-ico { flex: none; width: 36px; height: 36px; border-radius: 11px; display: grid; place-items: center; color: $ink-2; background: $ink-wash; }
.wf-opt:hover { border-color: color-mix(in srgb, $signal-active 45%, $ink-3); }
.wf-opt.is-on { border-color: $signal-active; box-shadow: 0 0 0 1px $signal-active; background: color-mix(in srgb, $signal-active 5%, $card); }
.wf-opt.is-on .wf-ico { color: $signal-active; background: $wash; }
@media (max-width: 760px) { .wf { grid-template-columns: 1fr; gap: 8px; } }

/* jobs list and recipes */
.jl-lead { display: flex; flex-direction: column; align-items: center; gap: 8px; }
.jl-profile { font-size: 12px; color: $ink-2; margin-top: 3px; overflow-wrap: anywhere; }
.rt-find { display: flex; align-items: center; flex-wrap: wrap; gap: 10px 16px; padding: 14px 18px; }

/* a table that fills its card edge to edge still keeps the card's inset */
.card-body .table-inset .table th:first-child, .card-body .table-inset .table td:first-child { padding-left: 18px; }
.card-body .table-inset .table th:last-child, .card-body .table-inset .table td:last-child { padding-right: 18px; }
.job-acts { justify-content: flex-end; max-width: 420px; flex-shrink: 0; }
@media (max-width: 899px) { .job-acts { justify-content: flex-start; max-width: 100%; flex-shrink: 1; } }

===== FILE: src/ModelEval/styles/_variables.scss =====
// One set of design tokens for the whole app: SemcoEval's own.
@forward "../../styles/variables";

===== FILE: src/ModelEval/styles/index.scss =====
// Model Eval's look. Everything is limited to #model-eval (its pages) and #model-eval-portal (its dialogs, menus and
// tooltips), so no rule here reaches another SemcoEval page. Colours, shadows and fonts are SemcoEval's own tokens
// (src/styles/_variables.scss and _theme.scss).
@use "sass:meta";
@use "root";

:is(#model-eval, #model-eval-portal) {
  @include meta.load-css("reset");
  @include meta.load-css("app");
  @include meta.load-css("rich");
  @include meta.load-css("menu");
  @include meta.load-css("page-header");
  @include meta.load-css("models");
  @include meta.load-css("dashboard");
  @include meta.load-css("reports");
  @include meta.load-css("system");
}

===== FILE: src/ModelEval/styles/toggle.scss =====
// The sun / moon switch (components/layout/ThemeToggle.tsx) and the change of theme. Not limited to the Model Eval pages:
// the switch sits in SemcoEval's sidebar. Every class name starts with "me-".
@use "variables" as *;

/* ---- the sun / moon switch */
.me-theme-toggle {
  position: relative; display: block; box-sizing: border-box; width: 50px; height: 28px; flex: none; border-radius: 99px; border: 1px solid $line; cursor: pointer; padding: 0;
  background: $ink-wash; transition: border-color 0.2s;
}
.me-theme-toggle:hover { border-color: $ink-3; }
.me-tt-knob {
  position: absolute; top: 2px; left: 2px; width: 22px; height: 22px; border-radius: 50%; display: grid; place-items: center;
  color: $signal-active; background: $card; box-shadow: $shadow-2; transition: transform 0.3s cubic-bezier(0.22, 1, 0.36, 1);
}
.me-tt-knob svg { position: absolute; transition: opacity 0.25s, transform 0.3s; }
.me-tt-moon { opacity: 0; transform: rotate(-60deg) scale(0.6); }
.me-theme-toggle.is-dark .me-tt-knob { transform: translateX(22px); }
.me-theme-toggle.is-dark .me-tt-sun { opacity: 0; transform: rotate(60deg) scale(0.6); }
.me-theme-toggle.is-dark .me-tt-moon { opacity: 1; transform: none; }

/* ---- switching: colours fade instead of jumping */
.me-theme-switching, .me-theme-switching *, .me-theme-switching *::before, .me-theme-switching *::after {
  transition: background-color 0.35s ease, border-color 0.35s ease, color 0.35s ease, fill 0.35s ease, box-shadow 0.35s ease !important;
}

/* ---- diagonal sweep (View Transitions): the new theme is revealed over the old one by theme/theme.ts */
::view-transition-old(root), ::view-transition-new(root) { animation: none; mix-blend-mode: normal; }
::view-transition-new(root) { z-index: 2; }
::view-transition-old(root) { z-index: 1; }
.me-theme-sweep *:not(.me-theme-toggle, .me-theme-toggle *) { transition: none !important; }

===== FILE: src/ModelEval/theme/theme.ts =====
// The light / dark switch. The look is defined in SemcoEval's styles/_variables.scss (tokens) and _theme.scss (their light
// and dark values), selected by <html data-theme="light|dark">. The choice is saved in this browser; until you pick one
// the app is light. If something else in SemcoEval sets data-theme, this file follows it.
import { useEffect, useState } from "react";

/** The accent colours of _variables.scss, for the few places that need a colour in code (charts, the logo). */
export const PALETTE = {
  signal: "#2B2BF5", signalActive: "var(--signal-active)", inkSolid: "#14161B",
  ok: "#0FA968", amber: "#E08600", danger: "#DC2626", sky: "#0EA5E9", rose: "#DB2777", violet: "#6D28D9", emerald: "#059669",
} as const;

/** The text sizes (px) used where a size is set in code: the same kind of text is the same size on every page. */
export const FS = { tiny: 11, small: 12, control: 12.5, body: 13.5, title: 15.5, page: 18, stat: 22, figure: 28, hero: 42 } as const;
/** $font-mono and $font-display of _variables.scss */
export const MONO = "'Segoe UI', Roboto, Arial, sans-serif";
export const DISPLAY = MONO;

export type Theme = "light" | "dark";

const KEY = "semcoeval-theme";

export const savedTheme = (): Theme | null => {
  try {
    const t = localStorage.getItem(KEY);
    return t === "dark" || t === "light" ? t : null;
  } catch { return null; }
};
export const currentTheme = (): Theme => {
  const t = document.documentElement.dataset.theme;
  if (t === "dark" || t === "light") return t;
  return savedTheme() ?? "light";
};
// before the first paint of the app, unless SemcoEval has set it already
if (!document.documentElement.dataset.theme) document.documentElement.dataset.theme = currentTheme();

// Switching to dark sweeps in diagonally from the bottom-left corner to the top right;
// switching to light sweeps from the top-right corner to the bottom left.
// Uses the View Transitions API where the browser has it (Chrome, Edge); elsewhere the colours simply fade.
const SWEEP: Record<Theme, [string, string]> = {
  dark: ["polygon(0% 100%, 0% 100%, 0% 100%)", "polygon(0% 100%, 0% -100%, 200% 100%)"],
  light: ["polygon(100% 0%, 100% 0%, 100% 0%)", "polygon(100% 0%, 100% 200%, -100% 0%)"],
};

function setThemeAttr(t: Theme) {
  document.documentElement.dataset.theme = t;
}

type ViewTransitionDoc = Document & {
  startViewTransition?: (cb: () => void) => { ready: Promise<void>; finished: Promise<void> };
};

export function applyTheme(t: Theme, { animate = true }: { animate?: boolean } = {}) {
  const el = document.documentElement;
  const doc = document as ViewTransitionDoc;
  const reduce = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  if (animate && !reduce && doc.startViewTransition) {
    el.classList.add("me-theme-sweep");
    const vt = doc.startViewTransition(() => setThemeAttr(t));
    vt.ready.then(() => {
      el.animate({ clipPath: SWEEP[t] }, { duration: 750, easing: "cubic-bezier(.65, 0, .35, 1)", pseudoElement: "::view-transition-new(root)" });
    }).catch(() => {});
    vt.finished.finally(() => el.classList.remove("me-theme-sweep"));
    return;
  }
  if (animate) el.classList.add("me-theme-switching"); // fallback: fade colours for a moment
  setThemeAttr(t);
  if (animate) setTimeout(() => el.classList.remove("me-theme-switching"), 450);
}

/** The current theme and a function that flips it (and remembers the choice). */
export function useTheme(): [Theme, () => void] {
  const [theme, setTheme] = useState<Theme>(currentTheme);
  useEffect(() => {
    const watch = new MutationObserver(() => setTheme(currentTheme()));
    watch.observe(document.documentElement, { attributes: true, attributeFilter: ["data-theme"] });
    return () => watch.disconnect();
  }, []);
  const toggle = () => {
    const t: Theme = currentTheme() === "dark" ? "light" : "dark";
    try { localStorage.setItem(KEY, t); } catch { /* private mode */ }
    applyTheme(t);
  };
  return [theme, toggle];
}

===== FILE: src/ModelEval/ui/compat-icons.tsx =====
// Our icons under the reference app's icon names, taking its props (fontSize="small", color, sx).
import type { ComponentType } from "react";
import * as I from "./icons";
import type { IconProps } from "./icons";
import { sxClass, type Sx } from "./sx";

function as(Icon: ComponentType<IconProps>) {
  return function CompatIcon({ fontSize, color, sx, titleAccess }: { fontSize?: "small" | "inherit"; color?: string; sx?: Sx; titleAccess?: string }) {
    const { fontSize: size, ...rest } = (sx ?? {}) as Sx;
    return <Icon size={typeof size === "number" ? size : fontSize === "small" ? 18 : 20} title={titleAccess}
      className={sxClass({ flexShrink: 0, ...(color && color !== "inherit" ? { color: color === "disabled" ? "text.disabled" : `${color}.main` } : {}), ...rest })} />;
  };
}
export const Close = as(I.CloseIcon), CheckCircleOutline = as(I.CheckCircleIcon), CheckCircle = as(I.CheckCircleIcon), ContentCopy = as(I.CopyIcon),
  ErrorSolid = as(I.ErrorIcon), WarningAmber = as(I.WarningIcon), Check = as(I.CheckIcon), ExpandMore = as(I.ExpandMoreIcon), Add = as(I.AddCircleIcon),
  ArrowBack = as(I.ChevronLeftIcon), MoreVert = as(I.MoreIcon), DeleteOutline = as(I.TrashIcon), FileDownloadOutlined = as(I.DownloadIcon),
  Speed = as(I.GaugeIcon), Timelapse = as(I.ClockIcon), NotificationsNone = as(I.BellIcon), NotificationsActive = as(I.BellIcon);

===== FILE: src/ModelEval/ui/compat.tsx =====
// Building blocks with the names and props the reference app uses (Box, Stack, Typography, sx …), drawn with our own
// look: our cards, buttons, badges, fields and colours. Pages brought over from the reference keep their logic line for
// line, and no @mui package is needed. New pages can use either this or the kit in ./index.
import {
  Children, createContext, forwardRef, isValidElement, useContext, useEffect, useId, useLayoutEffect, useMemo, useRef, useState,
  type ChangeEvent, type CSSProperties, type ElementType, type MouseEvent as ReactMouseEvent, type ReactNode,
} from "react";
import { createPortal } from "react-dom";
import { portalRoot } from "../portal";
import {
  Alert as KitAlert, Badge as KitBadge, Button as KitButton, Checkbox as KitCheckbox, Link as KitLink, Spinner, Switch as KitSwitch,
  Tooltip as KitTooltip, cx, pageZoom,
} from "./index";
import { ChevronLeftIcon, ChevronRightIcon, CloseIcon } from "./icons";
import { colorOf, sxClass, type Sx } from "./sx";

// eslint-disable-next-line @typescript-eslint/no-explicit-any
type Any = any;
type Common = {
  sx?: Sx; className?: string; children?: ReactNode;
  onChange?: (e: Any, v?: Any) => void; onClick?: (e: Any) => void; onKeyDown?: (e: Any) => void; onScroll?: (e: Any) => void;
  [prop: string]: Any;
};
const cls = (sx: Sx | undefined, ...more: (string | false | null | undefined)[]) => cx(...more, sxClass(sx)) || undefined;

// ---------------------------------------------------------------- layout & text

export const Box = forwardRef<Any, Common & { component?: ElementType }>(function Box({ component: As = "div", sx, className, ...rest }, ref) {
  return <As ref={ref} className={cls(sx, className)} {...rest} />;
});

const step = (s: unknown) => (s && typeof s === "object" ? s : (s ?? 0));
export const Stack = forwardRef<Any, Common & { direction?: string | object; spacing?: number | object; alignItems?: string; justifyContent?: string; useFlexGap?: boolean; flexWrap?: string }>(
  function Stack({ direction = "column", spacing, alignItems, justifyContent, useFlexGap: _g, flexWrap, component: As = "div", sx, className, ...rest }, ref) {
    return <As ref={ref} className={cls({ display: "flex", flexDirection: direction, gap: step(spacing), alignItems, justifyContent, flexWrap, ...sx }, className)} {...rest} />;
  });

export function Grid({ container, item, spacing, rowSpacing, columnSpacing, xs, sm, md, lg, sx, className, ...rest }: Common) {
  if (container) return <div className={cls({ rowGap: rowSpacing ?? spacing, columnGap: columnSpacing ?? spacing, ...sx }, "grid12", className)} {...rest} />;
  return <div className={cls(sx, item && "col", `c-${xs ?? 12}`, sm && `sm-${sm}`, md && `md-${md}`, lg && `lg-${lg}`, className)} {...rest} />;
}

const TAG: Record<string, ElementType> = { body1: "p", body2: "p", subtitle2: "h6", h6: "h6", h5: "h5", caption: "span", overline: "span" };
export function Typography({ variant = "body1", color, component, sx, className, ...rest }: Common & { variant?: string; color?: string; component?: ElementType }) {
  const As = component ?? TAG[variant] ?? "p";
  return <As className={cls({ ...(color ? { color } : {}), ...sx }, `ty ty-${variant}`, className)} {...rest} />;
}

export const Divider = ({ sx, className, ...rest }: Common) => <hr className={cls(sx, "divider", className)} {...rest} />;

// ---------------------------------------------------------------- surfaces

export const Card = ({ sx, className, ...rest }: Common) => <div className={cls(sx, "card", className)} {...rest} />;
export const CardContent = ({ sx, className, ...rest }: Common) => <div className={cls(sx, "card-body", className)} {...rest} />;

// ---------------------------------------------------------------- buttons & links

const VARIANT = { contained: "solid", outlined: "outline", text: "ghost" } as const;
const SIZE = { small: "sm", medium: "md", large: "lg" } as const;
export function Button({ variant = "text", size = "medium", color, component: _c, sx, className, ...rest }: Common & { variant?: keyof typeof VARIANT; size?: keyof typeof SIZE; color?: string }) {
  const danger = color === "error";
  return <KitButton variant={danger && variant === "contained" ? "danger" : VARIANT[variant]} size={SIZE[size]}
    className={cls(sx, danger && variant !== "contained" && "c-error", color === "inherit" && "btn-inherit", className)} {...rest} />;
}

export const ButtonBase = ({ sx, className, focusRipple: _f, ...rest }: Common) => <button type="button" className={cls(sx, "btn-bare", className)} {...rest} />;

export const IconButton: (p: Common & { ref?: Any }) => JSX.Element = forwardRef<Any, Any>(function IconButton({ size, color, edge: _e, component, sx, className, title, ...rest }, ref) {
  const As = component ?? (rest.href ? "a" : "button");
  return <As ref={ref} {...(As === "button" ? { type: "button" } : {})} title={title ?? rest["aria-label"]}
    className={cls({ ...(color && color !== "inherit" ? { color: `${color}.main` } : {}), ...sx }, "icon-btn", `icon-btn-${size === "small" ? "sm" : "md"}`, className)} {...rest} />;
}) as Any;

export function Link({ component, underline, color, variant, sx, className, to, href, ...rest }: Common) {
  const c = cls({ ...(color && color !== "inherit" ? { color } : {}), ...sx }, variant && `ty ty-${variant}`, color === "inherit" && "link-inherit", underline === "none" && "link-plain", className);
  if (component === "button") return <button type="button" className={cx("link link-btn", c)} {...rest} />;
  if (to !== undefined) return <KitLink to={to} className={c} {...rest} />;
  return <KitLink href={href} className={c} {...rest} />;
}

// ---------------------------------------------------------------- feedback

export function Alert({ severity = "info", action, onClose, icon, sx, className, children, ...rest }: Common & { severity?: "info" | "success" | "warning" | "error" }) {
  return (
    <KitAlert tone={severity} icon={icon !== false} className={cls(sx, className)} {...rest}>
      {action || onClose ? (
        <div className="alert-split"><div className="minw0 grow">{children}</div>{action}
          {onClose && <button type="button" className="icon-btn icon-btn-sm" aria-label="Close" onClick={onClose}><CloseIcon size={14} /></button>}</div>
      ) : children}
    </KitAlert>
  );
}

const TONE: Record<string, "neutral" | "primary" | "info" | "success" | "warning" | "error" | "accent"> = {
  default: "neutral", primary: "primary", secondary: "accent", success: "success", warning: "warning", error: "error", info: "info",
};
export function Chip({ label, color = "default", variant = "filled", size, icon, onClick, sx, className, ...rest }: Common) {
  return <KitBadge tone={TONE[color] ?? "neutral"} variant={variant === "outlined" ? "outline" : "soft"} size={size === "small" ? "sm" : "md"}
    className={cls(sx, onClick && "is-clickable", className)} {...(onClick ? { onClick, role: "button", tabIndex: 0 } : {})} {...rest}
    label={icon ? <>{icon}{label}</> : label} />;
}

export function Badge({ badgeContent, max = 99, color = "error", children }: Common) {
  return <span className="count-wrap">{children}{!!badgeContent && <span className={`count-dot is-${color}`}>{badgeContent > max ? `${max}+` : badgeContent}</span>}</span>;
}

export const CircularProgress = ({ size = 26, sx }: Common) => <Spinner size={size} className={sxClass(sx)} />;
export function LinearProgress({ variant = "indeterminate", value = 0, sx, className, ...rest }: Common) {
  const known = variant === "determinate";
  return <div role="progressbar" aria-valuemin={0} aria-valuemax={100} aria-valuenow={known ? Math.round(value) : undefined}
    className={cls(sx, "lin", !known && "is-busy", className)} {...rest}><span style={known ? { width: `${Math.max(0, Math.min(100, value))}%` } : undefined} /></div>;
}

export function Tooltip({ title, children }: Common) { return <KitTooltip title={title}>{children}</KitTooltip>; }
export const Collapse = ({ in: open, children }: { in: boolean; children?: ReactNode; unmountOnExit?: boolean }) => (open ? <div className="collapse-in">{children}</div> : null);

// ---------------------------------------------------------------- tables

const InHead = createContext(false);
export const TableContainer = ({ sx, className, ...rest }: Common) => <div className={cls(sx, "table-wrap", className)} {...rest} />;
export const Table = ({ size, sx, className, ...rest }: Common) => <table className={cls(sx, "table", size === "small" && "table-dense", className)} {...rest} />;
export const TableHead = ({ children, ...rest }: Common) => <thead {...rest}><InHead.Provider value>{children}</InHead.Provider></thead>;
export const TableBody = ({ children, ...rest }: Common) => <tbody {...rest}>{children}</tbody>;
export const TableRow = ({ sx, className, selected, hover: _h, ...rest }: Common) => <tr className={cls(sx, selected && "is-selected", className)} aria-selected={selected || undefined} {...rest} />;
export function TableCell({ align, padding, sx, className, component, ...rest }: Common) {
  const As = component ?? (useContext(InHead) ? "th" : "td");
  return <As className={cls(sx, align === "right" && "right num", align === "center" && "tc", padding === "checkbox" && "cell-check", padding === "none" && "cell-bare", className)} {...rest} />;
}
export function TablePagination({ count, page, rowsPerPage, rowsPerPageOptions, onPageChange, onRowsPerPageChange }: {
  component?: string; count: number; page: number; rowsPerPage: number; rowsPerPageOptions: number[];
  onPageChange: (e: unknown, page: number) => void; onRowsPerPageChange: (e: ChangeEvent<HTMLSelectElement>) => void;
}) {
  const from = count ? page * rowsPerPage + 1 : 0, to = Math.min(count, (page + 1) * rowsPerPage);
  return (
    <div className="pager">
      <label className="text-sm muted">Rows per page{" "}
        <select className="pager-select" value={rowsPerPage} onChange={onRowsPerPageChange}>{rowsPerPageOptions.map((n) => <option key={n} value={n}>{n}</option>)}</select></label>
      <span className="text-sm num">{from}–{to} of {count.toLocaleString("en-US")}</span>
      <button type="button" className="icon-btn icon-btn-sm" aria-label="Previous page" disabled={page === 0} onClick={() => onPageChange(null, page - 1)}><ChevronLeftIcon size={18} /></button>
      <button type="button" className="icon-btn icon-btn-sm" aria-label="Next page" disabled={to >= count} onClick={() => onPageChange(null, page + 1)}><ChevronRightIcon size={18} /></button>
    </div>
  );
}

// ---------------------------------------------------------------- form fields

const words = (n: ReactNode): string => Children.toArray(n).map((c) => (isValidElement<{ children?: ReactNode }>(c) ? words(c.props.children) : String(c))).join("");
export const InputAdornment = ({ children }: Common) => <span className="input-unit">{children}</span>;

export function TextField({ label, value, onChange, helperText, error, select, multiline, minRows, maxRows: _m, size, fullWidth = true, InputProps = {}, inputProps = {},
  InputLabelProps: _l, SelectProps: _s, sx, className, children, disabled, required, id, ...rest }: Common) {
  const auto = useId();
  const fid = id ?? auto;
  const box = cls(InputProps.sx, "input", size === "small" && "input-sm", (InputProps.startAdornment || InputProps.endAdornment) && "has-unit");
  const own = { id: fid, value, onChange, disabled, required, "aria-invalid": error || undefined, ...inputProps, ...rest };
  return (
    <div className={cls(sx, "field", fullWidth && "field-block", error && "has-error", className)}>
      {label && <label className="field-label" htmlFor={fid}>{label}</label>}
      {select ? (
        <div className="select-wrap"><select className={cx(box, "select")} {...own}>
          {Children.toArray(children).filter(isValidElement).map((c) => { const p = (c as Any).props; return <option key={String(p.value)} value={p.value} disabled={p.disabled}>{words(p.children)}</option>; })}
        </select></div>
      ) : multiline ? <textarea className={cx(box, "textarea")} rows={minRows ?? 3} {...own} />
        : <div className="input-box">{InputProps.startAdornment}<input className={box} {...own} />{InputProps.endAdornment}</div>}
      {helperText && helperText !== " " && <div className="field-help">{helperText}</div>}
    </div>
  );
}

export function Checkbox({ inputProps, size: _s, sx, ...rest }: Common) { return <KitCheckbox className={sxClass(sx)} {...inputProps} {...rest} />; }
export const Switch = ({ size: _s, ...rest }: Common) => <KitSwitch {...(rest as Any)} />;
/** A checkbox or switch with its text beside it. */
export function FormControlLabel({ control, label, sx, disabled }: Common) {
  const C = control.type;
  return <span className={cls(sx, "fcl")}><C {...control.props} label={label} disabled={disabled ?? control.props.disabled} /></span>;
}

const Pick = createContext<{ value: unknown; pick: (e: unknown, v: Any) => void; disabled?: boolean }>({ value: null, pick: () => {} });
export function ToggleButtonGroup({ value, onChange, size, exclusive: _e, disabled, sx, className, ...rest }: Common & { onChange?: (e: Any, v: Any) => void }) {
  return <Pick.Provider value={{ value, pick: onChange ?? (() => {}), disabled }}>
    <div role="radiogroup" className={cls(sx, "segmented", size === "small" && "segmented-sm", className)} {...rest} /></Pick.Provider>;
}
export function ToggleButton({ value, disabled, sx: _s, children, ...rest }: Common) {
  const g = useContext(Pick), on = g.value === value;
  return <button type="button" role="radio" aria-checked={on} disabled={disabled || g.disabled} className={cx("seg", on && "is-active")} onClick={(e) => g.pick(e, on ? null : value)} {...rest}>{children}</button>;
}

/** Type to narrow a list, click or press Enter to pick one. */
export function Autocomplete<T>({ options, getOptionLabel, onChange, renderOption, renderInput, disabled, sx }: {
  options: T[]; getOptionLabel: (o: T) => string; onChange: (e: unknown, o: T | null) => void;
  renderOption: (props: Any, o: T) => ReactNode; renderInput: (props: Any) => ReactNode; disabled?: boolean; sx?: Sx;
  isOptionEqualToValue?: (a: T, b: T) => boolean; value?: T | null; blurOnSelect?: boolean; clearOnBlur?: boolean;
}) {
  const [q, setQ] = useState(""), [open, setOpen] = useState(false), [at, setAt] = useState(0);
  const list = useMemo(() => options.filter((o) => getOptionLabel(o).toLowerCase().includes(q.trim().toLowerCase())).slice(0, 60), [options, q, getOptionLabel]);
  const pick = (o: T) => { onChange(null, o); setQ(""); setOpen(false); };
  return (
    <div className={cls(sx, "combo")} onBlur={(e) => { if (!e.currentTarget.contains(e.relatedTarget as Node)) { setOpen(false); setQ(""); } }}>
      {renderInput({
        value: q, disabled, role: "combobox", "aria-expanded": open, autoComplete: "off", placeholder: "Type a name or number",
        onFocus: () => setOpen(true), onClick: () => setOpen(true), onChange: (e: ChangeEvent<HTMLInputElement>) => { setQ(e.target.value); setAt(0); setOpen(true); },
        onKeyDown: (e: KeyboardEvent) => {
          if (e.key === "Escape") setOpen(false);
          else if (e.key === "ArrowDown" || e.key === "ArrowUp") { e.preventDefault(); setOpen(true); setAt((i) => Math.max(0, Math.min(list.length - 1, i + (e.key === "ArrowDown" ? 1 : -1)))); }
          else if (e.key === "Enter" && open && list[at]) { e.preventDefault(); pick(list[at]); }
        },
      })}
      {open && !disabled && (
        <ul className="combo-list" role="listbox">
          {list.map((o, i) => renderOption({ role: "option", "aria-selected": i === at, className: cx("combo-item", i === at && "is-at"),
            onMouseDown: (e: ReactMouseEvent) => { e.preventDefault(); pick(o); }, onMouseEnter: () => setAt(i) }, o))}
          {!list.length && <li className="combo-none">Nothing found</li>}
        </ul>)}
    </div>
  );
}

// ---------------------------------------------------------------- tabs

const TabPick = createContext<{ value: unknown; pick: (e: unknown, v: Any) => void }>({ value: null, pick: () => {} });
export const Tabs = ({ value, onChange, children, className }: Common) => (
  <TabPick.Provider value={{ value, pick: onChange ?? (() => {}) }}><div role="tablist" className={cx("tabs", className)}>{children}</div></TabPick.Provider>);
export function Tab({ value, label, icon }: Common) {
  const t = useContext(TabPick), on = t.value === value;
  return <button type="button" role="tab" aria-selected={on} className={cx("tab", on && "is-active")} onClick={(e) => t.pick(e, value)}>{label}{icon}</button>;
}

// ---------------------------------------------------------------- windows

/** Escape closes the top-most window only. */
const stack: symbol[] = [];
function useWindow(open: boolean, onClose?: () => void) {
  const ref = useRef<HTMLDivElement>(null);
  const close = useRef(onClose);
  close.current = onClose;
  useEffect(() => {
    if (!open) return;
    const me = Symbol(), before = document.activeElement as HTMLElement | null;
    stack.push(me);
    const box = ref.current;
    if (box && !box.contains(document.activeElement)) box.focus();
    const k = (e: KeyboardEvent) => {
      if (stack[stack.length - 1] !== me) return;
      if (e.key === "Escape") close.current?.();
      if (e.key === "Tab" && box) {                    // keep the keyboard inside the window
        const f = [...box.querySelectorAll<HTMLElement>("a[href], button:not(:disabled), input:not(:disabled), select:not(:disabled), textarea:not(:disabled)")];
        if (!f.length) return;
        const end = e.shiftKey ? f[0] : f[f.length - 1];
        if (document.activeElement === end || document.activeElement === box && e.shiftKey) { e.preventDefault(); (e.shiftKey ? f[f.length - 1] : f[0]).focus(); }
      }
    };
    window.addEventListener("keydown", k);
    return () => { stack.splice(stack.indexOf(me), 1); window.removeEventListener("keydown", k); before?.focus?.(); };
  }, [open]);
  return ref;
}

const WIDTH: Record<string, number> = { xs: 444, sm: 600, md: 860, lg: 1100 };
export function Dialog({ open, onClose, maxWidth = "sm", children }: Common & { open: boolean; onClose?: () => void }) {
  const ref = useWindow(open, onClose);
  if (!open) return null;
  return createPortal(
    <div className="dialog-wrap" onClick={(e) => e.stopPropagation()}>
      <div className="dialog-backdrop" onClick={() => onClose?.()} />
      <div ref={ref} tabIndex={-1} className="dialog dialog-parts" role="dialog" aria-modal="true" style={{ maxWidth: WIDTH[maxWidth] ?? 600 }}>{children}</div>
    </div>, portalRoot());
}
export const DialogTitle = ({ sx, ...rest }: Common) => <div className={cls(sx, "dialog-title")} {...rest} />;
export const DialogContent = ({ sx, ...rest }: Common) => <div className={cls(sx, "dialog-body")} {...rest} />;
export const DialogActions = ({ sx, ...rest }: Common) => <div className={cls(sx, "dialog-actions")} {...rest} />;

/** A panel that slides in from the right. */
export function Drawer({ open, onClose, PaperProps, children }: Common & { open: boolean; onClose?: () => void }) {
  const ref = useWindow(open, onClose);
  if (!open) return null;
  return createPortal(
    <div className="sheet"><div className="sheet-backdrop" onClick={() => onClose?.()} />
      <div ref={ref} tabIndex={-1} role="dialog" aria-modal="true" className={cls(PaperProps?.sx, "sheet-panel")}>{children}</div></div>, portalRoot());
}

/** A small panel under the button that opened it, right edges in line and always inside the window. */
export function Popover({ open, anchorEl, onClose, slotProps, className, children }: Common & { open: boolean; anchorEl?: Element | null; onClose?: () => void }) {
  const ref = useWindow(open, onClose);
  const [pos, setPos] = useState<CSSProperties>({ visibility: "hidden" });
  useLayoutEffect(() => {
    if (!open || !anchorEl || !ref.current) return;
    const place = () => {
      const z = pageZoom(), a = anchorEl.getBoundingClientRect(), b = ref.current!.getBoundingClientRect();
      const W = document.documentElement.clientWidth / z, H = window.innerHeight / z, w = b.width / z, h = b.height / z;
      const below = a.bottom / z + 6, top = below + h > H - 8 ? Math.max(8, a.top / z - h - 6) : below;
      setPos({ left: Math.max(8, Math.min(W - w - 8, a.right / z - w)), top });
    };
    place();
    window.addEventListener("resize", place);
    return () => window.removeEventListener("resize", place);
  }, [open, anchorEl, children, ref]);
  if (!open) return null;
  return createPortal(
    <div className="pop-wrap" onClick={(e) => e.stopPropagation()}><div className="pop-backdrop" onClick={() => onClose?.()} />
      <div ref={ref} tabIndex={-1} className={cls(slotProps?.paper?.sx, "pop", className)} style={pos}>{children}</div></div>, portalRoot());
}
export const Menu = (p: Common & { open: boolean; anchorEl?: Element | null; onClose?: () => void }) => <Popover {...p} className="menu"><div role="menu">{p.children}</div></Popover>;
/** One line of a Menu; inside a select TextField it is only read for its value and words. */
export function MenuItem({ component: As = "button", dense: _d, disabled, sx, ...rest }: Common) {
  return <As role="menuitem" {...(As === "button" ? { type: "button", disabled } : {})} className={cls(sx, "menu-item")} {...rest} />;
}

export const List = ({ sx, dense: _d, disablePadding: _p, ...rest }: Common) => <div className={cls(sx, "plain-list")} {...rest} />;
export const ListItemButton = ({ sx, selected, ...rest }: Common) => <button type="button" aria-pressed={selected} className={cls(sx, "list-btn", selected && "is-on")} {...rest} />;
export const ListItemText = ({ primary, secondary, primaryTypographyProps, sx }: Common) => (
  <div className={cls(sx, "list-text")}><div className={sxClass(primaryTypographyProps?.sx)}>{primary}</div>{secondary && <div className="text-xs muted">{secondary}</div>}</div>);

// ---------------------------------------------------------------- theme values

/** The few theme values charts and rulers read directly. */
export const useTheme = () => ({ palette: { text: { primary: colorOf("text.primary"), secondary: colorOf("text.secondary") }, divider: colorOf("divider") } });

===== FILE: src/ModelEval/ui/icons.tsx =====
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
export const RefreshIcon = make(<><path d="M19.5 12a7.5 7.5 0 1 1-2.2-5.3" /><path d="M19.5 4.5v4h-4" /></>);
export const CloudOffIcon = make(<><path d="M7 18.5h10a4 4 0 0 0 1.3-7.8A6 6 0 0 0 9 7.6" /><path d="M6.2 9.5A4.5 4.5 0 0 0 7 18.5" /><path d="M3.5 3.5l17 17" /></>);
export const GlobeIcon = make(<><circle cx="12" cy="12" r="8.5" /><path d="M3.5 12h17" /><path d="M12 3.5c2.4 2.4 3.5 5.3 3.5 8.5s-1.1 6.1-3.5 8.5c-2.4-2.4-3.5-5.3-3.5-8.5s1.1-6.1 3.5-8.5z" /></>);
export const BugIcon = make(<><rect x="7.5" y="8" width="9" height="12" rx="4.5" /><path d="M9.5 8V6.5a2.5 2.5 0 0 1 5 0V8" /><path d="M3.5 13h4M16.5 13h4M4.5 8.5l3 1.5M19.5 8.5l-3 1.5M4.5 18.5l3-1.5M19.5 18.5l-3-1.5M12 11v9" /></>);
export const TargetIcon = make(<><circle cx="12" cy="12" r="8.5" /><circle cx="12" cy="12" r="4.5" /><circle cx="12" cy="12" r="1" fill="currentColor" /></>);
export const CircleIcon = make(<circle cx="12" cy="12" r="8" />);
export const TrashIcon = make(<><path d="M4.5 7h15" /><path d="M9.5 7V5a1.5 1.5 0 0 1 1.5-1.5h2A1.5 1.5 0 0 1 14.5 5v2" /><path d="M6.5 7l.8 12a1.5 1.5 0 0 0 1.5 1.4h6.4a1.5 1.5 0 0 0 1.5-1.4l.8-12" /></>);
export const MoreIcon = make(<><circle cx="12" cy="5.5" r="1.4" fill="currentColor" stroke="none" /><circle cx="12" cy="12" r="1.4" fill="currentColor" stroke="none" /><circle cx="12" cy="18.5" r="1.4" fill="currentColor" stroke="none" /></>);
export const BellIcon = make(<><path d="M6.5 16.5V11a5.5 5.5 0 0 1 11 0v5.5l1.5 1.5H5z" /><path d="M10 20.5a2.2 2.2 0 0 0 4 0" /></>);
export const CompareIcon = make(<><path d="M12 3.5v17" /><rect x="3.5" y="7" width="5.5" height="10" rx="1.2" /><rect x="15" y="7" width="5.5" height="10" rx="1.2" /></>);
export const CloudDownloadIcon = make(<><path d="M7 17.5a4 4 0 0 1-.6-7.95A5.5 5.5 0 0 1 17 8.6a4.2 4.2 0 0 1 .8 8.3" /><path d="M12 11.5v8" /><path d="M9.2 17l2.8 2.8 2.8-2.8" /></>);

===== FILE: src/ModelEval/ui/index.tsx =====
// The app's own UI kit: small components over hand-written CSS (src/styles). It replaces @mui/material.
// Every component takes className and style, so a page can add a one-off touch without new CSS.
import {
  forwardRef, useEffect, useId, useLayoutEffect, useRef, useState, useSyncExternalStore,
  type AnchorHTMLAttributes, type ButtonHTMLAttributes, type ChangeEvent, type CSSProperties, type HTMLAttributes,
  type InputHTMLAttributes, type ReactNode, type SelectHTMLAttributes, type TextareaHTMLAttributes,
} from "react";
import { createPortal } from "react-dom";
import { portalRoot } from "../portal";
import { Link as RouterLink } from "../router";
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

/** An outside web address shown in full (never shortened to a label), opening in a new tab. Long addresses
 *  wrap at any character so they never push a table or card wider, in light and dark mode alike. */
export function UrlLink({ href, className, ...rest }: Omit<AnchorHTMLAttributes<HTMLAnchorElement>, "children" | "href"> & { href: string }) {
  return <a href={href} className={cx("link url-full", className)} target="_blank" rel="noopener noreferrer" {...rest}>{href}</a>;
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

/** The CSS zoom of the Model Eval area (1.12 on screens wider than 1800px, see styles/_root.scss; otherwise 1). */
export function pageZoom(): number {
  const z = parseFloat(getComputedStyle(portalRoot()).zoom);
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
    // on wide screens the page is drawn with CSS zoom (_rich.scss); measured boxes are in screen pixels,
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
        portalRoot())}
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
    portalRoot(),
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


/** A centred modal with a title, body and action buttons; Escape or a click outside closes it. */
export function Dialog({ open, onClose, title, children, actions, width = 560 }: {
  open: boolean; onClose: () => void; title?: ReactNode; children: ReactNode; actions?: ReactNode; width?: number;
}) {
  useEffect(() => {
    if (!open) return;
    const k = (e: KeyboardEvent) => e.key === "Escape" && onClose();
    window.addEventListener("keydown", k);
    return () => window.removeEventListener("keydown", k);
  }, [open, onClose]);
  if (!open) return null;
  return createPortal(
    <div className="dialog-wrap">
      <div className="dialog-backdrop" onClick={onClose} />
      <div className="dialog" role="dialog" aria-modal="true" style={{ maxWidth: width }}>
        {title && <div className="dialog-title">{title}</div>}
        <div className="dialog-body">{children}</div>
        {actions && <div className="dialog-actions">{actions}</div>}
      </div>
    </div>,
    portalRoot(),
  );
}

===== FILE: src/ModelEval/ui/sx.ts =====
// The `sx` prop for the building blocks in compat.tsx: a style object with theme shortcuts ("text.secondary", mt: 2,
// { xs: …, md: … }, "&:hover") turned into one CSS class. Every colour is one of our own CSS variables, so a page
// written this way follows the light / dark switch like the rest of the app.
import { PALETTE } from "../theme/theme";

export type Sx = Record<string, unknown>;

const BREAK: Record<string, number> = { xs: 0, sm: 600, md: 900, lg: 1200, xl: 1536 };

const COLORS: Record<string, string> = {
  "text.primary": "var(--ink-1)", "text.secondary": "var(--ink-2)", "text.disabled": "var(--ink-3)",
  "background.paper": "var(--card)", "background.default": "var(--paper)", divider: "var(--line)",
  "action.hover": "var(--paper)", "action.selected": "var(--signal-wash)", "action.disabled": "var(--ink-3)",
  "grey.50": "var(--paper)", "secondary.main": "var(--sky-text)", "common.white": "#fff", inherit: "inherit",
};
const TONES = { primary: PALETTE.signalActive, success: PALETTE.ok, warning: PALETTE.amber, error: "var(--danger-text)", info: "var(--sky-text)" };
for (const [t, c] of Object.entries(TONES)) {
  COLORS[t] = COLORS[`${t}.main`] = COLORS[`${t}.dark`] = c;
  COLORS[`${t}.light`] = `color-mix(in srgb, ${c} 32%, transparent)`;
}
/** "text.secondary" → var(--ink-2); anything else (a hex, a CSS variable) as it is. */
export const colorOf = (v: unknown): string => COLORS[String(v)] ?? String(v);

const SPACE: Record<string, string[]> = {
  m: ["margin"], mt: ["marginTop"], mb: ["marginBottom"], ml: ["marginLeft"], mr: ["marginRight"],
  mx: ["marginLeft", "marginRight"], my: ["marginTop", "marginBottom"],
  p: ["padding"], pt: ["paddingTop"], pb: ["paddingBottom"], pl: ["paddingLeft"], pr: ["paddingRight"],
  px: ["paddingLeft", "paddingRight"], py: ["paddingTop", "paddingBottom"],
  gap: ["gap"], rowGap: ["rowGap"], columnGap: ["columnGap"],
};
const COLOR_KEYS = new Set(["color", "borderColor", "borderTopColor", "borderLeftColor", "borderRightColor", "borderBottomColor", "backgroundColor"]);
const UNITLESS = new Set(["flex", "flexGrow", "flexShrink", "fontWeight", "lineHeight", "opacity", "order", "zIndex", "WebkitLineClamp", "columnCount", "zoom"]);
const EDGE = new Set(["border", "borderTop", "borderBottom", "borderLeft", "borderRight"]);
const SIZE = new Set(["width", "height", "minWidth", "maxWidth", "minHeight", "maxHeight"]);

const kebab = (k: string) => (k.startsWith("Webkit") ? "-" : "") + k.replace(/[A-Z]/g, (c, i) => `${i ? "-" : ""}${c.toLowerCase()}`);

function declare(key: string, v: unknown): [string, string][] {
  if (v === undefined || v === null || v === false) return [];
  const space = SPACE[key];
  if (space) return space.map((k) => [k, typeof v === "number" ? `${v * 8}px` : String(v)]);
  if (key === "bgcolor") return [["backgroundColor", colorOf(v)]];
  if (COLOR_KEYS.has(key)) return [[key, colorOf(v)]];
  if (EDGE.has(key) && typeof v === "number") return [[key, v ? `${v}px solid var(--line)` : "0"]];
  if (key === "borderRadius" && typeof v === "number") return [[key, v ? `${v * 8 + 1}px` : "0"]];
  if (SIZE.has(key) && typeof v === "number" && v > 0 && v <= 1) return [[key, `${v * 100}%`]];
  if (typeof v === "number" && v !== 0 && !UNITLESS.has(key)) return [[key, `${v}px`]];
  return [[key, String(v)]];
}

const isBreaks = (v: object) => { const k = Object.keys(v); return k.length > 0 && k.every((x) => x in BREAK); };

/** CSS text for one rule and everything nested in it. */
function rules(sel: string, sx: Sx, media = ""): string {
  const at: Record<string, [string, string][]> = { xs: [] };
  let nested = "";
  for (const [k, v] of Object.entries(sx)) {
    if (v && typeof v === "object") {
      if (isBreaks(v)) for (const [bp, x] of Object.entries(v)) (at[bp] ??= []).push(...declare(k, x));
      else if (k.startsWith("@")) nested += rules(sel, v as Sx, k);
      else nested += rules(k.split(",").map((s) => (s.includes("&") ? s.trim().split("&").join(sel) : `${sel} ${s.trim()}`)).join(", "), v as Sx, media);
    } else at.xs.push(...declare(k, v));
  }
  let out = "";
  for (const bp of Object.keys(BREAK)) {
    if (!at[bp]?.length) continue;
    const css = `${sel} { ${at[bp].map(([k, v]) => `${kebab(k)}: ${v};`).join(" ")} }`;
    const cond = BREAK[bp] ? `@media (min-width: ${BREAK[bp]}px)` : "";
    out += (cond ? `${cond} { ${css} }` : css) + "\n";
  }
  return (media && out ? `${media} { ${out} }\n` : out) + nested;
}

const made = new Map<string, string>();
let sheet: HTMLStyleElement | null = null;

/** The class for a style object (made once, then reused). */
export function sxClass(sx?: Sx): string | undefined {
  if (!sx) return undefined;
  const key = JSON.stringify(sx);
  if (key === "{}") return undefined;
  let cls = made.get(key);
  if (!cls) {
    cls = `sx-${made.size.toString(36)}`;
    made.set(key, cls);
    if (!sheet) { sheet = document.createElement("style"); sheet.dataset.sx = ""; document.head.appendChild(sheet); }
    sheet.appendChild(document.createTextNode(rules(`:is(#model-eval, #model-eval-portal) .${cls}.${cls}`, sx)));   // twice: wins over a table's or card's own rule
  }
  return cls;
}

===== FILE: src/ModelEval/utils/format.ts =====
// Shared display helpers.

export const serverLabel = (s: { name: string; host: string } | null | undefined) =>
  s ? `${s.name} (IP ${s.host})` : "—";

export const num = (v: number | null | undefined, digits = 0) =>
  v === null || v === undefined ? "—" : v.toLocaleString("en-US", { maximumFractionDigits: digits, minimumFractionDigits: digits });

/** One decimal unless that would hide a difference (-1.04 is not "-1.0" next to a 1%p tolerance); never "-0.0". */
const accNum = (v: number) => {
  const r2 = Math.round(v * 100) / 100;
  if (r2 === 0) return "0.0";
  return Math.round(r2 * 10) / 10 === r2 ? r2.toFixed(1) : r2.toFixed(2);
};

export const pp = (v: number | null | undefined) => {
  if (v === null || v === undefined || Number.isNaN(v)) return "—";
  const s = accNum(v);
  return `${s !== "0.0" && !s.startsWith("-") ? "+" : ""}${s.replace("-", "−")}%p`;
};

/** A GSM8K difference that says which check it came from: a 200-question quick screen swings a few %p,
 *  the full test set does not, so both are named. */
export const ppCheck = (v: number | null | undefined, mode: string | null | undefined) =>
  v === null || v === undefined ? "—" : mode === "quick" || mode === "full" ? `${pp(v)} (${mode})` : pp(v);

/** An accuracy with the same rule: 91.5%, 87.46%. */
export const accPct = (v: number | null | undefined) =>
  v === null || v === undefined || Number.isNaN(v) ? "—" : `${accNum(v)}%`;

/** A measured value with at most two decimals (1.23456789 → "1.23", 0.5 → "0.5", 12 → "12"). */
export const dec = (v: number | null | undefined, digits = 2) =>
  v === null || v === undefined || Number.isNaN(v) ? "—" : String(Math.round(v * 10 ** digits) / 10 ** digits);

/** The same rule inside text the backend already formatted ("-1.23456789%" → "-1.23%"); version numbers like 0.4.6 are left alone. */
export const decText = (s: string, digits = 2) =>
  s.replace(/(?<![\d.])-?\d+\.\d{3,}(?![\d.])/g, (m) => dec(Number(m), digits));

export const pct = (v: number | null | undefined, digits = 0) => (v === null || v === undefined ? "—" : `${v.toFixed(digits)}%`);

/** A latency without its unit, with the same precision everywhere: 5.54 · 10.1 · 673 · 2,087. Sub-10 ms values
 *  (TPOT, ITL) keep two decimals, so small differences between configs stay visible. */
export const msNum = (v: number | null | undefined) => {
  if (v === null || v === undefined || Number.isNaN(v)) return "—";
  const a = Math.abs(v);
  return a < 10 ? v.toFixed(2) : a < 100 ? v.toFixed(1) : Math.round(v).toLocaleString("en-US");
};
export const ms = (v: number | null | undefined) => (v === null || v === undefined || Number.isNaN(v) ? "—" : `${msNum(v)} ms`);

/** A long latency (a whole request) in the unit that reads best: 850 ms · 12.4 s · 9.3 min. */
export const dur = (v: number | null | undefined) => {
  if (v === null || v === undefined || Number.isNaN(v)) return "—";
  const a = Math.abs(v);
  return a < 10_000 ? ms(v) : a < 600_000 ? `${(v / 1000).toFixed(1)} s` : `${(v / 60_000).toFixed(1)} min`;
};

/** Every time on screen is shown in the servers' zone (REPORT_TIMEZONE, Asia/Seoul), not the viewer's own zone,
 * so a time reads the same in every office and matches the daily reports and server logs. main.tsx sets it from
 * /api/health before the first render. */
let timeZone = "Asia/Seoul";
export function setTimeZone(zone: string | null | undefined) {
  if (!zone) return;
  try {
    new Intl.DateTimeFormat("en-GB", { timeZone: zone });   // throws on an unknown zone: keep the old one
    timeZone = zone;
  } catch { /* keep the default */ }
}
/** "Asia/Seoul (GMT+9)" for the top bar. */
export function timeZoneLabel(): string {
  const off = new Intl.DateTimeFormat("en-GB", { timeZone, timeZoneName: "short" }).formatToParts(new Date())
    .find((p) => p.type === "timeZoneName")?.value;
  return off && off !== timeZone ? `${timeZone} (${off})` : timeZone;
}

export const dateTime = (v: string | null | undefined) =>
  v ? new Date(v).toLocaleString("en-GB", { timeZone, year: "numeric", month: "2-digit", day: "2-digit", hour: "2-digit", minute: "2-digit" }) : "—";

/** dd/mm/yyyy, like dateTime. A plain "2026-11-30" is a calendar day: shown as is, never shifted by time zone. */
export const dateOnly = (v: string | null | undefined) => {
  if (!v) return "—";
  const d = /^(\d{4})-(\d{2})-(\d{2})$/.exec(v);
  return d ? `${d[3]}/${d[2]}/${d[1]}`
    : new Date(v).toLocaleDateString("en-GB", { timeZone, year: "numeric", month: "2-digit", day: "2-digit" });
};

/** A length in seconds, rounded for reading: "8 min", "2 h 40 min", "1 day 3 h". */
export function secs(s: number): string {
  const mins = Math.max(1, Math.round(s / 60));
  if (mins < 60) return `${mins} min`;
  const h = Math.floor(mins / 60);
  if (h < 24) return `${h} h${mins % 60 ? ` ${mins % 60} min` : ""}`;
  return `${Math.floor(h / 24)} day${h >= 48 ? "s" : ""}${h % 24 ? ` ${h % 24} h` : ""}`;
}

/** From start to end (default now), written like secs(): "under 1 min", "7 h 5 min", "3 days 16 h", so the same
 *  length reads the same on every page. */
export function duration(start: string | null | undefined, end?: string | null) {
  if (!start) return "—";
  const s = new Date(start).getTime();
  const e = end ? new Date(end).getTime() : Date.now();
  if (Number.isNaN(s) || Number.isNaN(e)) return "—";
  const sec = Math.max(0, (e - s) / 1000);
  return sec < 30 ? "under 1 min" : secs(sec);
}

/** Trial phases in words (the database keeps short codes). */
export const PHASE_LABEL: Record<string, string> = {
  baseline: "Baseline", A: "Phase A", B: "Phase B", retest: "Re-test", stability: "Stability", fallback: "Fallback",
  verify: "Verify", perf: "AI Perf",
};
export const phaseLabel = (p: string | null | undefined) => (p ? PHASE_LABEL[p] ?? p : "—");

/** Phase B search groups in words. */
export const GROUP_LABEL: Record<string, string> = {
  start: "Starting point", candidates: "Ready-made configs", parallelism: "Parallelism", speculative: "Speculative",
  speculative_settings: "Speculative", memory: "Memory", kernels: "Kernels", small_flags: "Small flags",
  guided: "Guided search",
};

/** One name per metric everywhere (tables, tiles, charts, menus, reports):
 *  throughput "tok/s per GPU" · "TTFT p95" (time to first token) · "TPOT p95" (time per output token) ·
 *  load "64 users" (requests at the same time) · "Cut-off answers". */
export const GOAL_LABEL: Record<string, string> = { tps_per_gpu: "highest tok/s per GPU", ttft: "lowest TTFT p95", tpot: "lowest TPOT p95" };
export const goalText = (g: { metric?: string; concurrency?: number; ttft_p95_ms?: number | null; tpot_p95_ms?: number | null } | null | undefined) => {
  if (!g) return "—";
  // a limit never splits across lines between "≤", its number and "ms" (non-breaking spaces)
  const limit = (name: string, ms?: number | null) => (ms ? `${name} ≤\u00a0${ms.toLocaleString()}\u00a0ms` : "");
  const limits = [limit("TTFT p95", g.ttft_p95_ms), limit("TPOT p95", g.tpot_p95_ms)].filter(Boolean);
  return `${GOAL_LABEL[g.metric ?? "tps_per_gpu"] ?? g.metric} at ${usersText(g.concurrency ?? 64)}${limits.length ? `, limits ${limits.join(" and ")}` : ""}`;
};

/** 1 → "1 user", 64 → "64 users": a user count as the pages and reports write it (never split across lines). */
export const usersText = (n: number | string | null | undefined) => `${n}\u00a0user${Number(n) === 1 ? "" : "s"}`;

const WORKLOADS: Record<string, [number, number]> = { "random-8k-1k": [8192, 1024], "chat-1k-1k": [1024, 1024], "reasoning-1k-8k": [1024, 8192] };

/** "random-8k-1k" / "custom-2000-300" → "8,192 in / 1,024 out tokens" */
export const workloadText = (w: string | null | undefined) => {
  const m = /^custom-(\d+)-(\d+)$/.exec(w ?? "");
  const io = m ? [Number(m[1]), Number(m[2])] : WORKLOADS[w ?? "random-8k-1k"];
  return io ? `${io[0].toLocaleString()} in / ${io[1].toLocaleString()} out tokens${m ? " (custom)" : ""}` : (w ?? "");
};

/** "14:05:09" in the app's time zone, for "Updated at …". */
export const clockTime = (ms: number) =>
  new Date(ms).toLocaleTimeString("en-GB", { timeZone, hour: "2-digit", minute: "2-digit", second: "2-digit" });

/** "8 Dec 09:00": short date and time for check results. */
export const shortDateTime = (v: string | null | undefined) =>
  v ? new Date(v).toLocaleString("en-GB", { timeZone, day: "numeric", month: "short", hour: "2-digit", minute: "2-digit" }) : "—";

/** Copy text; also works on a plain-http page, where navigator.clipboard is not available. */
export async function copyText(text: string): Promise<boolean> {
  try {
    if (navigator.clipboard && window.isSecureContext) {
      await navigator.clipboard.writeText(text);
      return true;
    }
  } catch { /* fall through to the old way */ }
  // inside a dialog the textarea must sit in the dialog, or its focus trap takes the focus back and nothing is copied
  const host = (document.activeElement?.closest('[role="dialog"]') as HTMLElement | null) ?? document.body;
  const ta = document.createElement("textarea");
  ta.value = text;
  ta.setAttribute("readonly", "");
  ta.style.position = "fixed";
  ta.style.top = "0";
  ta.style.left = "0";
  ta.style.opacity = "0";
  host.appendChild(ta);
  ta.focus();
  ta.select();
  let ok = false;
  try {
    ok = document.execCommand("copy");
  } catch {
    ok = false;
  }
  host.removeChild(ta);
  return ok;
}

