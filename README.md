# VirtualTryOn FashionAI — Magento 2 / Adobe Commerce Extension

Standalone, zero-hardcode **Virtual Try-On & Virtual Fitting Room** extension packaged in standard **Adobe Commerce Marketplace** `magento2-module` layout (`composer.json` and `registration.php` at package root).

- **Module Name:** `VirtualTryOn_FashionAI`
- **Composer Package:** `virtualtryon/module-fashion-ai`
- **Version:** `2.2.0`
- **Compatibility:** Magento Open Source / Adobe Commerce `2.4.x` (PHP `8.1 – 8.5`)
- **Zero theme or core modifications:** Works cleanly on Luma, Hyvä, and custom themes with zero store-specific hardcodes.

## Key Features
- **PhotoRoom Virtual Try-On (`/v2/edit`):** Direct native PHP cURL client (no external Python server required), encrypted API key storage, stall detection, automatic retry, and shopper-friendly error messages.
- **Universal Selected Color Detection:** Automatically reads standard Magento Luma/Hyvä color swatches and resolves configurable product child images (or an optional configured JSON color→image map attribute).
- **Smart Size & Fit Finder:** Uses product-specific `vto_size_chart` if configured; otherwise estimates against a standard regular-fit chart (upper vs. bottom garments) clamped to available product sizes with a clear caution note.
- **Related Products & Virtual Fitting Room:** Floating `Try_on` launcher with dynamic catalogue filters and PDP related-product cards with 3:4 portrait thumbnails.
- **Editorial UI/UX & Accessibility:** Luxury palette (`#1C1917` / `#A16207` / `#FAFAF9`), `Cormorant` + `Montserrat` typography, 4-stage loading bar, shimmering skeleton image loaders, `Escape` key close, focus management, visible focus rings, and responsive mobile bottom-sheet layout.
- **Admin Opt-In Control:** Adds an **`Enable for Try_on`** checkbox natively inside **Catalog → Products** (`ui_component/product_form.xml`), plus an optional configurable modal ID for custom admin panels.

## Installation

### Via Composer (Marketplace / VCS)
```bash
composer require virtualtryon/module-fashion-ai
php bin/magento module:enable VirtualTryOn_FashionAI
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento cache:clean
```

### Manual Installation
Extract the contents of this repository into `app/code/VirtualTryOn/FashionAI/` inside your Magento 2 installation, then run the `bin/magento` commands above.

## Configuration
Go to **Stores → Configuration → Virtual Try-On**:
1. **General Settings:** Enable/disable module, consent requirement, max image size, allowed formats, and retention period.
2. **PhotoRoom Virtual Try-On API:** Enter your **Sandbox** or **Live** PhotoRoom API key (stored encrypted in `core_config_data`).
3. **Catalogue & Attribute Mapping:**
   - `Color Attribute Code` (default: `color`)
   - `Size Attribute Code` (default: `size`)
   - `Garment Type Attribute Code` (optional; auto-inferred if empty)
   - `Color-to-Image JSON Map Attribute Code` (optional; uses configurable child images automatically if empty)
   - `Men / Women / Kids / Unisex Category IDs` (optional; auto-inferred from category names if empty)
   - `Custom Theme Color Swatch CSS Selectors` (optional; Luma/Hyvä selectors always checked first)
   - `Custom Admin Product Modal ID` (optional; leave empty for native **Catalog → Products**)

## Pre-Submission Adobe Commerce Marketplace Checklist
This package already includes:
- Root-level `composer.json` (valid PSR-4, PHP `8.1–8.5`, `magento/module-media-storage`) & `registration.php`
- `etc/db_schema_whitelist.json`
- `etc/csp_whitelist.xml` (Google Fonts)
- `LICENSE` (MIT) & zero store-specific hardcodes

Before formal Adobe Commerce Marketplace submission, also complete:
1. Anonymous REST API hardening (session-ownership checks & rate limiting in `etc/webapi.xml` / service classes).
2. Automated cleanup cron (`etc/crontab.xml`) to purge expired files from `var/vto_sessions/` and `var/vto_results/`.
3. Lowercase table names in `etc/db_schema.xml` (and regenerated whitelist) for Adobe Coding Standard compliance.
4. Run Magento Coding Standard (`PHPCS`), `PHPStan`, and PHPUnit (`Test/Unit/`).
5. Prepare Marketplace listing assets (icon, screenshots, user guide PDF, support URL, and Privacy Policy URL).
