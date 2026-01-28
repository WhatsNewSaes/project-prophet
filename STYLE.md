# Project Prophet - Style Guide

## Design Philosophy

Project Prophet embodies premium sophistication and financial intelligence. The design system reflects the serious, data-driven nature of resource planning and financial forecasting while maintaining approachability and clarity.

**Core Principles:**
- **Dark & Premium:** Sophisticated charcoal backgrounds convey professionalism
- **Subtle Elegance:** Layered gradients and muted accents, never garish
- **Clarity First:** High contrast for readability, calm spacing for focus
- **Data-Forward:** Design serves content, not the other way around
- **Restrained Power:** Green accents used sparingly for maximum impact

---

## Color Palette

### Primary Colors

```css
/* Background Layers */
--bg-primary: #0a0f14;        /* Near-black base */
--bg-secondary: #111920;       /* Charcoal elevated surfaces */
--bg-tertiary: #1a2331;        /* Subtle card backgrounds */
--bg-hover: #222d3d;           /* Interactive hover states */

/* Gradients - Use sparingly */
--gradient-primary: linear-gradient(135deg, #0a0f14 0%, #0f1b1e 50%, #152228 100%);
--gradient-accent: linear-gradient(135deg, #0d1f1a 0%, #1a3a2e 50%, #1e4d3a 100%);
--gradient-subtle: linear-gradient(180deg, rgba(16, 40, 30, 0.08) 0%, rgba(0, 0, 0, 0) 100%);
```

### Accent Colors

```css
/* Green Accents - PRIMARY CTAs ONLY */
--accent-primary: #1e4d3a;     /* Dark elusive forest green */
--accent-hover: #275d47;       /* Slightly lighter on hover */
--accent-muted: #13372a;       /* Darker for backgrounds */
--accent-glow: rgba(30, 77, 58, 0.2);  /* Subtle glow effect */

/* Avoid these */
/* ❌ #00ff00, #7fff00, #32cd32 (neon/lime greens) */
/* ❌ Bright greens - keep it dark and elusive */
```

### Text Colors

```css
/* Hierarchy */
--text-primary: #f8fafc;       /* Headings, high emphasis */
--text-secondary: #cbd5e1;     /* Body text, medium emphasis */
--text-tertiary: #64748b;      /* Captions, low emphasis */
--text-disabled: #475569;      /* Disabled states */

/* Semantic */
--text-success: #2d8a67;       /* Positive metrics (muted) */
--text-warning: #d4a745;       /* Warning states */
--text-danger: #c74444;        /* Error states */
--text-info: #5088c7;          /* Informational */
```

### Border & Divider Colors

```css
--border-subtle: rgba(100, 116, 139, 0.12);  /* Faint dividers */
--border-medium: rgba(100, 116, 139, 0.24);  /* Card borders */
--border-strong: rgba(100, 116, 139, 0.36);  /* Focus states */
--border-accent: rgba(45, 122, 79, 0.4);     /* Accent borders */
```

---

## Typography

### Font Families

```css
--font-sans: -apple-system, BlinkMacSystemFont, 'Inter', 'Segoe UI', 
             'Roboto', 'Helvetica Neue', sans-serif;
--font-mono: 'JetBrains Mono', 'Fira Code', 'SF Mono', 'Monaco', 
             'Consolas', monospace;
```

**Recommendation:** Load Inter from Google Fonts or use system fonts for zero dependency.

### Type Scale

```css
/* Display - Marketing pages only */
--text-display: 4.5rem;        /* 72px */
--text-display-line: 1.0;

/* Headings */
--text-h1: 3rem;               /* 48px */
--text-h1-line: 1.1;
--text-h1-weight: 700;

--text-h2: 2.25rem;            /* 36px */
--text-h2-line: 1.2;
--text-h2-weight: 700;

--text-h3: 1.5rem;             /* 24px */
--text-h3-line: 1.3;
--text-h3-weight: 600;

--text-h4: 1.25rem;            /* 20px */
--text-h4-line: 1.4;
--text-h4-weight: 600;

/* Body */
--text-body-lg: 1.125rem;      /* 18px */
--text-body-lg-line: 1.7;

--text-body: 1rem;             /* 16px */
--text-body-line: 1.6;

--text-body-sm: 0.875rem;      /* 14px */
--text-body-sm-line: 1.5;

/* UI Elements */
--text-caption: 0.75rem;       /* 12px */
--text-caption-line: 1.4;
```

