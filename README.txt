MedVault — Static Compiled Tailwind Setup
========================================

Files included:
- index.html          (latest MedVault, already switched to ./styles.css)
- input.css           (Tailwind entry file)
- tailwind.config.js  (exact config matching MedVault)
- package.json        (pinned tailwindcss 3.4.17)

How to build styles.css (requires Node.js):
1. Open a terminal inside this folder.
2. Run:
   npx tailwindcss@3.4.17 -i ./input.css -o ./styles.css --minify
3. Upload index.html and the generated styles.css together to
   GitHub Pages, Cloudflare Pages, or Netlify.

Whenever you edit Tailwind classes in index.html later, re-run step 2.
