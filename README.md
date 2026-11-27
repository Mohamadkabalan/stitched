# stitched

A static front-end prototype of an online store, built for a client in women's fashion retail (2019). It is hand-coded HTML, CSS and jQuery: no back end, and product data is placeholder content.

This was a two-person project. Most pages were built by a collaborator (Anthony Tahtouh). My commits added and updated the navigation menu (submenu image, social links) across all pages.

## Pages

| File | Page |
|------|------|
| `index.html` | Home: slider, about section, mega-menu, mini cart |
| `categories.html` | Category listing |
| `product.html` | Product detail |
| `my cart.html` | Shopping cart |
| `checkout shipping.html` → `checkout payment.html` → `checkout thanks.html` | Checkout flow |
| `customer care.html` | Customer care / FAQ |

The pages include an EN/AR language toggle in the header and separate mobile behaviour (`js/stitched_mobile.js`).

## Stack

HTML5, CSS3, jQuery, Bootstrap 3.4 and Font Awesome 5 (via CDN), Swiper and Jssor sliders.

## Running

Open `index.html` in a browser, or serve the folder with any static file server.

## Structure

```
*.html       One file per page
css/         Page stylesheets and web fonts
js/          Page scripts, jQuery, Bootstrap, Swiper, Jssor
images/      Product and UI images
```
