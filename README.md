# 📚 Book Review Application (Laravel 11 + PHP 8.2)

A simple yet powerful **Book Review** web application built with **Laravel 11** and **PHP 8.2**, where users can browse books, read details, submit reviews, and filter books based on multiple criteria.

---

## 🚀 Features

-   **View Books** – Display list of all books with details.
-   **Submit Review** – Users can write reviews for any book.
-   **Search & Filter Options:**
    -   Search by **Book Name**
    -   Latest Books:
        -   Added in the **last month**
        -   Added in the **last 6 months**
    -   Highest Rated Books:
        -   In the **last month**
        -   In the **last 6 months**

---

## 🛠️ Tech Stack

-   **Backend:** Laravel 11 (PHP 8.2)
-   **Frontend:** Tailwind CSS
-   **Database:** MySQL
-   **JavaScript:** Alpine.js
-   **Authentication:** Laravel Breeze (or your chosen auth package)

---

## 📂 Project Structure

app/
├── Http/
│ ├── Controllers/
│ │ ├── BookController.php
│ │ ├── ReviewController.php
│ ├── Middleware/
├── Models/
│ ├── Book.php
│ ├── Review.php
database/
├── migrations/
├── seeders/
routes/
├── web.php
resources/
├── views/
│ ├── books/
│ ├── reviews/

---

## ⚡ Installation

```bash
# Clone the repository
git clone https://github.com/your-username/book-review-app.git

# Go into the project folder
cd book-review-app

# Install dependencies
composer install

# Copy .env file and set up database
cp .env.example .env

# Generate application key
php artisan key:generate

# Run migrations
php artisan migrate --seed

# Start the development server
php artisan serve
```
