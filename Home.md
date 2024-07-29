Welcome to the ms-ecommerce wiki!

# Endpoints

## Environments

- Local -> `http://localhost:3000`

## user-service

### `Create new user`

Method: `POST`

Endpoint: `/api/v1/user`

Payload example:

```json
{
  "firstName": "John",
  "lastName": "Smith",
  "birthDate": "31/04/87",
  "email": "jonh.smith@gmail.com",
  "password": "myMomL0v3sme",
  "cards": [
    {
      "cardHolderName": "John Smitch",
      "cardType": "visa",
      "number": "123456123123123123",
      "cvv": 123,
      "expiration": "08/26",
      "isDefault": true
    }
  ],
  "addresses": [
    {
      "name": "Default Street",
      "street": "Street always green",
      "city": "springfield",
      "state": "asd",
      "country": "USA",
      "zipCode": 44340,
      "isDefault": true
    }
  ]
}
```

### `Get user`

Method: `GET`

Endpoint: `/api/v1/user/{userId}`

### `Update User`

Method: `PUT`

Endpoint: `/api/v1/user/{userId}`

Payload example:

```json
{
  "firstName": "John",
  "lastName": "Smith",
  "birthDate": "31/04/87",
  "email": "jonh.smith@gmail.com",
  "password": "myMomL0v3sme",
  "cards": [
    {
      "cardHolderName": "John Smitch",
      "cardType": "visa",
      "number": "123456123123123123",
      "cvv": 123,
      "expiration": "08/26",
      "isDefault": true
    }
  ],
  "addresses": [
    {
      "name": "Default Street",
      "street": "Street always green",
      "city": "springfield",
      "state": "asd",
      "country": "USA",
      "zipCode": 44340,
      "isDefault": true
    }
  ]
}
```

### `Delete user`

Method: `Delete`
Endpoint: `/api/v1/user/{userId}`

> Note: This endpoint doesnt actually delete the user just deactivates it

### `Reactivate User`

Method: `POST`

Endpoint: `/api/v1/user/reactivate`

Payload Example:

```json
{
  "email": "jonh.smith@gmail.com",
  "password": "myMomL0v3sme"
}
```

## product-service

Payload example:

```json
{
  "name": "Soap",
  "sellerId": "66a70e0c4a92fb3b8b596417",
  "description": "This is a soap",
  "price": 12.5
}
```
