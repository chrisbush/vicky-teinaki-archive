# Vicky Teinaki Archive

A preservation archive of the blog and newsletter writing of **Vicky Teinaki** — designer, writer, community builder, and one of the most generous contributors to the UX and design community in the UK and beyond.

Vicky died suddenly in January 2025. Her passing was felt across the design communities to which she contributed so much. This archive exists so that her writing, ideas, and reflections can continue to be read, shared, remembered, and — most importantly — inspire future designers.

---

## What's here

The archive contains **261 pieces of writing** scraped and preserved from [vickyteinaki.com](https://www.vickyteinaki.com):

- **212 blog posts** — conference write-ups, design thinking, UX practice, public sector design, and more
- **49 newsletter issues** — her thoughtful *Irregular Dispatch* newsletter
- An **About Vicky** page mirroring her original bio
- A hand-written **About this archive** page explaining the preservation effort

All pages are self-contained HTML — no server required, no external dependencies (except Google Fonts for typography). Images are downloaded locally. The archive is fully browseable offline.

## Structure

```
index.html          — Year-grouped listing of all 261 posts, with Blog/Newsletter filter
about-vicky.html    — Vicky's biography and background
about.html          — About this archive
sitemap.xml         — For search engine submission
blog/               — 212 individual blog post pages
newsletter/         — 49 newsletter pages
images/             — All downloaded images (MD5-named for deduplication)
```

## Hosting

The archive is hosted at [vickyteinaki.human.cx](https://vickyteinaki.human.cx).

If you want to host your own copy, the files work as a static site on any host (GitHub Pages, Netlify, Vercel, etc.) with no configuration needed.

## Analytics

Pages include [Cabin](https://withcabin.com/) analytics — a privacy-first, carbon-aware analytics tool. No cookies, no personal data collected.

## Accessibility

The archive targets WCAG 2.1 Level AA throughout:
- Skip-to-main-content link on every page
- Semantic HTML landmarks (`<header>`, `<main>`, `<footer>`, `<nav>`)
- All colour contrasts verified against WCAG AA minimums
- `aria-label` on navigation, `aria-pressed` on filter buttons
- Proper heading hierarchy on all pages

## License

**Written content** — All articles, newsletters, and images are the intellectual property of Vicky Teinaki (© Vicky Teinaki). Reproduced here for archival and preservation purposes only. No commercial use permitted.

**Archive code** — The build scripts, HTML templates, and CSS are released under the [MIT License](LICENSE) (© 2025–2026 Chris Bush). You are welcome to adapt this approach for other preservation archives.

