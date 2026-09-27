# Marmara Plastik Kimya — Corporate Website

Static corporate website for **Marmara Plastik Kimya Sanayi ve Ticaret Limited Şirketi** (Istanbul / Kartal) — a Turkish producer of plastic and irrigation products, chemical goods and organic agricultural fertilizers.

Built with [Astro](https://astro.build) as a fully static site: semantic HTML, CSS design tokens, no client-side framework. A clean, component-based recreation of the company's WordPress/Elementor site — Rubik headings, Karla body text, restrained green palette and product-focused content.

## Pages

| Route | Description |
| :---- | :---------- |
| `/` | Homepage — hero, agricultural solutions, product showcase, CTA |
| `/urunler/` | Product listing (featured products + full grid) |
| `/urun/{slug}/` | 9 product detail pages with technical descriptions |
| `/hakkimizda/` | About the company |
| `/iletisim/` | Contact form and company details |

Products: SuperCOPP, Potasgen, PF-Nematod, PF-Trips, HB Growth N, Fulviazot, CalciBorAmin, Bor Plus, Amino Mangaland.

## Project Structure

```text
/
├── public/               # static assets: images, favicon, sitemap.xml, robots.txt
├── src/
│   ├── components/       # CTA.astro, ProductCard.astro
│   ├── data/             # products.js — product catalog (single source of truth)
│   ├── layouts/          # Layout.astro — head/meta, header, footer, mobile menu
│   ├── pages/            # index, hakkimizda, iletisim, urunler, urun/{slug}
│   └── styles/           # global.css — design tokens and global styles
└── package.json
```

## Requirements

- Node.js >= 22.12.0

## Commands

| Command           | Action                                        |
| :---------------- | :-------------------------------------------- |
| `npm install`     | Install dependencies                          |
| `npm run dev`     | Start local dev server at `localhost:4321`    |
| `npm run build`   | Build the production site to `./dist/`        |
| `npm run preview` | Preview the production build locally          |

## Notes

- All content is in **Turkish**; product detail pages keep the full technical/agricultural descriptions and spec tables.
- URLs follow the original site structure for SEO continuity: `/urun/supercopp/`, etc.
- SEO basics are in place: canonical URLs, Open Graph meta, `public/sitemap.xml` (update `lastmod` when content changes) and `robots.txt`.
- The contact form is static (no backend) — wire it to a form service to make it functional.
