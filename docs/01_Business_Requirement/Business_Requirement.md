# Business Requirement

## 1. Project Overview

| Item | Value |
|------|------|
| Project Name | nopCommerce QA Automation Project |
| Application Name | nopCommerce Demo Store |
| Domain | E-Commerce |
| Application Type | Web Application |
| Target Users | Guest Users, Registered Customers |
Testing Approach | Manual Testing, UI Automation, API Testing, Performance Testing
| Purpose | Build a complete QA portfolio project covering requirement analysis, manual testing, automation testing, performance testing, and CI/CD. |

## 2. System Overview

The nopCommerce Demo Store is a web-based e-commerce application that allows customers to browse products, search for items, register an account, log in, manage their shopping cart, maintain a wishlist, and complete the checkout process.
The system also provides customer account management features such as updating personal information, changing passwords, viewing order history, and managing addresses.
For this portfolio project, the primary testing scope focuses on the customer-facing features of the application.

## 3. Actors

| Actor | Responsibilities | In Scope |
|--------|-------------|----------|
| Guest User | A visitor who accesses the website without logging in. Guests can browse products, search for items, register an account, and log in. | ✅ |
| Registered Customer | A customer who has successfully registered and logged in. Customers can manage their accounts, add products to the cart, place orders, and view order history. | ✅ |
| Administrator | An administrator who manages products, categories, customers, orders, and system configuration through the administration portal. | ❌ |


## 4. Business Modules

| Module | Description | In Scope |
|---------|-------------|----------|
| Authentication | User registration, login, logout, and password recovery. | ✅ |
| Catalog | Browse the home page, categories, manufacturers, product lists, and product details. | ✅ |
| Search | Search products using keywords, auto-suggestion, and search results. | ✅ |
| Shopping | Manage wishlist, shopping cart, discount codes, and complete the checkout process. | ✅ |
| Customer Account | Manage personal information, addresses, passwords, and order history. | ✅ |
| Marketing | Subscribe to newsletters and receive promotional information. | ✅ |
| Information | Contact Us, News, Blog, and other informational pages. | ✅ |


## 5. In Scope

The following features are included in the testing scope:

- User Registration
- User Login
- Forgot Password
- Product Search
- Product Browsing
- Product Details
- Shopping Cart
- Wishlist
- Checkout
- My Account
- Newsletter Subscription
- Contact Us



## 6. Out of Scope

The following features are excluded from this project:

- Administration Portal
- Product Management
- Order Management
- Customer Management
- Store Configuration
- Third-party integrations