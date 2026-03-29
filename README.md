# Cafe Management System

ASP.NET Core MVC web application for managing cafe menus, customer orders, payments, and revenue reports with role-based access for Admin and Staff.

## Features

### Authentication
- User login system for Admin and Staff
- Session-based authentication to control system access

### Menu Management
- View drink menu available in the system
- Organize drinks by drink categories

### Drink Category Management (Admin)
- Add new drink categories
- Update drink category information
- Delete drink categories
- Manage category structure for menu display

### Drink Management (Admin)
- Add new drinks to the menu
- Edit drink details such as name, price, and category
- Remove drinks from the menu
- Manage available drinks in the system

### Cart Management (Staff)
- Add drinks to the cart
- Update drink quantity
- Remove items from the cart
- Manage current customer order

### Checkout System
- Process customer orders
- Calculate total payment
- Generate order summary before payment

### Payment Methods
System supports multiple payment methods:
- Cash on Delivery (COD)
- MoMo E-Wallet
- VNPay Payment Gateway

### Revenue Report (Admin)
- View revenue reports
- Monitor sales performance
- Track system income

### User Management (Admin)
- View user accounts
- Manage staff accounts
- Control system access roles

### Role-Based Access
- **Admin**
  - Manage drink categories
  - Manage drinks
  - Manage users
  - View revenue reports

- **Staff**
  - View menu
  - Manage cart
  - Checkout orders
  - Process payments
 
## Tech Stack

- ASP.NET Core MVC
- C#
- Entity Framework Core
- MySQL
- Bootstrap
- JavaScript
