/// <reference types="vite/client" />
// App settings you may want to change by hand. Edit the values below and save.
//
// apiServer: the backend (FastAPI) server.
//   In `npm run dev`, every request to /api is forwarded to this server by the Vite dev server, so the browser
//   only ever talks to one address and the login cookie is kept and sent on every call.
//   (API_TARGET in .env.development.local still overrides it, as before.)
//   In the Docker image, nginx forwards /api instead; set API_URL when starting the container.
//
// apiBaseUrl: the path the app calls. Keep "/api" so the login cookie works.
//   You can put a full URL here (e.g. "http://10.0.4.21:8000/api"), but then the browser treats the API as a
//   different site: it will drop the login cookie unless the backend sets it with SameSite=None; Secure over
//   HTTPS and allows this app's address with CORS credentials. Changing apiServer above is the easy way.
//   If VITE_API_BASE_URL is set (for example in .env.local), it wins over the value written here.

const viteEnv = (import.meta as { env?: Record<string, string | undefined> }).env;

export const environment = {
  apiServer: "http://localhost:8000",

  apiBaseUrl: viteEnv?.VITE_API_BASE_URL || "/api",

  // Give up on a request after this many milliseconds. 0 = wait as long as it takes.
  apiTimeoutMs: 0,

  // Send the login cookie with every request. Keep true.
  withCredentials: true,
};

/** Full URL for an API path, for links such as file downloads. apiUrl("/reports/3/download") → "/api/reports/3/download" */
export function apiUrl(path: string): string {
  return `${environment.apiBaseUrl.replace(/\/+$/, "")}${path.startsWith("/") ? path : `/${path}`}`;
}

/** True when apiBaseUrl points at another address than the page itself (the login cookie then needs backend setup). */
export function apiIsCrossOrigin(): boolean {
  if (typeof window === "undefined" || !/^https?:\/\//i.test(environment.apiBaseUrl)) return false;
  return new URL(environment.apiBaseUrl).origin !== window.location.origin;
}




















// One axios instance for every API call: base URL and timeout from src/environment.ts, the session cookie,
// JSON in/out, and errors turned into ApiError with a readable message.
import axios, { AxiosError, type AxiosRequestConfig } from "axios";
import { apiIsCrossOrigin, environment } from "../environment";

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

if (apiIsCrossOrigin()) {
  console.warn(
    `[api] apiBaseUrl (${environment.apiBaseUrl}) is a different address from this page, so the browser may drop the ` +
      "login cookie. Prefer apiBaseUrl \"/api\" with apiServer set in src/environment.ts.",
  );
}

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

















import { defineConfig, loadEnv } from "vite";
import react from "@vitejs/plugin-react";
import { environment } from "./src/environment";

// In development, /api is forwarded to the backend: environment.apiServer in src/environment.ts
// (API_TARGET in .env.development.local still overrides it). In production nginx forwards /api to the api container.
export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, ".", "");
  return {
    plugins: [react()],
    server: {
      port: 5173,
      proxy: {
        "/api": {
          target: env.API_TARGET || environment.apiServer,
          changeOrigin: true,
          secure: false,
          // Keep the login cookie on the dev address: drop the backend's Domain, and drop Secure / SameSite=None,
          // which a plain-http dev page (for example http://10.x.x.x:5173) would otherwise refuse to store.
          cookieDomainRewrite: "",
          configure: (proxy) => {
            proxy.on("proxyRes", (res) => {
              const sc = res.headers["set-cookie"];
              if (sc) res.headers["set-cookie"] = sc.map((c: string) => c.replace(/;\s*Secure/gi, "").replace(/;\s*SameSite=None/gi, "; SameSite=Lax"));
            });
          },
        },
      },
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


