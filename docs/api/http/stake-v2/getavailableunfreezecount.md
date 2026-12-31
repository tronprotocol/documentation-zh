# /wallet/getavailableunfreezecount

查询账户剩余可发起解冻次数（Stake 2.0 一个账户最多有 32 个解冻进行中）。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetAvailableUnfreezeCountServlet.java`
- Method：`GET` / `POST`
- Response：`api.GetAvailableUnfreezeCountResponseMessage`
- 支持固化接口：`/walletsolidity/getavailableunfreezecount`

## 请求参数

GET 先检查 URL 查询参数 `ownerAddress`，再检查 `owner_address`。POST 从 JSON 请求体或 `application/x-www-form-urlencoded` 表单读取 `owner_address`，忽略 `ownerAddress`。未提供地址时，两种方法均返回 `{}`。

| 字段 | 方法 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| `owner_address` | GET / POST | string | 否 | 账户地址 |
| `visible` | GET / POST | bool | 否 | 地址格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getavailableunfreezecount \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9"
}
'
```

## 响应

| 字段 | 类型 | 说明 |
|---|---|---|
| `count` | int64 | 剩余可解冻次数 |

只有尚未到期的解冻申请才计入 32 笔的上限。剩余可申请次数为零或账户不存在时，接口返回 `{}`。

响应示例（无未到期解冻申请，全部 32 次额度可用）：

```json
{ "count": 32 }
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
| POST | `visible=true` 时，`owner_address` 不是有效的 Base58Check 地址（含有非法字符，或长度、校验和、解码后的地址前缀不正确） | `{"Error": "<line>:<column>: invalid address for field: protocol.GetAvailableUnfreezeCountRequestMessage.owner_address"}` |
| POST | `visible=false`，且地址无法按十六进制解码 | `{"Error": "<line>:<column>: INVALID hex String"}` |
| POST | 其他 Protobuf 字段解码错误 | `{"Error": "<decoder message>"}` |
| GET / POST | 服务器内部异常 | `{"Error": "internal server error"}` |
