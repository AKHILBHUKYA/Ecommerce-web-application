# AI-Powered E-Commerce Platform

A full-stack e-commerce application built using Java, Spring Boot, MySQL and REST APIs, with AI-powered product assistance and an integrated payment flow.

The project focuses on implementing a practical e-commerce workflow including product browsing, cart management, real-time cart updates, checkout, payment processing and order handling.

## Features

* Product listing and product details
* Add products to cart
* Remove products from cart
* Increase or decrease cart quantity
* Real-time cart item count and total price updates
* Persistent cart data using MySQL
* Checkout workflow
* Payment integration
* Payment status handling
* Order confirmation after successful payment
* REST APIs for product, cart, checkout and order operations
* AI-powered product assistance
* Responsive user interface
* Backend validation and error handling

## Real-World Cart Functionality

The cart module is designed around a real-world shopping workflow.

When a user adds a product to the cart, the product and quantity are maintained through the application. Users can increase or decrease the quantity without recreating the cart.

Whenever the quantity changes, the cart item count and total price are updated accordingly. Cart information is also maintained in the database so that the application can work with persistent cart data.

This helped me understand how e-commerce applications handle cart state, quantity changes, database updates and communication between frontend and backend services.

## Checkout and Payment Flow

The application includes a complete checkout workflow connecting the cart, payment and order processes.

```text
User
  ↓
Browse Products
  ↓
Add to Cart
  ↓
Update Cart Quantity
  ↓
Checkout
  ↓
Payment
  ↓
Payment Status
  ↓
Order Confirmation
```

The payment flow is connected with the checkout process so that the application can handle payment responses and proceed with order confirmation based on the payment status.

## Backend

The backend is developed using Java and Spring Boot with a REST API based architecture.

### Backend Responsibilities

* Product and cart management
* Cart quantity updates
* Checkout and order processing
* Payment integration
* Payment request and response handling
* Payment status handling
* Database communication
* REST API development
* Request validation
* Exception handling

## REST APIs

The application uses REST APIs for communication between the frontend and backend.

The APIs handle operations such as:

* Fetching products
* Managing cart items
* Updating product quantities
* Checkout operations
* Payment processing
* Order-related operations

## Database

MySQL is used for persistent data storage.

The database is used to maintain application data such as:

* Products
* Cart items
* Quantities
* Prices
* Orders
* Payment-related information
* User-related information

The Spring Boot backend communicates with MySQL to store and retrieve application data.

## AI Integration

AI functionality is integrated into the application to provide product-related assistance and improve the shopping experience.

The AI component processes user requests and provides product assistance, making product discovery more interactive than a traditional e-commerce interface.

## Technology Stack

* Java
* Spring Boot
* REST APIs
* MySQL
* HTML
* CSS
* JavaScript
* AI API
* Maven
* Git

## Application Architecture

```text
                    User
                      ↓
                Web Interface
                      ↓
                  REST APIs
                      ↓
              Spring Boot Backend
                ↙      ↓       ↘
             MySQL   Payment    AI API
                       ↓
                    Orders
```

## Project Workflow

```text
Product Browsing
       ↓
   Add to Cart
       ↓
 Cart Management
       ↓
    Checkout
       ↓
    Payment
       ↓
 Payment Status
       ↓
 Order Processing
       ↓
Order Confirmation
```

## What I Learned

Through this project, I gained practical experience in:

* Developing REST APIs using Spring Boot
* Building backend functionality for an e-commerce application
* Connecting a Java backend with MySQL
* Implementing CRUD operations
* Managing cart state and quantity updates
* Handling frontend and backend communication
* Integrating payment functionality
* Handling payment responses and order flow
* Integrating an external AI API
* Debugging API and database issues
* Understanding real-world e-commerce workflows

## Project Structure

```text
src/
├── main/
│   ├── java/
│   │   └── ...
│   └── resources/
│       └── application.properties
├── pom.xml
└── README.md
```

## Getting Started

### Prerequisites

Make sure the following are installed:

* Java 17 or later
* Maven
* MySQL
* Git

### Setup

1. Clone the repository.

2. Create a MySQL database for the application.

3. Update the database configuration in:

```text
src/main/resources/application.properties
```

4. Configure the required AI and payment credentials.

5. Build the project:

```bash
mvn clean install
```

6. Run the Spring Boot application:

```bash
mvn spring-boot:run
```

7. Open the frontend application and use the e-commerce workflow.

## Future Improvements

* User authentication and authorization
* Advanced product search and filtering
* Order tracking
* Inventory management
* Improved AI-based product recommendations
* Automated unit and integration testing
* Enhanced payment security and monitoring

## Author

**Akhil Bhukya**

Computer Science and Engineering
