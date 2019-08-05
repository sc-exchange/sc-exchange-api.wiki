# Acquire Asset Config

* Request description: acquire asset config
* Request type: GET 
* Signature required: No
* Request Url:[http://119.3.65.40:3333/api/spot/v1/exchange_info](https://api.coinex.com/v1/common/asset/config)  
* Request parameter: 

  | name | type | required | description |

  
* Return value description: 

  | name | type | description |
  | :--- | :--- | :--- |
  | base_symbol | string | coin name|
  | target_symbol | string | coin name|
  | max_price | string | the max price can put|
  | max_volume | string | the max volume can put|
  | min_price | string | the min price can put|
  | min_volume | string | the min volume can put|
  | price_tick | string | the price user put should be the multi of this value|
  | volume_tick | string | the volume user put should be the multi of this value|


* Example: 

```
# Request
GET http://119.3.65.40:3333/api/spot/v1/exchange_info
# Response
[
  {
    "base_symbol": "USDT",
    "max_price": "300000.0000000000",
    "max_volume": "10000.0000000000",
    "min_price": "1000.0000000000",
    "min_volume": "0.0000000100",
    "price_tick": "0.0010000000",
    "symbol": "BTC_USDT",
    "target_symbol": "BTC",
    "volume_tick": 0.0005
  }
]