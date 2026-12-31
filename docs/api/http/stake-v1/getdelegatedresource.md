# /wallet/getdelegatedresource

> **存量查询**：仅返回 Stake 1.0 存储的代理记录，对 V2 数据无效。源码无版本网关，可在 V2 启用后继续调用以查询历史 V1 仓位。新业务请使用 [`/wallet/getdelegatedresourcev2`](../stake-v2/getdelegatedresourcev2.md)。

查询 from→to 之间所有的资源代理记录（Stake 1.0）。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetDelegatedResourceServlet.java`
- Method：`GET` / `POST`
- Response：`api.DelegatedResourceList`
- 支持固化接口：`/walletsolidity/getdelegatedresource`

## 请求参数

GET 从 URL 查询参数读取以下字段。POST 接受 JSON 请求体或 `application/x-www-form-urlencoded` 表单。查询资源代理记录时，请同时提供 `fromAddress` 和 `toAddress`。缺少任一地址时返回 `{}`。

| 字段 | 方法 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| `fromAddress` | GET / POST | string | 否 | 资源出借方地址 |
| `toAddress` | GET / POST | string | 否 | 资源接收方地址 |
| `visible` | GET / POST | bool | 否 | 地址格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getdelegatedresource \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "fromAddress": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "toAddress":   "4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a"
}
'
```

## 响应

| 字段 | 类型 | 说明 |
|---|---|---|
| `delegatedResource` | repeated DelegatedResource | 代理记录列表 |

`DelegatedResource` 字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| `from` | string | 出借方 |
| `to` | string | 接收方 |
| `frozen_balance_for_bandwidth` | int64 | 代理给对方的带宽冻结量 |
| `frozen_balance_for_energy` | int64 | 代理给对方的能量冻结量 |
| `expire_time_for_bandwidth` | int64 | 带宽代理到期时间 |
| `expire_time_for_energy` | int64 | 能量代理到期时间 |

响应示例（示例账户在 Nile 上无 V1 代理记录，返回空对象）：

```json
{}
```

存在 V1 代理记录时的响应：

```json
{
  "delegatedResource": [
    {
      "from": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
      "to":   "4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a",
      "frozen_balance_for_energy": 1000000000,
      "expire_time_for_energy":    1700000000000
    }
  ]
}
```

### 异常响应

| 方法 | 触发条件 | 响应 |
|---|---|---|
| GET / POST | 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| POST | JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| POST | URL 编码的表单格式错误 | `{"Error": "INVALID form body"}` |
| GET | `visible=true`，且长度为 34 个字符的地址含有非法 Base58 字符 | `{"Error": "INVALID address"}` |
| GET | `visible=true`，且地址长度、校验和或解码后的地址前缀不正确 | `{}` |
| GET | `visible=false`，且地址无法按十六进制解码 | `{"Error": "internal server error"}` |
| POST | `visible=true` 时，`fromAddress` 或 `toAddress` 不是有效的 Base58Check 地址（含有非法字符，或长度、校验和、解码后的地址前缀不正确） | `{"Error": "<line>:<column>: invalid address for field: protocol.DelegatedResourceMessage.<field>"}` |
| POST | `visible=false`，且地址无法按十六进制解码 | `{"Error": "<line>:<column>: INVALID hex String"}` |
| POST | 其他 Protobuf 字段解码错误 | `{"Error": "<decoder message>"}` |
| GET / POST | 服务器内部异常 | `{"Error": "internal server error"}` |
