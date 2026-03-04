# Moshly Design Tokens

🎨 Complete CSS Design System & Tokens for Moshly web projects

## Overview

**Moshly-Site-Design-Tokens** is a purpose-built design system containing all visual tokens and reusable components extracted from the Moshly Landing design. This serves as the **Web Standard** for all pages in the Moshly universe.

### Key Features

- 🎯 **Design Tokens** — Colors, typography, spacing, animations, and more
- 🧩 **Component Library** — Ready-to-use buttons, cards, badges, nav, and more
- 📦 **Modular Imports** — Use full bundle or import specific tokens/components
- 🎨 **Dark Mode Native** — Built with Moshly's dark theme as the standard
- ⚡ **CSS Variables** — All tokens use CSS custom properties for easy theming
- ♿ **Accessible** — Semantic markup and proper focus states

## Structure

```
moshly-design-tokens/
├── tokens/
│   ├── colors.css          # Color variables & gradients
│   ├── typography.css      # Font families, sizes, weights
│   ├── spacing.css         # Spacing scale & radius
│   └── animations.css      # Keyframes & durations
├── css/
│   ├── base/
│   │   ├── reset.css       # Normalization & box-sizing
│   │   └── body.css        # Body styles & utilities
│   └── components/
│       ├── buttons.css     # Button styles
│       ├── badges.css      # Badge styles
│       ├── cards.css       # Card styles
│       └── nav.css         # Navigation styles
├── moshly-tokens.css       # Tokens only bundle
├── moshly-web.css          # Full bundle (tokens + base + components)
├── package.json
└── README.md
```

## Usage

### Option 1: Full Bundle

Use the complete stylesheet with all tokens, base styles, and components:

```html
<link rel="stylesheet" href="path/to/moshly-web.css">
```

### Option 2: Tokens Only

Use just the design tokens to apply to your own components:

```html
<link rel="stylesheet" href="path/to/moshly-tokens.css">
```

Then use CSS variables in your styles:

```css
.my-button {
  background: var(--gradient-subtle);
  color: var(--color-text-primary);
  padding: var(--space-md) var(--space-lg);
  border-radius: var(--radius-pill);
}
```

### Option 3: Individual Components

Import only what you need:

```html
<link rel="stylesheet" href="path/to/moshly-tokens.css">
<link rel="stylesheet" href="path/to/css/components/buttons.css">
<link rel="stylesheet" href="path/to/css/components/nav.css">
```

## Available Tokens

### Colors
- **Backgrounds**: `--color-bg-primary`, `--color-bg-secondary`, `--color-bg-surface`
- **Text**: `--color-text-primary`, `--color-text-secondary`, `--color-text-tertiary`
- **Accent**: `--color-accent-primary`, `--color-accent-hover`, `--color-accent-muted`
- **Borders**: `--color-border-subtle`, `--color-border-strong`
- **State**: `--color-success`, `--color-warning`, `--color-error`
- **Gradients**: `--gradient-primary`, `--gradient-subtle`, `--gradient-glow`

### Typography
- **Families**: `--font-family-base` (Inter, SF Pro Text, system-ui)
- **Sizes**: `--font-size-xs` through `--font-size-h1` (responsive)
- **Weights**: `--font-weight-regular` (400) through `--font-weight-black` (900)
- **Line Heights**: `--line-height-body`, `--line-height-heading`

### Spacing
- **Scale**: `--space-xs` (4px) → `--space-3xl` (120px)
- **Radius**: `--radius-sm` (6px) → `--radius-2xl` (16px), `--radius-pill` (100px)
- **Container**: `--container-max-width`, `--container-padding`

### Animations
- **Durations**: `--duration-fast`, `--duration-base`, `--duration-slow`, `--duration-slower`
- **Easing**: `--ease-in-out`, `--ease-in`, `--ease-out`
- **Keyframes**: `pulse`, `fade-in`, `slide-up`, `glow`

## Component Examples

### Buttons

```html
<!-- Primary Button -->
<button class="btn-primary">Get Started</button>

<!-- Ghost Button -->
<button class="btn-ghost">Learn More</button>

<!-- Secondary Button -->
<button class="btn-secondary">Secondary</button>
```

### Badges

```html
<!-- Primary Badge -->
<span class="badge">
  <span class="badge-dot"></span>
  New
</span>

<!-- Status Badge -->
<span class="status-badge status-active">Active</span>
<span class="status-badge status-error">Error</span>
```

### Cards

```html
<div class="card">
  <div class="card-header">
    <h3 class="card-title">Card Title</h3>
  </div>
  <div class="card-body">Content here</div>
  <div class="card-actions">
    <button class="btn-ghost">Action</button>
  </div>
</div>
```

### Navigation

```html
<nav class="nav">
  <div class="nav-inner">
    <a href="#" class="nav-logo">
      <img src="logo.svg" alt="Moshly" class="nav-logo-img">
      <span class="nav-logo-text">Moshly</span>
    </a>
    <div class="nav-links">
      <a href="#" class="nav-link">Features</a>
      <a href="#" class="nav-link">Pricing</a>
    </div>
    <button class="nav-cta">Get Started</button>
  </div>
</nav>
```

## Customization

All values are CSS variables, making it easy to customize:

```css
:root {
  --color-accent-primary: #your-color;
  --font-size-body: 17px;
  --radius-md: 12px;
}
```

## Browser Support

- Chrome/Edge 88+
- Firefox 85+
- Safari 14+
- Modern mobile browsers

## Future Plans

This design system will be **extended** to support the Moshly apps by creating additional tokens and components specific to application UI/UX patterns.

---

**Moshly Design Tokens v1.0.0** — The official visual standard for Moshly web projects.
