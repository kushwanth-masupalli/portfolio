# 🚀 Kushwanth Masupalli — Portfolio Website Plan

> A comprehensive, step-by-step blueprint for building a standout developer portfolio — from zero to deployed with a custom domain.

---

## 🧠 Strategic Thinking (Read Before Building)

You're a backend-leaning engineer, strong in Java, Python, RAG systems, and DSA. Your portfolio should feel like a **terminal meets a premium product** — not a generic template. The goal is to land internships and full-time SWE/backend roles. Recruiters spend ~8 seconds on a portfolio — make every pixel earn its place.

---

## 🎨 Design Philosophy (from frontend-design skill)

### Aesthetic Direction: **"Dark Terminal Meets Premium Product"**
- **Tone**: Retro-futuristic / Refined Technical — like a Bloomberg terminal that went to design school
- **Color Palette**:
  - Background: `#0A0A0F` (near black, slightly blue-tinted)
  - Surface: `#111118`
  - Accent Primary: `#00FF94` (neon mint — like a terminal cursor)
  - Accent Secondary: `#6C63FF` (electric violet for secondary highlights)
  - Text Primary: `#F0F0FF`
  - Text Muted: `#6B7280`
  - Border: `rgba(0, 255, 148, 0.15)`
- **Typography**:
  - Display/Headings: **`JetBrains Mono`** (code-native, characterful, memorable)
  - Body: **`DM Sans`** (clean, modern, readable — contrasts beautifully with mono headings)
  - Accent labels: **`Space Mono`** for small metadata/tags
- **Motion**: Staggered section reveals on scroll, cursor glow effect, typewriter name animation on hero, card hover lifts with glow border
- **Unforgettable Element**: A **live typing animation** in the hero that cycles through `"Backend Engineer"`, `"RAG Systems Builder"`, `"500+ LeetCode Solver"` — like a terminal prompt
- **Spatial Composition**: Asymmetric hero, full-bleed dark sections, grid-breaking project cards, generous whitespace between sections

### What to Avoid
- ❌ Purple gradients on white background
- ❌ Inter / Roboto fonts
- ❌ Cookie-cutter card grids with shadows
- ❌ Generic "Hi, I'm a developer" hero copy
- ❌ Light mode as default (your identity is dark/technical)

---

## 🛠️ Recommended Tech Stack

### Why This Stack?

| Decision | Choice | Reason |
|---|---|---|
| Framework | **Next.js 14 (App Router)** | SSG for speed, great SEO, easy Vercel deploy, React ecosystem |
| Styling | **Tailwind CSS** | Utility-first, fast iteration, easy dark theme |
| Animations | **Framer Motion** | Production-grade smooth animations, scroll-triggered reveals |
| Icons | **Lucide React** | Clean, consistent icon set |
| Deployment | **Vercel** (Free tier) | Best DX for Next.js, instant previews, custom domain support |
| Domain Redirect | **Your registrar → Vercel DNS** | Point A/CNAME records to Vercel — full walkthrough below |
| Font Loading | **next/font (Google Fonts)** | Zero CLS, self-hosted automatically by Next.js |

> **Why not Vite/React?** Next.js gives you SSG out of the box which means faster load and better SEO — matters for recruiters finding you via Google.

> **Why not Gatsby?** Overkill for a portfolio. Next.js is simpler and more modern.

---

## 📁 Project Structure

