# Design and verification

## Design

- Prefer plain Markdown, semantic HTML and CSS. Keep the tone professional and personal. Avoid visual clutter and excessive motion.
- Reuse the dark palette in `static/index.css`. Maintain readable line lengths, strong contrast and visible keyboard focus.
- Use descriptive links and appropriate image alt text. Keep navigation usable at narrow widths.

## Verification

- Check affected links and assets, including those on nested pages. Review other pages that share the changed template or styles.
- Check both project and contact cards when changing global list styles. On phones, cards should stack and the decorative chip should disappear.
- Project diagrams targeted by the `44rem` media query float right at that width and above, and stack below it. A hard refresh resolved stale desktop styling on the deployed Home Server page. CSS cache busting was proposed but remains unimplemented.
- Report what you checked and what still needs the owner's preview. Include relevant desktop and mobile checks for keyboard navigation, contrast and horizontal overflow.
