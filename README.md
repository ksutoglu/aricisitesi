# 🐝 Beekeeper & Honey Shop Website — Astro + Sanity CMS

A website for a beekeeping business: product catalogue (honey, pollen, propolis…), recipes, services and a blog — built with **Astro 5**, **Tailwind CSS** and **Sanity** as a headless CMS so the owner can add products and recipes without a developer.

## ✨ Features

- **Product catalogue** (`/urunler`) with detail pages generated from the CMS
- **Recipes** (`/tarifler`) with categories — recipes using the farm's products
- **Pricing** page and **services** pages
- **Blog** with categories, tags and RSS
- **Customer reviews** page, about and contact pages
- Content from **Sanity** (GROQ) — products, recipes, posts, reviews
- Responsive, dark mode, SEO metadata, Open Graph, sitemap

## 🗂 Structure

```
src/
├── lib/sanity.ts         # Sanity client + queries
└── pages/
    ├── index.astro       # Landing page
    ├── urunler/          # Products: list + [slug]
    ├── tarifler/         # Recipes: list, [slug], categories
    ├── hizmetler/        # Services
    ├── pricing.astro
    ├── blog/
    ├── danisan-yorumlari.astro  # Reviews
    ├── hakkimda.astro    # About
    └── iletisim.astro    # Contact
```

## 🚀 Run locally

```bash
npm install
cp .env.example .env    # add your Sanity project ID / dataset
npm run dev             # http://localhost:4321
```

| Variable | Description |
|---|---|
| `PUBLIC_SANITY_PROJECT_ID` | Sanity project ID |
| `PUBLIC_SANITY_DATASET` | Dataset name (e.g. `production`) |

## 🛠 Tech

Astro 5 · Tailwind CSS · Sanity (headless CMS) · TypeScript

## Credits
Built on top of the open-source [AstroWind](https://github.com/onwidget/astrowind) template (MIT) by onWidget, extended with a CMS-driven product catalogue and recipe system.

## License
MIT
