> **Note:** This project is a group assignment developed as part of a college course.

# E-Commerce MERN Project

> **Live Frontend Demo:** [https://Dani4-dev.github.io/ecommerce-main](https://Dani4-dev.github.io/ecommerce-main)
>
> **Note:** This is a **frontend-only** deployment. Backend features like user authentication and cart functionality are not available in this demo.

A full-stack e-commerce demo project built using the MERN stack (MongoDB, Express, React, Node.js). It includes a client-side storefront, a backend API, and an admin panel for store management.

## Features

- **User Authentication**: Secure registration and login using JSON Web Tokens (JWT).
- **Product Catalog**: Browse, search, and filter products.
- **Shopping Cart**: Add/remove items and manage quantities.
- **Admin Panel**: Protected area for administrators.
    - **Product Management**: CRUD operations for products.
    - **Category Management**: CRUD operations for product categories.
    - **User Management**: View and manage user accounts.
- **Role-Based Access Control**: Clear separation between regular users and administrators.

## Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: MongoDB with Mongoose
- **Frontend**: React (with Vite)
- **Routing**: React Router
- **Authentication**: JSON Web Tokens (JWT)
- **HTTP Client**: Axios
- **Concurrent Execution**: `concurrently` to run frontend and backend simultaneously.

## Getting Started

Follow these instructions to run the project on your local machine.

### Prerequisites

- Node.js (v18 or newer recommended)
- npm
- MongoDB: Local instance or cloud-based (e.g., MongoDB Atlas).

### Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone <your-repository-url>
    cd ecommerce-main
    ```

2.  **Install all dependencies:**
    This command will install dependencies for the root, backend, and frontend projects.
    ```bash
    npm install
    ```

3.  **Configure environment variables:**
    You need to create two `.env` files.

    -   **Backend (`backend/.env`):**
        ```env
        # Your MongoDB connection string
        MONGO_URI=mongodb://localhost:27017/ecommerce

        # A strong secret string for signing JWTs
        JWT_SECRET=your_super_secret_key_here

        # Port for the backend server
        PORT=5000
        ```

    -   **Frontend (`frontend/.env`):**
        ```env
        # Base URL for the backend API
        VITE_API_BASE_URL=http://localhost:5000/api
        ```

4.  **Run the application:**
    This command starts both the backend and frontend servers in development mode.
    ```bash
    npm run dev
    ```
    -   Backend will be available at `http://localhost:5000`
    -   Frontend will be available at `http://localhost:5173`

## Project Data

The `ecommerce/*.json` files contain sample data for users, products, and categories, which can be used for reference or seeding the database.