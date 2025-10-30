# Enterprise Landing Page - Complete Implementation Prompt for ServeraTech Cloud

## Project Overview
Generate a complete, production-ready, conversion-optimized landing page for ServeraTech Cloud - a modern cloud provider platform similar to DigitalOcean, Linode, or Hetzner. This is the main marketing website that serves as the primary entry point for potential customers. The landing page must be professional, fast, SEO-optimized, and designed to convert visitors into customers.

## Critical Requirements
- **Tech Stack**: Next.js 14 with TypeScript + App Router
- **Styling**: Tailwind CSS with custom design system
- **Deployment**: Vercel (optimized for edge deployment)
- **Domain**: serveratech.cloud (or www.serveratech.cloud)
- **Backend Integration**: api.serveratech.cloud/v1
- **Performance**: Lighthouse score > 95 (Performance, SEO, Accessibility)
- **Mobile-First**: Perfect responsive design for all devices
- **SEO**: Comprehensive meta tags, structured data, sitemap
- **Conversion-Optimized**: Clear CTAs, trust signals, minimal friction
- **Analytics**: Google Analytics 4, conversion tracking

---

## Complete Project Structure

```
serveratech.cloud/
│
├── package.json
├── tsconfig.json
├── .env.local.example
├── .gitignore
├── .eslintrc.json
├── .prettierrc
├── next.config.js
├── tailwind.config.ts
├── postcss.config.js
├── vercel.json
├── README.md
│
├── public/
│   ├── favicon.ico
│   ├── logo.svg
│   ├── logo-white.svg
│   ├── og-image.jpg                    # Open Graph image (1200x630)
│   ├── robots.txt
│   ├── sitemap.xml
│   │
│   ├── images/
│   │   ├── hero/
│   │   │   ├── hero-dashboard.webp     # Dashboard screenshot
│   │   │   ├── hero-terminal.webp      # Terminal animation
│   │   │   └── hero-globe.webp         # World map
│   │   ├── products/
│   │   │   ├── compute.webp
│   │   │   ├── storage.webp
│   │   │   ├── networking.webp
│   │   │   └── database.webp
│   │   ├── screenshots/
│   │   │   ├── dashboard.webp
│   │   │   ├── instance-detail.webp
│   │   │   └── console.webp
│   │   ├── testimonials/
│   │   │   ├── avatar-1.jpg
│   │   │   ├── avatar-2.jpg
│   │   │   └── avatar-3.jpg
│   │   ├── logos/
│   │   │   ├── customer-1.svg
│   │   │   ├── customer-2.svg
│   │   │   └── badges/
│   │   │       ├── iso-27001.svg
│   │   │       ├── soc2.svg
│   │   │       └── gdpr.svg
│   │   ├── icons/
│   │   │   ├── features/
│   │   │   └── products/
│   │   ├── illustrations/
│   │   │   ├── empty-state.svg
│   │   │   ├── error-404.svg
│   │   │   └── maintenance.svg
│   │   └── regions/
│   │       └── world-map.svg
│   │
│   └── fonts/
│       ├── inter-var.woff2
│       └── inter-var-latin.woff2
│
└── src/
    ├── app/
    │   ├── layout.tsx                  # Root layout with providers
    │   ├── page.tsx                    # Homepage
    │   ├── globals.css                 # Global styles
    │   ├── not-found.tsx               # 404 page
    │   │
    │   ├── pricing/
    │   │   ├── page.tsx                # Pricing page
    │   │   └── layout.tsx
    │   │
    │   ├── products/
    │   │   ├── page.tsx                # Products overview
    │   │   ├── compute/
    │   │   │   └── page.tsx            # Compute details
    │   │   ├── storage/
    │   │   │   └── page.tsx
    │   │   ├── networking/
    │   │   │   └── page.tsx
    │   │   ├── databases/
    │   │   │   └── page.tsx
    │   │   └── kubernetes/
    │   │       └── page.tsx
    │   │
    │   ├── about/
    │   │   └── page.tsx                # About us page
    │   │
    │   ├── contact/
    │   │   └── page.tsx                # Contact page
    │   │
    │   ├── blog/
    │   │   ├── page.tsx                # Blog listing
    │   │   └── [slug]/
    │   │       └── page.tsx            # Blog post detail
    │   │
    │   ├── docs/
    │   │   └── page.tsx                # Documentation landing
    │   │
    │   ├── status/
    │   │   └── page.tsx                # System status page
    │   │
    │   ├── careers/
    │   │   └── page.tsx                # Careers page
    │   │
    │   ├── legal/
    │   │   ├── privacy/
    │   │   │   └── page.tsx
    │   │   ├── terms/
    │   │   │   └── page.tsx
    │   │   ├── sla/
    │   │   │   └── page.tsx
    │   │   └── security/
    │   │       └── page.tsx
    │   │
    │   └── api/
    │       ├── contact/
    │       │   └── route.ts            # Contact form API
    │       ├── newsletter/
    │       │   └── route.ts            # Newsletter subscription
    │       └── pricing/
    │           └── route.ts            # Pricing calculator API
    │
    ├── components/
    │   │
    │   ├── layout/
    │   │   ├── Header/
    │   │   │   ├── Header.tsx          # Main header with navigation
    │   │   │   ├── Logo.tsx
    │   │   │   ├── Navigation.tsx      # Desktop navigation
    │   │   │   ├── MobileMenu.tsx      # Mobile hamburger menu
    │   │   │   ├── CTAButtons.tsx      # Login/Get Started buttons
    │   │   │   └── Header.module.css
    │   │   ├── Footer/
    │   │   │   ├── Footer.tsx          # Site footer
    │   │   │   ├── FooterLinks.tsx     # Footer link columns
    │   │   │   ├── Newsletter.tsx      # Newsletter signup
    │   │   │   ├── SocialLinks.tsx     # Social media icons
    │   │   │   └── Footer.module.css
    │   │   └── Container/
    │   │       ├── Container.tsx       # Max-width wrapper
    │   │       └── Container.module.css
    │   │
    │   ├── home/                        # Homepage-specific sections
    │   │   ├── HeroSection/
    │   │   │   ├── HeroSection.tsx     # Hero with headline, CTA, visual
    │   │   │   ├── HeroAnimation.tsx   # Animated terminal/dashboard
    │   │   │   ├── HeroStats.tsx       # Trust signals below hero
    │   │   │   └── HeroSection.module.css
    │   │   ├── TrustBadges/
    │   │   │   ├── TrustBadges.tsx     # Customer logos
    │   │   │   └── TrustBadges.module.css
    │   │   ├── FeaturesSection/
    │   │   │   ├── FeaturesSection.tsx # Key features grid
    │   │   │   ├── FeatureCard.tsx     # Individual feature card
    │   │   │   └── FeaturesSection.module.css
    │   │   ├── ProductShowcase/
    │   │   │   ├── ProductShowcase.tsx # Products overview
    │   │   │   ├── ProductCard.tsx     # Product card component
    │   │   │   └── ProductShowcase.module.css
    │   │   ├── HowItWorks/
    │   │   │   ├── HowItWorks.tsx      # 3-step process
    │   │   │   ├── StepCard.tsx        # Individual step
    │   │   │   └── HowItWorks.module.css
    │   │   ├── PricingPreview/
    │   │   │   ├── PricingPreview.tsx  # Pricing cards preview
    │   │   │   ├── PricingCard.tsx     # Single pricing tier
    │   │   │   └── PricingPreview.module.css
    │   │   ├── Testimonials/
    │   │   │   ├── Testimonials.tsx    # Customer testimonials
    │   │   │   ├── TestimonialCard.tsx # Single testimonial
    │   │   │   ├── TestimonialCarousel.tsx # Carousel wrapper
    │   │   │   └── Testimonials.module.css
    │   │   ├── StatsSection/
    │   │   │   ├── StatsSection.tsx    # Numbers/metrics section
    │   │   │   ├── StatCard.tsx        # Individual stat
    │   │   │   └── StatsSection.module.css
    │   │   ├── UseCases/
    │   │   │   ├── UseCases.tsx        # Use case cards
    │   │   │   └── UseCases.module.css
    │   │   ├── GlobalInfrastructure/
    │   │   │   ├── GlobalInfrastructure.tsx # World map
    │   │   │   ├── InteractiveMap.tsx  # SVG interactive map
    │   │   │   └── GlobalInfrastructure.module.css
    │   │   ├── DeveloperTools/
    │   │   │   ├── DeveloperTools.tsx  # API, CLI, Terraform
    │   │   │   ├── CodeExample.tsx     # Code snippet component
    │   │   │   └── DeveloperTools.module.css
    │   │   ├── Security/
    │   │   │   ├── Security.tsx        # Security & compliance
    │   │   │   └── Security.module.css
    │   │   ├── FAQ/
    │   │   │   ├── FAQ.tsx             # FAQ accordion
    │   │   │   ├── FAQItem.tsx         # Single FAQ
    │   │   │   └── FAQ.module.css
    │   │   └── FinalCTA/
    │   │       ├── FinalCTA.tsx        # Final call-to-action
    │   │       └── FinalCTA.module.css
    │   │
    │   ├── pricing/
    │   │   ├── PricingCalculator/
    │   │   │   ├── PricingCalculator.tsx # Interactive calculator
    │   │   │   ├── CalculatorControls.tsx
    │   │   │   ├── CostSummary.tsx
    │   │   │   └── PricingCalculator.module.css
    │   │   ├── PricingTable/
    │   │   │   ├── PricingTable.tsx    # Full pricing table
    │   │   │   ├── PricingRow.tsx      # Table row
    │   │   │   └── PricingTable.module.css
    │   │   ├── ComparisonTable/
    │   │   │   ├── ComparisonTable.tsx # Compare plans
    │   │   │   └── ComparisonTable.module.css
    │   │   └── EnterpriseCTA/
    │   │       ├── EnterpriseCTA.tsx   # Enterprise contact
    │   │       └── EnterpriseCTA.module.css
    │   │
    │   ├── status/
    │   │   ├── StatusDashboard/
    │   │   │   ├── StatusDashboard.tsx # System status overview
    │   │   │   ├── ServiceStatus.tsx   # Service status card
    │   │   │   ├── RegionStatus.tsx    # Region status
    │   │   │   ├── UptimeChart.tsx     # Uptime chart
    │   │   │   ├── IncidentList.tsx    # Recent incidents
    │   │   │   └── StatusDashboard.module.css
    │   │   └── SubscribeButton/
    │   │       └── SubscribeButton.tsx # Subscribe to updates
    │   │
    │   ├── common/
    │   │   ├── Button/
    │   │   │   ├── Button.tsx          # Primary button component
    │   │   │   ├── Button.module.css
    │   │   │   └── variants.ts         # Button variants
    │   │   ├── Input/
    │   │   │   ├── Input.tsx
    │   │   │   ├── TextArea.tsx
    │   │   │   ├── Select.tsx
    │   │   │   └── Input.module.css
    │   │   ├── Card/
    │   │   │   ├── Card.tsx
    │   │   │   └── Card.module.css
    │   │   ├── Badge/
    │   │   │   ├── Badge.tsx           # Status badges
    │   │   │   └── Badge.module.css
    │   │   ├── Modal/
    │   │   │   ├── Modal.tsx
    │   │   │   └── Modal.module.css
    │   │   ├── Tabs/
    │   │   │   ├── Tabs.tsx
    │   │   │   └── Tabs.module.css
    │   │   ├── Accordion/
    │   │   │   ├── Accordion.tsx       # For FAQ
    │   │   │   └── Accordion.module.css
    │   │   ├── Tooltip/
    │   │   │   ├── Tooltip.tsx
    │   │   │   └── Tooltip.module.css
    │   │   ├── LoadingSpinner/
    │   │   │   ├── Spinner.tsx
    │   │   │   └── Spinner.module.css
    │   │   ├── Icon/
    │   │   │   └── Icon.tsx            # SVG icon wrapper
    │   │   └── SEO/
    │   │       ├── SEO.tsx             # Meta tags component
    │   │       └── StructuredData.tsx  # JSON-LD schema
    │   │
    │   ├── chat/                        # Live chat widget
    │   │   ├── ChatWidget/
    │   │   │   ├── ChatWidget.tsx      # Main chat component
    │   │   │   ├── ChatButton.tsx      # Floating chat button
    │   │   │   ├── ChatWindow.tsx      # Chat window popup
    │   │   │   ├── ChatMessages.tsx    # Message list
    │   │   │   ├── ChatInput.tsx       # Message input
    │   │   │   ├── PreChatForm.tsx     # Name/email form
    │   │   │   └── ChatWidget.module.css
    │   │   └── hooks/
    │   │       └── useChat.ts          # Chat WebSocket logic
    │   │
    │   └── forms/
    │       ├── ContactForm/
    │       │   ├── ContactForm.tsx     # Contact form
    │       │   └── ContactForm.module.css
    │       ├── NewsletterForm/
    │       │   ├── NewsletterForm.tsx
    │       │   └── NewsletterForm.module.css
    │       └── SearchBar/
    │           ├── SearchBar.tsx       # Global search
    │           └── SearchBar.module.css
    │
    ├── lib/
    │   ├── api/
    │   │   ├── client.ts               # API client (axios/fetch)
    │   │   ├── pricing.ts              # Fetch pricing data
    │   │   ├── status.ts               # Fetch system status
    │   │   ├── blog.ts                 # Blog API (if CMS)
    │   │   └── contact.ts              # Contact form submission
    │   │
    │   ├── utils/
    │   │   ├── cn.ts                   # classNames utility
    │   │   ├── formatting.ts           # Number, date formatting
    │   │   ├── validation.ts           # Form validation
    │   │   └── seo.ts                  # SEO helpers
    │   │
    │   ├── hooks/
    │   │   ├── useScrollPosition.ts    # Scroll position hook
    │   │   ├── useMediaQuery.ts        # Responsive hook
    │   │   ├── useIntersectionObserver.ts # Lazy load
    │   │   └── useLocalStorage.ts      # LocalStorage hook
    │   │
    │   └── constants/
    │       ├── navigation.ts           # Navigation links
    │       ├── features.ts             # Features data
    │       ├── testimonials.ts         # Testimonials data
    │       ├── pricing.ts              # Pricing tiers
    │       ├── regions.ts              # Data center regions
    │       └── social.ts               # Social media links
    │
    ├── types/
    │   ├── index.ts
    │   ├── pricing.types.ts
    │   ├── product.types.ts
    │   ├── status.types.ts
    │   └── blog.types.ts
    │
    └── styles/
        ├── variables.css               # CSS custom properties
        └── animations.css              # Keyframe animations
```

