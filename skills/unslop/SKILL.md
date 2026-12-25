---
name: unslop
description: Audit and fix AI-generated UI slop using the 20-rule checklist from @gkurttech ("How to unslop your UI" Part 1 & Part 2). Use when asked to unslop a UI, remove AI slop, audit a frontend against Part 1 / Part 2, tighten visual polish, simplify copy and badges, standardize typography, or extract reusable UI primitives.
---

# Unslop UI (Part 1 + Part 2)

A reusable checklist combining all 20 rules from **`@gkurttech`'s "How to unslop your UI"**:
- **Part 1:** https://x.com/gkurttech/status/2136014514784989589
- **Part 2:** https://x.com/gkurttech/status/2136422260567314558

Keep the product's real brand identity (accent color, light/dark modes, typography stack, localization, and `tabular-nums`). Remove template clutter and AI-generated tells without turning the app into a different generic template.

---

## Part 1 — Layout, Copy, Modals, States (10 rules)

1. **No colored left borders** — Avoid thick left accent strips (`border-l-4`, `border-l-[3px]`) to categorize cards or rows; use subtle inline tags, divider lines, or clean typography.
2. **Delete extra text** — Cut redundant subtitles, remark bars, helper sentences that narrate obvious UI, and repeated context across header + card + modal.
3. **Never nest modals** — Never open a modal/sheet on top of another (`z-[60]` over `z-50`). Switch to an inline view/step inside the same sheet with a Back button and sticky footer. Give every dialog an Escape handler, real `<button>` backdrop, and mutual exclusion.
4. **Write plain copy** — Remove hype, exclamation marks (`!`), emojis in UI labels/toasts, and narrated instructions. Update all supported language files in sync.
5. **Critique it, then delete more** — Remove nested bordered footer boxes inside cards, redundant pill stacks, decorative alerts for normal/healthy states, and duplicate buttons.
6. **Badges are for exceptions** — Do not show green `Ready`, `Synced`, or `Active` pills on every happy-path row. Reserve badges for exceptions or actionable states (`Busy`, `Broken`, `Sync failed`, `Pending`, `Local Only`, `Adapted`, `Recovering`).
7. **No layout shift (CLS)** — Move transient banners/toasts out of document flow (fixed floating toast). Add explicit `width`/`height` or fixed-height wrappers on images, thumbnails, and dynamic chart inspection slots (`min-h-[...]`).
8. **Make the full row clickable** — Make single-destination cards/rows one `<button>`/`<a>` with a chevron instead of splitting or nesting buttons. Give icon-only actions `min-w-[36px] min-h-[36px]` hit targets.
9. **Study real apps** — Anchor primary sheet/modal CTAs in sticky bottom footers with `safe-pb`. Replace generic `Sparkles` icons on core tabs/actions with domain-accurate icons.
10. **Use one skeleton** — Replace scattered spinner-plus-text placeholders with a single reusable skeleton component (`row`, `media-row`, `card` variants) using `role="status"` and `motion-reduce:animate-none`.

---

## Part 2 — Visual Craft, Typography, Primitives (10 rules)

