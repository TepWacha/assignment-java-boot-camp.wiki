Summary of flows

1.User can submit product name to be searched, the UI will send request to GET v1/product/{keyword} and server will query in table 'products' and response with list of product with size of 10 with information of each product in the list.

2.User can click on the chosen product, then the product's information (returned from searching operations) will be shown in product's detail page.

3.On product's detail page, User can click on 'Add to basket' that will call POST v1/product/add-to-basket with request body contains number of product, User's id and product's id. The server will initial record's and basket's status to active and if there are no basket's id that basket_active is true in table 'basket' server will also generate basket's id, if there was a basket' id that basket_active is true the record will use that basket's id. Then the server will insert this record to the table with columns : basket_id, basket_active, user_id, product_id, number_of_product, and record_active. Then respond with success.

4.When User enter the basket page, UI will call GET v1/basket/{userId} the Server will query the 'basket' table with user's id = userId, basket_active = true and get first basket_id and query basket table again with that basket_id and record_active = active then for each product_id in the record server will query for product_name in table 'products' then respond with basket's id and a list of product in the basket with each product contains product id, product name, product price (from products table) and number of product (from basket table)

5.When User click on checkout, UI call POST v1/basket/checkout with request body contains basket's id and user's id. This will generate checkout_id, internal call GET v1/basket/{userId}, calculate checkout value, set checkout status to active, and insert a record into table 'checkout_cashier' with columns checkout_id, user_id, list_of_product, checkout_value, checkout_status and then update basket_active in basket table to inactive, then response with checkout_id, then UI redirect to shipping page.

6.On shipping page, after fill the form and submit UI will redirect to payment page

7.On payment page, after fill the form and click confirm to order UI will call POST v1/payment/confirm-to-order with request body contains userId, checkoutId, payment method information, and shipping address.
Server will query checkout_cashier with checkout_id, call payment gateway API for User's payment, insert a record of order to 'confirmed_order' table, set checkout_active in checkout_cashier to inactive, then respond with summary.

8. UI redirect to summary page mapped with response from number 7  

| Method | URL | Description | Sample Valid Request Body | Sample Valid Response Body | Path Variable Sample Value |
| --- | --- | --- | --- | --- | --- |
| GET | v1/product/{keyword} | Find product information by name | N/A | [JSON](https://github.com/TepWacha/assignment-java-boot-camp/blob/main/sample_request_and_response/GET_v1_product_keyword_response.json) | Nike |
| POST | v1/product/add-to-basket | Add product to basket | [JSON](https://github.com/TepWacha/assignment-java-boot-camp/blob/main/sample_request_and_response/POST_v1_product_add-to-basket_request.json) | [JSON](https://github.com/TepWacha/assignment-java-boot-camp/blob/main/sample_request_and_response/POST_v1_product_add-to-basket_response.json) | N/A |
| GET | v1/basket/{userId} | get current basket information by user's id | N/A | [JSON](https://github.com/TepWacha/assignment-java-boot-camp/blob/main/sample_request_and_response/GET_v1_basket_userId_response.json) | 1 |
| POST | v1/basket/checkout | Proceed checkout process | [JSON](https://github.com/TepWacha/assignment-java-boot-camp/blob/main/sample_request_and_response/POST_v1_basket_checkout_request.json) | [JSON](https://github.com/TepWacha/assignment-java-boot-camp/blob/main/sample_request_and_response/POST_v1_basket_checkout_response.json) | N/A |
| POST | v1/payment/confirm-to-order | Confirm ordering and respond with summary | [JSON](https://github.com/TepWacha/assignment-java-boot-camp/blob/main/sample_request_and_response/POST_v1_payment_confirm-to-order_request.json) | [JSON](https://github.com/TepWacha/assignment-java-boot-camp/blob/main/sample_request_and_response/POST_v1_payment_confirm-to-order_response.json) | N/A |
                                                                                        