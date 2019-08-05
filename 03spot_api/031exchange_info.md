# Acquire Asset Config

* Request description: acquire asset config
* Request type: GET 
* Signature required: No
* Request Url:[http://119.3.65.40:3333/api/spot/v1/exchange_info](https://api.coinex.com/v1/common/asset/config)  
* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | coin_type | String | No | Coin type, e.g. BCH. If no coin_type is entered, the asset config of all the supported coins/tokens will be returned. If coin_type is provided, the asset config of the specific coin/token will be sent back instead.|

  
* Return value description: 

  | name | type | description |
  | :--- | :--- | :--- |
  | can_deposit | bool | coin type deposit status|
  | can_withdraw | bool | coin type withdraw status |
  | deposit_least_amount | String | deposit least amount |
  | withdraw_least_amount | String | withdraw least amount |
  | withdraw_tx_fee | String | withdraw tx fee |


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