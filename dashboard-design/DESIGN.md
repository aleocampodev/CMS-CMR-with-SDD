---
name: Serene Professionalism
colors:
  surface: '#fbf9f6'
  surface-dim: '#dbdad7'
  surface-bright: '#fbf9f6'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f0'
  surface-container: '#efeeeb'
  surface-container-high: '#eae8e5'
  surface-container-highest: '#e4e2df'
  on-surface: '#1b1c1a'
  on-surface-variant: '#45464e'
  inverse-surface: '#30312f'
  inverse-on-surface: '#f2f0ed'
  outline: '#75777f'
  outline-variant: '#c5c6cf'
  surface-tint: '#4f5e81'
  primary: '#041534'
  on-primary: '#ffffff'
  primary-container: '#1b2a4a'
  on-primary-container: '#8392b7'
  inverse-primary: '#b7c6ee'
  secondary: '#37684b'
  on-secondary: '#ffffff'
  secondary-container: '#b9efc9'
  on-secondary-container: '#3d6e50'
  tertiary: '#201500'
  on-tertiary: '#ffffff'
  tertiary-container: '#3a2800'
  on-tertiary-container: '#ac8e56'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d9e2ff'
  primary-fixed-dim: '#b7c6ee'
  on-primary-fixed: '#0a1a3a'
  on-primary-fixed-variant: '#384668'
  secondary-fixed: '#b9efc9'
  secondary-fixed-dim: '#9ed2ae'
  on-secondary-fixed: '#002110'
  on-secondary-fixed-variant: '#1e5034'
  tertiary-fixed: '#ffdea4'
  tertiary-fixed-dim: '#e4c285'
  on-tertiary-fixed: '#261900'
  on-tertiary-fixed-variant: '#5a4312'
  background: '#fbf9f6'
  on-background: '#1b1c1a'
  surface-variant: '#e4e2df'
  navy-deep: '#0F1A30'
  sage-light: '#A8C9B5'
  gold-light: '#E2C99A'
  warm-gray: '#E8E6E3'
  mid-gray: '#9B9897'
  charcoal: '#2E3139'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.1'
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 20px
    fontWeight: '500'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.8'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.7'
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.6'
  label-lg:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.08em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  sidebar-width: 280px
  container-max: 1440px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
---

## Brand & Style

This design system is built for the clinical practice of Dra. Valentina Ramos, prioritizing **empathy, authority, and tranquility**. The aesthetic balances the warmth of a boutique wellness practice with the rigorous professionalism of a medical dashboard. 

The chosen style is **Modern Corporate with Organic Minimalist influences**. It leverages generous whitespace and soft geometry to reduce the "clinical coldness" often found in medical software, replacing it with an editorial-inspired clarity. By using glassmorphic surfaces and organic motion, the dashboard feels breathing and alive rather than static and data-heavy.

### Design Principles
- **Compassionate Clarity:** Information should be easy to find to reduce cognitive load for the practitioner.
- **Organic Precision:** Sharp data is housed in soft, rounded containers.
- **Sophisticated Trust:** A palette of deep Navy and metallic Gold signals high-end, expert care.

## Colors

The color strategy uses **Navy** for structural trust and primary information, while **Sage** and **Gold** serve as functional accents. 

- **Primary (Navy):** Used for sidebar backgrounds, primary headings, and high-contrast text to establish authority.
- **Secondary (Sage):** Applied to growth indicators, successful statuses, and primary action hovers to evoke a sense of healing.
- **Tertiary (Gold):** Reserved for "Premium" highlights, key CTAs, and specialized badges to signal high-value information.
- **Neutral (Cream):** The global canvas. This off-white base reduces eye strain compared to pure white, maintaining a "warm" medical environment.

**Color Mode:** This system is natively designed for **Light Mode** to maximize the organic feel of the Cream and Sage tones. Dark elements (Navy) are used sparingly as containers to provide grounding depth.

## Typography

The "Serif for Display, Sans for Body" pairing balances the psychologist's academic authority with the modern accessibility required of a digital tool.

