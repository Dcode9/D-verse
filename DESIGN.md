# Design System: D’Verse

## 1. Visual Theme & Atmosphere

D’Verse is Dhairya Shah’s personal creative software ecosystem hub (`d-verse.in`), connecting nine live web applications under one shared Google sign-in session.

- **Atmosphere:** Editorial obsidian studio. Dark, tactile, calm, and legible, with warm charcoal surfaces rather than pure black and a single warm amber optical signal rather than purple-blue neon gradients.
- **Design Dials:** Density 5 (Daily App Balanced), Variance 7 (Offset Asymmetric), Motion 4 (Restrained, hardware-accelerated micro-interactions).
- **Guiding Philosophy:** Show the real apps, real brand marks, and live WebGL optical refraction specimen without decorative chrome, invented metrics, or generic 3-column card grids.

## 2. Color Palette & Roles (OKLCH)

All colors are declared as OKLCH custom properties in `tokens.css` (`:root`) and tinted toward anchor hue `72°` (warm optical amber). Zero literal color values exist outside `:root`.

- **Obsidian Paper** (`--color-paper`: `oklch(13% 0.008 72)`, approx. `#161412`) — Primary page canvas. Never pure `#000000`.
- **Studio Well** (`--color-paper-2`: `oklch(17% 0.009 72)`, approx. `#201d19`) — Tinted secondary section bands, featured app containers, and drawer surfaces.
- **Raised Slate** (`--color-paper-3`: `oklch(21% 0.010 72)`, approx. `#2a2621`) — Interactive hover wells, icon housings, and modal interiors.
- **Warm Chalk Ink** (`--color-ink`: `oklch(94% 0.008 72)`, approx. `#f2ede6`) — Primary headings and body copy (>14:1 contrast on Obsidian Paper).
- **Muted Stone** (`--color-muted`: `oklch(72% 0.010 72)`, approx. `#aba397`) — Secondary descriptions, metadata, and helper copy (>6.5:1 contrast on Obsidian Paper).
- **Hairline Rule** (`--color-rule`: `oklch(28% 0.010 72)`, approx. `#3c3730`) — 1px structural dividers and directory row separators.
- **Field Border** (`--color-rule-strong`: `oklch(46% 0.012 72)`, approx. `#686054`) — Form input borders and outlined secondary controls (>=3:1 non-text contrast).
- **Optical Amber** (`--color-accent`: `oklch(75% 0.145 72)`, approx. `#e0a43b`) — Single accent color (saturation <80%, <5% viewport footprint) for primary actions, active indicators, and the focal node in the auth architecture schematic.
- **Amber Hover** (`--color-accent-hover`: `oklch(80% 0.145 72)`) — High-contrast hover step for primary actions.
- **Amber Ink** (`--color-accent-ink`: `oklch(14% 0.010 72)`) — Paired dark ink for text on Optical Amber fills (>9:1 contrast).
- **Focus Ring** (`--color-focus`: `oklch(78% 0.185 72)`) — Instant 2px `:focus-visible` outline with 2px offset.
- **Danger Vermilion** (`--color-danger`: `oklch(68% 0.16 25)`) — Destructive / sign-out text and inline error states (>45° from accent hue).

## 3. Typography Rules

Three families maximum, each with a single strict role, loaded with `display=swap`:

- **Display (`--font-display`):** `Instrument Serif`, Georgia, serif (weight `400`). Used for the wordmark, hero `<h1>`, and section `<h2>` headings. Tight tracking (`-0.02em`), line-height `1.04` to `1.12`, `text-wrap: balance`, `overflow-wrap: break-word`. Never italicize a single word inside a roman heading.
- **Body & UI (`--font-body`):** `Geist`, system-ui, sans-serif (weights `400` and `500`). Base size `1rem` (16px), `line-height: 1.55`, prose measure capped at `65ch`, `text-wrap: pretty`. All labels, nav links, tags, and buttons use sentence case and zero letter-spacing tracking.
- **Monospace (`--font-mono`):** `Geist Mono`, ui-monospace, monospace (weight `400`). Outlier role strictly reserved for subdomain URLs (`tunes.d-verse.in`) and live Optics Lab numeric readouts with `font-variant-numeric: tabular-nums`. Never used as a decorative label font.

