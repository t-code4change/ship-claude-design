# SEO + OG Images Setup

## Metadata API (App Router)

### Root layout — shared SEO baseline
```tsx
// app/layout.tsx
export const metadata: Metadata = {
  metadataBase: new URL('https://yourdomain.com'),
  title: { template: '%s | Brand', default: 'Brand' },
  description: 'Site description',
  keywords: ['keyword1', 'keyword2'],
  openGraph: {
    type: 'website',
    locale: 'en_US',
    siteName: 'Brand',
  },
  twitter: { card: 'summary_large_image', creator: '@handle' },
  robots: { index: true, follow: true },
}
```

### Per-page static metadata
```tsx
// app/about/page.tsx
export const metadata: Metadata = {
  title: 'About',  // becomes "About | Brand"
  description: 'About page description',
  openGraph: { title: 'About', description: 'About page description' },
}
```

### Dynamic metadata (data-driven pages)
```tsx
export async function generateMetadata({ params }): Promise<Metadata> {
  const data = await fetchData(params.slug)
  return {
    title: data.title,
    description: data.excerpt,
    openGraph: { title: data.title, images: [data.image] },
  }
}
```

## OG Images with next/og

### Static OG image (root)
```tsx
// app/opengraph-image.tsx
import { ImageResponse } from 'next/og'

export const alt = 'Brand Name'
export const size = { width: 1200, height: 630 }
export const contentType = 'image/png'

export default function Image() {
  return new ImageResponse(
    <div style={{
      width: '100%', height: '100%',
      display: 'flex', flexDirection: 'column',
      alignItems: 'center', justifyContent: 'center',
      background: 'linear-gradient(135deg, #1a4d8f, #2563eb)',
      color: 'white', fontSize: 72, fontWeight: 700,
    }}>
      Brand Name
      <span style={{ fontSize: 32, opacity: 0.8, marginTop: 16 }}>Tagline</span>
    </div>,
    { ...size }
  )
}
```

### Per-page OG image
```tsx
// app/about/opengraph-image.tsx
import { ImageResponse } from 'next/og'
export const size = { width: 1200, height: 630 }
export const contentType = 'image/png'

export default function Image() {
  return new ImageResponse(
    <div style={{
      width: '100%', height: '100%', display: 'flex',
      alignItems: 'center', justifyContent: 'center',
      background: '#0f172a', color: 'white', fontSize: 64,
    }}>
      About Us
    </div>,
    { ...size }
  )
}
```

### OG image with custom font
```tsx
import { readFile } from 'node:fs/promises'
import { join } from 'node:path'

export default async function Image() {
  const fontData = await readFile(join(process.cwd(), 'public/fonts/bold.ttf'))
  return new ImageResponse(
    <div style={{ fontFamily: 'CustomFont' }}>Title</div>,
    {
      width: 1200, height: 630,
      fonts: [{ name: 'CustomFont', data: fontData, weight: 700 }],
    }
  )
}
```

## robots.txt & sitemap.xml
```tsx
// app/robots.ts
export default function robots() {
  return {
    rules: { userAgent: '*', allow: '/' },
    sitemap: 'https://yourdomain.com/sitemap.xml',
  }
}

// app/sitemap.ts
export default function sitemap() {
  return [
    { url: 'https://yourdomain.com', lastModified: new Date() },
    { url: 'https://yourdomain.com/about', lastModified: new Date() },
  ]
}
```

## Key constraints for ImageResponse
- Only flexbox supported (no grid, no float)
- Max bundle size 500KB (fonts + images included)
- Supported font formats: `.ttf`, `.otf`, `.woff`
- Runs on Edge Runtime — no Node.js APIs except `readFile` for local assets
- Test at: https://og-playground.vercel.app/