### Typography Rules

1. **Tight Headings:** Display and H1-H2 use line-height 1.0-1.2 for impact
2. **Readable Body:** Body text uses 1.6-1.7 line-height for comfort
3. **Weight Contrast:** Headings use 600-700 weight, body uses 400-500
4. **Letter Spacing:** Slightly tighter (-0.01em) on large headings
5. **Case:** Sentence case preferred over all-caps (better readability)

---

## Spacing System

### Base Scale (8px)

```css
--space-1: 0.25rem;   /* 4px */
--space-2: 0.5rem;    /* 8px */
--space-3: 0.75rem;   /* 12px */
--space-4: 1rem;      /* 16px */
--space-5: 1.25rem;   /* 20px */
--space-6: 1.5rem;    /* 24px */
--space-8: 2rem;      /* 32px */
--space-10: 2.5rem;   /* 40px */
--space-12: 3rem;     /* 48px */
--space-16: 4rem;     /* 64px */
--space-20: 5rem;     /* 80px */
--space-24: 6rem;     /* 96px */
--space-32: 8rem;     /* 128px */
```

### Section Spacing

```css
/* Vertical rhythm for landing pages */
--section-padding-sm: var(--space-16);   /* 64px mobile */
--section-padding-md: var(--space-20);   /* 80px tablet */
--section-padding-lg: var(--space-24);   /* 96px desktop */
--section-padding-xl: var(--space-32);   /* 128px wide screens */

/* Component spacing */
--card-padding: var(--space-6);
--card-gap: var(--space-8);
```

### Spacing Principles

1. **Calm & Generous:** Prefer more white space over cramped layouts
2. **Vertical Rhythm:** Consistent section padding creates flow
3. **Grouping:** Related items closer together (space-4 to space-6)
4. **Separation:** Unrelated sections further apart (space-12+)
5. **Mobile First:** Reduce spacing by 25-30% on mobile

---

## Layout & Structure

### Container Widths

```css
--container-sm: 640px;    /* Narrow content (forms, single column) */
--container-md: 768px;    /* Standard content */
--container-lg: 1024px;   /* Wide content (feature grids) */
--container-xl: 1280px;   /* Full-width sections */
--container-2xl: 1536px;  /* Hero sections */
```

### Grid System

```css
/* Feature grids - responsive */
.grid-auto-fit {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: var(--space-8);
}

/* Two-column layouts */
.grid-2-col {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(450px, 1fr));
  gap: var(--space-12);
}
```

---

## Component Patterns

### Cards

```css
.card {
  background: var(--bg-secondary);
  border: 1px solid var(--border-subtle);
  border-radius: 12px;
  padding: var(--space-6);
  transition: all 0.3s ease;
}

.card:hover {
  background: var(--bg-tertiary);
  border-color: var(--border-medium);
  transform: translateY(-2px);
}

/* Accent card variant */
.card-accent {
  border-color: var(--border-accent);
  background: linear-gradient(135deg, 
    rgba(26, 77, 46, 0.1) 0%, 
    transparent 100%);
}
```

### Product Screenshot Frames

```css
.screenshot-frame {
  background: var(--bg-tertiary);
  border: 1px solid var(--border-medium);
  border-radius: 16px;
  padding: var(--space-4);
  box-shadow: 
    0 0 0 1px var(--border-accent),
    0 20px 40px rgba(0, 0, 0, 0.4),
    inset 0 0 60px var(--accent-glow);
}

.screenshot-frame img {
  border-radius: 8px;
  width: 100%;
  height: auto;
}
```

### Buttons

```css
/* Primary - Green accent ONLY */
.btn-primary {
  background: var(--accent-primary);
  color: var(--text-primary);
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  border: none;
  transition: all 0.2s ease;
}

.btn-primary:hover {
  background: var(--accent-hover);
  transform: translateY(-1px);
  box-shadow: 0 8px 24px var(--accent-glow);
}

/* Secondary - Outline */
.btn-secondary {
  background: transparent;
  color: var(--text-secondary);
  border: 1px solid var(--border-medium);
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: 500;
  transition: all 0.2s ease;
}

.btn-secondary:hover {
  background: var(--bg-hover);
  border-color: var(--border-strong);
  color: var(--text-primary);
}

/* Ghost - Text only */
.btn-ghost {
  background: transparent;
  color: var(--text-secondary);
  padding: 0.5rem 1rem;
  border: none;
  font-weight: 500;
}

.btn-ghost:hover {
  color: var(--text-primary);
  background: rgba(255, 255, 255, 0.05);
}
```

