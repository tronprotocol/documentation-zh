# /wallet/getdelegatedresourceaccountindex

> **存量查询**：仅返回 Stake 1.0 存储的代理对手地址索引，对 V2 数据无效。源码无版本网关，可在 V2 启用后继续调用以查询历史 V1 仓位。新业务请使用 [`/wallet/getdelegatedresourceaccountindexv2`](../stake-v2/getdelegatedresourceaccountindexv2.md)。

查询账户作为出借方/接收方的代理对手地址列表（Stake 1.0）。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetDelegatedResourceAccountIndexServlet.java`
- Method：`GET` / `POST`
- Response：`protocol.DelegatedResourceAccountIndex`
- 支持固化接口：`/walletsolidity/getdelegatedresourceaccountindex`

## 请求参数

GET 从 URL 查询参数读取以下字段。POST 接受 JSON 请求体或 `application/x-www-form-urlencoded` 表单。省略 `value` 时返回 `{}`。

| 字段 | 方法 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| `value` | GET / POST | string | 否 | 要查询的账户地址 |
| `visible` | GET / POST | bool | 否 | 地址格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getdelegatedresourceaccountindex \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "value": "41dd791d6b49e190062d650e6a23c575510d35f2f9"
}
'
```

## 响应

| 字段 | 类型 | 说明 |
|---|---|---|
| `account` | string | 查询账户 |
| `fromAccounts` | repeated string | 向我代理资源的账户 |
| `toAccounts` | repeated string | 我向其代理资源的账户 |

响应示例（示例账户无 V1 代理对手，proto 默认空数组不序列化）：

```json
{
  "account": "41dd791d6b49e190062d650e6a23c575510d35f2f9"
}
```

存在 V1 代理对手时的响应：

```json
{
  "account":      "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "toAccounts":   ["4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a"]
}
```

对于任意 21 字节的查询地址，即使没有代理记录，响应仍包含 `account`。空的 `fromAccounts` / `toAccounts` 列表会被省略。地址为空或解码后长度不是 21 字节时，接口返回 `{}`。

### 异常响应

| 方法 | 触发条件 | 响应 |
|---|---|---|
| GET / POST | 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| POST | JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| POST | URL 编码的表单格式错误 | `{"Error": "INVALID form body"}` |
| GET / POST | `visible=true`，且长度为 34 个字符的地址含有非法 Base58 字符 | `{"Error": "INVALID address"}` |
| GET / POST | `visible=true`，且地址长度、校验和或解码后的地址前缀不正确 | `{}` |
| GET | `visible=false`，且地址无法按十六进制解码 | `{"Error": "internal server error"}` |
| POST | `visible=false`，且地址无法按十六进制解码 | `{"Error": "<line>:<column>: INVALID hex String"}` |
| POST | 其他 Protobuf 字段解码错误 | `{"Error": "<decoder message>"}` |
| GET / POST | 服务器内部异常 | `{"Error": "internal server error"}` |
