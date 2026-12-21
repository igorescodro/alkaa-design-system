# Kuvio — Alkaa Design System Specification

> **Version**: 1.5 (Draft) · **Product**: Alkaa (Android · iOS · Desktop via Kotlin & Compose Multiplatform)  
> **Etymology**: *Kuvio* (Finnish for *"pattern"*, *"figure"*, or *"design"*) pairs with *Alkaa* (*"to begin"*).

---

## 0. Design Principles

1. **Calm at a Glance** — Surface what matters immediately (*Today*, category counts, upcoming deadlines) without clutter, dashboards, or visual noise.
2. **Concentric Craft** — Nested surfaces follow deterministic concentric corner radii, soft specular edge highlights, and tactile spring feedback inspired by iOS 26/27 Liquid Glass.
3. **Adaptive by Default** — One unified token and component system scales fluidly across **Compact** (phones), **Medium** (foldables & portrait tablets), and **Expanded** (landscape tablets & desktop) using `WindowSizeClass`.
4. **Private & Local-First** — Every interaction reflects Alkaa's core promise: zero accounts, zero tracking, zero data sent off-device.

---

## 1. Color System

### 1.1 Brand & Accent Primitives

| Primitive | Hex | Role |
|---|---|---|
| `AlkaaBlue500` | `#1976D2` | Brand seed & official app icon background |
| `AlkaaBlue600` | `#005FB1` | Light mode primary accent |
| `AlkaaBlue300` | `#74B5FF` | Dark mode primary accent |
| `AlkaaBlue200` | `#A4C8FF` | Dark mode high-emphasis primary highlight |
| `AuroraViolet` | `#6E5676` | Secondary brand stop for About Aurora banner |
| `Teal600` | `#167E73` | Light mode tertiary accent |
| `Teal300` | `#5ED4C8` | Dark mode tertiary accent |

### 1.2 Semantic Tokens (Material 3 Aligned)

> [!NOTE]
> **v1 Surface Approach**: Kuvio v1 follows the visual styling of the prototype using solid/elevated surfaces, specular border highlights, and soft ambient gradients — without requiring runtime backdrop blur. Live platform backdrop blur and *Reduce Transparency* fallbacks are deferred to **Kuvio v1.1**.

| Group | Semantic Token | Light Value | Dark Value | Usage |
|---|---|---|---|---|
| **Surfaces** | `background` | `#F3F5FA` | `#0B0E14` | Root viewport canvas |
| | `surface` | `#FFFFFF` | `#181D29` | Cards, grouped containers, dialogs, bottom sheets |
| | `surfaceContainer` | `#F8FAFF` | `#1F2534` | Floating Nav Pill, Nav Rail, Sidebar, Back pills |
| | `surfaceVariant` | `#EBEEF6` | `#222838` | Inputs, grouped control wells, neutral chips, secondary icon tiles *(merged `input` + `chip`)* |
| **On-Surface** | `onSurface` | `#111827` | `#F4F7FC` | Primary headings, titles, active labels |
| | `onSurfaceVariant` | `#5A6478` | `#98A3B8` | Descriptions, subtitles, temporal headers, inactive nav |
| | `onSurfaceMuted` | `#8490A4` | `#6E7A91` | Overline dates, metadata, trailing chevrons, version text |
| **Primary** | `primary` | `#005FB1` | `#74B5FF` | Active nav icon/label, links, primary accents |
| | `onPrimary` | `#FFFFFF` | `#0B0E14` | Text & icon foreground on `primary` and gradient surfaces (`KuvioButton`, `KuvioFab`) |
| | `primaryContainer` | `#E3EFFB` | `#192C44` | Selected chip fills, active menu rows, today highlight |
| | `primaryGradientStart` | `#2986E0` | `#74B5FF` | Top stop of vertical primary surface gradient (`KuvioButton`, `KuvioFab`) |
| | `primaryGradientEnd` | `#005FB1` | `#2D80E0` | Bottom stop & drop-shadow tint of vertical primary surface gradient |
| **Tertiary** | `tertiary` | `#167E73` | `#5ED4C8` | Calm teal semantic accent (privacy shield, trust footers, positive reassurance) |
| | `tertiaryContainer` | `#E8F8F5` | `#122428` | Soft teal tinted container surface (*Private by design* card, trust badges) |
| **Error** | `error` | `#C62828` | `#FF8A80` | Overdue/urgent due pills, destructive actions, error messages |
| | `errorContainer` | `#FDECEC` | `#3A1E24` | Overdue/urgent pill fill, destructive icon tile fill |
| **Borders** | `outline` | `#0F172A` @ 6.5% | `#FFFFFF` @ 7.5% | Card & container perimeter borders |
| | `outlineVariant` | `#0F172A` @ 8% | `#FFFFFF` @ 6.5% | Row dividers, progress bar tracks *(merged `hairline` + `track`)* |
| | `outlineSpecular` | `#FFFFFF` @ 95% | `#FFFFFF` @ 16% | Top/outer specular rim on floating chrome |
| **Neutral** | `neutral` | `#64748B` | `#94A3B8` | Theme-aware slate accent for uncategorized (*No Category*) states |

