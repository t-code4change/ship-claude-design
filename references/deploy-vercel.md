# Deploy to Vercel

## Prerequisites
```bash
npm i -g vercel
vercel login        # Opens browser auth
```

## Full Workflow

### 1. Link & Deploy
```bash
# First time — interactive setup
vercel

# Production deploy
vercel --prod
```

On first run, Vercel auto-detects Next.js, creates `.vercel/project.json`.

### 2. Environment Variables
```bash
# Add env var (interactive value prompt)
vercel env add NEXT_PUBLIC_API_URL production

# Pull all env vars to .env.local
vercel env pull

# Set at deploy time
vercel --build-env MY_KEY=value --prod
```

### 3. Custom Domain
```bash
vercel alias <deployment-url> yourdomain.com
# or via Vercel dashboard → Project → Domains
```

### 4. Check Deployment
```bash
vercel list          # List recent deployments
vercel inspect <url> # Inspect deployment details
```

## vercel.json (optional)
```json
{
  "buildCommand": "next build",
  "outputDirectory": ".next",
  "regions": ["iad1"]
}
```

## GitHub Auto-Deploy Setup
After linking GitHub repo in Vercel dashboard:
- Push to `main` → production deploy
- Push to any branch → preview deploy

Or via CLI:
```bash
gh repo create <name> --public --source=. --push
# Then in Vercel dashboard: New Project → Import Git Repository
```

## Quick Reference
```bash
vercel              # Preview deploy
vercel --prod       # Production deploy
vercel --yes        # Skip prompts
vercel logs <url>   # View logs
vercel env ls       # List env vars
vercel domains ls   # List domains
```
