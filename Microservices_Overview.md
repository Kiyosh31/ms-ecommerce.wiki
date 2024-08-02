# Microservices

## Gateway Api

- **Responsabiliries**: Entry point to the whole architecture, manages payload validation, authentication, authorization.

- **Endpoints**:
  - User service (gRPC)
  - Product service (gRPC)
  - Inventory service (gRPC)
  - Order service (gRPC)
  - Payment service (gRPC)

## User service

- **Responsibilities**: Manages user information, addresses, order history.

- **Endpoints**:
  - Create user
  - Update user information
  - Get user details
  - Manage user addresses
    Get order history
  - Generate and validate authentication and authorization
- **Database**: `users` collection.

## Product Service

- **Responsibilities**: Manages product information, inventory, pricing, categories, and brands.

- **Endpoints**:

  - Create product
  - Get product details
  - Create Categories
  - Get categories
  - Create Brands
  - Get Brands
  - Search products
  - Manage product inventory

- **Database**: `products`, `categories`, `brands`, `inventory` collections.

## Inventory Service

- **Responsibilities**: Manages product inventory levels and stock movements.

- **Endpoints**:

  - Get product inventory
  - Update product inventory

- **Database**: `inventory` collection.
- **Message Broker**: Consumes order events to update inventory levels.

## Order Service

- **Responsibilities**: Handles order creation, processing, fulfillment, and returns.

- **Endpoints**:

  - Create order
  - Get order details
  - Update order status
  - Cancel order
  - Process payment (integration with Payment Service)
  - Manage shipping (integration with Shipping Service)

- **Database**: `orders`, `orderItems` collections.

- **Message Broker**: Publishes order events (created, updated, canceled) for other services.

## Payment Service

- **Responsibilities**: Handles payment processing, authorization, and refunds.

- **Endpoints**:

  - Process payment
  - Authorize payment
  - Capture payment
  - Void payment
  - Refund payment

- **Database**: `payments` collection.
- **Message Broker**: Consumes order events to process payments.