### 1.3 Category Color Palette

Preserves Alkaa's existing 8 `CategoryColors` plus a dedicated system slate for **No Category**:

| Category Color | Seed Hex | Light Bay Tint | Dark Bay Tint | Icon Tile Fill (L / D) |
|---|---|---|---|---|
| **Purple** | `#7E57C2` | 18% → 8% alpha | 25% → 10% alpha | 18% / 25% |
| **Pink** | `#EC407A` | 18% → 8% alpha | 25% → 10% alpha | 18% / 25% |
| **Red** | `#EF5350` | 18% → 8% alpha | 25% → 10% alpha | 18% / 25% |
| **Orange** | `#FF7043` | 18% → 8% alpha | 25% → 10% alpha | 18% / 25% |
| **Yellow** | `#FFCA28` | 18% → 8% alpha | 25% → 10% alpha | 18% / 25% |
| **Green** | `#9CCC65` | 18% → 8% alpha | 25% → 10% alpha | 18% / 25% |
| **Blue** | `#42A5F5` | 18% → 8% alpha | 25% → 10% alpha | 18% / 25% |
| **Teal** | `#26A69A` | 18% → 8% alpha | 25% → 10% alpha | 18% / 25% |
| **No Category** *(System)* | `#64748B` | 8% flat + dashed border | 10% flat + dashed border | 18% / 25% |

---

## 2. Typography

### 2.1 Open-Source Font Pairing (KMP Ready)

Both fonts are licensed under the **SIL Open Font License 1.1** and bundle directly into `resources/src/commonMain/composeResources/font/`:

| Role | Typeface | Weights Bundled | Why |
|---|---|---|---|
| **Headings & Display** | **Plus Jakarta Sans** | SemiBold (`600`), Bold (`700`) | Geometric humanist warmth; crisp tight tracking for screen titles & brand wordmarks |
| **Body, UI & Numbers** | **Inter** | Regular (`400`), Medium (`500`), SemiBold (`600`), Bold (`700`) | Exceptional small-size legibility across Android, iOS & Desktop; native tabular numerals (`tnum`) |

### 2.2 Type Scale (Material 3 Strict Descending Scale)

Every style is role- and size-based with integer `sp` values so components can consume tokens directly **without manual `fontWeight` overrides**:

| Token | Font | Size | Weight | Line Height | Tracking | Extra | Typical Usage |
|---|---|---|---|---|---|---|---|
| `displayLarge` | Plus Jakarta Sans | `34sp` | Bold (`700`) | `36sp` | `-0.03em` | — | About hero wordmark (`alkaa`) |
| `headlineLarge` | Plus Jakarta Sans | `26sp` | Bold (`700`) | `32sp` | `-0.028em` | — | Main screen titles (*Welcome back*, *Settings*, Category header) |
| `headlineMedium` | Inter | `22sp` | Bold (`700`) | `26sp` | `-0.02em` | `tnum` | Large counters & numeric KPIs (`4`, `14:30`, time picker digits) |
| `headlineSmall` | Plus Jakarta Sans | `20sp` | Bold (`700`) | `26sp` | `-0.02em` | — | Section headers (*Upcoming*), Category Hero title, Detail title |
| `titleLarge` | Plus Jakarta Sans | `16sp` | SemiBold (`600`) | `22sp` | `-0.015em` | — | Sheet/dialog headers, sidebar brand title, feature card titles |
| `titleMedium` | Inter | `14sp` | SemiBold (`600`) | `20sp` | `-0.01em` | — | Task titles, list items, buttons, active sidebar items, `"All categories"` |
| `titleSmall` | Inter | `13sp` | SemiBold (`600`) | `18sp` | `-0.01em` | — | Category card names, temporal group headers (*Today*, *Tomorrow*) |
| `bodyMedium` | Inter | `14sp` | Regular (`400`) | `22sp` | `0em` | — | Full descriptions, About story prose, `+3 more` |
| `bodySmall` | Inter | `12sp` | Regular (`400`) | `16sp` | `0em` | — | 1-line task snippets, header subtitles, list item subtitles, footers |
| `labelLarge` | Inter | `14sp` | Medium (`500`) | `20sp` | `-0.01em` | — | Inactive sidebar items, medium-emphasis interactive labels |
| `labelMedium` | Inter | `12sp` | SemiBold (`600`) | `16sp` | `0em` | `tnum` | Chips, due-time pills, active nav tabs, badges |
| `labelSmall` | Inter | `12sp` | Medium (`500`) | `16sp` | `0em` | `tnum` | Repeat metadata (`Weekly`), category card status (`2 due today`), inactive nav tabs |
| `overline` | Inter | `12sp` | SemiBold (`600`) | `16sp` | `+0.06em` | Uppercase | Eyebrow kickers (*THU, DEC 10*, *FEATURES*, *SETTINGS*) |

