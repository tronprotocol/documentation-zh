# /wallet/getchainparameters

获取所有链参数当前值。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetChainParametersServlet.java`
- Method：`GET` / `POST`
- Response：`protocol.ChainParameters`

## 请求参数

GET 和 POST 都从 URL 查询参数读取 `visible`；servlet 不解析 POST 请求体。`int64_as_string` 仅由 `RateLimiterServlet` 在 GET 请求中处理。

| 字段 | 方法 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| `visible` | GET / POST | bool | 否 | 输出格式；默认值为 `false` |
| `int64_as_string` | GET | bool | 否 | 为 `true` 时，将 int64 链参数值序列化为 JSON 字符串 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getchainparameters \
     --header 'accept: application/json'
```

## 响应

| 字段 | 类型 | 说明 |
|---|---|---|
| `chainParameter` | `repeated {key, value}` | 链参数列表。省略 `value` 表示该参数的值为 `0`。 |

每个 `key` 标识一个链参数。下表列出部分链参数及其数字编号。通过 [`/wallet/proposalcreate`](proposalcreate.md) 创建提案时，请将相应的编号填入 `parameters[].key`。

| 编号 | 响应中的参数名 | 作用 |
|---|---|---|
| 100 | `getAllowStrictEcdsaValidation` | `0 → 1` 启用严格的 ECDSA 校验，适用于区块签名、交易签名以及 TVM 预编译合约中的签名恢复。[`getsignweight`](../tx-build-and-broadcast/getsignweight.md) 和 [`getapprovedlist`](../tx-build-and-broadcast/getapprovedlist.md) 始终采用严格校验。 |
| 101 | `getCloseExchange` | `0 → 1` 禁止创建 Bancor 交易对、注入流动性和兑换资产。`1 → 2` 进一步禁止撤出流动性。该参数为 `0` 时，只有 `getAllowHardenExchangeCalculation`（编号 `98`）为 `1` 才能兑换资产。 |
| 103 | `getAllowTvmVotePowerOptimization` | `0 → 1` 调整 TVM 在启用 `getAllowNewResourceModel` 时记录合约已有投票权的方式。 |
| 104 | `getAllowTvmResourceOptimization` | `0 → 1` 调整 TVM 的执行超时检查、投票校验和资源核算规则。 |

响应示例（Nile，节选前 8 项；完整列表取决于节点版本）：

```json
{
  "chainParameter": [
    { "key": "getMaintenanceTimeInterval",        "value": 1800000 },
    { "key": "getAccountUpgradeCost",             "value": 9999000000 },
    { "key": "getCreateAccountFee",               "value": 100000 },
    { "key": "getTransactionFee",                 "value": 1000 },
    { "key": "getAssetIssueFee",                  "value": 1024000000 },
    { "key": "getWitnessPayPerBlock",             "value": 8000000 },
    { "key": "getWitnessStandbyAllowance",        "value": 100000000 },
    { "key": "getCreateNewAccountFeeInSystemContract", "value": 1000000 }
  ]
}
```

### 异常响应

| 方法 | 触发条件 | 响应 |
|---|---|---|
| GET / POST | 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | 由公共处理程序返回 HTTP 413 |
| GET / POST | 服务器内部异常 | `{"Error": "internal server error"}` |
