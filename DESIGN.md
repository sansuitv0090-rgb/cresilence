---
name: Cresilience Sustainable Interior System
colors:
  surface: '#fbf9f4'
  surface-dim: '#dbdad5'
  surface-bright: '#fbf9f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3ee'
  surface-container: '#f0eee9'
  surface-container-high: '#eae8e3'
  surface-container-highest: '#e4e2dd'
  on-surface: '#1b1c19'
  on-surface-variant: '#444841'
  inverse-surface: '#30312e'
  inverse-on-surface: '#f2f1ec'
  outline: '#747870'
  outline-variant: '#c4c8bf'
  surface-tint: '#52634d'
  primary: '#40513c'
  on-primary: '#ffffff'
  primary-container: '#586953'
  on-primary-container: '#d5e8cc'
  inverse-primary: '#b9ccb1'
  secondary: '#6b5d3e'
  on-secondary: '#ffffff'
  secondary-container: '#f2ddb7'
  on-secondary-container: '#706142'
  tertiary: '#4c4c4c'
  on-tertiary: '#ffffff'
  tertiary-container: '#656464'
  on-tertiary-container: '#e4e1e1'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d5e8cd'
  primary-fixed-dim: '#b9ccb1'
  on-primary-fixed: '#101f0e'
  on-primary-fixed-variant: '#3b4b37'
  secondary-fixed: '#f5e0ba'
  secondary-fixed-dim: '#d8c49f'
  on-secondary-fixed: '#241a03'
  on-secondary-fixed-variant: '#534529'
  tertiary-fixed: '#e4e2e1'
  tertiary-fixed-dim: '#c8c6c6'
  on-tertiary-fixed: '#1b1c1c'
  on-tertiary-fixed-variant: '#474747'
  background: '#fbf9f4'
  on-background: '#1b1c19'
  surface-variant: '#e4e2dd'
typography:
  display-lg:
    fontFamily: Sora
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Sora
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Sora
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.0'
    letterSpacing: 0.1em
  headline-lg-mobile:
    fontFamily: Sora
    fontSize: 28px
    fontWeight: '600'
    lineHeight: '1.2'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 64px
  section-gap: 120px
---

## Brand & Style

The design system is rooted in the intersection of high-end architectural acoustics and environmental stewardship. It targets interior designers and corporate architects who seek sophisticated performance without compromising ecological values. 

The visual style is **Premium Minimalism** with a **Tactile** edge. It avoids the clinical coldness often found in corporate SaaS, instead opting for a warm, grounded aesthetic inspired by natural fibers and earth-toned textiles. The UI should evoke a sense of quietude—mirroring the acoustic benefits of the physical product—through expansive whitespace, soft gradients, and a deliberate rhythm that feels intentional and rhythmic.

## Colors

This color palette is inspired by the raw materials of upcycled textiles and the natural environments they aim to protect. 

- **Primary (Sage/Muted Olive):** Used for primary actions, success states, and brand iconography. It represents the "growth" and "sustainability" aspect of the brand.
- **Secondary (Warm Beige/Gold):** Reserved for high-contrast accents, section highlights, and premium labeling. It provides a "metallic" warmth against the matte surfaces.
- **Surface (Dark Charcoal):** Used specifically for content-heavy cards and footer sections to create depth and a "dark mode" anchor within a light UI.
- **Neutral (Cream/Off-white):** The base canvas. Pure white should be avoided to prevent visual fatigue and maintain the organic, recycled feel.

## Typography

The typography strategy balances bold, geometric structural elements with highly legible functional text.

- **Headlines:** Use **Sora** in uppercase for major section titles to create a rhythmic, architectural feel. The tight letter spacing in large formats conveys precision.
- **Body:** **Hanken Grotesk** provides a clean, contemporary grotesque feel that disappears into the content, ensuring the focus remains on product imagery and technical specs.
- **Accents:** Use the `label-caps` style for small descriptors or "sustainable" badges to provide a technical, tagged aesthetic.

## Layout & Spacing

The layout follows a **Fluid Grid** model with generous margins to enforce the "premium" feel. 

- **Sectioning:** Vertical rhythm is driven by large `section-gap` units (120px+). This "breathing room" prevents the UI from feeling cluttered, mimicking a quiet acoustic space.
- **Grid:** A standard 12-column grid is used for desktop. For product galleries, an asymmetric layout (e.g., 5-column vs 7-column splits) is encouraged to mirror organic textile patterns.
- **Margins:** Large horizontal margins (64px) on desktop pull the eye inward, focusing on the high-quality product photography.

## Elevation & Depth

Depth is conveyed through **Tonal Layering** and **Ambient Shadows** rather than traditional skeuomorphism.

- **The Charcoal Card:** These are the "heavy" elements. They should use a subtle, low-opacity shadow (Color: #000000, Opacity: 15%, Blur: 30px) to appear as if they are floating slightly above the cream background.
- **Secondary Surfaces:** Use very subtle tonal shifts (e.g., a slightly darker beige) to define secondary areas like sidebars or tab containers.
- **Soft Blurs:** Backgrounds can utilize "Acoustic Waves"—large, low-opacity organic blurs that move between #D9C5A0 and #E2E8DE to provide a sense of movement behind the static content.

## Shapes

The shape language reflects the "soft-hard" nature of acoustic panels—structured yet tactile.

- **Corners:** A consistent 0.5rem (8px) radius is applied to standard components. For "Hero" product cards, use `rounded-xl` (24px) to emphasize a softer, more organic feel.
- **Organic Motifs:** Background elements should utilize bezier-curve "fiber" paths or "acoustic wave" patterns. These should be treated as decorative background watermarks (Opacity 5-10%).

## Components

- **Product Cards:** The signature component. Use `tertiary_color` (#3F3F3F) as the background. Text should be `neutral_color` (Cream). Headlines within cards should be `secondary_color` (Gold/Beige).
- **Buttons:** 
  - *Primary:* Muted Olive background with White text. Rounded-pill shape.
  - *Secondary:* Transparent with a 1px Gold border and Gold text.
  - *Tertiary:* Dark Charcoal with White text for a "Heavy" professional look.
- **Navigation:** A minimal top bar with no background blur; use a solid `neutral_color` or transparent background with a thin 1px bottom border in `#D9C5A0` (20% opacity).
- **Input Fields:** Soft beige backgrounds (#F2EEE6) with 0px borders. On focus, transition to a 1px Sage Green bottom border.
- **Chips/Badges:** Use the `label-caps` typography style. Backgrounds should be low-opacity versions of the primary color to indicate sustainable certifications or material types.