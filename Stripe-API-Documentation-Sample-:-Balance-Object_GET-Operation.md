---

## 📘 Sample Stripe API Documentation

### 🧭 Introduction

## 🧭 What is Stripe API?

The **Stripe API** is a powerful interface that allows developers to integrate payment processing capabilities into web and mobile applications. It enables **online finance management** for e-commerce platforms and digital businesses.

You can use this API to:

* Manage online payments
* Handle credit card transactions
* Monitor balances and refunds
* Automate payment workflows

Stripe provides a robust API that allows developers to manage payments, subscriptions, customers, and more. In this document, we focus specifically on the **Balance API**, which helps retrieve account funds data including available, pending, and reserved amounts.

---

### 🔗 How to Connect to the Stripe API

To connect with the Stripe API, use the following **base URL**:

```
https://api.stripe.com
```

> ✅ **Note:** You must register for a developer account at [https://stripe.com/](https://stripe.com) to obtain your API keys and enable access to the endpoints.

---

<hr>
<pre><code class="language-markdown"># 📘 Stripe API Documentation (Balance Endpoint)


This page documents how to use the **Stripe API** to **retrieve account balance information** using the `GET /v1/balance` endpoint.

&gt; ⚠️ **Note:** This documentation covers **only the `balance` object** and the **GET request** to fetch available and pending balances from a Stripe account. It does **not cover** other Stripe objects like customers, payments, or charges.

<hr>
<h2>🧩 Balance Object: Attributes &amp; Description</h2>
<p>When you call the <code inline="">GET /v1/balance</code> endpoint, the Stripe API returns a <code inline="">balance</code> object. This object represents the current balance of your Stripe account, including available funds, pending transactions, and reserved amounts for refunds or disputes.</p>
<h3>🧾 Example Response:</h3>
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


<hr>
<h3>✅ Example Use Case</h3>
<p>This object is particularly useful when:</p>
<ul>
<li>
<p>You want to <strong>display available balance</strong> for payouts.</p>
</li>
<li>
<p>You need to <strong>monitor pending amounts</strong> before initiating transfers.</p>
</li>
<li>
<p>You want to check if you have enough <strong>funds for refunds or disputes</strong>.</p>
</li>
<li>
<p>You are operating in <strong>multi-currency environments</strong> (e.g., USD, CAD, EUR) and need a breakdown by currency and source type.</p>
</li>
</ul>
<hr>

----

# Authentication

The Stripe API uses [API keys](https://docs.stripe.com/keys.md) to authenticate requests. You can view and manage your API keys in [the Stripe Dashboard](https://dashboard.stripe.com/login?redirect=/apikeys.md).

Test mode secret keys have the prefix `sk_test_` and live mode secret keys have the prefix `sk_live_`. Alternatively, you can use [restricted API keys](https://docs.stripe.com/keys#limit-access.md) for granular permissions.

Your API keys carry many privileges, so be sure to keep them secure! Do not share your secret API keys in publicly accessible areas such as GitHub, client-side code, and so forth.

Authentication to the API is performed via [HTTP Basic Auth](http://en.wikipedia.org/wiki/Basic_access_authentication.md). Provide your API key as the basic auth username value. You do not need to provide a password.

If you need to authenticate via bearer auth (e.g., for a cross-origin request), use `-H "Authorization: Bearer ,[object Object],"` instead of `-u ,[object Object]`.

Connect the CLI to your Stripe account by logging in to persist your secret key locally. See also [Log in to the CLI](https://docs.stripe.com/stripe-cli#login-account.md).

Use your API key by assigning it to `Stripe.api_key`. The Ruby library will then automatically send this key in each request.

You can also set a per-request key with an option. This is often useful for Connect applications that use multiple API keys during the lifetime of a process. Methods on the returned object reuse the same API key.

Use your API key by assigning it to `stripe.api_key`. The Python library will then automatically send this key in each request.

You can also set a per-request key with an option. This is often useful for Connect applications that use multiple API keys during the lifetime of a process. Methods on the returned object reuse the same API key.

Use your API key by setting it in the initial configuration of `new \Stripe\StripeClient()`. The PHP library will then automatically send this key in each request.

You can also set a per-request key with an option. This is often useful for Connect applications that use multiple API keys during the lifetime of a process. Methods on the returned object reuse the same API key.

Use your API key by assigning it to `Stripe.apiKey`. The Java library will then automatically send this key in each request.

You can also set a per-request key with an option. This is often useful for Connect applications that use multiple API keys during the lifetime of a process.

Use your API key by setting it in the initial configuration of `stripe`. The Node.js library will then automatically send this key in each request.

You can also set a per-request key with an option. This is often useful for Connect applications that use multiple API keys during the lifetime of a process. Methods on the returned object reuse the same API key.

Use your API key by assigning it to `stripe.Key`. The Go library will then automatically send this key in each request.

You can also set a per-request key with an option. This is often useful for Connect applications that use multiple API keys during the lifetime of a process.

Use your API key by assigning it to `StripeConfiguration.ApiKey`. The .NET library will then automatically send this key in each request.

You can also set a per-request key with an option. This is often useful for Connect applications that use multiple API keys during the lifetime of a process.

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

### Global API Key

```ruby
require 'stripe'
Stripe.api_key = 'sk_test_51RnldHROvpfI1pPNe8vgG9uHYYkkg80SR0KsVKHLyCqQoQfOXcH8ITSagoVlzFWCySOlUHwAzdVYmjz6aeki0gGt00plSgrjHw'
```

### Per-Request API Key

```ruby
require 'stripe'
charge = Stripe::Charge.retrieve(
  'ch_3Ln3cj2eZvKYlo2C1lcnB8f6',
  {
    api_key: 'sk_test_51RnldHROvpfI1pPNe8vgG9uHYYkkg80SR0KsVKHLyCqQoQfOXcH8ITSagoVlzFWCySOlUHwAzdVYmjz6aeki0gGt00plSgrjHw',
  }
)
charge.capture # Uses the same API Key.
```

### Global API Key

```python
import stripe
stripe.api_key = "sk_test_51RnldHROvpfI1pPNe8vgG9uHYYkkg80SR0KsVKHLyCqQoQfOXcH8ITSagoVlzFWCySOlUHwAzdVYmjz6aeki0gGt00plSgrjHw"
```

### Per-Request API Key

```python
import stripe
charge = stripe.Charge.retrieve(
  "ch_3Ln3e92eZvKYlo2C0eUfv7bi",
  api_key="sk_test_51RnldHROvpfI1pPNe8vgG9uHYYkkg80SR0KsVKHLyCqQoQfOXcH8ITSagoVlzFWCySOlUHwAzdVYmjz6aeki0gGt00plSgrjHw"
)
charge.capture() # Uses the same API Key.
```

### Global API Key

```php
$stripe = new \Stripe\StripeClient("sk_test_51RnldHROvpfI1pPNe8vgG9uHYYkkg80SR0KsVKHLyCqQoQfOXcH8ITSagoVlzFWCySOlUHwAzdVYmjz6aeki0gGt00plSgrjHw");
```

### Per-Request API Key

```php
$ch = $stripe->charges->retrieve(
  'ch_3Ln3fO2eZvKYlo2C1kqP3AMr',
  [],
  ['api_key' => 'sk_test_51RnldHROvpfI1pPNe8vgG9uHYYkkg80SR0KsVKHLyCqQoQfOXcH8ITSagoVlzFWCySOlUHwAzdVYmjz6aeki0gGt00plSgrjHw']
);
$ch->capture(); // Uses the same API Key.
```

### Global API Key

```java
Stripe.apiKey = "sk_test_51RnldHROvpfI1pPNe8vgG9uHYYkkg80SR0KsVKHLyCqQoQfOXcH8ITSagoVlzFWCySOlUHwAzdVYmjz6aeki0gGt00plSgrjHw";
```

### Per-Request API Key

```java
RequestOptions requestOptions = RequestOptions.builder()
  .setApiKey("sk_test_51RnldHROvpfI1pPNe8vgG9uHYYkkg80SR0KsVKHLyCqQoQfOXcH8ITSagoVlzFWCySOlUHwAzdVYmjz6aeki0gGt00plSgrjHw")
  .build();

Charge charge = Charge.retrieve(
  "ch_3Ln3ga2eZvKYlo2C11iwHdxy",
  requestOptions,
);

```

### Global API Key

```go
stripe.Key = "sk_test_51RnldHROvpfI1pPNe8vgG9uHYYkkg80SR0KsVKHLyCqQoQfOXcH8ITSagoVlzFWCySOlUHwAzdVYmjz6aeki0gGt00plSgrjHw"
```

### Per-Request API Key

```go
params := &stripe.ChargeParams{}
sc := &client.API{}
sc.Init("sk_test_51RnldHROvpfI1pPNe8vgG9uHYYkkg80SR0KsVKHLyCqQoQfOXcH8ITSagoVlzFWCySOlUHwAzdVYmjz6aeki0gGt00plSgrjHw", nil)
sc.Charges.Get("ch_3Ln3j02eZvKYlo2C0d5IZWuG", params)
```

### Global API Key

```dotnet
StripeConfiguration.ApiKey = "sk_test_51RnldHROvpfI1pPNe8vgG9uHYYkkg80SR0KsVKHLyCqQoQfOXcH8ITSagoVlzFWCySOlUHwAzdVYmjz6aeki0gGt00plSgrjHw";
```

### Per-Request API Key

```dotnet
var options = new RequestOptions
{
  ApiKey = "sk_test_51RnldHROvpfI1pPNe8vgG9uHYYkkg80SR0KsVKHLyCqQoQfOXcH8ITSagoVlzFWCySOlUHwAzdVYmjz6aeki0gGt00plSgrjHw"
};
var service = new ChargeService();
Charge charge = service.Get(
  "ch_3Ln3kB2eZvKYlo2C1YRBr0Ll",
  options
);
```

## Your API Key

Your test mode secret key is included in all the examples here, so you can test any example right away. Only you can see this value.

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

## 🔐 Authentication

Use **Bearer Token authentication** by passing your secret key in the `Authorization` header:

```http
Authorization: Bearer sk_test_...
</code></pre>
<hr>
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


<hr>
<h2>✅ Use Cases</h2>
<ul>
<li>
<p>Track your Stripe <strong>account balances</strong> across multiple currencies.</p>
</li>
<li>
<p>Determine if there are enough funds for <strong>payouts, refunds, or settlements</strong>.</p>
</li>
<li>
<p>Differentiate between <strong>available vs pending vs reserved</strong> funds.</p>
</li>
</ul>
<hr>

---

```markdown
# 📘 Stripe API Documentation (Balance Endpoint)



This page documents how to use the **Stripe API** to **retrieve account balance information** using the `GET /v1/balance` endpoint.

> ⚠️ **Note:** This documentation covers **only the `balance` object** and the **GET request** to fetch available and pending balances from a Stripe account. It does **not cover** other Stripe objects like customers, payments, or charges.

---

## 🧭 What is Stripe API?

Stripe provides a robust API that allows developers to manage payments, subscriptions, customers, and more. In this document, we focus specifically on the **Balance API**, which helps retrieve account funds data including available, pending, and reserved amounts.

---

## 🔐 How to Generate Your Stripe Secret Key

Before you can make requests to the Stripe API, you need to generate a **secret API key**.

### 🧑‍💻 Steps to Get Your Secret Key:

1. Go to [https://dashboard.stripe.com/login](https://dashboard.stripe.com/login) and log in to your developer account.
2. Navigate to **Developers → API keys** in the left-hand sidebar.
3. Under **Standard keys**, you will find:
   - **Publishable key** (used on frontend)
   - **Secret key** (used on backend or server-side requests)
4. Click **Reveal live key token** or use the **test key** to start development.

> 🛡️ **Keep your secret key confidential.** Do not expose it in frontend code or version control.

---

## 🔗 Base URL

All Stripe API requests use the following base URL:

```

[https://api.stripe.com/](https://api.stripe.com)

````

---

## 🔐 Authentication

Use **Bearer Token authentication** by passing your secret key in the `Authorization` header:

```http
Authorization: Bearer sk_test_...
````

---

## 🧪 Endpoint: GET /v1/balance

Use this endpoint to check the **available**, **pending**, and **reserved** balances of your Stripe account.

### 🔹 Request:

```http
GET https://api.stripe.com/v1/balance
```

---

## 🧾 Example Response

```json
{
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
```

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
_**Author:** Snehil Kusum Tiwari_