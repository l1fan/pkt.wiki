## 获取最新价格
服务器地址 `http://rest.bicoin.com.cn/onlykey`  

## API
- [最新价格](#获取最新价格和onlykey)
### 获取最新价格和onlykey
请求 `GET /ticker?exchangeName=Okex`  或者
```
POST /ticker
Content-type: application/json

{"exchangeName": Okex}
```
查询参数:
- `exchangeName`, 交易所名，`Okex`,`Huobi`,`Binance`,`Bybit`
- `dialog`,  为`true`时返回带`code`,`dialog`字段， 默认false

响应, 如果请求时`?dialog=false`，只返回`data`内容:
```json
{
    "code": 0,
    "data": [ {
            "key": "Okex_BTCTHISWEEK_USD",
            "l": 7309.00
     }, 
     ...],
    "dialog": {}
}
```