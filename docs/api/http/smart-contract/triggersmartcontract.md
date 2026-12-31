# /wallet/triggersmartcontract

构造未签名的智能合约交易并返回构造状态。当合约的链上 ABI 将函数标记为 `view` 或 `pure`，或将旧版 `constant` 标志设为 `true` 时，该接口会执行 constant call 并返回模拟结果。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/TriggerSmartContractServlet.java`
- Method：`POST`
- Contract：`protocol.TriggerSmartContract`
- Response：`api.TransactionExtention`

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 调用方地址 |
| `contract_address` | string | 是 | 目标合约地址 |
| `function_selector` | string | 否 | 函数签名（如 `transfer(address,uint256)`），与 `parameter` 配套 |
| `parameter` | string | 否 | ABI 编码的参数（hex，无函数选择子） |
| `data` | string | 否 | 直接给定调用 data（hex），与 `function_selector` 二选一 |
| `call_value` | int64 | 否 | 调用带入的 TRX（sun） |
| `token_id` | int64 | 否 | 调用带入 TRC-10 token id |
| `call_token_value` | int64 | 否 | 调用带入 TRC-10 数量 |
| `fee_limit` | int64 | 否 | 交易费用上限（sun）；省略时默认为 `0` |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `visible` | bool | 否 | 地址、文本字段格式（响应含 `result.message`，受 `visible` 影响） |

请以 JSON 整数形式传入 `call_value`、`token_id` 和 `call_token_value`。`fee_limit` 也接受长度不超过 64 个字符且能精确转换为 `int64` 的数字字符串。

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/triggersmartcontract \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address":    "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "contract_address": "41eca9bc828a3005b9a3b909f2cc5c2a54794de05f",
  "function_selector": "transfer(address,uint256)",
  "parameter":         "000000000000000000000000088a2bfcb1c7271029fd69a66859d555608958840000000000000000000000000000000000000000000000000000000000000064",
  "fee_limit":  100000000,
  "call_value": 0
}
'
```

## 响应

`TransactionExtention`：

| 字段 | 类型 | 说明 |
|---|---|---|
| `transaction` | Transaction | 未签名交易 |
| `transaction.txID` | string(hex) | 交易哈希 |
| `constant_result` | repeated bytes(hex) | 仅当合约的链上 ABI 将函数标记为 `view` 或 `pure`，或将旧版 `constant` 标志设为 `true` 时填充；普通写交易不会进行模拟 |
| `result` | Return | 结果状态 |
| `energy_used` | int64 | 仅在 constant call 路径填充；普通写交易不返回 |
| `energy_penalty` | int64 | 能量惩罚（如有） |

响应示例（Nile 实抓）：

```json
{
  "result": { "result": true },
  "transaction": {
    "visible": false,
    "txID": "8c621a0dc9bd4d405b20d0a43143955b9f546f98bbfde1aec295a65b0f925629",
    "raw_data": {
      "contract": [
        {
          "parameter": {
            "value": {
              "data":             "a9059cbb000000000000000000000000088a2bfcb1c7271029fd69a66859d555608958840000000000000000000000000000000000000000000000000000000000000064",
              "owner_address":    "41dd791d6b49e190062d650e6a23c575510d35f2f9",
              "contract_address": "41eca9bc828a3005b9a3b909f2cc5c2a54794de05f"
            },
            "type_url": "type.googleapis.com/protocol.TriggerSmartContract"
          },
          "type": "TriggerSmartContract"
        }
      ],
      "ref_block_bytes": "28c3",
      "ref_block_hash":  "ce6d340282788569",
      "fee_limit":       100000000,
      "expiration":      1777447227000,
      "timestamp":       1777447168009
    },
    "raw_data_hex": "0a0228c32208ce6d34028278856940f89cf1c0dd335aae01081f12a9010a31747970652e676f6f676c65617069732e636f6d2f70726f746f636f6c2e54726967676572536d617274436f6e747261637412740a1541dd791d6b49e190062d650e6a23c575510d35f2f9121541eca9bc828a3005b9a3b909f2cc5c2a54794de05f2244a9059cbb000000000000000000000000088a2bfcb1c7271029fd69a66859d5556089588400000000000000000000000000000000000000000000000000000000000000647089d0edc0dd33900180c2d72f"
  }
}
```

> `txID` / `ref_block_*` / `expiration` / `timestamp` / `raw_data_hex` 等 ephemeral 字段语义同 [`/wallet/createtransaction`](../tx-build-and-broadcast/createtransaction.md)。写交易路径不会填充 `txid` / `constant_result` / `energy_used`；如需要预演结果改用 [`/wallet/triggerconstantcontract`](triggerconstantcontract.md)。

> 仅做预演（不上链）请用 [`/wallet/triggerconstantcontract`](triggerconstantcontract.md)；仅估算能量请用 [`/wallet/estimateenergy`](estimateenergy.md)。

> 当合约的链上 ABI 将目标函数标记为 `view` 或 `pure`，或将旧版 `constant` 标志设为 `true` 时，该接口会被分派到
> constant call 路径，因此受
> [`vm.constantCallTimeoutMs`](../../../using_javatron/configuration.md#tvm-and-constant-call-configuration)
> 限制。

### 异常响应

Servlet 在 `TransactionExtention` 的 `result` 字段中返回错误。下表列出解码后的错误消息。`result.result` 为 `false` 时，节点会省略该字段。除非节点读取到 `visible=true`，否则 `result.message` 使用十六进制编码。

如果 Servlet 检测到请求体超限，响应中的 `result.code` 为 `OTHER_ERROR`。有关 HTTP 413 和限流响应的说明，请参见[请求限制](../index.md#request-limits)。

| 触发条件 | `result.result` | `result.code` | `result.message` |
|---|---|---|---|
| JSON 请求体格式错误 | false | `OTHER_ERROR` | `class org.tron.core.exception.InvalidHttpParameterException : INVALID JSON body` |
| `fee_limit` 字符串超过 64 个字符或无法精确转换为 `int64` | false | `OTHER_ERROR` | `class org.tron.core.exception.InvalidHttpParameterException : invalid key [fee_limit]: expect a 64-bit integer` |
| `Permission_id` 未通过 32 位整数校验 | false | `OTHER_ERROR` | `class org.tron.core.exception.InvalidHttpParameterException : invalid Permission_id: expect a 32-bit integer` |
| `owner_address` / `contract_address` 为空（`InvalidParameterException`） | false | `OTHER_ERROR` | `class java.security.InvalidParameterException : owner_address isn't set.` 等 |
| `contract_address` 未指向已存在的智能合约 | false | `CONTRACT_VALIDATE_ERROR` | `No contract or not a valid smart contract` |
| 其他（hex 解析、proto merge 等） | false | `OTHER_ERROR` | `<exceptionClass> : <message>`（`"` → `'`） |
