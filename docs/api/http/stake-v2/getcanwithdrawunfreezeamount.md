# /wallet/getcanwithdrawunfreezeamount

查询指定时间点账户可提取的解冻金额（Stake 2.0）。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetCanWithdrawUnfreezeAmountServlet.java`
- Method：`GET` / `POST`
- Response：`api.CanWithdrawUnfreezeAmountResponseMessage`
- 支持固化接口：`/walletsolidity/getcanwithdrawunfreezeamount`

## 请求参数

GET 从 URL 查询参数读取以下字段。POST 接受 JSON 请求体或 `application/x-www-form-urlencoded` 表单。缺少 `owner_address` 时，两种方法均返回 `{}`。

| 字段 | 方法 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| `owner_address` | GET / POST | string | 否 | 账户地址 |
| `timestamp` | GET / POST | int64 | 否 | 截止时间戳（毫秒）；缺省或为 `0` 时使用最新区块时间；为负返回 `{}` |
| `visible` | GET / POST | bool | 否 | 地址格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getcanwithdrawunfreezeamount \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "timestamp":     1900000000000
}
'
```

## 响应

| 字段 | 类型 | 说明 |
|---|---|---|
| `amount` | int64 | 截至该时间戳可提取的解冻总额（sun）。可提取金额为零时，节点省略 `amount` 字段。 |

截至指定时间没有可提取的资金时，节点返回空对象。

```json
{}
```

截至指定时间可提取 1,500 TRX 时，节点以 sun 为单位返回该金额。

```json
{"amount": 1500000000}
```

### 异常响应

| 方法 | 触发条件 | 响应 |
|---|---|---|
| GET / POST | 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| POST | JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| POST | URL 编码的表单格式错误 | `{"Error": "INVALID form body"}` |
| GET | `timestamp` 无法解析为 int64 | `{"Error": "internal server error"}` |
| GET | `visible=true`，且长度为 34 个字符的地址含有非法 Base58 字符 | `{"Error": "INVALID address"}` |
| GET | `visible=true`，且地址长度、校验和或解码后的地址前缀不正确 | `{}` |
| GET | `visible=false`，且地址无法按十六进制解码 | `{"Error": "internal server error"}` |
| POST | `visible=true` 时，`owner_address` 不是有效的 Base58Check 地址（含有非法字符，或长度、校验和、解码后的地址前缀不正确） | `{"Error": "<line>:<column>: invalid address for field: protocol.CanWithdrawUnfreezeAmountRequestMessage.owner_address"}` |
| POST | `visible=false`，且地址无法按十六进制解码 | `{"Error": "<line>:<column>: INVALID hex String"}` |
| POST | 其他 Protobuf 字段解码错误 | `{"Error": "<decoder message>"}` |
| GET / POST | 服务器内部异常 | `{"Error": "internal server error"}` |
