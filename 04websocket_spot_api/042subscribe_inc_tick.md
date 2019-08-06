## K line data API

* #### Acquire inc_tick

```
#Example


#Request
{
  "type":"subscribe.inc_tick" , 
  "detail":{"symbol":"BTC_USDT"}, 
  "unique":"abcd"
}
#Response


1.When subscribe success, the data like below
{   
  "info" : "subscribe successily!",   
  "result" : 0,   
  "type" : "subscribe.inc_tick",   
  "unique" : "abcd"
}


{   
  "asks" : [  
      [ 10522.9230, -0.0240 ],      [ 10522.9240, -0.0240 ],
      [ 10522.9250, -0.0240 ],      [ 10522.9260, -0.0240 ],   
      [ 10522.9270, -0.0240 ],      [ 10522.9280, -0.0240 ],  
      [ 10522.9290, -0.0240 ],      [ 10522.930, -0.0240 ],    
      [ 10522.9310, -0.0240 ],      [ 10522.9320, -0.0240 ],     
      [ 10523.0230, -0.340 ],       [ 10523.0240, -0.340 ],    
      [ 10523.0250, -0.3410 ],      [ 10523.0260, -0.3410 ],    
      [ 10523.0270, -0.3410 ],     
      [ 10523.0280, -0.05700000000000016 ],      [ 10523.0290, -0.3410 ],   
      [ 10523.030, -0.3410 ],      [ 10523.0310, -0.3410 ],     
      [ 10523.0320, -0.3410 ]   
  ],   
  "bids" : [ 
      [ 10500.0190, 0.0110 ],  
      [ 10499.6080, 0.0060 ],      [ 10499.6070, 0.0060 ],  
      [ 10499.6060, 0.0060 ],      [ 10499.6050, 0.0060 ],     
      [ 10499.6040, 0.0060 ],      [ 10499.6030, 0.0060 ],      
      [ 10499.6020, 0.0060 ],      [10499.6010, 0.0060 ],   
      [ 10499.60, 0.0060 ],      [ 10499.5990, 0.0030 ],
      [ 3000.0, 0.10 ]   
  ],  
  "symbol" : "BTC_USDT",   
  "type" : "query.inc_depth"
}


{
  "symbol":"BTC_USDT",
  "price":10500,
  "volume":0.01,
  "type":"push.inc_depth"
}

{
  "symbol":"BTC_USDT",
  "price":10500,
  "volume":-0.01,
  "type":"push.inc_depth"
}

{
  "symbol":"BTC_USDT",
  "price":10510,
  "volume":-0.05,
  "type":"push.inc_depth"
}

2. when subscribe failed , the data is below

{   
  "info" : "subscribe failed!",   
  "result" : 1,   
  "type" : "subscribe.inc_tick",   
  "unique" : "abcd"
}


```
