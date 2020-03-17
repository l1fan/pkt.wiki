# Websocket Server
启动后，后端会有一个websocket连接到交易所，并保持一直连接，订阅okex,huobi,bitmex....所有数据。

## 流程

```
前端1   前端2   前端3  ...
 |       |      |     |
    Websocker Server 
        wsclient
          |
     OKEx, Bitmex
```

## API接口
项目相当于websocket的桥接，不做过多的数据处理，发送的订阅请求和返回数据也基本按照官网格式(有区别的会在下方具体标明)

- [OKEx](#OKEx)
- [BITMEX](#Bitmex)
- [Huobi](#Huobi)
- [Binance](#Binance)
- [IX](#IX)
- [Bybit](#Bybit)
- [BFX](#BFX)

### OKEx
官方文档接口 https://www.okex.me/docs/zh/#futures_ws-all

使用时调用 `wss://ws.bicoin.com.cn/okex`  
订阅格式与官方一致,取消订阅`op`为`unsubscribe`  
```
{"op":"subscribe","args":["futures/ticker:BTC-USD-190927","swap/trade:BTC-USD-SWAP"]}
```   
支持订阅的频道 
- 指数价格 `index/ticker`
- 标记价格 `futures/mark_price` [返回](https://www.okex.me/docs/zh/#futures_ws-mark)
- 交割/永续价格 `futures/ticker` , `swap/ticker`   [返回格式](https://www.okex.me/docs/zh/#futures_ws-ticker)
- 交割/永续深度 `futures/depth5` , `swap/depth5`  [返回](https://www.okex.me/docs/zh/#futures_ws-depth5)
- 交割/永续K线 `futures/candle60s` ... `futures/candle604800s` , `swap/candle60s` ... `swap/candle604800s`  [参数及返回](https://www.okex.me/docs/zh/#futures_ws-candel)
- 交割/永续交易 `futures/trade` , `swap/trade`   [返回](https://www.okex.me/docs/zh/#futures_ws-trade)

> 可以通过http调用 `http://ws.bicoin.com.cn/api/okex?table=futures/ticker:BTC-USD-190927` 获取最新一次数据


### Bitmex
官方文档 https://www.bitmex.com/app/apiOverview

使用时调用 `wss://ws.bicoin.com.cn/bitmex`  
订阅格式
```json
{"op":"subscribe","args":["orderBook10:XBTUSD"]}
```
取消订阅`op`为`unsubscribe`    
支持订阅
- `instrument`
- 深度 `orderBook10`
- 交易 `trade`

> 可以通过http调用 `http://ws.bicoin.com.cn/api/bitmex?table=<订阅>` 获取最新一次数据  

### Huobi
官方文档 https://huobiapi.github.io/docs/spot/v1/cn/#websocket

使用时调用 `wss://ws.bicoin.com.cn/huobi`  
订阅格式
```json
{"sub": "market.btccny.kline.1min","id": "id1"}
``` 
取消订阅时`key`为`unsub`  
支持订阅
- `market.$symbol.detail`
- 深度 `market.$symbol.depth.step1`
- K线 `market.$symbol$.kline.$period$`
- 交易 `market.$symbol.trade.detail`

> 可以通过http调用 `http://ws.bicoin.com.cn/api/huobi?table=<订阅>` 获取最新一次数据

### Binance
官方文档 https://binance-docs.github.io/apidocs/futures/cn    

使用时调用 合约`wss://ws.bicoin.com.cn/fbinance` 
使用时调用 现货`wss://ws.bicoin.com.cn/binance`(暂停)   
订阅格式, 取消订阅时`method`为`UNSUBSCRIBE`
```
{"method": "SUBSCRIBE","params":["btcusdt@aggTrade","btcusdt@depth5"]}
```

支持订阅
- 市场ticker `<symbol>@ticker` [返回值](https://binance-docs.github.io/apidocs/futures/cn/#ticker)
- 最优挂单 `<symbol>@bookTicker` [返回值](https://binance-docs.github.io/apidocs/futures/cn/#symbol)
- 标记价格 `<symbol>@markPrice` [返回值](https://binance-docs.github.io/apidocs/futures/cn/#2feac0b7e2)
- 交易价格`<symbol>@aggTrade` [返回值](https://binance-docs.github.io/apidocs/futures/cn/#b14c7e3649)
- 5档深度 `<symbol>@depth5` [返回值](https://binance-docs.github.io/apidocs/futures/cn/#6ae7c2b506)
- K线 `<symbol>@kline_<interval>` [参数及返回值](https://binance-docs.github.io/apidocs/futures/cn/#k)

> 可以通过http调用 `https://ws.bicoin.com.cn/api/fbinance?table=<symbol>@markPrice` 获取最新一次数据

### Bibox
官方文档 https://github.com/Biboxcom/API_Docs/wiki/WS_API_Reference

使用时调用 `wss://ws.bicoin.com.cn/bibox`  
支持订阅
- 价格 `bibox_sub_spot_$pair_ticker`
- 深度 `bibox_sub_spot_$pair_depth`
- 交易 `bibox_sub_spot_$pair_deals`

### MXC



### IX
官方文档 https://github.com/sonsea/ix-API-Docs/blob/master/quotes_websocket_api.md

使用时调用 `wss://ws.bicoin.com.cn/ix`  
目前仅支持订阅永续合约 `FUTURE_BTCUSD` ,`FUTURE_ETHUSD`, `FUTURE_EOSUSD`      
订阅方式与官网不同, 建立连接后发送如下订阅信息，取消订阅时`op`为`unsubscribe`
```json
{"op":"subscribe","args":["orderbook:FUTURE_BTCUSD", ...]}
```
支持订阅
- 资金费率 `fee:FUTURE_BTCUSD`
- 标记价格 `ticker:MARKET_BTCUSD`  
- 价格 `ticker:FUTURE_BTCUSD`    [返回值](https://github.com/sonsea/ix-API-Docs/blob/master/quotes_websocket_api.md#%E6%8A%A5%E4%BB%B7%E9%A2%91%E9%81%93)
- K线 `history/{period}:FUTURE_BTCUSD`  [参数及返回值](https://github.com/sonsea/ix-API-Docs/blob/master/quotes_websocket_api.md#%E5%91%A8%E6%9C%9F%E9%A2%91%E9%81%93)
- 深度 `orderbook:FUTURE_BTCUSD`  [返回值](https://github.com/sonsea/ix-API-Docs/blob/master/quotes_websocket_api.md#%E8%AE%A2%E5%8D%95%E9%A2%91%E9%81%93)
- 交易 `deal:FUTURE_BTCUSD`   [返回值](https://github.com/sonsea/ix-API-Docs/blob/master/quotes_websocket_api.md#%E6%88%90%E4%BA%A4%E9%A2%91%E9%81%93)

> GET `http://ws.bicoin.com.cn/api/ix?table=<订阅>` 获取最新一次数据,`table`参数为ws相应的订阅    
> GET `http://ws.bicoin.com.cn/api/ix?table=change24h` 获取所有交易对24小时涨跌幅，返回值 `symbol`:交易对，`name`:交易对名,`change`:24小时涨跌幅    


### Bybit
官方文档 https://github.com/bybit-exchange/bybit-official-api-docs/blob/master/zh_cn/websocket.md  

使用时连接 `wss://ws.bicoin.com.cn/bybit`  
目前仅支持订阅合约币种 `BTCUSD` ,`ETHUSD`, `EOSUSD`,`XRPUSD`    
订阅时发送json字符串，取消订阅时`op`为`unsubscribe`. 如:
```json
{"op": "subscribe", "args": ["orderBook25.BTCUSD"]}
```
订阅频道
- 价格/标记/指数 `instrument_info.100ms`   如: `instrument_info.100ms.BTCUSD`   [返回值](https://github.com/bybit-exchange/bybit-official-api-docs/blob/master/zh_cn/websocket.md#instrument)
- 深度 `orderBook25`    如: `orderBook25.BTCUSD`    [返回值](https://github.com/bybit-exchange/bybit-official-api-docs/blob/master/zh_cn/websocket.md#orderBook25)
- K线 `kline`    如: `kline.BTCUSD.1m`     [参数和返回值](https://github.com/bybit-exchange/bybit-official-api-docs/blob/master/zh_cn/websocket.md#kline)
- 交易 `trade`    如: `trade.BTCUSD`    [返回值](https://github.com/bybit-exchange/bybit-official-api-docs/blob/master/zh_cn/websocket.md#trade)

> GET `http://ws.bicoin.com.cn/api/bybit?table=instrument_info.100ms.BTCUSD` 获取最新一次数据, `table`参数为ws相应的订阅      


### BFX
[文档](https://note.youdao.com/ynoteshare1/index.html?id=fdabc1094b555daa1e2efc7b50b18676&type=note)  
    
使用时连接 `wss://ws.bicoin.com.cn/bfx`    
订阅时发送json字符串，只支持合约, 取消订阅时将 `sub` 改为 `unsub`  
- 价格/指数 `{"sub":"trade.contract.btc"}` 交易对只有btc, 返回的订阅数据里`tickersdata` 字段里有所有币种的价格和指数
    + 交易对及名称接口 `GET https://www.bfx.nu/commonApi/symbols.do?type=contract`
    + 资金费率 `GET https://www.bfx.nu/fundingFeeRateApi/singleFeeRate.do?symbol=btc`
    + 价格api接口 `GET https://www.bfx.nu/futuresApi/tickersData.do?type=contract&symbol=btc`   
      返回值`data`里是一*字符串*， 如果不传`type`,`symbol`参数则返回是和`tickerdata`一样的内容
- 深度 `{"sub":"market.{symbol}.depth.step0"}`  
- K线 `{"sub":"kline.contract.{symbol}.{period}"}`  `period`值查看文档

> GET `http://ws.bicoin.com.cn/api/bfx?table=market.btc.depth.step0` 获取最新一次数据，`table`参数为ws相应的订阅   
> GET `http://ws.bicoin.com.cn/api/bfx?table=singleFeeRate.btc` 获取币种资金费率      
> GET `http://ws.bicoin.com.cn/api/bfx?table=change24h` 获取所有交易对24小时涨跌幅，返回值 `symbol`:交易对，`name`:交易对名,`change`:24小时涨跌幅     