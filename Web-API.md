# Web API
| Route  | HTTP Method | Request Body | Description | Resource |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| /V1/customer-price/:itemId  | GET  || Getting Information about the customer price | Jeysmook_CustomerPrices::webapi |
| /V1/customer-price  | POST  |`{"customerPrice":{"customer_id":int,"product_id":int,"qty":float,"price":float}}`| Saving new customer price | Jeysmook_CustomerPrices::webapi |
| /V1/customer-price/:itemId  | POST  |`{"customerPrice":{"item_id":int,"customer_id":int,"product_id":int,"qty":float,"price":float}}`| Saving new customer price | Jeysmook_CustomerPrices::webapi |