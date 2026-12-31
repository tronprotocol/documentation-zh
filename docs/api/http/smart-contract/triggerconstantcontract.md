# /wallet/triggerconstantcontract

只读调用合约（不上链），用于读取 view/pure 函数或预演交易。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/TriggerConstantContractServlet.java`
- Method：`POST`
- Contract：`protocol.TriggerSmartContract`
- Response：`api.TransactionExtention`
- 支持固化接口：`/walletsolidity/triggerconstantcontract`

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 调用方地址（合约 `msg.sender`） |
| `contract_address` | string | 条件必填 | 目标合约地址；必须提供 `contract_address` 或 `data` |
| `function_selector` | string | 否 | 函数签名 |
| `parameter` | string | 否 | ABI 编码参数（hex） |
| `data` | string | 否 | 调用 data（hex），与 `function_selector` 二选一 |
| `call_value` | int64 | 否 | 调用带入的 TRX（sun） |
| `token_id` | int64 | 否 | 调用带入的 TRC-10 token id |
| `call_token_value` | int64 | 否 | 调用带入的 TRC-10 数量 |
| `extra_data` | string | 否 | 交易备注；`visible=true` 时为普通文本，`visible=false` 时为 hex |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `visible` | bool | 否 | 地址、文本字段格式（响应含 `result.message`，受 `visible` 影响） |

必填字段的组合须满足 `owner_address AND (contract_address OR data)`。模拟部署时，请提供 `data`，并省略 `contract_address` 和 `function_selector`。

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/triggerconstantcontract \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address":    "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "contract_address": "41eca9bc828a3005b9a3b909f2cc5c2a54794de05f",
  "function_selector": "balanceOf(address)",
  "parameter":         "000000000000000000000000dd791d6b49e190062d650e6a23c575510d35f2f9"
}
'
```

## 响应

`TransactionExtention`：

| 字段 | 类型 | 说明 |
|---|---|---|
| `transaction` | Transaction | 未签名交易（仅作上下文，不应再签名广播） |
| `transaction.txID` | string(hex) | 交易哈希 |
| `constant_result` | repeated bytes(hex) | VM 返回的原始数据，以 hex 表示。成功时按函数返回值的 ABI 解码；revert 时可能包含 `Error(string)`、`Panic(uint256)` 或自定义错误的编码，也可能为空 |
| `result` | Return | API 请求状态。模拟正常返回时（包括 revert），`result.result=true`；需查看 `transaction.ret[0].ret` 判断执行是否失败。存在 revert 或异常详情时，`result.message` 会携带这些信息 |
| `energy_used` | int64 | 预估能量消耗 |
| `energy_penalty` | int64 | 能量惩罚（如有） |
| `logs` | repeated TransactionLog | event 日志（如触发） |
| `internal_transactions` | repeated InternalTransaction | 内部调用（如发生） |

!!! note "理解模拟执行结果"
    本次模拟所使用的执行上下文包括节点处理请求时可见的状态视图和生效的 TVM 规则。由于节点会持续处理区块和 Pending 交易，并可能同时执行其他 Constant Call，稍后提交的交易在链上执行时可能处于不同的执行上下文，其执行结果也可能与本次模拟的结果不同。这是时点模拟的正常特性。

    模拟使用的执行上下文主要受以下情况影响：

    - **处理区块：** 节点会按顺序执行区块内的交易，并同步更新账户、合约存储、资源和链参数。在此期间发起的模拟会使用节点当时可见的数据。
    - **处理 Pending 交易：** `/wallet` 提供最新状态视图。节点校验或重放 Pending 交易时，该视图可能包含节点本地更新，并随着交易被打包或新区块到达而继续变化。
    - **其他 Constant Call：** `/wallet` 和 `/walletsolidity` 看到的提案激活状态可能不同。每次调用的 TVM 配置快照按线程隔离，但 constant call 共用一张可变的操作表。如果并发调用向这张表应用不同的设置，就可能影响彼此的模拟结果。

    `constant_result`、`energy_used`、`logs` 和 `internal_transactions` 是本次模拟执行产生的结果。当模拟读取的状态或使用的 TVM 规则不同时，合约的执行路径可能发生变化，这些字段的返回值也可能随之不同。顶层 `result` 表示 API 调用状态，`transaction.ret[0].ret` 表示模拟的 TVM 执行结果。

    可根据需要选择接口：`/wallet` 提供最新状态视图，`/walletsolidity` 提供稍早但已固化的状态视图。准备交易时，可将模拟结果作为参考，并为随状态变化的 Energy 消耗预留余量；交易广播后，实际链上执行结果以交易回执为准。

