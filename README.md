# Star Kapper

One-page website for Star Kapper, a barbershop in Assen, the Netherlands.

**Live:** <https://starkapper.nl>

![Home page of the Star Kapper website](docs/screenshot.webp)

## Features

- Services with prices, gallery, reviews, opening hours and route
- Contact by phone or WhatsApp
- Dutch, English and Arabic language switcher
- Responsive layout with a mobile menu
- SEO: meta description, Open Graph tags, sitemap and web manifest

## Tech stack

HTML, CSS and JavaScript, without a framework or build step

## Run locally

```bash
git clone https://github.com/Raadwajeeh/starkapper.git
cd starkapper
python -m http.server 8000
```

Open <http://localhost:8000>.

## Project structure

```text
starkapper/
├── index.html
├── assets/
│   ├── css/style.css
│   ├── js/app.js        Menu, translations and WhatsApp form
│   └── img/
├── robots.txt
├── sitemap.xml
└── site.webmanifest
```

## Rights

The name, logo and photos belong to Star Kapper and may not be reused.
