This is a technical writing portfolio of Blessy Thampy

# Sample Stripe API Documentation

# Introduction
* What is Stripe?
Stripe is a platform that allows merchants to accept various payment methods online, with customizable tools and security features. 

* What is this API for?

# How to connect to Stripe API?
To connect to the Stripe API, use the base URL: https://api.stripe.com
Register in Stripe to get full access.

# How to Authenticate the Stripe API?
Stripe API supports different types of authentication. Stripe authenticates your API requests using your account’s API keys. 
https://docs.stripe.com/keys 
* If a request doesn’t include a valid key, Stripe returns an 
    [invalid request error](https://docs.stripe.com/error-handling#invalid-request-errors). 
* If a request includes a deleted or expired key, Stripe returns an 
    [authentication error](https://docs.stripe.com/error-handling#authentication-errors).

