---
name: Komorebi & Clay
colors:
  surface: '#fff8f4'
  surface-dim: '#e5d8cc'
  surface-bright: '#fff8f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fff1e6'
  surface-container: '#faebe0'
  surface-container-high: '#f4e6da'
  surface-container-highest: '#eee0d4'
  on-surface: '#211a13'
  on-surface-variant: '#424843'
  inverse-surface: '#372f27'
  inverse-on-surface: '#fdeee2'
  outline: '#737973'
  outline-variant: '#c2c8c1'
  surface-tint: '#4a6453'
  primary: '#173021'
  on-primary: '#ffffff'
  primary-container: '#2d4636'
  on-primary-container: '#97b39f'
  inverse-primary: '#b1cdb8'
  secondary: '#855236'
  on-secondary: '#ffffff'
  secondary-container: '#ffba97'
  on-secondary-container: '#7a482d'
  tertiary: '#2c2b25'
  on-tertiary: '#ffffff'
  tertiary-container: '#42413a'
  on-tertiary-container: '#b0ada4'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ccead3'
  primary-fixed-dim: '#b1cdb8'
  on-primary-fixed: '#072013'
  on-primary-fixed-variant: '#334c3c'
  secondary-fixed: '#ffdbcb'
  secondary-fixed-dim: '#fbb795'
  on-secondary-fixed: '#341100'
  on-secondary-fixed-variant: '#6a3b21'
  tertiary-fixed: '#e6e2d8'
  tertiary-fixed-dim: '#cac6bd'
  on-tertiary-fixed: '#1c1c16'
  on-tertiary-fixed-variant: '#484740'
  background: '#fff8f4'
  on-background: '#211a13'
  surface-variant: '#eee0d4'
typography:
  headline-xl:
    fontFamily: Noto Serif
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Noto Serif
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Be Vietnam Pro
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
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
  margin: 32px
  container-max: 1200px
---

## Brand & Style

This design system is built upon the concept of *Omotenashi* (Japanese hospitality) blended with the heartfelt warmth of Taiwanese family dining. The aesthetic is rooted in **Tactile Minimalism**, emphasizing organic textures and a sense of "hand-crafted" quality. 

The brand personality is welcoming and nostalgic, yet refined. It avoids the coldness of modern tech by incorporating physical metaphors—think of the interface as a well-laid wooden table or a textured washi-paper menu. The visual language should evoke the smell of roasted tea and the comfort of a home-cooked meal in Wufeng. 

Key visual principles:
- **Heritage-Modern Fusion:** Balancing traditional calligraphy-inspired serifs with modern spacing.
- **Natural Tactility:** Using soft shadows and subtle grain to mimic natural materials.
- **Intentional Breathing Room:** High use of whitespace to signify a relaxed, unhurried dining experience.

## Colors

The palette is derived from the natural elements of a tea plantation and a traditional kitchen.

- **Primary (Forest Green):** Represents the tea leaves of Wufeng and the surrounding mountains. Used for primary actions, navigation headers, and brand icons.
- **Secondary (Warm Wood):** Inspired by cedar furniture and clay teapots. Used for highlights, accents, and secondary buttons to provide warmth.
- **Tertiary (Soft Cream):** The "Rice Paper" background. This replaces pure white to reduce eye strain and provide a cozy, parchment-like feel.
- **Neutral (Ink Charcoal):** A deep, warm grey used for body text and borders, mimicking traditional sumi-e ink.

Avoid using pure black (#000000) or high-vibrancy neons. All colors should feel as though they were pigments found in nature.

## Typography

This design system employs a sophisticated typographic pairing to bridge the gap between tradition and modern accessibility.

- **Headings (Noto Serif):** Chosen for its elegant, literary qualities and excellent CJK (Chinese, Japanese, Korean) support. It should be used for all editorial titles, menu section names, and hero statements. Use "Optical Sizing" where available to maintain the delicacy of the serifs.
- **Body & UI (Be Vietnam Pro):** A warm, approachable sans-serif that maintains high readability even at small sizes. Its contemporary curves complement the organic brand theme.

**Usage Notes:**
- Maintain generous line heights (1.6x for body) to ensure a breezy, uncrowded reading experience.
- Use wide letter-spacing for uppercase labels to evoke a premium, curated feel.

## Layout & Spacing

The layout philosophy follows a **Fixed-Grid System** for desktop environments to mimic the structured nature of a bento box or a framed scroll. On mobile devices, the layout transitions to a fluid model with generous edge margins.

- **The 8px Rhythm:** All padding, margins, and component heights must be multiples of 8px to ensure visual harmony.
- **Vertical Rhythm:** Increase spacing between sections (e.g., 80px or 120px) to allow the "Soft Cream" background to act as a palette cleanser for the eyes.
- **Asymmetric Balance:** Occasionally use off-center alignments for imagery to create a more dynamic, "wabi-sabi" inspired aesthetic.

## Elevation & Depth

Depth in this design system is achieved through **Tonal Layering** rather than heavy shadows. We want to avoid the "plastic" look of standard digital shadows.

- **Surface Layers:** Use slight variations of the Soft Cream tertiary color (e.g., a 2% darker tint) to define card areas.
- **Organic Shadows:** When shadows are necessary (e.g., for floating action buttons or open modals), use a very soft, diffused shadow tinted with the Primary Forest Green or Secondary Wood brown. This makes the shadow feel like it’s cast on a physical surface.
- **Inner Borders:** Use thin (1px) "Ink Charcoal" borders with low opacity (10-15%) to define elements without creating harsh digital lines.

## Shapes

The shape language is **Soft and Organic**. While perfectly circular elements are too modern, and sharp corners are too aggressive, the "Soft" setting (0.25rem - 0.75rem) provides a "tumbled stone" feel.

- **Component Radius:** Buttons and input fields use a consistent `rounded-md` (0.25rem) to feel friendly but structured.
- **Container Radius:** Larger cards and menu sections use `rounded-lg` (0.5rem) or `rounded-xl` (0.75rem) to create a gentle framing effect.
- **Illustrative Elements:** Icons and decorative frames should use hand-drawn, slightly irregular paths to emphasize the "Traditional" aspect of the fusion theme.

## Components

### Buttons
- **Primary:** Forest Green background with Cream text. High contrast, used for "Book a Table" or "Order Now."
- **Secondary:** Warm Wood border with Wood-colored text. Used for "View Gallery" or "Learn More."
- **Text Buttons:** Ink Charcoal with an underline that appears on hover, evoking a traditional footnote.

### Cards
- Used for menu items and blog posts.
- Background should be a slightly lighter/darker shade of the Soft Cream base.
- Feature a thin, low-opacity border instead of a shadow.

### Input Fields
- Understated styling. Use a bottom-only border (like a signature line) or a very subtle background tint.
- Focus states should use the Secondary Wood color for the border.

### Chips & Tags
- Used for dietary restrictions (e.g., "Vegetarian," "Spicy").
- Use rounded-full (pill) shapes with Forest Green or Wood tints and 12px label-font.

### Special Component: The "Tanuki" Seal
- A unique decorative element (based on the restaurant's namesake) used as a divider or a watermark at the bottom of long scrolls to provide brand personality.