# GreenHaven – Task 2 Implementation Plan

> **Project:** GreenHaven – Gardening Essentials Store  
> **Task:** Week 2 / Task 2 (E-commerce Planning: UI Types, Pages & User Flow, Wireframes, Mermaid ERD-lite, REST API Plan, MVP vs Stretch, Decisions & Risks)  
> **Status:** Complete planning baseline — `/grill-me` decisions confirmed; ready for optional Figma share link and GitHub submission  
> **Note on Task 1:** Completed Task 1 files (`client/`, `server/`, `.env.example`, `.gitignore`, `.agents/rules/GreenHaven.md`, and `project-brief.md`) have **not** been modified. This document plans the architecture before writing Task 3+ application code.

---

## Project Overview

**GreenHaven** is an online gardening essentials store for home gardeners and plant lovers. Customers can browse, search, filter, and purchase:

- **Indoor Plants** (e.g., Monstera Deliciosa, Snake Plant, Peace Lily)
- **Outdoor Plants** (e.g., Hibiscus Shrub, Lavender Plant, Jasmine Climber)
- **Gardening Tools** (e.g., Pruning Shears, Hand Trowel Set, Watering Can)
- **Pots & Planters** (e.g., Terracotta Planter, Ceramic Self-Watering Pot, Hanging Basket)
- **Soil & Growing Media** (e.g., Organic Potting Mix, Coco Peat Block, Perlite Blend)
- **Fertilizers & Plant Food** (e.g., Neem Cake Fertilizer, Liquid Seaweed Plant Food, Vermicompost)
- **Other Gardening Essentials** (e.g., Vegetable & Herb Seeds, Spray Bottles, Plant Stakes)

### Existing Project Structure (From Task 1)

| Path | Purpose |
| --- | --- |
| `client/` | React + Vite frontend (currently renders the GreenHaven starter page and checks `/api/health`) |
| `server/` | Node.js + Express backend (currently exposes `/` and `GET /api/health` on `PORT` from `.env`) |
| `.agents/rules/GreenHaven.md` | Project rules: small steps, REST conventions, Zod validation, and environment-variable security |
| `project-brief.md` | High-level GreenHaven brief |
| `.env.example` | Documents required environment variables (`PORT=5000`) without real secrets |
| `docs/` | Optional supporting wireframe and diagram PNG exports (see Section 8) |
| `plan.md` | **This file** — main Task 2 planning deliverable |

### Gardening-Themed Visual Direction (For Future UI Implementation)

While Task 2 wireframes focus strictly on layout and element placement (not final colors or photography), future implementation weeks will follow a clean, modern botanical theme:

- **Palette:** Forest green (`#2D5A27`) primary, sage green (`#6B8E63`) accents, warm terracotta (`#C46D43`) highlights, soft cream (`#F8F6F1`) background, crisp white (`#FFFFFF`) cards, and charcoal (`#1F2920`) text.
- **Feel:** Airy spacing, rounded card corners, clear pricing/stock badges, high-contrast buttons, and beginner-friendly plant care details (light, watering, pot size, material).
- **No Unrelated Features:** Core scope stays focused on the e-commerce requirements in the Task 2 brief.

---

## 1. Five UI Types

Before designing individual screens, every GreenHaven page maps to one or more of the five standard e-commerce UI patterns:

| UI Type | Meaning | GreenHaven Example |
| --- | --- | --- |
| **Landing** | Introduces a website, brand, or service and guides users into shopping. | **Home page** — welcomes plant lovers and highlights featured categories (Indoor Plants, Outdoor Plants, Tools, Pots, Soil, Fertilizers). |
| **Listing** | Displays a searchable, filterable collection of items. | **Product List** — grid of gardening products with search, category/price filters, and sorting. |
| **Detail** | Displays complete information about a single item. | **Product Detail** — photos, price, description, stock level, plant/product specs, quantity selector, and Add to Cart. |
| **Form** | Collects structured information from the user. | **Login / Register** (account credentials) and **Checkout** (delivery address and mock payment selection). |
| **Dashboard** | Shows a user's or administrator's organised information and history. | **Order History** (past GreenHaven orders and statuses) / **Admin area** *(product management endpoints)*. |

