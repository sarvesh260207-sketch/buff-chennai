# BUFF Chennai — Website Concept

A responsive, single-page BUFF Chennai website concept with a playful premium identity inspired by the earlier Superstar Pizza experience.

## What's included

- Responsive desktop and mobile layouts with sticky navigation and an accessible mobile menu
- Brand-led hero, story, visual identity, menu, outlet discovery, gallery and footer sections
- On-site menu browsing with category filters, live text search and item detail dialogs
- Keyboard-accessible menu controls, visible focus states and reduced-motion support
- Internal navigation throughout the site
- No third-party ordering, menu or map redirects; menu browsing stays on this website
- No fabricated checkout, payment flow, menu prices, outlet addresses or opening hours

## Run locally

Open `index.html` in a browser, or run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Important launch checks

This repository is a website concept, not a verified official BUFF publication. Before public launch:

1. Obtain written authorization to represent BUFF and use its branding.
2. Have BUFF confirm the complete menu, item names, descriptions, ingredients, allergens, prices and availability.
3. Confirm each outlet's exact address, phone number, opening hours and operating status.
4. Replace the current remotely hosted food/outlet images with BUFF-approved local assets, or obtain written permission from the relevant rights holder. The image URLs currently reference a third-party CDN.
5. Confirm the official social handles and any business contact details before adding them.
6. If online ordering or payment is required, integrate a real, owner-approved ordering and payment backend. The current website is a browsing experience only and does not accept orders or payments.
7. Test current Chrome, Firefox, Safari and mobile browsers, image loading, keyboard navigation and screen-reader labels before release.

## Technical notes

- Static HTML, CSS and vanilla JavaScript; no build step or runtime dependencies.
- The menu search and category filters operate entirely in the browser.
- Menu item dialogs are informational only. Availability, ingredients, allergens and pricing are deliberately not asserted without owner confirmation.
- Outlet entries are clearly marked as awaiting verified address and hours; they are not fake links.
