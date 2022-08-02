# Withdrawal Webhooks

Webhook is sent to `confirmationUrl` passed in body when withdrawal is created.
Webhook is sent when withdrawal status changes (final one).
Webhook is signed and signature added to the `x-signature` header and is generated depends on data of the request and partner `secret key`.
Webhook is retried up to 30 times when the handle of webhook is unsuccessful by your side.

## Webhook body

| Param        | Description                     | Type           |
| ------------ | ------------------------------- | -------------- |
| amount       | Payout amount                   | number         |
| currencyCode | Withdrawal currency code        | string         |
| id           | ID of transaction in our system | string         |
| status       | Withdrawal status               | string         |
| rejectCode   | reject code                     | string or null |
| rejectReason | reject reason                   | string or null |

## Webhook signature header

| Name        | Description         | Type   |
| ----------- | ------------------- | ------ |
| x-signature | Signature from body | string |

Example:

```json
{
  "amount": 1,
  "currencyCode": "EUR",
  "id": "21f53f5f-34d6-4391-a7ed-e9db230c50b3",
  "status": "success",
  "rejectCode": null,
  "rejectReason": null
}
```

## Successful handling

To confirm that webhook has been handled successfully your service should respond with status `201` and body:

```json
{
  "confirmed": true
}
```

If status or response body differs, the webhook will be marked as failed and retried after some time (depends on retry strategy settings).
So, keep in mind that unsuccessful webhook handling along with partial changing of your data leads to inconsistent state of your application and could cause serious logic faults.

## Creating signature

The signature is formed in the same way as on the creation of a transaction, differences only in the body of the request

- [Authorization](Authorization#creating-signature)
