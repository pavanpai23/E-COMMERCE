# E-Commerce Storefront

A responsive, static e-commerce storefront built with HTML, CSS, and vanilla JavaScript. It includes product listings, a product detail page, and supporting store pages.

## Pages

- `index.html` — Home page with featured products and promotional sections
- `shop.html` — Product listing
- `sproduct.html` — Product detail
- `cart.html` — Shopping cart layout
- `blog.html` — Store blog
- `about.html` — About page
- `contact.html` — Contact page

## Run locally

No build step or package installation is required. Open `index.html` in a browser, or serve the project directory with any static web server. For example, if Python is installed:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Project files

- `style.css` — Layout, styling, and responsive behavior
- `script.js` — Mobile navigation menu toggle
- `img/` — Product, banner, feature, and other page assets

The pages load Font Awesome icons from an external URL, so an internet connection may be needed for those icons.

## Scope

This project is a front-end demonstration. The cart, product actions, forms, and other store interactions are not connected to a backend, payment provider, or persistent data store.
