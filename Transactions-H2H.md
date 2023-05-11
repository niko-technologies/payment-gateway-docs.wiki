# H2H integration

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
	"type":            "auth",
	"orderId":         "your-uniq-order-id",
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
	},
	"card":            {
		"pan":            "4131111111111111",
		"expiryMonth":    10,
		"expiryYear":     25,
		"cvv":            "111",
		"addressLine1":   "Some street 4",
		"addressLine2":   "5",
		"addressLine3":   "",
		"cardHolderName": "HOLDER NAME",
		"city":           "City",
		"country":        "PL", // ISO 3166-1 alpha-2 country code
		"postcode":       "40-083", // postcode
		"state":          "your state" //
	}
}
```

Response:

```json
{
  "id": "00000000-0000-0000-0000-000000000000",
  "orderId": "your-uniq-order-id",
  "status": "verification",
  "acsUrl": "https://acs.url",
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
| card.pan               | string        | ✔️       | The card number                                                                                                                                                 |
| card.expiryMonth       | string        | ✔️       | The expiry month on the card (`09`)                                                                                                                             |
| card.expiryYear        | string        | ✔️       | The expiry year on the card (`22`)                                                                                                                              |
| card.cvv               | string        | ✔️       | The card CVV                                                                                                                                                    |
| card.addressLine1      | string        | ✔️       | Address line 1                                                                                                                                                  |
| card.addressLine2      | string        | ✔️       | Address line 2 (if empty send empty string `""`)                                                                                                                |
| card.addressLine3      | string        | ✔️       | Address line 3 (if empty send empty string `""` )                                                                                                               |
| card.cardHolderName    | string        | ✔️       | Card holder name                                                                                                                                                |
| card.city              | string        | ✔️       | City                                                                                                                                                            |
| card.country           | string        | ✔️       | ISO-3166 alpha2 country code                                                                                                                                    |
| card.postcode          | string        | ✔️       | Postal code                                                                                                                                                     |
| card.state             | string        | ✔️       | State/Province                                                                                                                                                  |

## Response fields

| name      | type   | description                                                             |
| --------- | ------ | ----------------------------------------------------------------------- |
| id        | string | uniq transaction id in our system                                       |
| orderId   | string | your uniq id                                                            |
| status    | string | transaction status (if `verification` need redirect client to `acsUrl`) |
| acsUrl    | string | URL for client redirect (filled only for `verification` status)         |
| createdAt | string | date and time of transaction creation in our system                     |
