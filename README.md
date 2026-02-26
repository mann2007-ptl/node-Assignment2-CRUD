# 🛒 Product Management API  
### 📌 Node.js + Express (Assignment-2)

This project is a simple **RESTful API** built using **Node.js** and **Express.js**.  
It allows users to manage products with multiple endpoints such as:

- Get all products
- Get product by ID
- Get products by category
- Create a new product
- Replace product details
- Update stock
- Update price

---

# 📁 Project Structure

```
Assignment-2
│── node_modules/
│── .gitignore
│── index.js
│── package.json
│── package-lock.json
```

> ⚠️ Note: `node_modules` is not pushed to GitHub (ignored using .gitignore)

---

# 🚀 Technologies Used

- Node.js
- Express.js
- CORS
- Postman (API Testing)

---

# ⚙️ Installation & Setup

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/mann2007-ptl/node-Assignment2-CRUD.git
```

## 2️⃣ Navigate to Assignment-2 Folder

```bash
cd Assignment-2
```

## 3️⃣ Install Dependencies

```bash
npm install
```

## 4️⃣ Start the Server

```bash
node index.js
```

Server will run at:

```
http://localhost:3000
```

---

# 🌐 Base URL

```
http://localhost:3000
```

---

# 📌 API Endpoints

---

## 1️⃣ Get All Products

**Method:** GET  
**Endpoint:** `/products`

📥 Example:
```
GET http://localhost:3000/products
```

📤 Response:
Returns all available products.

---

## 2️⃣ Get Product by ID

**Method:** GET  
**Endpoint:** `/products/:id`

📥 Example:
```
GET http://localhost:3000/products/1
```

📤 Response:
Returns product with the specified ID.

If product not found:
```json
{
  "message": "Product not found"
}
```

---

## 3️⃣ Get Products by Category

**Method:** GET  
**Endpoint:** `/products/category/:categoryName`

📥 Example:
```
GET http://localhost:3000/products/category/Electronics
```

📤 Response:
Returns all products belonging to the given category.

---

## 4️⃣ Create New Product

**Method:** POST  
**Endpoint:** `/products`

📥 Request Body (JSON):

```json
{
  "name": "Bluetooth Speaker",
  "category": "Electronics",
  "price": 1999,
  "stock": 20,
  "rating": 4.6
}
```

📤 Response:
```json
{
  "message": "Products created",
  "products": {
    "id": 6,
    "name": "Bluetooth Speaker",
    "category": "Electronics",
    "price": 1999,
    "stock": 20,
    "rating": 4.6
  }
}
```

---

## 5️⃣ Replace Product by ID

**Method:** PUT  
**Endpoint:** `/products/:id`

📥 Example:
```
PUT http://localhost:3000/products/3
```

📥 Request Body:

```json
{
  "name": "Updated Laptop Stand",
  "category": "Accessories",
  "price": 1099,
  "stock": 35,
  "rating": 4.5
}
```

📤 Response:
```json
{
  "message": "Product replaced successfully..!!",
  "product": {
    "id": 3,
    "name": "Updated Laptop Stand",
    "category": "Accessories",
    "price": 1099,
    "stock": 35,
    "rating": 4.5
  }
}
```

---

## 6️⃣ Update Product Stock

**Method:** PUT  
**Endpoint:** `/products/:id/stock`

📥 Example:
```
PUT http://localhost:3000/products/2/stock
```

📥 Request Body:

```json
{
  "stock": 100
}
```

📤 Response:
Returns updated product with new stock value.

---

## 7️⃣ Update Product Price

**Method:** PUT  
**Endpoint:** `/products/:id/price`

📥 Example:
```
PUT http://localhost:3000/products/2/price
```

📥 Request Body:

```json
{
  "price": 2999
}
```

📤 Response:
Returns updated product with new price value.

---

# 🧪 API Documentation (Postman)

You can test all APIs using the Postman documentation link below:

🔗 https://documenter.getpostman.com/view/50840766/2sBXcGEzps

---

# 📌 Features

✔ RESTful API structure  
✔ Proper HTTP status codes  
✔ Error handling for invalid IDs  
✔ JSON request & response  
✔ Separate routes for stock & price updates  
✔ CORS enabled  

---

# 👨‍💻 Author

Assignment-2  
Node.js + Express Practice Project

---

# ⭐ Conclusion

This project demonstrates basic backend API development using Express.js.  
It covers routing, CRUD operations, request handling, and JSON responses.

---
