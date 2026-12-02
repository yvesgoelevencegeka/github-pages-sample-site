# Aurora Studio

A polished, responsive sample landing page for a fictional creative technology studio. It is built with semantic HTML, modern CSS, and a small amount of vanilla JavaScript so it can be hosted directly on GitHub Pages.

## Local preview

From this directory, start a local static server:

```text
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in a browser.

Opening `index.html` directly also works, but a local server more closely matches the deployed environment.

## Deployment

The site is configured for GitHub Pages through `.github/workflows/deploy-pages.yml`.

1. Push changes to the `main` branch.
2. In the repository settings, open **Pages**.
3. Set the source to **GitHub Actions**.
4. Wait for the `Deploy to GitHub Pages` workflow to finish.

The project URL will be:

```text
https://OWNER.github.io/REPOSITORY/
```

## Project structure

```text
.
├── .github/workflows/deploy-pages.yml
├── .specs/website.spec.md
├── index.html
├── script.js
├── styles.css
└── README.md
```
