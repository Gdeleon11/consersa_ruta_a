---
name: Maritime Industrial Standard
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#43474f'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#747780'
  outline-variant: '#c4c6d0'
  surface-tint: '#3f5f92'
  primary: '#001736'
  on-primary: '#ffffff'
  primary-container: '#002b5c'
  on-primary-container: '#7594cb'
  inverse-primary: '#aac7ff'
  secondary: '#6d5e00'
  on-secondary: '#ffffff'
  secondary-container: '#fedc00'
  on-secondary-container: '#706000'
  tertiary: '#12181e'
  on-tertiary: '#ffffff'
  tertiary-container: '#262d32'
  on-tertiary-container: '#8d949b'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#aac7ff'
  on-primary-fixed: '#001b3e'
  on-primary-fixed-variant: '#264779'
  secondary-fixed: '#ffe251'
  secondary-fixed-dim: '#e4c600'
  on-secondary-fixed: '#211b00'
  on-secondary-fixed-variant: '#524600'
  tertiary-fixed: '#dce3eb'
  tertiary-fixed-dim: '#c0c7ce'
  on-tertiary-fixed: '#161c22'
  on-tertiary-fixed-variant: '#41484e'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
  navy-deep: '#001A35'
  industrial-gray: '#212529'
  safety-yellow: '#FFD700'
  surface-alt: '#EDF0F2'
typography:
  display-lg:
    fontFamily: IBM Plex Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: IBM Plex Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: IBM Plex Sans
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: IBM Plex Sans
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
  label-bold:
    fontFamily: IBM Plex Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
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
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
---

## Brand & Style

The design system is engineered for the heavy-duty world of port logistics—where reliability, safety, and precision are the primary currencies. It communicates a "Corporate Industrial" aesthetic that bridges the gap between institutional stability and modern efficiency.

The visual direction is grounded in **Corporate Modernism** with a heavy emphasis on structural integrity. The design avoids fleeting trends like gradients or glassmorphism in favor of high-contrast layouts, rigid grids, and clear information hierarchy. It is designed to evoke the scale of maritime operations: expansive, organized, and unshakeable.

Key visual pillars include:
- **Solid Foundations:** Use of thick strokes and weighted containers to mirror industrial machinery.
- **Precision:** Mathematical spacing and strict alignment to reflect logistical accuracy.
- **Clarity:** Unobstructed paths for data and task completion, ensuring the UI remains functional under high-stress professional environments.

## Colors

The palette is anchored by **Navy Blue**, representing the maritime sector and institutional trust. This is paired with a high-visibility **Yellow/Gold** accent, utilized sparingly to denote "Action" or "Warning," mirroring safety protocols in industrial environments.

- **Primary (Navy Blue):** The dominant color for headers, primary buttons, and structural navigation. It provides the "solid" base the brand requires.
- **Secondary (Yellow/Gold):** A controlled accent. Use this for critical CTAs, status indicators for "Pending" or "In Progress," and subtle decorative accents that draw the eye.
- **Neutral (Grays/White):** `F8F9FA` serves as the primary background to maintain a "clean" and "legible" workspace, while `212529` is reserved for high-contrast typography.
- **Surface Tones:** Use `EDF0F2` for subtle separation of data tables and container backgrounds to prevent visual fatigue.

## Typography

This design system utilizes a dual-sans-serif approach to maximize legibility and professional tone.

- **IBM Plex Sans** is used for headlines and labels. Its technical, slightly engineered feel matches the industrial nature of the business. Use the "SemiBold" or "Bold" weights for structural hierarchy.
- **Inter** is the workhorse for body copy and data. Its neutral character and high x-height make it ideal for complex logistics reports and long-form information.

**Guidelines:**
- All labels and sub-headers should utilize slight tracking (letter-spacing) when in uppercase to improve readability at small scales.
- Paragraph text should always be left-aligned to maintain the rigid "grid" feel.

## Layout & Spacing

The layout philosophy is a **Fixed Grid** system for desktop, ensuring that information remains grouped and predictable, which is essential for B2B dashboards and logistics portals.

- **Grid Model:** A standard 12-column grid. On desktop, content is contained within a 1280px max-width wrapper.
- **Rhythm:** An 8px linear scale (8, 16, 24, 32, 40, 48, 64) is used for all padding and margins. 
- **Industrial Scale:** Use generous top/bottom padding (64px+) for section transitions in "Logistics Premium" routes to create a sense of scale and importance.
- **Responsive Behavior:** On mobile, columns collapse to a single stack. On tablet, the grid shifts to 6 columns with 16px gutters.

## Elevation & Depth

This design system avoids high-depth shadows to maintain its "Solid" B2B character. Depth is communicated through **Tonal Layers** and **Low-Contrast Outlines**.

- **Surface Tiers:** Use subtle background shifts (White vs. Light Gray) to separate the navigation from the content and the content from the sidebar.
- **Outlines:** Containers and cards should use a 1px solid border (`#DEE2E6`) rather than a shadow. This creates a "blueprinted" or "technical drawing" feel.
- **Interactive States:** Only use a shadow on "Active" or "Hovered" states. These shadows should be tight and low-diffusion (e.g., 4px blur, 10% opacity) to signify a "lift" off the page without appearing soft or "cloud-like."

## Shapes

The shape language is **Soft (0.25rem)**. This provides just enough refinement to feel modern while maintaining the "hard-edged" industrial aesthetic required.

- **Standard Radius:** 4px for buttons, input fields, and small UI components.
- **Container Radius:** 8px (`rounded-lg`) for cards and modal windows.
- **Exceptions:** Status chips or "Pills" can use a full round for distinction, but primary UI elements must remain squared/slightly softened to look "built" rather than "grown."

## Components

### Buttons
- **Primary:** Solid Navy Blue (`#002B5C`) with White text. Bold weight. Minimal 4px corner radius.
- **Secondary/Action:** Solid Yellow (`#FFDD00`) with Navy text. Used only for the most important conversion point on a page.
- **Ghost:** Navy outline with no fill. Used for secondary actions (e.g., "Cancel," "View Details").

### Input Fields
- **Style:** 1px gray border with a solid background. Focus state uses a 2px Navy Blue border. Labels should be IBM Plex Sans, Bold, 12px, positioned strictly above the field.

### Data Tables
- **Header:** Navy Blue background with White text.
- **Rows:** Alternating "Zebra" stripes using `#F8F9FA`. 
- **Typography:** Inter 14px for maximum data density.

### Cards
- **Structure:** 1px border, no shadow, white background. 
- **Header:** A subtle 1px bottom border separates the card title from the content.

### Status Indicators
- **Active/Safe:** Solid Green (not in brand palette, use a standard "Forest Green").
- **Warning/Pending:** Brand Yellow.
- **Critical/Delayed:** Solid Red.
- *Note: Icons must always accompany color-coded status indicators for accessibility.*