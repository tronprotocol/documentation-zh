# /wallet/estimateenergy

预估调用合约所需能量。需节点开启 `vm.estimateEnergy=true`。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/EstimateEnergyServlet.java`
- Method：`POST`
- Contract：`protocol.TriggerSmartContract`
- Response：`api.EstimateEnergyMessage`
- 支持固化接口：`/walletsolidity/estimateenergy`

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 调用方地址（合约 `msg.sender`） |
| `contract_address` | string | 条件必填 | 目标合约地址；必须提供 `contract_address` 或 `data` |
| `function_selector` | string | 否 | 函数签名 |
| `parameter` | string | 否 | ABI 编码参数（hex） |
| `data` | string | 否 | 预先构造的调用或部署 data（hex） |
| `call_value` | int64 | 否 | 模拟调用带入的 TRX（sun） |
| `token_id` | int64 | 否 | 模拟调用带入的 TRC-10 token id |
| `call_token_value` | int64 | 否 | 模拟调用带入的 TRC-10 数量 |
| `visible` | bool | 否 | 地址和响应文本字段格式 |

如果省略 `contract_address`，请提供 `data` 并省略 `function_selector`。此接口忽略 `Permission_id`、`extra_data` 和 `fee_limit`。

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/estimateenergy \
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

| 字段 | 类型 | 说明 |
|---|---|---|
| `result` | Return | 调用结果（success/error） |
| `energy_required` | int64 | 预估所需能量 |

响应示例：

```json
{
  "result": { "result": true },
  "energy_required": 1870
}
```

Energy 估算通过 constant call 路径执行，并受
[`vm.constantCallTimeoutMs`](../../../using_javatron/configuration.md#tvm-and-constant-call-configuration)
限制。

### 异常响应

Servlet 在 `EstimateEnergyMessage` 的 `result` 字段中返回错误。下表列出解码后的错误消息。`result.result` 为 `false` 时，节点会省略该字段。除非节点读取到 `visible=true`，否则 `result.message` 使用十六进制编码。

如果 Servlet 检测到请求体超限，响应中的 `result.code` 为 `OTHER_ERROR`。有关 HTTP 413 和限流响应的说明，请参见[请求限制](../index.md#request-limits)。

| 触发条件 | `result.result` | `result.code` | `result.message` |
|---|---|---|---|
| JSON 请求体格式错误 | false | `OTHER_ERROR` | `class org.tron.core.exception.InvalidHttpParameterException : INVALID JSON body` |
| 节点未开启 `vm.estimateEnergy` | false | `CONTRACT_VALIDATE_ERROR` | `this node does not support estimate energy` |
| 节点关闭 constant call 支持 | false | `CONTRACT_VALIDATE_ERROR` | `this node does not support constant, so estimate energy cannot work` |
| `contract_address` 已设置但合约不存在 | false | `CONTRACT_VALIDATE_ERROR` | `Smart contract is not exist.` |
| 按链上允许的最高费用上限进行首次模拟时返回 `FAILED`（例如 revert 或运行时错误） | false | `CONTRACT_EXE_ERROR` | `REVERT opcode executed` 或运行时错误文本 |
| 抛出的非校验异常，包括超时重试耗尽 | false | `OTHER_ERROR` | `<exceptionClass> : <message>`（`"` → `'`） |

在 `CONTRACT_EXE_ERROR` 路径和异常路径下，`energy_required` 字段不被填充（默认值为 0，在 JSON 中省略）。
