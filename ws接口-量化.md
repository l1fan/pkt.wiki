# 量化数据推送

+ [连接方式](#连接方式)
+ [如何订阅](#订阅)
+ [发送格式](#格式)
+ [返回数据](#返回)
    - [深度](#深度数据)
    - [实时价格](#实时价格数据)
    - [指数价格](#价格指数)
    - [资金费率](#资金费率)
+ [其他](#其他)
    - [API接口](#API接口)

| 交易所 |深度|价格|指数|资金费率|现货|交割|永续|备注|
|---|---|---|---|---|---|---|---|---|
|okex    |o|o|o|o|`usdt`|o|o| `usd`/`usdt` 合约币/金本位 |
|bybit   |o|o|o|o|x|x|`usd`/`usdt`| usdt只有btc |
|huobi   |o|o|o|o|`usdt`|`usd`|`usd`/`usdt`| 所有永续币种 |
|bitmex  |o|o|o|o|x|`usd`|`usd`| 交割 季度和次季|
|fbinance|o|o|o|o|`usdt`| `usd` |`usd`/`usdt`| 合约币种同官网 |
|coinbase|x|o|x|x|`usd`|x|x|`btcusd` |
|kraken  |x|o|x|x|`usd`|x|x|`btcusd` |
|bitstamp|x|o|x|x|`usd`|x|x|`btcusd` |

> 资金费率只在永续合约下存在
>
> GET `http://172.21.198.104:10812/binance/symbols` 获取币安USDT合约币种列表

## 连接方式
两种方式连接：
+ ws连接： `ws://172.21.198.104:10812/ws`
+ ~~redis连接：  `redis://172.21.198.104:6379`~~

## 订阅
ws订阅时发送如下json字符串, `chs`数组批量订阅，取消订阅时`subscribe`改为`unsubscribe` 
```json
{"op":"subscribe","chs":["okex:swap:depth:btcusd","bitmex:swap:trade:btcusd"]}  
``` 

redis订阅时使用`subscirbe`命令，也可以`psubscribe`使用通配符来批量订阅
```
redis-cli subscribe "okex:swap:depth:btcusd"
```
## 格式

频道格式 `交易所:交易类型:频道:交易对` , 均为小写

如 `okex:swap:depth:btcusd` , `huobi:this_week:depth:btcusd`
- 交易所： `okex`,`huobi`,`bybit`,`bitmex`,`fbinance`,`coinbase`,`kraken`,`bitstamp`
- 交易类型： 
    - `index` 指数
    - `this_week` 当周合约
    - `next_week` 次周合约
    - `quarter` 季度合约
    - `bi_quarter`次季度
    - `swap` 永续合约
    - `spot` 现货
- 频道： `depth` 深度,`trade` 交易
- 交易对: `btcusd` ... 等 


## 返回
返回格式统一为 `{"ch": "", "data":<数据>, "raw": <原始交易对信息> ,"ts":<数据转发时间> }`

- `ch` 频道, 即订阅时频道
- `data` 推送数据
- `raw`  交易所原始频道名(一般含交易对)
- `ts` 返回数据时的时间，与`data`中的`ts`不同
#### 深度数据
```json
{
 "ch": "okex:quarter:depth:btcusd",
 "data": {"asks": [[10010.9800,10],[10011.3900,15]],"bids":[[9999.9101,1],[9992.3089,2]],  "ts": 1581144270041}, 
 "raw": "futures/depth:BTC-USD-200214",
 "ts": 1581144270041 
}
```
- `asks` 卖盘，包含`[价格,挂单量]`列表，按价格升序排列
- `bids` 买盘，包含`[价格,挂单量]`列表，按价格降序排列
- `ts` 深度数据时间戳

#### 实时价格数据
```json
{
"ch": "okex:quarter:trade:btcusd",
"data": {"price": 10010, "vol": 100, "amt": 10000, "ts": 1581144270041},
"raw": "futures/trade:BTC-USD-200214",
"ts": 1581144270041
}
```
- `price` 最新交易价格
- `vol` 交易量(张)
- `amt` 交易金额(usd)

#### 价格指数
```json
{
"ch": "okex:index:ticker:btcusd",
"data": {"price": 12, "ts": 1581144270041}
}
```
- `price` 最新指数价格
- `ts` 指数价格更新时间

#### 资金费率
交易类型只能为`swap`，只有永续合约有资金费率
```json
{
"ch": "okex:swap:funding:btcusd",
"data": {"funding": 0.00022993, "estimated": 0.00019, "ts": 1581144270000}
}
```
- `funding` 当前资金费率
- `estimated` 下一期预测资金费率
- `ts` 资金费率结算时间

## 其他
### API接口
缓存推送的ws数据。可查询最新推送的价格，指数和资金费率。 暂不能查询深度
```
GET http://172.21.198.104:10812/api/cache?ch={ch}
```
参数:
- ch 要查询的数据频道， 格式同ws订阅

返回格式同ws推送