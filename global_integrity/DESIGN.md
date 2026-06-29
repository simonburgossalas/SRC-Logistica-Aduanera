---
name: Global Integrity
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#434653'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#747684'
  outline-variant: '#c4c6d5'
  surface-tint: '#2d58bf'
  primary: '#002975'
  on-primary: '#ffffff'
  primary-container: '#003da5'
  on-primary-container: '#98b1ff'
  inverse-primary: '#b4c5ff'
  secondary: '#a33e00'
  on-secondary: '#ffffff'
  secondary-container: '#fe6500'
  on-secondary-container: '#541d00'
  tertiary: '#213145'
  on-tertiary: '#ffffff'
  tertiary-container: '#37475c'
  on-tertiary-container: '#a5b5ce'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174b'
  on-primary-fixed-variant: '#033ea6'
  secondary-fixed: '#ffdbcd'
  secondary-fixed-dim: '#ffb596'
  on-secondary-fixed: '#360f00'
  on-secondary-fixed-variant: '#7c2e00'
  tertiary-fixed: '#d3e4fe'
  tertiary-fixed-dim: '#b7c8e1'
  on-tertiary-fixed: '#0b1c30'
  on-tertiary-fixed-variant: '#38485d'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  display-lg:
    fontFamily: Poppins
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Poppins
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Poppins
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: Poppins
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
  label-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  code-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 18px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style

The design system is engineered for a leading logistics and customs agency, prioritizing **reliability, precision, and global scale**. The brand personality is authoritative yet dynamic, reflecting the speed of international trade and the rigorous standards of customs compliance.

The visual style is **Modern Corporate**, utilizing a structured grid, high-contrast typography, and a "precision-engineered" aesthetic. Key visual motifs include:
- **Kinetic Energy:** Subtle use of the secondary orange to highlight action points and movement.
- **Architectural Clarity:** Heavy use of whitespace to separate complex data sets, ensuring information is digestible.
- **Atmospheric Depth:** High-impact photography of freight and ports, treated with professional blue overlays to maintain brand consistency and legibility of overlaid text.
- **Iconographic Precision:** Sharp, stroke-based icons representing air, sea, and land logistics.

## Colors

The palette is anchored by **Professional Blue (#003DA5)**, evoking institutional trust and maritime heritage. **Energetic Orange (#FF6600)** serves as a high-visibility accent color, reserved for calls to action, status alerts, and tracking indicators.

- **Primary:** Used for headers, primary buttons, and brand-critical iconography.
- **Secondary:** Used sparingly for emphasis, "Live" tracking states, and urgent notifications.
- **Neutrals:** A range of Cool Slates and Light Grays provide a clean canvas, reducing cognitive load in data-heavy logistics dashboards.
- **Overlays:** A 60-80% opacity blue gradient overlay is applied to all hero imagery to ensure white text maintains WCAG AA contrast ratios.

## Typography

This design system employs a pairing of **Poppins** for expressive, authoritative headings and **Inter** for highly legible body and data text.

- **Headlines:** Set in Poppins with tight letter-spacing for a modern, "locked-in" professional look. Bold weights (600-700) are used to establish clear hierarchy.
- **Body & UI:** Inter is used for its exceptional readability in small sizes, particularly critical for shipping manifests, customs forms, and tracking numbers.
- **Numerical Data:** For tracking IDs and container codes, use the medium weight of Inter to ensure individual characters remain distinct.

## Layout & Spacing

The design system utilizes a **12-column fluid grid** for desktop and a **4-column grid** for mobile. 

- **Grid Logic:** Content is organized into modular "cargo blocks." On desktop, main dashboard content spans 8 or 9 columns, with a 3-column sidebar for quick-actions or tracking summaries.
- **Rhythm:** An 8px linear scale governs all padding and margins. 
- **Density:** High-density layouts are permitted for data tables and logistics logs, but marketing and landing pages must utilize the `lg` (48px) and `xl` (80px) vertical spacing tokens to maintain a premium feel.

## Elevation & Depth

To maintain a crisp, professional aesthetic, this design system avoids heavy shadows. Instead, it uses **Tonal Layers** and **Soft Ambient Shadows**.

- **Surface Tiers:** Backgrounds use `#F8FAFC`, while primary content cards use `#FFFFFF`.
- **Shadow Profile:** When used (primarily for active cards or floating navigation), shadows are ultra-diffused: `0px 4px 20px rgba(0, 61, 165, 0.08)`. The slight blue tint in the shadow maintains brand harmony.
- **Borders:** Low-contrast 1px borders (`#E2E8F0`) are the primary method of separation for table rows and input fields.

## Shapes

The shape language is **Soft (0.25rem)**. This subtle rounding suggests approachability without sacrificing the disciplined, "square" look expected of a logistics institution.

- **Buttons & Inputs:** Use the base 4px (0.25rem) radius.
- **Container Cards:** Use the `rounded-lg` (8px / 0.5rem) radius to frame large content blocks.
- **Tracking Badges:** May use a full pill-shape (999px) to differentiate them from functional buttons.

## Components

### Buttons
- **Primary:** Solid #003DA5 with white text. High-contrast, rectangular with soft corners.
- **Secondary (Action):** Solid #FF6600 for urgent actions like "Book Shipment" or "Pay Duties."
- **Ghost:** Transparent with #003DA5 border for secondary navigation.

### Input Fields & Search
- Focus states must use a 2px #003DA5 glow.
- Search bars should include a leading "Magnifying Glass" icon and a trailing "Container/Tracking" toggle.

### Tracking Chips
- **In Transit:** Orange background (10% opacity) with Orange text.
- **Delivered:** Green background (10% opacity) with Green text.
- **Customs Hold:** Red background (10% opacity) with Red text.

### Cards
- Standard cards feature a 1px border.
- Hover states on cards should slightly deepen the shadow and transition the border color to Primary Blue.

### Specialized Components
- **Shipment Timeline:** A vertical stepper using the Primary Blue for completed steps and a dashed line for pending segments.
- **Document Preview:** A condensed list item with a PDF icon and a "Download for Customs" secondary action button.