# theawesomenayak.github.io

Personal site of Siben Nayak, built as a one-page talk deck.

- **Stack:** Astro + Tailwind CSS, static output
- **Deploy:** GitHub Pages via GitHub Actions (`.github/workflows/deploy.yml`)
- **Live:** https://theawesomenayak.github.io/

## Develop

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # static output in dist/
npm run preview  # serve the build
```

## Structure

- `src/pages/index.astro` - the deck
- `src/pages/resume.astro` - print-friendly resume
- `src/data/profile.json` - resume content
- `src/styles/global.css` - tokens, type, motion, deck chrome
- `PRODUCT.md`, `DESIGN.md` - product truth and design system

The site works without JavaScript: all content is server-rendered and the
deck navigation is progressive enhancement.
