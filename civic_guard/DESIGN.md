# Design System Document: Institutional Excellence & Biometric Trust

## 1. Overview & Creative North Star
**Creative North Star: "The Resolute Monolith"**

This design system moves away from the "paper-form" aesthetic of traditional government digital services. Instead, it adopts the persona of a high-end architectural space—clean, expansive, and structurally sound. We reject the cluttered "grid of boxes" in favor of **Asymmetric Intentionality**. By using generous white space (`spacing.24`) and off-center focal points for biometric scanning interfaces, we create a sense of calm and precision. This system is designed to feel as secure as a bank vault but as welcoming as a modern gallery, ensuring every voter feels empowered and guided.

---

### 2. Colors: Tonal Depth & The "No-Line" Rule
Color in this system is not decorative; it is structural. We use a palette of deep blues and professional grays to establish authority, punctuated by a vibrant green for moments of verification.

*   **The "No-Line" Rule:** We strictly prohibit 1px solid borders for sectioning. Structural boundaries must be defined solely through background color shifts. For example, a `surface_container_low` (`#e6f6ff`) section should sit directly on a `surface` (`#f3faff`) background. Contrast, not lines, defines the architecture.
*   **Surface Hierarchy & Nesting:** Use the surface-container tiers to create physical depth.
    *   **Level 0 (Foundation):** `surface` (`#f3faff`) for the main page background.
    *   **Level 1 (The Stage):** `surface_container` (`#dbf1fe`) for large content areas.
    *   **Level 2 (The Focus):** `surface_container_highest` (`#cfe6f2`) for active biometric capture zones or critical input modules.
*   **The Glass & Gradient Rule:** For floating modals or "Verifying" states, use Glassmorphism. Apply `surface_container_lowest` (`#ffffff`) at 80% opacity with a `20px` backdrop-blur. 
*   **Signature Textures:** Use subtle linear gradients for primary actions. A transition from `primary` (`#001d44`) to `primary_container` (`#00326b`) adds a "weighted" metallic feel to buttons, suggesting importance and finality.

---

### 3. Typography: Editorial Authority
We utilize **Public Sans** to bridge the gap between institutional stability and modern readability.

*   **Display (lg/md/sm):** Reserved for large, welcoming headers or large numeric identifiers (e.g., Voter IDs). Use `display-lg` (3.5rem) to create high-contrast editorial layouts where the type is the hero.
*   **Headline & Title:** Use `headline-md` (1.75rem) for section titles. Ensure a high contrast between `on_surface` (`#071e27`) and the background to maintain AA/AAA accessibility.
*   **Body & Label:** `body-lg` (1rem) is the workhorse for instructions. Use `label-md` for metadata, always ensuring a letter-spacing of `+0.025em` for maximum legibility on low-resolution screens.

---

### 4. Elevation & Depth: Tonal Layering
Traditional drop shadows are often "muddy." In this system, we achieve height through light and tint.

*   **The Layering Principle:** To lift a card, place a `surface_container_lowest` (`#ffffff`) card on top of a `surface_container_low` (`#e6f6ff`) background. The 2% brightness difference provides a sophisticated "lift" without visual noise.
*   **Ambient Shadows:** When a biometric overlay or "floating" action is required, use an extra-diffused shadow: `offset: 0 10px, blur: 40px, color: rgba(7, 30, 39, 0.06)`. This uses a tint of the `on_surface` color to mimic natural light.
*   **The "Ghost Border" Fallback:** If a border is essential for high-contrast accessibility modes, use the `outline_variant` (`#c3c6d1`) at 20% opacity. Never use a 100% opaque border.

---

### 5. Components

#### Buttons & CTAs
*   **Primary:** Uses the Primary Gradient (`primary` to `primary_container`). Radius: `lg` (`0.5rem`). Padding: `spacing.4` vertical, `spacing.8` horizontal.
*   **Secondary:** `surface_container_highest` background with `on_secondary_container` text. No border.
*   **States:** Hover states should involve a brightness increase of 5%, rather than a color change.

#### Biometric Input Fields
*   **Container:** Large `xl` (`0.75rem`) rounded corners. Background: `surface_container_lowest`. 
*   **Focus State:** Instead of a heavy border, use a 2px outer glow of `primary_fixed` (`#d7e2ff`).
*   **Error State:** Text changes to `error` (`#ba1a1a`), and the background shifts to a subtle `error_container` (`#ffdad6`).

#### Cards & Lists
*   **The Divider Rule:** Forbid the use of divider lines. Separate list items using `spacing.3` of vertical white space or by alternating background tints between `surface` and `surface_container_low`.
*   **Chips:** Use `secondary_container` (`#cbe7f5`) for status indicators with `label-md` text.

#### Progress & Success (The Vibrant Green)
*   **Verification Success:** Use `tertiary_fixed` (`#a3f69c`) for progress bars and success icons. This "vibrant green" provides a high-energy contrast against the deep blues, signaling a clear "Go" to the voter.

---

### 6. Do’s and Don’ts

#### Do
*   **Do** use asymmetrical layouts. Place a headline on the left and a biometric scanner container slightly offset to the right.
*   **Do** prioritize `surface_container` nesting to guide the eye. The most important action should be on the "highest" (lightest) surface.
*   **Do** use `body-lg` for all instructional text to ensure accessibility for elderly voters.

#### Don’t
*   **Don’t** use black (`#000000`) for text. Always use `on_surface` (`#071e27`) for a softer, more professional depth.
*   **Don’t** use `none` or `sm` roundedness. All institutional elements must feel "friendly" and "approachable," requiring `md` or `lg` radii.
*   **Don’t** use "Drop Shadows" for standard cards. Rely on tonal shifts between surfaces unless the element is literally floating over the UI.