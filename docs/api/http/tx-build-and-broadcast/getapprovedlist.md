# /wallet/getapprovedlist

根据账户当前权限验证全部签名后，返回交易的签名地址。验证失败时返回错误，不返回已批准地址列表。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetTransactionApprovedListServlet.java`
- Method：`POST`
- Response：`api.TransactionApprovedList`（`api.proto`）

## 请求参数

请求体同 [`/wallet/getsignweight`](getsignweight.md)：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `raw_data` | object | 是 | 与 [`createtransaction`](createtransaction.md) 的响应一致。`raw_data.contract` 必须且只能包含一个合约 |
| `raw_data_hex` | string | 否（节点忽略） | 同 [`broadcasttransaction`](broadcasttransaction.md)：客户端可视化辅助字段，不参与验签 |
| `signature` | string[] | 否 | 每个十六进制签名解码后的长度必须为 `65`–`68` 字节。如果省略该字段，且账户和权限检查通过，则已批准地址列表为空 |
| `visible` | bool | 否 | 控制地址及 bytes 字段的格式；`result.message` 是 protobuf string，无论 `visible` 取值如何，均保持为 JSON 文本 |

示例：请求体为带 `signature` 的 Transaction JSON，结构同 [`/wallet/broadcasttransaction`](broadcasttransaction.md)。

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getapprovedlist \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "raw_data":     { "...": "..." },
  "raw_data_hex": "0a02...",
  "signature":    ["b8c0...01"]
}
'
```

> 上例为占位结构。实际权限检查通常使用由 [`/wallet/createtransaction`](createtransaction.md) 等接口生成并加签的多签交易 JSON，但该接口也接受空的或省略的 `signature` 数组；若账户和权限检查通过，则不返回任何已批准地址。

## 响应

| 字段 | 类型 | 说明 |
|---|---|---|
| `approved_list` | repeated bytes | 已签名地址；`visible=true` 时为 base58 数组，`visible=false` 时为 hex（21 字节，带 `41` 前缀） |
| `result.code` | enum | `SUCCESS` / `SIGNATURE_FORMAT_ERROR` / `COMPUTE_ADDRESS_ERROR` / `OTHER_ERROR` |
| `result.message` | string | 错误描述，始终为 JSON 文本，不受 `visible` 影响 |
| `transaction` | TransactionExtention | 提交的交易及原始签名字节。即使地址恢复或权限检查失败，也会返回该字段。下文列出的前置检查失败时会省略该字段 |

成功时，`result.code` 为 protobuf 默认值 `SUCCESS`，会在 JSON 中省略；因此没有消息时，result 对象为 `{}`。

响应示例：

```json
{
  "approved_list": ["41dd791d6b49e190062d650e6a23c575510d35f2f9"],
  "result":       {},
  "transaction": {
    "txid":        "<由 raw_data 计算>",
    "result":      { "result": true },
    "transaction": { "...": "..." }
  }
}
```

即使未启用[链参数 100](../witness-and-governance/getchainparameters.md)，该查询在恢复签名者地址时仍会执行严格的 ECDSA 校验。

protobuf JSON 解析器也接受将单个 hex 字符串作为 `signature`，并将其视为仅含一个元素的列表；非数组值不一定导致解析错误。正常请求请使用文档规定的数组形式。

### 异常响应

校验失败时，节点通过 `result.code` 和 `result.message` 返回错误信息（HTTP 200）。

- 如果 `raw_data.contract` 包含多个条目，或签名数量超过网络上限，节点会返回 `OTHER_ERROR`，并省略 `transaction`。
- 如果任一签名解码后的长度小于 `65` 字节或大于 `68` 字节，节点会返回 `SIGNATURE_FORMAT_ERROR`，并省略 `transaction`。
- 通过上述检查后，如果 `raw_data.contract` 为空数组，节点会返回 `OTHER_ERROR`，错误消息为 `Invalid transaction: no valid contract`，且响应中包含 `transaction`。如果节点因无法解码 `parameter.value` 而丢弃了唯一的合约，也会返回相同的结果。

请求体或交易外层字段的解码错误通过顶层 `Error` 字段返回。

| 触发条件 | 响应 |
|---|---|
| 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| URL 编码的表单格式错误 | `{"Error": "INVALID form body"}` |
| `raw_data` 缺失或为 `null` | `{"Error": "Field 'raw_data' is missing"}` |
| `raw_data.contract` 缺失或为 `null` | `{"Error": "Field 'contract' is missing"}` |
| `raw_data` 或 `raw_data.contract` 类型错误 | 例如 `{"Error": "Field 'raw_data' is not an object"}` 或 `{"Error": "Field 'contract' is not an array"}`。节点也接受包含所需 JSON 结构的字符串 |
| 签名的十六进制格式无效 | `{"Error": "<line>:<column>: INVALID hex String"}` |
| 最终解析 Protobuf 时，`raw_data` 中的某个字段解码失败 | `{"Error": "<decoder message>"}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