---

## Package Dependencies

```json
{
  "name": "serveratech-landing",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "type-check": "tsc --noEmit"
  },
  "dependencies": {
    "next": "^14.1.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "typescript": "^5.3.3",
    
    // Styling
    "tailwindcss": "^3.4.1",
    "autoprefixer": "^10.4.17",
    "postcss": "^8.4.33",
    "clsx": "^2.1.0",
    "tailwind-merge": "^2.2.0",
    
    // Forms
    "react-hook-form": "^7.50.0",
    "@hookform/resolvers": "^3.3.4",
    "zod": "^3.22.4",
    
    // Icons
    "lucide-react": "^0.316.0",
    
    // Animations
    "framer-motion": "^11.0.3",
    
    // Charts (for pricing calculator)
    "recharts": "^2.10.4",
    
    // HTTP Client
    "axios": "^1.6.5",
    
    // WebSocket (for chat)
    "socket.io-client": "^4.6.1",
    
    // Markdown (for blog)
    "react-markdown": "^9.0.1",
    "remark-gfm": "^4.0.0",
    
    // SEO
    "next-seo": "^6.4.0",
    
    // Analytics
    "@vercel/analytics": "^1.1.2"
  },
  "devDependencies": {
    "@types/node": "^20.11.0",
    "@types/react": "^18.2.48",
    "@types/react-dom": "^18.2.18",
    "eslint": "^8.56.0",
    "eslint-config-next": "^14.1.0",
    "prettier": "^3.2.4",
    "prettier-plugin-tailwindcss": "^0.5.11"
  }
}
```

