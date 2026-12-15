# Adotena Hotel — POS, Shift Ledger & Verification Hub

## Role PINs
* **Waiter (`waiter`):** `1111`
* **Chef (`chef`):** `2222`
* **Butchery (`butchery`):** `3333`
* **Cashier (`cashier`):** `4444`
* **Manager (`manager`):** `5555`
* **Barman (`barman`):** `6666`
* **CEO / Admin (`ceo`):** `9999`

## Included Files
* `index.html` — Full role-based POS, FIFO prep queues (Kitchen, Bar, Butchery), batch table cart, table transfer, sold-out menu toggle, cashier billing, manager sorting/ledger, CEO Z-report, CSV/JSON exports, and optional Firestore live sync.
* `manifest.json` — PWA app manifest.
* `service-worker.js` — Offline caching for core files.
* `icon-192.svg` & `icon-512.svg` — PWA icons.
* `firestore.rules` — Firestore rules for `pos_shifts/adotena_hotel`.
* `.github/workflows/deploy.yml` — Automatic GitHub Pages deployment on push to `main`.
