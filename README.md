# Forever E-Commerce Website

A full-stack e-commerce application built with the MERN stack, featuring a customer-facing storefront, an admin dashboard, and a RESTful backend API.

## Project Structure

```text
Ecommerce-Website/
├── frontend/   # Customer storefront (React + Vite + Tailwind CSS)
├── admin/      # Admin dashboard (React + Vite + Tailwind CSS)
├── backend/    # REST API server (Node.js + Express + MongoDB)
└── package.json
```

## Tech Stack

- **Frontend & Admin:** React 18, Vite, React Router, Tailwind CSS, Axios, React Toastify
- **Backend:** Node.js, Express, MongoDB (Mongoose), JWT Authentication, bcrypt, Multer
- **Media & Payments:** Cloudinary, Stripe, Razorpay

## Prerequisites

- [Node.js](https://nodejs.org/) (v18+ recommended)
- [MongoDB](https://www.mongodb.com/) database (local or MongoDB Atlas)
- [Cloudinary](https://cloudinary.com/) account for product image uploads
- [Stripe](https://stripe.com/) and/or [Razorpay](https://razorpay.com/) accounts for online payments

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Abishek0512/Ecommerce-Website.git
cd Ecommerce-Website
```

### 2. Install dependencies

Install dependencies for each part of the project:

```bash
cd backend
npm install

cd ../frontend
npm install

cd ../admin
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in `backend/` with your configuration:

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
ADMIN_EMAIL=your_admin_email
ADMIN_PASSWORD=your_admin_password
CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_SECRET_KEY=your_cloudinary_secret_key
STRIPE_SECRET_KEY=your_stripe_secret_key
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

Create `.env` files in `frontend/` and `admin/` pointing to your backend URL:

```env
VITE_BACKEND_URL=http://localhost:4000
```

### 4. Run the Application

Open three separate terminals to run each service:

**Backend:**
```bash
cd backend
npm run server
```

**Frontend (Storefront):**
```bash
cd frontend
npm run dev
```

**Admin Panel:**
```bash
cd admin
npm run dev
```

## Available Scripts

- **Backend (`backend/`)**: `npm start` (production), `npm run server` / `npm run dev` (development with nodemon)
- **Frontend (`frontend/`)**: `npm run dev`, `npm run build`, `npm run preview`, `npm run lint`
- **Admin (`admin/`)**: `npm run dev`, `npm run build`, `npm run preview`, `npm run lint`
