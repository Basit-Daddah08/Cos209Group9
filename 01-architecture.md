# System Architecture — Member One

**Project:** BUSA Food Pre-Ordering System  
**Role:** Member One

---

## 1. Architectural Layer and Step

### Architectural Layers

I decided to use a **3-Layered Architecture** for our system:

1. **Presentation Layer (Frontend):** Responsive web app for mobile, tablet, and desktop, with two interfaces. The **Customer View** lets customers browse available BUSA menus, manage their cart, check out, and track orders, and the **Vendor Dashboard** does exactly as it sounds (mostly handling incoming orders). The app communicates with the backend through a REST API using JSON over HTTPS.
2. **Application or Business Logic Layer (Backend):** It routes requests, checks permissions, validates information, calculates prices, checks availability, manages order statuses, and sends notifications. Orders move from `Pending` to `Confirmed`, `Preparing`, and `Ready for Pickup`, or are `Rejected`.
3. **Data Layer:** The system stores users, vendors, menu items, carts, and orders in a relational database. An ORM or query layer manages access to the data, while transactions help keep customer and vendor dashboards up to date.

### Architectural Steps (Request and Response Lifecycle)

1. **Client Request:** A student selects available items and quantities, such as meshai with two sausages, reviews their cart, and places an order.
2. **Routing and Middleware:** The API router receives the request. Authentication middleware verifies the student's session and Babcock email. Validation middleware rejects incomplete or invalid orders.
3. **Business Logic:** The Order Service checks that items are still available, calculates the total price on the server, and sets the order status to `Pending`.
4. **Data Storage:** The order and its items are saved to the database in a single transaction.
5. **Vendor Action:** The vendor views the order on their protected dashboard and updates its status to `Confirmed`, `Preparing`, `Ready for Pickup`, or `Rejected`.
6. **Notification and Response:** When an order is `Confirmed`, `Ready for Pickup`, or `Rejected`, the Notification Service alerts the student.

---

## 2. Components of the Backend

1. **API Router:** Routes endpoints such as `/api/auth`, `/api/vendors`, `/api/menu`, `/api/cart`, `/api/orders`, and `/api/notifications`.
2. **Authentication and Authorization Service:** Handles Babcock email sign-up, login and logout, and role-based access control for separating students and staff from vendor administrators.
3. **Validation and Error-Handling Middleware:** Blocks invalid or incomplete orders before they reach the business logic.
4. **Menu and Vendor Management Service:** Shows customers only available items, including each item's name, image, description, price, and options. It lets vendors add, edit, and delete items, and change item availability.
5. **Cart and Pricing Service:** Adds and removes items, manages quantities, and automatically calculates order totals on the server.
6. **Order Management and Status Service:** Creates orders, shows incoming orders to vendors, enforces valid status changes, and keeps customer and vendor views synchronized.
7. **Notification Service:** Sends alerts when an order is `Confirmed`, `Ready for Pickup`, or `Rejected`.
8. **Data Access Layer:** Uses an ORM or repositories to run safe queries and transactions against the database.

---

## 3. Why We Chose the Technology

### Node.js and Express.js with JavaScript

- **Handles concurrent peak traffic:** Non-blocking, event-driven input and output handles simultaneous afternoon and evening BUSA crowds smoothly.
- **One language across the full stack:** Using JavaScript across the frontend and backend reduces the learning overhead for a student team and speeds up delivery of the minimum viable product.
- **Simple layered structure and mature security tools:** Express makes it straightforward to separate routes, middleware, controllers, and services.

### REST API using JSON over HTTPS

- REST is widely supported across phones, tablets, and desktop computers.

### Prisma or Sequelize ORM

- An ORM helps protect against SQL injection and makes database transactions clean and reliable.

### Why Not Alternatives?

- **Java Spring Boot:** It is too heavy for a small minimum viable product.
- **GraphQL:** It adds unnecessary complexity for straightforward menu, cart, and order operations.
