# Retail Shopping System

A staff desktop application for a retail store, built in C# with Windows Forms and a SQL Server database. Cashiers register customers and process purchases; managers and admins follow inventory and sales.

![Retail Shopping System](screenshot1.png)

## Features

- Customer registration with full CRUD and field validation (phone, email)
- Product search by category, name and price range
- Purchases for registered and walk-in customers, with taxable and zero-rated products
- Login with three roles (Admin, Manager, Cashier) and menus shown by role
- Audit trail of the user who processed each order
- Inventory and sales reports with bar charts
- SQL Server database with 7 tables

## Technologies

C#, .NET 10, Windows Forms, SQL Server, Visual Studio

## How to run

1. Open `RetailShoppingdb.sql` in SQL Server Management Studio and run it. It creates the `RetailShoppingdb` database with demo data (Windows authentication on `localhost`).
2. Open `RetailShoppingFormProject.slnx` in Visual Studio (a version that supports .NET 10).
3. Press F5 to build and run.

## Demo accounts

| Username | Password | Role |
| --- | --- | --- |
| admin | Admin123 | Admin |
| manager | Manager123 | Manager |
| cashier | Cashier123 | Cashier |

## Author

Luis-Gerardo Molina, solo project, Vanier College (Software Development AEC), 2026
