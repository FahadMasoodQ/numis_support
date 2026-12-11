# Numis — Support Site

Static support and privacy pages for **Numis**, a private income & expense tracker for iPhone.

Published with GitHub Pages from the `main` branch, `/docs` folder.

| Page | URL |
|------|-----|
| Support | `https://fahadmasoodq.github.io/numis_support/` |
| Privacy Policy | `https://fahadmasoodq.github.io/numis_support/privacy.html` |
| Terms of Service | `https://fahadmasoodq.github.io/numis_support/terms.html` |

Use the Support URL for **App Store Connect → Support URL**, and the Privacy URL for **Privacy Policy URL**. In Google Cloud Console → Google Auth Platform → Branding, use the Privacy and Terms URLs for the privacy policy and Terms of Service links.

## Local preview

```bash
python3 -m http.server 8000 --directory docs
# open http://localhost:8000
```

## Notes

- `docs/.nojekyll` disables Jekyll processing so files are served verbatim.
- No build step, no dependencies — edit the HTML and push.