```
kushwanth-portfolio/
├── app/
│   ├── layout.tsx          # Root layout — fonts, metadata, theme
│   ├── page.tsx            # Home page (all sections assembled)
│   └── globals.css         # CSS variables, base styles, animations
├── components/
│   ├── sections/
│   │   ├── Hero.tsx        # Name, typewriter, CTA buttons
│   │   ├── About.tsx       # Short bio + photo (optional)
│   │   ├── Skills.tsx      # Tech stack with icons/progress
│   │   ├── Experience.tsx  # Timeline — Krittya Live internship
│   │   ├── Projects.tsx    # Cards — RAG chatbot, Medicare, CRUD
│   │   └── Contact.tsx     # Email + social links
│   ├── ui/
│   │   ├── Navbar.tsx      # Sticky nav with section highlighting
│   │   ├── AnimatedText.tsx # Typewriter component
│   │   ├── GlowCard.tsx    # Reusable card with neon glow border
│   │   ├── SectionWrapper.tsx # Scroll-reveal wrapper
│   │   └── Terminal.tsx    # Terminal-style skill/stat display
│   └── layout/
│       └── Footer.tsx
├── lib/
│   └── data.ts             # All resume data as typed constants
├── public/
│   ├── favicon.ico
│   └── og-image.png        # Open Graph image for link previews
├── package.json
├── tailwind.config.ts
├── tsconfig.json
└── next.config.ts
```

---

## 📋 Step-by-Step Build Instructions

### Phase 1 — Project Setup

```bash
# 1. Scaffold the project
npx create-next-app@latest kushwanth-portfolio \
  --typescript --tailwind --eslint --app --src-dir=false \
  --import-alias "@/*"

cd kushwanth-portfolio

# 2. Install animation and icon libraries
npm install framer-motion lucide-react

# 3. Install font packages (handled by next/font, no extra install needed)

# 4. Start dev server
npm run dev
```

**Configure `tailwind.config.ts`** — add your custom colors and font families:

```ts
// tailwind.config.ts
import type { Config } from "tailwindcss";

const config: Config = {
  content: ["./app/**/*.{ts,tsx}", "./components/**/*.{ts,tsx}"],
  theme: {
    extend: {
      colors: {
        bg: "#0A0A0F",
        surface: "#111118",
        accent: "#00FF94",
        violet: "#6C63FF",
        "text-primary": "#F0F0FF",
        "text-muted": "#6B7280",
      },
      fontFamily: {
        mono: ["JetBrains Mono", "monospace"],
        sans: ["DM Sans", "sans-serif"],
        code: ["Space Mono", "monospace"],
      },
      animation: {
        "glow-pulse": "glowPulse 2s ease-in-out infinite",
        "fade-up": "fadeUp 0.6s ease forwards",
        typewriter: "typewriter 2s steps(20) forwards",
        "cursor-blink": "blink 1s step-end infinite",
      },
      keyframes: {
        glowPulse: {
          "0%, 100%": { boxShadow: "0 0 5px #00FF94, 0 0 20px #00FF9430" },
          "50%": { boxShadow: "0 0 15px #00FF94, 0 0 40px #00FF9460" },
        },
        fadeUp: {
          from: { opacity: "0", transform: "translateY(24px)" },
          to: { opacity: "1", transform: "translateY(0)" },
        },
        blink: {
          "0%, 100%": { opacity: "1" },
          "50%": { opacity: "0" },
        },
      },
    },
  },
  plugins: [],
};
export default config;
```

---

### Phase 2 — Data Layer

Create `lib/data.ts` — **single source of truth** for all your resume data:

```ts
// lib/data.ts
export const personalInfo = {
  name: "Kushwanth Masupalli",
  taglines: ["Backend Engineer", "RAG Systems Builder", "500+ LeetCode Solver", "CS @ VIT-AP"],
  email: "masupallikushwanth2005@gmail.com",
  phone: "+91 95733 26339",
  github: "https://github.com/kushwanth-masupalli",
  linkedin: "https://www.linkedin.com/in/kushwanth-masupalli-4363b9335/",
  leetcode: "https://leetcode.com/kushwanth2005",
  cgpa: "9.01",
};

export const skills = [
  { category: "Languages", items: ["Java", "Python", "JavaScript"] },
  { category: "Frameworks", items: ["Spring Boot", "Node.js", "Express.js"] },
  { category: "Databases", items: ["MySQL", "MongoDB", "Pinecone"] },
  { category: "Core", items: ["DSA", "OOP", "REST APIs"] },
  { category: "Tools", items: ["Git", "Postman", "Docker (learning)"] },
];

export const experience = [
  {
    role: "Software Engineer Intern",
    company: "Krittya Live",
    period: "Present",
    github: "YOUR_GITHUB_LINK",
    bullets: [
      "Built a RAG-based conversational chatbot for org-specific document queries",
      "Improved response relevance by ~35% via document chunking and vector retrieval",
      "Designed backend APIs for document ingestion, query processing, response generation",
      "Collaborated with product and engineering teams to integrate chatbot into workflows",
    ],
  },
];

export const projects = [
  {
    title: "RAG-Based Conversational Chatbot",
    description: "AI chatbot using Retrieval-Augmented Generation with 90%+ contextual accuracy",
    tech: ["Python", "Pinecone", "LangChain", "FastAPI"],
    github: "YOUR_LINK",
    live: null,
    highlight: true, // featured project
  },
  {
    title: "Medicare Appointment Booking",
    description: "Full-stack healthcare booking platform for scheduling doctor consultations",
    tech: ["Node.js", "MongoDB", "Express", "JavaScript"],
    github: "YOUR_LINK",
    live: "YOUR_LIVE_LINK",
    highlight: false,
  },
  {
    title: "Backend CRUD Systems",
    description: "Scalable REST APIs with Spring Boot and Express.js, MySQL and MongoDB integration",
    tech: ["Spring Boot", "Java", "MySQL", "MongoDB"],
    github: "YOUR_LINK",
    live: null,
    highlight: false,
  },
];

export const stats = [
  { label: "LeetCode Solved", value: "500+" },
  { label: "CGPA", value: "9.01" },
  { label: "Internship Projects", value: "1" },
  { label: "Board %", value: "98%" },
];
```

---

### Phase 3 — Core Components (Day 2-3)

#### 3.1 Root Layout (`app/layout.tsx`)
- Load `JetBrains Mono`, `DM Sans`, `Space Mono` via `next/font/google`
- Set `<html lang="en" className="dark">`
- Set metadata: `title`, `description`, `og:image`, `og:title` for rich link previews
- Background color via `className="bg-bg text-text-primary"`

#### 3.2 Hero Section
**The most important section. Nail this.**
- Full-viewport height (`min-h-screen`)
- Left-aligned layout with generous padding
- Top: Small green label — `<span class="text-accent font-code text-sm">$ whoami</span>`
- Main heading: `"Kushwanth"` in massive `JetBrains Mono` (8xl or bigger), with a subtle neon glow text-shadow
- Subheading: Typewriter component cycling through taglines (see `AnimatedText.tsx` below)
- Below: Short 2-line bio
- CTA buttons: `"View Projects"` (solid accent) + `"Download Resume"` (ghost/outline)
- Right side (desktop): Animated terminal block showing stats from `data.ts`
- Background: Subtle animated grid pattern (CSS only, `radial-gradient` dots), cursor glow that follows mouse

#### 3.3 Skills Section
- Section label: `"// skills"` in muted text
- Display as a **terminal-style list** NOT progress bars (progress bars are cliché)
- Each category appears as a collapsible group: `Languages > Java · Python · JavaScript`
- Each tech chip: dark surface bg, accent border, mono font

#### 3.4 Experience Section
- Vertical timeline design
- Left: timeline line with a glowing dot at each entry
- Right: role, company (linked), date, bullet points
- Use Framer Motion `staggerChildren` for bullet points

#### 3.5 Projects Section
- 3-column grid on desktop, 1-column on mobile
- Featured project (RAG Chatbot) gets a full-width card at top
- Each card: `GlowCard` component — dark surface, on hover the border animates to full accent glow
- Tech stack chips inside each card
- GitHub icon link + Live link (if available)

