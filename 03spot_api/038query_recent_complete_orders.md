# Acquire Asset Config

* Request description: acquire asset config
* Request type: POST 
* Signature required: No
* Request Url:[http://119.3.65.40:3333/api/spot/v1/query_recent_complete_order](https://api.coinex.com/v1/common/asset/config)  
* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- |
  | volume | double | the put volume |

  
* Return value description: 

  | name | type | description |
  | :--- | :--- | :--- |
  | order_id | int | the order_id of this buy/sell message |
  | avg_price | double | the avg_price of the trade message |
  | data | array | the array of the list item below |
      | avg_price | double | the avg trade price of the trade |
      | bs | char | the b/s type of the trade|
      | fee_target_symbol | string | the coin symbol that costs fees|
      | open_type | string | the open_type( b/s ) of the order |
      | order_id | int | the id of the order |
      | order_status | char |   NOT_TRADED = 'n' , PART_TRADED = 'p' , ALL_TRADED = 'a' , ALL_CANCELED = 'c' ,  PART_CANCELED = 'u';|
      | price | double | the price of the order |
      | symbol | string | the trade string of the order |
      | total_volume | double | the total trade volume of the order |
      | traded_volume | double | the trade volume of the order |
      | update_time | int | the timestamp of the order of the recent update time|

* Example: 

```
# Request
POST http://119.3.65.40:3333/api/spot/v1/query_recent_complete_order

headers:
{
  'SC-ACCESS-FROM': 'API', 
  'SC-ACCESS-TIMESTAMP': '1564995740.81', 
  'SC-ACCESS-SIGN': 'H9pEKI4KXf7w4ZCUtGZU/weP2BTfYvneyf9p3WQdybg=', 
  'SC-ACCESS-PASSPHRASE': 'passphrase', 
  'SC-ACCESS-KEY': 'hWizJcxsuoJ9KVwAddovyjAwNiJzevuLwhXervsvg', 
  'Content-Type': 'application/json'
}

{ "symbol":BTC_USDT , "limit": 5}

# Response

for bs: b : buy ,  s:sell
for order_status:  NOT_TRADED = 'n' , PART_TRADED = 'p' , ALL_TRADED = 'a' , ALL_CANCELED = 'c' ,  PART_CANCELED = 'u';

{   
  "data" : [      
    {         
      "avg_price" : 0.0,         
      "bs" : "b",         
      "create_time" : 1564735873,         
      "fee_base_symbol" : 0.0,         
      "fee_target_symbol" : 0.0,         
      "open_type" : "1",         
      "order_id" : 69,         
      "order_status" : "c",         
      "price" : 10499.5990,         
      "symbol" : "BTC_USDT",
      "total_volume" : 0.0030,         
      "traded_volume" : 0.0,         
      "update_time" : 1564735931,         
      "user_id" : 7      
    }      
  ],   
  "info" : "query_complete_order successily!",   
  "result" : 0,   
  "type" : "query_complete_order"
}
 
{   
    "info" : "query_complete_order failed!  sign is not right!",   
    "result" : 3,
    "type" : "query_complete_order"
}
```