## 4. Layout & Surface Ladder

- **Container Containment:** Capped at `1360px` (`--container-max`) and centered; gutters grow gracefully up to `1920px` while column counts and text measures hold steady.
- **Overflow Safety:** `overflow-x: clip` on both `html` and `body` (never `overflow-x: hidden`, never `width: 100vw`). Every image-bearing CSS Grid track uses `minmax(0, 1fr)`.
- **Asymmetric Composition (Zero 3-Equal-Card Clichés):**
  - **Hero:** Left-aligned asymmetric split (`1.1fr 0.9fr`), sized to `min-height: calc(100svh - var(--nav-height))` so the headline, single-sentence summary, primary action, and live WebGL2 optical glass lens all sit comfortably above the fold at `1280×800`.
  - **Featured Studio Apps:** Asymmetric `1.35fr 1fr` editorial showcase pairing **D’Tunes** (wide flagship tile) with **D’Ai** and **D’Quest** stacked cleanly beside it.
  - **Complete Ecosystem Directory:** Full-width architectural directory rows separated by 1px hairline rules for **D’Apps**, **D’Films**, **MathLab**, **ScienceLab**, **WebBoard**, and **D’Games**.
  - **Shared Session Architecture:** Restrained 5-node orthogonal SVG schematic explaining the real `d-verse.in` + `auth-bridge.html` + Supabase Google OAuth handoff.
- **Responsive Collapse:** Clean single-column collapse below `768px`, tested down to `320px` with zero horizontal overflow, 16px mobile input font size, and `44×44px` minimum touch targets.

## 5. Component Stylings

- **Primary Button:** Single filled Optical Amber action per view (`--color-accent` fill, `--color-accent-ink` label, `44px` minimum height, `white-space: nowrap`, no outer glow).
- **Secondary & Quiet Controls:** Outlined (`1px solid var(--color-rule-strong)`) or tinted well (`--color-paper-2`) buttons that never compete visually with the primary action.
- **Dialogs & Drawers:** Native accessible focus management, `overscroll-behavior: contain`, Escape-to-close, visible `<label>` above every form control, inline helper/error slots with `min-height: 1lh`.
- **Icons:** Consistent `1.5px` stroke inline SVGs using `currentColor` with `aria-hidden="true"` on decorative icons and real local brand assets (`DTunes.svg`, `D-Quest.svg`, `D_Ai_Logo.ico`, `assets/D'Films Logo.png`) with explicit `width` and `height`.

## 6. Motion & Interaction

- **Hardware-Accelerated Only:** Transitions name explicit properties (`transform`, `opacity`, `background-color`, `border-color`, `color`). Never `transition: all`; never animate `width`, `height`, `top`, or `left`.
- **Tactile Press & Hover Gating:** Active controls press to `scale(0.96)` over `120ms` (`--dur-micro`) with `--ease-out` (excluding `:disabled`). Hover styles are gated inside `@media (hover: hover)` so touch taps never stick.
- **Instant Focus Rings:** `:focus-visible` appears at `0ms` with no transition delay.
- **Scroll Choreography & Progressive Enhancement:** Subtle top scroll-progress hairline driven by passive `requestAnimationFrame` scroll listener, plus `.js`-scoped entrance reveals so 100% of content renders visibly even with JavaScript disabled.
- **Reduced Motion:** `@media (prefers-reduced-motion: reduce)` halts WebGL animation frames, collapses transitions, and shows all content in its settled state immediately.

## 7. Anti-Patterns (Strictly Enforced)

- No pure `#000000` or `#ffffff` surfaces outside calibrated tokens
- No purple-to-blue gradients, cyan-on-dark glows, or neon drop shadows
- No `Inter`, `Roboto`, `Poppins`, `Space Grotesk`, or generic system display fonts
- No eyebrows, tracked all-caps labels, or decorative status dots
- No emojis as UI icons (removed sparkle emoji from Dream a Portal)
- No invented metrics, user counts, testimonials, or fake logo walls
- No 3-equal-column icon-above-heading card grids or nested cards
- No stock photo hotlinks (replaced external Unsplash backdrop with local `assets/D'Verse_BG.png`)
