## DriveEase: Vehicle Rental Management System

DriveEase is a web-based vehicle rental management system built with Laravel 13 and MySQL. It handles vehicles, customer reservations, rentals, payments, and reports in one database.

Live site: https://driveease-production-853fd754.up.railway.app
Course: IT-ELECTIVE1: Web Programming, Group 2
Instructor: Mr. Joie L. Velasco

## Team

Member   Name   Role
1   Christian Jay Burlas   Project Manager, System Analyst
2   John Christian P. Lopez   Backend Developer, Database Designer
3   Mike Amamag Lindayao   Frontend Developer, UI Designer
4   Ashley Missy Paran   Software Tester, Documentation Specialist

## Features

Login, registration, and password management
Three roles: administrator, staff, and customer (user), each with restricted pages
Dashboard with fleet and rental summaries
Vehicle management with photos (add, view, edit, delete, search, filter)
Customer profiles and driver license images
Reservations: booking with dates and pick-up location, approve or reject
Rentals: pick-up and return records
Payments with outstanding balance
Printable reports

## Technology Stack

PHP 8.3 and Laravel 13 (MVC, routing, Eloquent ORM, authentication, validation)
MySQL database
Blade templates, with Vite for CSS and JavaScript
Composer and npm for dependencies
Laragon for local development
Railway for hosting the application and database
GitHub for source control
Selenium WebDriver and Pytest for automated testing

## Project Structure

Folder   Contents
app/   Controllers, models, and middleware
routes/   Web routes
resources/views/   Blade pages and layouts
resources/css, resources/js   Source styles and scripts built with Vite
public/   Public files, including vehicle photos through the storage link
database/   Migrations, seeders, and factories
config/   Application configuration

## Local Setup

1. Install Laragon, then start Apache and MySQL.
2. Create a database named driveease in phpMyAdmin.
3. Clone the repository or copy the project folder, then open a terminal in the project folder.
4. Run composer install.
5. Copy .env.example to .env, then run php artisan key:generate.
6. Set the database values in .env: DB_CONNECTION=mysql, DB_HOST=127.0.0.1, DB_PORT=3306, DB_DATABASE=driveease, DB_USERNAME, and DB_PASSWORD.
7. Import the database backup into the driveease database.
8. Run php artisan storage:link, then npm install, then npm run build.
9. Run php artisan serve and open http://127.0.0.1:8000/login.

## Deployment (Railway)

Build command: npm install && npm run build && php artisan storage:link
Start command: php artisan serve --host=0.0.0.0 --port=$PORT
The MySQL database runs as a Railway service in the same project.
Production uses APP_ENV=production and APP_DEBUG=false, and forces HTTPS.
A push to the main branch redeploys the site.

## Testing

Manual test cases cover login, registration, vehicles, reservations, rentals, payments, access control, and reports.
Automated tests use Selenium WebDriver with Pytest.

## Documentation

The full project documentation includes the proposal, user and administrator manuals, installation and configuration guide, technical documentation, test plan, and bug reports.

## License

This project was created for academic purposes at the University of Cebu South, Inc., College of Computer Studies.