# Zaiqa Express — Online Food Ordering System

A complete Online Food Ordering System built using **HTML**, **CSS**, and **JavaScript** (no frameworks, no backend server — data is stored in the browser using `localStorage`, which behaves like a simple database for this project).

## Folder Structure

```
food-ordering-system/
│
├── index.html          → Home page
├── about.html          → About Us page
├── menu.html           → Browse menu with category filters + Add to Cart
├── login.html          → Login page (customer + admin)
├── register.html       → Sign up page (customer)
├── cart.html           → Shopping cart
├── checkout.html       → Checkout / place order (login required)
├── dashboard.html      → Customer order history (login required)
├── admin.html          → Admin panel (login required, role = admin)
│
├── css/
│   └── style.css       → All styling for every page
│
├── js/
│   ├── data.js         → "Database" layer (users, food_items, orders) using localStorage
│   ├── auth.js         → Login/logout state, navbar auth slot, route guards, toast messages
│   ├── layout.js       → Injects shared navbar + footer into every page
│   └── cart-utils.js   → Food card rendering + Add to Cart logic
│
└── README.md
```

## Database Design (simulated with localStorage)

Even though there's no real backend, the data is structured exactly like the database tables from the project brief:

- **users** → id, name, email, phone, password, role (customer/admin)
- **food_items** → id, name, category, price, description, icon, tag
- **orders** → id, userId, customerName, address, phone, paymentMethod, items[], subtotal, deliveryFee, total, status, date
- **order_details** → represented as the `items` array inside each order (food id, name, price, quantity)

## Features

### Customer
- Register (Sign Up page) ✅
- Login ✅
- View Menu with category filters ✅
- Add to Cart (with quantity stepper) ✅
- Place Order (Checkout page, login required) ✅
- View Order History (Dashboard page) ✅

### Admin
- Login (use demo credentials below) ✅
- Add Food Items ✅
- Update Menu (edit existing items) ✅
- Delete Items ✅
- View Orders + Update order status ✅

## Demo Admin Login

```
Email:    admin@zaiqaexpress.com
Password: admin123
```

Customers can create their own account using the **Sign Up** page.

## How to Run

No installation needed — it's plain HTML/CSS/JS.

1. Open the `food-ordering-system` folder.
2. Double-click `index.html` to open it in your browser
   (or right-click → Open with → your browser).
3. Navigate using the navbar at the top.

> Tip: For the cart/login data to work properly across pages, it's best to open the project through a local server (e.g., VS Code's "Live Server" extension) rather than opening files directly with `file://`, since some browsers restrict localStorage on direct file access. If you don't have Live Server, opening `index.html` directly normally still works fine in Chrome/Edge/Firefox.

## Notes for Submission

- All data resets if you clear your browser's localStorage/site data.
- This is a front-end simulation of a full ordering system — in a real production version, `data.js` would be replaced by API calls to a real backend (Node.js/PHP) connected to an actual MySQL database with the same four tables.
