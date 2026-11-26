# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Two confirmed audiences, served by the same site:

- **Hospitality and tourism:** independent lodgings, experience operators and destinations with a strong local identity (the Fogo and Casa Cavoquinho cases speak to them). This is the audience of the pilot offer in `../00-docs/OFERTA_PILOTO.md`.
- **Small businesses in Greater Boston:** local shops, workshops and services (the Crown / Jeep case speaks to them). The home page's meta description addresses this audience: "cinematic AI storytelling for ambitious small businesses. Greater Boston, USA."

Undecided: which audience leads when a page has to choose. Do not assume one outranks the other.

The typical visitor arrives from a link the founder sent: a pitch message, an Instagram profile (`/timasmotion`) or a referral. They are a business owner judging whether this studio can tell their story with care.

## Product Purpose

Timas Motion is a studio that makes short cinematic films for brands and places, directed by a person and produced with AI assistance. The site is a **portfolio for credibility**: its job is to make the case studies convincing when the founder shares the link during outreach. Contact mostly happens outside the site (direct conversation), with `hello@timasmotion.com` as the on-site path.

Success: a prospect who opens the link understands what the studio does, trusts how it works, and is willing to keep the conversation going.

## Positioning

Four things a neighboring AI video studio could not truthfully copy, all confirmed by the user:

1. **Honesty about AI.** Every case states what is AI-generated, makes no promise of commercial results, and never shows amenities, views or details that do not exist. Disclaimers are precise (the Crown case says "not commissioned, reviewed or endorsed", deliberately not "not affiliated").
2. **Research of the place.** Each film starts from verified public sources about the place and its culture (e.g. the municipality of Mosteiros and the Ilha do Fogo portal), with local spelling of names (Paúl, Chã de Manuel dos Santos, São Filipe).
3. **Inside knowledge of Cabo Verde.** The studio knows the islands from the inside and bridges Cabo Verde and the US.
4. **The TM Method.** Direction through a staged process (REFERENCE → GENERATE → COMPARE → REFINE → REVIEW), not one-shot generation.

## Operating Context

- The site is opened mostly on phones, from links in messages and social profiles. Link previews (Open Graph) on LinkedIn and WhatsApp are part of the first impression.
- Each case also becomes an Instagram carousel generated from the page and the film (`scripts/carousel-*.py`).
- Published by GitHub Pages at `https://timasmotion.com` from `main`. The repository is public.

## Capabilities and Constraints

- Static HTML with inline CSS/JS in `index.html` by design. No build step, no framework. Do not split it or "modernize" it (rule 1 in `CLAUDE.md`).
- Never edit anything in `assets/`; binaries are swapped by hand (rule 4).
- Every video ships with a same-name poster `.jpg`; most visitors see the poster.
- Every new page needs an entry in `sitemap.xml`, plus `title`, `description`, `canonical` and `og:image`.
- New working files in the root must be added to `exclude` in `_config.yml`.
- `scripts/check.sh` must pass before any publish; `scripts/shots.sh` captures mobile, tablet and desktop.
- Site copy is in English. Voice rules live in `.claude/mods/timasmotion/skills/timas-motion-workflow/references/perfil-de-voz.md`.
- Undecided: pilot offer price and terms.

## Brand Commitments

- Name: Timas Motion. Domain `timasmotion.com`, contact `hello@timasmotion.com`, Instagram `/timasmotion`.
- Mark and avatar in `../06-brand/` (black field, large white T, red diagonal detail).
- Voice: short, complete sentence-case headlines with a full stop; concrete numbers in place of adjectives; each paragraph says what was done, on what basis, and how far it holds. Hedged language ("could", "may") for anything unproven.
- Each case's concept appears once in full caps (e.g. "SHAPED BY FIRE. DEFINED BY LIFE.").

## Evidence on Hand

- Published cases: Crown (`crown-featured-case.html`), Fogo (`fogo-featured-case.html`), Casa Cavoquinho TM-003 (`tm-003-casa-cavoquinho.html`).
- Films and posters in `assets/media/`, Fogo reel at 1080 × 1920.
- Public sources cited in the Fogo case.
- Absent, must not be fabricated: paying clients, testimonials, measured commercial results, endorsement by any featured brand, a documented rejected-versus-approved before/after, native 4K delivery.

## Product Principles

1. Prove care, do not claim it: show the research, the process and the limits.
2. Say exactly what is AI and what is real; trust is the product.
3. The place leads. Local names, culture and facts come before studio self-promotion.
4. Every claim must hold up when a prospect checks it.
5. Built for the phone in someone's hand after a pitch message.

## Accessibility & Inclusion

Target WCAG 2.2 A/AA: `scripts/shots.sh` runs axe-core on every viewport. Keyboard, focus and screen reader are still checked by hand.
