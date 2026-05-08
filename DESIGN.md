---
name: Skye High-End Estate
colors:
  surface: '#f7f9fc'
  surface-dim: '#d8dadd'
  surface-bright: '#f7f9fc'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f7'
  surface-container: '#eceef1'
  surface-container-high: '#e6e8eb'
  surface-container-highest: '#e0e3e6'
  on-surface: '#191c1e'
  on-surface-variant: '#434750'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f4'
  outline: '#747781'
  outline-variant: '#c4c6d1'
  surface-tint: '#3e5e99'
  primary: '#002455'
  on-primary: '#ffffff'
  primary-container: '#153a74'
  on-primary-container: '#87a6e7'
  inverse-primary: '#adc6ff'
  secondary: '#795921'
  on-secondary: '#ffffff'
  secondary-container: '#fdd08d'
  on-secondary-container: '#785720'
  tertiary: '#252626'
  on-tertiary: '#ffffff'
  tertiary-container: '#3b3b3b'
  on-tertiary-container: '#a7a5a5'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#adc6ff'
  on-primary-fixed: '#001a41'
  on-primary-fixed-variant: '#234580'
  secondary-fixed: '#ffddae'
  secondary-fixed-dim: '#ebc07e'
  on-secondary-fixed: '#281800'
  on-secondary-fixed-variant: '#5e410b'
  tertiary-fixed: '#e4e2e1'
  tertiary-fixed-dim: '#c8c6c6'
  on-tertiary-fixed: '#1b1c1c'
  on-tertiary-fixed-variant: '#474747'
  background: '#f7f9fc'
  on-background: '#191c1e'
  surface-variant: '#e0e3e6'
typography:
  display-xl:
    fontFamily: Montserrat
    fontSize: 72px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: EB Garamond
    fontSize: 20px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: EB Garamond
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.0'
    letterSpacing: 0.15em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 32px
  margin-edge: 64px
  section-gap: 120px
---

## Brand & Style

This design system is built upon the pillars of architectural precision, exclusivity, and editorial elegance. It targets an affluent demographic seeking more than a residence—they seek a legacy. The visual language is rooted in **Minimalism** with a focus on high-quality whitespace and structural balance.

The emotional response should be one of quiet confidence and institutional trust. By utilizing a "less is more" philosophy, the UI allows high-resolution architectural photography to act as the primary storyteller, while the interface provides a sophisticated, unobtrusive framework. Elements are organized with a rigorous sense of alignment, drawing inspiration from premium lifestyle publications and modern architectural blueprints.

## Colors

The palette is a curated selection of tones that evoke stability and opulence. 

- **Primary Deep Navy (#153A74):** Used for primary navigation, footers, and authoritative accents. It provides a more nuanced depth than pure black.
- **Secondary Gold (#C59D5F):** Reserved for high-value highlights, call-to-action borders, and signature iconography. It must be used sparingly to maintain its "premium" status.
- **Tertiary Charcoal (#333333):** The primary color for text and structural lines, offering a softer alternative to black that enhances readability.
- **Neutral Mist (#F5F7FA):** Used for section backgrounds to create subtle differentiation from the crisp white base without sacrificing the "airy" feel.

The default color mode is **light**, prioritizing a bright, gallery-like atmosphere.

## Typography

This design system employs a sophisticated typographic hierarchy that bridges modern corporate authority and classical literary elegance. 

**Montserrat** is used for all headings and labels. Its geometric clarity provides the "authoritative sans-serif" look required for a premium brand. For display sizes, tight tracking and heavy weights are preferred to create impact.

**EB Garamond** serves as the body typeface. This choice injects a sense of history, luxury, and warmth into the text-heavy sections (such as property descriptions), ensuring high readability while maintaining a high-end editorial feel.

**Label Caps** are a specific utility style used for tags, categories, and small navigation links, always rendered in uppercase with generous letter spacing.

## Layout & Spacing

This design system utilizes a **Fixed Grid** approach for desktop views to ensure a curated, centered experience that feels like a physical portfolio. 

- **Grid:** A 12-column grid with wide 32px gutters.
- **Sectioning:** Vertical rhythm is defined by significant "breathable" gaps (120px+) between major sections to emphasize exclusivity and prevent visual clutter.
- **Safe Zones:** Content containers should never exceed 1280px, centered on the viewport, creating a stable and controlled reading environment even on ultra-wide monitors.
- **Alignment:** Strict adherence to left-aligned typography for body text, while display headings may occasionally be centered for dramatic impact in hero sections.

## Elevation & Depth

Visual hierarchy in this design system is achieved through **Tonal Layers** and **Ambient Shadows** rather than aggressive elevation.

- **The Surface:** Surfaces are primarily flat, crisp white. Depth is indicated by the transition from white to the Neutral Mist (#F5F7FA) background.
- **Shadows:** When used for property cards or dropdowns, shadows must be extremely soft and diffused (e.g., `box-shadow: 0 10px 40px rgba(21, 58, 116, 0.05)`). The shadow should be slightly tinted with the Primary Navy to keep it integrated with the palette.
- **Lines:** Use ultra-thin (1px) borders in high-transparency Charcoal or Gold to define boundaries without adding visual weight.

## Shapes

The shape language is primarily **Soft (0.25rem)**. 

Sharp corners (0px) are used for large structural elements like section dividers and full-width images to maintain an architectural feel. However, interactive elements like buttons and input fields utilize a subtle 4px (Soft) radius to ensure the UI feels modern and accessible rather than cold or aggressive. 

Avoid circles or pill shapes unless used for very specific functional icons; the overall aesthetic should remain rectilinear and structured.

## Components

### Buttons
Primary buttons use a solid Deep Navy background with white Montserrat text in all-caps. The hover state should subtly shift to the Gold tone. Secondary buttons are "ghost" style with a 1px Gold border and Gold text.

### Input Fields
Inputs should be minimalist, featuring only a bottom border of 1px Charcoal. Labels should use the **label-caps** typography style, positioned above the line. Error states are indicated by a subtle shift to a muted red, never breaking the geometric harmony.

### Cards
Property cards are the core component. They feature a full-bleed image at the top with a generous padding area below for text. Price points should always be emphasized using the Secondary Gold in Montserrat.

### Chips/Tags
Used for "Status" (e.g., For Sale, Sold). These should be small, rectangular with a 2px radius, using a light tint of the Primary Navy with dark Navy text.

### Navigation
The header should be transparent on hero sections, transitioning to a solid white background with a subtle Navy bottom border upon scroll. Link items use Montserrat Medium with an animated underline effect on hover.