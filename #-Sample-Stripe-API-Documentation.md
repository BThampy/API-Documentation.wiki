## Introduction
* What is Stripe?
Stripe is a platform that allows merchants to accept various payment methods online, with customizable tools and security features. 

## How to connect to Stripe API?
* To connect to the Stripe API, use the base URL: https://api.stripe.com.
* Register in Stripe to get full access.

## How to Authenticate the Stripe API
The Stripe API supports multiple authentication methods. Stripe authenticates your API requests using your account’s API keys. 
https://docs.stripe.com/keys 
* If a request doesn’t include a valid key, Stripe returns an 
    [invalid request error](https://docs.stripe.com/error-handling#invalid-request-errors). 
* If a request includes a deleted or expired key, Stripe returns an 
    [authentication error](https://docs.stripe.com/error-handling#authentication-errors).

## Requests and Responses of Stripe API
What are the requests you can use?
What is the response you can expect?

## Functionality
What can you do using Stripe API?

As a developer, you can use this API:
 * to check the balance on your credit card
 
### Balance
 * You can use the Balance request to find the balance amount available on the credit card
 `GET `operation is only possible for this operation.
  End point for this operation: `{{baseUrl}}/v1/balance`
 * When we press SEND

### Response
 * Response will send back the standard code :  `  "object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"refund_and_dispute_prefunding": {`
        `"available": [`
            `{`
                `"amount": 0,`
                `"currency": "usd"`
            `}`
        `],`
        `"pending": [`
            `{`
                `"amount": 0,`
                `"currency": "usd"`
            `}`
        `]`
    `}`
`}`

### Parameters

* Parameter Values: Type, Mandatory/Optional, Value Types





