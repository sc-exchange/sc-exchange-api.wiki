# Acquire Asset Config

* Request description: acquire asset config
* Request type: POST 
* Signature required: Yes
* Request Url:[http://119.3.65.40:3333/api/spot/v1/trade_cancel](https://api.coinex.com/v1/common/asset/config)  
* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- |
  | symbol | string | the coin name |
  | order_id | int |  |

  
* Return value description: 

  | name | type | description |
  | :--- | :--- | :--- |
  | order_id | int | the order_id of this buy/sell message |
  | result | 0 | the result of the message |
  | info | message | the result of the message |


* Example: 

```
# Request
POST http://119.3.65.40:3333/api/spot/v1/trade_cancel

headers:
{
  'SC-ACCESS-FROM': 'API', 
  'SC-ACCESS-TIMESTAMP': '1564995069.62', 
  'SC-ACCESS-SIGN': 'IvlLumnfabGyVI7CZSfs0Utq2Z8dpWK781pp/zGpccg=', 
  'SC-ACCESS-PASSPHRASE': 'passphrase', 
  'SC-ACCESS-KEY': 'hWizJcxsuoJ9KVwAddovyjAwNiJzevuLwhXervsvg', 
  'Content-Type': 'application/json'
}

{ "symbol":symbol , "order_id":order_id }

# Response
{   
  "info" : "cancel order 109 successily!",   
  "order_id" : 109,   
  "result" : 0
}

{   
  "info" : "order_id not found!",   
  "order_id" : 1,   
  "result" : 1
}

```