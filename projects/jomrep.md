# Project: JomRep

- **Goal:** Local-first bilingual (EN + natural Malaysian BM) PWA for Malaysian gyms — *"Pocket PT & Gym Equipment Map"* ("Waze for Gym Equipment").
- **Status:** Active *(updated 2026-12-24)*
- **Live Home URL:** `https://jomrep.pages.dev/` *(updated 2026-12-24; superseded `https://jomrep.iamirulsyafiq.workers.dev/`)*
- **Key files / links:**
  - Local repo: `/workspace/jomrep`
  - Dedicated private GitHub repo: `https://github.com/i-amirulsyafiq/jomrep.git`
  - Workspace rules: `/workspace/jomrep/AGENTS.md`
  - BoxCompute Vault push secret name: `github_jomrep`

## Core Product & Architecture
- **2026-12-10:** Core mechanic: scan existing factory OEM QR codes on gym machines (Matrix Fitness, Life Fitness / Hammer Strength, Booty Builder) or snap machine photos (Gemini 2.5 Flash Vision) to build a gym's equipment map, generate a gym-constrained workout program, log sets + rest timer, and swap occupied machines ("Machine Busy? Swap") strictly within that gym.
- **2026-12-10:** Design system: Strava-inspired athletic Light & Dark/Auto theme (`#F7F7FA` / `#121316` canvas, `#FFFFFF` / `#1C1D22` cards, `#FC4C02` Blaze Orange accents), anchored iOS bottom tab bar, live `<meta name="theme-color">` sync.
- **2026-12-10:** ~~Deployment path chosen for personal iPhone testing: GitHub → Cloudflare Pages (RM0 HTTPS PWA via iPhone Safari "Add to Home Screen") + client-side Google AI Studio Gemini key in Settings.~~ *(Superseded 2026-12-24: deployed on Cloudflare Workers + Static Assets at `https://jomrep.iamirulsyafiq.workers.dev/` via `wrangler.jsonc`, with same-origin `/api/*` proxy in `worker/index.ts`.)*

## Decisions & Constraints
- **2026-12-24:** **Always commit and push** any changes related to JomRep automatically (standing approval; overrides the default "ask before pushing" guardrail for JomRep work, using Vault secret `github_jomrep` for `/workspace/jomrep` and `github_pat` for `/workspace/brain`).

## History & Milestones
- **2026-12-10:** Started **JomRep** (`/workspace/jomrep`), initialized private GitHub repo, and configured Vault secret `github_jomrep`.
- **2026-12-10:** Added 34 standardized 2D black-and-white technical SVG equipment illustrations (`public/equipment/*.svg`) *(superseded same day by 3D studio renders below)*.
- **2026-12-10:** Upgraded all 34 equipment visuals to standardized 3D Cycles studio WebP renders (`public/equipment/*.webp`) with dark + silver mix frame palette, rigged CC0 sculpted athletic mannequin, closed-fist grips, flush footplates, and red-orange target muscle highlights across 10 muscle groups.
- **2026-12-10:** Redesigned UI away from dark/neon-lime (avoiding similarity to Repto) to Strava-inspired Light/Dark/Auto mode; verified across views with Playwright (`0` console/page errors) and pushed commit `3f4da3c`.
- **2026-12-24:** Promoted from `proposed/2026-12-10.md` into `projects/jomrep.md` and recorded production Cloudflare Workers home URL (`https://jomrep.iamirulsyafiq.workers.dev/`).
- **2026-12-24:** Migrated live production home URL to **`https://jomrep.pages.dev/`** (Cloudflare Pages + Pages Functions via `functions/api/[[path]].ts`, all API proxies and auth verified working).