> [!IMPORTANT]
> **Minimum text size**: `12sp` across all platforms. **Tabular numerals (`tnum`)** are baked into `headlineMedium`, `labelMedium`, and `labelSmall` (`fontFeatureSettings = "tnum"`) so counts, times, and dates never jitter horizontally.

---

## 3. Spacing, Concentric Shapes & Motion

### 3.1 Spacing Scale (`4dp` Base Grid)

| Token | Value | Typical Usage |
|---|---|---|
| `space.xs` | `4dp` | Tight icon-to-label gaps, chip inner spacing |
| `space.sm` | `8dp` | Category card outer padding, compact chip gaps |
| `space.md` | `12dp` | Grid gutter between cards, task row icon gap |
| `space.lg` | `16dp` | Card internal padding, section list gaps |
| `space.xl` | `20dp` | Compact screen horizontal margin, section vertical rhythm |
| `space.2xl` | `24dp` | Medium/Expanded screen horizontal margin |
| `space.3xl` | `32dp` | Major block breathing room |

### 3.2 Concentric Corner Radius System

All spacing, padding, and corner radii strictly use **even values aligned to the `4dp` grid** (no odd `dp` values). Nested surfaces follow $R_{\text{inner}} = R_{\text{outer}} - \text{padding}$ exactly:

| Token | Radius | Components |
|---|---|---|
| `radius.full` | `9999dp` (Pill) | Bottom Nav Bar, FAB, Back Pill, Chips, Primary Pill CTAs |
| `radius.rail` | `32dp` | Medium Floating Navigation Rail capsule (`32dp` − `8dp` inset = `24dp` inner lens) |
| `radius.sheet` | `28dp` | Compact Bottom Sheets (top corners) & Medium/Expanded Centered Dialogs |
| `radius.hero` | `28dp` | About Aurora Hero banner |
| `radius.pane` | `24dp` | Expanded Sidebar, Expanded Right Inspector Pane, Category Hero Card |
| `radius.cardLarge` | `24dp` | Category Bento Card (`24dp` outer − `8dp` padding = `16dp` inner bay) |
| `radius.card` | `20dp` | Task Card, Settings Group, Privacy Card, All Categories Bar |
| `radius.bay` | `16dp` | Category Card inner tinted bay (`24dp` − `8dp` = `16dp`) |
| `radius.control` | `16dp` | Text inputs, Search bar, Sidebar CTA, Alarm/Recurring well |
| `radius.iconTile` | `10dp` / `12dp` | `32dp` (`10dp`) and `44dp` (`12dp`) leading icon tiles in Cards & Settings |

### 3.3 Motion Tokens

| Motion | Curve / Spec | Usage |
|---|---|---|
| `lensSpring` | Spring (`dampingRatio = 0.78`, `stiffness = 380f`, ~`350ms`) | Morphing selection lens across Bottom Bar, Nav Rail & Sidebar |
| `pressScale` | Scale `0.978` (`180ms`, ease-out) | Tactile press feedback on Cards & Chips (`0.93` on circular buttons) |
| `screenPush` | Fade + `12dp` horizontal slide (`200ms`) | Pushing into Category, Task Detail, or About screens |
| `auroraLoop` | `12_000ms` linear-ease infinite reverse | Calm gradient drift on About Hero banner |

---

## 4. Iconography & Brand Assets

### 4.1 Icon Specifications
- **Style**: Outlined geometric rounded vectors, `2dp` stroke (`1.9dp` for intricate glyphs like Settings gear), rounded caps & joins.
- **Standard Sizes**: `14dp` (inline check/repeat meta), `16dp` (card icon tiles), `20dp` (navigation bar/rail/sidebar), `24dp` (FAB `+`).

### 4.2 Curated Category Icon Registry

> [!IMPORTANT]
> **Domain Model Addition**: `Category` currently stores `id`, `name`, and `color`. Kuvio introduces an optional `iconId: String` (defaulting to `"bookmark"` for existing rows via DB migration).