响应示例（Nile 实抓）：

```json
{
  "result": { "result": true },
  "energy_used": 935,
  "constant_result": ["0000000000000000000000000000000000000000000000000000000040cfcc00"],
  "transaction": {
    "ret": [{}],
    "visible": false,
    "txID": "cff6488e738ce77f7325572fe0aa2470f87dbf1c95eeeb2c25feec59d5afa35c",
    "raw_data": {
      "contract": [
        {
          "parameter": {
            "value": {
              "data":             "70a08231000000000000000000000000dd791d6b49e190062d650e6a23c575510d35f2f9",
              "owner_address":    "41dd791d6b49e190062d650e6a23c575510d35f2f9",
              "contract_address": "41eca9bc828a3005b9a3b909f2cc5c2a54794de05f"
            },
            "type_url": "type.googleapis.com/protocol.TriggerSmartContract"
          },
          "type": "TriggerSmartContract"
        }
      ],
      "ref_block_bytes": "28c0",
      "ref_block_hash":  "9eabbe133123b34c",
      "expiration":      1777447218000,
      "timestamp":       1777447160779
    },
    "raw_data_hex": "0a0228c022089eabbe133123b34c40d0d6f0c0dd335a8e01081f1289010a31747970652e676f6f676c65617069732e636f6d2f70726f746f636f6c2e54726967676572536d617274436f6e747261637412540a1541dd791d6b49e190062d650e6a23c575510d35f2f9121541eca9bc828a3005b9a3b909f2cc5c2a54794de05f222470a08231000000000000000000000000dd791d6b49e190062d650e6a23c575510d35f2f970cb97edc0dd33"
  }
}
```

> `txID` / `ref_block_*` / `expiration` / `timestamp` / `raw_data_hex` 等 ephemeral 字段语义同 [`/wallet/createtransaction`](../tx-build-and-broadcast/createtransaction.md)。constant call 本身不上链，`transaction` 字段仅作上下文。

> **执行超时：** 该接口使用节点的 constant call 执行时限。
> `vm.constantCallTimeoutMs = 0` 时使用网络的
> `MAX_CPU_TIME_OF_ONE_TX` 限制；正值则设置仅适用于 constant call 的执行时限，
> 单位为毫秒。请参阅
> [TVM 与 constant call 配置](../../../using_javatron/configuration.md#tvm-and-constant-call-configuration)。

### 异常响应

Servlet 在 `TransactionExtention` 的 `result` 字段中返回错误。下表列出解码后的错误消息。`result.result` 为 `false` 时，节点会省略该字段。除非节点读取到 `visible=true`，否则 `result.message` 使用十六进制编码。

如果 Servlet 检测到请求体超限，响应中的 `result.code` 为 `OTHER_ERROR`。有关 HTTP 413 和限流响应的说明，请参见[请求限制](../index.md#request-limits)。

| 触发条件 | `result.result` | `result.code` | `result.message` | 其他 |
|---|---|---|---|---|
| JSON 请求体格式错误 | false | `OTHER_ERROR` | `class org.tron.core.exception.InvalidHttpParameterException : INVALID JSON body` | — |
| `Permission_id` 未通过 32 位整数校验 | false | `OTHER_ERROR` | `class org.tron.core.exception.InvalidHttpParameterException : invalid Permission_id: expect a 32-bit integer` | — |
| `contract_address` 已设置但合约不存在 | false | `CONTRACT_VALIDATE_ERROR` | `Smart contract is not exist.` | — |
| 节点关闭 constant call 支持 | false | `CONTRACT_VALIDATE_ERROR` | `this node does not support constant` | — |
| EVM revert / `require` 失败 | true | 缺省（`SUCCESS`，不出现） | `REVERT opcode executed` | `transaction.ret[0].ret="FAILED"`；`constant_result[0]` 包含原始 revert 数据，也可能为空 |
| VM 顶层执行异常（例如能量不足、非法指令或超时） | false | `OTHER_ERROR` | `<exceptionClass> : <message>`（`"` → `'`） | — |
| 其他（hex 解析、参数缺失、proto merge 等） | false | `OTHER_ERROR` | `<exceptionClass> : <message>`（`"` → `'`） | — |

revert 时，`result.message` 包含通用的 `REVERT opcode executed` 文本。更多信息需查看 `constant_result[0]`。仅当前四个字节为 `08c379a0` 时，才应将其余字节按 `Error(string)` 的 ABI 参数解码。`Panic(uint256)` 或自定义错误应使用对应的选择器和 ABI 解码。revert 数据为空时，不包含编码后的原因。
