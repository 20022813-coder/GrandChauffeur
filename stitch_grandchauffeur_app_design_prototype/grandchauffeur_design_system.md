---
name: "GrandChauffeur"
description: "Executive chauffeur and private transport design system anchored in deep navy (#0B1F3A), crisp white surfaces, and warm gold (#D6A83F) accents."
---

## Overview

GrandChauffeur is a commercial-grade executive chauffeur and private transport booking platform connecting discerning passengers with verified professional chauffeurs. The interface balances quiet authority with effortless clarity: deep navy anchors primary actions and navigation chrome, crisp white and cool light-grey cards organize trip itineraries and fare breakdowns, and warm gold highlights verified status, ratings, and key calls to action.

The visual style is **Corporate / Modern**: structured card-based hierarchy, generous breathing room, tabular numerals for fares and timestamps, and disciplined color restraint.

## Colors

The palette preserves GrandChauffeur's established navy and gold identity on a clean light-mode canvas.

- **Navy (`#0B1F3A`):** Primary brand surface for hero cards, primary buttons, and the bottom navigation bar.
- **Gold (`#D6A83F`):** Accent for verified badges, active navigation states, ratings, and counter-offer actions.
- **Light Surfaces:** Cool off-white page canvas (`#F8FAFC`) with pure white (`#FFFFFF`) elevated cards and subtle slate-grey (`#E1E2EA`) borders.

```yaml
colors:
  navy: "#0B1F3A"
  on-navy: "#FFFFFF"
  gold: "#D6A83F"
  on-gold: "#261A00"
  gold-container: "#FFEFD5"
  on-gold-container: "#402D00"
  success: "#166534"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  light:
    primary: "#0B1F3A"
    on-primary: "#FFFFFF"
    primary-container: "#ECF1FF"
    on-primary-container: "#071C36"
    secondary: "#D6A83F"
    on-secondary: "#261A00"
    secondary-container: "#FFEFD5"
    on-secondary-container: "#402D00"
    surface: "#F8FAFC"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F1F5F9"
    surface-container: "#E8EEF5"
    on-surface: "#0B1C30"
    on-surface-variant: "#505F76"
    outline: "#8292AA"
    outline-variant: "#E1E2EA"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFEDEA"
    on-error-container: "#410002"
```

## Typography

GrandChauffeur pairs **Instrument Sans** for crisp geometric headings with **Alata** for clean, legible body copy and **Spline Sans Mono** for booking references and licence numbers. All monetary values, distances, and timestamps use `tabular-nums` for vertical alignment.

```yaml
typography:
  display-lg:
    fontFamily: "Instrument Sans"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Instrument Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Instrument Sans"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Instrument Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.15px
  title-lg:
    fontFamily: "Instrument Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
  body-lg:
    fontFamily: "Alata"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
  body-md:
    fontFamily: "Alata"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
  body-sm:
    fontFamily: "Alata"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.25px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
```

## Layout & Spacing

Mobile-first single-column layout (`390px` viewport) with a persistent 56px top app bar, scrollable main content padded `16px` horizontally, and a fixed `64px` navy bottom navigation bar on top-level destination screens. Spacing follows a strict `4px` / `8px` grid.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 24px
  page-margin: 16px
```

## Elevation & Depth

Hierarchy relies on tonal contrast (`#F8FAFC` canvas vs `#FFFFFF` cards) paired with crisp `1px` `outline-variant` (`#E1E2EA`) borders and subtle ambient shadows (`0 2px 8px rgba(11, 31, 58, 0.04)`). Avoid heavy drop shadows or glassmorphic blurs.

## Shapes

Cards and primary containers use `16px` (`rounded-lg`) corners; buttons, inputs, and inner itinerary boxes use `12px` (`rounded-md`); status pills and filter chips use `9999px` (`rounded-full`).

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp and understated—interactive state changes settle in `120ms`, while tab switches and modal drawers enter over `220ms` with smooth deceleration.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone:** Courteous, composed, and exact—like an experienced concierge. Avoid slang, exclamation marks, or marketing buzzwords.
- **Capitalisation:** Title Case for screen titles and primary action buttons (`Book a Chauffeur`, `Submit Proposal`); Sentence case for descriptions, instructions, and timestamps.
- **Terminology:** Always use *Chauffeur* (or *Driver* in driver-facing views), *Journey* or *Trip*, *Proposal* (never "bid"), and *Booking Reference* (`#GC-XXXX`).
- **Numbers & Currency:** Use Australian Dollars (`A$485.00`) with `tabular-nums`, 24-hour or clear `08:30 AM` times, and `km` for distances.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
