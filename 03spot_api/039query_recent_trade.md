# Acquire Asset Config

* Request description: acquire asset config
* Request type: POST 
* Signature required: No
* Request Url:[http://119.3.65.40:3333/api/spot/v1/query_recent_trade](https://api.coinex.com/v1/common/asset/config)  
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
POST http://119.3.65.40:3333/api/spot/v1/query_recent_trade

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

{   
  "data" : [      
    { 
        "bs" : "s",         
        "fee_symbol" : "BTC",
        "fee_type" : "m",         
        "fee_volume" : -1.140000000000003e-05,         
        "order_id" : 84,         
        "symbol" : "BTC_USDT",         
        "trade_id" : 31,         
        "trade_price" : 10523.0280,         
        "traded_volume" : 0.05700000000000016,         
        "update_time" : 1565001313,         
        "user_id" : 7      
    }
  ],   
  "info" : "query successily!",   
  "result" : 0,   
  "type" : "recent_trade"
}
 
{   
  "info" : "recent_trade failed!  sign is not right!",   
  "result" : 3,   
  "type" : "recent_trade"
}
```