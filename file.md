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

















//nginx.conf
server {
  listen 80;
  server_name _;
  root /usr/share/nginx/html;

  # API: forwarded to API_URL (set when the container starts, see Dockerfile)
  location /api/ {
    proxy_pass ${API_URL};
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    # live job updates (Server-Sent Events) must not be buffered
    proxy_buffering off;
    proxy_read_timeout 1h;
  }

  # React app: every unknown path serves index.html (client-side routes)
  location / {
    try_files $uri /index.html;
  }

  location /assets/ {
    expires 30d;
    add_header Cache-Control "public, immutable";
  }
}













cd C:\Application\B300\frontend
npm install
$env:API_TARGET = "http://x.x.x.x:y"
npm run dev
