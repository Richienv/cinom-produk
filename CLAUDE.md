# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Next.js 14 project for "Template Pro" - a premium business templates and solutions platform. It's built with TypeScript, Tailwind CSS, and incorporates modern UI components with Framer Motion animations and 3D elements using React Three Fiber. The project showcases advanced UI patterns and serves as a template for business websites.

## Development Commands

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Run linting
npm run lint
```

## Architecture

### Tech Stack
- **Framework**: Next.js 14 with App Router
- **Language**: TypeScript with strict mode
- **Styling**: Tailwind CSS with custom animations, CSS variables, and extensive keyframes
- **UI Library**: Radix UI components with shadcn/ui
- **Animations**: Framer Motion, GSAP
- **3D Graphics**: React Three Fiber with Drei utilities
- **Icons**: Lucide React, Tabler Icons, React Icons
- **Email**: EmailJS integration for contact forms
- **Charts**: Recharts for data visualization
- **Image Processing**: Browser image compression, Cloudinary integration
- **Effects**: Canvas confetti, particle systems, vaul drawer
- **Carousel**: Embla Carousel with autoplay
- **Content**: MDX processing with unified, rehype, and remark

### Project Structure
```
src/
├── app/                    # App Router pages and layouts
│   ├── (auth)/            # Authentication pages (login, signup)
│   ├── (marketing)/       # Marketing pages including blog
│   ├── contact/           # Contact page
│   ├── og/                # Dynamic OG image generation
│   └── sitemap.ts         # Generated sitemap
├── components/            # Reusable UI components
│   ├── sections/          # Page section components (hero, testimonials, etc.)
│   ├── magicui/           # Custom animated UI components (blur-fade, border-beam, etc.)
│   ├── ui/                # Base UI components (shadcn/ui)
│   └── [specialized]/     # Feature-specific components
├── lib/                   # Utilities and configuration
│   ├── blog.ts            # MDX blog processing utilities
│   ├── config.ts          # Site configuration
│   └── utils.ts           # Utility functions
└── assets/                # Font assets
```

### Key Architectural Patterns

#### Component Organization
- **Section-based composition**: Pages are built from reusable section components
- **Server/Client separation**: Appropriate use of "use client" for interactive components
- **Compound components**: Complex UI patterns broken into composable pieces
- **Custom hooks**: Window size tracking and other utilities in `lib/hooks/`

#### Styling System
- **CSS Custom Properties**: HSL-based color system with light/dark theme support
- **Design tokens**: Centralized color palette with semantic naming (color-1 through color-5)
- **Animation library**: Extensive custom keyframes for marquee, ripple, shimmer, glow effects
- **Responsive utilities**: Mobile-first approach with container queries

#### Content Management
- **MDX Processing**: Full pipeline with syntax highlighting via rehype-pretty-code
- **Frontmatter parsing**: Custom parser for blog metadata
- **Dynamic OG images**: Generated based on content titles
- **File-based routing**: Blog posts as MDX files in `content/` directory

### Configuration Details

#### Next.js Configuration
- Image optimization for localhost, randomuser.me, and images.unsplash.com
- Webpack alias configuration for `@/*` path mapping
- TypeScript with strict mode and incremental compilation

#### Tailwind Configuration
- **Base color**: Slate with CSS variables
- **Custom animations**: 15+ custom keyframes including marquee, ripple, border-beam
- **Extended theme**: Custom colors, spacing, and animation timings
- **Plugins**: tailwindcss-animate, @tailwindcss/typography

#### shadcn/ui Integration
- RSC-compatible components
- Consistent styling with `cn()` utility
- Radix UI primitives as foundation

### SEO & Performance
- **Comprehensive metadata**: OpenGraph, Twitter cards, Schema.org structured data
- **Image optimization**: Next.js Image component with remote patterns
- **Font optimization**: Inter font with preconnect optimization
- **Theme management**: next-themes with system preference detection
- **Viewport configuration**: Color scheme and theme color definitions

### Development Patterns

#### State Management
- React state for local component state
- Theme context via next-themes
- No global state management library (intentionally simple)

#### Animation Strategy
- Framer Motion for page transitions and complex animations
- GSAP for performance-critical animations
- CSS keyframes for simple, repeated animations
- Intersection Observer patterns for scroll-triggered effects

#### Content Strategy
- Static generation for blog posts
- Dynamic imports for performance
- Lazy loading for images and heavy components
- Progressive enhancement for interactive features