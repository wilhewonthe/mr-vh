---
name: MRVH Ventures — RAM Vault
description: Sovereign zero-disk-plaintext secrets engineering and dark-ops cryptographic telemetry interface
colors:
  bg-obsidian: "#07090e"
  bg-chamber: "#0c1018"
  bg-panel: "#111722"
  bg-elevated: "#161f2e"
  border-line: "#1f2c40"
  border-bright: "#2c405e"
  bone: "#eef4fa"
  text-secondary: "#9cb2c9"
  text-dim: "#7992ad"
  cipher-green: "#10b981"
  redact-crimson: "#f43f5e"
  sovereign-gold: "#e5b842"
  cyber-cyan: "#00d8ec"
typography:
  display:
    fontFamily: "Ethnocentric, Nasalization, sans-serif"
    fontSize: "clamp(2.1rem, 3.6vw, 3.35rem)"
    fontWeight: 700
    lineHeight: 1.32
    letterSpacing: "-0.02em"
  headline:
    fontFamily: "Ethnocentric, Nasalization, sans-serif"
    fontSize: "clamp(1.65rem, 2.8vw, 2.4rem)"
    fontWeight: 700
    lineHeight: 1.32
    letterSpacing: "-0.02em"
  title:
    fontFamily: "Nasalization, sans-serif"
    fontSize: "1.2rem"
    fontWeight: 700
    lineHeight: 1.35
    letterSpacing: "0.02em"
  body:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace"
    fontSize: "0.8rem"
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: "0.03em"
rounded:
  sm: "6px"
  md: "10px"
  lg: "14px"
  pill: "999px"
spacing:
  xs: "8px"
  sm: "12px"
  md: "16px"
  lg: "28px"
  xl: "44px"
  section: "72px"
components:
  button-primary-gold:
    backgroundColor: "{colors.sovereign-gold}"
    textColor: "{colors.bg-obsidian}"
    typography: "{typography.title}"
    rounded: "{rounded.md}"
    padding: "14px 20px"
  button-primary-gold-hover:
    backgroundColor: "{colors.bone}"
    textColor: "{colors.bg-obsidian}"
  button-secondary-cipher:
    backgroundColor: "{colors.bg-elevated}"
    textColor: "{colors.cipher-green}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "14px 18px"
  button-secondary-cipher-hover:
    backgroundColor: "{colors.cipher-green}"
    textColor: "{colors.bg-obsidian}"
  tui-action-btn:
    backgroundColor: "{colors.bg-elevated}"
    textColor: "{colors.bone}"
    typography: "{typography.label}"
    rounded: "8px"
    padding: "8px 12px"
---

# Design System: MRVH Ventures — RAM Vault

## Overview

**Creative North Star: "The Volatile Cipher Chamber"**

The visual system dramatizes the physical erasure of disk plaintext into locked, volatile RAM (`RLIMIT_CORE = (0, 0)`). Rather than borrowing SaaS marketing tropes—floating glass cards, decorative neon blobs, or ornamental gradients—every surface behaves like a hardened Linux/macOS cryptographic terminal and forensic inspection deck. Deep obsidian grounds absorb ambient glare while high-contrast semantic signals (cipher green, redact crimson, sovereign gold, and cyber cyan) communicate live encryption state, threat posture, and commercial licensing clarity.

Typography pairs aggressive, wide-stance self-hosted sci-fi display lettering (`Ethnocentric` and `Nasalization`) with tabular monospace readouts for cryptographic primitives, SHA-256 clipboard countdown timers, and Python source inspection. Interactive components prove product claims directly in the DOM rather than describing them abstractly.

**Key Characteristics:**
- **Zero-Ornament Tonal Layering:** Depth is established through four stepped obsidian-to-slate chamber surfaces (`#07090e` → `#161f2e`) and crisp `1px` structural borders (`#1f2c40` / `#2c405e`), never blurred drop-shadow halos.
- **Semantic Signal Discipline:** Every accent hue maps to a specific operational meaning—verified RAM encryption (`#10b981`), disk plaintext exposure or redaction (`#f43f5e`), commercial sovereign ownership (`#e5b842`), and interactive terminal inspection (`#00d8ec`).
- **Live Proof Over Marketing Claims:** First-viewport real estate is shared between the commercial thesis and an interactive TUI state machine with working 20-second SHA-256 clipboard wipe timers and inspectable Python source.
- **Standalone Section Headings:** Section headings command attention through `Ethnocentric` scale and weight alone, without eyebrow kickers or decorative side-stripes.

