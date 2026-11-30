<div align="center">

# 🛍️ ShopEase

**A full-stack e-commerce store with customer accounts, cart, orders and payments, plus an admin console for products, orders and users.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-shopease--ten--eta.vercel.app-000?style=for-the-badge&logo=vercel&logoColor=white)](https://shopease-ten-eta.vercel.app)

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express_5-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB_+_Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

</div>

---

## ✨ Features

**Customer side**
- Sign up / log in with **bcrypt**-hashed passwords and **express-session** sessions
- Browse the home page and categories, and search products
- Cart: add, remove, clear
- Place orders, simulated payment step, order history, cancel an order

**Admin side**
- Separate admin login
- Admin dashboard
- Manage products, orders and users

**Data**
- Product catalogue with **8,000+ products** (`shopease.products.json`, MongoDB export) covering fashion, electronics and groceries

---

## 🏗️ Architecture

```mermaid
flowchart LR
    B[Browser<br/>HTML · CSS · JS pages] -->|fetch| S[Express 5 server :3000]
    S -->|Mongoose| DB[(MongoDB)]
    S -->|express-session| SESS[Session store]
```

### Main routes

| Area | Endpoints |
|---|---|
| Auth | `POST /signup`, `POST /login`, `POST /logout`, `GET /me`, `GET /user-info` |
| Catalogue | `GET /api/categories`, `GET /api/products`, `GET /search`, `GET /category` |
| Cart | `POST /add-to-cart`, `GET /cart`, `POST /remove-from-cart`, `POST /clear-cart` |
| Orders & payment | `POST /place-order`, `GET /orders`, `POST /submit-payment`, `DELETE /cancel-order/:orderId` |
| Admin | `POST /adminlogin`, `GET /api/orders`, `GET /api/users` |

---

## 🚀 Getting Started

```bash
git clone https://github.com/lohith895/shopease.git
cd shopease
npm install

# Load the sample catalogue (MongoDB running locally)
mongoimport --db shopease --collection products --jsonArray --file shopease.products.json

node server.js        # http://localhost:3000
```

---

## 📁 Structure

```
shopease/
├── server.js                 # Express API + static pages
├── index.html  products.html  category.html  cart.html
├── orders.html  payments.html  login.html  signup.html
├── adminhome.html  manage-products.html  manage-orders.html  manage-users.html
├── script.js  signup.js  styles.css  signup.css
└── shopease.products.json    # Sample product catalogue
```

---

## 👨‍💻 Author

**Appala Lohith Venkata Guptha**, Software Engineer
[Portfolio](https://alohith-portfolio.vercel.app/) · [GitHub](https://github.com/lohith895)
