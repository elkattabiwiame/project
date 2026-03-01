# E-commerce Mini Web Application

A complete e-commerce mini web application built with React, Redux Toolkit, JavaScript, JSX, HTML, and CSS (no external UI libraries).

## Features

✅ **Product Catalog**
- Display list of products with images, names, and prices
- Search products by name
- Filter products by price range
- Loading state simulation

✅ **Product Details**
- Detailed product view with larger image
- Product description
- Quantity selector
- Add to cart functionality

✅ **Shopping Cart**
- View all cart items
- Increase/decrease item quantity
- Remove items from cart
- View subtotal per product
- View total price
- Empty cart message

✅ **Redux State Management**
- Cart slice with all required actions
- Persist cart data using localStorage
- Total quantity and total price tracking

✅ **UI/UX**
- Modern and clean design
- Fully responsive (mobile, tablet, desktop)
- Hover effects on interactive elements
- Cart badge in navbar
- Disabled state for "Add to Cart" when product already exists

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to the URL shown in the terminal (usually `http://localhost:5173`)

### Build for Production

```bash
npm run build
```

## Project Structure

```
src/
├── components/
│   └── Navbar/
│       ├── Navbar.jsx
│       └── Navbar.css
├── pages/
│   ├── Home/
│   │   ├── Home.jsx
│   │   └── Home.css
│   ├── ProductDetails/
│   │   ├── ProductDetails.jsx
│   │   └── ProductDetails.css
│   └── Cart/
│       ├── Cart.jsx
│       └── Cart.css
├── store/
│   ├── store.js
│   └── cartSlice.js
├── data/
│   └── mockProducts.js
├── App.jsx
├── App.css
├── main.jsx
└── index.css
```

## Redux Store Structure

### Cart Slice

```javascript
{
  cartItems: [],        // Array of cart items
  totalQuantity: 0,     // Total number of items
  totalPrice: 0         // Total price of all items
}
```

### Actions

- `addToCart(product)` - Add product to cart
- `removeFromCart(productId)` - Remove product from cart
- `increaseQuantity(productId)` - Increase item quantity
- `decreaseQuantity(productId)` - Decrease item quantity
- `clearCart()` - Clear entire cart

## Technologies Used

- **React 18** - UI library
- **Redux Toolkit** - State management
- **React Router** - Navigation
- **Vite** - Build tool
- **CSS3** - Styling (Flexbox & Grid)

## License

MIT