> **Combined UI Types:** A single page can combine more than one UI type. For example, **Cart** combines a **Listing** of selected gardening items with inline quantity controls and a **Summary** panel showing subtotal, tax, and total before checkout.

---

## 2. Page List and User Flow

### 2.1 The Seven GreenHaven Pages

| No. | Page | Route (Planned) | UI Type(s) | Purpose |
| --- | --- | --- | --- | --- |
| 1 | **Home** | `/` | Landing | Introduces GreenHaven and highlights featured gardening products and categories (indoor plants, outdoor plants, tools, pots, soil, fertilizers). |
| 2 | **Product List** | `/products` | Listing | Shows gardening essentials with search bar, category/price filters, sorting dropdown, and pagination. |
| 3 | **Product Detail** | `/products/:id` (or `/products/:slug`) | Detail | Shows one product's images, description, price, available stock, key specifications, quantity selector, and Add to Cart option. |
| 4 | **Cart** | `/cart` | Listing + Summary | Shows selected products, quantities, quantity update/remove controls, and live price summary. |
| 5 | **Checkout** | `/checkout` | Form + Summary | Collects delivery address and mock payment details (Cash on Delivery, UPI, or Card) and confirms the order. |
| 6 | **Order History** | `/orders` | Dashboard | Shows the signed-in customer's previous GreenHaven orders, statuses, totals, and individual order details. |
| 7 | **Login / Register** | `/login`, `/register` | Form | Allows customers to sign in to an existing account or create a new GreenHaven account. |

### 2.2 Customer User Flow

```mermaid
flowchart LR
    Home["1. Home"] --> ProductList["2. Product List\n(Search / Filter / Sort)"]
    Home --> Auth["7. Login / Register"]
    ProductList --> ProductDetail["3. Product Detail\n(Specs / Qty / Stock)"]
    ProductDetail -->|Add to Cart| Cart["4. Cart\n(Update Qty / Remove)"]
    Cart -->|Signed In| Checkout["5. Checkout\n(Address / Mock Payment)"]
    Cart -->|Guest User| Auth
    Auth -->|After Login| Checkout
    Auth --> OrderHistory["6. Order History"]
    Checkout -->|Place Order| OrderHistory
    OrderHistory -->|View Order| OrderDetail["Order Detail\n(Items & Status)"]
```

**Simple Walkthrough:**
1. A visitor lands on **Home** and clicks into a category (e.g., *Indoor Plants* or *Gardening Tools*) or opens **Product List**.
2. On **Product List**, the visitor searches, filters by category or price, sorts results, and clicks **View Details** on a product card.
3. On **Product Detail**, the customer checks stock, specs, and price, chooses a quantity, and clicks **Add to Cart**.
4. In **Cart**, the customer reviews selected items, adjusts quantities or removes items, and proceeds to **Checkout**.
5. If not signed in, the customer is prompted to visit **Login / Register** (see Section 7 for cart rules).
6. On **Checkout**, the customer enters a delivery address, chooses a mock payment method (Cash on Delivery, UPI, or Card), reviews the order summary, and clicks **Place Order**.
7. After confirmation, the customer can track past purchases in **Order History**.

---

## 3. Wireframes

> **Figma Setup Details**
> - **File Name:** `GreenHaven - UI Wireframes`
> - **Frame Size:** `1280 × 800` pixels (desktop)
> - **Frames Required for Week 2:** `01 - Product List`, `02 - Product Detail`, `03 - Checkout`
> - **Figma Share Link:** `TODO: Paste your editable Figma share URL here before final submission`
> - **Optional Supporting PNGs:** Saved in [`docs/`](./docs/) (see Section 8). These are supporting exports; Figma remains the editable wireframe source.

*Important scope note:* Only **Product List**, **Product Detail**, and **Checkout** are required wireframes for Week 2. Do not spend time wireframing every page in Figma right now.

### 3.1 Wireframe 1 – Product List (`01 - Product List`)

**Supporting PNG:** [`docs/product-list-wireframe.png`](./docs/product-list-wireframe.png)