### Usage Guidance
- **Headings (Playfair Display):** Use for page titles, patient names in profiles, and large numeric stats. Italicize sparingly for emotional emphasis or "empty state" messaging.
- **Body & Interface (Inter):** All functional UI, including table data, sidebar links, and form inputs, must use Inter. It provides the necessary neutral clarity for dense medical records.
- **Labeling:** Use `label-sm` in all-caps with the specified letter-spacing for section eyebrows (e.g., "PATIENT HISTORY") to create clear hierarchical anchors.

## Layout & Spacing

The dashboard utilizes a **Fixed Grid with Fluid Containers**. The content area resides on a 12-column grid system with 24px gutters, while the sidebar remains at a fixed width to ensure navigation stability.

### Rhythm
The system follows an **8px base unit**. All padding and margins should be multiples of 8 (e.g., 16, 24, 32, 48, 64). 

### Adaptive Behavior
- **Desktop (1024px+):** 12-column grid. Sidebar is always visible. Page margins are set to 40px.
- **Tablet (768px - 1023px):** 8-column grid. Sidebar collapses into an icon-only rail or a hamburger menu.
- **Mobile (<767px):** 4-column grid. All data cards stack vertically. Fixed bottom navigation may replace the sidebar for core actions (Calendar, Patients, Messages).

## Elevation & Depth

Visual hierarchy is achieved through **Tonal Layering and Tinted Shadows**. Instead of neutral grays, shadows are tinted with the Primary Navy color to maintain a warm, organic feel against the Cream background.

- **Low Elevation (Level 1):** 1px borders in `warm-gray` are used for table rows and standard input fields. No shadows.
- **Mid Elevation (Level 2):** Applied to Data Cards and the Sidebar. Uses a soft, diffused shadow: `0 8px 32px rgba(27, 42, 74, 0.08)`.
- **High Elevation (Level 3):** Used for modals and active calendar widgets. Uses a deeper shadow: `0 20px 60px rgba(27, 42, 74, 0.12)`.
- **Glassmorphism:** The Sidebar and Top Navigation bar use a semi-transparent `cream` surface with a `16px` backdrop blur when scrolling to maintain context of the underlying content.

## Shapes

The shape language is **welcoming and organic**. We avoid sharp corners to minimize the "clinical" feel of the dashboard.

- **Standard Radius (8px):** Used for buttons and small input fields.
- **Large Radius (16px):** Used for patient cards, data visualizations, and calendar widgets.
- **Extra Large Radius (24px):** Used for the main dashboard containers and large section backgrounds.
- **Pill Shape:** Reserved for status badges (e.g., "Confirmed," "Pending") and navigation active states.

## Components

### Sidebar Navigation
- **Surface:** Deep Navy (`#1B2A4A`) with 0.95 opacity and backdrop blur.
- **Links:** Inter `body-md`, Semi-bold. Active state uses a Sage (`#7BAE8C`) left-border accent and a subtle white text glow.

### Data Cards
- **Background:** Pure White (`#FFFFFF`).
- **Corner Radius:** 16px (`rounded-lg`).
- **Header:** Features a Playfair Display title and an icon inside a soft Sage-light circular background.

### Tables (Patient Lists)
- **Header:** `label-sm`, Mid-gray text, 1px solid `warm-gray` bottom border.
- **Rows:** 72px height for vertical breathing room. Hover state triggers a `translateY(-2px)` lift and a very subtle Navy-tinted shadow.
- **Avatar:** 40px circular images with a 1px border in `warm-gray`.

### Status Badges
- **Confirmed:** Sage background (15% opacity) with Sage text.
- **Rescheduled:** Gold background (15% opacity) with Gold-dark text.
- **Cancelled:** Warm-gray background with Charcoal text.

### Calendar Widgets
- **Active Day:** Solid Gold background with Navy text for high visibility.
- **Appointments:** Soft Sage rounded blocks with Inter `body-sm` text inside.

### Input Fields
- **Default:** Cream background, 1px solid `warm-gray` border.
- **Focus:** 1.5px solid Sage border with a soft Sage outer glow (shadow).