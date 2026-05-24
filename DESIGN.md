---
name: Lumora Luxe
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1b1c1c'
  surface-container: '#1f2020'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e4e2e1'
  on-surface-variant: '#d0c5af'
  inverse-surface: '#e4e2e1'
  inverse-on-surface: '#303030'
  outline: '#99907c'
  outline-variant: '#4d4635'
  surface-tint: '#e9c349'
  primary: '#f2ca50'
  on-primary: '#3c2f00'
  primary-container: '#d4af37'
  on-primary-container: '#554300'
  inverse-primary: '#735c00'
  secondary: '#c9c6c5'
  on-secondary: '#313030'
  secondary-container: '#4a4949'
  on-secondary-container: '#bab8b7'
  tertiary: '#d1cec7'
  on-tertiary: '#31312b'
  tertiary-container: '#b5b3ac'
  on-tertiary-container: '#464540'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffe088'
  primary-fixed-dim: '#e9c349'
  on-primary-fixed: '#241a00'
  on-primary-fixed-variant: '#574500'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c9c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474646'
  tertiary-fixed: '#e5e2db'
  tertiary-fixed-dim: '#c9c6bf'
  on-tertiary-fixed: '#1c1c17'
  on-tertiary-fixed-variant: '#474741'
  background: '#131313'
  on-background: '#e4e2e1'
  surface-variant: '#353535'
  champagne-gold: '#D4AF37'
  matte-black: '#0B0B0B'
  deep-charcoal: '#1A1A1A'
  soft-ivory: '#F9F6EE'
  warm-white: '#FFFFFF'
  success-green: '#16A34A'
typography:
  display-hero:
    fontFamily: Playfair Display
    fontSize: 84px
    fontWeight: '700'
    lineHeight: 92px
    letterSpacing: -0.02em
  display-hero-mobile:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 54px
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '400'
    lineHeight: 56px
    letterSpacing: 0.05em
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '400'
    lineHeight: 40px
    letterSpacing: 0.03em
  body-lg:
    fontFamily: Montserrat
    fontSize: 18px
    fontWeight: '300'
    lineHeight: 28px
    letterSpacing: 0.01em
  body-md:
    fontFamily: Montserrat
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: 0.01em
  label-caps:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.2em
  button-text:
    fontFamily: Montserrat
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.1em
spacing:
  unit: 8px
  container-max-width: 1440px
  gutter: 24px
  margin-desktop: 80px
  margin-mobile: 24px
  section-padding: 120px
---

## Brand & Style

The design system is engineered to evoke an atmosphere of exclusive, cinematic luxury. It targets a sophisticated audience that values sensory storytelling, craftsmanship, and the quiet confidence of high-end fragrance. The visual narrative is "Invisible Elegance"—where the UI acts as a refined gallery space for the product imagery.

The design style is a hybrid of **Minimalism** and **Glassmorphism**, infused with **Cinematic Lighting**. We utilize expansive whitespace (spatial breathing room), high-contrast tonal layering, and sophisticated translucent surfaces to create depth without clutter. The interface should feel as light and ethereal as a fragrance note, yet as grounded as a heavy glass perfume flacon.

## Colors

The palette is anchored in a "Midnight & Gold" theme. 

- **Primary (Champagne Gold):** Used sparingly for interactive elements, thin-stroke borders, and iconography to denote premium value.
- **Secondary (Matte Black):** The foundation of the dark-mode experience, providing a deep, infinite canvas that makes product photography "pop."
- **Neutral (Deep Charcoal & Ivory):** Charcoal provides soft contrast for surface elevations, while Ivory is reserved for high-readability body text.

**Gradients & Blurs:** Use a radial gradient for background surfaces: `Radial-Gradient(at top left, #1A1A1A, #0B0B0B)`. Glassmorphic components utilize a 15% opacity Ivory fill with a 20px backdrop blur and a 0.5px Gold border at 30% opacity.

## Typography

The typographic hierarchy relies on the tension between the classic, high-contrast **Playfair Display** (Serif) and the geometric, modern **Montserrat** (Sans-Serif).

- **Headlines:** Must be set with generous tracking (letter spacing) to convey an editorial feel. Display sizes should use bold weights for "Cinematic Hero" moments, while standard section headings should remain regular weight for elegance.
- **Body:** Use the Light (300) or Regular (400) weight of Montserrat to maintain a clean, breathable aesthetic.
- **Labels:** Always use uppercase with significant tracking (`0.2em`) to differentiate functional metadata from narrative content.

## Layout & Spacing

This design system employs a **Fixed Grid** model for desktop to maintain strict editorial control over visual balance, transitioning to a **Fluid Grid** for mobile devices.

- **Grid:** 12-column system with a 24px gutter.
- **Vertical Rhythm:** A strict 8px baseline grid ensures alignment.
- **Whitespace:** Use "Luxury Padding" (minimum 120px) between major sections to prevent visual fatigue and reinforce the premium positioning.
- **Responsive Behavior:** On mobile, margins reduce to 24px, and split-screen layouts stack vertically, with imagery always preceding text to maintain the "visual first" priority.

## Elevation & Depth

Hierarchy is established through **Tonal Layering** and **Glassmorphic Blurs** rather than traditional heavy shadows.

- **Level 0 (Base):** Matte Black (#0B0B0B).
- **Level 1 (Cards/Overlays):** Deep Charcoal (#1A1A1A) with a subtle 0.5px Champagne Gold inner stroke.
- **Level 2 (Modals/Navigation):** Glassmorphic surface (15% Ivory fill, 20px blur).
- **Interactive Depth:** When hovered, elements should not "lift" with shadows but rather "glow" with a subtle Gold outer-bloom (Blur: 15px, Spread: -5px) or scale slightly (1.02x) to simulate a physical lens focus.

## Shapes

The design system utilizes **Sharp (0px)** corners for a sophisticated, architectural feel that mimics high-end packaging and glass perfume bottles. 

**Exceptions:** 
- **Pill-shaped elements (Radius: 100px):** Reserved exclusively for high-priority Call-to-Action buttons and specific "Scent Tag" chips to provide a tactile, organic contrast to the rigid grid.
- **Product Containers:** Always sharp-edged to maintain a "framed" gallery appearance.

## Components

- **Buttons:** Primary buttons are pill-shaped with a solid Champagne Gold fill and Black text. Secondary buttons are rectangular with a 1px Gold border and transparent background. Both use a "slow-burn" hover transition (400ms) that fills the background or increases the border glow.
- **Product Cards:** Full-bleed imagery with no visible borders. On hover, the image scales subtly, and a glassmorphic overlay slides up from the bottom containing the price and "Add to Bag" label in `label-caps`.
- **Navigation:** A fixed top-bar. Initially 100% transparent; upon scroll, it transitions to a glassmorphic state with a 1px Gold bottom border.
- **Input Fields:** Minimalist design—only a bottom border (1px Ivory). Labels float above the line in `label-caps` when the field is active.
- **Icons:** Use ultra-thin (1pt) stroke weights in Champagne Gold. Avoid solid fills; icons should feel like delicate wireframes.
- **Progress Indicators:** Use thin, horizontal gold lines for carousels and page loaders to maintain the "Fine Line" aesthetic.