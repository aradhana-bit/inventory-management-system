# Inventory Management System

A RESTful Inventory Management System built using **Node.js, Express.js, MongoDB, and Mongoose**. The application provides APIs for managing products, tracking inventory, handling stock operations, generating inventory reports, and performing advanced product filtering.

## Overview

The Inventory Management System is a backend application designed to simplify product and inventory management through a structured REST API.

It supports complete product lifecycle management, including product creation, retrieval, updates, deletion, stock replenishment, and sales processing.

The application also provides advanced querying capabilities such as category filtering, keyword search, price filtering, sorting, and pagination.

## Key Features

### Product Management
- Create new products.
- Retrieve all products.
- Retrieve individual products using their unique ID.
- Update existing product information.
- Delete products.

### Inventory Management
- Restock existing products.
- Record product sales.
- Automatically update available stock.
- Prevent stock quantities from becoming negative.
- Generate low-stock reports.
- Generate category-wise inventory summaries.

### Advanced Querying
- Search products by name.
- Filter products by category.
- Filter products using minimum and maximum prices.
- Sort products by supported fields.
- Implement pagination for product listings.

### Data Validation and Error Handling
- Required field validation.
- Product data validation.
- Unique SKU validation.
- Invalid product ID handling.
- Missing product handling.
- Centralized error handling.
- JSON-based API responses.

## Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | Backend framework |
| MongoDB | NoSQL database |
| Mongoose | Database modeling and validation |
| dotenv | Environment variable management |
| Postman | API testing |
| Git | Version control |
| GitHub | Source code hosting |

## Project Architecture

The application follows a modular backend architecture that separates database configuration, business logic, data models, middleware, and API routes.

## Project Structure

```text
inventory-management-system/
│
├── config/
│   └── Database configuration
│
├── controllers/
│   └── Product and inventory logic
│
├── middleware/
│   └── Request and error handling
│
├── models/
│   └── Product schema and validation
│
├── routes/
│   └── API route definitions
│
├── screenshots/
│   ├── 01-create-product.png.jpeg
│   ├── 02-get-all-products.png.jpeg
│   ├── 03-get-product-by-id.png.jpeg
│   ├── 04-update-product.png.jpeg
│   ├── 05-restock-product.png.jpeg
│   ├── 06-sale-product.png.jpeg
│   ├── 07-delete-product.png.jpeg
│   ├── 08-low-stock-report.png.jpeg
│   ├── 09-category-summary.png.jpeg
│   ├── 10-filter-category.png.jpeg
│   ├── 11-search-product.png.jpeg
│   ├── 12-price-filter.png.jpeg
│   ├── 13-sorting.png.jpeg
│   ├── 14-pagination.png.jpeg
│   ├── 15-validation-test.png.jpeg
│   └── 16-duplicate-sku.png.jpeg
│
├── .gitignore
├── package.json
├── package-lock.json
├── server.js
└── README.md
```

## Getting Started

### Prerequisites

Make sure the following tools are installed:

- Node.js 18 or later
- npm
- MongoDB Atlas or a locally running MongoDB server
- Postman
- Visual Studio Code

### 1. Clone the Repository

```bash
git clone https://github.com/aradhana-bit/inventory-management-system.git
```

### 2. Navigate to the Project Directory

```bash
cd inventory-management-system
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory.

Add the following configuration:

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/inventory_management
LOW_STOCK_THRESHOLD=5
```

For MongoDB Atlas, replace the local MongoDB URI with your Atlas connection string.

### 5. Start the Development Server

```bash
npm run dev
```

### 6. Access the Application

The API server runs at:

```text
http://localhost:5000
```

Use Postman to interact with the API endpoints.

## Product Data Model

The application uses a MongoDB collection to store product information.

### Product Schema

| Field | Description |
|---|---|
| name | Product name (required, 2–100 characters) |
| description | Product description (optional, maximum 500 characters) |
| category | Product category (required) |
| price | Product price (required, minimum 0) |
| quantity | Available stock (required, non-negative integer) |
| sku | Unique product identifier, stored in uppercase |
| supplier | Supplier information (optional) |
| createdAt | Automatically generated creation timestamp |
| updatedAt | Automatically generated update timestamp |

## API Documentation

**Base URL**

```text
http://localhost:5000
```

### 1. Product Management Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/api/products` | Create a product |
| GET | `/api/products` | Retrieve all products |
| GET | `/api/products/:id` | Retrieve a product by ID |
| PUT | `/api/products/:id` | Update product details |
| DELETE | `/api/products/:id` | Delete a product |

### 2. Inventory Operations

| HTTP Method | Endpoint | Description |
|---|---|---|
| PATCH | `/api/products/:id/restock` | Increase product stock |
| PATCH | `/api/products/:id/sale` | Record a sale and decrease stock |