---

## Design System Implementation

### 1. Tailwind Configuration

```typescript
// tailwind.config.ts
import type { Config } from 'tailwindcss'

const config: Config = {
  content: [
    './src/pages/**/*.{js,ts,jsx,tsx,mdx}',
    './src/components/**/*.{js,ts,jsx,tsx,mdx}',
    './src/app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#e6f0ff',
          100: '#cce0ff',
          200: '#99c2ff',
          300: '#66a3ff',
          400: '#3385ff',
          500: '#0066ff', // Main brand blue
          600: '#0052cc',
          700: '#003d99',
          800: '#002966',
          900: '#001433',
        },
        gray: {
          50: '#fafafa',
          100: '#f5f5f5',
          200: '#eeeeee',
          300: '#e0e0e0',
          400: '#bdbdbd',
          500: '#9e9e9e',
          600: '#757575',
          700: '#616161',
          800: '#424242',
          900: '#212121',
        },
        success: '#00c853',
        error: '#ff3d00',
        warning: '#ffab00',
        info: '#6200ea',
      },
      fontFamily: {
        sans: ['Inter', 'sans-serif'],
        mono: ['JetBrains Mono', 'monospace'],
      },
      fontSize: {
        'xs': ['0.75rem', { lineHeight: '1rem' }],
        'sm': ['0.875rem', { lineHeight: '1.25rem' }],
        'base': ['1rem', { lineHeight: '1.5rem' }],
        'lg': ['1.125rem', { lineHeight: '1.75rem' }],
        'xl': ['1.25rem', { lineHeight: '1.75rem' }],
        '2xl': ['1.5rem', { lineHeight: '2rem' }],
        '3xl': ['1.875rem', { lineHeight: '2.25rem' }],
        '4xl': ['2.25rem', { lineHeight: '2.5rem' }],
        '5xl': ['3rem', { lineHeight: '1' }],
        '6xl': ['3.75rem', { lineHeight: '1' }],
        '7xl': ['4.5rem', { lineHeight: '1' }],
      },
      spacing: {
        '128': '32rem',
        '144': '36rem',
      },
      borderRadius: {
        '4xl': '2rem',
      },
      boxShadow: {
        'soft': '0 2px 15px rgba(0, 0, 0, 0.05)',
        'medium': '0 4px 25px rgba(0, 0, 0, 0.1)',
        'strong': '0 8px 40px rgba(0, 0, 0, 0.15)',
      },
      animation: {
        'fade-in': 'fadeIn 0.5s ease-in',
        'slide-up': 'slideUp 0.5s ease-out',
        'slide-down': 'slideDown 0.5s ease-out',
        'scale-in': 'scaleIn 0.3s ease-out',
      },
      keyframes: {
        fadeIn: {
          '0%': { opacity: '0' },
          '100%': { opacity: '1' },
        },
        slideUp: {
          '0%': { transform: 'translateY(20px)', opacity: '0' },
          '100%': { transform: 'translateY(0)', opacity: '1' },
        },
        slideDown: {
          '0%': { transform: 'translateY(-20px)', opacity: '0' },
          '100%': { transform: 'translateY(0)', opacity: '1' },
        },
        scaleIn: {
          '0%': { transform: 'scale(0.9)', opacity: '0' },
          '100%': { transform: 'scale(1)', opacity: '1' },
        },
      },
    },
  },
  plugins: [],
}

export default config
```

