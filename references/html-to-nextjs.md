# HTML → Next.js Conversion

## Project Structure
```
app/
├── layout.tsx          # Root layout (shared nav/footer)
├── page.tsx            # / (home)
├── about/page.tsx      # /about
├── opengraph-image.tsx # OG image for /
├── globals.css
components/
├── Header.tsx
├── Footer.tsx
└── [Section].tsx       # One component per <section>
public/
└── images/             # Extracted images
```

## HTML → Component Rules

**Attribute conversion:**
- `class=` → `className=`
- `for=` → `htmlFor=`
- `onclick=` → `onClick={handler}`
- `style="..."` → keep as `style={{}}` or convert to Tailwind

**Extract components from:**
- `<header>` → `components/Header.tsx`
- `<footer>` → `components/Footer.tsx`
- `<section>` → named component (e.g. `HeroSection`, `FeaturesSection`)
- Repeated `<div class="card">` → single `Card.tsx` with props

**Interactivity:** Add `'use client'` only to components with `useState`/`onClick`.

## Inline Styles → Tailwind
```
display: flex; gap: 16px    → className="flex gap-4"
padding: 20px               → className="p-5"
background: #f0f0f0         → className="bg-gray-100"
font-size: 48px             → className="text-5xl"
border-radius: 8px          → className="rounded-lg"
```

For complex/unique styles, use `style={{}}` inline or CSS Modules.

## Page Template
```tsx
// app/page.tsx
import type { Metadata } from 'next'
import { HeroSection } from '@/components/HeroSection'
import { FeaturesSection } from '@/components/FeaturesSection'

export const metadata: Metadata = {
  title: 'Page Title',
  description: 'Page description',
}

export default function HomePage() {
  return (
    <main>
      <HeroSection />
      <FeaturesSection />
    </main>
  )
}
```

## Root Layout
```tsx
// app/layout.tsx
import type { Metadata } from 'next'
import { Header } from '@/components/Header'
import { Footer } from '@/components/Footer'
import './globals.css'

export const metadata: Metadata = {
  metadataBase: new URL('https://yourdomain.com'),
  title: { template: '%s | Site Name', default: 'Site Name' },
  description: 'Site description',
}

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <Header />
        {children}
        <Footer />
      </body>
    </html>
  )
}
```

## Images
Replace `<img src="data:image/...;base64,...">` with:
1. Decode base64 → save to `public/images/filename.png`
2. Use Next.js Image: `import Image from 'next/image'`
   ```tsx
   <Image src="/images/hero.png" alt="Hero" width={1200} height={600} priority />
   ```
