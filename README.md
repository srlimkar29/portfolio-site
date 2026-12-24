# Portfolio site

**Pre-prod:** https://srlimkar29.github.io/portfolio-site/

Static portfolio on GitHub Pages, checked and shipped by GitHub Actions.

```
site/        the website (plain HTML, no build step)
.github/     the pipeline
terraform/   earlier Azure Static Web Apps hosting, kept for reference (not in use)
```

## Pipeline

1. **Checks** (every push and pull request): HTML lint, broken-link check,
   secret scan, `terraform fmt` / `validate`, Trivy security scan.
2. **Pre-prod** (push to `main`, only if every check passes): publishes to
   GitHub Pages, marked `[PRE-PROD]` and hidden from search engines.
3. **Smoke test**: confirms the exact commit is live and the CV downloads.

## Run locally

```bash
npx serve site
```
