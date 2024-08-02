# Database

All database will be develop in `MongoDB Atlas`

## Users

### Users

| Field     | Type               |
| --------- | ------------------ |
| \_id      | ObjectId           |
| name      | string             |
| email     | string             |
| password  | string             |
| addresses | Embebbed documents |
| orders    | Array[ObjectId]    |
| isActive  | boolean            |

### Address embebbed document

| Field   | Type     |
| ------- | -------- |
| \_id    | ObjectId |
| name    | string   |
| street  | string   |
| city    | string   |
| state   | string   |
| country | string   |
| zipCode | Decimal  |

## Products

### Products

| Field       | Type                                     |
| ----------- | ---------------------------------------- |
| \_id        | ObjectId                                 |
| name        | string                                   |
| description | string                                   |
| price       | Decimal(128)                             |
| category    | ObjectId                                 |
| brand       | ObjectId                                 |
| images      | Array[url]                               |
| attributes  | Embbebed document[size, color, material] |
| inventory   | Embebbed document                        |

### Categories

| Field          | Type     |
| -------------- | -------- |
| \_id           | ObjectId |
| name           | string   |
| description    | string   |
| parentCategory | ObjectId |

### Brands

| Field       | Type     |
| ----------- | -------- |
| \_id        | ObjectId |
| name        | string   |
| description | string   |

## Inventory

### Inventory

| Field      | Type     |
| ---------- | -------- |
| \_id       | ObjectId |
| product_id | ObjectId |
| quantity   | Decimal  |
| location   | string   |

## Order

### orders

| Field           | Type                                                   |
| --------------- | ------------------------------------------------------ |
| \_id            | ObjectId                                               |
| customer_id     | ObjectId                                               |
| orderDate       | Date                                                   |
| totalAmount     | Decimal(128)                                           |
| status          | string(pending, shipped, delivered)                    |
| shippindAddress | Embebbed document                                      |
| billingAddress  | Embebbed document                                      |
| orderItems      | Array[embebbed documents(productId, quantity, amound)] |
| payments        | Array[embebbed documents(payments collection)]         |

## Payment

### Payments

| Field          | Type                                          |
| -------------- | --------------------------------------------- |
| order_id       | ObjectId                                      |
| user_id        | ObjectId                                      |
| amount         | Decimal(128)                                  |
| paymentMethod  | String (e.g., credit card, PayPal)            |
| status         | String (e.g., authorized, captured, refunded) |
| transaction_id | String                                        |
