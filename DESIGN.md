---
name: The Talk Deck
mode: experience
platform: web
---

# Design

The visual system of the Siben Nayak profile. A conference keynote deck,
projected on a dark stage: the page is a sequence of slides, and the person is
the talk.

## World

- **Ground:** ink, near-black with a faint blue cast (`#0b0c0e`).
- **Material:** warm paper type (`#f4f1ea`), hairline rules at 14% paper, one
  vermilion signal (`#ff5a36`) reserved for position, hover and emphasis.
- **Structure:** full-height slides separated by hairlines, fixed slide index
  on the right, slide counter in the header, "next slide" cue at the fold.
- **Voice:** the deck's own chrome (numbers, mono metadata, slide labels) is
  functional navigation, never an eyebrow above a heading.

## Tokens

### Color

| Token | Value | Role |
| --- | --- | --- |
| `--color-ink` | `#0b0c0e` | page ground |
| `--color-ink-raised` | `#121419` | raised surface |
| `--color-paper` | `#f4f1ea` | primary text |
| `--color-muted` | `#a19d94` | secondary text |
| `--color-faint` | `#6f6c66` | tertiary text, rails |
| `--color-signal` | `#ff5a36` | active state, emphasis, focus |

### Type

| Token | Family | Use |
| --- | --- | --- |
| `--font-display` | Bricolage Grotesque Variable | headings, names, big numerals |
| `--font-serif` | Literata Variable | body, long reads |
| `--font-mono` | JetBrains Mono Variable | metadata, index, labels, code |

Display tracks between `-0.02em` and `-0.035em` and caps at `6rem`. Body measure
stays within `65-75ch` on wide screens.

### Motion

The hero lines rise out of an overflow mask on load; the subtitle, location and
link row fade up behind them. Sections fade up 18px on first intersection, with
siblings staggered (work rows, career highlights, skill rows), a signal bar
growing under each slide title, and outlined slide numerals drifting ±34px
behind the content as it scrolls. Work rows wash, step their name right and
lift their arrow on hover; inline links draw a signal underline left to right.
Everything is exponential ease-out from an already-visible default, gated on
JS, and `prefers-reduced-motion` removes all of it.

## Components

- **Slide:** `min-height: 100svh`, hairline bottom border, generous vertical
  padding, content in a `1280px` measure with room reserved for the rail.
- **Rail:** fixed right-hand index, `01`-`07` with labels on hover, a filled dot
  for the active slide and a vertical progress bar.
- **Header:** fixed, hairline bottom border, name at left, slide counter and
  resume link at right.
- **Work row:** full-width link, index, oversized repo name that shifts to
  signal on hover, description, stack in mono.
- **Notes:** native `<details>` for career project depth, chevron rotates.

## Rules

1. The sequence is navigation: slide numbers are information, not decoration.
2. No cards as page structure. Rows, rules and shifts of scale carry hierarchy.
3. The signal color marks position or interaction, never body text.
4. Every interactive element is a real link or button with a visible focus ring.
5. Content is complete without JavaScript; the deck controls are enhancement.
6. The resume route is the same content in a light, printable register.
