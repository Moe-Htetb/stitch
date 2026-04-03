# Design System Strategy: The Digital Atelier

## 1. Overview & Creative North Star
This design system is built upon the concept of **"The Digital Atelier."** In a world of cluttered e-commerce templates, this system acts as a curated gallery—an intentional, high-end environment where the product is the hero and the interface is the sophisticated backdrop.

We break the "generic" look by moving away from rigid, boxed-in layouts toward a fluid, editorial experience. By utilizing **intentional asymmetry**, wide-open whitespace, and **tonal layering**, we create a sense of premium craftsmanship. This isn't just a store; it’s a high-performance workspace for the modern consumer. Our goal is to replace "beginner-friendly" with "intuitive elegance."

---

## 2. Colors & Surface Logic
The palette leverages a deep Indigo (`primary`) and a vibrant Green (`secondary`) to create a sense of authoritative growth and trust. 

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders for sectioning or containment. Boundaries must be defined solely through background color shifts or subtle tonal transitions. 
*   *Implementation:* Instead of a line between the header and body, transition from `surface` to `surface_container_low`.

### Surface Hierarchy & Nesting
Treat the UI as physical layers of fine paper. We use "Tonal Elevation" to guide the eye.
*   **Background (`#f8f9fa`):** The canvas.
*   **Surface Container Low (`#f3f4f5`):** Used for large secondary sections (e.g., product descriptions).
*   **Surface Container Lowest (`#ffffff`):** Used for primary interactive elements (e.g., product cards) to make them "pop" off the page without harsh shadows.

### The "Glass & Gradient" Rule
To add visual "soul," primary CTAs and Hero sections should utilize a subtle linear gradient from `primary` (#3525cd) to `primary_container` (#4f46e5) at a 135-degree angle. For floating navigation or quick-view overlays, use Glassmorphism:
*   **Fill:** `surface` at 70% opacity.
*   **Effect:** 12px-20px Background Blur.

---

## 3. Typography: The Editorial Voice
We use a high-contrast scale to create an "Editorial" feel, pairing the geometric friendliness of **Plus Jakarta Sans** for displays with the hyper-legibility of **Inter** for commerce-heavy data.

*   **Display & Headlines (Plus Jakarta Sans):** These are your "hooks." Use `display-lg` (3.5rem) for hero statements and `headline-md` (1.75rem) for category titles. The generous tracking and weight communicate confidence.
*   **Body & Labels (Inter):** Designed for utility. `body-md` (0.875rem) is the workhorse for product descriptions. 
*   **The Hierarchy Rule:** Never use two bold weights next to each other. Pair a `headline-sm` in semi-bold with a `label-md` in medium to maintain breathing room and visual clarity.

---

## 4. Elevation & Depth
In this system, depth is felt, not seen. We move beyond traditional structural lines through the following principles:

*   **The Layering Principle:** Stack `surface_container` tiers to create natural lift. A `surface_container_lowest` card placed on a `surface_container_high` section creates an immediate focal point without a single pixel of "ink."
*   **Ambient Shadows:** For floating elements (Modals, Dropdowns), use "Ambient Light" shadows. 
    *   *Spec:* `Y: 8px, Blur: 24px, Color: on_surface (111827) at 6% opacity.`
*   **The "Ghost Border" Fallback:** If a border is required for accessibility in forms, use `outline_variant` at 20% opacity. Forbid 100% opaque borders.
*   **Corner Radii:** Use the **Scale-Up Rule**. Small components (Chips/Buttons) use `sm` (0.25rem). Cards use `lg` (1rem). Hero containers use `xl` (1.5rem). This creates a nested "nested-doll" harmony.

---

## 5. Components

### Buttons & Interaction
*   **Primary:** A gradient-fill (`primary` to `primary_container`) with `xl` (1.5rem) or `full` (9999px) rounding for a modern, tactile feel.
*   **Secondary:** No background. Use a `surface_variant` fill on hover only.
*   **Tertiary:** Text-only with an underline that appears on hover, utilizing the `secondary` (#006e2f) color for success states.

### Cards & Product Grids
**Strict Rule:** No dividers. Separate content using the 8px spacing system (e.g., 24px gap between image and text). Use `surface_container_lowest` for the card background to create a "lift" from the `surface` background.

### Input Fields
*   Avoid the "box" look. Use a `surface_container_low` background with a `sm` (0.25rem) radius.
*   The label should utilize `label-md` and sit 8px above the field.
*   **Focus State:** Shift background to `surface_container_highest` and apply a 2px "Ghost Border" of `primary`.

### Navigation (The Floating Bar)
Instead of a pinned top header, use a floating navigation bar with Glassmorphism and a `xl` radius, centered at the top or bottom of the viewport to maximize screen real estate for product imagery.

---

## 6. Do's and Don'ts

### Do
*   **Do** use asymmetrical margins (e.g., 5% left, 10% right) in editorial sections to create a high-end feel.
*   **Do** utilize `surface_tint` sparingly to highlight active states in navigation.
*   **Do** prioritize vertical whitespace over lines. When in doubt, add 16px of space.

### Don't
*   **Don't** use pure black (#000000) for text. Always use `on_surface` (#191c1d) to maintain a soft, premium tone.
*   **Don't** use "Drop Shadows" on buttons. Use tonal shifts or slight scale transforms (1.02x) on hover.
*   **Don't** use standard "Success Green" icons. Use the `secondary` (#006e2f) token for a more sophisticated, "Forest Green" editorial vibe.