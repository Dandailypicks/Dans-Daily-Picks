# Turquoise Jewelry Man

A standalone, static storefront project for Turquoise Jewelry Man. This project lives in the `turquoise/` directory and is independent of the Dan's Daily Picks website in the parent repository.

## Project files

- `index.html` — storefront, collection presentation, product details, custom-design experience and inquiry preparation.
- `cart.html` — local shopping cart and order-request summary.
- `404.html` — branded not-found page.
- `robots.txt` — basic search-engine crawl policy.

## Preview / deployment

The site is plain HTML, CSS and JavaScript. It has no build step, package installation, database, or paid runtime requirement.

For Render Static Site:
- Repository: `Dandailypicks/Dans-Daily-Picks`
- Branch: `main`
- Root directory: `turquoise`
- Build command: leave blank
- Publish directory: `.`

For GitHub Pages, publish the contents of this directory as the site root (or use a workflow that deploys this folder).

## Before public launch

1. Confirm the business name, logo, contact email/phone and shipping/returns policies with the owner.
2. Replace the four demonstration product cards with actual inventory photos, descriptions, material details, prices and stock status. The current examples are design references, not confirmed inventory.
3. Add the store's exact eBay listing URLs after the listings exist. Current eBay links are searches, not seller listings.
4. Decide whether orders will be handled by eBay, manual invoice, or a payment provider. No card details are collected and no direct payment processing is enabled in this static site.
5. Add the purchased domain to the hosting provider and update DNS. Enable HTTPS in the host dashboard.
6. Replace this project's temporary preview URL with the final canonical domain in metadata and submit a sitemap once the domain is known.

## Important behavior

- The cart is stored in the visitor's browser using localStorage; it is not a server-side order system.
- Prices remain unconfirmed until the store supplies them. The cart can prepare a request for confirmation but does not charge a customer.
- The contact and custom-design forms prepare copyable inquiry text; they do not send email or store customer submissions.
- Do not advertise any item as sterling silver, natural turquoise, handmade, available, or in stock until the owner verifies those details.

## Ownership and handoff

This directory is self-contained and can be copied into a dedicated GitHub repository without changing its internal links. For a truly separate GitHub repository, create an empty repository under the business owner's preferred GitHub account and copy the contents of this directory to its root. The connected GitHub tools currently allow editing the existing repository but do not expose repository creation.
