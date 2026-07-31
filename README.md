# Numis — Support Site

Static support and privacy pages for **Numis**, an offline income & expense tracker for iPhone.

Published with GitHub Pages from the `main` branch, `/docs` folder.

| Page | URL |
|------|-----|
| Support | `https://fahadmasoodq.github.io/numis_support/` |
| Privacy Policy | `https://fahadmasoodq.github.io/numis_support/privacy.html` |

Use the Support URL for **App Store Connect → Support URL**, and the Privacy URL for **Privacy Policy URL**.

## Local preview

```bash
python3 -m http.server 8000 --directory docs
# open http://localhost:8000
```

## Notes

- `docs/.nojekyll` disables Jekyll processing so files are served verbatim.
- No build step, no dependencies — edit the HTML and push.
