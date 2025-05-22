This document describes the overall system design of the POS Website (Point of Sale System) project.

---

## 1. General Architecture

The project uses the **MVC (Model-View-Controller)** architecture, which separates the application logic into three main components:
- **Model**: Handles data logic and database interaction.
- **View**: Contains the user interface (HTML, CSS, JS, Tailwind).
- **Controller**: Processes user requests, interacts with models, and returns data to views.

---

## 2. Main Folder Structure

- `app/`
  - `Controllers/` : Controllers for each main feature (Auth, POS, Product, Report, User, etc).
  - `Models/` : Models for database interaction (e.g., Product, User, Transaction).
  - `Views/` : View User Interfaces (UI) for each application page.
  - `Core/` : Core classes such as base controller, router, etc.
  - `Config/` : Application configuration (database, environment, etc).
  - `Middleware/` : Request handling before reaching controllers (e.g., authentication).
  - `Models/` : Design Model Query
- `public/` : Publicly accessible files, such as index.php (entry point), assets (images, JS, CSS), and uploads.
- `database/` : Database schema and migration files.
- `vendor/` : PHP dependencies installed via Composer.
- `node_modules/` : Frontend dependencies installed via npm.

---

## 3. System Workflow

### a. User Request
- The user accesses the application via a browser (`View/` HTTP request to `index.php` in the `home/` folder. auto redirect to `index.php` with `dashboard/` when the user has been logged in on the website-kasir).

### b. Routing
- The request is passed to the router (usually in `app/Core/`), which determines the appropriate controller and method based on the URL.

### c. Controller
- The controller receives the request, processes business logic, and interacts with models to fetch/store data.

### d. Model
- The model performs database queries (CRUD: Create, Read, Update, Delete) and returns data to the controller.

### e. View
- The controller sends data to the view, which renders HTML to be displayed to the user.

---

## 4. Main Features & Modules

- **Authentication & Authorization**: Users must log in, and access rights are managed by roles (admin, cashier, etc).
- **POS (Point of Sale)**: Main module for sales transactions, product input, total calculation, receipt printing, etc.
- **Product Management**: CRUD for products, categories, and stock.
- **User Management**: CRUD for users, role/access management.
- **Report**: Daily/monthly sales reports, export to Excel.
- **Audit Trail**: Logs important activities (login, transactions, data changes).
- **Settings**: Application settings (store, tax, etc).

---

## 5. Database Design (General Overview)

Main tables typically include:
- `users` : User data, roles, password hashes.
- `products` : Product data, prices, stock.
- `orders` : Sales transaction data.
- `order_item` : Item details for each transaction.
- `audit_logs` : Important activity logs.
- `stock_mutations` : item status.
- `store_settings` : Application configuration.

---

## 6. Security

- **Session & Auth**: Uses sessions for user authentication.
- **Input Validation**: Validates all form inputs.
- **Role-based Access Control**: Access rights based on user roles.
- **Audit Trail**: Logs important activities for security and tracking.

---

## 7. Frontend & Asset Management

- Uses Node.js & npm to manage frontend assets (JS, CSS, possibly Tailwind).
- Build assets with `npm run build` for production.

---

## 8. Deployment

- Can be run locally (PHP built-in server) or hosted on Apache/Nginx.
- Environment configuration via `.env` file.

---

**Summary:**
This system is designed with a modular approach that supports scalability and ease of maintenance. Each feature is organized based on the role of the feature, through controllers and models, and implements view components for presenting data with a structured readable structure. This architecture simplifies the process of adding new features, fixing bugs, and maintaining the system on an ongoing basis to make it easier for you to develop the website based on the company's needs.