## Colors

The palette pairs a four-step dark obsidian structural ramp with four high-contrast semantic signal accents.

### Primary
- **Cipher Phosphor Green** (`#10b981`): Signals verified in-RAM decryption, active `RLIMIT_CORE = (0, 0)` kernel lockouts, passing pytest assertions, and primary TUI status indicators.
- **Sovereign Bullion Gold** (`#e5b842`): Reserved for commercial conversion actions, the Black Friday Lifetime Deal highlight (`$19.00`), and revealed-secret states inside the TUI simulator.

### Secondary
- **Abliterated Redact Crimson** (`#f43f5e`): Signals plaintext `.env` disk leaks, forensic audit failures, and strikethrough legacy pricing (`$39.99` / `$6.99/mo`).

### Tertiary
- **Cyber Pipe Cyan** (`#00d8ec`): Highlights inline code primitives (`age`, `ChaCha20-Poly1305`), interactive links, TUI table column headers, and active hover borders.

### Neutral
- **Obsidian Void** (`#07090e`): Root document background, terminal log wells, and text selection foreground.
- **Vault Chamber** (`#0c1018`): Primary container surface for the TUI simulator, forensic matrix wrapper, pipeline inspector, and pricing slabs.
- **Panel Slate** (`#111722`): Secondary elevated bar for terminal titlebars, table headers, and inline code badges.
- **Elevated Control** (`#161f2e`): Interactive button rests, category pills, and progress tracks.
- **Structural Line & Bright Border** (`#1f2c40` / `#2c405e`): Crisp `1px` hairlines separating chambers, table rows, and interactive controls.
- **Cryo Bone, Secondary Slate & Dim Steel** (`#eef4fa` / `#9cb2c9` / `#7992ad`): Primary display/body copy, supporting technical prose (≥4.5:1 contrast), and muted metadata.

### Named Rules
**The Semantic Signal Rule.** Accent colors never appear as arbitrary background washes; green always means verified/encrypted, crimson always means exposed/abliterated, gold always means commercial ownership or live secret reveal, and cyan always means inspectable code or interactive focus.

**The Tinted Secondary Rule.** Secondary (`#9cb2c9`) and dim (`#7992ad`) text tokens are cool blue-tinted steel derived from the obsidian-slate hue angle, never dead neutral gray.

## Typography

