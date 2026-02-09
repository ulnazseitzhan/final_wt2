Laptop Store — Endterm Project (NoSQL)
📌 Project Overview

Laptop Store is a full-stack web application that simulates an online laptop shop.

It includes:

user registration & login (JWT)

browsing a laptop catalog

cart management

order checkout

admin CRUD for laptops

analytics using MongoDB aggregation

🧩 Tech Stack
Backend

Node.js

Express.js

MongoDB Atlas (Mongoose)

JWT Authentication

Role-Based Access Control (RBAC)

Frontend

React

Vite

TailwindCSS

Deployment

Backend: Render

Frontend: Vercel

Database: MongoDB Atlas

🌍 Live URLs
Frontend (Vercel)

PASTE_YOUR_VERCEL_LINK_HERE

Backend (Render)

PASTE_YOUR_RENDER_LINK_HERE

🔐 Demo Accounts
Admin

Email: admin@store.com
Password: Admin12345!

🏗️ System Architecture

The React frontend communicates with the Express REST API using HTTP requests.

The backend handles:

authentication & authorization

business logic (cart, stock control, checkout)

CRUD operations

validation and error handling

aggregation analytics

MongoDB Atlas stores all data.

🗃️ Database Design (Collections)
1) users

Stores registered users and admins.

Fields:

username (String)

email (String, unique)

password (hashed)

role (user/admin)

Indexes:

{ email: 1 } (unique)

2) laptops

Stores laptop catalog items.

Fields:

name (String)

brand (String)

price (Number)

stock (Number)

imageUrl (String)

description (String)

Indexes:

compound index { brand: 1, price: 1 }

text index { name: "text", brand: "text", description: "text" }

3) carts

Stores each user’s shopping cart.

Design:

referenced userId

embedded items[]

Fields:

userId (ObjectId → users)

items[]:

laptopId (ObjectId → laptops)

quantity (Number)

Indexes:

{ userId: 1 } (unique)

{ userId: 1, "items.laptopId": 1 }

4) orders

Stores purchase history.

Design:

referenced userId

embedded snapshot of items at purchase time

Fields:

userId (ObjectId → users)

items[]:

laptopId

name

brand

priceAtPurchase

quantity

totalPrice (Number)

status (pending/paid/shipped/cancelled)

Indexes:

{ userId: 1, createdAt: -1 }

⚙️ MongoDB Features Used
Advanced Update Operators

$inc (cart quantity and stock updates)

$push (add new cart item)

$pull (remove cart item)

$set (update quantity, clear cart, update order status)

positional operator $ (update embedded cart array items)

Aggregation Framework (Analytics)

Aggregation pipelines include:

$match

$unwind

$lookup

$group

$sort

$limit

$project

$addFields

📡 API Documentation (Main Endpoints)
Auth

POST /auth/register

POST /auth/login

Laptops

GET /laptops

GET /laptops/:id

POST /laptops (admin)

PUT /laptops/:id (admin)

DELETE /laptops/:id (admin)

Cart (authorized user)

GET /cart

PATCH /cart/add/:laptopId

PATCH /cart/set/:laptopId

DELETE /cart/remove/:laptopId

DELETE /cart/clear

Orders

User:

POST /orders/checkout

GET /orders/my

Admin:

GET /orders

GET /orders/:id

PATCH /orders/:id/status

DELETE /orders/:id

Analytics (Aggregation)

GET /analytics/top-brands (admin)

GET /analytics/cart-total (user)

🚀 Deployment Notes

Environment variables are used for security:

MONGO_URI

JWT_SECRET

In production, these variables are set inside:

Render (backend)

Vercel (frontend)

🖥️ Frontend Pages

Home / Catalog

Register

Login

Cart

Orders

Admin Laptops (CRUD)

Analytics dashboard

▶️ How to Run Locally
Backend
cd backend
npm install
npm run dev

Frontend
cd frontend
npm install
npm run dev