- **16 User-Selectable Icons**: `bookmark`, `briefcase`, `star`, `bag`, `heart`, `card`, `book`, `home`, `globe`, `dumbbell`, `code`, `music`, `bulb`, `car`, `plane`, `gift`.
- **1 Reserved System Icon**: `inbox` (exclusive to the built-in **No Category** bucket).

### 4.3 Official Alkaa Emblem Placement Rules
Use the official round Alkaa bookmark-checkmark asset (`#1976D2` circle, `46dp` on headers, `32dp` on Desktop sidebar, `56dp` haloed on About Hero). Never show the logo twice on the same screen:

| Viewport | Home *Welcome back* Top Bar | Left Rail / Sidebar |
|---|---|---|
| **Compact (Phone)** | Shown (`46dp`, static) | N/A |
| **Medium (Foldable)** | Shown (`46dp`, static) | Hidden |
| **Expanded (Desktop)** | Hidden | Shown (`32dp` + wordmark) |

---

## 5. Component Catalog

### 5.1 Screen Surfaces & Scaffolds

Every screen in Alkaa sits on **`KuvioCanvasSurface`** inside **`KuvioScaffold`**. Rather than flat monochrome backgrounds, Kuvio uses a layered, GPU-painted atmospheric canvas (`Modifier.drawBehind` with `Brush.radialGradient` / `Brush.verticalGradient`) that adapts to the screen's context while keeping foreground cards crisp and legible.

#### Surface Variants (`KuvioCanvasStyle`)

| Variant | Layer Composition | Exact Gradient Spec (Light / Dark) | Used On |
|---|---|---|---|
| **`Plain`** | Base `background` only (`#F3F5FA` Light / `#0B0E14` Dark). Zero radial washes. | Solid fill (`0` orbs). | High-contrast utility/reading views (e.g., *Open Source Libraries*, *Privacy Policy*) and Reduce Transparency / high-contrast accessibility fallbacks. |
| **`Ambient`** *(Default)* | Base `background` + **3 static edge-anchored radial orbs** using Alkaa's brand triad (`Blue`, `Purple`, `Teal`). | **Orb 1 (Top-Left · `#42A5F5`)**: Light `center(12%, 4%)`, radius `42%`, `16% → 0%`; Dark `center(14%, 4%)`, radius `44%`, `16% → 0%`.<br>**Orb 2 (Top-Right · `#7E57C2`)**: Light `center(88%, 14%)`, radius `38%`, `12% → 0%`; Dark `center(86%, 18%)`, radius `42%`, `15% → 0%`.<br>**Orb 3 (Bottom-Center · `#26A69A`)**: Light `center(50%, 96%)`, radius `40%`, `10% → 0%`; Dark `center(50%, 95%)`, radius `42%`, `12% → 0%`. | **Home**, **All Categories**, **Search**, **Settings**, **About**. |
| **`Tinted`** | `Ambient` canvas + **top-anchored contextual accent spotlight** (`height = 224dp`, `center(50%, 0%)`) colored by the active `Category.color` (or `neutral` `#64748B` / `#94A3B8` for *No Category*). | **`Strong`** *(Category Screen)*: `accentColor` at `19%` (Light) / `25%` (Dark) → `0%` at `75%` radius.<br>**`Subtle`** *(Task Detail Screen)*: `accentColor` at `16%` (Light) / `22%` (Dark) → `0%` at `72%` radius. | **Category Screen** (`Strong`), **Task Detail** (`Subtle`). |

#### Scaffold Anatomy & Behavioral Rules (`KuvioScaffold`)

| Layer / Slot | Specification |
|---|---|
| **Edge-to-Edge Canvas (`KuvioCanvasSurface`)** | Always draws full-bleed behind system status bars, navigation bars, and display cutouts (`Modifier.fillMaxSize()`). Never scrolls with list content (fixed atmospheric backdrop). |
| **Contextual Tint Transition** | Changing between `Ambient` and `Tinted(accentColor)` — or switching a task's category inside *Task Detail* — animates both `accentColor` (`animateColorAsState`) and overlay alpha (`animateFloatAsState`) over **`300ms`** ease-out. |
| **Bottom Scroll Scrim (`KuvioBottomScrim`)** | Fixed **`112dp`** vertical linear gradient pinned to the bottom edge (`background` at `94%` (`0%`) → `58%` (`55%`) → `0%` (`100%`)). Drawn **above** scrolling content and **below** `KuvioBottomNavBar` / `KuvioFab` so cards feather softly beneath floating chrome. Automatically hidden on Medium/Expanded viewports and Compact sub-screens without the bottom bar. |
| **Adaptive Content Insets & Width** | Strictly even `4dp`-grid padding: Compact uses `20dp` horizontal padding (`112dp` bottom scroll clearance when bottom bar is shown, `32dp` otherwise); Medium & Expanded use `24dp` horizontal padding beside left nav chrome, with single-pane screens (*Settings*, *About*, *Task Detail* on Medium) centered at `maxContentWidth = 560dp`. |
| **Expanded Secondary Pane** | When `secondaryPane` is supplied on `Expanded` (`≥ 840dp`), renders a `360–380dp` right inspector panel over `surfaceContainer` (`24dp` radius) separated by a `16dp` gutter from the primary scroll column. |
| **Compose Multiplatform Performance** | Painted directly via Skia `Brush.radialGradient` / `Brush.verticalGradient` inside `Modifier.drawBehind` — zero runtime backdrop blur required, matching Kuvio v1's solid-surface baseline across Android, iOS, and Desktop. |