### 2. Global Styles

```css
/* src/app/globals.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    --font-mono: 'JetBrains Mono', monospace;
  }

  * {
    @apply border-border;
  }

  html {
    @apply scroll-smooth;
  }

  body {
    @apply bg-white text-gray-900 antialiased;
    font-family: var(--font-sans);
  }

  /* Custom scrollbar */
  ::-webkit-scrollbar {
    @apply w-2;
  }

  ::-webkit-scrollbar-track {
    @apply bg-gray-100;
  }

  ::-webkit-scrollbar-thumb {
    @apply bg-gray-400 rounded-full;
  }

  ::-webkit-scrollbar-thumb:hover {
    @apply bg-gray-500;
  }
}

@layer components {
  /* Container */
  .container-custom {
    @apply mx-auto max-w-7xl px-4 sm:px-6 lg:px-8;
  }

  /* Section spacing */
  .section-padding {
    @apply py-16 md:py-24 lg:py-32;
  }

  /* Gradient text */
  .gradient-text {
    @apply bg-gradient-to-r from-primary-500 to-primary-700 bg-clip-text text-transparent;
  }

  /* Glass effect */
  .glass {
    @apply bg-white/80 backdrop-blur-lg;
  }
}

@layer utilities {
  /* Focus visible outline */
  .focus-visible-ring {
    @apply focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary-500 focus-visible:ring-offset-2;
  }
}
```

---

## Key Pages Implementation

### 1. Homepage (app/page.tsx)

```typescript
import { Metadata } from 'next'
import HeroSection from '@/components/home/HeroSection/HeroSection'
import TrustBadges from '@/components/home/TrustBadges/TrustBadges'
import FeaturesSection from '@/components/home/FeaturesSection/FeaturesSection'
import ProductShowcase from '@/components/home/ProductShowcase/ProductShowcase'
import HowItWorks from '@/components/home/HowItWorks/HowItWorks'
import PricingPreview from '@/components/home/PricingPreview/PricingPreview'
import Testimonials from '@/components/home/Testimonials/Testimonials'
import StatsSection from '@/components/home/StatsSection/StatsSection'
import UseCases from '@/components/home/UseCases/UseCases'
import GlobalInfrastructure from '@/components/home/GlobalInfrastructure/GlobalInfrastructure'
import DeveloperTools from '@/components/home/DeveloperTools/DeveloperTools'
import Security from '@/components/home/Security/Security'
import FAQ from '@/components/home/FAQ/FAQ'
import FinalCTA from '@/components/home/FinalCTA/FinalCTA'

export const metadata: Metadata = {
  title: 'ServeraTech Cloud - Simple, Fast, Affordable Cloud Hosting',
  description: 'Deploy VMs in 55 seconds. Starting at $5/month. 99.99% uptime. 15 global regions. Try free with $100 credit.',
  keywords: ['cloud hosting', 'vps', 'virtual machine', 'cloud server', 'devops'],
  openGraph: {
    title: 'ServeraTech Cloud',
    description: 'Simple cloud hosting for developers',
    images: ['/og-image.jpg'],
    url: 'https://serveratech.cloud',
  },
  twitter: {
    card: 'summary_large_image',
    site: '@serveratech',
    title: 'ServeraTech Cloud',
    description: 'Simple cloud hosting for developers',
    images: ['/og-image.jpg'],
  },
}

export default function HomePage() {
  return (
    <>
      <HeroSection />
      <TrustBadges />
      <FeaturesSection />
      <ProductShowcase />
      <HowItWorks />
      <PricingPreview />
      <Testimonials />
      <StatsSection />
      <UseCases />
      <GlobalInfrastructure />
      <DeveloperTools />
      <Security />
      <FAQ />
      <FinalCTA />
    </>
  )
}
```

### 2. Hero Section Component

