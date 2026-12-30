---
name: "AuraMix Obsidian & Gold"
description: "Dark-only audiophile PWA design system pairing deep obsidian surfaces (#0A0A0D / #121216) with brushed gold accents (#D4AF37 / #F59E0B), glassmorphic cards, and precision monospace DSP readouts."
---

## Overview

AuraMix is an offline-first audiophile music player and live DJ/DSP workstation. The interface evokes a nocturnal mastering studio: deep obsidian surfaces recede to let album artwork, 60fps golden frequency visualizers, and OReality 5-band EQ curves take center stage. Glassmorphic cards float cleanly over customizable ambient wallpapers, while tactile sliders, dual-deck crossfaders, and voice/motion controls stay thumb-reachable on mobile devices.

## Colors

The palette is anchored in deep obsidian blacks (`#0A0A0D` and `#121216`) and warm brushed gold (`#D4AF37` and `#F59E0B`). Gold is reserved for active playback states, primary actions, live visualizer peaks, and EQ/DSP engagement; neutral tonal steps handle structure and hierarchy without visual noise.

```yaml
colors:
  obsidian-black: "#0A0A0D"
  surface: "#121216"
  surface-container-low: "#121216"
  surface-container: "#1B1B1F"
  surface-container-high: "#25252B"
  surface-container-highest: "#303034"
  on-surface: "#F3EFF5"
  on-surface-variant: "#C8C5CB"
  primary: "#D4AF37"
  on-primary: "#241A00"
  primary-container: "#3C2F00"
  on-primary-container: "#FFE088"
  secondary: "#F59E0B"
  on-secondary: "#2A1700"
  secondary-container: "#472A00"
  on-secondary-container: "#FFDDB8"
  outline: "#5F5E63"
  outline-variant: "#303034"
  success: "#34D399"
  on-success: "#022C22"
  warning: "#F59E0B"
  on-warning: "#2A1700"
  error: "#FF5449"
  on-error: "#410002"
```

## Typography

**Playfair** brings editorial warmth to screen titles and featured mix headers, **Poppins** keeps track lists, navigation tabs, and settings crisp at small mobile sizes, and **Spline Sans Mono** locks all frequency bands (`60Hz`–`14kHz`), gain readouts (`+4.5 dB`), timecodes, and BPM counters to `tabular-nums` alignment.

```yaml
typography:
  display-lg:
    fontFamily: "Playfair"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Playfair"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Playfair"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "Poppins"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Poppins"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-md:
    fontFamily: "Poppins"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Poppins"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Poppins"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Poppins"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.2px
```

## Layout & Spacing

Mobile-first fluid layout (`390px` base, expanding cleanly to `768px` tablet and `1280px` desktop) built on a strict `4px`/`8px` grid. Persistent top search bar, scrollable main workspace, expandable bottom mini-player docked above the 4-tab bottom navigation (`Home`, `Playlists`, `DSP/EQ`, `Settings`), and a floating AI voice mic action.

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

Depth relies on **Glassmorphism** and **Tonal Layering** rather than heavy drop shadows. Cards over ambient wallpapers use translucent obsidian fills (`bg-surface-container/75`) with `backdrop-blur-md` and subtle `1px` `outline-variant` borders. Active gold controls emit a restrained warm halo without neon bloom.

## Shapes

Generous, tactile rounding balances precision hardware faders with modern mobile ergonomics.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 28px
  full: 9999px
```

## Motion & Micro-interaction

Interactions feel immediate like studio hardware. Button presses and EQ band adjustments snap within `100ms`, while the expandable mini-player and voice overlay decelerate smoothly over `240ms`. All animations respect `prefers-reduced-motion` and animate only `transform`, `opacity`, and color.

```yaml
motion:
  state-change:
    duration: 100ms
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

- **Tone:** Technical, warm, and direct — written for listeners who care about sound quality without jargon overload.
- **Capitalisation:** Title Case for navigation tabs, EQ/Reverb presets, and mood tags (`OReality Studio`, `Concert Hall`, `Chill`); Sentence case for helper copy and voice prompts.
- **Action Labels:** Verb-first (`Upload Audio`, `Create Playlist`, `Recalibrate Zero`, `Build APK`).
- **Numbers & Units:** Always use `tabular-nums` with explicit units (`60Hz`, `+4.5 dB`, `03:42`, `6.0s`, `124 BPM`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Searchbar** → `@components/searchbar.html` — `searchbar-standard`, `searchbar-with-suggestions`
- **Slider** → `@components/slider.html` — `slider-continuous`, `slider-discrete`, `slider-range`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Toggle** → `@components/toggle.html` — `toggle-standard`, `toggle-label`, `toggle-description`
