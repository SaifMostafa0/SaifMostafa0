# Saif Allah Mostafa

Frontend engineer in Cairo, Egypt. I build React and TypeScript interfaces: product dashboards,
marketing sites and browser tools, shipped on Vercel.

**Stack:** React · TypeScript · Next.js · TanStack · Tailwind CSS · Vite · Vitest · Playwright · Sanity · Vercel

## Projects

### [Pixel Diff](https://github.com/SaifMostafa0/pixel-diff) · [live demo](https://pixel-diff.vercel.app)
Visual regression in the browser: compare a design mockup with a screenshot of the built UI.
Perceptual (YIQ) pixel diff with anti-aliasing detection, running in a Web Worker with
transferable buffers; side-by-side, onion-skin, swipe and overlay views; ignore regions and
clustered difference boxes. Nothing leaves the browser.
*Next.js 16, TypeScript, Canvas, Web Workers, Vitest, Playwright.* · [design notes](https://github.com/SaifMostafa0/pixel-diff/blob/main/docs/DESIGN.md)

### [Path Studio](https://github.com/SaifMostafa0/svg-path-studio) · [live demo](https://svg-path-studio.vercel.app)
A visual SVG path editor: drag anchors and Bézier handles, with the `d` attribute in two-way
sync. Hand-written parser for the full path grammar, arc-to-cubic conversion, gesture-aware
undo/redo, zoom/pan and keyboard editing.
*Next.js 16, TypeScript, SVG, pointer events, Vitest, Playwright.* · [design notes](https://github.com/SaifMostafa0/svg-path-studio/blob/main/docs/DESIGN.md)

### [Contrast Lab](https://github.com/SaifMostafa0/contrast-lab) · [live demo](https://contrast-lab-steel.vercel.app)
Accessible color palettes: OKLCH tonal scales with CSS Color 4 gamut mapping, a keyboard-navigable
WCAG 2 / APCA contrast grid, color-vision simulation and "fix it" suggestions. The whole state
lives in the URL and shared links render on the server.
*Next.js 16 (Server Components), TypeScript, Tailwind CSS 4, Vitest, Playwright.* · [design notes](https://github.com/SaifMostafa0/contrast-lab/blob/main/docs/DESIGN.md)

### [Workboard](https://github.com/SaifMostafa0/workboard) · [live demo](https://workboard-blush.vercel.app)
A local-first project and task manager that runs entirely in the browser: Kanban, list, calendar,
timeline and reports over IndexedDB, with no backend. Installable PWA with encrypted backups.
*React, TypeScript, TanStack Query, React Hook Form + Zod, Vitest, Playwright with axe accessibility checks.*

### [API Explorer](https://github.com/SaifMostafa0/api-explorer) · [live demo](https://api-explorer-swart.vercel.app)
A browser-based HTTP client: request builder, response inspector, cancellation and timeouts, and
plain-language explanations of CORS and network errors. Treats every response as untrusted input.
*React, TypeScript, Zod, Vitest.*

## How I work

- Typed end to end, validated at the edges (Zod), tested (Vitest, Testing Library, Playwright).
- Accessibility checked with axe in the end-to-end tests, not left for the end.
- Small, reviewable pull requests with a clear description of what changed and how to verify it.

Most of my client work lives in private repositories, so it doesn't show on this profile.
Happy to walk through it on a call.
