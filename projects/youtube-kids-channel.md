# Project: Malaysian 3D Animated Kids YouTube Channel

- **Goal:** Launch a high-quality, 3D animated YouTube kids channel (Malay first, English later) featuring original characters and catchy songs, and achieve YouTube Partner Program (YPP) monetization.
- **Status:** Idea stage — initial strategy & `brain/` setup complete *(updated 2026-12-08)*.

## Core Concept
- **Audience:** Toddlers (1–3) & Preschoolers (3–5).
- **Language:** Everyday Malaysian Malay (*Bahasa Melayu santai*) first; English expansion later.
- **Format:** 2–4 minute 3D animated story + catchy song episodes.
- **Tone & Pacing:** Playful, rhythmic, warm, non-overstimulating.
- **Values:** General Malaysian family & moral values (manners, kindness, sharing, curiosity).
- **Creative Formula:** *Omar & Hana* (3D look + songs) × *Upin & Ipin* (Malaysian culture & values) × *Doraemon* (everyday kid problem + lovable helper with special/playful solutions).

## Characters (Locked Fictional Names — Updated 2026-12-09)
- **Lead Kid — Lya:** Fictional young Malaysian toddler girl (two high dark-brown pigtails, butter-yellow tee, sage-teal denim overalls with wooden buttons, white socks, coral-red sneakers). Keep real family identity strictly private.
- **Lead Sidekick — Panda:** Her fluffy upright plushy panda companion (warm cream & charcoal-brown short-pile fur, pastel pink/raspberry/yellow argyle pinafore dress with cream Peter Pan collar).
- **Character Bible & Turnarounds:** `/workspace/ai-editor/raw/channel-kit/CHARACTER_BIBLE.md` + `characters/lya_turnaround.jpg` & `panda_turnaround.jpg`.
- **Supporting Cast:** Family members & animal friends (TBD).

## Constraints & Stack
- **Time:** ~3 hours/day (solo side project).
- **Budget:** Maximize **Google AI Pro** + open-source tools first. Any paid add-on must be **<$20/month**.
- **Quality Bar:** Polish character sheets, voice/music quality, and animation pipeline before publishing Episode 1.

## What We've Tried
- **2026-12-08:** Completed foundational strategy interview and initialized `brain/` memory system.
- **2026-12-09:** Downloaded & quantitatively analyzed 5 reference videos (3× *Omar & Hana* for pacing/sound; 2× *Bebefinn* for 3D visual/animation style) into `/workspace/ai-editor/references/` and built reusable `/workspace/ai-editor/raw/channel-kit/STYLE_GUIDE.md` and `PIPELINE.md`.
- **2026-12-09:** Locked fictional hero characters **Lya** & **Panda** (with 3-view turnaround sheets + cropped multi-view refs in `characters/crops/`), locked the modern Malaysian 2-storey household setting (`WORLD_BIBLE.md` + `sets/house_concept_sheet.jpg`), corrected Lya-to-Panda scale (`Lya ~79%` of Panda's height), and committed to **Path B** (local rigged `.glb` + Blender 5.0.1 / Three.js + HyperFrames, 0 Google Flow quota).

## Next Steps
1. Generate/build reusable rigged 3D `.glb` hero characters (**`lya.glb`** & **`panda.glb`**) from the cropped Front/Side/Back sheets and prep rigs + facial shape keys in Blender 5.0.1.
2. Build **Set 1 (Ground Floor Living Room)** & **Set 2 (Front Yard / Panda Gate & Patio)** as modular `.glb` stages matching `WORLD_BIBLE.md`.
3. Produce a **12-second Pilot Previs** (`raw/previs/`) in Lya & Panda's living room at `112 BPM` (3 shots × 4s, *Bebefinn* daylight PBR + DOF, *Omar & Hana* pacing, natural Malay karaoke captions) and run a visual critique pass.
4. Create reusable episode skills in `brain/skills/` (`episode-script`, `malay-kids-song`, `shot-list`) and produce **Pilot Episode 1** to test engagement with Amirul's daughter before public launch.