### 5.2 Navigation Components

| Component | Variants / Placement | Anatomy & Behavior |
|---|---|---|
| `KuvioBottomNavBar` | Compact root tabs only (`Home`, `Search`, `Settings`) | Floating `60dp` pill (`radius.full`, `surfaceContainer`) with sliding lens indicator + `12dp` gap to detached `64dp` circular `KuvioFab`. |
| `KuvioNavRail` | Medium (`600–839dp`) | Left floating vertical capsule (`84dp` wide, `radius.rail`, `surfaceContainer`) with 4 tabs (`Home`, `Categories`, `Search`, `Settings`) + vertical sliding lens + detached `64dp` circular `KuvioFab` at bottom thumb zone (FAB hidden on Category, Detail & About screens). |
| `KuvioSidebar` | Expanded (`≥840dp`) | Floating inset `220dp` panel (`radius.pane`, `surfaceContainer`): Alkaa brand header (`titleLarge`), full-width `KuvioButton` (**`+ New Task`**), 4 minimal tabs (`titleMedium` active / `labelLarge` inactive) with sliding lens, subtle date/version footer (`bodySmall`). |
| `KuvioBackPill` | Sub-screens (Category, Task Detail, About, Compact All Categories) | Floating `surfaceContainer` pill (`← <Parent>`) with chevron + parent label. |
| `KuvioFab` | Compact & Medium | Detached `64dp` circular primary CTA (`CircleShape`) painted with `kuvioAccentSurface` (vertical gradient `primaryGradientStart → primaryGradientEnd`, `1dp` `White 50% → Transparent` top specular rim, `primaryGradientEnd` drop shadow) and `32dp` `+` icon tinted in **`onPrimary`** (`#FFFFFF` Light / `#0B0E14` Dark). Never shown on Category screens. |

### 5.3 Cards & Data Display

