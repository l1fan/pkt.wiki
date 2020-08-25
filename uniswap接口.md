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
        "exchange": "uniswap"
    }
    ...
]
```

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
```
GET /price?symbol={BTC}&ts={second}
```
参数
- `symbol` 币种简称
- `ts` unix时间戳，单位秒

返回
```json
[
    {
        "time":1598316262,
        "price":11748.64,
        "symbol":"BTC",
        "fullname":"Bitcoin",
        "max":11766.25
    }
]
```
- `time` 时间戳
- `price` 该时间戳的价格
- `symbol` 币种
- `fullname` 币种全称
- `max` 从该时间戳到当前期间的最高价格