| Area | Elements Included |
| --- | --- |
| **Header** | GreenHaven logo, `Home`, `Products`, `Cart`, `Login` navigation links |
| **Search area** | Search input (`"Search plants, pots, tools, soil..."`) and `Search` button |
| **Filter area** | Category filter (`All`, `Indoor Plants`, `Outdoor Plants`, `Seeds`, `Gardening Tools`, `Pots`, `Soil`, `Fertilizers`), price range filter controls, and sort dropdown (`Newest`, `Price: Low to High`, `Price: High to Low`, `Name A–Z`) |
| **Product area** | Responsive grid of product cards; each card has an image placeholder, category tag, product name, price, and `View Details` button |
| **Footer** | Contact/help links, store policies, and `© GreenHaven` copyright text |

```text
+--------------------------------------------------------------------------------+
| [LOGO] GreenHaven          Home   Products   Cart (2)   Login                  |
+--------------------------------------------------------------------------------+
|  [ Search plants, pots, tools, soil, fertilizers...        ] [   Search   ]    |
+--------------------------------------------------------------------------------+
|  Categories: [All] [Indoor Plants] [Outdoor Plants] [Tools] [Pots] [Soil]      |
|              [Fertilizers]         Price: [Min] - [Max]   Sort: [Price: L-H v] |
+--------------------------------------------------------------------------------+
|  +-----------------+  +-----------------+  +-----------------+  +------------+ |
|  |   [ Image ]     |  |   [ Image ]     |  |   [ Image ]     |  |  [ Image ] | |
|  | Indoor Plants   |  | Pots & Planters |  | Gardening Tools |  | Soil       | |
|  | Monstera Plant  |  | Terracotta Pot  |  | Pruning Shears  |  | Potting Mix| |
|  | ₹699            |  | ₹349            |  | ₹499            |  | ₹299       | |
|  | [View Details]  |  | [View Details]  |  | [View Details]  |  | [View...]  | |
|  +-----------------+  +-----------------+  +-----------------+  +------------+ |
|  +-----------------+  +-----------------+  +-----------------+  +------------+ |
|  |   [ Image ]     |  |   [ Image ]     |  |   [ Image ]     |  |  [ Image ] | |
|  | Outdoor Plants  |  | Fertilizers     |  | Indoor Plants   |  | Tools      | |
|  | Lavender Plant  |  | Neem Cake Feed  |  | Snake Plant     |  | Trowel Set | |
|  | ₹449            |  | ₹249            |  | ₹399            |  | ₹549       | |
|  | [View Details]  |  | [View Details]  |  | [View Details]  |  | [View...]  | |
|  +-----------------+  +-----------------+  +-----------------+  +------------+ |
|                            < Prev   Page 1 of 3   Next >                       |
+--------------------------------------------------------------------------------+
|  Contact | Shipping & Returns | Plant Care FAQ | © 2026 GreenHaven             |
+--------------------------------------------------------------------------------+
```

**Check:** *Can a customer find gardening products, search or filter by category/price, sort results, compare product cards, and open a product?* **Yes.**

---

### 3.2 Wireframe 2 – Product Detail (`02 - Product Detail`)

**Supporting PNG:** [`docs/product-detail-wireframe.png`](./docs/product-detail-wireframe.png)

| Area | Elements Included |
| --- | --- |
| **Header** | Same navigation as Product List (`GreenHaven`, `Home`, `Products`, `Cart`, `Login`) |
| **Product image** | Large main image placeholder and smaller thumbnail placeholders below/beside it |
| **Product information** | Product name, rating/reviews *(Stretch — clearly labelled optional)*, price, and concise description |
| **Options** | Available stock indicator (e.g., `In Stock: 14 left`), quantity selector (`-  1  +`), and pot size/variant selector where relevant |
| **Actions** | Primary `Add to Cart` button and `Wishlist` button *(Stretch — clearly labelled optional)* |
| **Extra details** | Delivery information, return information, and key specifications (e.g., sunlight, watering schedule, pot diameter, soil/material type) |

