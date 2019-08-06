# Acquire Currency Rate

* Request description: acquire currency server time
* Request type: GET 
* Signature required: No
* Request Url:[http://119.3.65.40:3333/api/general/v1/time](https://api.coinex.com/v1/common/currency/rate)  
* Request parameter: 
  None
  
* Return value description: 

  | name | type | description |
  | :--- | :--- | :--- |
  | epoch | double | currency time , millseconds |


* Example: 

```
# Request
GET http://119.3.65.40:3333/api/general/v1/time
# Response
{
  "epoch": "1564982314.177",
  "info": "query successily!",
  "result": 0,
  "type": "time"
}