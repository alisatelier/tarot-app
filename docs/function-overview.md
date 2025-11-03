# 🔮 Function Overview

This document summarizes the key modules, files, and exported functions that power the **Tarot Reading Application** — a Next.js + PixiJS + Matter.js experience built for interactive, physics-driven tarot spreads.

---

## 🧭 Global Layout & Styles (`src/app`)

### `layout.tsx`
- Loads global fonts and shared styles.
- Wraps every page in the core HTML scaffold.

### `globals.css`
- Defines brand color variables and reusable classes.
- Establishes card panel styling and helper utilities for consistent app theming.

### `page.tsx`
- Currently the default Next.js welcome screen; can be repurposed for landing content.

### `tarot/page.tsx`
- **Primary entrypoint** for the tarot experience.  
- Renders the **spread selector toolbar** and **lazily loads** the interactive canvas, deferring heavy graphic initialization until needed.

---

## 🃏 Core Tarot Workspace (`src/app/components/tarot`)

### `TarotCanvas.tsx`
- Mounts the **PIXI canvas** and initializes **Matter.js physics**.
- Loads deck textures and background assets.
- Exposes user controls: color theme switcher and “Pull Spread” button.
- Internal helpers:
  - `coverSpriteTo`: ensures background art fully covers the viewport.
  - `preloadBackgrounds`: caches deck table images.
  - `dealToSpread`: triggers animation pipeline for new card pulls.

### `useTarotStore.ts`
- Creates a **Zustand-like shared store** for tarot state:
  - Spread choice  
  - Intention and relationship name  
  - List of all card IDs for shuffling

### `index.ts`
- Re-exports common tarot utilities for simplified imports.

---

## 🎴 Motion & Dealing (`animations`)

### `cardTween.ts`
- `tweenCardToTarget(target, options)`  
  Moves a card’s physics body toward a target with easing and fade-in effects.
- Exports:
  - `Target`
  - `TweenOptions`

### `dealToSpread.ts`
- Orchestrates the **entire “deal” sequence**:
  - `drawGradientBg`: fades in a gradient background.
  - `dealToSpread`: clears old cards, performs deterministic shuffle, spawns PIXI sprites and labels, animates motion, and locks final positions.
  - `repositionLabels`: realigns captions on window resize.

---

## 📐 Layout & Responsiveness (`layouts` and `interfaces`)

### `layouts/SelectorBar.tsx`
- Renders the **spread and intention toolbar**.
- Displays resolved preview text.
- Wires dropdown selections to global state.

### `layouts/horoscope.ts`
- Computes **12-slot horoscope layouts**.
- Automatically adjusts between:
  - Two-row desktop grid
  - Four-row mobile grid

### Profile Interfaces
- `profile.mobile.ts`  
- `profile.tablet.ts`  
- `profile.desktop.ts`  
  > Define screen-size profiles for scale and zoom behavior per device type.

### `profile.util.ts`
- `makeProfile(profileConfig)`  
  Adds shared logic like “fit zoomed card to screen” and retrieves slot layouts.

### `profile.registry.ts`
- `pickProfile(width)`  
  Returns the appropriate interface profile for the current screen size.

### `interfaces/types.ts`
- Defines `TarotInterfaceProfile`.
- Exports `fitScaleToScreen` helper to ensure zoomed cards have comfortable margins.

### `interfaces/ResponsiveSizing.ts`
- Provides utilities to:
  - Pre-scale cards to width.
  - Compute a base scale.
  - Reapply scale when the viewport changes.

### `interfaces/deal.spawn.ts`
- `computeSpawnPoint()`  
  Determines where new cards animate in from (off-screen origin).

### `interfaces/layout.overrides.ts`
- `applyLayoutOverrides()`  
  Enables layout adjustments for specific spreads or devices (e.g., tweak rows or remap horoscope positions).

---

## 💫 Intention Selection (`intention`)

### `dropDownIntention.tsx`
- Renders categorized dropdown with optional “Write My Own Intention” area.
- Prompts for name input when preset wording requires it.

### `flattenIntentions.ts`
- `flattenIntentions(categories, replacements)`  
  Converts nested intention data into a flat list for UI display and persistence.

### `useIntentionStore.ts`
- `makeIntentionStore()`  
  Creates a mini persistent store that remembers custom vs preset intention choices.

### `useResolvedIntention.ts`
- `useResolvedIntention()`  
  Always returns the **final intention text** — either user-written or preset.

---

## 🧩 Interaction Utilities (`utils`)

### `CardInteractions.ts`
Encapsulates card behavior:
- `handleCardClick`: toggles flip/zoom modes.
- `hideOtherCards`, `showAllCards`: control visibility.
- `zoomToCard`, `unzoomCurrent`: handle zoom in/out.
- `flipEntity`: animates card flip with consistent scaling.

### `LabelPositioning.ts`
Manages label behavior:
- `setSpawnPoint`, `positionLabel`, `positionAllLabels`, `clearLockedPositions`.
- `forceRecalculateLabel`: updates individual labels.
- `shouldUseSideLabels`: decides side vs bottom text placement.

### `background.ts`
- `bgPath(width, height, colorway)`  
  Returns correct background image path (pink/grey, portrait/landscape).

### `cardPicking.ts`
- `pickCardsDeterministic(seed)`  
  Seeded shuffle returning card IDs + reversed flags.
- `getSeedFromUrl(url)`  
  Allows reproducible readings via shared links.

### `types.ts`
- Defines the shared `SpriteEntity` structure linking PIXI sprites with physics bodies and state.

---

## 📚 Data & Persistence (`lib`)

### `cards.ts`
- Holds catalog of deck cards.
- `frontSrcFor()` and `backSrcFor()` resolve artwork paths by colorway.

### `rng.ts`
- Provides deterministic random generation:
  - `mulberry32(seed)`
  - `hashSeed(string)`  
  Used for repeatable shuffle and seed sharing.

### `persistence.ts`
- Defines `SavedReading` structure.
- `saveReading(reading)`  
  Stores recent readings in local storage for history.

### `spreads.ts`
- Collection of spread utilities:
  - `substituteVars()`
  - `needsRelationshipName()`
  - `getSlotsForProfile()`
  - `getSpreadById()`
  - `getIntentionById()`
  - `getPathsForIntention()`
- Includes:
  - `currentSeasonIndex`, `horoscopeSpreadDef`
  - Dynamic spreads like `pathAVsBSpreadDef` and `thisOrThatSpreadDef`

### `questionDropDown.ts`
- Defines `SPREADS`, a master data structure of:
  - Spread definitions (slot layouts)
  - Preset intention prompts grouped by theme

### `question.ts`
- Re-exports spread helpers.
- Adds:
  - `listCategoriesForSpread()`
  - `resolveIntentionLabel()`
  - Provides readable text for UI and save routines.

---

## 🧱 Technology Stack
- **Framework:** Next.js (App Router)  
- **Rendering:** PixiJS v7+  
- **Physics:** Matter.js  
- **State:** Custom lightweight store (`useTarotStore`, `useIntentionStore`)  
- **Persistence:** Local Storage + deterministic RNG (`mulberry32`)  
- **Language:** TypeScript  

---

> **Maintainer:** A. K. Bird  
> **Project:** *The Spirit Atelier — Interactive Tarot Experience*  
> **Version:** `v1.0.0-alpha`  
> **License:** Proprietary / Private

---
