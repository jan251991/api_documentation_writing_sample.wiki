This is the technical writing portfolio of Jan Hinkelman.



# Sample Stripe API Documentation

<img src="https://paymentsplugin.com/assets/blog-images/stripe-api-keys-large.png"  width="800" height="300">

## Introduction

**Stripe** API is based around [REST](http://en.wikipedia.org/wiki/Representational_State_Transfer). It has predictable, resource-oriented URLs, accepts [form-encoded](https://en.wikipedia.org/wiki/POST_(HTTP)#Use_for_submitting_web_forms) request bodies, returns [JSON-encoded](http://www.json.org/) responses, and uses standard HTTP response codes, authentication, and verbs.

Stripe API can be used in test mode, which will not affect your live data or interact with the banking networks. To determine whether the request is live mode or test mode, you must use the API key [authenticate](https://stripe.com/docs/api#authentication).

> NOTE: Stripe API does not support bulk updates (you can work only on one object per request).

## How to Connect to Stripe API

To connect to the Stripe API navigate to [Stripe](https://stripe.com) and register for an account.

## Authentication
Stripe API uses [API keys](https://stripe.com/docs/keys) to authenticate requests. After registering, you can view and manage your API keys in your Stripe Dashboard by navigating to **API keys** (in the top of the dashboard search for **keys** and click on **Developers > API keys**).

Stripe API supports the following types of Authentication:
 -bearer token........
give an example how how it may look like:

 -Authorization: Bearer sk_test_soivnf4398h34890emcw'9mwefoj'v0kwe'vke0'v,e0'wlckwe'cwcoejwc'0wejceowcvšwevk


## Request and Responses of the Stripe API
what are the requests you can use.....
what can you respect as a response....
200 OK....
400 Bad Request...


## Functionality
What can one do using the Stripe API?

As a Developer using the Stripe API......update charges, change......

 - Check the balance on a credit card
 - .....
### Balance
You can use the Balance request to find out the amount available on the credit card....

`GET` operation is possible for this request!

End-point for this operation: 

`{{baseUrl}}/v1/balance`

#### Responses
Responses will return standard codes.

Response Code `200: OK`

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "eur",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "eur",
            "source_types": {
                "card": 0
            }
        }
    ]
}`

#### Parameters: 

`parameter1` - this is when you should use it (integer, string, JSON file, optional or mandatory?; do we have prefixed values? enter an example....