```text
+--------------------------------------------------------------------------------+
| [LOGO] GreenHaven          Home   Products   Cart (2)   Login                  |
+--------------------------------------------------------------------------------+
|  Home / Indoor Plants / Monstera Deliciosa                                     |
|                                                                                |
|  +-------------------------------+    Monstera Deliciosa                       |
|  |                               |    ★★★★☆ (24 reviews) [Optional - Stretch] |
|  |     [ Large Image             |    ₹699                                     |
|  |       Placeholder ]           |    Lush indoor foliage plant ideal for      |
|  |                               |    bright indirect light and home corners.  |
|  |                               |                                             |
|  +-------------------------------+    Availability: In Stock (14 available)    |
|  [Thumb 1] [Thumb 2] [Thumb 3]        Size/Variant: [6" Pot] [8" Pot] [10"]    |
|                                       Quantity:     [ - ]  1  [ + ]            |
|                                                                                |
|                                       [       Add to Cart       ]              |
|                                       [ ♡ Wishlist (Optional - Stretch) ]      |
|                                                                                |
|  ----------------------------------------------------------------------------  |
|  Delivery Info      | Return Info           | Key Specifications               |
|  Dispatches in 24h  | 7-day replacement for | Light: Bright indirect           |
|  Safe plant packing | damaged transit items | Water: Once a week               |
|                     |                       | Category: Indoor Plants          |
+--------------------------------------------------------------------------------+
|  Contact | Shipping & Returns | Plant Care FAQ | © 2026 GreenHaven             |
+--------------------------------------------------------------------------------+
```

**Check:** *Can the customer understand the product, check stock/specs, and choose a quantity before adding it to the cart?* **Yes.**

---

### 3.3 Wireframe 3 – Checkout (`03 - Checkout`)

**Supporting PNG:** [`docs/checkout-wireframe.png`](./docs/checkout-wireframe.png)

| Area | Elements Included |
| --- | --- |
| **Header** | GreenHaven navigation or simplified checkout header (`GreenHaven` logo + `Back to Cart`) |
| **Delivery address** | Full Name, Phone Number, Email, Street Address, City, State, and PIN Code inputs |
| **Payment** | Radio options for `Cash on Delivery (COD)`, `UPI`, and `Card` *(mock payment for the project — no real payment details processed)* |
| **Order summary** | Product names, quantities, line totals, subtotal, tax (GST), and grand total |
| **Final action** | Clear `Place Order` button |

```text
+--------------------------------------------------------------------------------+
| [LOGO] GreenHaven Checkout                              <- Back to Cart        |
+--------------------------------------------------------------------------------+
|  DELIVERY ADDRESS                         |  ORDER SUMMARY                     |
|  +-------------------------------------+  |  +------------------------------+  |
|  | Full Name:    [                   ] |  |  | Monstera Deliciosa x 1  ₹699 |  |
|  | Phone:        [                   ] |  |  | Terracotta Planter x 2  ₹698 |  |
|  | Email:        [                   ] |  |  | Organic Potting Mix x 1 ₹299 |  |
|  | Address:      [                   ] |  |  | ---------------------------- |  |
|  | City:         [                   ] |  |  | Subtotal:             ₹1,696 |  |
|  | State:        [                   ] |  |  | Tax (5% GST):            ₹85 |  |
|  | PIN Code:     [                   ] |  |  | ---------------------------- |  |
|  +-------------------------------------+  |  | Total:                ₹1,781 |  |
|                                           |  +------------------------------+  |
|  PAYMENT METHOD (Mock payment only)       |                                    |
|  +-------------------------------------+  |  +------------------------------+  |
|  | (•) Cash on Delivery (COD)          |  |  |        Place Order           |  |
|  | ( ) UPI (Simulated)                 |  |  +------------------------------+  |
|  | ( ) Credit / Debit Card (Simulated) |  |  Stock is re-checked and total is  |
|  +-------------------------------------+  |  re-calculated on the server.      |
+--------------------------------------------------------------------------------+
|  Contact | Shipping & Returns | Help | © 2026 GreenHaven                       |
+--------------------------------------------------------------------------------+
```

**Check:** *Can the customer enter a delivery address, select a mock payment method, review the total, and place an order?* **Yes.**

---

## 4. Mermaid ERD-lite (Five MVP Tables)

**Supporting PNG:** [`docs/greenhaven-erd.png`](./docs/greenhaven-erd.png)

> **Scope Rule:** This MVP ERD contains **exactly five tables**: `User`, `Product`, `CartItem`, `Order`, and `OrderItem`. `Wishlist` and `Review` are **intentionally excluded** because they are Stretch features outside the five-table MVP database design.

