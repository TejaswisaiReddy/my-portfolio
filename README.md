# Sai Tejaswi — UX & Product Designer portfolio

Live at **[saitejaswi-portfolio.netlify.app](https://saitejaswi-portfolio.netlify.app)**

A hand-built static portfolio. No framework, no build step, no dependencies —
five HTML pages, one 4 KB JavaScript file, and a folder of WebP screens.

---

## What's in here

| File | What it is |
|------|------------|
| `index.html` | Home. Intro, four projects, process, skills, experience. |
| `tiny-treasures.html` | 01 — Tiny Treasures. Master's thesis, kids' resale marketplace. [Live prototype](https://tiny-treasures-mu.vercel.app/). |
| `laundry.html` | 02 — POAS redesign. Self-initiated UX audit of a laundry booking system. |
| `pickde.html` | 03 — Pickde. Fair-price food and grocery delivery concept. |
| `nokia.html` | 04 — UX/UI traineeship at Nokia. Written up without screens, under NDA. |
| `site.js` | Prototype walkthrough, screen lightbox, tabs, copy-to-clipboard. |
| `images/` | Every screen, exported as WebP. |

## Running it

There is no build step. Open `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploying

Netlify builds from this repository. No build command, publish directory is the
repository root (see `netlify.toml`). Pushing to `main` deploys.

---

## How it's built

**Accessibility.** Targeted at WCAG 2.2 AA. Every link and button has a 44px
tap area, status is never carried by colour alone, and the page is readable
from 320px to 1920px with no horizontal scroll.

**Performance.** All screens are WebP and lazy-loaded below the fold. The
heaviest page is under 1 MB.

**Motion.** Scroll-driven animation uses `animation-timeline: view()` behind an
`@supports` guard, so browsers without it get the content statically rather
than blank. Everything respects `prefers-reduced-motion`.

**No dependencies.** Nothing to install, nothing to audit, nothing that breaks
when a package updates.

## Where AI came in, and where it didn't

I use AI as a working tool and I would rather say so than pretend otherwise.

**AI helped with:** drafting and restructuring copy, generating first-pass
layout code, converting and compressing images, and checking the pages for
overflow, broken links and accessibility problems across viewport sizes.

**I did:** the research, the usability audits, the design decisions and their
trade-offs, the writing's final form, and every judgement about what to cut.
The Tiny Treasures and Pickde prototypes are my own Figma work. The POAS audit
comes from problems I ran into myself as a resident.

**What I rejected is part of the work.** AI-generated copy arrives with a
recognisable rhythm — em dashes everywhere, strings of middots, every section
the same shape. I went through the whole site and took those out, because a
portfolio that reads like a model wrote it says nothing about the person.

---

## Contact

- **Email** — muthukurisaitejaswi@gmail.com
- **LinkedIn** — [sai-tejaswi-muthukuri](https://www.linkedin.com/in/sai-tejaswi-muthukuri-2201ab143/)
- **CV** — [`Sai-Tejaswi-Muthukuri-CV.pdf`](Sai-Tejaswi-Muthukuri-CV.pdf)

Based in Tampere, Finland. Open to UX and Product Designer roles.
