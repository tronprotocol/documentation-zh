# /wallet/gettransactionfrompending

从待打包池（pending）按交易 ID 取交易。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetTransactionFromPendingServlet.java`
- Method：`GET` / `POST`
- Request：`api.BytesMessage`

## 请求参数

GET 从 URL 查询参数读取以下字段。POST 接受 JSON 请求体或 `application/x-www-form-urlencoded` 表单。

| 字段 | 方法 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| `value` | GET / POST | string | 是 | 十六进制交易 ID（32 字节） |
| `visible` | GET / POST | bool | 否 | 地址、文本字段格式 |

示例：

```bash
# 先调用 /wallet/gettransactionlistfrompending 取一个 pending 中的 txID 替换下面的 value
curl --request POST \
     --url https://nile.trongrid.io/wallet/gettransactionfrompending \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "value": "7a265c89822d2dd9ee2187a728db3f273784943d588fd7b79ce972fc14a3f1de"
}
'
```

## 响应

返回 `protocol.Transaction`（结构同 [`/wallet/gettransactionbyid`](gettransactionbyid.md)）。

响应示例（pending 池中的合约调用，与 `gettransactionbyid` 同结构）：

```json
{
  "signature": ["..."],
  "txID": "<待打包交易 ID>",
  "raw_data": {
    "contract": [ /* 见 /wallet/gettransactionbyid 示例 */ ],
    "ref_block_bytes": "...",
    "ref_block_hash": "...",
    "expiration": 1777445400000,
    "timestamp": 1777445307000
  },
  "raw_data_hex": "..."
}
```

> Pending 内的交易很快会被打包（≈ 3 秒），实测时大概率瞬间从 pending 消失，因此调用很可能直接返回 `{}`。

不在 pending 中（已打包或已失效）返回 `{}`。

### 异常响应

| 方法 | 触发条件 | 响应 |
|---|---|---|
| GET / POST | 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| GET | `value` 无法按十六进制解码 | `{"Error": "internal server error"}` |
| POST | `value` 无法按十六进制解码 | `{"Error": "<line>:<column>: INVALID hex String"}` |
| GET / POST | `value` 缺失或解码后的长度不为 32 字节 | `{"Error": "internal server error"}` |
| POST | JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| POST | URL 编码的表单格式错误 | `{"Error": "INVALID form body"}` |
| POST | Protobuf 字段解码失败 | `{"Error": "<decoder message>"}` |
| GET / POST | 服务器内部异常 | `{"Error": "internal server error"}` |
