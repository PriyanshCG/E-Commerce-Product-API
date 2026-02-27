# E-Commerce Product API

An in-memory REST API built using Express.js.

## Features

- 3 GET routes
- 1 POST route
- 3 PUT routes
- Proper HTTP status codes
- In-memory JSON storage

## How to Run

1. Clone repository
2. Run `npm install`
3. Run `npm start`
4. Open http://localhost:5000/products

## Routes

### GET /products
Return all products

### GET /products/:id
Return product by ID

### GET /products/category/:categoryName
Filter products by category

### POST /products
Add new product

### PUT /products/:id
Replace full product

### PUT /products/:id/stock
Update stock

### PUT /products/:id/price
Update price



### linkn for postman documantation
https://documenter.getpostman.com/view/50839212/2sBXcHhyay