# 41 Launchpad — course website

A clean, light, multi-page static site for the 41 Launchpad AI training programs. Built to be hosted on GitHub Pages.

## Pages

| File | Purpose |
|---|---|
| `index.html` | Home — hero, programs, philosophy, role value, why-now |
| `programs.html` | All three programs + comparison table |
| `founders-forge.html` | Program detail — MDs & founders (Element 41) |
| `alloy-track.html` | Program detail — senior leaders (Element 41-T) |
| `builders-cast.html` | Program detail — engineers & PMs (Element 41-B) |
| `pricing.html` | Pricing cards, add-ons, full price sheet, FAQ |
| `about.html` | Launchpad philosophy, the Element 41 story, the evidence |
| `apply.html` | Enquiry / application form + referral |

Shared assets:

- `assets/css/styles.css` — the full design system (light theme, cards, typography)
- `assets/js/main.js` — mobile nav, active-link highlighting, scroll reveal, footer year

## Before you launch

1. **Wire the form.** In `apply.html`, replace the `action="https://formspree.io/f/your-form-id"`
   with your real Formspree / Getform / Google Form handler.
2. **Update the email.** Search-and-replace `hello@41launchpad.in` with your real address.
3. **Add real proof** (testimonials, a case study, a certificate sample) when available.

## Hosting on GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repo, go to **Settings → Pages**.
3. Set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`.
4. Save. Your site goes live at `https://<user>.github.io/<repo>/`.

The included `.nojekyll` file ensures the `assets/` folder is served as-is.

## Local preview

From this folder:

```powershell
python -m http.server 5500
```

Then open <http://localhost:5500>.
