---
version: 1
slug: "src-pages-index-astro"
primary_target: "src/pages/index.astro"
related_targets: []
---

# Home

Scope: the single-page profile deck at `/`. Visitor mode: Experience.

## Audience and job

Recruiters and hiring managers skim on a phone; engineering peers read the
career detail on a laptop. Everyone should leave knowing who Siben is, what he
has built, and how to reach him.

## Constraints

- Redesign only: the resume content in `src/data/profile.json` is preserved.
- Static, HTTPS GitHub Pages; no backend.
- Works fully without JavaScript; the deck controls are enhancement.
- WCAG 2.2 AA.

## Direction contract

THESIS: The profile is a keynote talk, not a resume template; it refuses the
equal-card grid and the hero-metric hero.

OWN-WORLD: Ink stage, warm paper type, one vermilion signal, hairline rules,
monospace deck metadata, a fixed slide index and progress rail.

STORY: A visitor understands the person in the first viewport, walks the
career and public work as slides, and ends on a contact slide.

FIRST VIEWPORT: Full-height slide 01: the name as the talk title at display
scale, the role line, location, contact links, a next-slide cue, and the
index rail at the right.

FORM: Conference talk deck; position 4 of 7 in my grounded list;
seed: 6a232372b752de52.

FINISH: unreviewed and undocumented is unfinished; this build ends with the
finish review, the verdict, DESIGN.md, and every shipping raster carrying its
provenance.

## Open decisions

- Location conflict: GitHub says Bengaluru, LinkedIn's public card says Greater
  Hyderabad Area; the page keeps the source resume's Bengaluru.
- The resume data is 2016-era (Intel "Present"); preserved per the redesign-only
  scope and flagged to the owner.