**Display Font:** `Ethnocentric` (with `Nasalization`, `sans-serif` fallback)
**Body Font:** System UI Sans (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, sans-serif`)
**Label/Mono Font:** System Tabular Mono (`ui-monospace, "Cascadia Code", "Source Code Pro", Menlo, Consolas, monospace`)

**Character:** Wide, architectural sci-fi display lettering (`Ethnocentric` for primary headlines, `Nasalization` for sub-headers and tier titles) anchors the MRVH Ventures engineering identity, while system sans keeps 65–68ch technical prose effortlessly scannable and tabular monospace renders live cryptographic telemetry.

### Hierarchy
- **Display** (`700`, `clamp(2.1rem, 3.6vw, 3.35rem)`, `line-height: 1.32`, `letter-spacing: -0.02em`): Hero headline and classified intro centerpiece.
- **Headline** (`700`, `clamp(1.65rem, 2.8vw, 2.4rem)`, `line-height: 1.32`, `letter-spacing: -0.02em`): Major section headings (`<h2>`).
- **Title** (`700`, `0.88rem–1.25rem`, `line-height: 1.35`): Pricing tier titles, pipeline defense layer titles, and primary CTA buttons (`Nasalization`).
- **Body** (`400`, `1rem–1.06rem`, `line-height: 1.6`, max measure `66ch–68ch`): Technical narrative and forensic descriptions.
- **Label / Telemetry** (`600–700`, `0.72rem–0.85rem`, `font-variant-numeric: tabular-nums`): Terminal rows, status chips, countdown timers, and Python code inspection.

### Named Rules
**The No-Kicker Rule.** Section headings in `Ethnocentric` stand on their own authority without small uppercase eyebrow labels above them.

**The Tabular Telemetry Rule.** The root document enforces `font-variant-numeric: tabular-nums` so countdown timers (`20.0s` → `0.0s`), pricing comparisons, and byte counts never jitter horizontally.

## Layout

The page uses a centered container (`max-width: 1320px`, horizontal padding `28px` on desktop, `18px` on mobile) divided into vertical sections (`padding: 72px 0`) separated by `1px solid #1f2c40` structural hairlines:

- **First Viewport Asymmetric Stage:** Two-column grid (`grid-template-columns: 1.05fr 1.15fr`, `gap: 44px`) pairing the commercial pitch and two-column offer grid (`1fr 1fr`, `gap: 16px`) on the left with the live interactive TUI simulator on the right.
- **Forensic Threat Matrix:** Full-width horizontal scroll container (`min-width: 760px` table inside `.matrix-scroll`) comparing 5 security vectors across 4 architectures.
- **Cryptographic Pipeline Inspector:** Asymmetric two-column master-detail layout (`grid-template-columns: 0.95fr 1.25fr`, `gap: 32px`) with vertical tab buttons on the left and a live Python source stage on the right.
- **Black Friday Pricing & Checkout:** Three-column equal-height pricing grid (`repeat(3, 1fr)`, `gap: 24px`) above a two-column instant checkout and CLI verification console (`1.1fr 0.9fr`, `gap: 28px`).
- **Responsive Breakpoints:** At `≤1024px`, multi-column stages collapse cleanly to `1fr`. At `≤640px`, the hero offer grid and TUI inline drawer stack to `1fr`, and non-essential TUI table columns (`Category`) hide to preserve zero horizontal overflow.

## Elevation & Depth

This system uses **zero drop shadows**. Depth is conveyed strictly through tonal surface layering (`#07090e` void → `#0c1018` chamber → `#111722` panel → `#161f2e` control) and `1px` structural borders (`#1f2c40` default, `#2c405e` emphasized, or semantic `#10b981` / `#e5b842` for active/featured states). The only atmospheric blur is the functional `backdrop-filter: blur(12px)` on the sticky top masthead (`rgba(7, 9, 14, 0.92)`).

### Named Rules
**The Single-Channel Elevation Rule.** Every container declares its boundary once via a `1px` border and tonal background step—never combining borders with blurred drop shadows or neon glow halos.

## Shapes

- **Chambers & Primary Stages (`14px` radius):** Used on `.shh-stage`, `.tui-simulator-shell`, `.matrix-scroll`, `.pipeline-code-stage`, `.pricing-slab`, and `.checkout-console`.
- **Interactive Controls & Sub-Panels (`10px–12px` radius):** Used on primary/secondary CTA buttons, `.offer-tier`, `.pipeline-step-btn`, and `.install-cmd-box`.
- **Terminal Inner Wells & Inputs (`6px–8px` radius):** Used on `.tui-posture-header`, `.tui-console-log`, `.tui-action-btn`, `.tui-input`, and navigation links.
- **Telemetry & Offer Pills (`999px` radius):** Used strictly on compact status badges (`.telemetry-chip`, `.offer-tag`, `.bf-pill`, `.tui-ram-badge`).
- **Kinetic Shutter Geometry:** The full-viewport "SHHHHH! SECRET!" intro overlay parts horizontally on dismissal using `clip-path: inset(0 0 0 0)` → `clip-path: inset(50% 0 50% 0)` paired with exponential ease-out (`cubic-bezier(0.16, 1, 0.3, 1)`).

## Components

### Buttons
- **Shape:** Rounded rectangular controls (`10px` radius on primary/secondary CTAs, `8px` on TUI actions, `6px` on masthead utilities).
- **Primary (`btn-primary-gold`):** Sovereign Gold background (`#e5b842`), Obsidian text (`#07090e`), `Nasalization` `0.92rem`, `14px 20px` padding.
- **Hover / Focus:** Primary buttons shift background to Cryo Bone (`#eef4fa`) and lift `transform: translateY(-2px)` over `0.2s cubic-bezier(0.16, 1, 0.3, 1)`. Keyboard focus applies `outline: 2px solid #10b981; outline-offset: 3px`.
- **Secondary (`btn-secondary-cipher`):** Elevated Slate background (`#161f2e`), Cipher Green text and `1px` border (`#10b981`), monospace `0.86rem`, inverting to `#10b981` background with `#07090e` text on hover.

### Chips
- **Style:** Pill radius (`999px`), monospace `0.72rem–0.78rem`, `6px 12px` padding on `.telemetry-chip` (`#111722` background, `1px solid #2c405e` border, `#eef4fa` text) with an `8px` `#10b981` status dot.
- **State:** Commercial offer tags (`.offer-tag`) use solid `#e5b842` fill with `#07090e` bold text; TUI category pills (`.cat-pill`) use `4px` radius on `#161f2e` with `#e5b842` text.

### Cards / Containers
- **Corner Style:** `14px` on major chambers (`.pricing-slab`, `.tui-simulator-shell`), `12px` on `.offer-tier` and `.pipeline-step-btn`.
- **Background:** `#0c1018` (`--bg-chamber`), with featured lifetime slabs receiving a subtle top-down gold tint (`linear-gradient(180deg, rgba(229, 184, 66, 0.08) 0%, #0c1018 45%)`).
- **Shadow Strategy:** None; strictly `1px` borders.
- **Border:** `1px solid #1f2c40` default, `1px solid #2c405e` on interactive chambers, `1px solid #e5b842` on featured lifetime tiers, `1px solid #10b981` on active pipeline tabs.
- **Internal Padding:** `28px 24px` on pricing slabs, `20px` on TUI body (`14px` on mobile), `18px` on hero offer tiers.

### Inputs / Fields
- **Style:** `#111722` background, `1px solid #1f2c40` border, `#eef4fa` monospace `0.8rem` text, `8px 10px` padding, `6px` border radius (`.tui-input`).
- **Focus:** `2px solid #10b981` outline with `3px` offset and `#10b981` caret.

### Navigation
- **Style:** Sticky `.masthead` (`top: 0`, `z-index: 100`, `padding: 14px 28px`, `rgba(7, 9, 14, 0.92)` with `backdrop-filter: blur(12px)` and `1px solid #1f2c40` bottom border). Brand badge uses `Ethnocentric` `0.78rem` in `#10b981` inside a `#161f2e` box; navigation links use monospace `0.82rem` in `#9cb2c9` shifting to `#eef4fa` on `#161f2e` hover, paired with the crimson intro-replay trigger and gold Black Friday CTA button.

### Live RAM Vault TUI Simulator & "Shhhhh! Secret!" Overlay (Signature Components)
- **"Shhhhh! Secret!" Abliterated Intro Overlay (`.shh-intro-overlay`):** Full-viewport modal stage (`z-index: 2000`) featuring a custom geometric SVG cipher lock crest, `Ethnocentric` headline, and three `.env-leak-row` items where crimson plaintext (`#f43f5e`) is physically swept over by green ciphertext (`translateX(-101%)` → `translateX(0)`) before parting via horizontal `clip-path` shutter. Replayable anytime from the header or dismissed via `[ESC]`.
- **Interactive TUI Simulator (`.tui-simulator-shell`):** Self-contained terminal window with macOS/Linux window dots, posture header (`RLIMIT_CORE: LOCKED (0, 0)`), selectable key rows, inline secret rotation drawer, live 20-second SHA-256 clipboard countdown bar (`.ttl-wipe-bar`), and live stdout console log.

## Do's and Don'ts

### Do:
- **Do** use the four-step obsidian-slate ramp (`#07090e`, `#0c1018`, `#111722`, `#161f2e`) and `1px` borders (`#1f2c40` / `#2c405e`) to separate functional regions without drop shadows.
- **Do** set primary section and hero headlines in `Ethnocentric` (`line-height: 1.32`, `letter-spacing: -0.02em`) and all cryptographic telemetry, prices, and timers in tabular monospace.
- **Do** theme browser surfaces explicitly: `#10b981` text selection background with `#07090e` text, `#10b981` focus rings (`2px solid`, `3px` offset), and thin dark scrollbars (`#2c405e` thumb on `#07090e` track).
- **Do** back every security claim with inspectable primitives (`RLIMIT_CORE = (0, 0)`, `age -d`, `ChaCha20-Poly1305`, SHA-256 clipboard digest check).

### Don't:
- **Don't** place small uppercase eyebrow kickers or numbered labels above `Ethnocentric` headings.
- **Don't** nest cards inside cards; keep pricing tiers and TUI sub-wells as flat structural compartments separated by hairlines.
- **Don't** apply gradient text, neon `box-shadow` halos, or thick colored `border-left` stripes on callouts or code blocks.
- **Don't** use neutral grays (`#888`, `#aaa`) for secondary text on dark obsidian surfaces; always use the cool steel ramp (`#9cb2c9`, `#7992ad`).
