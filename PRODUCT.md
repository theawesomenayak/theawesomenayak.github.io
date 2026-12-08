# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Astro + Tailwind (the user's answer to the stack question).

## Users

People who arrive at the site from GitHub or LinkedIn to evaluate Siben Nayak:
recruiters and hiring managers first, then engineering peers, potential
collaborators, and conference or community contacts. They skim on a phone,
then read more closely on a laptop.

## Product Purpose

A one-page personal profile and resume for Siben Nayak. It presents who he is,
his career history, skills, patents, education and contact links, and gives a
credible, current first impression that matches his GitHub and LinkedIn
presence. Success means a visitor understands his profile in seconds and can
reach him without hunting.

## Positioning

The site is the canonical, self-owned version of his professional story: not a
dumped resume PDF, but a curated presentation of his engineering work and
public repositories, kept in sync with his GitHub.

## Operating Context

A static site served by GitHub Pages from `theawesomenayak.github.io` (legacy
branch deployment from `main`). No backend, no accounts, no search. Visitors
arrive from social links and search. The repository also holds the assets
(avatar, legacy CSS/JS, JSON content) that the redesign replaces.

## Capabilities and Constraints

- Single-page experience: summary, objective, career history, experience,
  skills, languages, education, patents, contact links.
- The user chose **redesign only**: preserve the existing resume content. Fix
  links and facts that can be verified, do not rewrite the career story.
- Must deploy on GitHub Pages with `https`.
- Astro + Tailwind, static output, minimal client-side JavaScript.
- Known content drift: the source JSON still links to `sibennayak.github.io`,
  a Google+ profile, the 2016-era Intel "Present" role, and an old LinkedIn
  URL. These are recorded, not silently rewritten. Location: GitHub says
  Bengaluru, LinkedIn's public card says Greater Hyderabad Area; unresolved.

## Brand Commitments

The name Siben Nayak and the existing professional narrative are the brand.
No logo or tagline is established beyond that. Avatar asset: `assets/images/avatar.png`.

## Evidence on Hand

- Resume content: `assets/data/profile.json` (legacy site).
- Public identity: GitHub `theawesomenayak`, LinkedIn `in/theawesomenayak`
  (public page is sign-in gated beyond name and follower count).
- Public repositories listed on the GitHub profile (project-phoenix,
  simple-camunda-example, pet-store, daily-news, daily-news-java, ua-identify,
  blog_to_pdf_converter).
- `assets/images/avatar.png`, legacy CSS/JS, AngularJS templates.
- Absent: current employer or role, current professional photo, testimonials
  from real people.

## Product Principles

1. Lead with identity and work, not with chrome: the person and his projects are
   the content.
2. Keep every fact traceable to source material; never invent a role, date,
   employer or testimonial.
3. Fast and quiet on a phone: no heavy framework runtime, no motion that fights
   reading.
4. Give a recruiter a clear path to the resume facts and a clear path to contact.
5. The site should feel like a working engineer's site, not a template.

## Accessibility & Inclusion

Target WCAG 2.2 AA: semantic landmarks and heading order, keyboard-operable
links and controls, visible focus, sufficient contrast in light and dark
themes, no motion without a reduced-motion fallback.
