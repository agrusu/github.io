# Andrei Rusu — academic website

Static bilingual academic website. English is the default language; Romanian is available via the RO link.

## Publicare / deployment
1. Create a public repository named **USERNAME.github.io**, where USERNAME is the exact GitHub username.
2. Upload the contents of this folder to the repository root (not the enclosing folder) and commit to the main branch. Files: index.html, ro.html, style.css, favicon.svg, .nojekyll (optional for this simple site).
3. Open Settings → Pages → Build and deployment → Deploy from a branch → main → /(root) → Save.
4. Open the link shown under Pages once deployment succeeds.
5. For the custom domain, verify ownership in your GitHub account Settings → Pages, using the TXT record GitHub gives you. Then set the Custom domain on the repository Pages settings. Update Hosterion DNS with the records GitHub documents, keeping unrelated records intact. Enable Enforce HTTPS once available.

Official guides:
- https://docs.github.com/en/pages/quickstart
- https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages
- https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site

## Updating content
Edit index.html (English) and ro.html (Romanian). Shared layout is defined in style.css. The site has no external scripts, tracking, cookies, or database. Review biographical facts and links before publication. Add an approved professional photograph and a public-safe CV in a later revision.