---

## Visual Hierarchy

### Layer System

```css
/* Background layers (furthest to nearest) */
z-index: 0;    /* Page background */
z-index: 1;    /* Gradient overlays */
z-index: 10;   /* Content cards */
z-index: 20;   /* Elevated panels */
z-index: 50;   /* Sticky navigation */
z-index: 100;  /* Modals */
z-index: 200;  /* Tooltips */
z-index: 999;  /* Critical alerts */
```

### Elevation (Shadows)

```css
--shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.3);
--shadow-md: 0 4px 12px rgba(0, 0, 0, 0.4);
--shadow-lg: 0 12px 32px rgba(0, 0, 0, 0.5);
--shadow-xl: 0 24px 64px rgba(0, 0, 0, 0.6);

/* Accent shadows - use sparingly */
--shadow-accent: 0 8px 24px var(--accent-glow);
```

### Focus States

```css
/* Keyboard navigation */
:focus-visible {
  outline: 2px solid var(--accent-primary);
  outline-offset: 2px;
  border-radius: 4px;
}

/* Remove default outline */
:focus {
  outline: none;
}
```

---

## Animation & Transitions

### Timing Functions

```css
--ease-in: cubic-bezier(0.4, 0, 1, 1);
--ease-out: cubic-bezier(0, 0, 0.2, 1);
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
--ease-smooth: cubic-bezier(0.25, 0.1, 0.25, 1);
```

### Standard Durations

```css
--duration-fast: 150ms;      /* Micro-interactions */
--duration-normal: 250ms;    /* Buttons, hovers */
--duration-slow: 350ms;      /* Cards, panels */
```

### Animation Principles

1. **Subtle & Purposeful:** Animations should feel natural, not distracting
2. **Consistent:** Use same durations/easings throughout
3. **Performance:** Prefer `transform` and `opacity` over layout properties
4. **Respect Motion:** Support `prefers-reduced-motion` for accessibility

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## Responsive Breakpoints

```css
/* Mobile-first approach */
--breakpoint-sm: 640px;    /* Tablet portrait */
--breakpoint-md: 768px;    /* Tablet landscape */
--breakpoint-lg: 1024px;   /* Desktop */
--breakpoint-xl: 1280px;   /* Large desktop */
--breakpoint-2xl: 1536px;  /* Wide screens */
```

### Responsive Strategy

1. **Mobile First:** Design for 375px, enhance up
2. **Fluid Typography:** Use `clamp()` for responsive sizing
3. **Flexible Grids:** `auto-fit` and `minmax()` for adaptive layouts
4. **Touch Targets:** 44px minimum on mobile
5. **Navigation:** Hamburger below 768px, full nav above

---

## What to Avoid

### ❌ Prohibited Styles

