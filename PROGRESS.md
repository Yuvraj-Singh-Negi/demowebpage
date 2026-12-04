# PROGRESS

## Completed (on `feat/changes`)

- Replaced `site/logo.png` and `logo.png` with a neutral `512×512` `CAFÉ` favicon/placeholder PNG, and replaced visible logo `<img>` elements in the navbar, hero, footer, and admin login with a neutral `CAFÉ` typographic placeholder preserving original sizing and contrast.
- Neutralized `<title>`, meta descriptions, canonical URLs, Open Graph/Twitter tags, JSON-LD schema, and removed the Replit feedback widget across `site/index.html` and all 31 synced route HTML files.
- Neutralized `site/api/admin/config`, `site/robots.txt`, and `manifest.json`.
- Neutralized site config, hero/story/philosophy/visit/footer copy, FAQs, and journal entries across `site/assets/index-CiSTM4Np.js` and all secondary page/admin JS bundles (`Blog`, `BlogDetail`, `Contact`, `Gallery`, `Location`, `Menu`, `Press`, `Privacy`, `Terms`, `Login`, `AdminLayout`, `AdminSettings`, `AdminBlogs`, `AdminDashboard`).
- Renamed `kura-*` CSS custom properties and utility classes to `cafe-*` in `site/assets/index-CwRQZlrX.css` and all JS bundles.
- Renamed all 13 `site/images/gallery/kura-*.webp` files to neutral filenames, removed 15 brand/press-specific blog folders, and renamed `working-from-kura` and `vegetarian-at-kura` to `working-from-the-cafe` and `vegetarian-at-the-cafe`.
- Verified JS syntax (`node --check` on all 31 bundles), JSON/JSON-LD validity, HTML sync, image path integrity, and codebase-wide brand term audit.
- Updated `PROGRESS.md`, `RULES.md`, and `TASKS.md`.

## Pending

- Live desktop and mobile browser inspection (blocked until Chrome remote debugging is enabled for `chrome_devtools`).
