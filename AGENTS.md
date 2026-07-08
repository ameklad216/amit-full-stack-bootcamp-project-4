# AGENTS.md — Personal Portfolio Website

## Stack & structure

- **Plain HTML / CSS / JS** (no framework, no bundler, no `package.json`)
- **Bootstrap 5** via CDN — responsive grid, navbar, cards
- **Font Awesome 6** and **Inter font** via CDN
- Single-page layout (`index.html`) with sections: Hero, About, Skills, Projects, Contact

```
├── index.html              # entry point
├── css/style.css           # custom styles + Bootstrap overrides
├── js/main.js              # smooth scroll, nav highlight, mailto form
└── images/                 # local .avif images (hero + about)
```

## Key facts

- **No build step** — open `index.html` in a browser to preview.
- **Contact form** uses `mailto:` (no backend). Generated via JS in `js/main.js:22-33`.
- **Images** are local `.avif` files in `images/`. Do not reference external URLs.
- **Deploy target**: GitHub Pages — works as-is by pushing to `main` (or `gh-pages` branch set in Pages settings).
- **Skills listed**: HTML, CSS, JavaScript, Node.js, PostgreSQL, React.
- **Projects**: 4 placeholder cards with `placehold.co` images — replace GitHub/Live links before going live.
- **WhatsApp link** at `index.html` — placeholder number `1234567890`. Replace with real number in production.

## Customization before going live

1. Replace `your-email@example.com` in `index.html` (mailto link) and `js/main.js` (form action).
2. Replace `1234567890` in WhatsApp link at `index.html`.
3. Replace `#` on project GitHub and Live Demo buttons.
4. Replace `#` on GitHub/LinkedIn social icons.
5. Update copyright year and name in footer.
6. Replace `placehold.co` project images with real screenshots.
