---
name: Venezuela Travel Design System
colors:
  surface: '#fdf8f5'
  surface-dim: '#ddd9d6'
  surface-bright: '#fdf8f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f3ef'
  surface-container: '#f1ede9'
  surface-container-high: '#ece7e4'
  surface-container-highest: '#e6e2de'
  on-surface: '#1c1b1a'
  on-surface-variant: '#3d494d'
  inverse-surface: '#31302e'
  inverse-on-surface: '#f4f0ec'
  outline: '#6d797e'
  outline-variant: '#bcc9ce'
  surface-tint: '#00677d'
  primary: '#00677d'
  on-primary: '#ffffff'
  primary-container: '#00b4d8'
  on-primary-container: '#00414f'
  inverse-primary: '#4cd6fb'
  secondary: '#7d5800'
  on-secondary: '#ffffff'
  secondary-container: '#ffb702'
  on-secondary-container: '#6b4b00'
  tertiary: '#2c694e'
  on-tertiary: '#ffffff'
  tertiary-container: '#74b293'
  on-tertiary-container: '#00442d'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#b3ebff'
  primary-fixed-dim: '#4cd6fb'
  on-primary-fixed: '#001f27'
  on-primary-fixed-variant: '#004e5f'
  secondary-fixed: '#ffdea9'
  secondary-fixed-dim: '#ffba27'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5e4100'
  tertiary-fixed: '#b1f0ce'
  tertiary-fixed-dim: '#95d4b3'
  on-tertiary-fixed: '#002114'
  on-tertiary-fixed-variant: '#0e5138'
  background: '#fdf8f5'
  on-background: '#1c1b1a'
  surface-variant: '#e6e2de'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 64px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '800'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.4'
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
  label-md:
    fontFamily: Hanken Grotesk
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
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 48px
---

## Brand & Style
The design system is engineered to evoke the breathtaking scale and vibrant energy of the Venezuelan landscape. It targets international travelers seeking a blend of high-end adventure and pristine natural beauty. 

The aesthetic is **High-Contrast / Modern**, characterized by large-scale immersive photography framed by clean, structured UI elements. By balancing professional reliability with the raw, rhythmic energy of the Caribbean and the Amazon, the design system ensures that the destination remains the protagonist while the interface provides a sophisticated, effortless journey.

## Colors
The palette is derived from the natural biomes of Venezuela.
- **Primary (Caribbean Turquoise):** Used for primary actions and active states, representing the waters of Los Roques.
- **Secondary (Sun Yellow):** Used for highlights, ratings, and urgent call-to-actions, bringing warmth and energy.
- **Tertiary (Jungle Green):** Used for nature-focused badges, ecological information, and deep background accents.
- **Neutral (Deep Earth):** A sophisticated near-black brown used for typography and high-contrast grounding elements.

The background is primarily a crisp white or very light off-white to maintain a professional, airy feel that allows high-saturation photography to "pop."

## Typography
The typography system pairs **Plus Jakarta Sans** for headlines to convey a modern, welcoming, and optimistic tone, with **Hanken Grotesk** for body text to ensure maximum legibility and a sharp, professional finish.

Large display sizes should be used sparingly for "hero" moments, such as showcasing Salto Ángel. All labels and secondary metadata utilize a slight letter-spacing increase and semi-bold weights to maintain hierarchy against vibrant imagery.

## Layout & Spacing
The design system utilizes a **fixed grid** approach for desktop to create an editorial, magazine-like feel, while transitioning to a fluid, high-margin layout for mobile. 

- **Grid:** 12-column system on desktop, 4-column on mobile.
- **Rhythm:** Spacing follows an 8px base unit. Section vertical padding should be generous (80px to 120px) to give the breathtaking landscapes room to breathe.
- **Depth:** Content cards and modules should use negative space rather than heavy lines to separate sections.

## Elevation & Depth
To maintain a modern and professional appearance, this design system avoids heavy shadows. Instead, it utilizes **Tonal Layers** and **Soft Ambient Shadows**.

- **Surface Levels:** The primary background is the lowest level. Cards and interactive modules sit on "Level 1" with a barely-perceptible, wide-diffusion shadow (0px 4px 20px, 5% opacity of the Neutral color).
- **Glassmorphism:** Navigation bars and image overlays should use a subtle backdrop blur (12px) with a semi-transparent white tint (70% opacity) to maintain legibility over complex photographic backgrounds.
- **Interactions:** Upon hover, elements should elevate slightly with a more defined shadow to provide tactile feedback.

## Shapes
The shape language is **Rounded (Level 2)**. This specific radius (0.5rem / 8px for standard components) balances the organic curves of nature with the precision of modern architecture. 

- **Images:** Should feature rounded corners to soften the "frame" of the landscape.
- **Buttons:** Use the standard 8px radius. Do not use fully pill-shaped buttons as they can feel too "app-like" and reduce the professional editorial tone.

## Components
Consistent component styling ensures the interface remains intuitive while the content remains spectacular.

- **Buttons:** Primary buttons use the Caribbean Turquoise background with white text. Secondary buttons use a Deep Earth outline with no fill.
- **Cards:** Travel destination cards feature full-bleed imagery with a gradient overlay at the bottom to ensure white text legibility. The title and a "Sun Yellow" price tag or rating should be the primary visual anchors.
- **Input Fields:** Fields use a 1px solid Deep Earth border at 20% opacity, moving to 100% opacity on focus. Labels are always placed above the field in **label-md** style.
- **Chips/Badges:** Small, high-contrast badges (e.g., "UNESCO Site", "Beach", "Mountain") use the Tertiary Jungle Green or Secondary Sun Yellow to categorize locations.
- **Navigation:** A clean, top-aligned bar using the glassmorphism style defined in the Elevation section, ensuring it remains visible regardless of the scroll position over varying landscape colors.