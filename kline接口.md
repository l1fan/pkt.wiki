# K线 API

请求地址 `http://rest.bicoin.com.cn`

- [获取交易所列表](#获取交易所列表)
- [获取交易对列表](#获取交易对列表)
- [获取K线周期](#获取K线周期列表unstable)
- [获取K线](#获取K线)
- [获取量化K线](#获取量化K线)

## 获取交易所列表
GET `exchanges`  
无参数

## 获取交易对列表
GET `symbols/{exchange}`    
参数
- `exchange` 交易所名

返回值
- 参考OKEX官网 https://www.okex.me/docs/zh/#futures-contract_information


## 获取K线周期列表(unstable)
GET `kline/period`    
无参数

## 获取K线
GET `kline/{exchange}/{symbol}`  
路径参数
- `exchange` 交易所名， 可通过交易所列表获取
- `symbol` 交易对，可通过交易对列表获取 如：`BTC-USD-交割日期`/`BTC-USD-this_week` ,`BTC—USD-SWAP`

查询参数，均为可选
- `period` k线周期，秒为单位。 默认60，即1分钟K线 可通过K线周期接口获取
- `count` K线数量，默认返回200根，最多一次500
- `start` 开始时间戳，秒为单位。当只传start时为start时间后的count根
- `end`  结束时间戳，秒为单位。当只传end时为end时间前的count根。默认为当前时间

返回值
- 数组按顺序为 `[时间戳s,开盘价,最高价,最低价,收盘价,交易量(张/个),交易额]`

## 获取量化K线
GET `kmagic/{exchange}/{symbol}`    
路径参数同K线    
查询参数
- `type` mct_finger, mct_nine, mct_line
- `period`
- `count`