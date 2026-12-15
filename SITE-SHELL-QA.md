# Site frame update

Reference: https://tashkeel.org/ (inspected 15 December 2026).

- Centered 1,500px white site frame with the live site's repeating pattern in the outer margins.
- Two-row desktop navigation, original logo, workshop submenu, language/contact/cart links, and search form targeting the live site's search endpoint.
- Collapsible tablet/mobile navigation; Escape closes disclosures and the menu.
- Extra membership navigation bar removed at the user’s request; global header retained.
- Black contact footer with the reference's columns, typography, diamond marker and original website credit.

## Assets

- assets/site-background.png: https://tashkeel.org/dist/img/background.png
- assets/site-logo.png: https://tashkeel.org/dist/img/logo_tashkeel_lg_v2024.png?v=2
- Existing local Fresco and Frutiger fonts retained.

## Verification

Playwright screenshots reviewed at 1908, 1440, 768 and 390px. Additional overflow checks at 1101 and 1280px. No page-wide horizontal overflow observed. Mobile menu, workshop disclosure, Escape handling, search field and search action verified. Membership comparison navigation, application opening and return to membership home verified. No JavaScript page errors observed.

Search and non-membership site links lead to the live Tashkeel website. The cart links to the live cart and does not display a simulated item count. Existing application submission remains unconnected, as in the supplied concept.

Preview: http://localhost:4190/?v=101
