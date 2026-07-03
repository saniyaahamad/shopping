# Shopping Management System

A simple Node.js and MySQL project that demonstrates basic database connectivity and CRUD (Create, Read, Update, Delete) operations using SQL queries.

## Features

- Connect Node.js with MySQL
- Create a database
- Create tables
- Insert records
- Retrieve records
- Update records
- Delete records
- Execute SQL queries using Node.js

## Technologies Used

- Node.js
- MySQL
- mysql / mysql2 package
- JavaScript

## Project Structure

```
shopping/
│── node_modules/
│── dbshop.js
│── product.js
│── employee.js
│── customer.js
│── package.json
│── package-lock.json
```

## Installation

1. Clone the repository

```bash
git clone https://github.com/saniyaahamad/shopping.git
```

2. Navigate to the project folder

```bash
cd shopping
```

3. Install dependencies

```bash
npm install
```

4. Update the MySQL connection details in your JavaScript file.

```javascript
host: "localhost",
user: "root",
password: "your_password",
database: "shopping2"
```

5. Run the project

```bash
node dbshop.js
```

## SQL Operations Performed

- CREATE DATABASE
- CREATE TABLE
- INSERT INTO
- SELECT
- UPDATE
- DELETE

