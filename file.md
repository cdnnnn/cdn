import { defineConfig, loadEnv } from "vite";
import react from "@vitejs/plugin-react";
import { environment } from "./src/environment";

function fixCookie(cookie: string): string {
  const parts = cookie.split(";").map((p) => p.trim()).filter(Boolean);
  const kept = parts.filter((p, i) => i === 0 || !/^(domain|path|secure|samesite)(=|$)/i.test(p));
  return [...kept, "Path=/", "SameSite=Lax"].join("; ");
}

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
          // Keep the login cookie on the dev address and valid for every /api call: drop the backend's Domain, set
          // Path=/ (a cookie with Path=/auth or /api/auth, or no Path at all, would only go to the login calls), and
          // drop Secure / SameSite=None, which a plain-http dev page (for example http://10.x.x.x:5173) would refuse.
          configure: (proxy) => {
            proxy.on("proxyRes", (res) => {
              const sc = res.headers["set-cookie"];
              if (sc) res.headers["set-cookie"] = sc.map(fixCookie);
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
