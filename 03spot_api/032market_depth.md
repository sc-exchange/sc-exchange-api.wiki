# Acquire Asset Config

* Request description: acquire asset config
* Request type: GET 
* Signature required: No
* Request Url:[http://119.3.65.40:3333/api/spot/v1/get_depth?symbol=BTC_USDT&limit=5](https://api.coinex.com/v1/common/asset/config)  
* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- |
  | symbol | string | coin pair name|
  | limit | int | the limit num of the return msg|

  
* Return value description: 

  | name | type | description |
  | :--- | :--- | :--- |
  | symbol | string | coin pair name|
  | timestamp | double | the time of the server list|
  | type | string | the return method|
  | bids | array | the array of the price,volume|
  | asks | array | the array of the price,volume|
  | bids.price | double | the price of the bid,ask|
  | bids.volume | double | the volume of the bid,ask|


* Example: 

```
# Request
GET http://119.3.65.40:3333/api/spot/v1/get_depth?symbol=BTC_USDT&limit=5


# Response
{
  "asks": [
    {
      "price": "10522.923000",
      "volume": "0.024000"
    },
    {
      "price": "10522.924000",
      "volume": "0.024000"
    },
    {
      "price": "10522.925000",
      "volume": "0.024000"
    },
    {
      "price": "10522.926000",
      "volume": "0.024000"
    },
    {
      "price": "10522.927000",
      "volume": "0.024000"
    }
  ],
  "bids": [
    {
      "price": "10500.019000",
      "volume": "0.011000"
    },
    {
      "price": "10499.608000",
      "volume": "0.006000"
    },
    {
      "price": "10499.607000",
      "volume": "0.006000"
    },
    {
      "price": "10499.606000",
      "volume": "0.006000"
    },
    {
      "price": "10499.605000",
      "volume": "0.006000"
    }
  ],
  "symbol": "BTC_USDT",
  "timestamp": 1564986753.123,
  "type": "push.tick"
}

```