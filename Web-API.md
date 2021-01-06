# Web API
| Route  | HTTP Method | Request Body | Description | Resource |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| /V1/customer-price/:itemId  | GET  || Getting Information about the customer price | Jeysmook_CustomerPrices::webapi |
| /V1/customer-price  | POST  |[CustomerPriceInterface](https://github.com/jeysmook/magento2-customer-prices/blob/master/Api/Data/CustomerPriceInterface.php)| Saving new customer price | Jeysmook_CustomerPrices::webapi |
| /V1/customer-price/:itemId  | PUT  |[CustomerPriceInterface](https://github.com/jeysmook/magento2-customer-prices/blob/master/Api/Data/CustomerPriceInterface.php)| Updating the customer price | Jeysmook_CustomerPrices::webapi |
| /V1/customer-price/:itemId  | DELETE  || Deleting the customer price | Jeysmook_CustomerPrices::webapi |
| /V1/customer-price/search  | GET  |[CustomerPriceSearchResultsInterface](https://github.com/jeysmook/magento2-customer-prices/blob/master/Api/Data/CustomerPriceSearchResultsInterface.php)| Getting a list of customer prices | Jeysmook_CustomerPrices::webapi |