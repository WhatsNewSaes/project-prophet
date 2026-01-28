# Project Prophet - Astro Static Site

Minimal, production-ready Astro marketing site scaffold.

## Project Structure

```
src/
├── layouts/
│   └── BaseLayout.astro       # Global layout with HTML boilerplate
├── pages/
│   └── index.astro            # Homepage
├── components/
│   ├── Header.astro           # Site navigation
│   ├── Footer.astro           # Site footer
│   ├── Hero.astro             # Hero section component
│   ├── Section.astro          # Generic section wrapper
│   ├── FeatureGrid.astro      # Responsive grid layout
│   └── CTA.astro              # Call-to-action section
├── styles/
│   └── global.css             # Global styles and resets
└── assets/
    ├── images/                # Image assets
    └── icons/                 # Icon assets
```

## Features

- **Static Output:** Pre-rendered HTML, no runtime server
- **Semantic HTML:** Accessible markup throughout
- **Minimal Dependencies:** Zero framework integrations
- **Mobile-First:** Responsive layouts using CSS Grid
- **Structurally Complete:** All components wired and functional

## Getting Started

### Install Dependencies

```bash
npm install
```

### Development Server

```bash
npm run dev
```

Site runs at `http://localhost:4321`

### Build for Production

```bash
npm run build
```

Output in `dist/` directory

### Preview Production Build

```bash
npm run preview
```

## Configuration

- **Output Mode:** Static (configured in `astro.config.mjs`)
- **Global Styles:** Imported once in `BaseLayout.astro`
- **No TypeScript:** Plain JavaScript/Astro only
- **No Frameworks:** Pure Astro components

## Components

### BaseLayout

Global layout wrapper with `<head>` and document structure.

```astro
<BaseLayout title="Page Title" description="Page description">
  <!-- content -->
</BaseLayout>
```

### Hero

Large heading section for page top.

```astro
<Hero heading="Main headline" subheading="Supporting text">
  <div slot="actions">
    <button>CTA</button>
  </div>
</Hero>
```

### Section

Generic content section with optional heading.

```astro
<Section id="section-id" heading="Section Title" subheading="Description">
  <!-- content -->
</Section>
```

### FeatureGrid

Responsive grid for feature cards.

```astro
<FeatureGrid columns={3}>
  <div>Feature 1</div>
  <div>Feature 2</div>
  <div>Feature 3</div>
</FeatureGrid>
```

### CTA

Call-to-action section.

```astro
<CTA heading="CTA Heading" description="Supporting text">
  <button>Primary Action</button>
</CTA>
```

## Styling Approach

- **Minimal:** No opinionated colors, typography, or visual design
- **Structural Only:** Layout, spacing, and responsive behavior
- **Scoped CSS:** Component-level styles in `<style>` blocks
- **Global Reset:** Basic CSS reset in `global.css`

## Next Steps

1. Apply visual design system (colors, typography, spacing)
2. Add actual content and copy
3. Replace placeholder buttons with proper link components
4. Add images and icons to `/src/assets`
5. Implement dark theme styles per brand guidelines
