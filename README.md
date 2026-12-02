<h1 align="center">📱 Scan & Serve</h1>

<p align="center">
  <b>QR-code based digital menu and order management system for cafés and restaurants</b><br/>
  Customers scan the QR code on their table, browse the menu and order. Waiters and admins manage everything from their own panels.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java_17-ED8B00?style=flat-square&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=flat-square&logo=springboot&logoColor=white"/>
  <img src="https://img.shields.io/badge/MongoDB_Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white"/>
  <img src="https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white"/>
  <img src="https://img.shields.io/badge/MUI-007FFF?style=flat-square&logo=mui&logoColor=white"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white"/>
</p>

---

## 📖 About

In many cafés, customers wait for a menu, then wait again for a waiter to take their order. **Scan & Serve** removes
both steps: every table has its own QR code, and scanning it opens the menu with the table number already attached.
Orders go straight to the waiter's screen, and the admin can follow menu items, orders and waiter performance from a
dashboard.

This is a team project built with [Fatma Nur Karagöz](https://github.com/fatmanurkaragozz) for our university course.

---

## ✨ Features

### 👤 Customer
- Scan the table's QR code to open the menu; the table number is kept in app state for the whole session
- Browse **coffees, teas and desserts** by category
- Add items to a cart, leave a note for the order and send it
- Mark items as favorites, read and write product comments
- **Mood-based suggestions**: pick how you feel (happy, tired, ...) and get a menu recommendation
- Blog page with café content

### 🧑‍🍳 Waiter
- See incoming orders with their table numbers and notes
- Approve pending orders

### 🛠️ Admin
- Manage menu items and waiters (create, update, delete)
- Generate a QR code for any table
- **Waiter performance dashboard**: approved orders, top performers and per-waiter summaries with charts

---

<!-- Screenshots: add images to docs/screenshots/ and remove this comment wrapper
## 📸 Screenshots

| Customer Menu | Cart | Waiter Panel | Admin Dashboard |
|
-->

---|---|---|---|
| ![Menu](docs/screenshots/menu.png) | ![Cart](docs/screenshots/cart.png) | ![Waiter](docs/screenshots/waiter.png) | ![Admin](docs/screenshots/admin.png) |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    C[Customer<br/>scans table QR] --> F[React App<br/>Vite + MUI + Tailwind]
    WT[Waiter] --> F
    AD[Admin] --> F
    F -->|REST / Axios| B[Spring Boot API]
    B --> QR[QR Code Generator<br/>ZXing]
    B --> DB[(MongoDB Atlas)]
```

### Order flow

1. The admin generates a QR code for a table (`GET /api/qr/generate/{tableName}`). The code points to the menu URL with the table name.
2. The customer scans it; the frontend stores the table number in a React context.
3. The customer fills the cart and sends the order (`POST /api/orders`).
4. The order shows up on the waiter panel as pending (`GET /api/orders/pending`).
5. The waiter approves it (`POST /api/orders/{id}/approve`), which also feeds the waiter performance statistics.

---

## 🚀 Getting Started

### Prerequisites

- Java 17
- Node.js 20+
- A MongoDB database (local, or a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster)

### 1. Run the backend

Set your MongoDB connection string as an environment variable:

```bash
# macOS / Linux
export MONGODB_URI="mongodb+srv://<user>:<password>@<cluster>/qrmenu"

# Windows PowerShell
$env:MONGODB_URI="mongodb+srv://<user>:<password>@<cluster>/qrmenu"
```

Then start the API:

```bash
cd backend
./mvnw spring-boot:run          # http://localhost:8080
```

On startup, sample menu items and demo users are loaded into the database automatically.

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| Waiter | `Ahmet` | `waiter123` |

> These are local demo accounts only.

### 2. Run the frontend

```bash
cd frontend
npm install
npm run dev                     # http://localhost:5173
```

---

## 🔌 API Overview

| Resource | Endpoints | Description |
|---|---|---|
| Auth | `POST /api/auth/login` | Log in as admin or waiter |
| Menu items | `GET/POST/PUT/DELETE /api/menu-item`, `GET /api/menu-item/category/{category}`, `PATCH /api/menu-item/{id}/favorite` | Menu management and favorites |
| Orders | `POST/GET /api/orders`, `GET /api/orders/pending`, `POST /api/orders/{id}/approve` | Order creation and approval |
| Waiters | `GET/POST/PUT/DELETE /api/waiters` | Waiter management |
| Waiter performance | `GET /api/waiter-performance/top-performers`, `/summary/{waiterId}`, `/approved-orders` | Statistics for the admin dashboard |
| QR codes | `GET /api/qr/generate/{tableName}` | Returns a PNG QR code for a table |
| Comments & blogs | `GET/POST /api/comments`, `GET /api/comments/product/{product}`, `GET/POST /api/blogs` | Product reviews and blog posts |

---

## 📁 Project Structure

```
Scan-Serve/
├── backend/                     # Spring Boot REST API
│   └── src/main/java/com/qrmenu/grmenu/
│       ├── controller/          # REST endpoints
│       ├── model/               # MongoDB documents (Order, MenuItem, User, ...)
│       ├── repository/          # Spring Data MongoDB repositories
│       ├── service/             # Order business logic
│       ├── util/                # QR code generation (ZXing)
│       └── config/              # Mongo, CORS, seed data
└── frontend/                    # React + Vite
    └── src/
        ├── pages/               # Menu, Cart, Waiter, Admin, Performance, Blogs, Comments
        ├── components/          # Charts, cards, mood recommendation, menu bar
        └── context/             # Cart and table state
```

---

## 👥 Team

| | Role | Contributions |
|---|---|---|
| **[Beyda Kızıldağ](https://github.com/Beyda-Kizildag)** | Backend | Spring Boot REST API, MongoDB data model, table QR code generation, order flow to the waiter panel, blog and comment backend with filtering, table-number context |
| **[Fatma Nur Karagöz](https://github.com/fatmanurkaragozz)** | Frontend | React UI and design, admin dashboard, login for admin and waiter, cart and favorites, product comments page, waiter performance page |

---

## 🗺️ Roadmap

- [ ] Hash passwords with BCrypt and secure endpoints with Spring Security + JWT
- [ ] Role-based authorization on the backend (currently enforced only in the frontend)
- [ ] Real-time order updates with WebSocket
- [ ] Unit and integration tests
- [ ] Deployment with a live demo

---

<p align="center"><i>Built as a university team project for learning and portfolio purposes.</i></p>
