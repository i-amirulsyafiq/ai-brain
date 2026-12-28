---
name: unslop
description: Audit and fix AI-generated UI slop using the 30-rule checklist from @gkurttech ("How to unslop your UI" Part 1, Part 2 & Part 3) plus minimal floating mobile chrome patterns (symmetric floating frosted-glass top circles + bottom pill). Use when asked to unslop a UI, remove AI slop, audit a frontend against Part 1 / Part 2 / Part 3, polish floating top bar or mobile chrome, tighten visual polish, simplify copy and badges, standardize typography, or extract reusable UI primitives.
---

# Unslop UI (Part 1 + Part 2 + Part 3)

A reusable checklist combining all 30 rules from **`@gkurttech`'s "How to unslop your UI"**:
- **Part 1:** https://x.com/gkurttech/status/2136014514784989589
- **Part 2:** https://x.com/gkurttech/status/2136422260567314558
- **Part 3:** https://x.com/gkurttech/status/2137095387035128179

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
9. **Study real apps** — Anchor primary sheet/modal CTAs in sticky bottom footers with `safe-pb`. Use domain-accurate icons on core tabs and actions.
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

## Part 3 — Consistency, Restraint, Alignment (10 rules)

1. **Don't draw your photos** — Never use fake inline SVG/gradient landscapes or abstract illustrations as stand-ins for real photos. Use real photography or clean honest placeholders/empty states.
2. **Never use the sparkles icon** — Blanket ban on `Sparkles` / `✨` icons anywhere in the UI, including AI features, match banners, and quick-action buttons (`Summarize`, `Improve`, `Shorten`). Use plain action labels or literal icons.
3. **Write dates and numbers one way** — Pick one consistent date format and one consistent number/currency/abbreviation format across the entire app (same casing, compact threshold, and decimal precision; tabular right-aligned numbers).
4. **Use color only for meaning** — Do not color-code routine category tags, icons, or rows with decorative rainbow palettes. Keep standard items neutral monochrome and reserve color strictly for urgency, exceptions, or meaningful status.
5. **Highlight rows on hover** — Give clickable list rows a clear full-row hover background fill, not just a subtle chevron or text tint.
6. **One primary button** — Have at most one filled high-contrast primary CTA per screen, toolbar, card, or footer. Demote competing actions to secondary/outline or ghost buttons.
7. **Delete AI words** — Strip LLM buzzwords and marketing filler (`Seamlessly`, `Unlock`, `effortless`, `game-changing`, `Supercharge`, `Elevate`, `cutting-edge`, `next-level`). Use direct, literal product nouns and verbs.
8. **Use fewer borders** — Eliminate nested bordered boxes inside bordered cards and borders around every chip/row/value badge. Rely on whitespace, typography hierarchy, soft surface fills, and subtle hairlines.
9. **Keep every page the same width** — Use one consistent container `max-w-*` and horizontal padding (`px-*`) across every tab, page, and overlay view.
10. **Align everything exactly** — Align headings, labels, inputs, controls, and buttons on the exact same left and right vertical axes with no jagged indentation or mismatched form-field widths.

---

## Floating Mobile Chrome (Top Bar + Bottom Pill) *(added 2026-12-27; updated 2026-12-27)*

Use when replacing heavy full-width opaque `<header>` strips, `border-b` dividers, redundant wordmarks, or stacked header CTA pills on mobile-first apps (inspired by Repto):

- **Symmetric floating top circles (left brand + right action):** Use a `pointer-events-none absolute top-0 inset-x-0 z-30 pt-[max(0.75rem,env(safe-area-inset-top))]` `<header>` with `max-w-md mx-auto px-4 flex items-center justify-between`:
  - **Left circle (brand / scroll-to-top):** One `w-11 h-11 rounded-full` frosted-glass circle housing a circular `32×32` logo mark (`rounded-full object-cover`, explicit `width`/`height`, no repeated wordmark text beside it). Make it a button that smoothly scrolls back to top when wired.
  - **Right circle (primary utility action):** One `w-11 h-11 rounded-full` frosted-glass action button (e.g., Settings) with `pointer-events-auto` and accessible `aria-label`. Remove secondary header pills, left badges, and redundant install/promo buttons (keep secondary flows in banners or modals).
