📘 CRUD API: Products & Orders
A simple RESTful API built with Node.js, Express, and MongoDB to manage products and orders. Designed for assignment delivery with clean structure, modular code, and instructor-ready documentation.

🚀 Features
Full CRUD operations for Products and Orders

MongoDB integration via Mongoose

Modular route and model structure

Environment-based configuration using dotenv

Development workflow powered by nodemon

🛠️ Technologies Used
Tool	Purpose
Node.js	Backend runtime
Express	Web framework
MongoDB	NoSQL database
Mongoose	ODM for MongoDB
dotenv	Environment variable handling
nodemon	Auto-restart during development
📂 Project Structure
Code
node-crud-app/
├── models/
│   ├── Product.js
│   └── Order.js
├── routes/
│   ├── products.js
│   └── orders.js
├── server.js
├── .env
├── package.json
├── README.md
⚙️ Setup Instructions
Clone the repo

bash
git clone https://github.com/your-username/node-crud-app.git
cd node-crud-app
Install dependencies

bash
npm install
Create a .env file

env
MONGO_URI=mongodb://localhost:27017/nodecrud
PORT=5000
Start MongoDB locally

Ensure MongoDB is installed and running on port 27017

Run the app

bash
npm run dev
📮 API Endpoints
🧾 Products
Method	Endpoint	Description
GET	/api/products	Get all products
POST	/api/products	Create a new product
PUT	/api/products/:id	Update a product by ID
DELETE	/api/products/:id	Delete a product by ID
📦 Orders
Method	Endpoint	Description
GET	/api/orders	Get all orders
POST	/api/orders	Create a new order
PUT	/api/orders/:id	Update an order by ID
DELETE	/api/orders/:id	Delete an order by ID
🧪 Sample Request (JSON)
json
POST /api/products
{
  "name": "Tent XL",
  "price": 1200,
  "stock": 5
}
json
POST /api/orders
{
  "productId": "64f1a2c3b9e1a7f5c2d1e8b9",
  "quantity": 2,
  "customerName": "Silvano Otieno"
}
👨‍💻 Author
Silvano Otieno MERN-stack developer in training, brand strategist, and event tech lead at Binti Tents and Events.