| Component | Anatomy | Key Rules |
|---|---|---|
| `KuvioCategoryCard` | Outer `24dp` card (`8dp` padding) → inner `16dp` tinted bay (icon tile + `headlineMedium` open count + `labelSmall` status line e.g. `2 due today` / `3 open` / `All clear`) → centered color dot + `titleSmall` category name below. | **No progress bar** on Home or All Categories grids. `No Category` uses `neutral` slate fill + dashed inner bay border. Tapping opens the dedicated **Category** screen (never an inline filter). |
| `KuvioCategoryHeroCard` | `24dp` card with `48dp` tinted icon tile (`12dp` radius), `headlineSmall` category name, `bodySmall` open/completed summary, and **`6dp` progress bar** (`outlineVariant` track). | Used at the top of the dedicated **Category** screen (progress bar lives exclusively here). |
| `KuvioAllCategoriesBar` | Full-width `20dp` card (`16dp` horizontal, `12dp` vertical padding) below Home's category grid: overlapping `16dp` category dots (`-4dp` overlap, each outlined with a `2dp` **`surface`** cutout border so it matches the card background in both Light `#FFFFFF` and Dark `#181D29` themes) + `bodyMedium` `+N more` on left; `titleMedium` `All categories →` in `primary` on right. | Compact pushes *All Categories* screen; Medium/Expanded switches directly to the *Categories* nav tab. |
| `KuvioTaskCard` | `20dp` card (`16dp` padding): `22dp` category-colored circular checkbox (dashed when uncategorized) + `titleMedium` title + optional 1-line `bodySmall` description + optional meta row (`labelMedium` category chip; `labelSmall` repeat icon + short interval) + optional trailing `labelMedium` due badge. | **Omit due badge completely** when task has no alarm. Selected state adds `2dp` `primary` border in Expanded 2-pane mode. Tapping body opens Task Detail; tapping checkbox completes with Undo toast. |
| `KuvioSectionGroup` | Optional `overline` uppercase title (`4dp` start inset, `8dp` gap) → `20dp` `surface` container with automatic `1dp` `outlineVariant` dividers strictly *between* children → optional centered `footer` slot (`KuvioTrustFooter`). | Reusable grouped list container for Settings, preferences, and menus. Centered at `maxWidth = 560dp` in single-pane Medium/Expanded screens (never split-pane). |
| `KuvioListItem` | Slot-based row (`minHeight = 56dp`, `16dp` horizontal / `14dp` vertical padding): optional `32dp` tinted leading icon tile (`10dp` radius) + `titleMedium` title + optional `bodySmall` subtitle + polymorphic `trailing` slot (`Chevron`, `Value`, `Value + Chevron`, `Switch`, or `None`). | Supports **Default**, **Pressed**, **Disabled** (`45%` opacity), and **Destructive** (`error` / `errorContainer`) states. Used for Settings rows, menus, and action lists. |
| `KuvioTrustFooter` | Centered `bodySmall` `onSurfaceMuted` footnote with optional `20dp` circular `tertiary`-tinted leading icon (`8dp` gap). | Low-noise reassurance banner placed below a `KuvioSectionGroup` (e.g., local-first privacy note in Settings). |
| `KuvioEmptyState` | Centered vertical column (`maxWidth = 280dp` prose): `64dp` tinted squircle icon badge (`20dp` radius, `primaryContainer` or contextual category tint, `28dp` icon) + `headlineSmall` *(Full)* / `titleLarge` *(Compact)* headline + `bodyMedium` (`onSurfaceVariant`) description + optional `KuvioButton` primary CTA and subtle `primary` secondary link. | Two densities: **Full** (Home uses a single **`+ Create category`** CTA since `+` / `+ New Task` already lives in navigation chrome; All Categories; Search) and **Compact** (inline below Category hero tinted in `category.color` with `+ Add task`, or inside Task Tracker modal). On Expanded Desktop, hide the Right Detail Pane when `0` tasks exist. |
| `KuvioAuroraHero` | `28dp` rounded banner with slow `12s` animated blue/violet/teal aurora gradient, frosted-halo Alkaa emblem, `displayLarge` lowercase `alkaa` title, and frosted `/ˈɑl.kɑː/ · Finnish for "to begin"` pill. | Used on the **About** screen. |
| `KuvioPrivacyCard` | `20dp` soft blue-teal card (`tertiaryContainer` + `tertiary` @ `26%` border), inline `tertiary` shield-check badge + `titleLarge` `Private by design` header, `bodyMedium` plain-language copy, and equal-width 3-column mini-tile row (`On-device`, `No tracking`, `No account`). | Positioned below the unboxed About story section so it stands out cleanly without conflicting with neutral `surface` cards. |

### 5.4 Inputs, Pickers & Overlays

| Component | Behavior & Rules |
|---|---|
| `KuvioButton` | Primary CTA (`minWidth = 48dp`, `minHeight = 48dp`, `16dp` corner radius, `16dp` horizontal / `12dp` vertical padding, `8dp` icon–label gap, optional `18dp` `startIcon`, `titleMedium` label). Uses `kuvioAccentSurface` (`primaryGradientStart → primaryGradientEnd` vertical gradient, `1dp` `White 50% → Transparent` top rim, `primaryGradientEnd` drop shadow) with **`onPrimary`** foreground (`#FFFFFF` Light / `#0B0E14` Dark). **Disabled state** renders at `50%` alpha with drop shadow disabled. |
| `KuvioCategoryChipStrip` | Horizontal scrollable `labelMedium` pill chips (`No Category` + all user categories with color dot) + trailing dashed **`+ New`** chip for just-in-time category creation (auto-selects newly created category and returns to task draft). |
| `KuvioAlarmRow` & `KuvioRecurringRow` | Unified grouped control inside `surfaceVariant` (`16dp` radius) shared by **Add Task** and **Task Detail**: **Alarm** opens a 2-step **Date → Time** picker dialog (with `×` remove action when set); **Recurring** opens a 6-option interval menu (*Never, Every hour, Every day, Every week, Every month, Every year*; requires an alarm to be set). |
| `KuvioColorPicker` | Horizontal row of 8 circular `CategoryColors` swatches (`36dp` target) with concentric `surface` active ring; Save CTA animates smoothly to the selected color. |
| `KuvioIconPicker` | Centered dialog with 4×4 grid of 16 curated icons tinted live in the selected category color. |
| `KuvioModal` | **Non-draggable (`dragHandle = null`)** bottom sheet on **Compact** (`28dp` top radius, `20dp` padding); automatically promotes to a **centered `400dp` dialog (`28dp` radius, `24dp` padding)** on **Medium & Expanded**. Unified header: centered `titleLarge` title + circular `32dp` `×` close button on the right, with `20dp` vertical spacing between sections. |
| `KuvioToast` | Floating `surfaceContainer` pill (`Task completed` + `primary` `Undo` action) anchored above the bottom nav bar (`96dp`) on Compact and `24dp` from bottom on Medium/Expanded. |

