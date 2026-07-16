# NextGenMart - Full Stack E-Commerce Website

A complete MERN Stack e-commerce platform with user shopping features and an admin dashboard.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, Vite, Tailwind CSS, React Bootstrap, Redux Toolkit, React Router DOM, Axios |
| Backend | Node.js, Express.js, MongoDB, Mongoose, JWT, bcryptjs |
| Database | MongoDB (local or Atlas) |

---

## Project Structure

```
Next Gen Mart/
├── backend/          # Express API server
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── index.js
│   └── seed.js
└── frontend/         # React Vite app
    └── src/
        ├── app/
        ├── components/
        ├── features/
        ├── pages/
        └── api/
```

---

## Setup Instructions

### Prerequisites
- Node.js v18+
- MongoDB (local installation or MongoDB Atlas)
- npm

---

### 1. Clone / Navigate to Project

```bash
cd "Next Gen Mart"
```

---

### 2. Backend Setup

```bash
cd backend
npm install
```

Create `.env` file (already included — verify contents):
```
PORT=5000
MONGO_URI=mongodb://localhost:27017/nextgenmart
JWT_SECRET=nextgenmart_jwt_secret_2024_super_secure_key
JWT_EXPIRE=30d
NODE_ENV=development
```

---

### 3. Seed the Database

Make sure MongoDB is running, then:

```bash
cd backend
npm run seed
```

This creates:
- 1 Admin user
- 5 Normal users
- 6 Categories
- 20 Products
- 10 Sample Orders

---

### 4. Start Backend Server

```bash
cd backend
npm run dev
```

Backend runs on: **http://localhost:5000**

---

### 5. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on: **http://localhost:3000**

---

## Login Credentials

| Role | Email | Password |
|---|---|---|
| Admin | admin@nextgenmart.com | admin123 |
| User | user@nextgenmart.com | user123 |

---

## API Endpoints

### Auth
| Method | Endpoint | Description |
|---|---|---|
| POST | /api/auth/register | Register user |
| POST | /api/auth/login | Login user |
| GET | /api/auth/profile | Get profile (protected) |
| PUT | /api/auth/profile | Update profile (protected) |

### Products
| Method | Endpoint | Description |
|---|---|---|
| GET | /api/products | Get all products (with filters) |
| GET | /api/products/featured | Get featured products |
| GET | /api/products/:id | Get single product |
| POST | /api/products | Create product (admin) |
| PUT | /api/products/:id | Update product (admin) |
| DELETE | /api/products/:id | Delete product (admin) |
| POST | /api/products/:id/reviews | Add review (protected) |

### Cart
| Method | Endpoint | Description |
|---|---|---|
| GET | /api/cart | Get cart (protected) |
| POST | /api/cart/add | Add to cart (protected) |
| PUT | /api/cart/update/:productId | Update quantity (protected) |
| DELETE | /api/cart/remove/:productId | Remove item (protected) |
| DELETE | /api/cart/clear | Clear cart (protected) |

### Orders
| Method | Endpoint | Description |
|---|---|---|
| POST | /api/orders | Place order (protected) |
| GET | /api/orders/my-orders | My orders (protected) |
| GET | /api/orders/:id | Order details (protected) |
| GET | /api/orders/admin/all | All orders (admin) |
| PUT | /api/orders/:id/status | Update status (admin) |

### Admin
| Method | Endpoint | Description |
|---|---|---|
| GET | /api/admin/dashboard | Dashboard stats (admin) |
| GET | /api/admin/users | All users (admin) |
| DELETE | /api/admin/users/:id | Delete user (admin) |
| PUT | /api/admin/users/:id/role | Update role (admin) |
| GET | /api/admin/analytics | Analytics data (admin) |

---

## Completed Features

### User Features
- [x] User Registration & Login (JWT)
- [x] Responsive Navbar with cart count
- [x] Home page with Hero, Categories, Featured & Best Sellers
- [x] Product Listing with Search, Filters (category, price, brand), Sort
- [x] Product Details with reviews
- [x] Add to Cart / Update Quantity / Remove from Cart
- [x] Checkout with multi-step form (Shipping → Payment → Review)
- [x] Order Placement (COD, UPI, Card)
- [x] Order Success page with details
- [x] My Orders page with status badges
- [x] Order Details with status timeline
- [x] User Profile with edit and password change
- [x] Wishlist (add/remove/move to cart)
- [x] Contact page with form
- [x] FAQ page with accordion

### Admin Features
- [x] Admin Dashboard with stats and recent orders
- [x] Manage Products (CRUD with image preview)
- [x] Manage Orders (status updates dropdown)
- [x] Manage Users (delete, promote/demote admin)
- [x] Manage Categories (CRUD)
- [x] Analytics with charts (sales, categories, top products)
- [x] Low stock alerts

### Security
- [x] JWT authentication
- [x] Password hashing with bcrypt
- [x] Protected routes (user + admin)
- [x] Admin-only middleware
- [x] Input validation
- [x] Error handling middleware

---

## Screenshots
Take screenshots of the following pages for your project report:
1. Home page (Hero + Categories + Featured Products)
2. Products page (with filters sidebar)
3. Product Details page
4. Cart page
5. Checkout page
6. Order Success page
7. My Orders page
8. Profile page
9. Admin Dashboard
10. Admin Manage Products
11. Admin Analytics

---

## MongoDB Setup (Local)

1. Download and install MongoDB Community Server
2. Start MongoDB service
3. The app connects to `mongodb://localhost:27017/nextgenmart` by default

### Using MongoDB Atlas (Cloud)
Replace `MONGO_URI` in `.env` with your Atlas connection string:
```
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/nextgenmart
```
