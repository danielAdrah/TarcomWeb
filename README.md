# Tarcom

An Arabic RTL laptop and computer accessories showroom website.

## Features
- Browse products across multiple categories.
- Product categories: Laptops, Accessories, Monitors, and Computer Components.
- Search products by name, brand, or specifications.
- Filter products by brand.
- Dynamic brand filters based on the selected category.
- View detailed product information, specifications, and images.
- Support for product variants and image galleries.
- Display new and used product status.
- Responsive design for different screen sizes.
- Contact information and social media links.
- Combined search, category, and brand filtering.
- Automatically reset the brand filter when switching categories.
- Existing products without a specified category are treated as laptops by default.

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
    ├── laptops/
    ├── accessories/
    ├── monitors/
    ├── components/
    └── logo/
```

## Product Data

Products are stored in `js/products.js` as JavaScript objects.

Each product can include:
- ID
- Brand
- Model
- Category
- Price and currency
- Description
- Specifications
- Main image
- Additional images
- Product variants
- Stock status
- New or used status

### Supported Categories
- `laptops`
- `accessories`
- `monitors`
- `components`

## Filtering System

The showroom includes a category-based filtering system.

- Selecting a category displays only products belonging to that category.
- Brand filters update automatically to show only brands available in the selected category.
- Selecting a different category resets the selected brand.
- Search works together with category and brand filters.
- The "All Categories" option displays products from every category.

## Customization

- **Products:** Edit `js/products.js`.
- **Website functionality:** Edit `js/main.js`.
- **Styling:** Edit `css/style.css`.
- **Product images:** Add or replace files in the appropriate `assets/` folder.
- **Categories:** Assign products to the appropriate supported category.

## Notes
- Each product should have a unique ID.
- Product prices should use numbers whenever possible.
- Make sure image paths and product information are correct.
- Products without a category are treated as laptops by default.
- Use the supported category names exactly as listed above.
- Keep product data consistent with the structure expected by `main.js`.