- ~~**Bare centered brand mark (X / Threads style):** Render a compact `32×32` logo mark inside a borderless, transparent `<header className="h-11 mb-2.5 flex items-center justify-center shrink-0">`...~~ *(Superseded 2026-12-27: centered un-backed square app icon looked awkward; symmetric top-left/top-right floating frosted circles feel balanced and cohesive with the bottom pill.)*
- **Shared frosted-glass tokens:** Extract one shared token module (e.g., `src/components/ui/floatingGlass.ts`) exporting `FLOATING_GLASS_SURFACE_CLASS` and `FLOATING_GLASS_PRESS_CLASS`. Reuse both constants on BOTH top floating circles and the bottom `FloatingTabBar` so surface translucency, blur, hairline border, shadow, and press easing match 100% across light and dark modes with zero gradients or colored glows.
- **Scroll clearance:** Give the scroll container inner wrapper `pt-[calc(max(0.75rem,env(safe-area-inset-top))+3.375rem)]` (`44px` circle height + `10px` gap) so content starts cleanly below both floating circles at `scrollTop = 0`, then glides underneath the frosted glass on scroll.
- **Canvas-synced `theme-color`:** Update both static `index.html` `<meta name="theme-color">` and the dynamic theme toggle effect to match the borderless page canvas color in light and dark modes (e.g., `#F7F7FA` light / `#121316` dark) instead of the old header bar fill.
- **Mobile QA checklist (`375–390px`):** Verify in light mode, dark mode, and scrolled state:
  - Exact horizontal symmetry (`left` inset of brand circle == `right` inset of action circle) and exact vertical centerline parity (`centerY`).
  - Verify circular logo glyph is not clipped by `rounded-full` inside `w-11 h-11`.
  - Zero overlap between EITHER floating circle and top-right/top-left interactive controls on every tab at `scrollTop = 0`.
  - Clean frosted readability over scrolling cards and zero horizontal overflow / console errors.

---

## Workflow

1. **Audit first (no edits yet).** Check existing project conventions, design tokens, and test-asserted UI strings. Run targeted scans:
   ```sh
   rg -n "border-l-4|Sparkles|✨|animate-pulse|animate-ping|Oops" src/
   rg -n "gradient|shadow-\[0_0_|tracking-wider|tracking-widest|uppercase" src/
   rg -n "<select|type=\"checkbox\"|role=\"switch\"" src/
   rg -n "overflow-x-auto|overflow-y-auto" src/
   rg -ni "\b(seamless|seamlessly|effortless|effortlessly|supercharge|elevate|unlock|game-changing|cutting-edge|empower|revolutionize|leverage|streamline|delve|next-level|ai-powered)\b" src/
   rg -n "max-w-" src/
   rg -n "toLocaleDateString|toLocaleTimeString|toFixed\(" src/
   ```
   Report a concise table mapping each rule to **Already clean** or **Exact file/line findings**.
2. **Apply changes safely.** Extract shared primitives first, update copy in translation files for every supported language, and preserve business logic and test-asserted strings.
3. **Verify.** Run build + tests, run `unslop-anything` detector/wiring check if installed, and visually inspect modified screens at mobile (`375–390px`) in light and dark modes.

## Before you finish
- Build and tests pass with 0 failures.
- 0 horizontal overflow (`scrollWidth <= clientWidth`) and 0 console errors at `375–390px`.
- Font sizes follow a tight 5-step scale with no stray `text-[8px]`/`text-[9px]`/`text-[10px]` classes.
- No fake live dots, decorative `uppercase tracking-wider` eyebrows, nested modals, or mixed toggle/checkbox/select controls.
- Zero `Sparkles` / `✨` icons, fake SVG photo placeholders, or AI buzzwords in UI copy.
- Dates and compact numbers use one shared formatter and consistent casing/precision app-wide.
- Routine tags/badges stay neutral and borderless where possible; color is reserved for real status or urgency.
- Clickable list rows highlight the full row on hover, and each toolbar/screen/footer keeps at most one filled primary CTA.
- All pages share the same container width and horizontal padding, with aligned left/right form and section edges.
- Every rewritten copy string is updated in all supported languages (e.g., EN + BM).

## Mistakes to avoid
- 2026-12-25: Don't set `scrollbar-width: thin` globally alongside `::-webkit-scrollbar` — Chromium >= 121 prioritizes the standard property and renders classic arrow scrollbars on Linux/desktop. Wrap `scrollbar-width` in `@supports not selector(::-webkit-scrollbar)`.
- 2026-12-25: When removing a decorative dot inside a `.map()` callback (e.g., recommended day pill), also remove its now-unused local boolean (`isRec`) so TypeScript `noUnusedLocals` stays green.
- 2026-12-25: Before replacing `·` or `—` in copy, grep `tests/` for asserted strings (e.g., `'8 standard · 14 machines'`, `'Up Next · Day 1'`, `'Day 1 — Push'`).
- 2026-12-25: When visually verifying CSS changes on a Vite PWA preview server, the precaching service worker may serve the old CSS bundle on a normal reload — hard-refresh or unregister the SW to confirm the new stylesheet.
- ~~2026-12-27: Don't pin a bare un-backed centered logo with `position: absolute` over scrolling content — keep it inside normal scroll flow with matching safe-area top padding and `h-11` height so it scrolls cleanly away while the frosted action button floats over cards.~~ *(Superseded 2026-12-27: prefer symmetric top-left/top-right floating frosted circles over an un-backed centered app icon.)*
- 2026-12-27: Before cropping a brand image to `rounded-full` inside a floating circle, measure the inner glyph's max radius ratio so nothing clips; pair `w-8 h-8 rounded-full` inside a `w-11 h-11` frosted-glass ring for crisp breathing room.
- 2026-12-27: Don't rely only on `prefers-color-scheme: dark` during visual QA when the app defaults to `'light'` — toggle dark mode inside the app (e.g., Settings) and assert `document.documentElement.classList.contains('dark')` and the updated `<meta name="theme-color">` value.
