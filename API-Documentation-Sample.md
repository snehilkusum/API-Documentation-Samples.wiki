
<hr>
<p>This page is part of the <strong>technical writing portfolio</strong> of Snehil Tiwari.</p>
<hr>
<h1>Stripe API Documentation Sample: Balance </h1>
<h3>🧭 Introduction</h3>
<p>The <strong>Stripe API</strong> is a powerful interface that allows developers to integrate payment processing capabilities into web and mobile applications. It enables <strong>online finance management</strong> for e-commerce platforms and digital businesses.</p>
<p>You can use this API to:</p>
<ul>
<li>
<p>Manage online payments</p>
</li>
<li>
<p>Handle credit card transactions</p>
</li>
<li>
<p>Monitor balances and refunds</p>
</li>
<li>
<p>Automate payment workflows</p>
</li>
</ul>
<hr>
<h3>🔗 How to Connect to the Stripe API</h3>
<p>To connect with the Stripe API, use the following <strong>base URL</strong>:</p>
<pre><code>https://api.stripe.com
</code></pre>
<blockquote>
<p>✅ <strong>Note:</strong> You must register for a developer account at <a href="https://stripe.com/">https://stripe.com</a> to obtain your API keys and enable access to the endpoints.</p>
</blockquote>
<hr>
<h3>🔐 Authentication</h3>
<p>Stripe uses <strong>Bearer Token Authentication</strong>. To authenticate your requests, include your secret key in the <code inline="">Authorization</code> header:</p>
<h4>Example:</h4>
<pre><code class="language-http">Authorization: Bearer sk_test_51RnldHROvpfI1pPNe8vgG9uHYYkkg80SR0KsVKHLyCqQoQfOXcH8ITSagoVlzFWCySOlUHwAzdVYmjz6aeki0gGt00plSgrjHw
</code></pre>
<hr>
<h2>🧪 Requests and Responses</h2>
<h3>💳 Functionality Overview</h3>
<p>As a developer using the Stripe API, you can:</p>
<ul>
<li>
<p>Retrieve credit card balance</p>
</li>
<li>
<p>Initiate payments</p>
</li>
<li>
<p>Issue refunds</p>
</li>
<li>
<p>Handle disputes</p>
</li>
</ul>
<hr>
<h2>🧾 Example: Check Credit Card Balance</h2>
<h3>🔹 HTTP Request</h3>
<pre><code>GET {{baseUrl}}/v1/balance
</code></pre>
<h3>🔸 Response Code</h3>
<pre><code>200 OK
</code></pre>
<h3>🔸 Response Body (Success)</h3>
<pre><code class="language-json">{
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
</code></pre>
<h3>🔸 Response Headers</h3>

Header | Value
-- | --
Server | nginx
Date | Tue, 22 Jul 2025 22:56:34 GMT
Content-Type | application/json
Content-Length | 517
Connection | keep-alive
Access-Control-Allow-Credentials | true
Access-Control-Allow-Methods | GET, HEAD, PUT, PATCH, POST, DELETE
Access-Control-Allow-Origin | *
Access-Control-Expose-Headers | Request-Id, Stripe-Manage-Version, Stripe-Should-Retry, X-Stripe-External-Auth-Required, X-Stripe-Privileged-Session-Required
Access-Control-Max-Age | 300
Cache-Control | no-cache, no-store
Content-Security-Policy | base-uri 'none'; default-src 'none'; form-action 'none'; frame-ancestors 'none'; img-src 'self'; script-src 'self' 'report-sample'; style-src 'self'; worker-src 'none'; upgrade-insecure-requests; report-uri https://q.stripe.com/csp-violation?q=qvKPBrLu4aLo_kji8qH8lYIF1thNPRUUmmctgZ-f7F2FF1FCCxd2w9pb6G_Nmjl0uM7qvS3h3Bb3MXK8
Request-Id | req_oZiNhg8yU43Qkj
Stripe-Version | 2025-06-30.basil
Vary | Origin
X-Stripe-Priority-Routing-Enabled | true
X-Stripe-Routing-Context-Priority-Tier | api-testmode
X-Wc | ABGHIJ
Strict-Transport-Security | max-age=63072000; includeSubDom


<hr>
<p>Let me know if you'd like a downloadable <code inline="">.md</code> file or conversion into HTML/Confluence/Swagger format.</p></body></html>Here’s your refined and complete **API Documentation Sample** written in clean and professional **Markdown format**:

---

# API Documentation Sample

***Edited by Snehil Kusum Tiwari** · Last updated: July 21, 2025*

This page is part of the **technical writing portfolio** of Snehil Tiwari.

---

## 📘 Sample Stripe API Documentation

### 🧭 Introduction

The **Stripe API** is a powerful interface that allows developers to integrate payment processing capabilities into web and mobile applications. It enables **online finance management** for e-commerce platforms and digital businesses.

You can use this API to:

* Manage online payments
* Handle credit card transactions
* Monitor balances and refunds
* Automate payment workflows

---

### 🔗 How to Connect to the Stripe API

To connect with the Stripe API, use the following **base URL**:

```
https://api.stripe.com
```

> ✅ **Note:** You must register for a developer account at [https://stripe.com/](https://stripe.com) to obtain your API keys and enable access to the endpoints.

---

### 🔐 Authentication

Stripe uses **Bearer Token Authentication**. To authenticate your requests, include your secret key in the `Authorization` header:

#### Example:

```http
Authorization: Bearer sk_test_51RnldHROvpfI1pPNe8vgG9uHYYkkg80SR0KsVKHLyCqQoQfOXcH8ITSagoVlzFWCySOlUHwAzdVYmjz6aeki0gGt00plSgrjHw
```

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