# Badminton Shop

---

A simulated e-commerce web app for badminton equipment focusing on relational database architecture.

# Set up

---

## Clone the Repository

Clone the project on Ubuntu and navigate to the project directory.

```bash
git clone https://github.com/svre-fm/badminton_shop.git
cd badminton_shop
```

## Create the Environment File

Copy `.env.example` to `.env`.

```bash
cp .env.example .env
```

## Install PHP Dependencies

Install the required PHP packages using Composer.

```bash
docker run --rm -u "$(id -u):$(id -g)" \
  -v "$(pwd):/var/www/html" -w /var/www/html \
  laravelsail/php84-composer:latest composer install --ignore-platform-reqs
```

## Start Docker Containers

Start the application and MySQL containers in detached mode.

```bash
./vendor/bin/sail up -d
```

## Generate the Application Key

Generate the Laravel application key.

```bash
./vendor/bin/sail artisan key:generate
```

## Install and Build Frontend Assets

Install the frontend dependencies, build the assets, and start the development server.

```bash
./vendor/bin/sail npm install
./vendor/bin/sail npm run build
./vendor/bin/sail npm run dev
```

## Set Up the Database

Run the database reset command to create and initialize the database tables.

```bash
./vendor/bin/sail artisan npm run db:reset
```