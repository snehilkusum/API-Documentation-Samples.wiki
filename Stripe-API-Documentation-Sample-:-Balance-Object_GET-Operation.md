---

## 📘 Sample Stripe API Documentation

## 🧭 Introduction

### 🧭 What is Stripe API?

The **Stripe API** is a powerful interface that allows developers to integrate payment processing capabilities into web and mobile applications. It enables **online finance management** for e-commerce platforms and digital businesses.


Stripe provides a robust API that allows developers to:

* Manage online payments
* Handle credit card transactions
* Monitor balances and refunds
* Automate payment workflows
 In this document, we focus specifically on the **Balance API**, which helps retrieve account funds data including available, pending, and reserved amounts.

---

### 🔗 How to Connect to the Stripe API

To connect with the Stripe API, use the following **base URL**:

```
https://api.stripe.com
```

> ✅ **Note:** You must register for a developer account at [https://stripe.com/](https://stripe.com) to obtain your API keys and enable access to the endpoints.

---

<hr>
<h2>🧩 Balance Object: Attributes &amp; Description</h2>
<p>When you call the <code inline="">GET /v1/balance</code> endpoint, the Stripe API returns a <code inline="">balance</code> object. This object represents the current balance of your Stripe account, including available funds, pending transactions, and reserved amounts for refunds or disputes.</p>
<h3>🧾 Example Response:</h3>
<pre><code class="language-json">

```json
{
  "object": "balance",
  "available": [
    {
      "amount": 666670,
      "currency": "usd",
      "source_types": {
        "card": 666670
      }
    }
  ],
  "connect_reserved": [
    {
      "amount": 0,
      "currency": "usd"
    }
  ],
  "livemode": false,
  "pending": [
    {
      "amount": 61414,
      "currency": "usd",
      "source_types": {
        "card": 61414
      }
    }
  ]
}
```
</code></pre>
<hr>
<h3>📚 Attribute Reference</h3>

Attribute | Type | Description
-- | -- | --
object | string | Always "balance" – identifies the type of the object returned.
available | array | List of balances available to transfer or pay out immediately. Each object in the array represents a currency.
available[].amount | integer | Amount available in the smallest currency unit (e.g., cents for USD/CAD).
available[].currency | string | ISO currency code (e.g., cad, usd).
available[].source_types.card | integer | Amount available from card payments.
livemode | boolean | true if the balance is from the live environment, false if it's from the test environment.
pending | array | List of funds that are not yet available but will become available soon (e.g., in transit).
pending[].amount | integer | Amount pending settlement, in the smallest currency unit.
pending[].currency | string | ISO currency code of the pending balance.
pending[].source_types.card | integer | Pending amount from card sources.
refund_and_dispute_prefunding | object | Holds amounts Stripe reserves to prefund refunds and dispute payouts.
refund_and_dispute_prefunding.available[].amount | integer | Amount currently reserved and available for refunds or disputes.
refund_and_dispute_prefunding.available[].currency | string | Currency of reserved funds.
refund_and_dispute_prefunding.pending[].amount | integer | Pending reserved amount not yet available.
refund_and_dispute_prefunding.pending[].currency | string | Currency of pending reserved funds.

---

<h3>✅ Example Use Case</h3>
<p>This object is particularly useful when:
- You want to <strong>display available balance</strong> for payouts.
- You need to <strong>monitor pending amounts</strong> before initiating transfers.
- You want to check if you have enough <strong>funds for refunds or disputes</strong>.
- You are operating in <strong>multi-currency environments</strong> (e.g., USD, CAD, EUR) and need a breakdown by currency and source type.</p>

----

# Authentication

The Stripe API uses [API keys](https://docs.stripe.com/keys.md) to authenticate requests. You can view and manage your API keys in [the Stripe Dashboard](https://dashboard.stripe.com/login?redirect=/apikeys.md).

Test mode secret keys have the prefix `sk_test_` and live mode secret keys have the prefix `sk_live_`. Alternatively, you can use [restricted API keys](https://docs.stripe.com/keys#limit-access.md) for granular permissions.

Your API keys carry many privileges, so be sure to keep them secure! Do not share your secret API keys in publicly accessible areas such as GitHub, client-side code, and so forth.

Authentication to the API is performed via [HTTP Basic Auth](http://en.wikipedia.org/wiki/Basic_access_authentication.md). Provide your API key as the basic auth username value. You do not need to provide a password.

If you need to authenticate via bearer auth (e.g., for a cross-origin request), use `-H "Authorization: Bearer ,[object Object],"` instead of `-u ,[object Object]`.

Connect the CLI to your Stripe account by logging in to persist your secret key locally. See also [Log in to the CLI](https://docs.stripe.com/stripe-cli#login-account.md).

All API requests must be made over [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure.md). Calls made over plain HTTP will fail. API requests without authentication will also fail.

```sh
curl https://api.stripe.com/v1/charges \
  -u sk_test_51RnldHROvpfI1pPNe8vgG9uHYYkkg80SR0KsVKHLyCqQoQfOXcH8ITSagoVlzFWCySOlUHwAzdVYmjz6aeki0gGt00plSgrjHw:
# The colon prevents curl from asking for a password.
```

### Global API Key

```javascript
const Stripe = require('stripe');
const stripe = Stripe('sk_test_51RnldHROvpfI1pPNe8vgG9uHYYkkg80SR0KsVKHLyCqQoQfOXcH8ITSagoVlzFWCySOlUHwAzdVYmjz6aeki0gGt00plSgrjHw');
```

### Per-Request API Key

```javascript
var charge = await stripe.charges.retrieve(
  'ch_3LiiC52eZvKYlo2C1da66ZSQ',
  {
    apiKey: 'sk_test_51RnldHROvpfI1pPNe8vgG9uHYYkkg80SR0KsVKHLyCqQoQfOXcH8ITSagoVlzFWCySOlUHwAzdVYmjz6aeki0gGt00plSgrjHw'
  }
);
```

```plaintext
stripe login
```

----
## 🔐 How to Generate Your Stripe Secret Key

Before you can make requests to the Stripe API, you need to generate a **secret API key**.

### 🧑‍💻 Steps to Get Your Secret Key:

1. Go to [https://dashboard.stripe.com/login](https://dashboard.stripe.com/login) and log in to your developer account.

2. Navigate to **Developers → API keys** in the left-hand sidebar.
3. Under **Standard keys**, you will find:
   - **Publishable key** (used on frontend)
   - **Secret key** (used on backend or server-side requests)
4. Click **Reveal live key token** or use the **test key** to start development.

&gt; 🛡️ **Keep your secret key confidential.** Do not expose it in frontend code or version control.

---

## 🔗 Base URL

All Stripe API requests use the following base URL:

</code></pre>
<p><a href="https://api.stripe.com/">https://api.stripe.com</a></p>
<pre><code>

---

<h2>🧪 Endpoint: GET /v1/balance</h2>
<p>Use this endpoint to check the <strong>available</strong>, <strong>pending</strong>, and <strong>reserved</strong> balances of your Stripe account.</p>
<h3>🔹 Request:</h3>
<pre><code class="language-http">GET https://api.stripe.com/v1/balance
</code></pre>
<hr>
<h2>🧾 Example Response</h2>
<pre><code class="language-json">{
  "object": "balance",
  "available": [
    {
      "amount": 0,
      "currency": "cad",
      "source_types": {
        "card": 0
      }
    }
  ],
  "livemode": false,
  "pending": [
    {
      "amount": 0,
      "currency": "cad",
      "source_types": {
        "card": 0
      }
    }
  ],
  "refund_and_dispute_prefunding": {
    "available": [
      {
        "amount": 0,
        "currency": "cad"
      }
    ],
    "pending": [
      {
        "amount": 0,
        "currency": "cad"
      }
    ]
  }
}
</code></pre>
<hr>
<h2>📚 Attribute Reference</h2>

Attribute | Type | Description
-- | -- | --
object | string | Always "balance" – identifies the type of the object returned.
available | array | Balances available for immediate use or payout. Each item represents a currency.
available[].amount | integer | Amount in the smallest currency unit (e.g., cents for USD/CAD).
available[].currency | string | ISO currency code (e.g., cad, usd).
available[].source_types.card | integer | Amount available from card payments.
livemode | boolean | true for live mode, false for test mode.
pending | array | Funds not yet available (e.g., due to settlement delays).
pending[].amount | integer | Amount pending in smallest unit.
pending[].currency | string | Currency code for pending funds.
pending[].source_types.card | integer | Amount pending from card transactions.
refund_and_dispute_prefunding | object | Reserved amounts for refunds and disputes.
refund_and_dispute_prefunding.available[].amount | integer | Available reserved amount.
refund_and_dispute_prefunding.pending[].amount | integer | Reserved amount still pending.
currency | string | ISO currency code.

---

<h2>✅ Use Cases</h2>
<p> - Track your Stripe <strong>account balances</strong> across multiple currencies.
- Determine if there are enough funds for <strong>payouts, refunds, or settlements</strong>.
- Differentiate between <strong>available vs pending vs reserved</strong> funds.
</p>


---

## 🧪 Endpoint: GET /v1/balance

---

## 📚 Attribute Reference

| **Attribute**                                      | **Type** | **Description**                                                                  |
| -------------------------------------------------- | -------- | -------------------------------------------------------------------------------- |
| `object`                                           | string   | Always `"balance"` – identifies the type of the object returned.                 |
| `available`                                        | array    | Balances available for immediate use or payout. Each item represents a currency. |
| `available[].amount`                               | integer  | Amount in the smallest currency unit (e.g., cents for USD/CAD).                  |
| `available[].currency`                             | string   | ISO currency code (e.g., `cad`, `usd`).                                          |
| `available[].source_types.card`                    | integer  | Amount available from card payments.                                             |
| `livemode`                                         | boolean  | `true` for live mode, `false` for test mode.                                     |
| `pending`                                          | array    | Funds not yet available (e.g., due to settlement delays).                        |
| `pending[].amount`                                 | integer  | Amount pending in smallest unit.                                                 |
| `pending[].currency`                               | string   | Currency code for pending funds.                                                 |
| `pending[].source_types.card`                      | integer  | Amount pending from card transactions.                                           |
| `refund_and_dispute_prefunding`                    | object   | Reserved amounts for refunds and disputes.                                       |
| `refund_and_dispute_prefunding.available[].amount` | integer  | Available reserved amount.                                                       |
| `refund_and_dispute_prefunding.pending[].amount`   | integer  | Reserved amount still pending.                                                   |
| `currency`                                         | string   | ISO currency code.                                                               |

---

## ✅ Use Cases

* Track your Stripe **account balances** across multiple currencies.
* Determine if there are enough funds for **payouts, refunds, or settlements**.
* Differentiate between **available vs pending vs reserved** funds.

---

## 🧪 Requests and Responses

### 💳 Functionality Overview

As a developer using the Stripe API, you can:

* Retrieve credit card balance
* Initiate payments
* Issue refunds
* Handle disputes

---

## 🧾 Example: Check Credit Card Balance

### 🔹 HTTP Request

```
GET {{baseUrl}}/v1/balance
```

### 🔸 Response Code

```
200 OK
```

### 🔸 Response Body (Success)

```json
{
  "object": "balance",
  "available": [
    {
      "amount": 0,
      "currency": "cad",
      "source_types": { "card": 0 }
    }
  ],
  "livemode": false,
  "pending": [
    {
      "amount": 0,
      "currency": "cad",
      "source_types": { "card": 0 }
    }
  ],
  "refund_and_dispute_prefunding": {
    "available": [{ "amount": 0, "currency": "cad" }],
    "pending": [{ "amount": 0, "currency": "cad" }]
  }
}
```

### 🔸 Response Headers

| **Header**                             | **Value**                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Server                                 | nginx                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Date                                   | Tue, 22 Jul 2025 22:56:34 GMT                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Content-Type                           | application/json                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Content-Length                         | 517                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Connection                             | keep-alive                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Access-Control-Allow-Credentials       | true                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Access-Control-Allow-Methods           | GET, HEAD, PUT, PATCH, POST, DELETE                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Access-Control-Allow-Origin            | \*                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Access-Control-Expose-Headers          | Request-Id, Stripe-Manage-Version, Stripe-Should-Retry, X-Stripe-External-Auth-Required, X-Stripe-Privileged-Session-Required                                                                                                                                                                                                                                                                                                                                   |
| Access-Control-Max-Age                 | 300                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Cache-Control                          | no-cache, no-store                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Content-Security-Policy                | base-uri 'none'; default-src 'none'; form-action 'none'; frame-ancestors 'none'; img-src 'self'; script-src 'self' 'report-sample'; style-src 'self'; worker-src 'none'; upgrade-insecure-requests; report-uri [https://q.stripe.com/csp-violation?q=qvKPBrLu4aLo\_kji8qH8lYIF1thNPRUUmmctgZ-f7F2FF1FCCxd2w9pb6G\_Nmjl0uM7qvS3h3Bb3MXK8](https://q.stripe.com/csp-violation?q=qvKPBrLu4aLo_kji8qH8lYIF1thNPRUUmmctgZ-f7F2FF1FCCxd2w9pb6G_Nmjl0uM7qvS3h3Bb3MXK8) |
| Request-Id                             | req\_oZiNhg8yU43Qkj                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Stripe-Version                         | 2025-06-30.basil                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Vary                                   | Origin                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| X-Stripe-Priority-Routing-Enabled      | true                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| X-Stripe-Routing-Context-Priority-Tier | api-testmode                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| X-Wc                                   | ABGHIJ                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Strict-Transport-Security              | max-age=63072000; includeSubDom                                                                                                                                                                                                                                                                                                                                                                                                                                 |

---

## ❌ Error Example

### ❗ Invalid Parameter

**Endpoint:**

```
GET {{baseUrl}}/v1/balance?parameter1=test
```

### 🔸 Response Code

```
400 Bad Request
```

### 🔸 Response Body (Error)

```json
{
  "error": {
    "code": "parameter_unknown",
    "doc_url": "https://stripe.com/docs/error-codes/parameter-unknown",
    "message": "Received unknown parameter: parameter1",
    "param": "parameter1",
    "request_log_url": "https://dashboard.stripe.com/test/logs/req_RJw4l6hmLWtTp7?t=1753226534",
    "type": "invalid_request_error"
  }
}
```

### 🔸 Response Headers

| **Header**                             | **Value**                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Server                                 | nginx                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Date                                   | Tue, 22 Jul 2025 23:22:14 GMT                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Content-Type                           | application/json                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Content-Length                         | 343                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Connection                             | keep-alive                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Access-Control-Allow-Credentials       | true                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Access-Control-Allow-Methods           | GET, HEAD, PUT, PATCH, POST, DELETE                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Access-Control-Allow-Origin            | \*                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Access-Control-Expose-Headers          | Request-Id, Stripe-Manage-Version, Stripe-Should-Retry, X-Stripe-External-Auth-Required, X-Stripe-Privileged-Session-Required                                                                                                                                                                                                                                                                                                                                   |
| Access-Control-Max-Age                 | 300                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Cache-Control                          | no-cache, no-store                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Content-Security-Policy                | base-uri 'none'; default-src 'none'; form-action 'none'; frame-ancestors 'none'; img-src 'self'; script-src 'self' 'report-sample'; style-src 'self'; worker-src 'none'; upgrade-insecure-requests; report-uri [https://q.stripe.com/csp-violation?q=vlP3P580aBlj1bXnk70rhLWFT\_mmeQ5yEUNTD0zVgZyPRabaDLTprVHnX6VD\_Qe4ipCB1aZAi8hNYYtx](https://q.stripe.com/csp-violation?q=vlP3P580aBlj1bXnk70rhLWFT_mmeQ5yEUNTD0zVgZyPRabaDLTprVHnX6VD_Qe4ipCB1aZAi8hNYYtx) |
| Request-Id                             | req\_RJw4l6hmLWtTp7                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Stripe-Version                         | 2025-06-30.basil                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Vary                                   | Origin                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| X-Stripe-Priority-Routing-Enabled      | true                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| X-Stripe-Routing-Context-Priority-Tier | api-testmode                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| X-Wc                                   | ABGHIJ                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Strict-Transport-Security              | max-age=63072000; includeSubDom                                                                                                                                                                                                                                                                                                                                                                                                                                 |

---

# Errors

Stripe uses conventional HTTP response codes to indicate the success or failure of an API request. In general: Codes in the `2xx` range indicate success. Codes in the `4xx` range indicate an error that failed given the information provided (e.g., a required parameter was omitted, a charge failed, etc.). Codes in the `5xx` range indicate an error with Stripe’s servers (these are rare).

Some `4xx` errors that could be handled programmatically (e.g., a card is [declined](https://docs.stripe.com/declines.md)) include an [error code](https://docs.stripe.com/error-codes.md) that briefly explains the error reported.

## Attributes

- `advice_code` (string, nullable)
  For card errors resulting from a card issuer decline, a short string indicating [how to proceed with an error](https://docs.stripe.com/docs/declines#retrying-issuer-declines.md) if they provide one.

- `charge` (string, nullable)
  For card errors, the ID of the failed charge.

- `code` (string, nullable)
  For some errors that could be handled programmatically, a short string indicating the [error code](https://docs.stripe.com/docs/error-codes.md) reported.

- `decline_code` (string, nullable)
  For card errors resulting from a card issuer decline, a short string indicating the [card issuer’s reason for the decline](https://docs.stripe.com/docs/declines#issuer-declines.md) if they provide one.

- `doc_url` (string, nullable)
  A URL to more information about the [error code](https://docs.stripe.com/docs/error-codes.md) reported.

- `message` (string, nullable)
  A human-readable message providing more details about the error. For card errors, these messages can be shown to your users.

- `network_advice_code` (string, nullable)
  For card errors resulting from a card issuer decline, a 2 digit code which indicates the advice given to merchant by the card network on how to proceed with an error.

- `network_decline_code` (string, nullable)
  For card errors resulting from a card issuer decline, a brand specific 2, 3, or 4 digit code which indicates the reason the authorization failed.

- `param` (string, nullable)
  If the error is parameter-specific, the parameter related to the error. For example, you can use this to display a message near the correct form field.

- `payment_intent` (object, nullable)
  The [PaymentIntent object](https://docs.stripe.com/docs/api/payment_intents/object.md) for errors returned on a request involving a PaymentIntent.

- `payment_method` (object, nullable)
  The [PaymentMethod object](https://docs.stripe.com/docs/api/payment_methods/object.md) for errors returned on a request involving a PaymentMethod.

- `payment_method_type` (string, nullable)
  If the error is specific to the type of payment method, the payment method type that had a problem. This field is only populated for invoice-related errors.

- `request_log_url` (string, nullable)
  A URL to the request log entry in your dashboard.

- `setup_intent` (object, nullable)
  The [SetupIntent object](https://docs.stripe.com/docs/api/setup_intents/object.md) for errors returned on a request involving a SetupIntent.

- `source` (object, nullable)
  The [source object](https://docs.stripe.com/docs/api/sources/object.md) for errors returned on a request involving a source.

- `type` (enum)
  The type of error returned. One of `api_error`, `card_error`, `idempotency_error`, or `invalid_request_error`
Possible enum values:
  - `api_error`
  - `card_error`
  - `idempotency_error`
  - `invalid_request_error`

### HTTP Status Code Summary

| 200                | OK                         | Everything worked as expected.                                                                   |
| ------------------ | -------------------------- | ------------------------------------------------------------------------------------------------ |
| 400                | Bad Request                | The request was unacceptable, often due to missing a required parameter.                         |
| 401                | Unauthorized               | No valid API key provided.                                                                       |
| 402                | Request Failed             | The parameters were valid but the request failed.                                                |
| 403                | Forbidden                  | The API key doesn’t have permissions to perform the request.                                     |
| 404                | Not Found                  | The requested resource doesn’t exist.                                                            |
| 409                | Conflict                   | The request conflicts with another request (perhaps due to using the same idempotent key).       |
| 424                | External Dependency Failed | The request couldn’t be completed due to a failure in a dependency external to Stripe.           |
| 429                | Too Many Requests          | Too many requests hit the API too quickly. We recommend an exponential backoff of your requests. |
| 500, 502, 503, 504 | Server Errors              | Something went wrong on Stripe’s end. (These are rare.)                                          |

### Error Types

| `api_error`             | API errors cover any other type of problem (e.g., a temporary problem with Stripe’s servers), and are extremely uncommon.                                 |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `card_error`            | Card errors are the most common type of error you should expect to handle. They result when the user enters a card that can’t be charged for some reason. |
| `idempotency_error`     | Idempotency errors occur when an `Idempotency-Key` is re-used on a request that does not match the first request’s API endpoint and parameters.           |
| `invalid_request_error` | Invalid request errors arise when your request has invalid parameters.                                                                                    |
_**Author:** Snehil Kusum Tiwari_