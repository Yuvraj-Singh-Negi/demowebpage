# PROGRESS

## Completed (on `feat/changes`)

- Replaced `site/logo.png` and `logo.png` with a neutral `512×512` `CAFÉ` favicon/placeholder PNG, and replaced visible logo `<img>` elements in the navbar, hero, footer, and admin login with a neutral `CAFÉ` typographic placeholder preserving original sizing and contrast.
- Neutralized `<title>`, meta descriptions, canonical URLs, Open Graph/Twitter tags, JSON-LD schema, and removed the Replit feedback widget and `og:image`/`twitter:image` tags across `site/index.html` and all 31 synced route HTML files (retaining the `/frames/coffee_frame_1.webp` preload for the homepage hero animation).
- Neutralized `site/api/admin/config`, `site/robots.txt`, and `manifest.json`.
- Neutralized site config, hero/story/philosophy/visit/footer copy, FAQs, and journal entries across `site/assets/index-CiSTM4Np.js` and all secondary page/admin JS bundles (`Blog`, `BlogDetail`, `Contact`, `Gallery`, `Location`, `Menu`, `Press`, `Privacy`, `Terms`, `Login`, `AdminLayout`, `AdminSettings`, `AdminBlogs`, `AdminDashboard`).
- Renamed `kura-*` CSS custom properties and utility classes to `cafe-*` in `site/assets/index-CwRQZlrX.css` and all JS bundles.
- Removed all 15 brand/press-specific blog folders and renamed `working-from-kura` and `vegetarian-at-kura` to `working-from-the-cafe` and `vegetarian-at-the-cafe`.
- Preserved `site/frames/` for the homepage scroll sequence, deleted `site/images/` completely, and replaced all other photo slots across every page (`Home` cards/spaces/kitchen, `Menu` hero/cards/drawer, `Blog` cards, `BlogDetail` hero/inline images, `Gallery` masonry grid, `Location` hero/room photos, `Contact` hero, `Press` hero, and `Admin` views) with `"Picture not available"` placeholders (removing Unsplash fallbacks).
- Verified JS syntax (`node --check` on all 31 bundles), JSON/JSON-LD validity, HTML sync, `site/frames/` restoration, and zero remaining `/images/`, Unsplash, or original brand references.
- Updated `PROGRESS.md`, `RULES.md`, and `TASKS.md`.

## Pending

- Live desktop and mobile browser inspection (blocked until Chrome remote debugging is enabled for `chrome_devtools`).
