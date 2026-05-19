# Reduce Risk — Static Website

Premium static homepage for **Reduce Risk**, built for GitHub Pages.

## Files

- `index.html` — full homepage
- `styles.css` — responsive premium styling
- `script.js` — mobile menu, header state, email enquiry form
- `assets/` — SVG logo, icons, abstract imagery, social preview
- `404.html` — simple GitHub Pages fallback
- `README.md` — setup notes

## Launch checklist

1. Replace contact email:
   - In `script.js`, change:
     ```js
     const CONTACT_EMAIL = "hello@example.com";
     ```
   - In `index.html` footer, replace `hello@example.com`.

2. Replace any placeholder proof:
   - The “Example site format” section should eventually become a real case study.
   - Add real before/after photos if available.

3. Keep the insurance disclaimer:
   - Do not claim guaranteed premium reductions.
   - Safer language: “strengthen your insurance position”, “support insurer discussions”, “documentation for risk review.”

4. Deploy to GitHub Pages:
   - Create a repo.
   - Upload all files from this folder.
   - Go to **Settings → Pages**.
   - Source: **Deploy from a branch**.
   - Branch: `main`, folder `/root`.
   - Save.

## Notes

The site uses no external JS libraries, no web fonts, and no paid assets. All included visuals are original SVG assets and can be edited directly.
