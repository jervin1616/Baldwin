# Baldwin Renovations NC — Static Website

A fully SEO-optimized static HTML/CSS/JS website for **Baldwin Renovations NC**, a family-owned, veteran-owned home improvement contractor serving Wilmington, NC and surrounding areas since 1999.

**Live site (post-deploy):** https://jervin1616.github.io/Baldwin/
**Production domain:** https://baldwinrenovationsnc.com/

---

## Pages

| File | Title |
|---|---|
| `index.html` | Homepage |
| `deck-building.html` | Deck Building |
| `flooring-installation.html` | Flooring Installation |
| `bathroom-remodeling.html` | Bathroom Remodeling |
| `pavers-and-patios.html` | Pavers & Patios |
| `enclosures.html` | Enclosures |
| `pergolas.html` | Pergolas |
| `about.html` | About Us |
| `contact.html` | Contact / Free Estimate |
| `projects.html` | Project Gallery |

---

## Deploying to GitHub Pages

1. Push all files to the `main` branch of this repository.
2. Go to **Settings → Pages** in the GitHub repository.
3. Under **Source**, select **Deploy from a branch**.
4. Select branch: `main`, folder: `/ (root)`.
5. Click **Save**.
6. GitHub Pages will publish the site at `https://jervin1616.github.io/Baldwin/` within a few minutes.

**Custom domain:** To point `baldwinrenovationsnc.com` to GitHub Pages:
1. Go to **Settings → Pages → Custom domain** and enter `baldwinrenovationsnc.com`.
2. Update your DNS provider with these GitHub Pages A records:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
3. Add a CNAME record: `www` → `jervin1616.github.io`
4. Enable **Enforce HTTPS** once DNS propagates (usually 24–48 hours).
5. Update all canonical URLs and sitemap `<loc>` entries in each HTML file from `https://jervin1616.github.io/Baldwin/` to `https://baldwinrenovationsnc.com/`.

---

## Configuring the Contact Form (Formspree)

The contact form on `index.html` and `contact.html` uses [Formspree](https://formspree.io) as the form backend.

**To activate:**
1. Sign up at [formspree.io](https://formspree.io) (free plan supports 50 submissions/month).
2. Create a new form and copy your endpoint ID (format: `xabcdefg`).
3. In both `index.html` and `contact.html`, find:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```
4. Replace `YOUR_FORM_ID` with your actual endpoint ID:
   ```html
   <form action="https://formspree.io/f/xabcdefg" method="POST">
   ```
5. Formspree will send form submissions to the email on your Formspree account.

---

## Adding New Images

1. Save the image file to `/assets/images/`.
2. Use a descriptive, lowercase, hyphen-separated filename:
   - ✅ `custom-deck-porters-neck-nc.jpg`
   - ❌ `IMG_2847.jpg` or `deck_photo.jpg`
3. Reference the image in HTML using a relative path:
   ```html
   <img src="assets/images/custom-deck-porters-neck-nc.jpg" alt="custom deck Porters Neck NC">
   ```
4. Always include a descriptive `alt` attribute.

**Replacing placeholder SVGs with real photos:**
- The `/assets/images/` directory currently contains SVG placeholder images.
- Replace them with real project photos from the live site or future photo shoots.
- Keep the same filenames so no HTML updates are needed.
- Preferred format: `.jpg` or `.webp` for photos. Resize to max 1600px wide and compress before upload.

---

## Updating the Sitemap

When adding new pages:
1. Open `sitemap.xml`.
2. Add a new `<url>` block:
   ```xml
   <url>
     <loc>https://baldwinrenovationsnc.com/new-page.html</loc>
     <lastmod>2026-04-28</lastmod>
     <changefreq>monthly</changefreq>
     <priority>0.7</priority>
   </url>
   ```
3. Update `<lastmod>` to today's date for any pages you modified.

---

## Updating Social Media Links

In every page's footer, find:
```html
<!-- Update these with real social media URLs -->
<div class="footer-social">
  <a href="#" class="social-link" aria-label="Facebook">f</a>
  <a href="#" class="social-link" aria-label="Instagram">in</a>
  <a href="#" class="social-link" aria-label="YouTube">▶</a>
</div>
```
Replace each `href="#"` with the actual URL (e.g., `https://www.facebook.com/betterhomesbybaldwin`).

---

## Business Information

| Field | Value |
|---|---|
| Business Name | Baldwin Renovations NC |
| Phone | (910) 619-8019 |
| Email | betterhomesbybaldwin@gmail.com |
| Address | 5584 Wood Duck Circle, Wilmington, NC 28409 |
| Hours | Mon–Sat 8:00am – 5:30pm · Sunday Closed |

---

## Technical Notes

- **No build tools required** — pure HTML/CSS/JS, no npm, webpack, or frameworks.
- **Google Fonts** loaded via `@import` in `styles.css`. Requires internet connection to display correctly.
- **Scroll-reveal animations** use `IntersectionObserver` (supported in all modern browsers).
- **Project gallery filter** on `projects.html` is pure JS with no dependencies.
- **LocalBusiness Schema** JSON-LD is on `index.html` only per SEO best practices.

---

## Contact

Site built and maintained by **Rising Tide Digital LLC**
Website: [risingtidedigital.us](https://risingtidedigital.us)
