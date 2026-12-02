# GitHub Pages Sample Website Specification

## 1. Overview

Create and publish a polished, responsive sample website for a fictional creative technology studio named **Aurora Studio**. The site should demonstrate a complete static website that can be hosted on GitHub Pages without a backend, database, or paid services.

The first release is a single-page marketing site with a clear call to action, accessible navigation, and a small amount of progressive enhancement through vanilla JavaScript.

## 2. Goals

- Provide a visually credible sample website suitable for demonstrating GitHub Pages.
- Work on mobile, tablet, and desktop screen sizes.
- Load quickly using only static assets.
- Meet basic accessibility expectations: semantic HTML, keyboard navigation, visible focus states, useful alt text, sufficient contrast, and a reduced-motion mode.
- Be easy to run locally and maintain without a framework or build step.
- Deploy automatically when changes are pushed to the default branch.

## 3. Non-goals

- No user accounts, payments, database, server-side code, or contact-form backend.
- No external analytics or tracking by default.
- No requirement for a custom domain.
- No dependency on a JavaScript framework or package manager.

## 4. User experience and content

### Page sections

1. **Header**
   - Aurora Studio wordmark.
   - Primary navigation links to Work, Services, About, and Contact.
   - Mobile menu control with an accessible label and expanded/collapsed state.

2. **Hero**
   - Short positioning statement explaining that Aurora Studio creates thoughtful digital products.
   - Primary CTA: “Start a project”, linking to the Contact section.
   - Secondary CTA: “See our work”, linking to the Work section.
   - Decorative visual treatment that does not contain essential information.

3. **Selected work**
   - Three project cards with project name, category, short description, and visual placeholder.
   - Cards should remain readable and usable without hover effects.

4. **Services**
   - Product strategy, interface design, and web development.
   - Each service includes a concise description.

5. **About**
   - Brief studio description and a small set of factual highlights.

6. **Contact**
   - Clear invitation to get in touch.
   - A mailto link or visible placeholder email address; no form submission is required.

7. **Footer**
   - Copyright text.
   - Links to the relevant page sections.

### Visual direction

- Editorial, modern, and high-contrast.
- Dark ink background with warm accent colors and restrained gradients.
- Generous whitespace, strong typography hierarchy, and subtle card borders.
- Motion should be limited to small transitions and disabled or reduced when the user prefers reduced motion.

## 5. Technical requirements

- Use semantic HTML5, modern CSS, and vanilla JavaScript.
- Keep all asset references relative so the site works at a GitHub Pages project URL such as `https://OWNER.github.io/REPOSITORY/`.
- Do not require a root-relative path beginning with `/`.
- Avoid inline scripts and styles unless there is a specific accessibility or bootstrapping reason.
- Include a responsive viewport declaration.
- Use a system font stack unless a locally bundled font is deliberately added.
- Keep JavaScript limited to:
  - mobile navigation toggling;
  - closing the mobile menu after a navigation selection;
  - updating the current year in the footer, if useful.
- Provide a meaningful document title and description.
- Add `aria-expanded` and `aria-controls` to the mobile menu control.
- Ensure all interactive elements are reachable by keyboard and have visible focus styles.

## 6. Proposed repository structure

```text
github-pages-sample-site/
├── .github/
│   └── workflows/
│       └── deploy-pages.yml
├── .specs/
│   └── website.spec.md
├── assets/
│   └── (optional local images or SVGs)
├── index.html
├── styles.css
├── script.js
└── README.md
```

The site must remain deployable as a static directory. If no image assets are needed, use CSS and inline SVG only for decorative visuals that do not carry essential information.

## 7. GitHub Pages deployment

### Required GitHub setup

1. Create a GitHub repository named `github-pages-sample-site` or another chosen repository name.
2. Push the site files to the default branch.
3. Add a GitHub Actions workflow at `.github/workflows/deploy-pages.yml`.
4. Configure the workflow with:
   - `pages: write` permission;
   - `id-token: write` permission;
   - deployment on pushes to the default branch;
   - a manual `workflow_dispatch` trigger;
   - the official Pages artifact upload and deployment actions.
5. In repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**.
6. Wait for the workflow to complete successfully.

### Expected URL

For a project repository, the expected URL is:

```text
https://OWNER.github.io/REPOSITORY/
```

The repository owner and repository name must be substituted at deployment time. A custom domain can be added later without changing the site architecture.

## 8. Local development

The site should work by opening `index.html` directly, but local serving is preferred for realistic URL behavior:

```text
python -m http.server 8000
```

Then open `http://localhost:8000/` from the site directory.

## 9. Acceptance criteria

- The site has all required sections and working in-page navigation.
- The layout is usable at approximately 320px, 768px, and 1440px viewport widths.
- The mobile menu opens, closes, and exposes its state to assistive technology.
- Keyboard users can reach every link and control, with a visible focus indicator.
- The page has no horizontal scrolling at supported viewport sizes.
- Decorative visuals do not prevent access to the content.
- There are no broken local asset references or console errors.
- The GitHub Actions workflow publishes the site successfully to GitHub Pages.
- The deployed URL renders the same content and styling as local development.

## 10. Delivery sequence

1. Create the static site files and implement the page structure.
2. Add responsive styling, accessibility states, and mobile navigation behavior.
3. Add a README with local preview and deployment instructions.
4. Add and validate the GitHub Pages workflow.
5. Run local checks for links, asset paths, responsive behavior, and console errors.
6. Create or connect the GitHub repository, push the default branch, enable Pages via Actions, and verify the deployed URL.

## 11. Assumptions and decisions to confirm later

- The initial site is a one-page creative-studio landing page.
- Vanilla HTML/CSS/JavaScript is preferred over a framework.
- GitHub Actions is the Pages deployment source.
- The default branch is assumed to be `main`.
- The repository owner and final repository name are not yet known.
