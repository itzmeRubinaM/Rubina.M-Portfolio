<div align="center">

<img src="public/rm-logo.png" width="88" alt="RM monogram">

# Rubina Gaharali Mollah

**Selected projects, visual work and interactive experiments.**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-111827?style=flat-square&logo=react)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-v4-0891B2?style=flat-square)

[Selected work](#selected-work) · [Interaction design](#interaction-design) · [Run locally](#run-locally) · [GitHub profile](https://github.com/itzmeRubinaM)

</div>

## Selected work

| [LaunchForge](src/assets/launchforge-screenshot.png) | [SecondBrain](src/assets/secondbrain-screenshot.png) |
| :---: | :---: |
| [![LaunchForge project preview](src/assets/launchforge-screenshot.png)](src/assets/launchforge-screenshot.png) | [![SecondBrain project preview](src/assets/secondbrain-screenshot.png)](src/assets/secondbrain-screenshot.png) |

Open either preview at full resolution. The portfolio brings project case studies and an artwork gallery together in a React site.

## Interaction design

| Detail | Explore the implementation |
| --- | --- |
| Background layers | [Aurora](src/components/AuroraBackground.tsx) and [noise texture](src/components/NoiseOverlay.tsx) |
| Typography and movement | [Animated text](src/components/AnimatedText.tsx) and [marquee](src/components/MarqueeStrip.tsx) |
| Pointer interactions | [Custom cursor](src/components/CustomCursor.tsx) and [magnetic button](src/components/MagneticButton.tsx) |
| Navigation | [Navbar](src/components/Navbar.tsx), [scroll progress](src/components/ScrollProgress.tsx) and [theme toggle](src/components/ThemeToggle.tsx) |

The site uses Framer Motion, GSAP and Lenis for movement, with Tailwind CSS and shadcn/ui components built on Radix primitives.

## Run locally

Use Node.js 22 and npm 9 or later.

```sh
git clone https://github.com/itzmeRubinaM/Rubina.M-Portfolio.git
cd Rubina.M-Portfolio
npm ci
npm run dev
```

Open the URL Vite prints, usually [localhost:5173](http://localhost:5173). For pnpm, use `pnpm install` and `pnpm dev` instead.

| Command | Purpose |
| --- | --- |
| `npm run typecheck` | Check TypeScript without writing output |
| `npm run build` | Type-check and build the site into `dist/` |
| `npm run preview` | Inspect the production build locally |

## Editing the site

Start with [App.tsx](src/App.tsx) for routing and providers. The [data directory](src/data) holds portfolio content, [sections](src/sections) compose the homepage, and [pages](src/pages) contains route-level views. Shared UI lives in [components](src/components).

Before publishing a fork, replace personal images, résumé files and contact details with your own materials.