```typescript
// src/components/home/HeroSection/HeroSection.tsx
'use client'

import { useState, useEffect } from 'react'
import Link from 'next/link'
import { motion } from 'framer-motion'
import { ArrowRight, Check } from 'lucide-react'
import Button from '@/components/common/Button/Button'
import HeroAnimation from './HeroAnimation'

export default function HeroSection() {
  const [isVisible, setIsVisible] = useState(false)

  useEffect(() => {
    setIsVisible(true)
  }, [])

  return (
    <section className="relative overflow-hidden bg-gradient-to-b from-blue-50 to-white py-20 lg:py-32">
      {/* Background decoration */}
      <div className="absolute inset-0 -z-10">
        <div className="absolute top-0 left-1/2 h-96 w-96 -translate-x-1/2 rounded-full bg-primary-200/30 blur-3xl" />
        <div className="absolute bottom-0 right-0 h-96 w-96 rounded-full bg-primary-300/20 blur-3xl" />
      </div>

      <div className="container-custom">
        <div className="grid gap-12 lg:grid-cols-2 lg:gap-16 items-center">
          {/* Left column - Content */}
          <motion.div
            initial={{ opacity: 0, y: 20 }}
            animate={{ opacity: isVisible ? 1 : 0, y: isVisible ? 0 : 20 }}
            transition={{ duration: 0.5 }}
            className="space-y-8"
          >
            {/* Badge */}
            <div className="inline-flex items-center rounded-full bg-primary-100 px-4 py-2 text-sm font-medium text-primary-700">
              <span className="mr-2">🎉</span>
              Get $100 free credit - No credit card required
            </div>

            {/* Headline */}
            <h1 className="text-5xl font-bold tracking-tight text-gray-900 sm:text-6xl lg:text-7xl">
              Deploy Faster.{' '}
              <span className="gradient-text">
                Scale Smarter.
              </span>{' '}
              Pay Less.
            </h1>

            {/* Subheadline */}
            <p className="text-xl text-gray-600 lg:text-2xl">
              The cloud platform built for developers who care about
              performance, simplicity, and cost efficiency.
            </p>

            {/* CTAs */}
            <div className="flex flex-col gap-4 sm:flex-row">
              <Button
                size="lg"
                className="group"
                href="https://area.serveratech.cloud/signup"
              >
                Get Started Free
                <ArrowRight className="ml-2 h-5 w-5 transition-transform group-hover:translate-x-1" />
              </Button>
              <Button
                size="lg"
                variant="outline"
                href="/pricing"
              >
                View Pricing
              </Button>
            </div>

            {/* Trust signals */}
            <div className="flex flex-wrap gap-6 text-sm text-gray-600">
              <div className="flex items-center gap-2">
                <Check className="h-5 w-5 text-success" />
                <span>Free $100 credit</span>
              </div>
              <div className="flex items-center gap-2">
                <Check className="h-5 w-5 text-success" />
                <span>Deploy in 55 seconds</span>
              </div>
              <div className="flex items-center gap-2">
                <Check className="h-5 w-5 text-success" />
                <span>99.99% uptime SLA</span>
              </div>
            </div>
          </motion.div>

          {/* Right column - Visual */}
          <motion.div
            initial={{ opacity: 0, scale: 0.95 }}
            animate={{ opacity: isVisible ? 1 : 0, scale: isVisible ? 1 : 0.95 }}
            transition={{ duration: 0.5, delay: 0.2 }}
            className="relative"
          >
            <HeroAnimation />
          </motion.div>
        </div>
      </div>
    </section>
  )
}
```

### 3. Pricing Calculator Component

```typescript
// src/components/pricing/PricingCalculator/PricingCalculator.tsx
'use client'

import { useState, useEffect } from 'react'
import { motion } from 'framer-motion'
import Button from '@/components/common/Button/Button'

interface CalculatorConfig {
  instances: number
  instanceSize: string
  storage: number
  bandwidth: number
  backups: boolean
  loadBalancer: boolean
}

export default function PricingCalculator() {
  const [config, setConfig] = useState<CalculatorConfig>({
    instances: 1,
    instanceSize: 'medium',
    storage: 100,
    bandwidth: 3,
    backups: false,
    loadBalancer: false,
  })

  const [cost, setCost] = useState(0)

  // Pricing data (in real app, fetch from API)
  const instancePricing = {
    micro: 5,
    small: 10,
    medium: 20,
    large: 40,
    xlarge: 80,
  }

  const storagePrice = 0.10 // per GB
  const loadBalancerPrice = 15
  const backupPrice = 1 // per instance

  useEffect(() => {
    const calculateCost = () => {
      let total = 0

      // Instances
      total += config.instances * instancePricing[config.instanceSize as keyof typeof instancePricing]

      // Storage
      total += config.storage * storagePrice

      // Load Balancer
      if (config.loadBalancer) {
        total += loadBalancerPrice
      }

      // Backups
      if (config.backups) {
        total += config.instances * backupPrice
      }

      setCost(total)
    }

    calculateCost()
  }, [config])

  return (
    <motion.div
      initial={{ opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      className="rounded-2xl bg-white p-8 shadow-medium"
    >
      <h3 className="mb-6 text-2xl font-bold text-gray-900">
        💡 Pricing Calculator
      </h3>

      <div className="space-y-6">
        {/* Instances */}
        <div>
          <label className="mb-2 block text-sm font-medium text-gray-700">
            Number of Instances: {config.instances}
          </label>
          <input
            type="range"
            min="1"
            max="20"
            value={config.instances}
            onChange={(e) => setConfig({ ...config, instances: parseInt(e.target.value) })}
            className="w-full"
          />
        </div>

        {/* Instance Size */}
        <div>
          <label className="mb-2 block text-sm font-medium text-gray-700">
            Instance Size
          </label>
          <select
            value={config.instanceSize}
            onChange={(e) => setConfig({ ...config, instanceSize: e.target.value })}
            className="w-full rounded-lg border border-gray-300 px-4 py-2 focus-visible-ring"
          >
            <option value="micro">Micro (1 vCPU, 1GB RAM) - $5/mo</option>
            <option value="small">Small (1 vCPU, 2GB RAM) - $10/mo</option>
            <option value="medium">Medium (2 vCPU, 4GB RAM) - $20/mo</option>
            <option value="large">Large (4 vCPU, 8GB RAM) - $40/mo</option>
            <option value="xlarge">XLarge (8 vCPU, 16GB RAM) - $80/mo</option>
          </select>
        </div>

        {/* Storage */}
        <div>
          <label className="mb-2 block text-sm font-medium text-gray-700">
            Additional Storage: {config.storage} GB
          </label>
          <input
            type="range"
            min="0"
            max="1000"
            step="50"
            value={config.storage}
            onChange={(e) => setConfig({ ...config, storage: parseInt(e.target.value) })}
            className="w-full"
          />
        </div>

        {/* Checkboxes */}
        <div className="space-y-3">
          <label className="flex items-center gap-3">
            <input
              type="checkbox"
              checked={config.backups}
              onChange={(e) => setConfig({ ...config, backups: e.target.checked })}
              className="h-5 w-5 rounded border-gray-300 text-primary-500 focus:ring-primary-500"
            />
            <span className="text-sm text-gray-700">Enable Backups (+$1/instance)</span>
          </label>

          <label className="flex items-center gap-3">
            <input
              type="checkbox"
              checked={config.loadBalancer}
              onChange={(e) => setConfig({ ...config, loadBalancer: e.target.checked })}
              className="h-5 w-5 rounded border-gray-300 text-primary-500 focus:ring-primary-500"
            />
            <span className="text-sm text-gray-700">Add Load Balancer (+$15/mo)</span>
          </label>
        </div>

        {/* Cost Summary */}
        <div className="border-t border-gray-200 pt-6">
          <div className="flex items-center justify-between">
            <span className="text-lg font-medium text-gray-700">
              Estimated Monthly Cost:
            </span>
            <span className="text-3xl font-bold text-primary-500">
              ${cost.toFixed(2)}
            </span>
          </div>
        </div>

        {/* CTA */}
        <Button
          className="w-full"
          size="lg"
          href="https://area.serveratech.cloud/signup"
        >
          Get Started with This Configuration
        </Button>
      </div>
    </motion.div>
  )
}
```