### 3. Inventory Reports

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/api/reports/low-stock` | Retrieve low-stock products |
| GET | `/api/reports/category-summary` | Generate category-wise inventory summary |

## API Request Examples

### 1. Create Product

**POST** `/api/products`

Request Body:

```json
{
  "name": "Wireless Mouse",
  "description": "2.4 GHz wireless mouse",
  "category": "Accessories",
  "price": 799,
  "quantity": 12,
  "sku": "ACC-MOU-001",
  "supplier": "Tech Supplies"
}
```

### 2. Retrieve All Products

**GET** `/api/products`

Retrieves the available product records.

### 3. Retrieve Product by ID

**GET** `/api/products/PRODUCT_ID`

Replace `PRODUCT_ID` with the actual MongoDB document ID.

### 4. Update Product

**PUT** `/api/products/PRODUCT_ID`

Request Body:

```json
{
  "price": 849,
  "description": "Updated product description"
}
```

### 5. Restock Product

**PATCH** `/api/products/PRODUCT_ID/restock`

Request Body:

```json
{
  "quantity": 10
}
```

Adds the specified quantity to the existing stock.

### 6. Record a Sale

**PATCH** `/api/products/PRODUCT_ID/sale`

Request Body:

```json
{
  "quantity": 2
}
```

Records the sale and decreases the available inventory.

The sale operation uses a conditional database update to prevent stock from becoming negative.

### 7. Delete Product

**DELETE** `/api/products/PRODUCT_ID`

Deletes the specified product.

## Filtering, Searching and Sorting

The application supports query parameters for retrieving products efficiently.

### Filter by Category

```http
GET /api/products?category=Accessories
```

### Search Products by Name

```http
GET /api/products?search=wireless
```

### Filter by Price Range

```http
GET /api/products?minPrice=200&maxPrice=2000
```

### Sort Products

```http
GET /api/products?sort=price&order=asc
```

Supported sorting fields:

- name
- price
- quantity
- category
- createdAt

Supported order values:

- asc
- desc

### Pagination

```http
GET /api/products?page=1&limit=5
```

Allows product records to be retrieved in smaller pages.

## Inventory Reports

### Low-Stock Report

```http
GET /api/reports/low-stock?threshold=10
```

Retrieves products whose available stock meets the configured low-stock condition.

The default threshold is controlled by `LOW_STOCK_THRESHOLD`, which defaults to 5 when not configured.

### Category-Wise Inventory Summary

```http
GET /api/reports/category-summary
```

The aggregation report provides:

- Total number of products in each category.
- Total available inventory units.
- Total inventory value.
- Average product price.

## Application Screenshots

The following screenshots demonstrate the API functionality and testing results of the Inventory Management System.

### 1. Product Management

**Create Product**

![Create Product](screenshots/01-create-product.png.jpeg)

**Retrieve All Products**

![Get All Products](screenshots/02-get-all-products.png.jpeg)

**Retrieve Product by ID**

![Get Product by ID](screenshots/03-get-product-by-id.png.jpeg)

**Update Product**

![Update Product](screenshots/04-update-product.png.jpeg)

### 2. Inventory Operations

**Restock Product**

![Restock Product](screenshots/05-restock-product.png.jpeg)

**Record Product Sale**

![Sale Product](screenshots/06-sale-product.png.jpeg)

**Delete Product**

![Delete Product](screenshots/07-delete-product.png.jpeg)

**Low-Stock Report**

![Low Stock Report](screenshots/08-low-stock-report.png.jpeg)

### 3. Filtering and Analytics

**Category Summary**

![Category Summary](screenshots/09-category-summary.png.jpeg)

**Filter Products by Category**

![Filter Category](screenshots/10-filter-category.png.jpeg)

**Search Products**

![Search Product](screenshots/11-search-product.png.jpeg)

**Filter Products by Price**

![Price Filter](screenshots/12-price-filter.png.jpeg)

**Product Sorting**

![Sorting](screenshots/13-sorting.png.jpeg)

**Pagination**

![Pagination](screenshots/14-pagination.png.jpeg)

### 4. Validation and Error Handling

**Product Validation**

![Validation Test](screenshots/15-validation-test.png.jpeg)

**Duplicate SKU Validation**

![Duplicate SKU](screenshots/16-duplicate-sku.png.jpeg)

## Testing

The application APIs can be tested using Postman.

The testing workflow covers:

1. Creating products.
2. Retrieving all products.
3. Retrieving individual products.
4. Updating product details.
5. Deleting products.
6. Restocking inventory.
7. Recording product sales.
8. Testing category filtering.
9. Testing product search.
10. Testing price filtering.
11. Testing sorting and pagination.
12. Generating low-stock reports.
13. Generating category-wise summaries.
14. Testing invalid product data.
15. Testing duplicate SKU validation.

## Error Handling

The application includes mechanisms to handle common API and database errors:

- Invalid product data.
- Duplicate SKU values.
- Invalid MongoDB document IDs.
- Products not found.
- Unsupported routes.
- Database-related errors.
- Centralized error middleware.

Errors are returned through structured JSON responses.

## Future Enhancements

Potential improvements to the application include:

- Interactive web-based dashboard.
- User authentication and role-based access.
- Admin and staff management.
- Product image uploads.
- Supplier management.
- Inventory transaction history.
- Automated stock alerts.
- Exportable inventory reports.
- Dashboard analytics and visualizations.
- Automated API testing.

## Author

**Aradhana**

- GitHub: [@aradhana-bit](https://github.com/aradhana-bit)
- Project Repository: [Inventory Management System](https://github.com/aradhana-bit/inventory-management-system)

---

**Inventory Management System**  
*Efficient inventory tracking and product management through RESTful APIs.*
