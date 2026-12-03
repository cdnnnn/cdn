//package.json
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
    "@tanstack/react-query": "5.59.0",
    "axios": "^1.22.0",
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






















//vite.config.ts
import { defineConfig, loadEnv } from "vite";
import react from "@vitejs/plugin-react";

// In development the API runs locally (default http://localhost:8000; override with API_TARGET in
// .env.development.local). In production nginx forwards /api to the api container.
export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, ".", "");
  return {
    plugins: [react()],
    server: {
      port: 5173,
      proxy: { "/api": env.API_TARGET || "http://localhost:8000" },
    },
    build: {
      rollupOptions: {
        output: {
          // libraries in their own files: they change rarely, so browsers keep them cached across app updates
          manualChunks: {
            react: ["react", "react-dom", "react-router-dom", "@tanstack/react-query"],
            charts: ["recharts"],
          },
        },
      },
    },
  };
});























//main.tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import App from "./App";
import "./styles/app.css";
import "./styles/theme-teal.css";
import "./styles/theme-aubergine.css";
import "./styles/theme-emerald.css";
import "./theme/theme";   // sets the accent theme (emerald / aubergine / teal / blue) on <html>

const queryClient = new QueryClient({
  defaultOptions: { queries: { retry: 1, refetchOnWindowFocus: false } },
});

// Light and dark follow the system setting through CSS variables (src/styles/app.css), so no theme provider is needed.
createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <QueryClientProvider client={queryClient}>
      <BrowserRouter>
        <App />
      </BrowserRouter>
    </QueryClientProvider>
  </StrictMode>,
);














//App.tsx
import { lazy } from "react";
import { Navigate, Route, Routes } from "react-router-dom";
import { Loading } from "./ui";
import AppShell from "./components/layout/AppShell";
import { useMe } from "./hooks/useAuth";
import DashboardPage from "./pages/Dashboard/DashboardPage";
import LoginPage from "./pages/Login/LoginPage";

// The dashboard and login load with the app; every other page (and its charts) loads on first visit,
// so the first screen appears sooner.
const ExplorerPage = lazy(() => import("./pages/Explorer/ExplorerPage"));
const JobDetailPage = lazy(() => import("./pages/Jobs/JobDetailPage"));
const JobsPage = lazy(() => import("./pages/Jobs/JobsPage"));
const SubmitJobPage = lazy(() => import("./pages/Jobs/SubmitJobPage"));
const MetricsPage = lazy(() => import("./pages/Metrics/MetricsPage"));
const RecipesPage = lazy(() => import("./pages/Recipes/RecipesPage"));
const ReportsPage = lazy(() => import("./pages/Reports/ReportsPage"));
const SettingsPage = lazy(() => import("./pages/Settings/SettingsPage"));
const TrialDetailPage = lazy(() => import("./pages/Trials/TrialDetailPage"));

function Protected() {
  const { data: me, isLoading } = useMe();
  if (isLoading) return <Loading full />;
  if (!me) return <Navigate to="/login" replace />;
  return <AppShell />;
}

export default function App() {
  return (
    <Routes>
      <Route path="/login" element={<LoginPage />} />
      <Route element={<Protected />}>
        <Route path="/" element={<DashboardPage />} />
        <Route path="/submit" element={<SubmitJobPage />} />
        <Route path="/jobs" element={<JobsPage />} />
        <Route path="/jobs/:id" element={<JobDetailPage />} />
        <Route path="/trials/:id" element={<TrialDetailPage />} />
        <Route path="/explorer" element={<ExplorerPage />} />
        <Route path="/metrics" element={<MetricsPage />} />
        <Route path="/reports" element={<ReportsPage />} />
        <Route path="/recipes" element={<RecipesPage />} />
        <Route path="/settings" element={<SettingsPage />} />
        <Route path="*" element={<Navigate to="/" replace />} />
      </Route>
    </Routes>
  );
}












