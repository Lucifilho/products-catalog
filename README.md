# Products Catalog

A beginner-friendly PHP 8.3 CRUD example with basic authentication, built with SQLite, Apache2, and Tailwind CSS. Perfect for learning how to manage products (create, read, update, delete) while keeping access behind a simple login.

## Project Overview
- Simple products catalog with CRUD operations and a basic login flow.
- Uses PHP 8.3 with SQLite for quick, file-based storage and Apache2 for serving pages.
- Tailwind CSS powers the styling so you can focus on PHP logic.

## Features
- Create, read, update, and delete products.
- Basic authentication (login/logout) to protect product management pages.
- Tailwind-based styling for quick, consistent UI.
- Lightweight SQLite database—no server install required.

## Requirements
- PHP 8.3+
- SQLite (bundled with most PHP installs)
- Apache2 (or any web server that can run PHP)
- Modern web browser
- Windows users: run via WSL or your preferred PHP/Apache setup.
- Linux users: typical web root at `/var/www/html`.

## Installation
1) Clone the repository
```bash
git clone https://github.com/Lucifilho/products-catalog.git
cd products-catalog
```

2) Move the project into your web server directory (examples)
- Linux (Apache default): `/var/www/html`
- Windows: use WSL path (e.g., `\\wsl$\Ubuntu\var\www\html`) or your local Apache/PHP directory.

3) Create the database tables
```bash
cd catalog/database
php create_tables.php
```

4) Create the default admin user (username: `admin`, password: `123`)
```bash
php create_user.php
```

5) Start Apache (if not already running) and open the app
- URL (local): `http://localhost/catalog/auth/login.php`
- WSL: use your WSL IP if accessing from Windows.

## Usage
- Log in with the default admin credentials (`admin` / `123`).
- Add new products with name, description, and price.
- Edit or delete existing products from the list view.
- View the catalog to confirm changes.

## Project Structure
```
catalog/
	auth/
		check.php
		login.php
		logout.php
	config/
		connection.php
	database/
		create_tables.php
		create_user.php
	products/
		create.php
		list.php
	uploads/
index.php
README.md
```

## Notes
- Educational sample only; passwords are stored in plain text—do not use as-is in production.
- Add environment-specific hardening (password hashing, HTTPS, input validation) before any real deployment.
- Screenshots: add your own captures here (e.g., login page, product list, create form).

## License
Open-source and intended for educational use.
