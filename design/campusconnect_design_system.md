---
name: "CampusConnect Design System"
description: "A clean, modern, light-mode design system for CampusConnect, a university event discovery and registration platform."
---

## Overview

CampusConnect is built for university students discovering workshops, hackathons, robotics demos, and open-source meetups across campus. The interface is crisp, approachable, and structured—combining a clean light slate canvas with an energetic Violet brand accent, clear typographic hierarchy, and generous 8px-grid breathing room.

The visual style is **Modern Minimalism**: high-legibility typography, subtle hairline borders over heavy drop shadows, and purposeful semantic color accents for registration states (Emerald Green for confirmed, Coral for full/warning).

## Colors

The palette preserves the core CampusConnect brand and semantic tokens on a light slate canvas (`#F8FAFC`), pairing Dark Navy (`#111827`) primary ink and Slate (`#475569`) secondary ink with Violet (`#6D5EF8`) for primary actions and active navigation.

- **Primary (`#6D5EF8`)**: Brand Violet used for primary CTAs, active filter chips, and active navigation indicators.
- **Background (`#F8FAFC`) & Surface (`#FFFFFF`)**: Light Slate page canvas with crisp white elevated cards and navigation bar.
- **Text (`#111827` / `#475569`)**: Dark Navy for headings and primary copy; Slate for metadata, dates, and secondary descriptions.
- **Success (`#10B981`)**: Emerald Green reserved for confirmed registration states, checkmarks, and "Registered" badges.
- **Danger/Warning (`#F97360`)**: Coral reserved for "Registration is full" alerts and low-capacity urgency indicators.

```yaml
colors:
  primary: "#6D5EF8"
  primary-hover: "#5543DF"
  primary-container: "#F3EEFF"
  on-primary-container: "#2600A1"
  on-primary: "#FFFFFF"
  background: "#F8FAFC"
  on-background: "#111827"
  surface: "#FFFFFF"
  on-surface: "#111827"
  surface-subtle: "#F1F5F9"
  on-surface-subtle: "#475569"
  text-primary: "#111827"
  text-secondary: "#475569"
  outline: "#CBD5E1"
  outline-variant: "#E2E8F0"
  success: "#10B981"
  on-success: "#054232"
  success-container: "#ECFDF5"
  on-success-container: "#065F46"
  danger: "#F97360"
  on-danger: "#651717"
  danger-container: "#FFF1EE"
  on-danger-container: "#9A2B1D"
  disabled-bg: "#E2E8F0"
  disabled-text: "#475569"
```

## Typography

CampusConnect uses **Alata** for geometric, friendly headlines and **Instrument Sans** for crisp, highly legible UI labels, event metadata, and body copy, paired with **Spline Sans Mono** for timestamps and seat counts where tabular precision helps.

```yaml
typography:
  display-lg:
    fontFamily: "Alata"
    fontSize: 40px
    fontWeight: 400
    lineHeight: 48px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Alata"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Alata"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 40px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Alata"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 32px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Instrument Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.25px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

The layout uses a centered **Fixed-Max-Width Container** (`max-w-7xl`, up to `1200px` content width) with responsive horizontal page padding (`16px` on mobile, `24px` on tablet, `32px` on desktop) and a strict **8px grid** (`8px`, `16px`, `24px`, `32px`, `48px`). Multi-column event grids use 3 columns on desktop (`lg:grid-cols-3`), 2 columns on tablet (`md:grid-cols-2`), and 1 column on mobile (`grid-cols-1`).

```yaml
spacing:
  gutter-xs: 8px
  gutter-sm: 16px
  gutter-md: 24px
  gutter-lg: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

CampusConnect relies on **Low-Contrast Outlines** and tonal surface separation rather than heavy shadows. Cards sit on `#FFFFFF` over the `#F8FAFC` background with a `1px` `#E2E8F0` (`outline-variant`) border and a subtle ambient hover shadow. Sticky top navigation uses a crisp `#FFFFFF` surface with a `1px` bottom border (`outline-variant`).

## Shapes

Corner radii follow a clean two-tier hierarchy: **12px (`rounded-md` / `12px`)** for event cards, confirmation panels, and containers, and **8px (`rounded` / `8px`)** for buttons, inputs, and interactive controls. Filter chips and status badges use full pill rounding (`9999px`).

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp and immediate. Button hovers, filter chip toggles, and card border highlights respond in `150ms` using `ease-out`, animating only color, opacity, and subtle `transform` without shifting layout geometry.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone**: Friendly, clear, and campus-authentic—concise event titles, scannable dates and halls, and direct action labels.
- **Capitalisation**: Title Case for event names, headings, and primary buttons (`View Details →`, `Register Now`, `Go to My Registrations`); Sentence case for descriptions and status messages.
- **Dates & Numbers**: Consistent short month format (`Apr 12, 2025` or `12 Nov`), `5:00 PM` time format, and explicit seat counts (`8 seats left`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Searchbar** → `@components/searchbar.html` — `searchbar-standard`, `searchbar-with-suggestions`
