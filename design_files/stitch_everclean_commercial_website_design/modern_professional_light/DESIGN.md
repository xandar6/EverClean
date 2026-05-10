---
name: Modern Professional Light
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#45464d'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#76777d'
  outline-variant: '#c6c6cd'
  surface-tint: '#565e74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#131b2e'
  on-primary-container: '#7c839b'
  inverse-primary: '#bec6e0'
  secondary: '#006b5f'
  on-secondary: '#ffffff'
  secondary-container: '#6df5e1'
  on-secondary-container: '#006f64'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#121e1c'
  on-tertiary-container: '#7a8684'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#71f8e4'
  secondary-fixed-dim: '#4fdbc8'
  on-secondary-fixed: '#00201c'
  on-secondary-fixed-variant: '#005048'
  tertiary-fixed: '#d8e5e2'
  tertiary-fixed-dim: '#bcc9c6'
  on-tertiary-fixed: '#121e1c'
  on-tertiary-fixed-variant: '#3d4947'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  headline-xl:
    fontFamily: Manrope
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.2'
  headline-lg:
    fontFamily: Manrope
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Manrope
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  section-padding-desktop: 120px
  section-padding-mobile: 64px
  gutter: 24px
  container-max-width: 1200px
---

## Brand & Style

This design system is built on the pillars of **Trust, Clarity, and Vitality**. Reimagined for a premium commercial cleaning service in a high-tech era, the visual language adopts a **Corporate Modern Light** aesthetic. It moves away from the clinical "industrial" look of traditional companies toward a sophisticated, pristine workspace feel that is bright, airy, and professional.

The goal is to evoke the feeling of a sunlit, high-end environment maintained with absolute precision. By utilizing crisp white surfaces and a professional navy-and-teal palette, the system communicates a dependable, elite presence that is technologically advanced. The interface feels "open" and "meticulous," mirroring the high-standard, detail-oriented results of the service provided.

## Colors

The palette is anchored by **Deep Navy**, representing stability and professional commercial standards. This is contrasted by **Fresh Teal**, which acts as the "EverClean" signal—energy, sanitation, and eco-friendliness—shining brightly against a clean, light backdrop.

- **Primary (Deep Navy):** Use for headlines, primary buttons, and core brand identity elements to provide strong contrast against light surfaces.
- **Accent (Fresh Teal):** Use for call-to-actions, success states, and key icons.
- **Background Tones:** 
    - **Surface (White/Off-white):** The default light page background to emphasize cleanliness.
    - **Light Mint (Tertiary):** Used for soft section backgrounds or subtle highlights to break up content rhythm.
    - **Slate (Neutral):** Used for subtle UI dividers and secondary text.
- **Text:** Headings feature high-contrast Deep Navy to maintain authority. Secondary text uses Slate neutrals to ensure readability without being as harsh as pure black.

## Typography

This design system utilizes a dual-font approach to balance character with functionality. **Manrope** is used for headlines to provide a modern, slightly geometric personality that feels friendly yet structured. **Inter** is used for all body text and labels to ensure maximum readability and a systematic, clean feel.

To emphasize the "clean" aesthetic, headings feature generous line heights and significant bottom margins. Body text is set with an open leading (1.6) to allow for easy scanning. Use `label-sm` in all-caps for small category tags to create a professional "utility" look. Dark text on light backgrounds is optimized for high legibility across all digital touchpoints.

## Layout & Spacing

The layout follows a **Fixed Grid** model on desktop, centering content within a 1200px container to maintain a "contained and tidy" feel, reflecting the organized nature of the service.

- **Grid:** A 12-column grid with 24px gutters.
- **Section Rhythm:** Use subtle shifts between pure white backgrounds and the Light Mint tertiary color for full-width sections to create a visual "breath" between different content blocks.
- **Whitespace:** Vertical margins between major sections are aggressive (120px) to reinforce the premium, "uncluttered" nature of the brand.
- **Mobile:** Transition to a single-column layout with 20px side margins and reduced vertical section padding (64px).

## Elevation & Depth

Hierarchy is established through **Soft Ambient Shadows** and **Tonal Layering** to create a sense of organized depth without clutter.

- **Soft Depth:** Use highly diffused, low-opacity shadows (e.g., `box-shadow: 0 10px 30px rgba(15, 23, 42, 0.08)`) to lift cards and modals off the background.
- **Surface Tiers:**
    - **Level 0 (Background):** Pure White or lightest neutral.
    - **Level 1 (Cards):** White surfaces with a soft shadow or a 1px border using a very light neutral.
    - **Level 2 (Modals/Popovers):** Higher elevation with more pronounced shadows.
- **Interactive States:** On hover, cards should subtly lift (shadow increase) or gain a teal border to provide tactile feedback.

## Shapes

The shape language is defined by **large, approachable radii**. This softens the corporate "hardness" of the color scheme, making the brand feel more accessible and modern.

- **Component Radius:** Buttons and input fields use a standard `0.5rem` radius.
- **Container Radius:** Cards and large content blocks use `rounded-xl` (1.5rem) to create a distinctive, friendly frame.
- **Iconography:** Use line icons with a "Round" cap and join setting. Stroke weight should remain consistent at 2px.

## Components

- **Buttons:** 
    - **Primary:** Solid Deep Navy background with white text for maximum authority.
    - **CTA:** Solid Fresh Teal for "Book Now" or high-priority actions.
    - **Secondary:** Transparent with Deep Navy text and border.
- **Cards:** White surfaces, `rounded-xl` corners, and 1px muted borders or soft shadows. Content inside cards should have a minimum of 32px padding.
- **Input Fields:** Light grey background with a subtle bottom border, transitioning to a Teal border on focus.
- **Service Chips:** Use the Fresh Teal at 10% opacity with solid Teal text for category tags.
- **Visual Rhythm Elements:** Use "Clean Line Icons"—simple 2px stroke illustrations in Teal to act as bullet points for feature lists, providing a splash of color against the light surfaces.