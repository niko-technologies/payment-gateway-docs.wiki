# P2P

## P2P integration

Create transaction for charge

Request:

```http
POST /v1/transactions
Authorization: Bearer {{YOUR_PUBLIC_KEY}}
X-Signature: {{CALCULATED_SIGNATURE}}
Content-type: application/json

{
	"amount":          10,
	"terminalId":      "73655627-5a96-4979-a24e-8905f380076d",
	"currencyCode":    "UAH",
	"locale":          "en",
	"type":            "p2p",
	"orderId":         "your-uniq-order-id",
        "p2pBank":         1,
	"redirectUrl":     "https://wp.pl",
	"customerIp":      "8.1.66.44",
	"failRedirectUrl": "https://client-stage.niko.technology/transactions/status/failed",
	"confirmationUrl": "https://some-partner.securepaycard.com/confirm",
	"browser":         {
		"acceptHeader":   "*/*",
		"userAgent":      "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/102.0.0.0 Safari/537.36",
		"language":       "en-US",
		"timeZoneOffset": -120,
		"colorDepth":     30,
		"screenHeight":   900,
		"screenWidth":    1440,
		"windowHeight":   558,
		"windowWidth":    1440,
		"javaEnabled":    false
	},
	"client":          {
		"email": "test@gmail.com", // must be the same for same card
		"phone": "+48111222333" // must be the same for same card
	}
}
```

Response:

```json
{
  "id": "00000000-0000-0000-0000-000000000000",
  "orderId": "your-uniq-order-id",
  "amount": 10,
  "currencyCode": "UAH",
  "status": "verification",
  "account": "4242424242424242",
  "createdAt": "2022-01-27T11:18:13.637Z"
}
```

## Request fields

| name                   | type          | required | description                                                                                                                                                     |
| ---------------------- | ------------- | -------- |-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| amount                 | number(float) | ✔️       | Charged amount                                                                                                                                                  |
| currencyCode           | string(3)     | ✔️       | Currency code `UAH`,`USD`,`EUR`                                                                                                                                 |
| locale                 | string        | ❌       | Optional need for widget integration                                                                                                                            |
| type                   | string        | ✔️       | for now just send `auth`                                                                                                                                        |
| orderId                | string        | ✔️       | Your uniq transaction identification (must be uniq per terminal)                                                                                                |
| redirectUrl            | string        | ✔️       | Redirect url for all transaction statuses                                                                                                                       |
| customerIp             | string        | ✔️       | Customer IP                                                                                                                                                     |
| failRedirectUrl        | string        | ❌       | Redirect url for failed transaction (optional)                                                                                                                  |
| confirmationUrl        | string        | ❌       | URL to which webhook with transaction data will be sent. Should be some API handler to perform actions, depends on transaction status or other params(optional) |
| browser                | object        | ✔️       | An object of browser characteristics                                                                                                                            |
| browser.acceptHeader   | string        | ✔️       | The customer's browser Accept header                                                                                                                            |
| browser.userAgent      | string        | ✔️       | The customer's browser userAgent string                                                                                                                         |
| browser.language       | string        | ✔️       | The customer's browser language setting                                                                                                                         |
| browser.timeZoneOffset | number        | ✔️       | The customer's timezone offset from UTC in minutes                                                                                                              |
| browser.colorDepth     | number        | ✔️       | The color depth of the customer's browser                                                                                                                       |
| browser.screenHeight   | number        | ✔️       | The screen height of the customer's browser                                                                                                                     |
| browser.screenWidth    | number        | ✔️       | The screen width of the customer's browser                                                                                                                      |
| browser.windowHeight   | number        | ✔️       | The window height of the customer's browser                                                                                                                     |
| browser.windowWidth    | number        | ✔️       | The screen width of the customer's browser                                                                                                                      |
| browser.javaEnabled    | boolean       | ✔️       | Is Javascript enabled in the customer's browser (value is returned from the navigator.javaEnabled property)                                                     |
| client                 | object        | ✔️       |                                                                                                                                                                 |
| client.email           | string        | ✔️       | Email (must be the same for same card)                                                                                                                          |
| client.phone           | string        | ✔️       | Phone number (must be the same for same card)                                                                                                                   |
| card                   | object        | ✔️       |                                                                                                                                                                 |
| p2pBank.               | any           | ❌      | p2p bank identifier                                                                                                                                               |                                                                                                                                 |

## Response fields

| name         | type   | description                                                             |
| -------------| ------ | ----------------------------------------------------------------------- |
| id           | string | uniq transaction id in our system                                       |
| amount       | number | Amount                                                                  |
| currencyCode | string | Applied currency                                                        |
| orderId      | string | your uniq id                                                            |
| status       | string | transaction status                                                      |
| account      | string | Destination card number                                                 |
| createdAt    | string | date and time of transaction creation in our system                     |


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
