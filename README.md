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


### 3. Run the Application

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
