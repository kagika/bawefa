# Design System Documentation

## 1. Overview & Creative North Star: "The Bio-Digital Atelier"
This design system is built to bridge the gap between organic warmth and digital precision. Our creative North Star is **The Bio-Digital Atelier**. We treat the screen not as a flat canvas, but as an architectural space—a high-end showroom where technology feels tactile and curated. 

By moving away from standard "app-like" interfaces, we embrace editorial layouts characterized by intentional asymmetry, sweeping white space, and a focus on materiality. We don't just "display" content; we "exhibit" it. The design system leverages the tension between the geometric rigidity of Space Grotesk and the soft, ambient warmth of our neutral color palette.

---

## 2. Colors & Surface Logic
The palette transitions from the professional depth of blues (`secondary`) to the golden warmth of earth tones (`primary`). 

### The "No-Line" Rule
To maintain a premium, architectural feel, **1px solid borders are strictly prohibited for sectioning.** Boundaries must be defined through background color shifts. 
- Use `surface-container-low` to set a base environment.
- Use `surface-container-high` to define a call-out section.
- Content sections should bleed into one another through tonal transitions rather than being "boxed in."

### Surface Hierarchy & Nesting
Think of the UI as a series of nested, physical layers. 
- **The Base:** Use `surface` or `background` (#f7f9ff).
- **The Vessel:** Use `surface-container-low` (#f1f4f9) for large content areas.
- **The Focus:** Use `surface-container-highest` (#e0e3e8) for elevated modules.
By stacking these tones, we create a sense of depth that feels carved out of the interface rather than pasted on top.

### The "Glass & Gradient" Rule
To reinforce the "Bio-Digital" aesthetic, floating elements (modals, navigation bars) should utilize **Glassmorphism**.
- **Token Application:** Use `surface` colors at 70-80% opacity with a `backdrop-blur` of 20px-40px.
- **Signature Textures:** For primary CTAs or Hero backgrounds, use a subtle linear gradient transitioning from `primary` (#785900) to `primary_container` (#ffc107). This adds "soul" and a metallic, high-end sheen that flat fills cannot replicate.

---

## 3. Typography: Space Grotesk Editorial
Space Grotesk is our singular voice. Its idiosyncratic letterforms provide the "digital" edge to our "bio" warmth.

- **Display Scales (lg, md):** These are architectural statements. Use them with tight tracking (-2% to -4%) and generous leading. They should command the most "air" in the layout.
- **Headlines & Titles:** These serve as the curators of information. Ensure there is significant vertical breathing room (utilizing the `16` or `20` spacing tokens) above and below headlines.
- **Body & Labels:** To ensure a premium feel, body text should never be pure black. Use `on_surface_variant` (#4f4632) for a softer, more professional read that harmonizes with the warm neutrals.

---

## 4. Elevation & Depth
In this system, depth is a result of light and layering, not artificial structure.

- **The Layering Principle:** Place a `surface_container_lowest` (#ffffff) card on a `surface_container_low` (#f1f4f9) background. This creates a "Natural Lift."
- **Ambient Shadows:** Shadows are a last resort. When used, they must be "Ambient": 
  - Blur: 40px to 80px.
  - Opacity: 4% to 8%.
  - Tint: Use a color derived from `secondary` (#4e6073) instead of grey to simulate natural light refraction.
- **The "Ghost Border":** If a boundary is required for accessibility, use the `outline_variant` token at 15% opacity. It should be felt, not seen.

---

## 5. Components

### Buttons
- **Primary:** Gradient fill (`primary` to `primary_container`) with `on_primary` (#ffffff) text. Use `xl` (0.75rem) roundedness for a sophisticated "soft-square" look.
- **Secondary:** Transparent background with a `Ghost Border` and `primary` text.
- **Interaction:** On hover, slightly increase the `surface_tint` intensity. Avoid dramatic "lifting" animations; prefer subtle color shifts.

### Cards & Lists
- **Forbid Dividers:** Do not use horizontal lines to separate list items. Use the `spacing scale` (token `4` or `6`) to create separation via white space.
- **The "Nested" Card:** A card should be a `surface_container_highest` block sitting on a `surface` background. No border, no heavy shadow.

### Input Fields
- **Styling:** Use `surface_container_low` as the field background.
- **States:** The "Active" state should not be a thick border. Instead, use a subtle `primary` underline (2px) or a soft glow using the `surface_tint`.

### Additional Component: The "Showroom" Carousel
Designed for the Bio-Digital aesthetic, these carousels should use asymmetrical peaking (showing 10% of the next card) to encourage exploration. Navigation should be minimal—using `label-sm` text (e.g., "01 / 05") rather than bulky arrow buttons.

---

## 6. Do's and Don'ts

### Do
- **Embrace Asymmetry:** Align a headline to the left and the body text to a slightly offset right-hand column to create an editorial feel.
- **Use Tonal Shifting:** Transition between `surface` and `surface_dim` to signify a change in content context.
- **Prioritize Breathing Room:** Use the `20` (7rem) and `24` (8.5rem) spacing tokens for top/bottom padding in hero sections.

### Don't
- **Don't use 1px Borders:** Never "box" content. If it feels messy, you need more white space, not more lines.
- **Don't use Pure Black:** Avoid `#000000`. Use `on_background` (#181c20) for high contrast and `on_surface_variant` for general reading.
- **Don't Over-Round:** Stick to the `xl` (0.75rem) or `md` (0.375rem) tokens. Avoid "pill" shapes unless using the `full` token for small tags or chips.