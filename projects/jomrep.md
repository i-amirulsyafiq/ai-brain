# Project: JomRep

- **Goal:** Local-first bilingual (EN + natural Malaysian BM) PWA for Malaysian gyms — *"Pocket PT & Gym Equipment Map"* ("Waze for Gym Equipment").
- **Status:** Active *(updated 2026-12-24)*
- **Live Home URL:** `https://jomrep.my/` *(updated 2026-12-29; served by Cloudflare Rust Worker `jomrep`; superseded `https://jomrep.pages.dev/` and `https://jomrep.iamirulsyafiq.workers.dev/`)*
- **Key files / links:**
  - Local repo: `/workspace/jomrep`
  - Dedicated private GitHub repo: `https://github.com/i-amirulsyafiq/jomrep.git`
  - Workspace rules: `/workspace/jomrep/AGENTS.md`
  - BoxCompute Vault push secret name: `github_jomrep` *(2026-12-29: PAT scopes `Contents`, `Workflows`, `Actions` read/write; off BoxCompute use standard `gh` / SSH / PAT with the same scopes)*

## Core Product & Architecture
- **2026-12-10:** Core mechanic: scan existing factory OEM QR codes on gym machines (Matrix Fitness, Life Fitness / Hammer Strength, Booty Builder) or snap machine photos (Gemini 2.5 Flash Vision) to build a gym's equipment map, generate a gym-constrained workout program, log sets + rest timer, and swap occupied machines ("Machine Busy? Swap") strictly within that gym.
- **2026-12-10:** Design system: Strava-inspired athletic Light & Dark/Auto theme (`#F7F7FA` / `#121316` canvas, `#FFFFFF` / `#1C1D22` cards, `#FC4C02` Blaze Orange accents), anchored iOS bottom tab bar, live `<meta name="theme-color">` sync.
- **2026-12-10:** ~~Deployment path chosen for personal iPhone testing: GitHub → Cloudflare Pages (RM0 HTTPS PWA via iPhone Safari "Add to Home Screen") + client-side Google AI Studio Gemini key in Settings.~~ *(Superseded 2026-12-24: deployed on Cloudflare Workers + Static Assets at `https://jomrep.iamirulsyafiq.workers.dev/` via `wrangler.jsonc`, with same-origin `/api/*` proxy in `worker/index.ts`.)*
- **2026-12-29:** Rust + WASM engine (`crates/jomrep-core`, `crates/jomrep-wasm` → committed bundle at `src/wasm/jomrep_wasm/`, TS fallback in `src/services/*.ts`) and Rust Cloudflare Workers (`crates/jomrep-worker` for app API + static SPA `../../dist`, `crates/jomrep-push-worker` for Durable Object `RestTimer` Web Push). Both worker configs use `wrangler.jsonc` with `"main": "build/index.js"` (`worker-build` 0.10) and deploy with **Wrangler v4** via `cloudflare/wrangler-action@v4` (do not downgrade to `@v3`, which installs `wrangler@3.90.0` and fails on `wrangler.jsonc`).

## Decisions & Constraints
- **2026-12-24:** **Always commit and push** any changes related to JomRep automatically (standing approval; overrides the default "ask before pushing" guardrail for JomRep work, using Vault secret `github_jomrep` for `/workspace/jomrep` and `github_pat` for `/workspace/brain`).
- **2026-12-29:** Standard update workflow: UI (`src/`, `public/`), Rust/WASM (`crates/jomrep-core/`, `crates/jomrep-wasm/` — run `npm run test:rust` + `npm run build:wasm`, **commit** `src/wasm/jomrep_wasm/`, + `node --test tests/rustWasmEngine.test.mjs` + `npm run build`), and Rust Worker changes (`crates/jomrep-worker/`, `crates/jomrep-push-worker/` — run `npm run test:rust` + `npm run check:workers`) all **auto-deploy production** (`jomrep` & `jomrep-push`) on push to `main` via `.github/workflows/rust-deploy.yml`. Manual `workflow_dispatch` is only needed for `staging` (`jomrep-rs` / `jomrep-push-rs`) or single-worker redeploys.
- **2026-12-29:** Staging (`jomrep-rs` / `jomrep-push-rs`) vs production cutover: root `wrangler.jsonc` still targets `./worker/index.ts`. Disable Cloudflare Workers Git auto-deploy on `jomrep` before cutting `production` over permanently to the Rust worker, or pushes to `main` will overwrite it back to TypeScript.
- **2026-12-29:** Migration-ready (off BoxCompute) prerequisites: Node 22+, Rust `stable` + `wasm32-unknown-unknown`, `wasm-pack`, `worker-build` (`cargo install worker-build --locked`), Wrangler v4 (`npx wrangler@4`). GitHub (`CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`, `VITE_*` vars) and Cloudflare runtime secret names (`SUPABASE_URL`, `SUPABASE_ANON_KEY`, `GOOGLE_MAPS_API_KEY`, `GEMINI_API_KEY`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`) are documented in `jomrep/AGENTS.md`.

## History & Milestones
- **2026-12-10:** Started **JomRep** (`/workspace/jomrep`), initialized private GitHub repo, and configured Vault secret `github_jomrep`.
- **2026-12-10:** Added 34 standardized 2D black-and-white technical SVG equipment illustrations (`public/equipment/*.svg`) *(superseded same day by 3D studio renders below)*.
- **2026-12-10:** Upgraded all 34 equipment visuals to standardized 3D Cycles studio WebP renders (`public/equipment/*.webp`) with dark + silver mix frame palette, rigged CC0 sculpted athletic mannequin, closed-fist grips, flush footplates, and red-orange target muscle highlights across 10 muscle groups.
- **2026-12-10:** Redesigned UI away from dark/neon-lime (avoiding similarity to Repto) to Strava-inspired Light/Dark/Auto mode; verified across views with Playwright (`0` console/page errors) and pushed commit `3f4da3c`.
- **2026-12-24:** Promoted from `proposed/2026-12-10.md` into `projects/jomrep.md` and recorded production Cloudflare Workers home URL (`https://jomrep.iamirulsyafiq.workers.dev/`).
- **2026-12-24:** ~~Migrated live production home URL to **`https://jomrep.pages.dev/`** (Cloudflare Pages + Pages Functions via `functions/api/[[path]].ts`, all API proxies and auth verified working).~~ *(Superseded 2026-12-29: `jomrep.my` is served by Cloudflare Rust Worker `jomrep`, and `jomrep.pages.dev` was retired.)*
- **2026-12-29:** Merged Rust port PR #1 (`fc019e5`) into `main`; upgraded `rust-deploy.yml` to `cloudflare/wrangler-action@v4` and worker entrypoints to `build/index.js` (`d684d9e`); granted `Actions: Read and write` on `github_jomrep`; dispatched and succeeded `Deploy Rust Workers` staging run `#3` (`jomrep-rs` & `jomrep-push-rs`); enabled Rust CI on `main` for Rust/WASM/workflow paths (`e83dc96`); synced `/workspace/jomrep` to `main` and removed the merged `/workspace/jomrep-rust-port` worktree.