1. **No glows or gradients** — Remove gratuitous gradients, colored drop-shadow glows (`shadow-[0_0_...]`), and glowing accent borders. Use flat, calm surface fills matched to light/dark themes.
2. **Emoji are not icons** — Never use emoji as UI icons, nav icons, toast decorations, or button glyphs; use the project's icon library (e.g., `lucide-react`) or custom SVG.
3. **No fake live dots** — Remove static or pulsing colored dots beside non-live items (`LATEST` past records, recommended tabs, static photo overlays). Keep dots only for real semantic state (live recording, legend key, exception status).
4. **No eyebrow labels** — Strip decorative tracked all-caps kickers (`text-[10px] font-bold uppercase tracking-wider`) above headings, cards, metrics, and form fields. Use sentence-case labels. Keep `uppercase` only for real acronyms (`BMI`, `BMR`, `QR`, `PR`, `RIR`, `KG`/`LB`) and `tracking-widest` only for OTP/code inputs.
5. **Fix your scrollbar** — Add thin, muted, theme-aware scrollbars (`6px` rounded `::-webkit-scrollbar-thumb`, with `scrollbar-width: thin` inside `@supports not selector(::-webkit-scrollbar)` so Chromium keeps the styled WebKit thumb). Add `.no-scrollbar` to horizontal chip/tab strips.
6. **Buttons name the action** — Replace vague labels (`Submit`, `OK`, `Confirm`, `Done`, generic `Delete`) with verb + object labels (`Send invite`, `Apply Filter`, `Delete Program`, `Add 3 machines`, `Close Settings`).
7. **Use fewer font sizes** — Collapse arbitrary micro-sizes (`8px`–`17px`, `24px`, `26px`) onto a tight **5-step scale** (e.g., `text-[11px]`, `text-xs`, `text-sm`, `text-lg`, `text-2xl`). Verify dense rows/calendars still fit cleanly at `375–390px`.
8. **Avoid unusual characters** — Avoid decorative symbols (`¶`, `§`, `✦`, `◆`, `•` as fake bullets), stray em-dashes (`—`), and middle-dot (`·`) chains in copy/toasts. Use native `list-disc`, plain punctuation, and reserve `—`/`–` for empty cells and numeric ranges (`8–12`).
9. **Don't invent numbers** — Never fabricate vanity stats (`10,000+ users`, `99.9% uptime`, `10x faster`). Every displayed metric must come from real data or be clearly marked placeholder.
10. **Reuse components** — Extract and reuse one primitive per repeated pattern:
    - `Switch` (`role="switch"`, `aria-checked`) for boolean settings instead of mixing raw checkboxes and `ON`/`OFF` pills.
    - `SegmentedControl` (`role="group"`, `aria-pressed`) for small fixed option sets instead of raw `<select>` dropdowns.
    - `BottomSheet` / modal shell with uniform backdrop blur, corner radius, header/close button, Escape handler, and sticky `safe-pb` footer.
    - Keep checkboxes only for multi-item selection lists.

---

## Workflow

1. **Audit first (no edits yet).** Check existing project conventions, design tokens, and test-asserted UI strings. Run targeted scans:
   ```sh
   rg -n "border-l-4|Sparkles|animate-pulse|animate-ping|Oops" src/
   rg -n "gradient|shadow-\[0_0_|tracking-wider|tracking-widest|uppercase" src/
   rg -n "<select|type=\"checkbox\"|role=\"switch\"" src/
   rg -n "overflow-x-auto|overflow-y-auto" src/
   ```
   Report a concise table mapping each rule to **Already clean** or **Exact file/line findings**.
2. **Apply changes safely.** Extract shared primitives first, update copy in translation files for every supported language, and preserve business logic and test-asserted strings.
3. **Verify.** Run build + tests, run `unslop-anything` detector/wiring check if installed, and visually inspect modified screens at mobile (`375–390px`) in light and dark modes.

## Before you finish
- Build and tests pass with 0 failures.
- 0 horizontal overflow (`scrollWidth <= clientWidth`) and 0 console errors at `375–390px`.
- Font sizes follow a tight 5-step scale with no stray `text-[8px]`/`text-[9px]`/`text-[10px]` classes.
- No fake live dots, decorative `uppercase tracking-wider` eyebrows, nested modals, or mixed toggle/checkbox/select controls.
- Every rewritten copy string is updated in all supported languages (e.g., EN + BM).

## Mistakes to avoid
- 2026-12-25: Don't set `scrollbar-width: thin` globally alongside `::-webkit-scrollbar` — Chromium >= 121 prioritizes the standard property and renders classic arrow scrollbars on Linux/desktop. Wrap `scrollbar-width` in `@supports not selector(::-webkit-scrollbar)`.
- 2026-12-25: When removing a decorative dot inside a `.map()` callback (e.g., recommended day pill), also remove its now-unused local boolean (`isRec`) so TypeScript `noUnusedLocals` stays green.
- 2026-12-25: Before replacing `·` or `—` in copy, grep `tests/` for asserted strings (e.g., `'8 standard · 14 machines'`, `'Up Next · Day 1'`, `'Day 1 — Push'`).
- 2026-12-25: When visually verifying CSS changes on a Vite PWA preview server, the precaching service worker may serve the old CSS bundle on a normal reload — hard-refresh or unregister the SW to confirm the new stylesheet.
