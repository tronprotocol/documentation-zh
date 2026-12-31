# /wallet/broadcasthex

广播一笔已签名交易，输入直接是 `Transaction` 的 protobuf hex 编码。比 `/wallet/broadcasttransaction` 体积更小。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/BroadcastHexServlet.java`
- Method：`POST`

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `transaction` | string | 是 | 完整的 `protocol.Transaction` 经 Protobuf 序列化后得到的十六进制字符串。解码后，`raw_data.contract` 必须且只能包含一个合约，`raw_data.auths` 必须为空。每个签名的长度必须为 `65`–`68` 字节，否则广播时会返回 `SIGERROR` |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/broadcasthex \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{ "transaction": "0a8a010a02..." }
'
```

> `transaction` 字段需为 [`/wallet/createtransaction`](createtransaction.md) 等接口产出的 `raw_data_hex` 加签后再次 protobuf 序列化的整笔 Transaction hex；上例 `0a8a010a02...` 为占位。

## 响应

| 字段 | 类型 | 说明 |
|---|---|---|
| `result` | bool | 本次广播是否成功。交易进入交易池后，P2P 广播仍可能失败 |
| `code` | string | 同 `broadcasttransaction`，但是用 enum name 直接输出 |
| `message` | string | 失败原因（UTF-8） |
| `transaction` | string | 解析后的 Transaction JSON 的**字符串形式**（servlet 强制 `visible=true` 调用 `JsonFormat.printToString`，再以 string 放入响应；客户端需对该字段再做一次 JSON 解析） |
| `txid` | string | 交易哈希。即使解码后的交易因包含多个合约而被拒绝广播，节点仍会返回该字段 |

响应示例：

```json
{
  "result": true,
  "code": "SUCCESS",
  "message": "",
  "transaction": "{...}",
  "txid": "d5ec749ecc2a615399d8a6c864ea4c74ff9f8453eaa44d6b1e2f0b7b3e2f3b6a"
}
```

### 异常响应

本接口与 [`/wallet/broadcasttransaction`](broadcasttransaction.md) 使用相同的交易池准入规则。`SIGERROR`、`DUP_TRANSACTION_ERROR`、`TAPOS_ERROR` 等业务错误通过 `result`、`code` 和 `message` 返回。

节点会在解析交易前检查解码后的字节。

| 触发条件 | 响应 |
|---|---|
| 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| `transaction` 缺失、为 `null` 或 `""` | 节点解码得到一笔空交易。如果通过广播前置检查，节点会返回 `CONTRACT_VALIDATE_ERROR`，错误消息为 `Contract validate error : No contract!`。 |
| `transaction` 不是字符串 | 节点先将该值转换为文本，再按十六进制解码。解码和准入检查规则相同 |
| `transaction` 无法按十六进制解码 | `{"Error": "internal server error"}` |
| Protobuf 准入检查失败，例如数据格式错误或字段出现的总次数超过 50,000 次 | `{"Error": "transaction rejected by admission check"}` |
| 通过准入检查后 Protobuf 解析失败，或服务器发生内部异常 | `{"Error": "internal server error"}` |
