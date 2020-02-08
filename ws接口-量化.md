# 量化数据推送

+ [连接方式](#连接方式)
+ [订阅数据](#订阅)
+ [返回数据](#返回)
    - [深度](#深度数据)
    - [实时价格](#)
+ [其他](#其他)

## 连接方式
两种方式连接：
+ ws连接： `ws://172.:10812`
+ redis连接：  `redis://172.:6379`

## 订阅
ws订阅时发送如下json字符串, 取消订阅时`subscribe`改为`unsubscribe` 
```json
{"op":"subscribe","chs":["okex:swap:depth:btc-usd"]}  
``` 

redis订阅时使用`subscirbe`命令，也可以`psubscribe`使用通配符来批量订阅
```
redis-cli subscribe "okex:swap:depth:btc-usd"
```

频道格式 `交易所:交易类型:频道:交易对` , 均为小写

如 `okex:swap:depth:btc-usd` , `huobi:future:depth:btc-usd-thisweek`
- 交易所： `okex`,`huobi`,`bybit`,`bitmex`
- 交易类型： `futures`交割合约,`swap`永续合约,`spot`现货
- 频道： `depth`深度,`trade` 交易
- 交易对: `btc-usd`, `btc-usd-thisweek` 交易对后缀`thisweek`当周，`nextweek`次周，`quarter`季度


## 返回
返回格式统一为 `{"ch": "", "data":<数据>, "raw": <原始交易对信息> ,"ts":<数据转发时间> }`

- `ch` 频道, 即订阅时频道
- `data` 推送数据
- `raw`  交易所原始频道名(一般含交易对)
- `ts` 返回数据时的时间，与`data`中的`ts`不同
#### 深度数据
```json
{"ch": "okex:futures:depth:btc-usd-thisweek",
 "data": {"asks": [[10010.9800,10],[10011.3900,15]],"bids":[[9999.9101,1],[9992.3089,2]],  "ts": 1581144270041}, 
 "raw": "futures/depth:BTC-USD-200214",
 "ts": 1581144270041 }
```
- `asks` 卖盘，包含`[价格,挂单量]`列表，按价格升序排列
- `bids` 买盘，包含`[价格,挂单量]`列表，按价格降序排列
- `ts` 深度数据时间戳

#### 实时价格数据
TODO


## 其他