# BUISA Website v2.x.x.x

## Structure

```
v2.0.0.00/
├── index.html          # Root: SEO metadata + redirect to /en/home/
├── robots.txt          # Crawler rules
├── sitemap.xml         # Site map (update when adding pages)
├── en/                 # English pages (id/ and cn/ planned)
│   ├── home/
│   ├── about/
│   ├── content/
│   └── students-nav/
├── univ_code/          # Shared assets
│   ├── universal_css.css
│   └── universal_js.js # Navbar toggle logic
├── assets/             # All static assets
│   ├── fonts/          # Font files (license: assets/fonts/Radley/OFL.txt)
│   │   ├── Noto_Serif_SC/
│   │   └── Radley/
│   ├── media_org/      # Organisation logos (allowed to crawlers)
│   ├── media_pages/    # Per-page images (excluded from search via robots.txt)
│   │   ├── about/
│   │   ├── content/
│   │   ├── home/
│   │   ├── students-nav/
│   │   └── visual_id/  # Shared identity assets (navbar tiling, IG icon)
│   └── dev_template/
│       └── devtemplate.html  # Copy-paste starter for new pages
```

## Adding a new page

1. Copy `dev_template/devtemplate.html` into `en/<new-page>/index.html`.
2. Adjust the JSON-LD schema, title, description, hreflang/canonical URLs.
3. Point the navbar and footer links to the correct relative paths (`../<page>/`).
4. Add the page to `sitemap.xml`.

## Conventions

- Shared classes are prefixed `univ_`; page-specific styles live in a `<style>` block prefixed with the page name (e.g. `home_`).
- Page content is empty-marked with `<!-- Main Content ... -->` between the language selector and footer.
- Media paths in pages are relative (`../../assets/media_pages/...`).
