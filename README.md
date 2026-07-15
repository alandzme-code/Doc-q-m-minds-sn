# Sentinel AI — Hero Landing Page

Full-screen dark hero for "SENTINEL AI", built with React + Vite + TypeScript + Tailwind CSS + shadcn/ui, with an embedded Spline 3D scene as the hero background.

## Setup

```bash
npm install
npm run dev
```

Then open the printed local URL (usually `http://localhost:5173`).

## Build

```bash
npm run build
npm run preview
```

## Structure

- `src/index.css` — HSL theme tokens (dark only) and Tailwind layers
- `tailwind.config.ts` — color tokens, `fade-up` / `fade-in` keyframes, Sora font
- `src/components/Navbar.tsx` — fixed transparent nav with `navCta` button variant
- `src/components/HeroSection.tsx` — full-screen hero, lazy-loaded Spline background, staggered fade-up copy and CTAs
- `src/components/ui/button.tsx` — shadcn-style Button with `navCta`, `hero`, `heroOutline` variants
- `src/pages/Index.tsx` — page wrapper composing Navbar + HeroSection

## Notes

- The Spline scene (`https://prod.spline.design/Slk6b8kz3LRlKiyk/scene.splinecode`) loads via `React.lazy` + `Suspense`, so the first paint shows a solid `bg-hero-bg` fallback until the 3D embed is ready.
- The hero content wrapper is `pointer-events-none` so clicks pass through to the Spline canvas; only the two CTA buttons re-enable pointer events.
- No light mode — all theme values are defined once in `:root` in `src/index.css`.
- No mobile hamburger menu — nav links and the "Get Quote" button simply hide below `md`.
