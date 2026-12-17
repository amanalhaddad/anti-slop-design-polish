---
name: anti-slop-design-polish
description: >-
  Enforce the 20 anti-slop rules and 17 pre-publish design polish checks when building, designing,
  redesigning, restyling, polishing, or reviewing web and app UIs. Use alongside any project design
  system or frontend skill whenever creating application screens, landing pages, components, or
  running a pre-publish visual polish pass.
---

# Anti-Slop Design & Pre-Publish Polish

Apply these rules while building UI and audit every item again before finishing. If a project has an existing design system (`DESIGN.md`, tokens, CSS variables, Tailwind config, component library), follow it first (Polish #10) and apply these rules within it.

## 20 AI Slop Signs to Eliminate

Check layout, copy, typography, assets, and motion. Fix every hit; keep the positive replacement.

| # | Remove this AI slop tell | Do this instead |
|---|---|---|
| 1 | **Arrows on every button** | Keep standard button labels text-only; reserve arrow icons for explicit navigation or external-link cues. |
| 2 | **Little dots between words** | Separate metadata with whitespace, columns, or line breaks instead of middot chains (`·` / `•`). |
| 3 | **Overusing eyebrows** | Lead sections directly with the heading; use a small label above a heading only when category disambiguation is needed. |
| 4 | **Cream backgrounds** | Choose intentional brand-matched neutrals, crisp white, dark surfaces, or bespoke tones instead of generic warm cream SaaS defaults. |
| 5 | **One italic word in the headline** | Set headlines in one upright typographic voice; create emphasis through wording, weight, scale, or line breaks. |
| 6 | **Sparkle icons** | Use literal domain icons or plain text instead of sparkle/starburst/magic-wand icons. |
| 7 | **Everything in a card** | Place content directly on the canvas using spacing, alignment, and type; box items in cards only to group distinct interactive objects. |
| 8 | **The word "quiet"** | Replace vague buzzword uses of "quiet" ("quietly powerful", "quiet confidence") with plain, concrete product language. |
| 9 | **Numbered sections** | Title sections by content and order; number them (`01`, `02`, `03`) only when they represent a literal sequence or procedure. |
| 10 | **Pulsing green dots** | Show status with clear text; avoid decorative `animate-pulse`/`animate-ping` green dots unless backed by real live telemetry. |
| 11 | **Blurry glows behind the hero** | Create depth with composition, contrast, real media, and sharp geometry instead of blurred radial blobs behind headlines. |
| 12 | **Instrument Serif** | Select a typeface fitted to the product's character (or reuse the project's type system) instead of defaulting to `Instrument Serif`. |
| 13 | **Colored left borders** | Differentiate callouts and list items with subtle surface tints, icons, spacing, or weight instead of thick `border-left` accent stripes. |
| 14 | **Three icon cards in a row** | Vary rhythm with asymmetric layouts, media-first splits, compact tables, or plain lists instead of defaulting to 3 equal icon-topped cards. |
| 15 | **Pills above the headline** | Open heroes directly with the headline; omit floating badge/pill tags above `<h1>` unless it is a requested, functional notice. |
| 16 | **The word "real"** | Cut hollow uses of "real" ("real teams", "real results", "real clarity"); name the specific object, audience, or measurable outcome. |
| 17 | **Made up stats** | Show only verified data from the user/repo, or omit metrics entirely; clearly label mock/demo values when requested. |
| 18 | **Two word sentences** | Write natural, varied prose instead of staccato two-word fragments ("Fast. Simple.", "Built different.", "Ship faster."). |
| 19 | **Sections fading on a scroll** | Render sections at full opacity from first paint; skip generic scroll-reveal `opacity: 0 → 1` fades and save motion for meaningful feedback. |
| 20 | **Dithering** | Keep surfaces and gradients clean using smooth eased stops instead of noise, grain, or dithered texture overlays. |

## 17 Pre-Publish Design Polish Checks

