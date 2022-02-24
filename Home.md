Summary of flows

1.User can submit product name to be searched, the UI will send request to GET v1/product/{productName} and server will query in table 'products' and response with list of product with size of 10 with information of each product in the list.

2.User can click on the chosen product, then the product's information (returned from searching operations) will be shown in product's detail page.

3.On product's detail page, User can click on 'Add to basket' that will call POST v1/product/add-to-basket with request body contains number of product, User's id and product's id. The server will initial record's and basket's status to active and if there are no basket's id with active basket's status in table 'basket' server will also generate basket's id, if there was a basket' id with active basket's status the record will use that basket's id. Then the server will insert this record to the table with columns : basket_id, basket_status, user_id, product_id, number_of_product, and record_status.

4.When User enter the basket page, UI will call GET v1/product/basket/{userId} the Server will query the 'basket' table with user's id = userId, basket_status = active and get first basket_id and query basket table again with that basket_id and record_status = active then for each product_id in the record server will query for product_name in table 'products' then respond with list of product in the basket with each product contains product name (from products table) and number of product (from basket table)

5.When User click on checkout