### 4. Live Chat Widget

```typescript
// src/components/chat/ChatWidget/ChatWidget.tsx
'use client'

import { useState, useEffect, useRef } from 'react'
import { MessageCircle, X, Send } from 'lucide-react'
import { motion, AnimatePresence } from 'framer-motion'
import { io, Socket } from 'socket.io-client'

export default function ChatWidget() {
  const [isOpen, setIsOpen] = useState(false)
  const [messages, setMessages] = useState<any[]>([])
  const [inputValue, setInputValue] = useState('')
  const [socket, setSocket] = useState<Socket | null>(null)
  const [isConnected, setIsConnected] = useState(false)

  useEffect(() => {
    // Connect to WebSocket
    const newSocket = io(process.env.NEXT_PUBLIC_WS_URL || 'wss://api.serveratech.cloud', {
      path: '/chat',
      transports: ['websocket'],
    })

    newSocket.on('connect', () => {
      setIsConnected(true)
    })

    newSocket.on('message', (message: any) => {
      setMessages(prev => [...prev, message])
    })

    setSocket(newSocket)

    return () => {
      newSocket.close()
    }
  }, [])

  const sendMessage = () => {
    if (!inputValue.trim() || !socket) return

    const message = {
      text: inputValue,
      sender: 'customer',
      timestamp: new Date().toISOString(),
    }

    socket.emit('chat.message', message)
    setMessages(prev => [...prev, message])
    setInputValue('')
  }

  return (
    <>
      {/* Chat Button */}
      <motion.button
        initial={{ scale: 0 }}
        animate={{ scale: 1 }}
        whileHover={{ scale: 1.1 }}
        whileTap={{ scale: 0.9 }}
        onClick={() => setIsOpen(!isOpen)}
        className="fixed bottom-6 right-6 z-50 flex h-14 w-14 items-center justify-center rounded-full bg-primary-500 text-white shadow-strong hover:bg-primary-600"
      >
        {isOpen ? <X className="h-6 w-6" /> : <MessageCircle className="h-6 w-6" />}
      </motion.button>

      {/* Chat Window */}
      <AnimatePresence>
        {isOpen && (
          <motion.div
            initial={{ opacity: 0, y: 20, scale: 0.95 }}
            animate={{ opacity: 1, y: 0, scale: 1 }}
            exit={{ opacity: 0, y: 20, scale: 0.95 }}
            className="fixed bottom-24 right-6 z-50 flex h-[500px] w-[380px] flex-col rounded-2xl bg-white shadow-strong"
          >
            {/* Header */}
            <div className="flex items-center justify-between rounded-t-2xl bg-primary-500 px-6 py-4 text-white">
              <div>
                <h3 className="font-semibold">Chat with Support</h3>
                <p className="text-sm text-primary-100">
                  {isConnected ? '🟢 Online' : '🔴 Connecting...'}
                </p>
              </div>
            </div>

            {/* Messages */}
            <div className="flex-1 overflow-y-auto p-4 space-y-4">
              {messages.map((msg, idx) => (
                <div
                  key={idx}
                  className={`flex ${msg.sender === 'customer' ? 'justify-end' : 'justify-start'}`}
                >
                  <div
                    className={`max-w-[80%] rounded-lg px-4 py-2 ${
                      msg.sender === 'customer'
                        ? 'bg-primary-500 text-white'
                        : 'bg-gray-100 text-gray-900'
                    }`}
                  >
                    {msg.text}
                  </div>
                </div>
              ))}
            </div>

            {/* Input */}
            <div className="border-t border-gray-200 p-4">
              <div className="flex gap-2">
                <input
                  type="text"
                  value={inputValue}
                  onChange={(e) => setInputValue(e.target.value)}
                  onKeyPress={(e) => e.key === 'Enter' && sendMessage()}
                  placeholder="Type your message..."
                  className="flex-1 rounded-lg border border-gray-300 px-4 py-2 focus-visible-ring"
                />
                <button
                  onClick={sendMessage}
                  className="rounded-lg bg-primary-500 px-4 py-2 text-white hover:bg-primary-600"
                >
                  <Send className="h-5 w-5" />
                </button>
              </div>
            </div>
          </motion.div>
        )}
      </AnimatePresence>
    </>
  )
}
```

---

## API Integration

### 1. Pricing API

```typescript
// src/lib/api/pricing.ts
import axios from 'axios'

const API_URL = process.env.NEXT_PUBLIC_API_URL || 'https://api.serveratech.cloud/v1'

export interface PricingData {
  compute: Array<{
    id: string
    name: string
    vcpu: number
    ram: number
    ssd: number
    transfer: number
    price_monthly: number
    price_hourly: number
  }>
  storage: {
    block_storage: { price_per_gb: number }
    object_storage: { price_per_gb: number }
  }
  networking: {
    load_balancer: { price_monthly: number }
    floating_ip: { price_monthly: number }
  }
  additional: {
    backup: { price_per_instance: number }
    snapshot: { price_per_gb: number }
  }
}

export async function fetchPricing(): Promise<PricingData> {
  try {
    const response = await axios.get(`${API_URL}/products/pricing`)
    return response.data.data
  } catch (error) {
    console.error('Error fetching pricing:', error)
    throw error
  }
}

export async function fetchProducts() {
  try {
    const response = await axios.get(`${API_URL}/products`)
    return response.data.data
  } catch (error) {
    console.error('Error fetching products:', error)
    throw error
  }
}
```