Apply during implementation and verify before calling the UI done. (For non-web native apps, apply the platform equivalent of web-specific items #2 and #15.)

1. **Fewer alignment lines** — Snap headings, body copy, controls, and media to a small, consistent set of shared horizontal/vertical grid axes; remove stray 1–8 px offsets.
2. **Meta tags + preview image** — On web outputs, configure `<title>`, meta `description`, Open Graph (`og:title`, `og:description`, `og:image`, `og:type`), Twitter card tags, favicon, and a valid preview image asset.
3. **24 fps or more** — Keep animations, transitions, videos, and canvas loops smooth at ≥24 fps (target 60 fps for UI motion via compositor-only `transform` and `opacity`).
4. **All shades the same hue** — Derive neutral and brand shade ramps from one consistent base hue (e.g., OKLCH/HSL tinted grays) instead of mixing cool borders, pure grays, and warm fills.
5. **Buttons on one line** — Keep button labels single-line (`white-space: nowrap` with concise labels and enough width) across desktop and mobile viewports.
6. **Eased gradients** — Use smooth multi-stop eased gradients (interpolated `in oklch` or extra intermediate stops) to eliminate banding and harsh linear cutoffs.
7. **Slashed zeros in code** — Apply `font-variant-numeric: slashed-zero` on code/monospace spans and IDs (plus `tabular-nums` for aligned numbers) using a font that supports slashed zeros (e.g., JetBrains Mono, Geist Mono, Fira Code, Cascadia Code, IBM Plex Mono).
8. **Fade overlaps as a group** — Fade overlapping shapes/elements together via parent container `opacity` (or SVG `<g opacity>` / isolated group) rather than per-child opacity, so overlapping strokes and fills never double-blend or expose internal seams.
9. **Highlights stick out** — Pad inline highlights/marks outward with matched negative inline margins (e.g., `padding-inline: 0.16em; margin-inline: -0.16em; box-decoration-break: clone`) so backgrounds clear glyphs without nudging surrounding text alignment.
10. **Use my design system** — Read and reuse the project's existing tokens, components, `DESIGN.md`, and theme config before inventing any new colors, fonts, radii, or spacing.
11. **Keep the focus ring** — Maintain a clear, high-contrast `:focus-visible` indicator with comfortable `outline-offset` on every interactive control; replace default outlines only with an equally visible alternative.
12. **Nothing scrolls sideways** — Confirm `scrollWidth <= clientWidth` across desktop, tablet, and mobile viewports (watch `100vw`, long strings, fixed widths, and flex/grid children lacking `min-w-0`). Put intentionally wide tables or code blocks inside their own scroll container.
13. **No thin small text** — Keep small text (≤16 px body, labels, captions) at `font-weight: 400` or heavier (`500`+ for tiny/dense labels or light-on-dark copy); avoid `100`–`300` weights at small sizes.
14. **Urgency in words** — Write direct, active, verb-first copy and CTAs that state what happens right now when clicked, without passive filler or fake scarcity/countdowns.
15. **Full screens in `svh`** — Use `min-h-svh` / `100svh` (not bare `100vh`) for full-viewport sections and heroes so mobile browser bars do not clip or jump the layout.
16. **Tint shadows on color** — On colored buttons, banners, and surfaces, derive drop-shadow colors from a darker shade of the surface/background hue rather than pure black `rgba(0,0,0,...)`.
17. **Hang the quote marks** — Set `hanging-punctuation: first allow-end last` on blockquotes/pull quotes, paired with a slight negative `text-indent` (or outdented quote pseudo-element) fallback for browsers without native support so glyphs align cleanly to the text edge.

## Pre-Publish Verification Pass

Before declaring a UI complete:
1. Scan source files (templates, styles, components, copy) against all 20 slop tells — fix every unintended hit (skip only items explicitly required by the user or existing brand system).
2. Walk all 17 polish checks, inspecting live rendered views at desktop and mobile widths when a browser/preview tool is available (checking single-line buttons, focus rings via keyboard Tab, zero horizontal overflow, full-screen `svh` fit, alignment axes, shadows, code zeros, metadata tags, and hanging quotes).
3. Re-check any modified screen before finishing. Output only fixes or verified status — no made-up metrics or generic claims.
