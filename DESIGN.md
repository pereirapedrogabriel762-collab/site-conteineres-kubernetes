---
name: Nexus Infrastructure
colors:
  surface: '#0b1326'
  surface-dim: '#0b1326'
  surface-bright: '#31394d'
  surface-container-lowest: '#060e20'
  surface-container-low: '#131b2e'
  surface-container: '#171f33'
  surface-container-high: '#222a3d'
  surface-container-highest: '#2d3449'
  on-surface: '#dae2fd'
  on-surface-variant: '#bcc9cd'
  inverse-surface: '#dae2fd'
  inverse-on-surface: '#283044'
  outline: '#869397'
  outline-variant: '#3d494c'
  surface-tint: '#4cd7f6'
  primary: '#4cd7f6'
  on-primary: '#003640'
  primary-container: '#06b6d4'
  on-primary-container: '#00424f'
  inverse-primary: '#00687a'
  secondary: '#7bd0ff'
  on-secondary: '#00354a'
  secondary-container: '#00a6e0'
  on-secondary-container: '#00374d'
  tertiary: '#bdc2ff'
  on-tertiary: '#131e8c'
  tertiary-container: '#959fff'
  on-tertiary-container: '#232d98'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#acedff'
  primary-fixed-dim: '#4cd7f6'
  on-primary-fixed: '#001f26'
  on-primary-fixed-variant: '#004e5c'
  secondary-fixed: '#c4e7ff'
  secondary-fixed-dim: '#7bd0ff'
  on-secondary-fixed: '#001e2c'
  on-secondary-fixed-variant: '#004c69'
  tertiary-fixed: '#e0e0ff'
  tertiary-fixed-dim: '#bdc2ff'
  on-tertiary-fixed: '#000767'
  on-tertiary-fixed-variant: '#2f3aa3'
  background: '#0b1326'
  on-background: '#dae2fd'
  surface-variant: '#2d3449'
  slate-900: '#0F172A'
  slate-800: '#1E293B'
  slate-700: '#334155'
  slate-400: '#94A3B8'
  slate-50: '#F8FAFC'
  success-cyan: '#22D3EE'
  warning-amber: '#F59E0B'
  error-rose: '#F43F5E'
typography:
  headline-xl:
    fontFamily: Inter
    fontSize: 60px
    fontWeight: '800'
    lineHeight: 72px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 30px
    fontWeight: '700'
    lineHeight: 38px
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  section-gap: 120px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

This design system is engineered for the mission-critical world of Kubernetes and DevOps consultancy. The brand personality is **authoritative, technical, and high-stakes**, designed to instill absolute confidence in enterprise CTOs and Engineering Leads. 

The visual style is **Corporate / Modern** with a lean toward **High-Contrast Technical**. It avoids unnecessary decoration, focusing instead on data density, legibility, and structural integrity. The aesthetic reflects a "Command Center" feel—stable, secure, and incredibly efficient—while maintaining the accessibility required for a high-end professional services firm. 

Key principles include:
- **Precision:** Perfect alignment and consistent mathematical spacing.
- **Clarity:** High-contrast typography and clear visual hierarchy for complex technical data.
- **Security:** A solid, grounded feel through deep background tones and structural borders.

## Colors

The palette is anchored in **Deep Slate Blues** to represent stability and the "black box" of backend infrastructure. The primary **Tech Cyan** acts as a beacon, highlighting interactive elements and critical paths.

- **Primary (Cyan):** Used for primary CTAs, active states, and brand-critical highlights.
- **Secondary/Tertiary (Sky & Indigo):** Used for data visualization gradients and subtle category distinctions in technical documentation.
- **Neutral (Slate):** The foundation. `slate-900` is the default background; `slate-800` is used for elevated surface containers like cards.
- **Functional Colors:** High-saturation tones are reserved for status indicators (Success, Warning, Error) to ensure they are immediately recognizable against the dark UI.

## Typography

This design system uses **Inter** for all primary communication to ensure maximum readability across technical documentation and marketing copy. **JetBrains Mono** is introduced for labels, tags, and technical metrics to lean into the DevOps aesthetic.

- **Headlines:** Use tight letter-spacing and heavy weights to command attention.
- **Body:** Generous line-heights are maintained for long-form technical explanations.
- **Mono Labels:** All "chips," "tags," and small data points must use JetBrains Mono to differentiate them from prose.
- **Contrast:** Utilize `slate-50` for headlines and `slate-400` for secondary body text to create a natural hierarchy.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy for desktop to ensure data and metrics remain structured and predictable. 

- **Grid:** 12-column grid with 24px gutters.
- **Vertical Rhythm:** A strict 8px base unit (2-4-8-16-32-64).
- **Reflow:** On mobile, margins shrink to 16px and the grid collapses to a single column. Section gaps reduce from 120px to 64px to maintain momentum.
- **Density:** High information density is encouraged in technical sections, while marketing sections (Hero, Solutions) utilize more generous "stack-lg" spacing.

## Elevation & Depth

To maintain a secure, professional feel, depth is communicated through **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows.

- **Surface 0 (Background):** `slate-900`. Used for the page body.
- **Surface 1 (Containers):** `slate-800`. Used for cards and sections. 
- **Borders:** All containers use a 1px border of `slate-700`. This creates a crisp, "blueprinted" look.
- **Active State Elevation:** Only interactive elements (cards on hover, buttons) receive an **Ambient Shadow**: a subtle, 12px blur using the primary cyan color at 10% opacity to simulate a digital glow.

## Shapes

The shape language is **Soft (0.25rem)**. This slight rounding takes the edge off the technical aesthetic, making the product feel modern and refined rather than dated or brutalist.

- **Small Components:** 4px (0.25rem) for checkboxes, inputs, and small buttons.
- **Large Components:** 8px (0.5rem) for cards and modals.
- **Interactive Logic:** Roundedness remains consistent across all states; do not use pill-shapes as they conflict with the structured, enterprise nature of the brand.

## Components

### Buttons
- **Primary:** Background `primary-cyan`, text `slate-900`, bold Inter. No gradient.
- **Secondary/Micro CTA:** Border `slate-700`, text `slate-50`. On hover, border becomes `primary-cyan`.
- **States:** Hover states should involve a subtle brightness increase (10%) or the cyan outer glow described in Elevation.

### Cards
- **Technical Cards:** `slate-800` background, 1px `slate-700` border. Icons should be `primary-cyan`.
- **Solution Grid:** Cards should have a fixed aspect ratio where possible to maintain the grid's visual stability.

### Chips & Tags
- Used for "Technologies" (e.g., Kubernetes, Terraform).
- **Style:** `slate-700` background, `slate-400` JetBrains Mono text. 4px radius.

### Input Fields
- Dark background (`slate-900`), 1px `slate-700` border.
- On focus: border changes to `primary-cyan`.

### Data Visualization
- Lines and bars should use the `primary`, `secondary`, and `tertiary` colors.
- Background grids within charts should use very low-opacity `slate-700`.