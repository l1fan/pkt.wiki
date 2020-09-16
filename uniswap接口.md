# uniswap

官网数据地址： https://uniswap.info/home

提供有graphql接口  https://thegraph.com/explorer/subgraph/uniswap/uniswap-v2


# 接口

服务器地址 http://172.16.8.120:10300

- [搜索币种](#搜索币种)
- [K线](#K线)
- [价格](#价格)

### 搜索币种
```
GET /coins?key={key}
```
参数
- `key` 关键字, `:key:`只匹配简称，相当于=

返回 
```json
[
    {
        "symbol": "WBTC",
        "name": "Wrapped BTC",
        "logo": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0x2260FAC5E5542a773Aa44fBCfeDf7C193bc2C599/logo.png",
        "price_usd": 11825.64126731694,
        "percent_change_utc0": 0.01578763713172049,
        "volume_24h_usd": 1001065.2640477903,
        "price_update_at": 1597996879753,
        "exchange": "uniswap",
        "market_cap": 8743234.234  //市值
    }
    ...
]
```
获取所有币种
```
GET /allcoins
```
无参数
返回结果参考上面

### K线
```
GET /klines?symbol={btc}
```
参数
- `symbol` 币种简称，暂不支持全称

返回最新的360根1小时K线， 一共15天。 3天取后72根，7天取后168根
```json
[
    {
        "ts": 1597791600,
        "p": 11956.69,
        "h": 12056.22,
        "vol": 24627880.77
    },
    {
        "ts": 1597795200,
        "p": 11990.89,
        "h": 11999.76,
        "vol": 21621428.22
    }, 
    ...
]
```
- `ts` k线时间戳，单位秒
- `p`  价格， 单位USD
- `h`  最高价
- `vol` 成交量，单位USD

### 价格

获取某个时间的价格
```
GET /price?symbol={BTC}&ts={second}
```
参数
- `symbol` 币种简称，查询多个币种价格用逗号分隔,如:BTC,ETH,EOS
- `ts` unix时间戳，单位秒


返回
```json
[
    {
        "time":1598316262,
        "price":11748.64,
        "symbol":"BTC",
        "fullname":"Bitcoin",
    },
    {
        "time":1598316262,
        "price":389.02,
        "symbol":"ETH",
        "fullname":"Ethereum",
    }
]
```


获取从某个时间到现在，期间的最高价格
```
GET /maxprice?symbol={BTC}&ts={second}
```

参数
- `symbol` 币种简称
- `ts` unix时间戳，单位秒

价格和最高价格分别的返回结果 

```json
[
    {
        "time":1598316262,
        "max":11748.64,
        "symbol":"BTC",
        "fullname":"Bitcoin",
    }
]
```
- `price` 时间戳参数之前，离其最近的价格
- `max` 从时间戳参数到当前期间的最高价格
- `time` 价格/最高价所在的时间戳，非参数时间戳
- `symbol` 币种
- `fullname` 币种全称

