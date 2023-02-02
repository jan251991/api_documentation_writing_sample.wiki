This is the technical writing portfolio of Jan Hinkelman.



# Sample Stripe API Documentation

<img src="https://paymentsplugin.com/assets/blog-images/stripe-api-keys-large.png"  width="800" height="300">

## Introduction

**Stripe** API is based around [REST](http://en.wikipedia.org/wiki/Representational_State_Transfer). It has predictable, resource-oriented URLs, accepts [form-encoded](https://en.wikipedia.org/wiki/POST_(HTTP)#Use_for_submitting_web_forms) request bodies, returns [JSON-encoded](http://www.json.org/) responses, and uses standard HTTP response codes, authentication, and verbs.

Stripe API can be used in test mode, which will not affect your live data or interact with the banking networks. To determine whether the request is live mode or test mode, you must use the API key [authenticate](https://stripe.com/docs/api#authentication).

> **NOTE**: Stripe API does not support bulk updates (you can work only on one object per request).

## How to Connect to Stripe API

To connect to the Stripe API navigate to [Stripe](https://stripe.com) and register for an account.

## Authentication
Stripe API uses [API keys](https://stripe.com/docs/keys) to authenticate requests. After registering, you can view and manage your API keys in your Stripe Dashboard by navigating to **API keys** (in the top of the dashboard search for **keys** and click on **Developers > API keys**).

Stripe API supports the **bearer token** method of Authentication with the felp of **secret keyes**. These keys can be used for following purposes:

- test mode which uses the prefix **sk_test_**
> Example:
`sk_test_51MWxr8Brb39Ft3N7mTHIEYyiFcWdqq6Sinq0lGASmLALjqHvprWUDLaZpVRfQQ89uvf4FqvYlizriLMJliCYI43C00UbqDgv6p`

- live mode which uses the prefix **sk_live_**
> Example:
`sk_test_51MWxr8Brb39Ft3N7mTHIEYyiFcWdqq6Sinq0lGASmLALjqHvprWUDLaZpVRfQQ89uvf4FqvYlizriLMJliCYI43C00UbqDgv6p`

You can also use [restricted API keys](https://stripe.com/docs/keys#limiting-access-with-restricted-api-keys) for granular permissions.

> **NOTE**: All API requests must be made over [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure). Calls that are made over plain HTTP will fail. API requests without authentication will likewise fail.

## Return errors
Stripe uses conventional HTTP response codes to indicate the success or failure of an API request. 

| Range | Indication |
| --| ---|
| 2xx| Success    |
| 4xx| Failure base on information provided |
| 5xx| error with Stripe's servers |

**HTTP status code summary**
| **Error** | **Explanation** |
| --| ---|
| 200 - OK| Everything worked as expected    |
| 400 - Bad Request| The request was unacceptable, often due to missing a required parameter |
| 401 - Unauthorized| No valid API key provided |
| 402 - Request Failed| The parameters were valid but the request failed |
| 403 - Forbidden| The API key doesn't have permissions to perform the request |
| 404 - Not Found| The requested resource doesn't exist |
| 409 - Conflict| The request conflicts with another request (perhaps due to using the same idempotent key) |
| 429 - Too Many Requests| Too many requests hit the API too quickly. We recommend an exponential backoff of your requests |
| 500, 502, 503, 504 - Server Errors| Something went wrong on Stripe's end |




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