### 5.5 Compose Multiplatform Target API (`libraries/designsystem`)

```kotlin
object KuvioTheme {
    val colors: KuvioColors @Composable @ReadOnlyComposable get() = LocalKuvioColors.current
    val typography: KuvioTypography @Composable @ReadOnlyComposable get() = LocalKuvioTypography.current
    val shapes: KuvioShapes @Composable @ReadOnlyComposable get() = LocalKuvioShapes.current
    val spacing: KuvioSpacing @Composable @ReadOnlyComposable get() = LocalKuvioSpacing.current
}

sealed interface KuvioCanvasStyle {
    data object Plain : KuvioCanvasStyle
    data object Ambient : KuvioCanvasStyle
    data class Tinted(
        val accentColor: Color,
        val intensity: TintIntensity = TintIntensity.Strong,
    ) : KuvioCanvasStyle {
        enum class TintIntensity { Subtle, Strong }
    }
}

@Composable
fun KuvioCanvasSurface(
    style: KuvioCanvasStyle = KuvioCanvasStyle.Ambient,
    modifier: Modifier = Modifier,
    content: @Composable BoxScope.() -> Unit,
)

@Composable
fun KuvioScaffold(
    windowSizeClass: WindowSizeClass,
    canvasStyle: KuvioCanvasStyle = KuvioCanvasStyle.Ambient,
    showBottomScrim: Boolean = false,
    maxContentWidth: Dp = Dp.Unspecified,
    navigationChrome: @Composable () -> Unit = {},
    floatingActionButton: @Composable () -> Unit = {},
    snackbarHost: @Composable () -> Unit = {},
    secondaryPane: (@Composable () -> Unit)? = null,
    modifier: Modifier = Modifier,
    content: @Composable (PaddingValues) -> Unit,
)

@Composable
fun KuvioButton(
    text: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    enabled: Boolean = true,
    startIcon: ImageVector? = null,
)

@Composable
fun KuvioFab(
    onClick: () -> Unit,
    contentDescription: String,
    modifier: Modifier = Modifier,
    icon: ImageVector = KuvioIcons.Add,
)

@Composable
fun KuvioTaskCard(
    title: String,
    description: String?,
    categoryName: String?,
    categoryColor: Color?,
    dueLabel: String?,
    isUrgent: Boolean,
    repeatLabel: String?,
    isSelected: Boolean,
    showCategoryBadge: Boolean,
    onClick: () -> Unit,
    onCompleteClick: () -> Unit,
    modifier: Modifier = Modifier,
)

@Composable
fun KuvioSectionGroup(
    modifier: Modifier = Modifier,
    title: String? = null,
    footer: (@Composable () -> Unit)? = null,
    content: @Composable ColumnScope.() -> Unit,
)

@Composable
fun KuvioListItem(
    title: String,
    modifier: Modifier = Modifier,
    subtitle: String? = null,
    leadingIcon: ImageVector? = null,
    leadingIconTint: Color = KuvioTheme.colors.primary,
    trailing: KuvioListItemTrailing = KuvioListItemTrailing.None,
    isDestructive: Boolean = false,
    enabled: Boolean = true,
    onClick: (() -> Unit)? = null,
)

sealed interface KuvioListItemTrailing {
    data object None : KuvioListItemTrailing
    data object Chevron : KuvioListItemTrailing
    data class Value(val text: String, val showChevron: Boolean = false) : KuvioListItemTrailing
    data class Switch(val checked: Boolean, val onCheckedChange: (Boolean) -> Unit) : KuvioListItemTrailing
}

@Composable
fun KuvioTrustFooter(
    text: String,
    modifier: Modifier = Modifier,
    icon: ImageVector? = null,
    iconTint: Color = KuvioTheme.colors.tertiary,
)

@Composable
fun KuvioEmptyState(
    icon: ImageVector,
    title: String,
    modifier: Modifier = Modifier,
    description: String? = null,
    accentColor: Color = KuvioTheme.colors.primary,
    compact: Boolean = false,
    primaryAction: (@Composable () -> Unit)? = null,
    secondaryAction: (@Composable () -> Unit)? = null,
)

@Composable
fun KuvioModal(
    title: String,
    windowSizeClass: WindowSizeClass,
    onDismissRequest: () -> Unit,
    content: @Composable ColumnScope.() -> Unit,
)
```

