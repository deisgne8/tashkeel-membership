# Figma review and visual update

Reviewed on 15 December 2026.

Source: [Tashkeel Booking UI](https://www.figma.com/design/IbSceYGQ3rGUEnCkS2zOBh/Tashkeel-Booking-UI?node-id=210-1281).
The linked node is the full Booking module canvas. The implementation uses the detailed design context and rendered references for Booking (`240:1770`) and Summary Desk Booking (`263:1904`). The initial canvas context request could not resolve a selection; individual screen requests succeeded.

## Design findings and implementation

- Full-width photography sits above the page introduction. The membership landing page now uses the supplied booking photograph, with the heading and description below it.
- Faustina supplies the editorial heading style; Helvetica Neue/Helvetica supplies interface text. The serif font is stored locally.
- Content uses a consistent 6.25% desktop inset inside the existing 1500px site shell, reducing to 40px and 20px at smaller widths.
- Membership cards use 20px corners, restrained borders and lighter typography. Primary and secondary actions use pill shapes.
- Applications use the supplied desk photograph and original 24px back-arrow asset. Form content sits in a white panel inside a pale grey container, alongside a black selection summary.
- Form controls use 58px heights and rounded borders; summary labels were adjusted for contrast against black.

This is an adaptation of the booking design system to the existing membership content, rather than a recreation of unrelated room-booking screens. The requested site header, footer, patterned margins, comparison matrix, segmented package choices, unavailable-benefit treatment and bottom-aligned disclosures remain in place. Application routing and validation were preserved.

Implementation: `index.html` and `figma-refinement.css`. Exact supplied image and arrow assets are in `assets/figma/`; Faustina is in `assets/fonts/`. No temporary Figma asset URLs are used by the website.

## Visual and functional QA

Playwright screenshots were captured at 1600px, 768px and 390px for the landing page, comparison section and application layouts. Screenshots are saved in the parent workspace under `ayish-figma-*`.

- No document horizontal overflow at the three tested widths. The mobile comparison table scrolls within its container.
- All visible comparison package selectors measure 48px and share the same vertical position.
- Basic membership selection updates the comparison fee from AED 2,000 for one month to AED 12,000 for twelve months. Studio package changes and disclosures were checked.
- Mobile navigation opens with the expanded state and visible links.
- Application fields retain entered values when moving forward and back. Submission with incomplete required fields displays the existing validation summary.
- Individual and business application summaries were inspected; visible reference images load locally, and the back-arrow retains its intrinsic 24px dimensions.
- No JavaScript exceptions occurred during the interaction checks. The server still returns a harmless 404 for the pre-existing missing `/favicon.ico`.

The original Figma PNGs are intentionally preserved; the application photograph is approximately 10MB, so production image delivery remains a performance consideration. No backend submission or payment was performed.

## Preview

Open http://localhost:4190/?v=105#home while the local server is running.

To restart from the workspace root:

```sh
python3 -m http.server 4190 --bind 127.0.0.1 --directory ayish-concept
```
