---
name: "SOCIAL — Terracotta & Teal Editorial Social"
description: "A warm, minimalist gallery-inspired mobile-first design system for SOCIAL with full light and dark mode parity."
---

## Overview

SOCIAL is an original, mobile-first social media application designed for Android. Its visual identity rejects generic purple-pink gradients and cluttered chrome in favor of a warm, minimalist gallery aesthetic. Content—photography, short vertical videos, and authentic conversations—takes center stage on clean warm-paper light surfaces and deep charcoal-espresso dark surfaces, punctuated by Terracotta primary actions and crisp Teal secondary accents.

## Colors

The palette pairs **Warm Terracotta** (`#9B2F00` light / `#FFB59D` dark) as the primary interactive brand color with **Deep Teal** (`#006A61` light / `#6BD8CB` dark) for secondary highlights, active curation states, and live indicators. Both light and dark modes use warm-tinted neutrals so media feels framed like a physical gallery rather than floating on sterile white or pure `#000000`.

```yaml
colors:
  success: "#15803D"
  warning: "#B45309"
  verified: "#0284C7"
  light:
    primary: "#9B2F00"
    on-primary: "#FFFFFF"
    primary-container: "#C2410C"
    on-primary-container: "#FFECE7"
    secondary: "#006A61"
    on-secondary: "#FFFFFF"
    secondary-container: "#86F2E4"
    on-secondary-container: "#006F66"
    tertiary: "#0051AF"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#0069DE"
    on-tertiary-container: "#ECF0FF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFF8F6"
    on-background: "#261814"
    surface: "#FFF8F6"
    surface-dim: "#EED5CD"
    surface-bright: "#FFF8F6"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF1ED"
    surface-container: "#FFE9E3"
    surface-container-high: "#FCE3DB"
    surface-container-highest: "#F7DDD6"
    on-surface: "#261814"
    surface-variant: "#FFDBD0"
    on-surface-variant: "#59413A"
    outline: "#8D7168"
    outline-variant: "#E1BFB5"
    inverse-surface: "#3C2D28"
    inverse-on-surface: "#FFEDE8"
    inverse-primary: "#FFB59D"
  dark:
    primary: "#FFB59D"
    on-primary: "#5D1800"
    primary-container: "#C2410C"
    on-primary-container: "#FFECE7"
    secondary: "#6BD8CB"
    on-secondary: "#003732"
    secondary-container: "#29A195"
    on-secondary-container: "#001D1A"
    tertiary: "#ADC6FF"
    on-tertiary: "#002E69"
    tertiary-container: "#0069DE"
    on-tertiary-container: "#ECF0FF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#1D100C"
    on-background: "#F7DDD6"
    surface: "#1D100C"
    surface-dim: "#1D100C"
    surface-bright: "#463631"
    surface-container-lowest: "#170B08"
    surface-container-low: "#261814"
    surface-container: "#2A1C18"
    surface-container-high: "#352722"
    surface-container-highest: "#41312C"
    on-surface: "#F7DDD6"
    surface-variant: "#59413A"
    on-surface-variant: "#E1BFB5"
    outline: "#A88A81"
    outline-variant: "#59413A"
    inverse-surface: "#F7DDD6"
    inverse-on-surface: "#3C2D28"
    inverse-primary: "#AC3400"
```

## Typography

**Sora** brings geometric clarity and editorial character to display headings, usernames, and navigation headers. **Inter** handles feed captions, comments, messages, and settings with crisp legibility at small mobile sizes. **Fira Code** is reserved for analytics metrics, timestamps, and tabular counts. Material Symbols Outlined is used consistently across all icons.

```yaml
typography:
  display-lg:
    fontFamily: "Sora"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Sora"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-lg:
    fontFamily: "Sora"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.3px
  headline-md:
    fontFamily: "Sora"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.2px
  headline-sm:
    fontFamily: "Sora"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: -0.1px
  body-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "Fira Code"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

Designed mobile-first for a realistic 390px Android viewport, using a strict 4px/8px spacing grid. Content uses 16px horizontal page margins, 12px card gutters, and generous vertical rhythm between feed posts. Persistent top app bars (56px) and 5-tab bottom navigation bars (64px) anchor the core shell.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 16px
```

## Elevation & Depth

SOCIAL uses **flat tonal contrast** paired with subtle 1px `outline-variant` hairlines rather than heavy drop shadows. Surface hierarchy steps cleanly from `surface` to `surface-container-lowest` (elevated cards) and `surface-container-low` (grouped list sections). Modals, bottom sheets, and floating action controls use subtle ambient shadows and high-contrast scrims.

## Shapes

A **minimalist gallery** shape language balances crisp media framing with approachable interactive controls: 14px (`md`) for post cards and media containers, 8px (`DEFAULT`) for buttons and inputs, and 9999px (`full`) for avatars, story rings, and curation pills.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 14px
  lg: 18px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp, tactile, and responsive to touch gestures. Micro-interactions (like toggles, follow buttons, tab switches) resolve in 120ms, while bottom sheets and full-screen story/reel transitions decelerate smoothly over 240ms. All animations respect `prefers-reduced-motion` and animate only `transform` and `opacity`.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Warm, direct, and human—never robotic or promotional. Avoid buzzwords.
- **Capitalisation:** Sentence case for all buttons, headings, and settings labels; lowercase `@handles`.
- **Terminology:** Use "Posts", "Stories", "Short Videos", "Collections", and "Direct Messages" consistently.
- **Button labels:** Verb-led and outcome-focused ("Continue with Google", "Follow", "Save to collection", "Publish post").
- **Numbers & time:** Compact counts (`12.4K`, `1.2M`) and concise relative timestamps (`2m`, `4h`, `3d`) with `tabular-nums`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Avatar** → `@components/avatar.html` — `avatar-image`, `avatar-editable`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
