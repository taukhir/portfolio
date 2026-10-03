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
