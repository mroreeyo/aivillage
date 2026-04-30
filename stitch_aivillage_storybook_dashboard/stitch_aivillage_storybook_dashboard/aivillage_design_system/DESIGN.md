---
name: AIVillage Design System
colors:
  surface: '#fdf9f0'
  surface-dim: '#dddad1'
  surface-bright: '#fdf9f0'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f3ea'
  surface-container: '#f1eee5'
  surface-container-high: '#ece8df'
  surface-container-highest: '#e6e2d9'
  on-surface: '#1c1c17'
  on-surface-variant: '#414943'
  inverse-surface: '#31312b'
  inverse-on-surface: '#f4f0e7'
  outline: '#717973'
  outline-variant: '#c0c9c1'
  surface-tint: '#3a674f'
  primary: '#14422d'
  on-primary: '#ffffff'
  primary-container: '#2d5a43'
  on-primary-container: '#9fcfb2'
  inverse-primary: '#a1d1b4'
  secondary: '#106399'
  on-secondary: '#ffffff'
  secondary-container: '#81c1fd'
  on-secondary-container: '#004f7d'
  tertiary: '#513420'
  on-tertiary: '#ffffff'
  tertiary-container: '#6b4a35'
  on-tertiary-container: '#e8bba0'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#bceecf'
  primary-fixed-dim: '#a1d1b4'
  on-primary-fixed: '#002112'
  on-primary-fixed-variant: '#224f39'
  secondary-fixed: '#cee5ff'
  secondary-fixed-dim: '#98cbff'
  on-secondary-fixed: '#001d33'
  on-secondary-fixed-variant: '#004a77'
  tertiary-fixed: '#ffdbc7'
  tertiary-fixed-dim: '#eabda2'
  on-tertiary-fixed: '#2d1505'
  on-tertiary-fixed-variant: '#5f402b'
  background: '#fdf9f0'
  on-background: '#1c1c17'
  surface-variant: '#e6e2d9'
typography:
  h1:
    fontFamily: Newsreader
    fontSize: 40px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Newsreader
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  h3:
    fontFamily: Newsreader
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 13px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  button:
    fontFamily: Plus Jakarta Sans
    fontSize: 15px
    fontWeight: '600'
    lineHeight: '1'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  container-max: 1440px
  sidebar-width: 280px
---

## Brand & Style
This design system bridges the gap between a whimsical fantasy world and a high-performance management tool. The aesthetic is rooted in **Modern Storybook**—a style that prioritizes clarity and efficiency while using organic curves, warmth, and subtle natural metaphors to evoke a sense of "cozy productivity."

The brand personality is that of a helpful village scribe: organized and precise, yet deeply connected to the warmth of the hearth and the greenery of the forest. It avoids the heavy, dark metallic textures of traditional RPGs in favor of a clean, bright, and airy interface that feels like an illustrated guidebook.

The visual direction uses a refined interpretation of **Minimalism** blended with **Tactile** influences. Interfaces are composed of soft, layered paper-like surfaces, anchored by structural wooden accents and organic decorative flourishes.

## Colors
The palette is inspired by natural pigments and historical village life. 

- **Primary (Forest Green):** Used for growth-related actions, success states, and key navigational elements.
- **Secondary (Sky Blue):** Dedicated to magical elements, AI-driven insights, and atmospheric highlights.
- **Tertiary (Wood Brown):** Used for structural elements, borders, and grounding the UI.
- **Neutral (Soft Cream):** The base of the entire application. It provides a warmer, less fatiguing background than pure white, mimicking high-quality parchment or eggshell.

Color application should follow a 60-30-10 distribution to ensure the interface remains light and breathable, preventing the "heavy" feeling of traditional dark fantasy themes.

## Typography
The typography system pairs a literary serif with a modern, high-legibility sans-serif.

- **Newsreader** is used for all story moments, village names, and main headers. It provides the "storybook" soul of the design system. It should be used with slightly tighter letter-spacing in larger sizes.
- **Plus Jakarta Sans** handles all functional UI, data points, and labels. Its soft terminals and open apertures maintain the friendly mood while ensuring complex simulation data is easy to parse.

All text should avoid pure black; instead, use a deep charcoal brown (#3E362E) to maintain the warm, organic feel of the palette.

## Layout & Spacing
The design system employs a **Fixed Grid** approach for the main dashboard to ensure simulation controls remain predictable.

- **The Main Canvas:** Uses a 12-column grid with a 24px gutter.
- **Rhythm:** An 8px base unit drives all padding and margin decisions. 
- **Information Density:** Content should be grouped into distinct panels with generous internal padding (typically `md` or 24px) to avoid a "cluttered" simulation feel.
- **Margins:** Page-level margins are set to `lg` (48px) to frame the village as if it were a central illustration in a book.

## Elevation & Depth
Depth is created through **Tonal Layers** and **Ambient Shadows** rather than high-contrast shadows.

1.  **Level 0 (The Ground):** The background is the `neutral_color` (Soft Cream).
2.  **Level 1 (Panels):** Content cards use `surface_cream` with a very soft, diffused shadow tinted with wood-brown (#7D5A44 at 8% opacity). This gives a "resting on paper" effect.
3.  **Level 2 (Popovers/Modals):** These use a slightly more pronounced shadow and a thin `border_sepia` outline to define the edges against the background.

Avoid using blur effects or glassmorphism, as they feel too "digital" and futuristic for a fantasy village setting. Instead, use solid, stacked surfaces.

## Shapes
The shape language is organic and approachable. 

- **Standard Elements:** Buttons, input fields, and small tags use a **0.5rem (8px)** radius.
- **Main Panels:** Large dashboard cards and containers use a **1rem (16px)** radius to soften the layout.
- **Decorative Accents:** Use "squircle" shapes for icons and character avatars to feel more hand-crafted.
- **Nature Accents:** Subtly integrate "leaf" or "star" icons at the corners of high-priority panels or as divider terminals to reinforce the theme.

## Components
- **Buttons:** Primary buttons are `primary_color` (Forest Green) with white text. They should have a subtle 2px bottom "border" in a darker shade to create a pressable, tactile feel. Secondary buttons use the `border_sepia` outline.
- **Cards:** White or off-white backgrounds with `rounded-lg` corners. Headers inside cards should use `h3` in the serif font, underlined by a subtle 1px sepia line.
- **Chips & Tags:** Use `secondary_color` (Sky Blue) for magic-related tags and `accent_leaf` for status tags. They should be pill-shaped with `label-sm` typography.
- **Input Fields:** Soft cream background with a `border_sepia` stroke. Focus states should transition the border to `primary_color` and add a tiny leaf icon at the end of the field.
- **Lists:** Data lists should use alternating row colors (subtle cream vs pure white) and a 16px horizontal padding.
- **Progress Bars:** Represented as "growth bars." Use `accent_leaf` for the fill and `border_sepia` for the track. For magical tasks, use the `secondary_color`.
- **Modals:** Centered overlays with a darkened `tertiary_color` (Wood Brown) backdrop at 40% opacity. This creates a "warm dimming" effect rather than a cold black overlay.