#### 3.6 Contact Section
- Minimal — center aligned
- Heading: `"Let's Build Something."`
- Large email link with hover underline animation
- Social icon row: GitHub, LinkedIn, LeetCode

---

### Phase 4 — Key Reusable Components

#### `AnimatedText.tsx` — Typewriter Cycler
```tsx
"use client";
import { useState, useEffect } from "react";

export function AnimatedText({ phrases }: { phrases: string[] }) {
  const [index, setIndex] = useState(0);
  const [displayed, setDisplayed] = useState("");
  const [deleting, setDeleting] = useState(false);

  useEffect(() => {
    const current = phrases[index];
    const speed = deleting ? 40 : 80;
    const timeout = setTimeout(() => {
      if (!deleting && displayed === current) {
        setTimeout(() => setDeleting(true), 1500);
        return;
      }
      if (deleting && displayed === "") {
        setDeleting(false);
        setIndex((i) => (i + 1) % phrases.length);
        return;
      }
      setDisplayed((prev) =>
        deleting ? prev.slice(0, -1) : current.slice(0, prev.length + 1)
      );
    }, speed);
    return () => clearTimeout(timeout);
  }, [displayed, deleting, index, phrases]);

  return (
    <span className="text-accent font-mono">
      {displayed}
      <span className="animate-cursor-blink">|</span>
    </span>
  );
}
```

#### `GlowCard.tsx` — Project Card with Neon Hover
```tsx
export function GlowCard({ children }: { children: React.ReactNode }) {
  return (
    <div className="
      relative rounded-xl p-6 bg-surface 
      border border-[rgba(0,255,148,0.1)]
      transition-all duration-300 group
      hover:border-accent hover:shadow-[0_0_30px_rgba(0,255,148,0.15)]
    ">
      {children}
    </div>
  );
}
```

#### `SectionWrapper.tsx` — Scroll-Reveal Wrapper
```tsx
"use client";
import { motion } from "framer-motion";

export function SectionWrapper({ children, id }: { children: React.ReactNode; id: string }) {
  return (
    <motion.section
      id={id}
      initial={{ opacity: 0, y: 40 }}
      whileInView={{ opacity: 1, y: 0 }}
      viewport={{ once: true, margin: "-100px" }}
      transition={{ duration: 0.6, ease: "easeOut" }}
      className="py-24 px-6 md:px-16 max-w-6xl mx-auto"
    >
      {children}
    </motion.section>
  );
}
```

---

### Phase 5 — SEO & Performance

In `app/layout.tsx`:

```ts
export const metadata = {
  title: "Kushwanth Masupalli | Backend Engineer",
  description: "Backend engineer specializing in Java, Python, RAG systems, and scalable APIs. VIT-AP, 9.01 CGPA, 500+ LeetCode.",
  openGraph: {
    title: "Kushwanth Masupalli | Backend Engineer",
    description: "Portfolio of Kushwanth Masupalli — Backend & AI systems engineer.",
    url: "https://yourdomain.com",
    siteName: "Kushwanth Masupalli",
    images: [{ url: "/og-image.png", width: 1200, height: 630 }],
    type: "website",
  },
  twitter: {
    card: "summary_large_image",
    title: "Kushwanth Masupalli | Backend Engineer",
    description: "Backend engineer, RAG systems, 500+ LeetCode",
    images: ["/og-image.png"],
  },
};
```

- Create `public/og-image.png` — 1200×630px dark card with your name, title, and key stats
- Add `robots.txt` and `sitemap.xml` via Next.js built-in support

---

### Phase 6 — Deployment to Vercel

```bash
# 1. Push to GitHub
git init
git add .
git commit -m "feat: initial portfolio"
gh repo create kushwanth-portfolio --public --push --source=.

# OR manually create repo on GitHub and push
```

