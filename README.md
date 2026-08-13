# 🛍️ ShopZone – Full Stack E-Commerce Website
## 📌 Project Description

ShopZone is a full-stack e-commerce web application developed using React, Spring Boot, and PostgreSQL.

The application provides a complete online shopping experience including user registration, login, product browsing, shopping cart, checkout, and order management.
## 🚀 Features

- 🔐 User Registration and Login
- 👤 User Account Management
- 🛍️ Product Browsing
- 🔎 Product Search
- 🛒 Shopping Cart
- 💳 Checkout System
- 📦 Order Management
- 🗄️ PostgreSQL Database Integration
- 🔄 REST API Integration
- 📱 Responsive User Interface
- ## 🛠️ Technologies Used

### Frontend

- React.js
- JavaScript
- HTML5
- CSS3
- Vite
- React Router

### Backend

- Java
- Spring Boot
- Spring Data JPA
- REST API
- Maven

### Database

- PostgreSQL
- pgAdmin 4
- ## 📂 Project Structure

```text
ShopZone-E-Commerce/
│
├── ecommerce-frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── context/
│   │   ├── data/
│   │   ├── pages/
│   │   └── services/
│   ├── package.json
│   └── vite.config.js
│
├── ecommerce-backend/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       │   └── com/
│   │       │       └── ecommerce/
│   │       │           └── backend/
│   │       │               ├── config/
│   │       │               ├── controller/
│   │       │               ├── dto/
│   │       │               ├── entity/
│   │       │               ├── model/
│   │       │               ├── repository/
│   │       │               └── service/
│   │       └── resources/
│   │           └── application.properties
│   └── pom.xml
│
└── README.md
## 🗄️ Database

The project uses PostgreSQL as the database.

### Database Name

```text
ecommerce_db
### Create Database

```sql
CREATE DATABASE ecommerce_db;
```

### Database Configuration

Configure the PostgreSQL connection in:

```text
ecommerce-backend/src/main/resources/application.properties
```

Example:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/ecommerce_db
spring.datasource.username=postgres
spring.datasource.password=YOUR_PASSWORD
spring.jpa.hibernate.ddl-auto=update
```

> **Note:** Replace `YOUR_PASSWORD` with your PostgreSQL password. Do not upload your actual password to GitHub.
> ## ▶️ How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/varshhh07/ShopZone-E-Commerce.git
cd ShopZone-E-Commerce
```

### 2. Run Frontend

```bash
cd ecommerce-frontend
npm install
npm run dev
```

Frontend:

```text
http://localhost:5173
```

### 3. Run Backend

Open another Terminal:

```bash
cd ecommerce-backend
./mvnw spring-boot:run
```

Backend:

```text
http://localhost:8080
```
## 🔗 Main API Endpoints

### 🔐 Authentication

```text
POST /api/auth/register
POST /api/auth/login
```

### 🛍️ Products

```text
GET /api/products
GET /api/products/{id}
```

### 📦 Orders

```text
POST /api/orders
GET /api/orders/user/{email}
GET /api/orders/{id}
```

### 👤 Users

```text
GET /api/users
```
## 📸 Screenshots

### 🏠 Home Page

ShopZone home page with product categories and navigation.

### 🛍️ Products Page

Displays available products with product details.

### 🔐 Login & Registration

User authentication and account creation pages.

### 🛒 Shopping Cart

Users can review products and quantities before checkout.

### 💳 Checkout

Users can enter delivery information and select a payment method.

### 📦 Orders

Displays successfully placed orders and order details.

## 📸 Screenshots

### 🏠 Home Page

![ShopZone Home Page](screenshots/home.png)

### 🔐 Login Page

![ShopZone Login Page](screenshots/login.png)

### 📝 Create Account

![ShopZone Registration Page](screenshots/register.png)

### 🛍️ Products Page

![ShopZone Products Page](screenshots/products.png)

### 🛒 Shopping Cart

![ShopZone Cart Page](screenshots/cart.png)

### 💳 Checkout Page

![ShopZone Checkout Page](screenshots/checkout.png)

### 📦 Orders Page

![ShopZone Orders Page](screenshots/orders.png)
