# Acquire Asset Config

* Request description: acquire asset config
* Request type: POST 
* Signature required: Yes
* Request Url:[http://119.3.65.40:3333/api/spot/v1/trade/limit](https://api.coinex.com/v1/common/asset/config)  
* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- |
  | volume | double | the put volume |
  | price | double | the put price |
  | unique | string | the unique msg will also back |
  | type | string | buy/sell|
  | symbol | string | the coin pair name|
  
* Return value description: 

  | name | type | description |
  | :--- | :--- | :--- |
  | order_id | int | the order_id of this buy/sell message |
  | result | int | the result of this buy/sell message |
  | unqiue | string | the message user sent, but when failed, it may not in the message |
  | info | string | the result information |



* Example: 

```
# Request
POST http://119.3.65.40:3333/api/spot/v1/trade/limit

headers:{
  "Content-Type":  "application/json"
  "SC_ACCESS_KEY":  "hWizJcxsuoJ9KVwAddovyjAwNiJzevuLwhXervsvg"
  "SC_ACCESS_SIGN":  "HZD3yla0cfzuGzD/QOzA7kW1DQ1UK1BzHNxm1hT7REE="
  "SC_ACCESS_TIMESTAMP":  "1564974370.67"
  "SC_ACCESS_PASSPHRASE":  "passphrase"
  "SC_ACCESS_FROM":  "API"
}

params {
  'volume': 2, 'price': 2000, 'unique': 'abc', 'type': 'buy', 'symbol': 'BTC_USDT'
}


# Response
{   
  "info" : "trade successily!",   
  "order_id" : 109,   
  "result" : 0,   
  "unique" : "abc"
}

{   
  "info" : "trade failed!  sign is not right!",   
  "result" : 3,   
  "type" : "trade"
}
```