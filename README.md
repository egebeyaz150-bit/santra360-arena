# Santra360 Arena

A mobile-first football challenge and squad-builder experience built with Vite + React.

## Run locally

```bash
npm install
npm run dev
```

## Deploy to Vercel

1. Upload this folder to a GitHub repository (or import the repository into Vercel).
2. In Vercel, choose **New Project** and import the repository.
3. Framework preset: **Vite**.
4. Build command: `npm run build`
5. Output directory: `dist`
6. Deploy.

No environment variables or database are required for this first release. The daily challenge, streak, and squad builder run in the browser. Streak is saved locally on the visitor's device. The leaderboard and multiplayer competition are not connected to a backend yet.

## Included
- Responsive Santra360 dark / electric-green identity
- Daily football mystery-player challenge
- Answer feedback and share-to-X / native share flow
- Starting XI builder with player picker and formation selector
- Shareable lineup text
- Local streak tracking
- SEO description and Open Graph basics

## Before public launch
- Replace the demo player pool and daily question bank with a maintained content source.
- Add a backend (e.g. Supabase) for accounts, global leaderboards, shared challenge IDs and cross-device streaks.
- Add a real Open Graph preview image at `public/og-arena.png` and set `og:image` in `index.html`.
