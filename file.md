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















/// <reference types="vite/client" />
// App settings you may want to change by hand. Edit the values below and rebuild (or just save, in `npm run dev`).
//
// apiBaseUrl: where the backend API lives.
//   "/api"                          same server as the app (default; nginx in production, the Vite proxy in dev)
//   "http://10.0.4.21:8000/api"     a backend on another machine (that server must allow this origin with CORS
//                                    and credentials, because login uses a session cookie)
// If VITE_API_BASE_URL is set (for example in .env.local), it wins over the value written here.

export const environment = {
  apiBaseUrl: import.meta.env.VITE_API_BASE_URL || "/api",

  // Give up on a request after this many milliseconds. 0 = wait as long as it takes.
  apiTimeoutMs: 0,

  // Send the login cookie with every request. Keep true.
  withCredentials: true,
};

/** Full URL for an API path, for links such as file downloads. apiUrl("/reports/3/download") → "/api/reports/3/download" */
export function apiUrl(path: string): string {
  return `${environment.apiBaseUrl.replace(/\/+$/, "")}${path.startsWith("/") ? path : `/${path}`}`;
}

















// One axios instance for every API call: base URL and timeout from src/environment.ts, the session cookie,
// JSON in/out, and errors turned into ApiError with a readable message.
import axios, { AxiosError, type AxiosRequestConfig } from "axios";
import { environment } from "../environment";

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
  baseURL: environment.apiBaseUrl,
  timeout: environment.apiTimeoutMs,
  withCredentials: environment.withCredentials,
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
