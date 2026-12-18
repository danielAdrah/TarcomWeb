# Tarcom

An Arabic RTL laptop showroom website.

## Features
- Browse available laptops.
- Search and filter products by brand.
- View product details, specifications, and images.
- Support for product variants and image galleries.
- Display new and used product status.
- Responsive design for different screen sizes.
- Contact and social media links.

## Technologies
- HTML5
- CSS3
- JavaScript (Vanilla JS)
- SVG

## Project Structure

```text
Tarcom/
├── index.html
├── css/
│   └── style.css
├── js/
│   ├── products.js
│   └── main.js
└── assets/
    └── laptops/
    └── logo/
```

## Product Data

Products are stored in `products.js` as JavaScript objects.

Each product can include:
- ID
- Name
- Brand
- Price
- Description
- Specifications
- Images
- Variants
- Stock status

## Customization

- **Products:** Edit `js/products.js`
- **Website functionality:** Edit `js/main.js`
- **Styling:** Edit `css/style.css`
- **Images:** Add or replace files in `assets/laptops/`

## Notes
- Each product should have a unique ID.
- Product prices should use numbers.
- Make sure image paths and product information are correct.