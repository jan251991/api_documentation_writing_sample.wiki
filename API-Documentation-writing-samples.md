This is the technical writing portfolio of Jan Hinkelman.



# Sample Stripe API Documentation

## Introduction

 - what is stripe; What's this API all about; Use this for .........
## How to Connect to the Stripe API
   To connect to the Stripe API you need to use the https://.......
You also need to register for an account on stripe.com, to be able to get full access.

## How to Authenticate to the Stripe API
go there....do hat......obtain the API key.

Stripe API supports the following types of Authentication:
 -bearer token........
give an example how how it may look like:

 -Authorization: Bearer sk_test_soivnf4398h34890emcw'9mwefoj'v0kwe'vke0'v,e0'wlckwe'cwcoejwc'0wejceowcvšwevk


## Request and Responses of the Stripe API
what are the requests you can use.....
what can you respect as a response....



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