```mermaid
erDiagram
    User {
        int id PK
        string name
        string email
        string passwordHash
        string role
        datetime createdAt
    }

    Product {
        int id PK
        string name
        string slug
        string description
        float price
        int stock
        string category
        string imageUrl
        datetime createdAt
    }

    CartItem {
        int id PK
        int userId FK
        int productId FK
        int quantity
    }

    Order {
        int id PK
        int userId FK
        float total
        string status
        string address
        datetime createdAt
    }

    OrderItem {
        int id PK
        int orderId FK
        int productId FK
        int quantity
        float priceAtPurchase
    }

    User ||--o{ Order : "places"
    User ||--o{ CartItem : "has"
    Product ||--o{ CartItem : "appears in"
    Order ||--o{ OrderItem : "contains"
    Product ||--o{ OrderItem : "included in"
```

### 4.1 One-to-Many Relationships

| Parent Table | Child Table | Relationship | Meaning in Plain English |
| --- | --- | --- | --- |
| `User` | `Order` | One-to-many | One customer can place many GreenHaven orders over time. |
| `User` | `CartItem` | One-to-many | One customer can hold many items in their shopping cart. |
| `Product` | `CartItem` | One-to-many | One gardening product can appear in many different customers' carts. |
| `Order` | `OrderItem` | One-to-many | One order can contain many line items (e.g., a plant, a pot, and potting mix). |
| `Product` | `OrderItem` | One-to-many | One gardening product can be purchased across many separate orders. |

### 4.2 Simple Explanation of the Diagram

- **`User`** stores each registered customer or admin account. Passwords are saved only as a secure `passwordHash`, never as plain text.
- **`Product`** stores the gardening catalog (plants, tools, pots, soil, fertilizers, seeds). `slug` gives clean URLs (like `monstera-deliciosa`), `stock` prevents overselling, and `category` supports filtering.
- **`CartItem`** links a `User` to a `Product` with a chosen `quantity` before checkout.
- **`Order`** represents a completed checkout for a `User`, recording the final `total`, delivery `address`, order `status` (e.g., `PLACED`, `SHIPPED`, `DELIVERED`, `CANCELLED`), and timestamp. *(Note: when creating SQL tables later, `orders` is often used as the physical table name because `ORDER` is a reserved SQL keyword.)*
- **`OrderItem`** connects an `Order` to each purchased `Product` and its `quantity`. Per the confirmed `/grill-me` Decision #3, MVP Order History joins `OrderItem` to `Product.price` for simplicity (while `Order.total` stays saved on `Order`). The `priceAtPurchase` column remains in the five-table Week 2 ERD and can be enabled later for immutable item-level receipts.

### 4.3 Mermaid ERD Verification

- [x] Output begins with `erDiagram`.
- [x] All five required table names appear (`User`, `Product`, `CartItem`, `Order`, `OrderItem`).
- [x] Primary keys (`PK`) and foreign keys (`FK`) are marked accurately.
- [x] All five one-to-many relationships are shown.
- [x] `Wishlist` and `Review` are excluded from the MVP ERD.

---

## 5. REST API Plan

The React frontend communicates with the Express backend through REST API endpoints. In keeping with [`.agents/rules/GreenHaven.md`](./.agents/rules/GreenHaven.md), all incoming request bodies and query parameters will be validated with **Zod** and return clear `400 Bad Request` error messages when invalid.

> **Existing Task 1 Endpoint (Unchanged):** `GET /api/health` — Public health check confirming `{ status: "success", message: "GreenHaven API is running!" }`.

### 5.1 HTTP Methods Quick Reference

| HTTP Method | Purpose | GreenHaven Example |
| --- | --- | --- |
| `GET` | Read information | Get all gardening products or view order history |
| `POST` | Create or submit information | Register an account, add to cart, or place an order |
| `PATCH` | Update part of an existing record | Change the quantity of a `CartItem` or update product stock |
| `DELETE` | Remove a record | Remove a `CartItem` or delete a product (admin) |

### 5.2 Complete Endpoint Plan (16 Required Endpoints)

