# Admin Ambassador Checkout

## Overview

This project is a backend service for an ambassador marketing program. It provides a RESTful API for managing administrators, ambassadors, products, and orders. The application is built with Go, using the Fiber framework for the API, GORM for database interaction, and Redis for caching. The entire application is containerized using Docker and Docker Compose, making it easy to set up and run.

## For Business People

### What is this project?

This project is the engine that powers an ambassador marketing program. It allows you to:

*   **Recruit and manage ambassadors:** Onboard new ambassadors, track their performance, and manage their accounts.
*   **Manage your product catalog:** Add, update, and remove products that ambassadors can promote.
*   **Generate unique tracking links:** Ambassadors can generate unique links to promote products, and the system will track sales generated through these links.
*   **Track orders and commissions:** The system automatically tracks orders made through ambassador links and calculates commissions.
*   **Get insights into your program:** The API provides endpoints for getting statistics and rankings of your ambassadors, allowing you to see who your top performers are.

### Why is this project valuable?

This project provides a solid foundation for building a successful ambassador marketing program. By automating the process of tracking sales and commissions, it saves you time and money. It also provides valuable insights into your program, allowing you to optimize it for better results.

## For Technical People

### Architecture

The application is a monolithic backend service built with Go. It uses the following technologies:

*   **Go:** The programming language used to build the application.
*   **Fiber:** A fast and expressive web framework for Go.
*   **GORM:** An ORM library for Go that makes it easy to interact with the database.
*   **MySQL:** The relational database used to store data.
*   **Redis:** An in-memory data store used for caching and session management.
*   **Docker:** A containerization platform used to package the application and its dependencies.
*   **Docker Compose:** A tool for defining and running multi-container Docker applications.

### Getting Started

To get the application up and running, you will need to have Docker and Docker Compose installed on your machine.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/admin-ambassador-checkout.git
    ```
2.  **Navigate to the project directory:**
    ```bash
    cd admin-ambassador-checkout
    ```
3.  **Run the application:**
    ```bash
    docker-compose up
    ```

This will start the backend service, the MySQL database, and the Redis instance. The backend service will be available at `http://localhost:8000`.

### API Endpoints

The API is divided into three groups: `admin`, `ambassador`, and `checkout`.

#### Admin

*   `POST /api/admin/register`: Register a new administrator.
*   `POST /api/admin/login`: Log in as an administrator.
*   `GET /api/admin/user`: Get the currently logged-in administrator.
*   `POST /api/admin/logout`: Log out the currently logged-in administrator.
*   `PUT /api/admin/users/info`: Update the information of the currently logged-in administrator.
*   `PUT /api/admin/users/password`: Update the password of the currently logged-in administrator.
*   `GET /api/admin/ambassadors`: Get a list of all ambassadors.
*   `GET /api/admin/products`: Get a list of all products.
*   `POST /api/admin/products`: Create a new product.
*   `GET /api/admin/products/:id`: Get a product by its ID.
*   `PUT /api/admin/products/:id`: Update a product by its ID.
*   `DELETE /api/admin/products/:id`: Delete a product by its ID.
*   `GET /api/admin/users/:id/links`: Get a list of all links for a user.
*   `GET /api/admin/orders`: Get a list of all orders.

#### Ambassador

*   `POST /api/ambassador/register`: Register a new ambassador.
*   `POST /api/ambassador/login`: Log in as an ambassador.
*   `GET /api/ambassador/products/frontend`: Get a list of all products for the frontend.
*   `GET /api/ambassador/products/backend`: Get a list of all products for the backend.
*   `GET /api/ambassador/user`: Get the currently logged-in ambassador.
*   `POST /api/ambassador/logout`: Log out the currently logged-in ambassador.
*   `PUT /api/ambassador/users/info`: Update the information of the currently logged-in ambassador.
*   `PUT /api/ambassador/users/password`: Update the password of the currently logged-in ambassador.
*   `POST /api/ambassador/links`: Create a new link.
*   `GET /api/ambassador/stats`: Get statistics for the currently logged-in ambassador.
*   `GET /api/ambassador/rankings`: Get a list of ambassador rankings.

#### Checkout

*   `GET /api/checkout/links/:code`: Get a link by its code.
*   `POST /api/checkout/orders`: Create a new order.
*   `POST /api/checkout/orders/confirm`: Confirm an order.

### Database

The application uses a MySQL database to store data. The database schema is defined in the `src/models` directory. The application uses GORM to automatically migrate the database schema when it starts up.

### Caching

The application uses Redis for caching. The cache is used to store frequently accessed data, such as products and user information.
