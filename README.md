# Tauqeer Ahmed - Engineering Portfolio

[![Live portfolio](https://img.shields.io/badge/Live_Portfolio-View_site-ff6b35?style=for-the-badge&logo=githubpages&logoColor=white)](https://taukhir.github.io/portfolio/)
[![Deploy portfolio to GitHub Pages](https://github.com/taukhir/portfolio/actions/workflows/pages.yml/badge.svg)](https://github.com/taukhir/portfolio/actions/workflows/pages.yml)

A responsive engineering portfolio for **Tauqeer Ahmed**, a Lead Backend
Engineer specializing in Java, Spring Boot, Microservices, Kafka, Kubernetes,
cloud platforms, and enterprise system design.

The site presents:

- Professional summary and engineering impact
- Career experience across Nagarro, HCLTech, Morgan Stanley, Optum, and Tecnotree
- ShopVerse Microservices architecture and project details
- ShopVerse Web Angular frontend project details
- Live ShopVerse documentation and static demo links
- Updated resume PDF and editable DOCX without vendor template branding
- Backend, cloud, data, observability, quality, and leadership skills
- Engineering principles, working style, resume, and contact links

## Current design (V2)

The root page is the V2 design: standalone HTML and CSS with no JavaScript, locally bundled fonts, and native expandable details. Flow: identity and outcomes, ShopVerse case study, engineering docs, Guess Me side project, experience timeline, toolkit, contact. Link-preview card: `assets/og-card.png`. Print stylesheet included. Review notes and screenshots are in `review/`.

## October 2026 recruiter review

The local revision targets Staff, Lead Backend, and Platform Engineer roles. It keeps the engineering visual system, shortens the hero, consolidates relocation and role fit into one recruiter snapshot, and leads with ShopVerse before the employment timeline. Supporting frontend, documentation, and side-project evidence is expandable.

Nagarro/Amway content follows the confirmed checkout and commerce contributions. Career dates follow career-ops/cv.md; user confirmations take precedence over historical site wording. The PDF and DOCX downloads are exact copies of the supplied 2026-10-03 Staff/Lead Backend revision. The legacy resume builder scripts are historical utilities and must not be used to regenerate the current downloads.

Review notes and desktop/mobile screenshots: `review/2026-10-03/`. This revision is prepared locally; publishing requires user approval.

## Live Site

**Portfolio:** [https://taukhir.github.io/portfolio/](https://taukhir.github.io/portfolio/)

**Live engineering docs:** [https://taukhir.github.io/shopverse-docs/](https://taukhir.github.io/shopverse-docs/)

**Static ShopVerse demo:** [https://taukhir.github.io/portfolio/shopverse-demo.html](https://taukhir.github.io/portfolio/shopverse-demo.html)

## How the Portfolio Works

This is a dependency-free static website:

1. `index.html` contains the content, semantic page structure, metadata, and
   accessible navigation.
2. `styles.css` provides the responsive layout, visual system, animations,
   themes, and mobile navigation.
3. `script.js` adds progressive enhancements such as theme and font controls,
   reveal animations, project interactions, and contact utilities.
4. Files in `assets/` are served directly by GitHub Pages.
5. Browser preferences are stored in `localStorage`, so the selected theme and
   font remain active on later visits.

No framework, package manager, application server, database, or build step is
required. GitHub Pages serves the repository files directly over HTTPS.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- SVG
- GitHub Actions
- GitHub Pages

## Featured Portfolio Projects

| Project | What the portfolio shows |
| --- | --- |
| [ShopVerse](https://github.com/taukhir/shopverse) | Java/Spring Microservices architecture, Kafka choreography SAGA, security, observability, CI, Docker, and documented trade-offs |
| [ShopVerse Live Docs](https://taukhir.github.io/shopverse-docs/) | Docusaurus knowledge base for architecture, reliability, security, operations, runbooks, and interview preparation |
| [ShopVerse Static Demo](https://taukhir.github.io/portfolio/shopverse-demo.html) | Reviewable storefront, checkout, order, and admin flow when backend services are not running |
| [ShopVerse Web](https://github.com/taukhir/shopverse/tree/master/shopverse-web) | Angular 22 commerce client with storefront, catalog, cart, checkout, orders, account, auth guards, HTTP interceptor, and admin operations screens |
| Engineering Portfolio | This static GitHub Pages site, including responsive layout, accessibility, SEO, theme controls, recruiter narrative, and project storytelling |

## Resume Assets

| Asset | Purpose |
| --- | --- |
| `assets/Tauqeer-Ahmed-Resume.pdf` | Public resume download linked from the live portfolio |
| `assets/Tauqeer-Ahmed-Resume.docx` | Editable resume source without Nagarro template branding or watermark metadata |

## Repository Structure

```text
portfolio/
|-- .github/
|   `-- workflows/
|       `-- pages.yml
|-- assets/
|   |-- shopverse-architecture-flow.svg
|   |-- Tauqeer-Ahmed-Resume.docx
|   `-- Tauqeer-Ahmed-Resume.pdf
|-- .nojekyll
|-- favicon.svg
|-- index.html
|-- robots.txt
|-- script.js
|-- sitemap.xml
|-- styles.css
`-- README.md
```

`.nojekyll` tells GitHub Pages to publish the files as they are without Jekyll
processing.

## Run Locally

The simplest option is to open `index.html` in a browser.

For behavior that works best over HTTP, start a local static server from the
repository:

```powershell
cd "D:\BE Projects\portfolio"
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## GitHub Pages Deployment

The deployment is defined in
[`pages.yml`](.github/workflows/pages.yml). It runs whenever code is pushed to
the `master` branch and can also be started manually.

### Initial GitHub setup

1. Create the public repository `taukhir/portfolio`.
2. Push the project to the `master` branch:

   ```powershell
   cd "D:\BE Projects\portfolio"
   git init
   git add .
   git commit -m "Create engineering portfolio"
   git branch -M master
   git remote add origin https://github.com/taukhir/portfolio.git
   git push -u origin master
   ```

3. On GitHub, open **Settings > Pages**.
4. Under **Build and deployment**, select **GitHub Actions** as the source.
5. Open the **Actions** tab and confirm that
   **Deploy portfolio to GitHub Pages** completes successfully.
6. Visit `https://taukhir.github.io/portfolio/`.

### What the workflow does

On each push to `master`, GitHub Actions:

1. Checks out the repository.
2. Configures the GitHub Pages environment.
3. Uploads the repository as a static Pages artifact.
4. Deploys the artifact to GitHub Pages.

The workflow uses only the permissions needed to read the repository and
publish to Pages. Concurrent deployments are grouped so a newer deployment can
replace an older in-progress run.

### Publish future updates

```powershell
cd "D:\BE Projects\portfolio"
git add .
git commit -m "Update portfolio"
git push
```

The push starts the deployment automatically. Deployment progress is available
on the repository's
[Actions page](https://github.com/taukhir/portfolio/actions).

## Updating Portfolio Content

- Edit professional content and links in `index.html`.
- Update visual styles and responsive behavior in `styles.css`.
- Update interactive behavior in `script.js`.
- Replace the resume while keeping `assets/Tauqeer-Ahmed-Resume.pdf` unchanged,
  or update every reference to the new filename. Keep the editable source at
  `assets/Tauqeer-Ahmed-Resume.docx`.
- Keep the canonical URL, Open Graph URL, profile README, and contact links in
  sync when the public URL changes.

## Verification Checklist

Before publishing:

- Confirm every local `href` and `src` points to an existing file or section.
- Check desktop and mobile layouts.
- Test navigation, theme controls, resume links, and contact actions.
- Run `node --check script.js`.
- Confirm the GitHub Actions deployment succeeds.
- Open the live URL and check the browser console for errors.

## Related Repositories

- [GitHub profile repository](https://github.com/taukhir/taukhir)
- [ShopVerse Microservices platform](https://github.com/taukhir/shopverse)
- [ShopVerse live documentation](https://taukhir.github.io/shopverse-docs/)
- [ShopVerse static demo](https://taukhir.github.io/portfolio/shopverse-demo.html)
- [ShopVerse Web Angular client](https://github.com/taukhir/shopverse/tree/master/shopverse-web)

## Contact

- **Email:** [tauqeerahmed.dev@gmail.com](mailto:tauqeerahmed.dev@gmail.com)
- **LinkedIn:** [tauqeer-ahmed-java](https://www.linkedin.com/in/tauqeer-ahmed-java)
- **GitHub:** [github.com/taukhir](https://github.com/taukhir)