- **Bright/Neon Greens:** No lime (#00ff00), chartreuse (#7fff00), or neon greens
- **Playful Elements:** No rounded blob shapes, hand-drawn illustrations, or casual imagery
- **Heavy Branding:** No excessive logos, taglines, or marketing speak
- **Busy Backgrounds:** No patterns, textures, or complex gradients in main content areas
- **All-Caps Overuse:** Use sparingly, if at all
- **Excessive Animations:** No bouncing, spinning, or distracting motion

### ⚠️ Use Sparingly

- **Gradients:** Only on hero sections or subtle card backgrounds
- **Green Accents:** Primary CTAs and key metrics only
- **Icons:** Simple, line-based icons that support (not replace) text
- **Borders:** Subtle and thin; avoid heavy outlines

---

## Accessibility Standards

### WCAG 2.1 Level AA Compliance

```css
/* Minimum contrast ratios */
/* Text on dark background: 4.5:1 for normal text */
/* Large text (18px+): 3:1 */

/* Test contrast with these combinations */
--text-primary on --bg-primary: 15:1 ✓
--text-secondary on --bg-primary: 8:1 ✓
--text-tertiary on --bg-primary: 4.8:1 ✓
--accent-primary on --bg-primary: 4.5:1 ✓
```

### Accessibility Checklist

- [ ] All interactive elements have visible focus states
- [ ] Color is not the only indicator of state/meaning
- [ ] Text meets minimum contrast requirements
- [ ] Touch targets are 44x44px minimum on mobile
- [ ] Animations respect `prefers-reduced-motion`
- [ ] Semantic HTML with proper heading hierarchy
- [ ] Alt text on all images
- [ ] ARIA labels on icon-only buttons

---

## Code Style

### CSS Organization

```css
/* Recommended order */
.component {
  /* Display & Layout */
  display: flex;
  position: relative;
  z-index: 10;
  
  /* Box Model */
  width: 100%;
  padding: var(--space-4);
  margin: 0;
  border: 1px solid var(--border-subtle);
  border-radius: 8px;
  
  /* Visual */
  background: var(--bg-secondary);
  color: var(--text-primary);
  box-shadow: var(--shadow-md);
  
  /* Typography */
  font-size: var(--text-body);
  font-weight: 500;
  line-height: var(--text-body-line);
  
  /* Transforms & Transitions */
  transform: translateY(0);
  transition: all var(--duration-normal) var(--ease-out);
}
```

### Naming Conventions

- **BEM-inspired:** `.block__element--modifier`
- **Utility classes:** `.u-text-center`, `.u-mt-4`
- **State classes:** `.is-active`, `.is-loading`
- **Component classes:** `.c-button`, `.c-card`

### File Structure

```
styles/
├── tokens/
│   ├── colors.css
│   ├── typography.css
│   └── spacing.css
├── base/
│   ├── reset.css
│   └── global.css
├── components/
│   ├── buttons.css
│   ├── cards.css
│   └── navigation.css
└── main.css (imports all)
```

---

## Landing Page Specific Guidelines

### Hero Section

- **Dark gradient background** with subtle green tint
- **Large display text** (72px desktop, 48px mobile)
- **Single primary CTA** (green button)
- **Optional secondary CTA** (ghost button)
- **Hero image/screenshot** in dark frame with green glow
- **Minimal copy:** One headline, one sub-headline, one CTA

### Feature Sections

- **3-column grid** on desktop, 1-column on mobile
- **Icons or small illustrations** (line-style, monochrome)
- **Short headings** with concise descriptions
- **Ample negative space** between cards
- **Subtle hover effects** on cards

### Social Proof

- **Dark cards** with customer quotes
- **Muted text** for attribution
- **Company logos** in grayscale with 50% opacity
- **Optional metrics** in accent green

### Pricing Section

- **Simple tables or cards** on dark background
- **Green highlight** for recommended plan only
- **Clear feature lists** with checkmarks
- **Consistent button styling** across plans

---

## Design System Checklist

When designing a new component or page, ask:

- [ ] Does it use colors from the defined palette?
- [ ] Is the typography consistent with the scale?
- [ ] Does the spacing follow the 8px system?
- [ ] Are hover/focus states defined?
- [ ] Is the component responsive?
- [ ] Does it meet accessibility standards?
- [ ] Is green used sparingly (CTAs only)?
- [ ] Does it feel premium and restrained?
- [ ] Would it work for financial data visualization?

---

## Tools & Resources

### Recommended Tools

- **Design:** Figma (with dark mode enabled)
- **Color Contrast:** WebAIM Contrast Checker
- **Typography:** Modular Scale Calculator
- **Icons:** Heroicons, Lucide, or Feather Icons (line style)
- **CSS Framework:** Tailwind CSS (with custom config) or vanilla CSS

### Reference Websites (Dark Premium SaaS)

- Linear.app (product design, interactions)
- Stripe.com (clean data visualization)
- Vercel.com (typography, spacing)
- Notion.so (dark mode implementation)

---

## Version History

- **v1.0** (January 2026) - Initial style guide established
- Premium dark theme with forest green accents
- Mobile-first responsive system
- WCAG 2.1 AA accessibility standards

---

## Notes for Developers

1. **CSS Variables:** Use custom properties for all design tokens
2. **Mobile First:** Write mobile styles first, use `min-width` media queries
3. **Progressive Enhancement:** Base functionality works without JS
4. **Performance:** Lazy load images, minimize CSS bundle
5. **Dark Mode Only:** No light mode toggle needed at launch

---

**Remember:** This is a tool for agency resource managers and finance professionals. Every design decision should prioritize clarity, data legibility, and professional credibility over visual flair.
