# McGaughey Math

**One-on-one math tutoring for Ontario high school and first-year university students** — site source for the tutoring practice of Jack McGaughey (BMath Honours, Combinatorics & Optimization, University of Waterloo).

**Live site:** https://jackmcgaughey.github.io/mcgaughey-math/

## What this is

A single-file static site for a real tutoring business, covering:

- Ontario high school math (Grades 9–12, including MHF4U / MCV4U / MDM4U)
- First-year university courses (calculus, linear algebra, and the Waterloo advanced sequence)
- **Contest preparation** (Euclid, CSMC, CEMC contests) — the specialty offering

## Design decisions

The buyers are parents, so the design language is "beautifully typeset math paper, marked up in tutor's red pen": Fraunces/Source Serif typography, hand-drawn underlines and circled annotations, real document-style section numbering, and a theorem box (*Claim: doing well in math is a function of method, not talent. ∎*).

Business logic baked in:

- Transparent rate card with a **founding-student rate** — honest cold-start pricing instead of invented testimonials.
- A backend-free booking widget: the request form composes a structured email via `mailto:` with a clipboard fallback, so the site works on any static host with zero infrastructure.
- Credentials listed, transcripts omitted — credentials sell; transcripts overshare.

## Stack

Single self-contained HTML file. No build step, no dependencies, no backend, free hosting on GitHub Pages.

## License

Code is MIT. Branding and copy are © Jack McGaughey.
