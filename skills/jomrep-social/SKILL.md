---
name: jomrep-social
description: Plan, write, and render bilingual (EN + natural Malaysian BM) social media content, hooks, captions, and carousels for JomRep ("Waze for Gym Equipment"). Use whenever creating TikTok/Reels/Shorts scripts, IG/TikTok carousels, Threads posts, launch calendars, or JomRep promo assets.
---

# JomRep Social Media Skill

Use this skill for all **JomRep** marketing, content planning, copywriting, and carousel/video asset generation.

## 1. Product Truth (Verify Before Claiming)
- **URL:** `https://jomrep.pages.dev/` (free PWA — Safari/Chrome → "Add to Home Screen", no App Store needed)
- **Positioning:** *"Pocket PT & Gym Equipment Map"* — **"Waze for Gym Equipment"**
- **Real Features Only:**
  - **My Gym Map** — multi-gym map, muscle filter, live status (`Ready / Busy / Broken`)
  - **OEM QR & Photo AI Scanner** — Matrix Fitness, Life Fitness / Hammer Strength, Booty Builder + **"Teach JomRep Once"**
  - **Gym-Constrained Pocket PT** — 2–4 day routines built strictly from working machines *in your gym*, plus **Ask Pocket PT**
  - **Fast Workout Logger + "Machine Busy? Swap"** — pre-filled previous weights, `kg`/`lb`, auto rest timer, 1-tap in-gym swap
  - **100-Exercise 3D Studio Visuals** — dark-charcoal/silver machines + `#FF5A00` target muscle highlights
- **Never claim:** unshipped features, fake download counts, fake gym partnerships, or personal/family info.

## 2. Brand Palette & Dimensions
- **Canvas:** Light `#F7F7FA` / Dark `#121316`
- **Card:** Light `#FFFFFF` / Dark `#1C1D22`
- **Text:** Light `#111216` (muted `#5C606B`) / Dark `#F5F6F8` (muted `#9DA3B0`)
- **Accent:** Blaze Orange `#FC4C02` (3D muscle highlight `#FF5A00`)
- **Dimensions:**
  - IG / TikTok Carousel (default): **1080 × 1350** (4:5)
  - Reels / TikTok / Shorts / Stories: **1080 × 1920** (9:16)
  - Square / X / Threads image: **1080 × 1080** (1:1)

## 3. Asset Paths
- Logo mark: `/workspace/jomrep/public/logo-mark.png`
- App icon: `/workspace/jomrep/public/pwa-512x512.png`
- 3D exercise renders (WebP): `/workspace/jomrep/public/media/exercises/`
- Anatomy visuals: `/workspace/jomrep/public/media/anatomy/`
- Exercise videos: `/workspace/jomrep/public/media/exercise-videos/`
- Social workspace: `/workspace/jomrep-social/` (`drafts/`, `campaigns/`, `templates/`, `out/`)

## 4. Reusable Malaysian Gym Hook Bank
Rotate styles — never repeat the same opener back-to-back:

**Pain Point / Peak Hour (Relatable)**
- "7pm peak hour kat gym, semua machine penuh. Ni cara aku tak bazir 20 minit tunggu."
- "Walk-in gym baru, blur terus tengok machine pelik? Scan je QR dia."
- "Pernah tak tengah nak buat chest, bench penuh, terus hilang mood workout?"
- "Beginner kat gym tak payah malu tak tahu adjust seat. Check dalam 5 saat je."

**Curiosity / Product Hook**
- "Aku buat 'Waze' untuk gym equipment Malaysia — percuma, tak payah download App Store."
- "Gym aku dah ada map sendiri. Machine rosak ke busy ke, semua nampak."
- "AI ni tak suruh kau guna machine yang gym kau takde."

**Save-Worthy Educational (Carousels)**
- "Machine penuh? 3 swap paling clean ikut muscle group."
- "3 benda beginner selalu silap masa setup [Machine Name]."
- "Cara buat program 3-hari guna machine yang memang ada kat gym kau."

