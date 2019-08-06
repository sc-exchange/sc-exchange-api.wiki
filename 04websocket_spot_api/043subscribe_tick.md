## K line data API

* #### Acquire tick

```
#Example


#Request
{
  "type":"subscribe.tick" , 
  "detail":{"symbol":"BTC_USDT"}, 
  "unique":"abcd"
}
#Response


1.When subscribe success, the data like below
{   
  "info" : "subscribe successily!",   
  "result" : 0,   
  "type" : "subscribe.tick",   
  "unique" : "abcd"
}


{   
  "asks" : [
        {         "price" : "10523.028000",         "volume" : "-0.284000"      },  
        {         "price" : "10523.029000",         "volume" : "-0.341000"      },
        {         "price" : "10523.030000",         "volume" : "-0.341000"      }, 
        {         "price" : "10523.031000",         "volume" : "-0.341000"      },
        {         "price" : "10523.032000",         "volume" : "-0.341000"      }   
  ],   
  "bids" : [ 
       {         "price" : "10500.019000", "volume" : "0.011000"      },   
       {         "price" : "10499.608000", "volume" : "0.006000"      },   
       {         "price" : "10499.607000", "volume" : "0.006000"      },   
       {         "price" : "10499.606000", "volume" : "0.006000"      },   
       {         "price" : "10499.605000", "volume" : "0.006000"      }   
  ],   
  "symbol" : "BTC_USDT",   
  "timestamp" : 1565054235,   
  "type" : "push.tick"
}

2. when subscribe failed , the data is below
{   
  "info" : "subscribe failed!",   
  "result" : 1,   
  "type" : "subscribe.tick",
  "unique" : "abcd"
}


```
