# CUP IT Tanta - storefront demo (static build)

Static demo of the CUP IT Tanta coffee storefront, built from the full-stack prototype so it can run on GitHub Pages with no server and no database.

**This is a demo build, not the cafe's official site.**

## What works in the browser

- Menu grid with category filters, gallery, and cart (cart survives a refresh)
- Checkout form with payment-method choice
- Reservation form
- Owner panel (the Admin button): set a passcode on first visit, then add or remove menu items, add gallery images, and edit the cafe address and phone

## What it does not do

- Nothing is sent to a server. Orders, reservations and menu edits stay in the visitor's own browser (localStorage).
- The owner passcode is a local gate, not real security. Anyone can read this page's source.
- If a cafe WhatsApp number is set in the owner panel, the order and reservation confirmations show a link that opens WhatsApp with the details ready to send. Otherwise the page says plainly that nothing was sent.

## Hosting

Published with GitHub Pages from this repository (branch `main`, root folder).