| Area | HTTP Method | Path | Login Needed | Request Body / Query Params | Response (Success) | Purpose / Notes |
| --- | --- | --- | --- | --- | --- | --- |
| **Auth** | `POST` | `/api/auth/register` | No | `{ name, email, password }` | `201 Created`: `{ user: { id, name, email, role, createdAt }, message }` (sets HTTP-only JWT cookie) | Create a new customer account (`role` always forced to `"customer"`; admin accounts are seeded via script/env only). Hash password before saving. Return `409` if email already exists. |
| **Auth** | `POST` | `/api/auth/login` | No | `{ email, password }` | `200 OK`: `{ user: { id, name, email, role }, message }` (sets HTTP-only JWT cookie) | Sign in an existing customer or admin. Return `401` on invalid credentials. |
| **Auth** | `POST` | `/api/auth/logout` | Yes | None | `200 OK`: `{ message: "Signed out successfully" }` | Clear HTTP-only JWT auth cookie to sign out. |
| **Auth** | `GET` | `/api/auth/me` | Yes | None | `200 OK`: `{ user: { id, name, email, role, createdAt } }` | Get the currently signed-in user (never return `passwordHash`). |
| **Products** | `GET` | `/api/products` | No | Query: `?search=&category=&minPrice=&maxPrice=&sort=&page=&limit=` | `200 OK`: `{ items: Product[], page, limit, totalItems, totalPages }` | List gardening products with search, category/price filtering, sorting, and pagination. |
| **Products** | `GET` | `/api/products/:id` | No | Path param: `id` | `200 OK`: `{ product: Product }` | Get details for one gardening product. Return `404` if not found. |
| **Products** | `POST` | `/api/products` | Yes (Admin) | `{ name, slug, description, price, stock, category, imageUrl }` | `201 Created`: `{ product: Product }` | Create a new product (admin only). Return `403` for non-admin users. |
| **Products** | `PATCH` | `/api/products/:id` | Yes (Admin) | Partial `{ name, slug, description, price, stock, category, imageUrl }` | `200 OK`: `{ product: Product }` | Update one or more fields of a product (admin only). |
| **Products** | `DELETE` | `/api/products/:id` | Yes (Admin) | Path param: `id` | `200 OK`: `{ message: "Product deleted" }` | Delete a product (admin only). Block hard deletion and return `409 Conflict` suggesting setting `stock = 0` if referenced by past `OrderItem` rows (Decision #6). |
| **Cart** | `GET` | `/api/cart` | Yes | None | `200 OK`: `{ items: [{ id, productId, name, price, imageUrl, stock, quantity, lineTotal }], subtotal, tax, shipping, total }` | View the signed-in customer's cart using live `Product.price` and `stock`, with server-calculated `5% GST` and free shipping (`shipping: 0`). |
| **Cart** | `POST` | `/api/cart` | Yes | `{ productId, quantity }` | `201 Created` (or `200 OK` if merged): `{ item: CartItem }` | Add a product to the cart (or increment quantity if already in cart). Validate `quantity >= 1` and `<= stock`. |
| **Cart** | `PATCH` | `/api/cart/:id` | Yes | `{ quantity }` | `200 OK`: `{ item: CartItem }` | Change cart item quantity. Verify the item belongs to the signed-in user and `quantity <= stock`. |
| **Cart** | `DELETE` | `/api/cart/:id` | Yes | Path param: `id` | `200 OK`: `{ message: "Item removed from cart" }` | Remove one item from the signed-in user's cart. |
| **Orders** | `POST` | `/api/orders` | Yes | `{ address: { name, phone, email, street, city, state, pinCode }, paymentMethod: "COD" \| "UPI" \| "CARD" }` | `201 Created`: `{ order: { id, status, total, address, items: OrderItem[], createdAt } }` | Place an order from the user's cart inside a database transaction: conditionally decrement `Product.stock` (`WHERE id = ? AND stock >= qty`, return `409` if insufficient), compute `subtotal`, `5% GST`, free shipping, and `total` server-side from live `Product.price`, store `Order` + `OrderItem` rows, and clear `CartItem` rows. Payment is mocked (no card/CVV/UPI PIN stored). |
| **Orders** | `GET` | `/api/orders` | Yes | Optional query: `?page=&limit=` | `200 OK`: `{ orders: OrderSummary[] }` | View the signed-in customer's order history (newest first). Per `/grill-me` Decision #3, item display prices join `OrderItem` to `Product.price` in MVP (`Order.total` remains stored on `Order`). |
| **Orders** | `GET` | `/api/orders/:id` | Yes | Path param: `id` | `200 OK`: `{ order: { ...order, items: OrderItem[] } }` | View one order (joining `OrderItem` to `Product.price` for MVP item price display). Enforce ownership (owner or admin only; return `403` otherwise). |

### 5.3 Common Error Responses

| Status Code | Meaning | When Used |
| --- | --- | --- |
| `400 Bad Request` | Invalid input | Missing/invalid fields caught by Zod validation (e.g., negative quantity, invalid PIN code). |
| `401 Unauthorized` | Not logged in | Accessing `/api/cart`, `/api/orders`, or `/api/auth/me` without valid authentication. |
| `403 Forbidden` | Not allowed | Customer trying admin product endpoints or reading another user's order. |
| `404 Not Found` | Missing resource | Unknown product ID, cart item ID, or order ID. |
| `409 Conflict` | Business conflict | Duplicate email on registration or insufficient stock during checkout. |

---

## 6. MVP vs Stretch Scope

To keep the project achievable within a single semester, essential store functionality is classified as **MVP** (must work first) and optional enhancements are classified as **Stretch** (only attempted after MVP is complete and tested).

| Priority | MVP (Must Build First) | Stretch (Optional Later Enhancements) |
| --- | --- | --- |
| **Catalog** | Product List with search, category/price filter, sort & pagination; Product Detail page with specs & stock | Wishlist (save favourite plants) |
| **Trust & Discovery** | Clear categories (indoor plants, outdoor plants, seeds, tools, pots, soil, fertilizers) and key care specs | Product reviews & star ratings |
| **Auth** | Customer Register, Login, Logout, and `/api/auth/me` session check | Social login / password reset emails |
| **Cart** | Database-backed cart for logged-in customers (add, update quantity, remove) | Guest-to-user cart merge after login |
| **Checkout & Orders** | Checkout form (address + mock COD/UPI/Card payment), atomic stock check & decrement, Order History & Order Detail | Real payment gateway integration, invoices/PDF receipts |
| **Visuals & Media** | Clean product images via `imageUrl` and responsive gardening-themed UI | 3D plant/pot viewer & admin product image upload |
| **Deployment & Analytics** | Local full-stack demo with GitHub source & documentation | Cloud deployment, extra admin sales statistics, and plant care guide |

---

## 7. Decisions and Risks (`/plan` & `/grill-me` Review)

Below are the 8 key design challenge questions completed during the interactive `/grill-me` review, with every final GreenHaven decision confirmed.

| # | Hard Question | Risk if Ignored | Confirmed Decision for GreenHaven MVP | Status |
| --- | --- | --- | --- | --- |
| 1 | **What if two customers buy the last plant at the same time?** | Stock becomes negative (`-1`), overselling a product GreenHaven doesn't have. | Wrap `POST /api/orders` in a **database transaction** with a conditional stock decrement (`WHERE id = ? AND stock >= qty`). If affected rows = `0`, roll back and return `409 Conflict` with a clear message. | Confirmed |
| 2 | **What if a product's price changes after a customer adds it to their cart?** | Customer sees an outdated price or pays a spoofed price from the browser. | Always fetch live `Product.price` from the database in `GET /api/cart` and `POST /api/orders`. **Never trust prices or totals sent from the frontend.** | Confirmed |
| 3 | **What if a product's price changes after an order is already placed?** | Past item-level receipt lines may drift from what the customer originally paid. | **Always join `OrderItem` to `Product.price`** when viewing Order History for MVP simplicity, while keeping `Order.total` stored on the `Order` row. *(Accepted tradeoff: historical item unit prices will reflect current catalog prices. `OrderItem.priceAtPurchase` remains in the five-table Week 2 ERD and can be used for immutable per-item receipts in a future update.)* | Confirmed |
| 4 | **Should guests be allowed to use the cart?** | Guest cart sync adds complexity, auth bugs, and extra semester work. | **Login-required database cart (MVP):** guests can browse Home, Product List, and Product Detail freely, and must sign in to add to cart or check out. Guest cart merge stays in Stretch. | Confirmed |
| 5 | **What is too big to finish in one semester?** | Trying to build everything leaves core checkout broken or unfinished. | Strictly lock MVP to the **7 pages, 5 tables, and 16 core endpoints**. Defer **Wishlist, Reviews, 3D viewer, image upload, real payments, and cloud analytics** to Stretch. | Confirmed |
| 6 | **What if an admin tries to delete a product that appears in old orders?** | Deleting the row breaks foreign keys or erases past customer receipts. | **Block hard deletion** when `OrderItem` rows reference the product (return `409 Conflict` suggesting setting `stock = 0` instead). | Confirmed |
| 7 | **How should login sessions and mock payments be handled safely?** | Exposing tokens to XSS, collecting real card details, or leaking secrets into Git. | Store **JWT in an HTTP-only cookie**. Treat `COD`, `UPI`, and `CARD` strictly as **simulated mock payment methods** — never store card numbers, CVV, or UPI PINs. Keep secrets (DB URL, JWT secret) in `.env` and out of Git. | Confirmed |
| 8 | **How do we manage validation, admin accounts, and checkout totals?** | Invalid quantities, public admin escalation, or inconsistent tax/shipping totals. | Enforce **Zod validation** on all routes (per `.agents/rules/GreenHaven.md`), **seed admin accounts via script/env** (never via public `/api/auth/register`), and calculate **5% GST + free shipping** on the server. | Confirmed |

> **All 8 `/grill-me` decisions are confirmed.** Any future UI copy (such as the sample delivery note in `docs/product-detail-wireframe.png`) should reflect **free shipping** for MVP checkout consistency.

---

## 8. Supporting Evidence (`docs/`) & Final Submission Checklist

### 8.1 Optional Supporting Images in `docs/`

These PNG files provide visual evidence alongside the Mermaid source and Markdown tables in `plan.md` (they do **not** replace the Mermaid code in this file):

| File | Description |
| --- | --- |
| [`docs/product-list-wireframe.png`](./docs/product-list-wireframe.png) | Low-fidelity desktop wireframe (1280×800) for GreenHaven Product List |
| [`docs/product-detail-wireframe.png`](./docs/product-detail-wireframe.png) | Low-fidelity desktop wireframe (1280×800) for GreenHaven Product Detail |
| [`docs/checkout-wireframe.png`](./docs/checkout-wireframe.png) | Low-fidelity desktop wireframe (1280×800) for GreenHaven Checkout |
| [`docs/greenhaven-erd.png`](./docs/greenhaven-erd.png) | Five-table GreenHaven MVP ERD diagram export |
| [`docs/greenhaven-user-flow.png`](./docs/greenhaven-user-flow.png) | GreenHaven seven-page customer user flow diagram |

### 8.2 Task 2 Submission Checklist

- [x] Seven GreenHaven pages listed
- [x] Five UI types understood and mapped to GreenHaven
- [x] Product List wireframe created (table + ASCII + supporting PNG)
- [x] Product Detail wireframe created (table + ASCII + supporting PNG)
- [x] Checkout wireframe created (table + ASCII + supporting PNG)
- [x] Five-table Mermaid ERD created (`User`, `Product`, `CartItem`, `Order`, `OrderItem`)
- [x] All five one-to-many relationships shown and explained
- [x] Wishlist and Review excluded from MVP ERD
- [x] REST API plan completed for auth, products, cart, and orders (16 endpoints)
- [x] `/plan` reviewed (this complete `plan.md` document)
- [x] `/grill-me` completed and decisions recorded (all 8 confirmed in Section 7)
- [x] MVP and Stretch features identified
- [x] `plan.md` saved in repository root
- [ ] `plan.md` (and optional `docs/` PNGs) committed and pushed to GitHub *(reminder: never commit `.env`, passwords, or API keys)*

### 8.3 Reminder for GitHub Submission

When you are ready to submit (after pasting your optional Figma share link in Section 3):

```bash
git status
git add plan.md docs/
git commit -m "Week 2: complete GreenHaven planning"
git push origin main
```

> **Security check:** Never commit `.env`, passwords, API keys, or secrets. Keep `.env.example` for documenting variable names only.
