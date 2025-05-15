Website Kasir is a web-based cashier system developed using PHP, designed to help small and medium-sized businesses manage transactions, track inventory, and generate sales reports efficiently role admin and cashier.

---

## 1. Main Features

- **Product & Stock Management**: Add, edit, delete products, and manage inventory.
- **Sales Transactions (POS)**: Process sales transactions with automatic recording.
- **User Management**: Access rights and authentication for admin, cashier, and other users.
- **Sales Reports**: Daily, monthly reports, and data export (including to Excel).
- **Audit Trail**: Logging of important activities for security and tracking.
- **System Settings**: Configure the application according to store needs.

---

## 2. System Requirements

- PHP 7.4 or higher
- MySQL 5.7 or higher
- Composer
- Node.js & npm

---

## 3. Installation Guide

### a. Clone the Repository

```bash
htdocs
git clone https://github.com/yusrabudiman/website-kasir.git
cd website-kasir
```

### b. Install PHP Dependencies

```bash
composer install
```

### c. Install JavaScript Dependencies

```bash
npm install
```

### d. Set Up the Database

1. Create a new database, e.g., `pos_db`
2. Import the database schema:
   ```bash
   mysql -u root -p pos_db < database/schema.sql
   ```

### e. Configure the Environment

1. Copy the `.env.example` file to `.env`
2. Edit the `.env` file and adjust your database credentials

### f. Run the Application

- For development:
  ```bash
  php -S localhost:8000
  ```
- For production: Configure your Apache/Nginx virtual host to the project root

---

## 4. Development & Frontend Build

- For development assets:
  ```bash
  npm run dev
  ```
- For production:
  ```bash
  npm run build
  ```

---

## 5. Troubleshooting

- If you encounter a "Class not found" error:
  ```bash
  composer dump-autoload
  ```
- If you have permission issues:
  ```bash
  chmod -R 755 vendor
  ```
- If you have issues with node_modules:
  ```bash
  rm -rf node_modules
  npm install
  ```

---

## 6. Final Product

After installation, you will have a web-based POS application ready to use for:
- Managing products and inventory
- Processing sales transactions
- Viewing and exporting sales reports
- Managing users and access rights
- Tracking important system activities 