# CookedLocal

A full stack local food marketplace web application developed as a university group project. The platform allows buyers to discover locally prepared dishes, sellers to register and manage listings, and administrators to review registrations, dishes and enquiries.

> **Academic project:** This repository contains a university project created for educational purposes. It is not production-ready and should not be used to process real personal, payment or food safety data without further security, legal and operational work.

## My Contribution

I acted as **team leader and primary developer**. My individual contribution included:

* Developing the complete backend logic in PHP
* Designing and implementing the relational MySQL database
* Programming the majority of the user interface
* Supporting integration of buyer, seller and administrator workflows

## Features

### Buyer Features

* Buyer registration and login
* Browse and search dish listings
* View dish details
* Update buyer profile information
* Checkout workflow

### Seller Features

* Seller registration
* Seller dashboard
* Upload and manage dish listings
* Update seller profile information
* Seller approval workflow

### Administrator Features

* Review seller registrations
* Approve or manage dish submissions
* View customer enquiries
* Manage registered users and listings

## Technologies Used

* PHP
* MySQL / MariaDB
* HTML
* CSS
* JavaScript
* XAMPP or a comparable Apache, PHP and MySQL local environment

## Project Structure

```text
cookedlocal/
├── index.html
├── login.html
├── login.php
├── buyer_reg.php
├── seller_reg.php
├── upload_dish.php
├── admin.html
├── database-schema.sql
├── README.md
└── .gitignore
```

## Running Locally

### Prerequisites

* PHP 8 or later
* MySQL or MariaDB
* Apache web server, or XAMPP for local development

### Setup

1. Place the project folder inside your local web-server directory, such as `htdocs` when using XAMPP.
2. Create a MySQL database called `cookedlocal`.
3. Import `database-schema.sql` into that database.
4. Review the database-connection settings in the PHP files and configure them for your local environment.
5. Start Apache and MySQL.
6. Open the project in a browser:

```text
http://localhost/cookedlocal/
```

## Security and Portfolio Notes

* Uploaded files and database records are excluded from this public repository because they may contain personal or sensitive information.
* The SQL file is schema-only and does not include user accounts, orders, addresses or other sample records.
* Do not commit real credentials, API keys or personal data.
* A production version would require stronger role based access control, centralised configuration, input validation, CSRF protection, secure file upload handling, logging and automated testing.

## What I Learned

* Building an end-to-end PHP and MySQL web application
* Designing and querying a relational database
* Developing buyer, seller and administrator workflows
* Integrating frontend interfaces with backend functionality
* Considering security and privacy risks in a marketplace application
* Leading and coordinating work within a software development team

## Author

Karanveer Singh
[LinkedIn](https://www.linkedin.com/in/karanveer-singh-malhi-750793311/)
