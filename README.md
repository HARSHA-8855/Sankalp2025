<div align="center">
  <img src="public/assets/sankalp_title.png" alt="Sankalp 2025 Banner" width="680" />

  # Sankalp 2025

  **Where the boldest builders come to play.**

  Official website for **Sankalp 2025**, a 24-hour two-round college hackathon organized at **Maharaj Vijayaram Gajapathi Raj College of Engineering (Autonomous) — CSE Department**.

  [![Next.js](https://img.shields.io/badge/Next.js-15.3-black?logo=next.js)](https://nextjs.org/)
  [![React](https://img.shields.io/badge/React-19-149eca?logo=react)](https://react.dev/)
  [![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript)](https://www.typescriptlang.org/)
  [![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06b6d4?logo=tailwindcss)](https://tailwindcss.com/)
  [![GSAP](https://img.shields.io/badge/GSAP-ScrollTrigger-88ce02?logo=greensock)](https://gsap.com/)

  [Live Site](https://sankalp2025.vercel.app/) · [Instagram](https://www.instagram.com/mvgr_sankalp/) · [Contact](mailto:sankalpmvgrce@gmail.com)
</div>

---

## About the Event

**Sankalp 2025** brought student innovators, developers, and designers together for a two-stage hackathon with **no domain restrictions**:

- **Round 1 — Online Screening (Sept 8 – 10, 2025):** Free online submission via Google Forms where teams of 3–5 members pitched a past project or concept in a 6–7 slide deck using the official PPT template.
- **Round 2 — 24-Hour Offline Finale (Sept 20 – 21, 2025):** Shortlisted teams gathered at the **MVGR College of Engineering — CSE Department** to build a brand-new solution from scratch over 24 hours with mentor check-ins, meals, overnight stay, exclusive swags, and a **₹30,000 prize pool**.

---

## Design & Website Highlights

A lot of craft went into giving the website an expressive, high-contrast editorial look and smooth motion choreography:

- **Dark + Pastel Editorial Aesthetic:** Deep `#141414` canvas and `#fcf2e8` warm cream typography paired with vibrant pastel cards (`#dcd0fe`, `#feaac0`, `#f9ffa5`, `#c5ffc9`, `#d1ecff`) and expressive display fonts (`Host Grotesk`, `Dela Gothic One`, `Great Vibes`, `Archivo`, `Clash Display`, `Melodrama`, `Boska`).
- **Scroll Choreography & Smooth Scrolling:** Built with **GSAP + ScrollTrigger** and **Lenis** smooth scrolling for pinned hero sequences, scroll-triggered reveals, and fluid navigation.
- **Interactive Typography & UI Motion:** Mouse-reactive variable font weights (`VariableProximity`), morphing navigation pill menu (`PillMenu`), animated text splitting (`SplitType`), and expandable schedule cards.
- **Responsive Experience:** Dedicated desktop and mobile hero layouts (`ResponsiveHero`), custom loader screen, and mobile-friendly cards and accordions.

---

## Pages & Features

| Route | Source | Description |
| :--- | :--- | :--- |
| `/` | [`src/app/page.tsx`](src/app/page.tsx) | Landing page with intro loader, GSAP hero (`ResponsiveHero`), official promo video player (`Promo`), countdown timer & registration notes (`Countdown`), competition rounds & rewards (`InfoCard`), and Radix UI FAQ accordion (`FAQSection`). |
| `/info` | [`src/app/info/page.tsx`](src/app/info/page.tsx) | Event overview, selection criteria, ₹30,000 prize pool, participation rules, and expandable Day 1 & Day 2 on-ground schedule. |
| `/timeline` | [`src/app/timeline/page.tsx`](src/app/timeline/page.tsx) | Full hackathon milestone timeline from Round 1 submissions and first-batch approvals to the payment deadline and Round 2 finale, with a downloadable PPT template. |
| `/resources` | [`src/app/resources/page.tsx`](src/app/resources/page.tsx) | Quick-access links hub for registration status, Round 1 PPT template download (`round1ppt.pptx`), and submission status. |
| `/team` | [`src/app/team/page.tsx`](src/app/team/page.tsx) | Credits and team showcase featuring Special Thanks to college leadership, faculty organizers (CSE, IT, and DE departments), and the student organizing team. |

---

## Tech Stack

- **Framework:** [Next.js 15](https://nextjs.org/) (App Router, Turbopack)
- **Language:** [TypeScript](https://www.typescriptlang.org/) & [React 19](https://react.dev/)
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/) with `tw-animate-css`, `clsx`, `tailwind-merge`, `class-variance-authority`
- **Animations & Scroll:** [GSAP](https://gsap.com/) (`gsap`, `@gsap/react`), [Framer Motion](https://www.framer.com/motion/), [Lenis](https://lenis.darkroom.engineering/), [SplitType](https://github.com/lukePeavey/split-type)
- **UI Components & Icons:** [Radix UI](https://www.radix-ui.com/) (Accordion, Collapsible, Dropdown Menu), [Lucide React](https://lucide.dev/), [React Icons](https://react-icons.github.io/react-icons/)

---

## Project Structure

```text
Sankalp2025-main/
├── public/
│   ├── assets/             # Logos, illustrations, textures, promo video, round1ppt.pptx
│   ├── favicon_io/         # Favicons and web manifest
│   ├── icons/              # Custom SVG & PNG icons
│   ├── logo/               # College & Sankalp branding assets
│   ├── promo.mp4           # Official hackathon promo video
│   └── *.jpg               # Organizer & student team portraits
└── src/
    ├── app/
    │   ├── info/           # Event rules, prize pool & Day 1/Day 2 schedule
    │   ├── resources/      # Registration & Round 1 PPT template links
    │   ├── team/           # Organizers & student team page
    │   ├── timeline/       # Milestone timeline page
    │   ├── globals.css     # Global styles & Tailwind v4 setup
    │   ├── layout.tsx      # Root layout, metadata, fonts & Lenis/Nav/Footer shell
    │   └── page.tsx        # Main landing page
    ├── components/
    │   ├── global/         # Navbar & Footer
    │   ├── info/           # Reveal & AnimatedTitle helpers
    │   ├── landing/        # Hero, Promo, Countdown, NoteCard, InfoCard, FAQ, ScrollButton
    │   ├── providers/      # Lenis smooth-scroll provider
    │   └── ui/             # Reusable UI, timeline, team cards & motion primitives
    ├── hooks/              # Custom React hooks (useIsMobile)
    └── lib/                # Utility functions
```

---

## Getting Started

1. **Clone the repository**

   ```bash
   git clone https://github.com/HARSHA-8855/Sankalp2025.git
   cd Sankalp2025
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Run the development server**

   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser.

4. **Build for production**

   ```bash
   npm run build
   npm run start
   ```

---

## Organizing Team

Organized by the **CSE Department** at **Maharaj Vijayaram Gajapathi Raj College of Engineering (Autonomous)** with faculty guidance across CSE, IT, and DE departments and a dedicated student organizing crew.

---

<div align="center">
  Dream. Design. Develop. — <strong>#HackWithSankalp</strong>
</div>
