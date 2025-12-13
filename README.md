# 🛍️ Clothify Store – Full-Stack E-Commerce Web Application

## 📌 Overview

**Clothify Store** is a full-stack e-commerce web application developed as the **Final Project for CT313H – Web Technologies and Services** (Semester 3, Academic Year 2024–2025).

The system allows users to browse apparel products, manage shopping carts, place orders, make payments, and manage personal profiles. Administrators are provided with comprehensive management tools for products, categories, users, and payments.

The project demonstrates practical application of **RESTful API design**, **SPA development**, **authentication & authorization**, and **relational database modeling**.

---

## 🎯 Project Objectives

* Design and implement a real-world e-commerce system
* Apply RESTful API principles using Node.js and Express
* Build a modern SPA frontend using Vue.js
* Implement secure authentication and role-based access control
* Design a normalized relational database schema
* Demonstrate teamwork and modular software design

---

## 🧱 Technology Stack

### Backend

* Node.js
* Express.js
* Knex.js (SQL Query Builder)
* PostgreSQL
* JWT (Authentication)
* Bcrypt (Password Hashing)
* Zod (Input Validation)
* JSend (Standardized API Response)
* Nodemailer (Password Reset Email)
* AWS S3 (Image Storage)

### Frontend

* Vue.js 3
* Vue Router
* Pinia (State Management)
* Vite (Build Tool)
* Fetch API

### Deployment & Tools

* Nginx
* PM2
* Postman (API Testing)
* Swagger (API Documentation)

---

## 🧑‍💻 System Roles

* **Guest**: Browse products
* **User**: Purchase products, manage cart, payments, profile
* **Admin**: Manage users, products, categories, orders, and payments

---

## ⚙️ Key Features

### User Features

* User registration & login (JWT-based authentication)
* Browse and search products
* Filter products by category
* View product details
* Shopping cart management
* Checkout & payment
* View order history & payment history
* Profile management
* Password reset via email

### Admin Features

* Product management (CRUD)
* Category management (CRUD)
* User management
* Payment management (status update)
* Order monitoring

---

## 🗃️ Database Design

### Main Tables

| Table             | Description                          |
| ----------------- | ------------------------------------ |
| `users`           | User authentication and profile data |
| `roles`           | User role definitions                |
| `categories`      | Product categories                   |
| `products`        | Product information                  |
| `orders`          | Customer orders                      |
| `order_items`     | Order details                        |
| `payments`        | Payment transactions                 |
| `password_resets` | Password reset records               |

### Key Relationships

* `users` (1–N) `orders`
* `orders` (1–N) `order_items`
* `products` (1–N) `order_items`
* `orders` (1–1) `payments`
* `categories` (1–N) `products`

---

## 🖥️ Implemented Application Pages

* Login & Registration
* Product Listing
* Product Detail
* Shopping Cart
* Checkout (Payment Modal)
* User Profile & Payment History
* Password Reset & Confirmation
* Admin Dashboard
* Category Management
* Product Management
* User Management
* Payment Management

---

## 🔌 RESTful API Overview

### Authentication

* `POST /api/auth/login`
* `POST /api/auth/register`
* `POST /api/auth/req_reset`
* `POST /api/auth/reset_pwd`

### Users

* `GET /api/users/me`
* `PATCH /api/users/me`
* `GET /api/users`
* `PUT /api/users/:id`

### Products & Categories

* `GET /api/products`
* `GET /api/products/:id`
* `POST /api/products`
* `PATCH /api/products/:id`
* `DELETE /api/products/:id`
* `GET /api/categories`
* `POST /api/categories`
* `PATCH /api/categories/:id`
* `DELETE /api/categories/:id`

### Orders & Payments

* `POST /api/orders`
* `GET /api/orders/user/:userId`
* `GET /api/order/:orderId/items`
* `PUT /api/order/order-items/:itemId`
* `DELETE /api/order/order-items/:itemId`
* `POST /api/payments`
* `GET /api/payments`
* `PUT /api/payments/:id`

---

## 🚀 Installation & Setup

### Prerequisites

* Node.js (v18+)
* PostgreSQL
* NPM / Yarn

### Backend Setup

```bash
cd backend
npm install
npm run migrate
npm run dev
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

## 🧪 Testing

* API testing with Postman
* Frontend testing via browser

---

## 📊 Task Distribution

| Task                         | Member       | Technologies          |
| ---------------------------- | ------------ | --------------------- |
| Database design & migrations | Dương Thế Vĩ | PostgreSQL, Knex, Zod |
| Authentication & roles       | Ngô Gia Vinh | Express, JWT          |
| RESTful API                  | Both         | Express, Knex         |
| Frontend SPA                 | Both         | Vue, Pinia            |
| API documentation            | Ngô Gia Vinh | Swagger               |
| Testing                      | Dương Thế Vĩ | Postman               |
| Deployment                   | Ngô Gia Vinh | Nginx, PM2            |

---

## 🎥 Demo

* Video Demo: [https://youtu.be/3prT8wVfKB4](https://youtu.be/3prT8wVfKB4)

---

## 👨‍💻 Authors

* **Dương Thế Vĩ** – B2206023
* **Ngô Gia Vinh** – B2207579

---

## 📄 License

This project is developed strictly for academic purposes as part of the CT313H course. Commercial use is not permitted.
