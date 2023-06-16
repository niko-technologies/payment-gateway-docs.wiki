# P2P

## Get allowed inputs

| Param        | Description            | Type   | Required |
| ------------ | ---------------------- | ------ | -------: |
| amount       | Amount                 | number |        ✔️ |
| currencyCode | Currency to be applied | string |        ✔️ |

Request:

```http
GET /forward-p2p/allowed-inputs?amount=1000&currencyCode=RUB

Authorization: Bearer {{YOUR_PUBLIC_KEY}}
```

Response:

```json
{
  "inputs": [
    {
      "id": "ae96cad0-67cf-4232-b69b-5234a22be6d9",
      "amount": "1020",
      "currencyCode": "RUB",
      "lockDuration": 60,
      "activeUntil": "2021-11-01T16:47:50.114Z"
    },
    {
      "id": "2fef3924-398d-42ba-a6bf-289f6cb3652a",
      "amount": "990",
      "currencyCode": "RUB",
      "lockDuration": 60,
      "activeUntil": "2021-11-01T16:47:50.114Z"
    }
  ]
}
```

## Create Destination

Adds destination to registry for future use in `forward-p2p` transactions.
Destinations from registry will be available in [allowed inputs request](#get-allowed-inputs)

| Param        | Description                  | Type   | Required |
| ------------ | ---------------------------- | ------ | -------: |
| amount       | Amount                       | number |        ✔️ |
| currencyCode | Currency code                | string |        ✔️ |
| account      | Card number to receive funds | string |        ✔️ |
| referenceId  | ID in your system            | string |        ❌ |

Request:

```http
POST /forward-p2p/destinations
Authorization: Bearer {{YOUR_PUBLIC_KEY}}
X-Signature: UV4p5IbaIvox2KJWKctocTvRxM/7WkepE63Aabr0BZ8=
content-type: application/json

{
  "account": "4111111111111111",
  "amount": 1021,
  "currencyCode": "RUB",
  "referenceId": "12345"
}
```

Response:

```json
{
  "amount": 1021,
  "currencyCode": "RUB",
  "account": "4111111111111111",
  "fee": 1,
  "referenceId": "12345",
  "confirmationUrl": null,
  "lockedUntil": null,
  "id": "f3d6563d-5c3f-41c6-87e5-76cd83727c24",
  "status": "initial",
  "createdAt": "2021-11-04T15:35:15.522Z",
  "updatedAt": "2021-11-04T15:35:15.522Z"
}
```

## Get destination

There are 2 ways of retrieving data about destination. 

### Get by ID

Request:

```http
GET /forward-p2p/destinations/f3d6563d-5c3f-41c6-87e5-76cd83727c24
Authorization: Bearer {{YOUR_PUBLIC_KEY}}
```

### Get by reference ID

Request:

```http
GET /forward-p2p/destinations?referenceId=12345
Authorization: Bearer {{YOUR_PUBLIC_KEY}}
```

Response:

```json
{
  "amount": 1021,
  "currencyCode": "RUB",
  "account": "4111111111111111",
  "fee": 1,
  "referenceId": "12345",
  "confirmationUrl": null,
  "lockedUntil": null,
  "id": "f3d6563d-5c3f-41c6-87e5-76cd83727c24",
  "status": "initial",
  "createdAt": "2021-11-04T15:35:15.522Z",
  "updatedAt": "2021-11-04T15:35:15.522Z"
}
```

### Confirm sending funds P2P

Request:

```http
POST /v1/transactions/{{OUR_TRANSACTION_ID}}/p2p-confirm
Authorization: Bearer {{YOUR_PUBLIC_KEY}}
X-Signature: {{CALCULATED_SIGNATURE}}
content-type: application/json

{

}
```

Response:

```json
{
  "confirm": true,
}
```

### Get allowed p2p banks

Request:

```http
GET /v1/transactions/banks/{{CURRENCY_CODE}}
Authorization: Bearer {{YOUR_PUBLIC_KEY}}
```

Response:

```json
[
  {
    "id": 1,
    "name": "SecureBank",
  },
  {
    "id": 2,
    "name": "TestBank",
  }
]
```
