# Portrixe — Portfolio Site Replica

Live: https://weiwei93.github.io/portrixe-portfolio/

A single-file, dependency-free replica of the [Portrixe](https://portrixe.framer.website/) Framer portfolio template: layout, typography, color palette, scroll/reveal animations and responsive breakpoints, rebuilt with plain HTML, CSS and vanilla JavaScript.

## Structure

```
index.html        # the whole site (inline CSS + JS, self-hosted font embedded as base64)
Portrixe官网复刻.html  # same file under its original working name
assets/           # 19 generated images (same art direction as the original)
assets/fonts/     # Satoshi 400/500/700/900 (woff2 source, already inlined in the html)
```

## Sections

Hero with auto-playing thumbnail slider, full-screen white menu overlay, intro statement with layered imagery, about + stats, four stacked expertise cards (rotating 10° reveal), testimonial panel, selected projects, awards list, insights grid, marquee CTA, oversized footer wordmark.

## Notes

- Images are AI-generated in the same style; the originals are not redistributable.
- Resize breakpoints: ≥1200 / 768–1199 / ≤767 px.
- `prefers-reduced-motion` is respected.

## Local preview

Open `index.html` in a browser. No build step, no server required.