## 5. Voice & Copy Rules
- **Natural Malaysian BM / light Manglish:** Sounds like a helpful gym buddy, never a newsreader or literal Google Translate.
- **Amirul's real Threads voice (verified via Firecrawl scrape of `@i.amirulsyafiq` posts, 2026-12-26):**
  - High-engagement posts (180+ likes) are **short, concrete, and shortcut-first** — e.g., *"7D 6N in Swiss / Fully DIY, RM6k/pax for this view / Pakai Half Fare Card + Day Pass lagi jimat dari ambik STP"*.
  - Real MY shorthand he naturally uses: `yg`, `sgt`, `tau`, `org`, `mmg`, `utk`, `awal2`, `last2`, `siap2`, `tu`, `ni`, `kat`, `je`.
  - Specific founder angle (from his live JomRep intro post `DhZFk3qEq4y`): *"Umur 30+ baru sedar diri nak start exercise stay fit."*
  - Uses `aku` for personal story / build-in-public posts, `saya` politely when replying to strangers. No forced `gila` or `eh 😂`.
  - Prefers **"Link kat bio kalau nak try"** over pasting raw URLs in the main Threads post body.
  - Zero AI/marketing formatting on Threads: **no em-dashes (`—`), no bold headers, no bullet lists, no contrast clichés ("bukan X, tapi Y"), no stuffed hashtag blocks on every post.**
  - Clean phrasing pattern: *"Nak senang X, nak jimat Y"*, *"Make sure set siap2..."*, straight to the point.
- **Keep lines punchy:** Short sentences, whitespace, 1 idea per slide.
- **Always ban:** *"Marilah kita bersama-sama..."*, cringe hustle quotes, fake urgency, aggressive competitor bashing.

## 6. CTA & Hashtag Sets
**CTAs (rotate naturally):**
- "Free PWA — buka `jomrep.pages.dev`, tap Add to Home Screen."
- "Komen nama gym kau kat Malaysia — kita map sama-sama!"
- "Save post ni untuk next leg/push day bila gym sesak."

**Hashtags (pick 4–6 relevant, don't spam):**
- Core MY Gym: `#GymMalaysia` `#FitnessMalaysia` `#WorkoutMY` `#GymTipsMY` `#JomRep`
- Beginner / Setup: `#BeginnerGymMY` `#GymBeginner` `#FormCheck` `#GymTips`
- Build-in-Public / Tech: `#BuildInPublicMY` `#IndieApp` `#FitTech`

## 7. Rendering Carousels (HTML → PNG)
Create a JSON spec matching `/workspace/jomrep-social/templates/sample-carousel.json`, then run:
```bash
node /workspace/jomrep-social/templates/render-carousel.mjs \
  /workspace/jomrep-social/drafts/my-carousel.json \
  /workspace/jomrep-social/out/my-carousel
```
Add `--ratio 9:16` for vertical 1080×1920 slides. Always inspect rendered PNGs visually or verify file count/size before presenting to Amirul.

## 8. Approval Gate
- **NEVER publish, post, reply, DM, or spend without Amirul's explicit approval.**
- Save drafts in `/workspace/jomrep-social/drafts/` and rendered assets in `/workspace/jomrep-social/out/`.

## 9. Copy Log (Update as Posts Perform)
### Approved Lines
- *(Add winning hooks/captions here)*

### Rejected Lines
- *(Add rejected phrasing + 1-line reason here)*

## 10. Automation Tools (Firecrawl + Zernio)
- **Vault auth:** Both API keys live in BoxCompute Vault as `firecrawl_api_key` and `zernio_api_key` — run them via `command_run_with_secrets` (mapping `FIRECRAWL_API_KEY` / `ZERNIO_API_KEY`) so raw keys never touch disk.
- **Firecrawl (`firecrawl`)** — Scrape past posts, Malaysian gym creator references, or competitor hooks for tone and content research (`firecrawl scrape <url>`, `firecrawl search "<query>"`). Note: direct `firecrawl scrape threads.com` is unsupported — use Alexandria provider `firecrawl scrape scrapecreators/threads/user-posts --options '{"handle":"<username>","trim":true}'` (1 credit) instead. Save research outputs under `/workspace/jomrep-social/drafts/research/`. Check auth with `firecrawl --status`.
- **Zernio (`zernio`)** — Upload rendered `/workspace/jomrep-social/out/*` assets (`zernio media:upload-file <file>`), create social drafts (`zernio posts:create --isDraft ...`) or scheduled/live posts (`zernio posts:create`), list connected accounts (`zernio accounts:list`), and review post analytics (`zernio metrics:get-post --postId <id>`). Check auth with `zernio auth:check`.
- **Guardrail:** Always follow Section 8 (Approval Gate) — default to `--isDraft` or local review. Never run `--publishNow`, schedule live posts, reply, or DM without Amirul's explicit approval.
