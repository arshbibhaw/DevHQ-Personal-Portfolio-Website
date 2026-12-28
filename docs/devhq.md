### 1. System Overview

**DevHQ** is the personal developer portfolio of **Aakarsh Bibhaw**, combining a 3D WebGL starfield, physics-damped scroll & pointer animations, a secure Vercel serverless contact pipeline, and a triple-layer SEO / GEO / AEO architecture.

### 2. Core Systems

- **3D WebGL Starfield (`3d_background.js`):** 3,200 procedural star particles on desktop (`1,200` on `<768px` mobile) with radial glow textures, decoupled auto-rotation and mouse parallax, pixel-ratio capping (`Math.min(devicePixelRatio, 2)`), tab-visibility pausing, and a static single-frame fallback for `prefers-reduced-motion: reduce`.
- **60/120fps LERP Momentum Timeline (`script.js`):** Smooth linear-interpolation progress bar (`diff * 0.12`) with cached dot offsets to eliminate layout thrashing.
- **Interactive Floating Icons (`script.js`):** Pointer-captured grab, throw velocity, rapid spring-back physics (`STIFFNESS = 0.28`, `DAMPING = 0.66`), and subtle cursor proximity pull on `translate` without interrupting CSS floating keyframes.
- **Lazy-Loaded Markdown System Docs & Resume (`docs/*.md`, `script.js`):** Fetches project `.md` documentation on demand via `fetch()` + `marked.js` into a single reusable modal with in-memory caching, and defers loading the Resume PDF iframe until opened (`~310 KB` saved on initial load).
- **Edge Caching & Security Headers (`vercel.json`):** Asynchronous icon CSS, deferred JS scripts, immutable 1-year cache headers for `/portfolio_assets/*`, and security headers (`X-Content-Type-Options`, `Referrer-Policy`).
- **Synchronous Typewriter Contact Form & Serverless API (`api/submit.js`):** Viewport-triggered multi-field placeholder typing backed by a Node.js Vercel Serverless Function using the Resend API, HTML-entity sanitization, IP rate limiting, and honeypot spam protection.

### 3. Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | Semantic HTML5, CSS3 (Grid, Flexbox, Glassmorphism), Vanilla JS (ES6+) |
| 3D & Motion | Three.js (r128), GSAP (3.12.2), GSAP ScrollTrigger |
| Docs Engine | External `.md` specs rendered via `marked.js` |
| Backend & Hosting | Vercel Serverless Functions (Node.js native `https`), Resend API, `vercel.json` |
| Search & AI | Schema.org `@graph` (`Person`, `WebSite`, `ItemList`, `FAQPage`), `/llms.txt` |

### 4. Repository Structure

```text
DevHQ-Personal-Portfolio-Website/
├── api/submit.js               # Vercel Serverless Function (Resend Backend)
├── docs/                       # Lazy-loaded Markdown system documentation
├── portfolio_assets/           # WebP mockups, logos, certificates, and resume PDF
├── 3d_background.js            # Three.js starfield particle engine
├── index.html                  # Semantic markup & Schema.org JSON-LD graph
├── llms.txt                    # Machine-readable LLM context (GEO)
├── script.js                   # LERP timeline, spring physics, docs & form logic
├── style.css                   # Glassmorphism, animations & responsive styles
└── vercel.json                 # Immutable cache & security headers
```
