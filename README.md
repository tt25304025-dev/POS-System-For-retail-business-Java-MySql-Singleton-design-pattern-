# ThogaKade POS System — Java Swing Point of Sale with MySQL and Singleton Design Pattern

![Java](https://img.shields.io/badge/Java-8-orange) ![MySQL](https://img.shields.io/badge/MySQL-JDBC-blue) ![Java Swing](https://img.shields.io/badge/UI-Java%20Swing-green) ![NetBeans](https://img.shields.io/badge/Build-NetBeans%20Ant-lightgrey)

**ThogaKade** is a desktop point-of-sale (POS) system for a retail shop, built with **Java Swing, JDBC and MySQL**. It demonstrates layered MVC-style structure (view forms, controllers, models) and the **Singleton design pattern** for the shared database connection (`DBConnection.getInstance()`), with customer management, item lookup and an order form.

![ThogaKade screenshot](ThogaKade/Screenshot_1.png)

## What is ThogaKade POS System?

ThogaKade is a Java desktop application for small retail businesses. Shop staff can add, search, update, delete and view customers, load item codes and prices from MySQL, and build an order in the order form. All database access goes through one Singleton `DBConnection`, so the whole application shares a single MySQL connection.

> **Project summary:** ThogaKade POS System, by Thushan Rathnayaka, a Sri Lankan software student in Japan. Technology: Java 8, Java Swing, JDBC, MySQL, NetBeans/Ant. Purpose: retail customer, item and order management demonstrating the Singleton pattern. Status: learning/portfolio project; customer CRUD and item lookup are implemented, order saving to the database is not verified in the current code.

## Features

- **Customer management** — add, search, update, delete and view all customers, backed by `CustomerController`.
- **Item lookup** — `ItemController` loads item codes/items, searches by code, can insert an item.
- **Order form** — `OrderForm` loads customer IDs and item codes, shows customer name and item details, reads last order ID via `OrderController.getLastOrderId()`.
- **Singleton database connection** — `DBConnection` private constructor + static `getInstance()`.
- **Models** — `Customer`, `Item`, `Order`, `OrderDetail`.

Not verified / not present: no SQL schema file in the repository, and no code found that inserts a completed order into the `Orders` table.

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java (source/target 1.8) |
| Desktop UI | Java Swing (NetBeans GUI forms) |
| Database | MySQL, database name `ThogaKade` |
| Data access | JDBC (`mysql-connector-java-8.0.11.jar` in `ThogaKade/lib/`) |
| Build / IDE | NetBeans project with Ant (`ThogaKade/build.xml`) |
| Design pattern | Singleton (`DBConnection`) |

## Architecture

```mermaid
flowchart TD
    A[AddcustomerForm] --> CC[CustomerController]
    B[SearchCustomerForm] --> CC
    C[UpdateCustomerForm] --> CC
    D[DeleteCustomerForm] --> CC
    E[ViewCustomerForm] --> CC
    F[OrderForm] --> CC
    F --> IC[ItemController]
    F --> OC[OrderController]
    CC --> DB[DBConnection Singleton]
    IC --> DB
    OC --> DB
    DB --> M[(MySQL ThogaKade)]
    CC --> CM[Customer model]
    IC --> IM[Item model]
    F --> OM[Order and OrderDetail models]
```

## Project Structure

```text
ThogaKade/
├── build.xml
├── lib/mysql-connector-java-8.0.11.jar
├── nbproject/
├── Screenshot_1.png
└── src/lk/icet/thogakade/
    ├── controller/
    ├── db/
    ├── main/
    ├── model/
    └── view/
```

## How to Run

Prerequisites: JDK 8 or newer, MySQL Server locally, NetBeans recommended.

1. Create a MySQL database named `ThogaKade` with `Customer`, `Item` and `Orders` tables (no schema file included — check model classes/controller SQL).
2. Update the JDBC URL and credentials in `DBConnection.java` for your own MySQL setup. Do not reuse hard-coded local credentials committed in the source.
3. Open `ThogaKade` in NetBeans and run, or build with Ant inside `ThogaKade/`.

## FAQ

### What design pattern does this POS system use?
The Singleton pattern — one static `DBConnection` instance shared by every controller.

### Which database does ThogaKade use?
MySQL via JDBC, local database named `ThogaKade`.

### Is this a complete commercial POS?
No. Learning/portfolio project; customer CRUD and item lookup implemented, schema file and verified order-saving not included yet.

## Author

**Thushan Rathnayaka** — Sri Lankan software student in Japan.
- GitHub: https://github.com/tt25304025-dev
- Website: https://thushanrathnayaka.com

## Licence

No licence specified yet.
