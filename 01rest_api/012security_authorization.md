# API Invocation Instruction
1. All requests based on the Http protocol .
2. All input and output data are in JSON format.
3. Visit Root URL: http://119.3.65.40:3333
4. Signature is required for Account API and trading API related interfaces. The signature data is placed in the authorization header of the HTTP header and authorization is the signature result string. No signature is required for market API related interfaces.
5. **Rate limit: Please refer to the specific instruction of each interface. The general speed limit of  the sockets is 60 times per 2 seconds per apikey (for Trading and Account API); no limit on Market API**

## Acquire access\_id and secret\_key

Sign in to [Sc-Exchange] before invoking API and get Acquire access\_id/secret\_key in **Account** &gt; **API**.

> access\_id: To mark identity of API invoker 
> 
> secret\_key: Key to sign the request parameters 


**Note: access\_id/secret\_key is equivalent to your account/password. For your asset security, please keep it safe and change it regularly. Once lost, please sign in to CoinEx for reset.**

## 1.Examples

Request parameters should include access\_id and all parameters need to be signed.

E.g. Relevant parameters of a request are as follows: 

_POST_:

Example1 get_balance:
```
path : '/api/spot/v1/balance'
params : ""
```

```
headers:{
"Content-Type":  "application/json"
"SC_ACCESS_KEY":  "hWizJcxsuoJ9KVwAddovyjAwNiJzevuLwhXervsvg"
"SC_ACCESS_SIGN":  "lbt2EEhV94IZf9R4SQ/mKRqguX1gSfl79EKVVN1UDB0="
"SC_ACCESS_TIMESTAMP":  "1564973587.68"
"SC_ACCESS_PASSPHRASE":  "passphrase"
"SC_ACCESS_FROM":  "API"

}


```


Example2
```
path : '/api/spot/v1/trade/limit'
params: volume=2&price=2000&unique=abc&type=buy&symbol=BTC_USDT
```
```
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
```

Example3

_GET_:
```
full_url: http://192.168.1.114:34567/api/spot/v1/get_depth?symbol=BTC_USDT&limit=5
path: /api/spot/v1/get_depth
params: symbol=BTC_USDT&limit=5
```

GET:
```
No headers required!
{
    "symbol": "BTC_USDT",
    "limit":5
}; 
```

#### 2.Generate String To Sign

when we have one params, we should do that to get one sign:

make one params json to one String

```
params {
  'volume': 2, 'price': 2000, 'unique': 'abc', 'type': 'buy', 'symbol': 'BTC_USDT'
}

=========>

make it: volume=2&price=2000&unique=abc&type=buy&symbol=BTC_USDT
```


then use hamcd-sha256 algorithm to make sign:
```
apikey = "your apikey"
secretkey = "your secret key"
passphrase = "your passphrase"
request_path = /api/spot/v1/trade/limit
method = 'POST'
timestamp = time.time()   #  1564974370.67
body = "volume=2&price=2000&unique=abc&type=buy&symbol=BTC_USDT"
message = str(timestamp) + str.upper(method) + request_path + str(body)
sign = hmac.new(bytes(secretkey, encoding='utf8'), bytes(message, encoding='utf-8'), digestmod='sha256')

# passphrase is that the message we get from api
headers={
  "Content-Type":  "application/json"
  "SC_ACCESS_KEY":  apikey
  "SC_ACCESS_SIGN":  sign
  "SC_ACCESS_TIMESTAMP":  timestamp
  "SC_ACCESS_PASSPHRASE":  passphrase
  "SC_ACCESS_FROM":  "API"
}
```

