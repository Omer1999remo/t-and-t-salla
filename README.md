# Tall & Tiny: Salla theme

A Salla (Twilight) theme for a women's, kids' and baby clothes, bags and gift-sets store. It carries the Tall & Tiny look: snow/frost/blush palette, berry red accent, arch-shaped photo frames, square product photos, pill buttons.

It is built on **Salla's official Raed theme** (MIT licence, <https://github.com/SallaApp/theme-raed>), so cart, checkout links, product pages, customer pages, wishlist, filters, blog and brands all come from Salla's tested templates. Our changes sit on top:

| Change | Where |
| --- | --- |
| Brand colours, type, product cards, header, footer, buttons | `src/assets/styles/06-brand/tall-and-tiny.scss` |
| Google fonts (Gloock + Figtree for Latin text; Arabic uses the font you pick in Salla) | `src/views/layouts/master.twig` |
| Home section **Tall & Tiny hero** (tall + small arch photos) | `src/views/components/home/tt-hero.twig` |
| Home section **Who are you shopping for** (1-4 tiles) | `.../tt-who-tiles.twig` |
| Home section **Gift band** (red band with photo) | `.../tt-gift-band.twig` |
| Section/field definitions (editable in Salla's theme editor) | `twilight.json` |

Layout uses logical CSS properties, so it works right-to-left (Arabic) and left-to-right.

## What Salla now does instead of the old backend
Products, categories, stock, orders, customers, sign-in and password reset, coupons, shipping, payment gateways (mada, cards, Apple Pay...), order emails/SMS, and the policy pages are all handled by Salla. Manage them in the Salla dashboard. This repo contains no server and no database.

## Set up
1. Create a Salla Partners account and a demo store (<https://salla.partners>).
2. Install the CLI: `npm i -g @salla.sa/cli`, then `salla login`.
3. In this folder: `pnpm install`, then `salla theme preview` (alias `salla theme p`) to see it on your demo store while you edit.
4. Rebuild styles/scripts with `pnpm production` (or `pnpm watch` while editing). The built files are in `public/`.
5. Publish by pushing this folder to a GitHub repository and linking it to your theme in the Partners Portal (follow Salla's "publish a theme" docs; I could not test the publishing steps from here).

## Configure the store (dashboard)
- **Store colour:** `#B3202E` (this is the berry red used for prices, badges, the top bar and the gift band).
- **Font:** pick an Arabic-friendly font in the theme settings for Arabic text.
- **Categories:** create *Women*, *Kids & baby*, *Beauty & gifts* (and sub-categories such as Dresses, Shoes, Bags). Link the home tiles to them.
- **Home page:** in the theme editor add *Tall & Tiny hero*, *Who are you shopping for*, *Gift band*, then a product slider (favourites) and any built-in Raed sections. Upload your own photos: hero tall photo 600x880 px, small photo 340x452 px, tile photos 480x640 px, gift photo 640x480 px.
- **Policies:** create pages for Shipping & returns and Privacy in *Store pages*, and add them to the footer menu.
- **Colour variants and sizes:** use Salla product options (colour with swatches, size).

## What was and wasn't tested
- Tested: the theme compiles (`pnpm production`), `twilight.json` is valid with unique keys and matching template files, the three new Twig sections render with sample data, and screenshots in desktop, phone and Arabic (RTL) look right.
- **Not tested:** running on a real Salla store. I have no Salla account here, so check the home page, a product page, the cart and the footer in `salla theme preview` before launch. Salla controls checkout, so its look can't be changed by the theme.

## Licence
MIT. Based on `theme-raed` by Salla (MIT). Keep the original licence notice if you publish.
