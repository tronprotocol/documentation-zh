# /wallet/getBrokerage

查询 SR 当前周期的分红比例（佣金）。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetBrokerageServlet.java`
- Method：`GET` / `POST`
- 支持固化接口：`/walletsolidity/getBrokerage`

## 请求参数

GET 从 URL 查询参数读取 `address`。使用 POST 时，请在 JSON 请求体或 URL 编码的表单中提供 `address`，并设置相应的 `Content-Type`。

| 字段 | 方法 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| `address` | GET / POST | string | 是 | SR 地址，使用 Base58Check 格式或以 `41` 开头的 42 位十六进制字符串 |
| `visible` | GET / POST | bool | 否 | 忽略此字段。节点自动识别地址格式。 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getBrokerage \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1"
}
'
```

## 响应

| 字段 | 类型 | 说明 |
|---|---|---|
| `brokerage` | int | 百分比（0–100），默认 20 |

响应示例（Nile，sr-15）：

```json
{ "brokerage": 100 }
```

`{"brokerage": 0}` 表示 SR 保留的奖励比例为 0%。如果地址有效但当前周期没有佣金记录，则返回 `{"brokerage": 20}`。

### 异常响应

| 方法 | 触发条件 | 响应 |
|---|---|---|
| GET / POST | 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| GET / POST | `address` 缺失、为空或仅包含空白字符，或地址格式不符合 Base58Check 或十六进制地址的要求 | `{"Error": "INVALID address"}` |
| POST | JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| GET / POST | 服务器内部异常 | `{"Error": "internal server error"}` |