---

## 6. Adaptive Layout Matrix (`WindowSizeClass`)

| Dimension | Compact (`< 600dp`) | Medium (`600 – 839dp`) | Expanded (`≥ 840dp`) |
|---|---|---|---|
| **Navigation** | Floating Bottom Pill (3 tabs: Home, Search, Settings) + detached `+` FAB | Floating Left Nav Rail (4 tabs: Home, Categories, Search, Settings) + bottom `+` FAB | Floating Left Sidebar (Logo + `+ New Task` + 4 tabs: Home, Categories, Search, Settings) |
| **Home Category Grid** | `2 × 2` grid + *All categories →* | `4 × 1` row + *All categories →* | `4 × 1` row + *All categories →* |
| **Home Upcoming List** | Single column (dated tasks only) | 2-column task card grid (dated tasks only) | Single column in Primary Pane (dated tasks only) |
| **All Categories Grid** | 2 columns (pushed screen w/ `← Home`) | 3 columns (top-level tab) | 3 columns (top-level tab) |
| **Task Detail** | Full-screen push | Full-screen push (`max 540dp` centered) | Live Right Inspector Pane (`360–380dp`, empty state when unselected) |
| **Settings & About** | Full-width single column | Centered column (`max 560–580dp`) | Centered column (`max 560–580dp`, Right Pane hidden) |
| **Modals (Add Task / Category / Tracker)** | Non-draggable bottom sheet (`dragHandle = null`) | Centered `400dp` dialog | Centered `400dp` dialog |

---

## 7. Screen Inventory & Behavioral Rules

1. **Home**
   - Header: Date eyebrow + `Welcome back` + today summary + static Alkaa logo (Compact & Medium only).
   - 4 Pinned Category Cards (3 user defaults + built-in **No Category**) + `All categories →` bar.
   - **Upcoming**: Dated tasks **only** grouped into `Today`, `Tomorrow`, `In the next days` (clean labels, **no trailing counts**).
2. **All Categories**
   - Primary category management hub: top-right `+ New` pill, grid of all user categories + `No Category`, and a dashed `+ New category` discovery tile.
3. **Category Screen**
   - `← Back` pill + `Edit` pill (hidden on `No Category`). **No `+` FAB**.
   - `KuvioCategoryHeroCard` (with progress bar) + tasks belonging only to that category grouped into `Today`, `Tomorrow`, `In the next days`, and **`No date`** + collapsible/bottom Completed list.
4. **Task Detail**
   - Matches `TaskDetail.kt` + `AlarmSelection.kt`: live-editable Title, `KuvioCategoryChipStrip` (+ `+ New`), multi-line Description, `KuvioAlarmRow` + `KuvioRecurringRow`, Mark Done toggle, and Created date footer.
5. **Search**
   - Live search across task titles, descriptions, and category names; renders `KuvioTaskCard` results.
6. **Settings**
   - Clean `Settings` title (no subtitle).
   - **Features**: `Task Tracker` (opens `KuvioModal` with 30-day summary).
   - **Settings**: `App theme` (opens 3-option dialog: *Light theme*, *Dark theme*, *System default*), `About`, `Open source libraries`, `Privacy policy`, `Version`.
   - Subtle bottom privacy trust footer: `Stored locally on your device · Zero data collected`.
7. **About**
   - `← Settings` + version pill → `KuvioAuroraHero` → unboxed editorial story (*Built to keep life simple*) → `KuvioPrivacyCard` (*Private by design*) → standalone full-pill GitHub CTA + subtle *Report an issue* link → creator sign-off.

---

## 8. Accessibility & Quality Checklist

- **Minimum Touch Target**: `48dp × 48dp` for all interactive elements (checkboxes expand hit area beyond `22dp` visual ring; color swatches use `44–48dp` hit bounds).
- **Contrast**: All primary text meets WCAG AA (`≥ 4.5:1`); secondary text meets `≥ 4.5:1` on card surfaces; large headings meet `≥ 3:1`.
- **No Color-Only Signifiers**: `No Category` uses a dashed checkbox/bay border + explicit label; urgent dates use both color tint and time text; active nav states combine lens container + accent tint + icon/label contrast.
- **Screen Reader Semantics**: Preserve Alkaa's existing `contentDescription` strings (`Res.string.*`) and add explicit state descriptions for selected category chips, repeat intervals, and task completion.
