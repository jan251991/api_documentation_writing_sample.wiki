# How to perform a buy on Amazon

<img src="http://lh5.ggpht.com/TpxeOgptQworHjromT4yoo05oHk72dSE0pVQowPfb3u3rozTwLjYUHxTpEzIYMemomQ"  width="300" height="300">




# Table of Contents
1. [Introduction](#Introduction)
2. [How to Connect to Stripe API](#How-to-Connect-to-Stripe-API)
3. [Authentication](#Authentication)
4. [Return errors](#Return-errors)
5. [Stripe API requests and responses](#Stripe-API-requests-and-responses)
6. [Functionality](#Functionality)

## Introduction 
Amazon.com is a vast Internet-based enterprise that sells books, music, movies, housewares, electronics, toys, and many other goods, either directly or as the middleman between other retailers and Amazon.com's millions of customers.
In this short User Guide, we will cover the step-by-step process of buying an item through the Amazon online store.

## Prerequisites
- [Amazon account](https://www.amazon.com/ap/register?openid.pape.max_auth_age=0&openid.identity=http%3A%2F%2Fspecs.openid.net%2Fauth%2F2.0%2Fidentifier_select&pageId=usflex&ignoreAuthState=1&openid.assoc_handle=usflex&openid.mode=checkid_setup&openid.ns.pape=http%3A%2F%2Fspecs.openid.net%2Fextensions%2Fpape%2F1.0&prepopulatedLoginId=&failedSignInCount=0&openid.claimed_id=http%3A%2F%2Fspecs.openid.net%2Fauth%2F2.0%2Fidentifier_select&disableLoginPrepopulate=1&switch_account=signin&openid.ns=http%3A%2F%2Fspecs.openid.net%2Fauth%2F2.0)

## Buying journey

The process of buying an item from the Amazon online store consists of several steps:


1. Log in to your Amazon account

<img src="https://i0.wp.com/onecore.net/wp-content/uploads/2018/01/Sample-Amazon-Login-Test-Case.png?resize=462%2C548&ssl=1"  width="400" height="480">


***


2. You will be navigated to the Amazon dashboard

<img src="https://github.com/jan251991/api_documentation_writing_sample/blob/9d8e500e03b0e39a57938afe96b93aaaf976419f/amazondashboard.png"  width="600" height="250">


***


3. In the search bar, type the name of any item of your interest. Based on your search, Amazon will list all the products that they offer.

<img src="https://github.com/jan251991/api_documentation_writing_sample/blob/59238d8cc893a5980dc4567699329f17da2739a5/searchbar.png"  width="450" height="50">

<img src="https://github.com/jan251991/api_documentation_writing_sample/blob/8cb831ea341af60e6d98005b0b55f31e3e659d5e/searchresults.png"  width="920" height="450">


***


4. After choosing a product, you will be navigated to the item detail page. To the right, you can see a breakdown of the item price together with delivery costs, estimated date of delivery, location, and status of stock.

<img src="https://github.com/jan251991/api_documentation_writing_sample/blob/72783316aac6a80d4fdd7dbb01075d75a3295c6a/itemdetail.png"  width="850" height="450">


***


5. In addition, you can toggle the item Quantity if you prefer more than one

<img src="https://github.com/jan251991/api_documentation_writing_sample/blob/bc62c9737d8e1e11cfc0b49294b18f8c58882cb3/quantity.png"  width="1250" height="500">


Other components present on the sidebar are:
- **Secure transaction** - payment security system that encrypts your payment details, such as credit card number, bank account number, and address. 
- Details about the item including where it dispatches from, who is the seller, return options as well as an option to add a gift.

<img src="https://github.com/jan251991/api_documentation_writing_sample/blob/7d3b1f52a8634aa2d963e2b85e0809b5eb7d8b12/additionaloptions.png"  width="300" height="250">


***

6. When you decide to buy the item, you have 2 options:

- **Add to Basket** - add the item to the basket and continue your purchase and check out.
- **Buy now** - an express purchase option that lets you review and change details, such as payment method and delivery speed, before placing your order, while still checking out quickly.

<img src="https://github.com/jan251991/api_documentation_writing_sample/blob/259555655d65c19f3584b259ca92ca3eafff5f12/buynow.png"  width="350" height="100">

In this guide, we will go with the **Add to Basket** option
***

7. After clicking on the **Add to Basket** button, you will receive a message confirming the successful addition of the item to your basket. Next, click on the **Proceed to Checkout** button.

<img src="https://github.com/jan251991/api_documentation_writing_sample/blob/283cfe5a6958645b96f7267ced4cef1555548fdd/addtobasket.png"  width="800" height="150">

***

8. On the checkout page, you can review and edit your purchase details such as:

- Delivery address
- Payment method
- Offers
- Review items and delivery

<img src="https://github.com/jan251991/api_documentation_writing_sample/blob/46454219dcf23cbb1ebbd6fbe15d660276176379/checkout.png"  width="2500" height="550">


***

9. When you are satisfied with your item order preferences, click on **Place Your Order and Pay**

<img src="https://github.com/jan251991/api_documentation_writing_sample/blob/fecf56773ecbea5eebd38f38bb94b3e130a9ff4c/finalcheckout.png"  width="400" height="700">


***

10. If your purchase is successful, you will be directed to the following screen:

<img src="https://github.com/jan251991/api_documentation_writing_sample/blob/c216ed3316d26838f9f3967e04031f135505d9cf/orderplaced.png"  width="400" height="700">