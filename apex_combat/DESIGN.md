---
name: Apex Combat
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#e4beb9'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#ab8985'
  outline-variant: '#5b403d'
  surface-tint: '#ffb4ac'
  primary: '#ffb4ac'
  on-primary: '#690006'
  primary-container: '#ff544c'
  on-primary-container: '#5c0005'
  inverse-primary: '#bb171c'
  secondary: '#c8c6c5'
  on-secondary: '#303030'
  secondary-container: '#474747'
  on-secondary-container: '#b6b5b4'
  tertiary: '#72d4ef'
  on-tertiary: '#003641'
  tertiary-container: '#319db6'
  on-tertiary-container: '#002e39'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdad6'
  primary-fixed-dim: '#ffb4ac'
  on-primary-fixed: '#410002'
  on-primary-fixed-variant: '#93000d'
  secondary-fixed: '#e4e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1b1c1c'
  on-secondary-fixed-variant: '#474747'
  tertiary-fixed: '#afecff'
  tertiary-fixed-dim: '#72d4ef'
  on-tertiary-fixed: '#001f27'
  on-tertiary-fixed-variant: '#004e5d'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 64px
    fontWeight: '900'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 40px
    fontWeight: '900'
    lineHeight: '1.1'
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.3'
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
  label-bold:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '700'
    lineHeight: '1'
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
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  container-max: 1280px
---

## Brand & Style
The design system is engineered to evoke the raw intensity and disciplined atmosphere of a high-performance combat sports facility. It targets athletes who value grit, precision, and elite training environments. 

The aesthetic is a fusion of **Modern Minimalism** and **High-Contrast Dark Mode**. By utilizing a deep charcoal foundation paired with aggressive crimson accents, the UI mimics the physical environment of a modern dojo or boxing gym—focusing on the "work" while highlighting essential actions. The visual language is unapologetically bold, utilizing heavy typography and ample negative space to allow high-action photography to drive the emotional narrative of sweat, impact, and triumph.

## Colors
The palette is rooted in a "Charcoal and Blood" philosophy. 

- **Primary (#E53935):** A vibrant, high-energy red used exclusively for Call to Action (CTA) elements, critical alerts, and active states. It represents the "pulse" of the academy.
- **Neutral/Background (#121212):** The primary canvas. This deep charcoal minimizes eye strain and provides a premium, immersive backdrop.
- **Secondary/Surface (#2C2C2C):** Used for cards, containers, and section dividers to create subtle depth against the pure black background.
- **Typography/Icons (#FFFFFF):** High-contrast white ensures maximum legibility for data-heavy training schedules and performance metrics.

## Typography
Typography in this design system is built for impact. 

**Montserrat** is the voice of the brand, used for all headlines and display text. It should be utilized in heavy weights (Bold to Black) with tight letter-spacing to mimic the sturdy, imposing presence of a heavy bag. 

**Inter** provides a clean, systematic contrast for body copy and technical data. Its neutral character ensures that even complex class schedules or nutritional breakdowns remain highly readable. Use uppercase labels for secondary navigation and metadata to maintain a disciplined, "industrial" feel.

## Layout & Spacing
This design system employs a **12-column fixed grid** for desktop and a **4-column fluid grid** for mobile devices. 

The spacing logic follows an 8px rhythmic scale. To reflect the "intense" nature of the brand, we favor large vertical margins between sections (e.g., 80px - 120px) to create a dramatic, editorial flow. 

**Reflow Rules:**
- **Desktop:** Content is centered with a max-width of 1280px.
- **Tablet:** Gutters shrink to 16px; side margins adjust to 32px.
- **Mobile:** Elements stack vertically; CTAs become full-width "sticky" bars to ensure accessibility during high-activity use (e.g., while in the gym).

## Elevation & Depth
Depth is achieved through **Tonal Layering** rather than traditional drop shadows. Surfaces closer to the user are rendered in lighter shades of gray (#2C2C2C) against the #121212 base.

When shadows are required—specifically for interactive cards or floating buttons—use a **Subtle Crimson Tint**. Instead of a neutral black shadow, use a soft red-tinted glow (e.g., `rgba(229, 57, 53, 0.15)`) to make elements appear as though they are vibrating with energy. This "under-glow" effect should be extremely diffused and low-opacity to avoid a "neon" look, remaining grounded in the gym's grit.

## Shapes
The shape language is "Soft-Industrial." We avoid perfectly sharp corners to maintain a modern, professional feel, but keep the radius tight to preserve a sense of toughness. 

A standard **0.25rem (4px)** radius is applied to buttons and inputs. Larger components like class-schedule cards or image containers utilize a **0.5rem (8px)** radius. This subtle rounding prevents the UI from feeling dated or overly aggressive while still appearing structural and rigid.

## Components
- **Buttons:** Primary buttons use a solid `#E53935` background with white uppercase text. Secondary buttons use a thick 2px border in white or dark gray with no fill.
- **Cards:** Backgrounds use the `#2C2C2C` surface color. Cards featuring trainers or classes should utilize high-contrast, desaturated photography with a slight red overlay on hover.
- **Inputs:** Form fields are "Underline-only" or have a very dark charcoal fill with a 1px border. Focus states must trigger a vibrant red border-bottom.
- **Chips/Badges:** Small, high-contrast pills used for difficulty levels (e.g., "Beginner," "Pro"). Use background colors that correlate to belt rankings or intensity levels.
- **Progress Bars:** For performance tracking, use a thick red bar against a dark gray track, emphasizing the "intensity" of the user's journey.
- **Lists:** Clean, strictly aligned rows with thin dividers to mimic the organized nature of a training regimen.