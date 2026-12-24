---
name: "ReflexIELTS Studio"
description: "Authoritative, calm, high-contrast dark editorial studio for Computer-Delivered IELTS Academic 4-skills practice and C1–C2 active recall vocabulary."
---

## Overview

ReflexIELTS Studio is a focused, uncluttered Computer-Delivered IELTS Academic preparation environment designed for serious Vietnamese candidates targeting Band 7.5–8.5. Rejecting noisy edtech gamification, XP bars, and mascots, the interface adopts a **calm, high-contrast dark editorial** aesthetic inspired by academic journals, precision instruments, and distraction-free writing studios.

Every surface is calibrated for sustained reading and analytical focus: deep obsidian-slate canvases prevent text halation, crisp typographic hierarchy separates passage evidence from user input, and progressive disclosure keeps secondary diagnostics collapsed until requested.

## Colors

The palette pairs deep neutral slate surfaces with an authoritative cobalt-indigo primary (`#B0C6FF` / `#3B6FD4`), warm editorial amber (`#F5C451`) exclusively for ReflexVocab C1–C2 target vocabulary pills, and crisp emerald (`#4ADE80`) exclusively for verified usage and completion states. All text and interactive pairs meet WCAG AA (4.5:1+) contrast.

- **Primary:** High-legibility cobalt-blue for primary actions, active navigation states, and Band telemetry highlights.
- **Surfaces:** Tiered dark slate neutrals (`#0C0E14` → `#111319` → `#191B22` → `#1D1F26` → `#282A30`) creating calm spatial depth without pure `#000000`.
- **Semantic Accents:** Warm amber (`tier-amber`) marks Yellow-tier C1–C2 target vocabulary; emerald (`success`) confirms active recall usage in essays and completed items; coral (`error`) flags critical alerts or false/contradicted evidence.

```yaml
colors:
  primary: "#B0C6FF"
  on-primary: "#002D6E"
  primary-container: "#3B6FD4"
  on-primary-container: "#FAF9FF"
  secondary: "#B5C6F3"
  on-secondary: "#1E2F54"
  secondary-container: "#38486F"
  on-secondary-container: "#D9E2FF"
  tertiary: "#FFB784"
  on-tertiary: "#4F2500"
  tertiary-container: "#B35B00"
  on-tertiary-container: "#FFF8F6"
  error: "#FFB4AB"
  on-error: "#690005"
  error-container: "#93000A"
  on-error-container: "#FFDAD6"
  tier-amber: "#F5C451"
  on-tier-amber: "#261A00"
  tier-amber-container: "#3A2C0E"
  on-tier-amber-container: "#FDE49B"
  success: "#4ADE80"
  on-success: "#002910"
  success-container: "#103821"
  on-success-container: "#9EF6B8"
  background: "#111319"
  on-background: "#E2E2EB"
  surface: "#111319"
  surface-dim: "#0E1016"
  surface-bright: "#373940"
  surface-container-lowest: "#0C0E14"
  surface-container-low: "#191B22"
  surface-container: "#1D1F26"
  surface-container-high: "#282A30"
  surface-container-highest: "#33353B"
  on-surface: "#E2E2EB"
  surface-variant: "#434653"
  on-surface-variant: "#C3C6D5"
  outline: "#8D909E"
  outline-variant: "#353844"
  inverse-surface: "#E2E2EB"
  inverse-on-surface: "#2E3037"
  inverse-primary: "#1F5ABE"
```

## Typography

ReflexIELTS Studio uses an editorial serif-sans-mono triad hosted on Google Fonts:
- **Crimson Pro** (`headline`): Authoritative academic serif for Band scores, passage titles, and editorial headings.
- **Commissioner** (`body`): Clean humanist sans-serif with full Vietnamese diacritic clarity for UI controls, body copy, and reading passages.
- **Source Code Pro** (`mono`): Precision monospace with `tabular-nums` for countdown clocks, word/sentence telemetry, and paragraph evidence markers (`[A]`, `[B]`, `[C]`).

All icons and data visualizations use clean inline `<svg>` vector paths only. Do not load or use Material Symbols or external photographic image URLs.

```yaml
typography:
  display-lg:
    fontFamily: "Crimson Pro"
    fontSize: 48px
    fontWeight: 600
    lineHeight: 52px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Crimson Pro"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Crimson Pro"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "Crimson Pro"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.1px
  title-lg:
    fontFamily: "Commissioner"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Commissioner"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Commissioner"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Commissioner"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Commissioner"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

Desktop-first `1440px` workspace built on a **12-column grid** with a strict **4px/8px base rhythm**.
- **Command Dashboard:** Max-width `1360px` centered container with `32px` outer horizontal padding, `24px` section gaps, and `20px` card internal padding.
- **Split-Pane Workspaces (Reading & Writing):** True `50% / 50%` two-column CSS Grid separated by a `1px` `outline-variant` divider, giving each pane generous `28px–32px` internal breathing room and `max-w-prose` (`65ch`) line lengths for sustained reading and writing.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 32px
  page-margin: 32px
```

## Elevation & Depth

Hierarchy relies on **tonal surface layering** paired with subtle `1px` hairline borders (`outline-variant`), avoiding heavy drop shadows or glassmorphic blur:
- **Canvas:** `surface` (`#111319`)
- **Primary Cards & Panels:** `surface-container-low` (`#191B22`) with `1px` `outline-variant` border
- **Elevated Callouts & Floating Toolbars:** `surface-container-high` (`#282A30`) with `1px` `outline-variant` border
- **Recessed Inputs & Reading Wells:** `surface-container-lowest` (`#0C0E14`)

## Shapes

Crisp, architectural corner radii that feel like precision study instruments rather than playful consumer apps.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 10px
  lg: 12px
  xl: 16px
  full: 9999px
```

## Motion & Micro-interaction

Motion is restrained, immediate, and purely functional. State changes (hovering pills, selecting TRUE/FALSE/NOT GIVEN, toggling drawers) resolve in `120ms`. Panel transitions and jump-to-paragraph highlights settle smoothly without looping animations.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 140ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone:** Calm, academic, bilingual-native (Vietnamese UI chrome + authentic English IELTS Academic content). Zero gamification, zero hype, zero exclamation marks.
- **Capitalisation:** Sentence case for Vietnamese UI labels (`"Vào luyện ngay →"`, `"Nộp bài & Bật X-Ray"`); standard title/academic case for IELTS terms (`"TRUE / FALSE / NOT GIVEN"`, `"Academic Reading"`).
- **Numbers & Telemetry:** Always formatted with `tabular-nums` (`8.0`, `18:42`, `268 / 150 từ`, `34:10`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
