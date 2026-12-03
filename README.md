# CoreFrame Hardware — E-Commerce Storefront

A responsive, zero-dependency static e-commerce storefront for PC hardware components (**CPUs, Graphics Cards, DDR5 Memory, NVMe Storage, Motherboards, and Power Supplies**).

## Running & Previewing

Because the app uses classic scripts and client-side hash routing (`#/`), it works both by opening `index.html` directly in a browser or via a local HTTP server:

```powershell
powershell -ExecutionPolicy Bypass -File .\server.ps1
```

Then visit `http://localhost:8787/`.

## Key Features Implemented

- **Homepage (`#/`)**: Hero hardware showcase, 6 category quick-entry cards, featured/trending hardware grid, and platform ecosystem spotlights (AM5, LGA1851, ATX 3.1).
- **Product Catalog (`#/catalog`)**: Live multi-faceted filtering by category, manufacturer, price range slider/inputs, platform/spec tags (`AM5`, `LGA1851`, `PCIe 5.0`, `DDR5`, `ATX 3.1`, `Value Pick`), in-stock availability, and sorting (`Featured`, `Price Low–High`, `Price High–Low`, `Highest Rated`, `Newest`). Includes removable active filter chips and a slide-over mobile filter drawer.
- **Product Detail Pages (`#/product/<id>`)**: Breadcrumbs, studio image gallery, SKU & stock badge, quantity stepper, key highlights, full structured technical specifications table, and compatible/recommended component pairings.
- **Live Search**: Header search bar with instant autocomplete popover and full-catalog query filtering.
- **Side-by-Side Spec Comparison**: Sticky comparison tray & modal supporting up to 3 components at once.
- **Persistent Shopping Cart & Checkout Simulation**: Slide-over cart drawer persisted in `localStorage`, free-shipping progress meter (`$199` threshold), promo codes (`BUILD10` for 10% off, `SILICON5` for 5% off), tax/total calculation, and simulated order placement confirmation.

## Brand & Implementation Assumptions

- **Brand**: *CoreFrame Hardware* is a fictional specialty PC component retailer positioned around verified technical transparency, workstation/enthusiast silicon, and compatibility guarantees.
- **Catalog & Pricing**: 18 realistic 2025/2026 hardware SKUs across 6 categories with USD pricing, realistic specifications, and simulated inventory counts.
- **Zero-Runtime Stack**: Built with semantic HTML5, modern CSS Grid/Flexbox, and modular vanilla JavaScript so it runs without Node.js, npm, or a bundler.
- **Checkout**: Order placement is simulated client-side with no real payment processing or backend persistence.
