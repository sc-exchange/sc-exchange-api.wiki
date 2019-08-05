# Acquire Asset Config

* Request description: acquire asset config
* Request type: GET 
* Signature required: No
* Request Url:[http://119.3.65.40:3333/api/spot/v1/recent_trade?symbol=BTC_USDT&limit=5](https://api.coinex.com/v1/common/asset/config)  
* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- |
  | symbol | string | coin pair name|
  | limit | int | the limit num of the return msg|

  
* Return value description: 

  | name | type | description |
  | :--- | :--- | :--- |
  | result | int | success|
  | symbol | string | coin pair name|
  | data | array | the msg list|
  | data.price | double | the trade price|
  | data.volume | double | the trade volume|


* Example: 

```
# Request
GET http://119.3.65.40:3333/api/spot/v1/recent_trade?symbol=BTC_USDT&limit=5



# Response
{
  "data": [],
  "result": 0,
  "symbol": "BTC_USDT",
  "type": "recent.trades"
}


{
  "data": [{"price":33.2,"volume":0.03},{"price":33.2,"volume":0.03}],
  "result": 0,
  "symbol": "BTC_USDT",
  "type": "recent.trades"
}



```