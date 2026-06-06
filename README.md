# CodeAlpha E-Commerce Store

A full-stack e-commerce application built as part of the CodeAlpha Internship Program.

## Project Overview

This project is a basic e-commerce platform that allows users to:

* Browse products
* View product details
* Add products to cart
* Register and log in
* Place orders
* Manage user accounts

The application follows a monorepo structure with separate frontend and backend workspaces.

---

## Tech Stack

### Frontend

* React
* Vite
* JavaScript
* CSS
* React Router DOM
* Axios

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT Authentication
* bcryptjs

---

## Project Structure

```text
codealpha-ecommerce/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── app.js
│   │   └── server.js
│   │
│   └── package.json
│
├── package.json
├── yarn.lock
└── README.md
```

---

## Features

### User Features

* User Registration
* User Login
* Product Listing
* Product Details Page
* Shopping Cart
* Order Placement
* Order History

### Admin Features (Planned)

* Product Management
* Order Management
* User Management

---

## Installation

### Clone Repository

```bash
git clone <repository-url>
cd codealpha-ecommerce
```

### Install Dependencies

```bash
yarn install
```

### Frontend Setup

```bash
cd frontend
yarn install
```

### Backend Setup

```bash
cd backend
yarn install
```

---

## Running the Project

### Start Frontend

```bash
yarn workspace frontend dev
```

### Start Backend

```bash
yarn workspace backend dev
```

---

## Environment Variables

Create a `.env` file inside the backend folder.

Example:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

---

## Future Enhancements

* Payment Gateway Integration
* Wishlist Functionality
* Product Search and Filters
* User Reviews and Ratings
* Admin Dashboard
* Email Notifications

---

## Author

Sujala

Developed as part of the CodeAlpha Internship Program.
