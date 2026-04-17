# Design System: Institutional Transparency

## 1. Overview & Creative North Star
The Creative North Star for this system is **"The Digital Ledger."** 

In an era of misinformation, a national election portal must do more than display data; it must radiate architectural stability and absolute clarity. We move away from the "government template" by adopting a High-End Editorial approach. This system treats digital space like a premium physical document—think of heavy-stock vellum, embossed seals, and masterful typesetting. 

We break the traditional rigid grid through **Intentional Asymmetry**. Significant headlines are offset to create a rhythmic "reading path," and information is grouped in "islands of truth" rather than a continuous wall of boxes. This design system doesn't just present information; it archives it with authority.

## 2. Colors & Surface Philosophy
The palette is a sophisticated study in whites, light grays, and a singular, "National Red" that commands attention without causing visual fatigue.

### The "No-Line" Rule
**Borders are prohibited for sectioning.** To achieve a premium, seamless feel, boundaries must be defined solely through background shifts. 
- Use `surface-container-low` (#f3f3f3) sections sitting on a `background` (#f9f9f9) to denote a change in context.
- High-priority interactive areas use `surface-container-lowest` (#ffffff) to "pop" naturally against the slightly darker page.

### Surface Hierarchy & Nesting
Think of the UI as a series of stacked, fine papers. 
- **Base Level:** `surface` (#f9f9f9)
- **Content Zones:** `surface-container` (#eeeeee)
- **Interactive Cards:** `surface-container-lowest` (#ffffff) 
By nesting `lowest` inside `low`, we create depth through tonal contrast rather than structural lines.

### Signature Textures & Glassmorphism
- **The "Voter's Seal" Gradient:** For primary CTAs and critical hero sections, use a subtle linear gradient from `primary` (#ad0017) to `primary-container` (#d91023) at a 135-degree angle. This adds "soul" and prevents the red from feeling flat or aggressive.
- **Glass Overlays:** For floating navigation bars or modal headers, use `surface` at 80% opacity with a `24px` backdrop-blur. This ensures the institutional color palette remains cohesive even as the user scrolls.

## 3. Typography
We use a dual-font strategy to balance bureaucratic authority with modern accessibility.

| Level | Token | Font | Size | Weight / Note |
| :--- | :--- | :--- | :--- | :--- |
| **Display** | `display-lg` | Public Sans | 3.5rem | Bold; for massive, undeniable data points. |
| **Headline**| `headline-md`| Public Sans | 1.75rem | Semi-bold; used for section headers. |
| **Title**   | `title-lg`   | Inter | 1.375rem | Medium; for card titles and navigation. |
| **Body**    | `body-md`    | Inter | 0.875rem | Regular; high-readability for long-form text. |
| **Label**   | `label-md`   | Inter | 0.75rem | Bold/All-caps; for metadata and tags. |

**The Editorial Lead:** Headlines should utilize generous `16` (4rem) spacing from the previous section to allow the "Institutional Transparency" to breathe.

## 4. Elevation & Depth
Depth in this system is a whisper, not a shout. We convey security through weight and layering.

- **Tonal Layering:** Avoid shadows for static elements. A `surface-container-highest` (#e2e2e2) element placed on `surface` provides all the hierarchy needed.
- **Ambient Shadows:** For "floating" elements like dropdowns or mobile menus, use a shadow with a 40px blur at 6% opacity, using `on-surface` as the tint. This mimics natural light in a gallery setting.
- **The Ghost Border:** If a border is required for accessibility (e.g., input fields), use `outline-variant` (#e7bdb9) at 20% opacity. **Never use 100% opaque borders.**
- **Softness:** All containers follow the `lg` (0.5rem) roundedness scale, providing a modern, approachable feel that softens the "coldness" of institutional data.

## 5. Components

### Buttons
- **Primary:** Gradient from `primary` to `primary-container`. `lg` roundedness. High-contrast `on-primary` (#ffffff) text.
- **Secondary:** `surface-container-high` (#e8e8e8) background with `primary` text. No border.
- **Tertiary:** Pure text using `primary` color, underlined only on hover.

### Input Fields
- **Style:** `surface-container-lowest` background with a 1px "Ghost Border" (20% `outline-variant`). 
- **Focus State:** The border transitions to 100% `primary` (#ad0017) with a 2px outer glow of the same color at 10% opacity.

### Cards & Result Lists
- **The "No-Divider" Rule:** Forbid the use of horizontal rules (`<hr>`). 
- **Separation:** Use `8` (2rem) of vertical white space or a subtle shift to `surface-container-low` to distinguish between list items. This keeps the portal looking clean and "uncluttered."

### Institutional Progress Steppers
Essential for election portals. Use `tertiary` (#005a89) for "Completed" states to provide a calm, blue contrast to the active "National Red."

## 6. Do's and Don'ts

### Do
- **DO** use asymmetry. Align your main display text to the left but keep supplementary data cards slightly offset to the right.
- **DO** use `secondary` (#5f5e5e) for helper text. It provides enough contrast for readability while keeping the visual hierarchy focused on the `primary` red and `on-surface` black.
- **DO** embrace white space. If you think there is enough space, add `1.5x` more.

### Don't
- **DON'T** use 1px solid black or dark grey borders. It breaks the "Institutional Transparency" aesthetic and feels dated.
- **DON'T** use high-saturation reds for backgrounds behind long text. Use `primary-fixed` (#ffdad6) if you need a red-tinted background.
- **DON'T** use standard shadows. If the shadow is clearly visible as a "dark smudge," it is too heavy. It should feel like an ambient glow.