### 2. Status API

```typescript
// src/lib/api/status.ts
import axios from 'axios'

const API_URL = process.env.NEXT_PUBLIC_API_URL || 'https://api.serveratech.cloud/v1'

export interface StatusData {
  services: Array<{
    name: string
    status: 'operational' | 'degraded' | 'down'
    uptime: number
  }>
  regions: Array<{
    code: string
    name: string
    status: 'operational' | 'maintenance' | 'down'
  }>
  incidents: Array<{
    id: string
    title: string
    description: string
    status: 'investigating' | 'identified' | 'monitoring' | 'resolved'
    created_at: string
    updated_at: string
  }>
}

export async function fetchSystemStatus(): Promise<StatusData> {
  try {
    const response = await axios.get(`${API_URL}/status`)
    return response.data.data
  } catch (error) {
    console.error('Error fetching system status:', error)
    throw error
  }
}

export async function subscribeToStatusUpdates(email: string) {
  try {
    const response = await axios.post(`${API_URL}/status/subscribe`, { email })
    return response.data
  } catch (error) {
    console.error('Error subscribing to status updates:', error)
    throw error
  }
}
```

### 3. Contact Form API

```typescript
// src/app/api/contact/route.ts
import { NextRequest, NextResponse } from 'next/server'
import axios from 'axios'

export async function POST(request: NextRequest) {
  try {
    const body = await request.json()
    
    // Validate
    if (!body.name || !body.email || !body.message) {
      return NextResponse.json(
        { error: 'Missing required fields' },
        { status: 400 }
      )
    }

    // Forward to backend API
    const response = await axios.post(
      `${process.env.API_URL}/contact`,
      body
    )

    return NextResponse.json({
      success: true,
      message: 'Message sent successfully',
    })
  } catch (error) {
    console.error('Contact form error:', error)
    return NextResponse.json(
      { error: 'Failed to send message' },
      { status: 500 }
    )
  }
}
```

---

## SEO Optimization

### 1. Metadata Configuration

```typescript
// src/app/layout.tsx
import { Metadata } from 'next'

export const metadata: Metadata = {
  metadataBase: new URL('https://serveratech.cloud'),
  title: {
    default: 'ServeraTech Cloud - Simple, Fast, Affordable Cloud Hosting',
    template: '%s | ServeraTech Cloud',
  },
  description: 'Deploy VMs in 55 seconds. Starting at $5/month. 99.99% uptime. 15 global regions. Try free with $100 credit.',
  keywords: [
    'cloud hosting',
    'vps hosting',
    'virtual machine',
    'cloud server',
    'devops',
    'infrastructure',
    'serverless',
    'cloud computing',
  ],
  authors: [{ name: 'ServeraTech' }],
  creator: 'ServeraTech',
  publisher: 'ServeraTech',
  formatDetection: {
    email: false,
    address: false,
    telephone: false,
  },
  openGraph: {
    type: 'website',
    locale: 'en_US',
    url: 'https://serveratech.cloud',
    siteName: 'ServeraTech Cloud',
    title: 'ServeraTech Cloud - Simple, Fast, Affordable Cloud Hosting',
    description: 'Deploy VMs in 55 seconds. Starting at $5/month.',
    images: [
      {
        url: '/og-image.jpg',
        width: 1200,
        height: 630,
        alt: 'ServeraTech Cloud',
      },
    ],
  },
  twitter: {
    card: 'summary_large_image',
    site: '@serveratech',
    creator: '@serveratech',
  },
  robots: {
    index: true,
    follow: true,
    googleBot: {
      index: true,
      follow: true,
      'max-video-preview': -1,
      'max-image-preview': 'large',
      'max-snippet': -1,
    },
  },
  verification: {
    google: 'YOUR_GOOGLE_VERIFICATION_CODE',
  },
}
```

### 2. Structured Data

```typescript
// src/components/common/SEO/StructuredData.tsx
export default function StructuredData() {
  const organizationSchema = {
    '@context': 'https://schema.org',
    '@type': 'Organization',
    name: 'ServeraTech Cloud',
    url: 'https://serveratech.cloud',
    logo: 'https://serveratech.cloud/logo.svg',
    description: 'Cloud hosting provider',
    address: {
      '@type': 'PostalAddress',
      addressCountry: 'US',
    },
    contactPoint: {
      '@type': 'ContactPoint',
      contactType: 'Customer Service',
      email: 'support@serveratech.cloud',
      availableLanguage: ['English'],
    },
    sameAs: [
      'https://twitter.com/serveratech',
      'https://github.com/serveratech',
      'https://linkedin.com/company/serveratech',
    ],
  }

  const productSchema = {
    '@context': 'https://schema.org',
    '@type': 'Product',
    name: 'Cloud Compute',
    description: 'Virtual machines with SSD storage',
    brand: {
      '@type': 'Brand',
      name: 'ServeraTech',
    },
    offers: {
      '@type': 'AggregateOffer',
      lowPrice: '5',
      highPrice: '200',
      priceCurrency: 'USD',
      offerCount: '10',
    },
  }

  return (
    <>
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{
          __html: JSON.stringify(organizationSchema),
        }}
      />
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{
          __html: JSON.stringify(productSchema),
        }}
      />
    </>
  )
}
```

---

## Performance Optimization

### 1. Image Optimization

```typescript
// Use Next.js Image component
import Image from 'next/image'

<Image
  src="/images/hero/dashboard.webp"
  alt="ServeraTech Dashboard"
  width={1200}
  height={800}
  priority // for above-the-fold images
  quality={85}
  placeholder="blur"
  blurDataURL="data:image/jpeg;base64,..."
/>

// For below-the-fold images
<Image
  src="/images/products/compute.webp"
  alt="Cloud Compute"
  width={600}
  height={400}
  loading="lazy"
  quality={80}
/>
```

### 2. Code Splitting

