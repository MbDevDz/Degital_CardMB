# Digital business card – Mouâd Bouhadiba

Static site: no build step, no dependencies.

- `index.html` – the card (HTML + CSS, responsive)
- `mouad-bouhadiba.vcf` – contact file behind the "Save contact" button

## Deploy on Render (Static Site)
1. Push this folder to a GitHub repo.
2. Render → New → Static Site → pick the repo.
3. Build command: leave empty. Publish directory: `.`

Netlify, Vercel, GitHub Pages and Cloudflare Pages also work by uploading the folder as is.

## Customise
- Photo: in `index.html`, replace `MB` inside `<div class="avatar">` with `<img src="photo.jpg" alt="Mouâd Bouhadiba">`.
- Accent colour: change `--accent` at the top of the `<style>` block (and the `#4FD6A0` stroke on the icons).
- QR code points to the portfolio. Once the card has its own URL, generate a new QR for it and swap the `<svg>` in the `.qr` section.
