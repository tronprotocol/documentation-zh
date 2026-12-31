# /wallet/gettransactioncountbyblocknum

返回某区块高度包含的交易数。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetTransactionCountByBlockNumServlet.java`
- Method：`GET` / `POST`
- Request：`api.NumberMessage`
- 支持固化接口：`/walletsolidity/gettransactioncountbyblocknum`

## 请求参数

GET 从 URL 查询参数读取以下字段。POST 接受 JSON 请求体或 `application/x-www-form-urlencoded` 表单。

| 字段 | 方法 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| `num` | GET | int64 | 是 | 区块高度 |
| `num` | POST | int64 | 否 | 区块高度；Protobuf 默认值为 `0` |
| `int64_as_string` | GET | bool | 否 | 仅 GET；为 `true` 时将 `count` 作为 JSON 字符串返回 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/gettransactioncountbyblocknum \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{ "num": 66987565 }
'
```

## 响应

| 字段 | 类型 | 说明 |
|---|---|---|
| `count` | int64 | 该区块的交易数；区块不存在返回 0 |

响应示例：

```json
{ "count": 4 }
```

使用 GET 请求并添加 `?int64_as_string=true` 时：

```json
{ "count": "4" }
```

### 异常响应

| 方法 | 触发条件 | 响应 |
|---|---|---|
| GET / POST | 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| GET | `num` 缺失或不是有效的 `int64` 整数 | `{"Error": "internal server error"}` |
| POST | JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| POST | URL 编码的表单格式错误 | `{"Error": "INVALID form body"}` |
| POST | Protobuf 字段解码失败 | `{"Error": "<decoder message>"}` |
| GET / POST | 服务器内部异常 | `{"Error": "internal server error"}` |
