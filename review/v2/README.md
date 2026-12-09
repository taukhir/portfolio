# V2 design review

Branch: `portfolio-v2`. Preview: http://127.0.0.1:8765/v2/

V2 adds an independent HTML/CSS design under `v2/`; the root portfolio remains available unchanged for comparison. Existing root-file changes from the earlier factual revision remain in the working tree.

Verified desktop 1440×900, mobile 390×844, narrow mobile 320×740, tablet 768×1024. No horizontal document overflow, including when the technical section is expanded. Native career details open by click and close with Enter. One H1, descriptive architecture alt text, skip link, focus outlines, reduced-motion support, and keyboard controls are present. Browser console has no errors; no JavaScript is required by V2.

Static validation covered 27 link declarations with no missing local targets, anchors, duplicate IDs or image files. External destinations are the previously verified ShopVerse, GitHub, and LinkedIn destinations; LinkedIn automated availability remains unverified because of its anti-automation response.

Desktop introduction is approximately 529 pixels tall, with outcomes beneath it. All five employment dates and corrected contributions are retained. Shared resume files remain the verified October 3 revision.

Screenshots: `desktop.jpg`, `mobile.jpg`, `shopverse.jpg`.

No publication or deployment. Next: user review of V2 before replacing the root page.

## Experience revision

Added five official employer logo assets with source-page provenance. Employer names and clients remain distinct. Each entry now has a prominent title, date range, current-role marker where applicable, project context, and two visible achievements. Deeper implementation detail and technologies remain expandable, with repeated headline bullets removed from those details. All five logo files load correctly; desktop, 390px mobile, 320px mobile, and 768px tablet layouts have no horizontal overflow. Keyboard Enter toggles technical detail. Fonts are bundled locally with OFL licenses, removing a malformed external import and the network dependency. New screenshots: experience-desktop.jpg and experience-mobile.jpg.

## Stack and disclosure polish

All project and experience stacks now have a labeled chip group, readable type, padding, 10px desktop/8px mobile gaps, and subtle backend/messaging/data/platform accents. Chips wrap without horizontal overflow at 320px. Lists have accessible group/item semantics. All native details summaries now use one SVG chevron: down when closed and rotated up when open. Removed the corrupted minus glyph and duplicate indicator treatment. Enter was checked in both states; the project disclosure was checked too. Reduced-motion preferences suppress the chevron transition. Screenshots: stack-desktop.jpg and stack-mobile.jpg.

## Final visual refinement

Desktop hero reduced from approximately 529px to 443px. Replaced Nagarro's tagline asset with an official simpler wordmark and balanced company-logo padding. Removed repeated context and outcomes from expanded the client project, Optum, and Tecnotree detail while retaining confirmed additional implementation facts; expanded copy is 15px desktop/14px mobile. Added locally served Devicon technology icons to project/experience chips and toolkit groups, retaining visible text and hiding decorative icons from screen readers. Icon sources and license are in assets/tech/. Verified icon loading, desktop screenshots, mobile skills layout, and no overflow at 320px/768px. No publication. Screenshots: final-hero.jpg, final-stack.jpg, final-skills.jpg, final-skills-mobile.jpg.

## Expanded verified skills

Expanded the toolkit into six full-width groups, including Hibernate/JPA, Liquibase, Jenkins, Git, Postman, SonarQube, Angular/JavaScript, workflow tools, and architecture capabilities. Employer stacks now follow their specific cv.md technology lines and confirmed contributions. Concourse is listed as HCL technology only; no excluded Concourse-fix claims are introduced. Google Bigtable and Zeebe follow confirmed Optum/Tecnotree facts. No new unconfirmed skills were added. Static checks and 320px wrapping passed; icons loaded. Screenshots: expanded-skills.jpg and expanded-skills-mobile.jpg.


## Full visual audit and contact refinement

Fixed the navigation contact link's cramped arrow with an explicit SVG, gap, padded shape, hover styling, and 44px hit area. Email has a clear two-line action and balanced arrow; social links use matching spaced SVGs and 44px controls. At 320px hero actions stack with readable 13px labels. Expanded project content now has breathing room beneath its summary.

Reviewed hero/outcomes, project diagram and evidence, all five employer entries/logos, all six skill groups, contact, and footer. Responsive checks at 1440, 1024, 768, 390, and 320px found no page overflow; all six native disclosures opened and closed using Enter, with visible focus and correct chevrons. All images and local fonts loaded after visiting sections, all 27 local link targets passed, and browser warning/error log was empty. This is a focused manual visual and interaction audit, not a formal accessibility certification.

Screenshots: audit-contact-desktop.jpg, audit-contact-mobile.jpg, audit-header-mobile-320.jpg, audit-expanded-mobile.jpg, audit-desktop-full.jpg, and audit-expanded-full.jpg.

## Docs, side project, contrast and print (2026-12-09)

Added a prominent Engineering docs section (live site + source, screenshot) and a Guess Me side-project section (desktop and mobile screenshots, stack, private-source note); screenshots in `assets/proof/`. Sections renumbered 01-06. Contrast audit: text 15-16:1, muted 7.1-7.7:1, orange accent 7.4-8:1 on the dark surfaces, all above WCAG AA. Added a print stylesheet (light palette, no screenshots/nav, URLs shown after links). No overflow at 1440/768/390/320px. Sitemap lastmod refreshed; it already lists the root and demo URLs.
