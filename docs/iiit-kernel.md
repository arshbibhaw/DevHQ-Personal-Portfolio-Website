### 1. System Overview

The **IIIT Kernel Official Website** is the digital home for **IIIT Kernel** — the founding technical club of IIIT Kota (*Connecting Pasts - Building Futures*). Engineered with strict TypeScript, static-page generation, and custom motion choreography, it delivers an interactive club & team showcase.

### 2. Key Features

- **Immersive Hero Section:** Built with GSAP and Framer Motion, featuring dynamic noise textures, an interactive grid, and a custom **Split-Flap** text animation with synchronized haptic audio.
- **Micro-Interactions:** Custom glowing cursor, text-scramble hover effects, smooth scroll restoration, and zero-layout-shift transitions.
- **Interactive Team Catalog Modals:** Symmetric, responsive team directory with overlay modals that lock body scroll and reveal member profiles cleanly.
- **Glassmorphism UI:** Blurred navigation bars and event/club cards reacting dynamically to background gradients.
- **Production Performance:** Zero-error strict TypeScript compilation, minimized bundle footprint, and static-page generation.

### 3. Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js |
| Language | TypeScript (strict) |
| Styling | Tailwind CSS |
| Animations | Framer Motion, GSAP |
| Icons | Lucide React |
| Hosting | Vercel (`kernel.techknowcouncil.com`) |

### 4. Key File Structure

```text
IIIT-Kernel-2K25-Website/
├── app/
│   ├── globals.css             # Global CSS resets, theme variables & policies
│   └── page.tsx                # Main landing page assembling sections
└── components/
    ├── hero-section.tsx        # Interactive grid & 3D Split-Flap engine
    └── team-section.tsx        # Dynamic team member mapping & modal logic
```
