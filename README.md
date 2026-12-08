<div align="center">

<img src="README-BANNER.svg" alt="inventory-management-system — Building ideas into reality" width="100%" />

**A RESTful inventory management backend for product records, stock movement, and inventory reporting.**

[Repository](https://github.com/aradhana-bit/inventory-management-system) · [GitHub Profile](https://github.com/aradhana-bit)

</div>

**Deployment status:** Pending database configuration. The Render service needs `MONGODB_URI` before the API can connect to MongoDB. No live URL is published yet.

---

## Overview

Inventory Management System is a Node.js and Express backend that provides REST API endpoints for managing product information and monitoring stock levels. MongoDB with Mongoose is used for persistent storage.

The API supports product creation, retrieval, updates, deletion, stock restocking, sales processing, low-stock reporting, and category-level inventory summaries.

## Features

- **Product CRUD:** Create, view, update, and delete product records.
- **Product Validation:** Validate required fields, product name length, price, quantity, and SKU.
- **Unique SKU:** Store SKUs in uppercase and enforce uniqueness.
- **Search:** Search products across indexed name, category, and description fields.
- **Filtering:** Filter products by category and price range.
- **Sorting and Pagination:** Sort by supported fields and paginate product results.
- **Stock Restocking:** Increase available stock by a positive whole-number quantity.
- **Sales Processing:** Decrease stock only when sufficient inventory is available.
- **Low-Stock Report:** Find products at or below a configurable quantity threshold.
- **Category Summary:** Aggregate product count, total units, inventory value, and average price.
- **Centralized Error Handling:** Use asynchronous route handling and shared error middleware.

## Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js 4 | REST API framework |
| MongoDB | NoSQL document database |
| Mongoose 8 | MongoDB object modelling and schema validation |
| dotenv | Environment variable configuration |
| Nodemon | Development server restart utility |

## Project Structure

```text
inventory-management-system/
├── config/
│   └── db.js
├── controllers/
│   ├── productController.js
│   └── reportController.js
├── middleware/
│   ├── asyncHandler.js
│   └── errorMiddleware.js
├── models/
│   └── Product.js
├── routes/
│   ├── productRoutes.js
│   └── reportRoutes.js
├── screenshots/
├── .gitignore
├── package.json
├── package-lock.json
├── server.js
└── README.md
```

## Getting Started

### Prerequisites

- Node.js and npm
- A MongoDB database (local MongoDB or MongoDB Atlas)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/aradhana-bit/inventory-management-system.git
cd inventory-management-system
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root and configure the MongoDB connection string and server port expected by the database configuration.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

Keep real credentials private. Do not commit your `.env` file or publish database connection strings.

### 4. Start the server

Development mode:

```bash
npm run dev
```

Standard mode:

```bash
npm start
```

By default, the server listens on port `5000` unless `PORT` is configured. The root endpoint returns an API status message and the available report/product route groups.

## API Reference

Base URL:

```text
http://localhost:5000
```

### General

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API status and route overview |

### Products

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/products` | Create a product |
| GET | `/api/products` | List products |
| GET | `/api/products/:id` | Get a product by MongoDB ID |
| PUT | `/api/products/:id` | Update a product |
| DELETE | `/api/products/:id` | Delete a product |
| PATCH | `/api/products/:id/restock` | Increase product stock |
| PATCH | `/api/products/:id/sale` | Record a sale and decrease stock |

### Reports

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/reports/low-stock` | List products at or below the stock threshold |
| GET | `/api/reports/category-summary` | Return inventory aggregates by category |

## Example Requests

### Create a product

Send a `POST` request to `/api/products`:

```json
{
  "name": "Wireless Mouse",
  "description": "Wireless optical mouse",
  "category": "Electronics",
  "price": 799,
  "quantity": 25,
  "sku": "WM-1001",
  "supplier": "Example Supplier"
}
```

### List products with filters

```text
GET /api/products?category=Electronics&minPrice=100&maxPrice=1000&page=1&limit=10&sort=price&order=asc
```

Supported query parameters:

| Parameter | Description |
|---|---|
| `category` | Match a product category |
| `search` | Text search across name, category, and description |
| `minPrice`, `maxPrice` | Filter by price range |
| `sort` | `name`, `price`, `quantity`, `category`, or `createdAt` |
| `order` | `asc` or `desc` |
| `page` | Page number |
| `limit` | Results per page (maximum 100) |

### Restock a product

```json
{
  "quantity": 10
}
```

Send this body to `PATCH /api/products/:id/restock`.

### Record a sale

```json
{
  "quantity": 2
}
```

Send this body to `PATCH /api/products/:id/sale`. The API rejects invalid quantities and prevents a sale when available stock is insufficient.

### Low-stock report

```text
GET /api/reports/low-stock?threshold=5
```

The default threshold is `5`. It can also be configured through `LOW_STOCK_THRESHOLD`.

## Product Data Model

| Field | Type | Rules |
|---|---|---|
| `name` | String | Required, 2–100 characters |
| `description` | String | Optional, maximum 500 characters |
| `category` | String | Required, maximum 60 characters |
| `price` | Number | Required, non-negative |
| `quantity` | Number | Required, non-negative integer |
| `sku` | String | Required, unique, uppercase, minimum 3 characters |
| `supplier` | String | Optional; defaults to `Not specified` |
| `createdAt`, `updatedAt` | Date | Managed by Mongoose timestamps |

A text index supports searching across product name, category, and description.

## Application Flow

1. The Express server loads environment configuration.
2. The application connects to MongoDB through the database configuration.
3. Express routes forward product and report requests to their controllers.
4. Controllers validate inputs and execute Mongoose queries or aggregations.
5. JSON responses return the requested data or a handled error.

## Available Scripts

| Command | Description |
|---|---|
| `npm start` | Start the API with Node.js |
| `npm run dev` | Start the API with Nodemon |

## Learning Outcomes

- Designing RESTful API endpoints.
- Structuring a backend using routes, controllers, models, and middleware.
- Connecting Node.js applications to MongoDB.
- Defining Mongoose schemas, validation rules, and indexes.
- Implementing CRUD operations.
- Handling stock changes safely with conditional database updates.
- Using MongoDB aggregation pipelines for reporting.
- Managing configuration through environment variables.
- Handling asynchronous errors in Express.

## Scope and Future Enhancements

This repository currently provides a backend API for product and stock management. Potential extensions include user authentication, role-based permissions, supplier CRUD workflows, automated test coverage, API documentation, and a dedicated frontend dashboard.

---

<div align="center">

**BUILD. TRACK. OPTIMIZE.**

Developed by [Aradhana](https://github.com/aradhana-bit)

</div>