**Deploy on Vercel:**
1. Go to [vercel.com](https://vercel.com) → Sign in with GitHub
2. Click **"Add New Project"** → Select your `kushwanth-portfolio` repo
3. Framework: Next.js (auto-detected)
4. Click **Deploy** — done in ~2 minutes
5. You'll get a URL like `kushwanth-portfolio.vercel.app`

---

### Phase 7 — Custom Domain Setup

This works for **any domain registrar** (GoDaddy, Namecheap, Porkbun, Google Domains, etc.)

#### Step 1 — Add domain in Vercel
1. Go to your Vercel project → **Settings** → **Domains**
2. Click **"Add Domain"** → type `yourdomain.com` → Add
3. Also add `www.yourdomain.com` and set it to redirect to apex domain
4. Vercel will show you the DNS records you need to add

#### Step 2 — Configure DNS at your registrar

Vercel will give you one of these options:

**Option A — Apex domain (yourdomain.com):**
| Type | Name | Value |
|---|---|---|
| A | @ | `76.76.21.21` |
| CNAME | www | `cname.vercel-dns.com` |

**Option B — If your registrar supports ALIAS/ANAME:**
| Type | Name | Value |
|---|---|---|
| ALIAS | @ | `cname.vercel-dns.com` |
| CNAME | www | `cname.vercel-dns.com` |

**Steps in most registrars:**
1. Go to DNS Settings / Zone Editor
2. Delete any existing A records for `@`
3. Add the A record and CNAME record from the table above
4. Save changes

> ⏱️ DNS propagation takes **5–30 minutes** (sometimes up to 48 hours globally, but usually fast)

#### Step 3 — Verify & SSL
- Vercel **auto-provisions SSL** (HTTPS) via Let's Encrypt — no action needed
- Once DNS propagates, Vercel dashboard shows ✅ green checkmark
- Your site is live at `https://yourdomain.com` 🎉

#### Step 4 — Update metadata
Update `app/layout.tsx` metadata `url` field to `https://yourdomain.com`

---

## 🗂️ Section Order (Final Page Flow)

```
1. Navbar         — logo (KM monogram) + nav links + Resume button
2. Hero           — name, typewriter tagline, bio, CTAs, terminal stats
3. Skills         — tech stack in terminal-style categories
4. Experience     — timeline — Krittya Live internship
5. Projects       — featured RAG chatbot + 2 cards below
6. Contact        — email, social links, footer
```

---

## 📱 Responsive Breakpoints

| Breakpoint | Layout changes |
|---|---|
| Mobile (`< 768px`) | Single column, smaller hero text (4xl), hamburger menu |
| Tablet (`768–1024px`) | 2-col projects, side-by-side hero |
| Desktop (`> 1024px`) | Full layout, 3-col projects, large hero |

Use Tailwind prefixes: `sm:`, `md:`, `lg:`, `xl:`

---

## ✅ Pre-Launch Checklist

- [ ] All links in `data.ts` updated with real URLs (GitHub, LinkedIn, LeetCode)
- [ ] Resume PDF added to `public/Kushwanth_Resume.pdf` and linked in Hero CTA
- [ ] `og-image.png` created and placed in `public/`
- [ ] Favicon set (use a "KM" monogram or terminal cursor `>_`)
- [ ] All project GitHub links are public repos
- [ ] Mobile tested on real device (or Chrome DevTools)
- [ ] Lighthouse score > 90 on Performance, Accessibility
- [ ] Custom domain DNS configured and SSL active
- [ ] Metadata `url` updated to real domain
- [ ] Tested on Safari (WebKit has different animation behavior)

---

## 🔮 Optional Enhancements (Post-Launch)

1. **Blog section** — Write about your RAG project, DSA journey — great for SEO and showcasing depth
2. **LeetCode stats widget** — Live API call to display your current solve count
3. **GitHub activity graph** — Embed contribution calendar via API
4. **Dark/Light toggle** — Add after core is done, not before
5. **Analytics** — Add Vercel Analytics (free) to track visitors

---


*Built for Kushwanth Masupalli — Backend Engineer, VIT-AP University*
