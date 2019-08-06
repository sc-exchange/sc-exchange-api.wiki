# Acquire Asset Config

* Request description: acquire asset config
* Request type: POST 
* Signature required: Yes
* Request Url:[http://119.3.65.40:3333/api/spot/v1/balance](https://api.coinex.com/v1/common/asset/config)  
* Request parameter: 

  | name | type | required | description |

  
* Return value description: 

  | name | type | description |
  | :--- | :--- | :--- |
  | type | string | the return method |
  | result | int | the result info type |
  | info | string | the return msg of the method|
  | data | array | the array of the position|


* Example: 

```
# Request
POST http://119.3.65.40:3333/api/spot/v1/balance

params:{}

headers:{
"Content-Type":  "application/json"
"SC_ACCESS_KEY":  "hWizJcxsuoJ9KVwAddovyjAwNiJzevuLwhXervsvg"
"SC_ACCESS_SIGN":  "lbt2EEhV94IZf9R4SQ/mKRqguX1gSfl79EKVVN1UDB0="
"SC_ACCESS_TIMESTAMP":  "1564973587.68"
"SC_ACCESS_PASSPHRASE":  "passphrase"
"SC_ACCESS_FROM":  "API"
}


# Response
{   
  "data" : [
        { 
                "BTC" : { 
                           "frozen" : 19.0850,
                            "total" : 100000001000.0     
                        }      
                },      
        {         
                 "USDT" : {
                            "frozen" : 16014.005780,  
                            "total" : 100000001000.0        
                 }      
        }
  ],   
  "info" : "query balance successily!", 
  "result" : 0,
  "type" : "balance"
}

{   
  "info" : "balance failed!  sign is not right!",   
  "result" : 2,   
  "type" : "balance"
}
```