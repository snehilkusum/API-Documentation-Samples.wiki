This is the technical writing portfolio of Snehil Tiwari.

# Sample Stripe Documentation
## Introduction
 -> What is Stripe API; What this API is all about, Use this API for finance management of online stores

## How to connect with Stripe API

To connect to stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com to get full access.

## How to authenticate to the Stripe API
Go there... do that... obtain the Stripe API key...
Stripe API supports the following types of authentication:
-> Bearer Token
Give an example how it look like...

 "Authorization: Bearer sk_test_51RnldHROvpfI1pPNe8vgG9uHYYkkg80SR0KsVKHLyCqQoQfOXcH8ITSagoVlzFWCySOlUHwAzdVYmjz6aeki0gGt00plSgrjHw"

## Requests and Responses of Stripe API 

what at the request you can use...
what as the response you can expect...

## Functionality

What can one do using Stripe API?

As a developer using the Stripe APi, you can:
- Check the balance on the credit card
- 


### Balance
You can use the balance request to check what amount is available on credit card...
#### `GET` operation is possible only for this request!

#### Endpoint
Endpoint for this operation: `{{baseUrl}}/v1/balance`

#### Response code will return standard codes

##### Response code: 
- `200`: `OK`

##### Response body: 
`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "cad",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "cad",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"refund_and_dispute_prefunding": {`
        `"available": [`
            `{`
                `"amount": 0,`
                `"currency": "cad"`
            `}`
        `],`
        `"pending": [`
            `{`
                `"amount": 0,`
                `"currency": "cad"`
            `}`
        `]`
    `}`
`}`


#### Headers: 


| **Key**                               | **Value**                                                                                                                                                                                                                          |
|------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Server                                   | nginx                                                                                                                                                                                                                               |
| Date                                     | Tue, 22 Jul 2025 22:56:34 GMT                                                                                                                                                                                                       |
| Content-Type                             | application/json                                                                                                                                                                                                                    |
| Content-Length                           | 517                                                                                                                                                                                                                                 |
| Connection                               | keep-alive                                                                                                                                                                                                                          |
| Access-Control-Allow-Credentials         | true                                                                                                                                                                                                                                |
| Access-Control-Allow-Methods             | GET, HEAD, PUT, PATCH, POST, DELETE                                                                                                                                                                                                 |
| Access-Control-Allow-Origin              | *                                                                                                                                                                                                                                   |
| Access-Control-Expose-Headers            | Request-Id, Stripe-Manage-Version, Stripe-Should-Retry, X-Stripe-External-Auth-Required, X-Stripe-Privileged-Session-Required                                                                                                       |
| Access-Control-Max-Age                   | 300                                                                                                                                                                                                                                 |
| Cache-Control                            | no-cache, no-store                                                                                                                                                                                                                  |
| Content-Security-Policy                  | base-uri 'none'; default-src 'none'; form-action 'none'; frame-ancestors 'none'; img-src 'self'; script-src 'self' 'report-sample'; style-src 'self'; worker-src 'none'; upgrade-insecure-requests; report-uri https://q.stripe.com/csp-violation?q=qvKPBrLu4aLo_kji8qH8lYIF1thNPRUUmmctgZ-f7F2FF1FCCxd2w9pb6G_Nmjl0uM7qvS3h3Bb3MXK8 |
| Request-Id                               | req_oZiNhg8yU43Qkj                                                                                                                                                                                                                  |
| Stripe-Version                           | 2025-06-30.basil                                                                                                                                                                                                                    |
| Vary                                     | Origin                                                                                                                                                                                                                              |
| X-Stripe-Priority-Routing-Enabled        | true                                                                                                                                                                                                                                |
| X-Stripe-Routing-Context-Priority-Tier  | api-testmode                                                                                                                                                                                                                        |
| X-Wc                                     | ABGHIJ                                                                                                                                                                                                                              |
| Strict-Transport-Security                | max-age=63072000; includeSubDom                                                                                                                                                                                                     |


#### Parameters
- parameter1 : `string` this is parameter, optional/required, do we have prefix value, enter an example...


***

#### Response Code:
-`400`: `Bad Request`

##### Endpoint: `{{baseUrl}}/v1/balance?parameter1=test`

##### Response Body: `{
    "error": {
        "code": "parameter_unknown",
        "doc_url": "https://stripe.com/docs/error-codes/parameter-unknown",
        "message": "Received unknown parameter: parameter1",
        "param": "parameter1",
        "request_log_url": "https://dashboard.stripe.com/test/logs/req_RJw4l6hmLWtTp7?t=1753226534",
        "type": "invalid_request_error"
    }
}`

#### Headers:
| **Key**                              | **Value**                                                                                                                                                                                                                           |
|----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Server                                 | nginx                                                                                                                                                                                                                                |
| Date                                   | Tue, 22 Jul 2025 23:22:14 GMT                                                                                                                                                                                                        |
| Content-Type                           | application/json                                                                                                                                                                                                                     |
| Content-Length                         | 343                                                                                                                                                                                                                                  |
| Connection                             | keep-alive                                                                                                                                                                                                                           |
| Access-Control-Allow-Credentials       | true                                                                                                                                                                                                                                 |
| Access-Control-Allow-Methods           | GET, HEAD, PUT, PATCH, POST, DELETE                                                                                                                                                                                                  |
| Access-Control-Allow-Origin            | *                                                                                                                                                                                                                                    |
| Access-Control-Expose-Headers          | Request-Id, Stripe-Manage-Version, Stripe-Should-Retry, X-Stripe-External-Auth-Required, X-Stripe-Privileged-Session-Required                                                                                                        |
| Access-Control-Max-Age                 | 300                                                                                                                                                                                                                                  |
| Cache-Control                          | no-cache, no-store                                                                                                                                                                                                                   |
| Content-Security-Policy                | base-uri 'none'; default-src 'none'; form-action 'none'; frame-ancestors 'none'; img-src 'self'; script-src 'self' 'report-sample'; style-src 'self'; worker-src 'none'; upgrade-insecure-requests; report-uri https://q.stripe.com/csp-violation?q=vlP3P580aBlj1bXnk70rhLWFT_mmeQ5yEUNTD0zVgZyPRabaDLTprVHnX6VD_Qe4ipCB1aZAi8hNYYtx |
| Request-Id                             | req_RJw4l6hmLWtTp7                                                                                                                                                                                                                   |
| Stripe-Version                         | 2025-06-30.basil                                                                                                                                                                                                                     |
| Vary                                   | Origin                                                                                                                                                                                                                               |
| X-Stripe-Priority-Routing-Enabled      | true                                                                                                                                                                                                                                 |
| X-Stripe-Routing-Context-Priority-Tier | api-testmode                                                                                                                                                                                                                         |
| X-Wc                                   | ABGHIJ                                                                                                                                                                                                                               |
| Strict-Transport-Security              | max-age=63072000; includeSubDom                                                                                                                                                                                                      |