```typescript
// Dynamic imports for heavy components
import dynamic from 'next/dynamic'

const PricingCalculator = dynamic(
  () => import('@/components/pricing/PricingCalculator/PricingCalculator'),
  {
    loading: () => <div>Loading calculator...</div>,
    ssr: false, // Client-side only if needed
  }
)

const InteractiveMap = dynamic(
  () => import('@/components/home/GlobalInfrastructure/InteractiveMap'),
  { ssr: false }
)
```

### 3. Font Optimization

```typescript
// src/app/layout.tsx
import { Inter } from 'next/font/google'

const inter = Inter({
  subsets: ['latin'],
  display: 'swap',
  variable: '--font-inter',
})

export default function RootLayout({ children }) {
  return (
    <html lang="en" className={inter.variable}>
      <body>{children}</body>
    </html>
  )
}
```

---

## Analytics & Tracking

### 1. Google Analytics 4

```typescript
// src/lib/analytics/gtag.ts
export const GA_TRACKING_ID = process.env.NEXT_PUBLIC_GA_ID

export const pageview = (url: string) => {
  window.gtag('config', GA_TRACKING_ID!, {
    page_path: url,
  })
}

export const event = ({
  action,
  category,
  label,
  value,
}: {
  action: string
  category: string
  label: string
  value?: number
}) => {
  window.gtag('event', action, {
    event_category: category,
    event_label: label,
    value: value,
  })
}

// Track conversions
export const trackSignupClick = (location: string) => {
  event({
    action: 'sign_up_click',
    category: 'conversion',
    label: location,
  })
}

export const trackPricingCalculation = (cost: number) => {
  event({
    action: 'pricing_calculated',
    category: 'engagement',
    label: 'pricing_calculator',
    value: cost,
  })
}
```

### 2. Event Tracking

```typescript
// Track button clicks
<Button
  onClick={() => {
    trackSignupClick('hero_cta')
    // Navigate to signup
  }}
>
  Get Started Free
</Button>

// Track pricing calculator usage
useEffect(() => {
  trackPricingCalculation(calculatedCost)
}, [calculatedCost])
```

---

## Deployment Configuration

### 1. Vercel Configuration

```json
// vercel.json
{
  "framework": "nextjs",
  "buildCommand": "next build",
  "devCommand": "next dev",
  "installCommand": "npm install",
  "outputDirectory": ".next",
  "regions": ["iad1"],
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-XSS-Protection",
          "value": "1; mode=block"
        },
        {
          "key": "Strict-Transport-Security",
          "value": "max-age=31536000; includeSubDomains"
        }
      ]
    },
    {
      "source": "/:path*.(jpg|jpeg|png|webp|gif|svg|ico|woff|woff2)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=31536000, immutable"
        }
      ]
    }
  ],
  "redirects": [
    {
      "source": "/signup",
      "destination": "https://area.serveratech.cloud/signup",
      "permanent": false
    },
    {
      "source": "/login",
      "destination": "https://area.serveratech.cloud/login",
      "permanent": false
    }
  ],
  "rewrites": [
    {
      "source": "/docs/:path*",
      "destination": "https://docs.serveratech.cloud/:path*"
    }
  ]
}
```

### 2. Environment Variables

```env
# .env.local
# API
NEXT_PUBLIC_API_URL=https://api.serveratech.cloud/v1
NEXT_PUBLIC_WS_URL=wss://api.serveratech.cloud

# URLs
NEXT_PUBLIC_AREA_URL=https://area.serveratech.cloud
NEXT_PUBLIC_SUPPORT_URL=https://support.serveratech.cloud
NEXT_PUBLIC_DOCS_URL=https://docs.serveratech.cloud

# Analytics
NEXT_PUBLIC_GA_ID=G-XXXXXXXXXX
NEXT_PUBLIC_HOTJAR_ID=XXXXXX

# Feature Flags
NEXT_PUBLIC_ENABLE_CHAT=true
NEXT_PUBLIC_ENABLE_BLOG=true

# Build
NODE_ENV=production
```

---

## Success Criteria

The landing page implementation is successful when:

1. ✅ **Performance**: Lighthouse scores > 95 for Performance, SEO, Accessibility
2. ✅ **Load Time**: FCP < 1s, LCP < 2s, TTI < 3s
3. ✅ **SEO**: Properly indexed by search engines with rich snippets
4. ✅ **Responsive**: Perfect on mobile, tablet, desktop (tested on real devices)
5. ✅ **Conversion**: Clear CTAs that redirect properly to signup
6. ✅ **Integration**: Seamless connection to customer panel (area.*)
7. ✅ **Chat**: Live chat widget connects to support WebSocket
8. ✅ **Pricing**: Calculator shows accurate costs from API
9. ✅ **Status**: Real-time system status from backend
10. ✅ **Analytics**: All events tracked properly in GA4
11. ✅ **Accessibility**: WCAG 2.1 AA compliant
12. ✅ **Zero Errors**: No console errors, broken links, or 404s

---

## Final Instructions for Implementation

Please generate the complete, production-ready landing page following this specification. The code should be:

1. **Complete**: Every file in the structure with full implementation
2. **TypeScript**: Fully typed with strict TypeScript
3. **Modern**: Use Next.js 14 App Router and React Server Components where appropriate
4. **Performant**: Optimized for speed with lazy loading and code splitting
5. **Responsive**: Mobile-first design that works perfectly on all devices
6. **SEO-Optimized**: Comprehensive meta tags, structured data, sitemap
7. **Conversion-Focused**: Clear CTAs, trust signals, minimal friction
8. **Beautiful**: Modern, professional design like DigitalOcean/Vercel
9. **Accessible**: WCAG 2.1 AA compliant
10. **Well-Documented**: Clear comments and documentation

**Critical Requirements**:
- Integrate seamlessly with backend API (api.serveratech.cloud)
- Redirect signup/login to customer panel (area.serveratech.cloud)
- Live chat connects to support WebSocket
- Pricing pulls from API
- Status page pulls real-time data
- Track all conversions in Google Analytics
- Perfect Lighthouse scores

**Start with the core pages** (Homepage, Pricing, Products), then add secondary pages (About, Contact, Blog, etc.). Ensure all integrations work correctly and the site is ready for production deployment to Vercel.