//theme.ts
// The look lives in src/styles (CSS variables, light and dark). This file picks the accent theme and keeps the
// brand colour for code that draws it directly (charts). The logo and favicon follow the theme too.
//   "emerald"   = Emerald & Sand (src/styles/theme-emerald.css)
//   "aubergine" = Aubergine & Gold (src/styles/theme-aubergine.css)
//   "teal"      = Deep Teal (src/styles/theme-teal.css)
//   "blue"      = the original blue accent
export type AccentTheme = "emerald" | "aubergine" | "teal" | "blue";
export const ACCENT_THEME: AccentTheme = "emerald";

const BRAND: Record<AccentTheme, string> = { emerald: "#059669", aubergine: "#7b3f80", teal: "#0f857b", blue: "#2F5BEA" };
export const BRAND_COLOR = BRAND[ACCENT_THEME];
/** @deprecated kept for older imports; same as BRAND_COLOR */
export const BRAND_BLUE = BRAND_COLOR;

// public/favicon.svg is the emerald mark; the other themes have their own copy
const FAVICON: Record<AccentTheme, string> = {
  emerald: "/favicon.svg", aubergine: "/favicon-aubergine.svg", teal: "/favicon-classic.svg", blue: "/favicon-classic.svg",
};

if (typeof document !== "undefined") {
  document.documentElement.dataset.theme = ACCENT_THEME;
  const icon = document.querySelector<HTMLLinkElement>('link[rel="icon"]');
  if (icon) icon.href = FAVICON[ACCENT_THEME];
}















//client.ts
// One axios instance for every API call: same-origin /api, session cookie, JSON in/out, and errors turned into
// ApiError with a readable message.
import axios, { AxiosError, type AxiosRequestConfig } from "axios";

export class ApiError extends Error {
  constructor(public status: number, message: string, public detail?: unknown) {
    super(message);
  }
}

function messageFrom(detail: unknown, fallback: string): string {
  if (typeof detail === "string") return detail;
  if (Array.isArray(detail)) {
    return detail
      .map((d) => (d && typeof d === "object" && "msg" in d ? `${(d as { loc?: unknown[] }).loc?.slice(-1)[0] ?? ""}: ${(d as { msg: string }).msg}` : String(d)))
      .join("; ");
  }
  return fallback;
}

export const http = axios.create({
  baseURL: "/api",
  withCredentials: true,
  headers: { "Content-Type": "application/json" },
});

// Every failure reaches the app as an ApiError: status 0 means the server could not be reached.
http.interceptors.response.use(
  (res) => res,
  (err: AxiosError<{ detail?: unknown }>) => {
    if (err.response) {
      const { status, statusText, data } = err.response;
      const detail = data && typeof data === "object" ? data.detail : undefined;
      return Promise.reject(new ApiError(status, messageFrom(detail, `${status} ${statusText}`.trim()), detail));
    }
    const msg = err.code === "ECONNABORTED" ? "The server took too long to answer" : "Could not reach the server";
    return Promise.reject(new ApiError(0, msg));
  },
);

/** Any request; resolves to the response body (undefined for an empty reply such as 204). */
export async function api<T>(path: string, config: AxiosRequestConfig = {}): Promise<T> {
  const res = await http.request<T>({ url: path, ...config });
  return (res.status === 204 || res.data === "" ? undefined : res.data) as T;
}

export const get = <T,>(path: string, config?: AxiosRequestConfig) => api<T>(path, { ...config, method: "GET" });
export const post = <T,>(path: string, data?: unknown, config?: AxiosRequestConfig) =>
  api<T>(path, { ...config, method: "POST", data });
export const put = <T,>(path: string, data: unknown, config?: AxiosRequestConfig) =>
  api<T>(path, { ...config, method: "PUT", data });
export const del = <T,>(path: string, config?: AxiosRequestConfig) => api<T>(path, { ...config, method: "DELETE" });

















//Logo.tsx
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
