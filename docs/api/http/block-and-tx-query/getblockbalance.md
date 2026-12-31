# /wallet/getblockbalance

返回区块的余额变动追踪，包含已记录 TRX 余额变动操作的交易。没有此类操作的交易会被省略；应按 `transaction_identifier` 匹配条目，而不是按其在区块交易列表中的位置匹配。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetBlockBalanceServlet.java`
- Method：`POST`
- Request：`protocol.BlockBalanceTrace.BlockIdentifier`
- Response：`protocol.BlockBalanceTrace`（`balance_contract.proto`）

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `hash` | string | 是 | 区块哈希 hex |
| `number` | int64 | 否 | 区块高度；省略时默认为 `0`。仅查询创世块时可以省略；查询其他区块时必须与 `hash` 所表示的区块高度匹配 |
| `visible` | bool | 否 | 地址格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getblockbalance \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "hash": "0000000003fe262d52bfa4b2814f816fd2e57af5b98a33d60d8630a03a908e0e",
  "number": 66987565
}
'
```

## 响应

| 字段 | 类型 | 说明 |
|---|---|---|
| `block_identifier.hash` | bytes | 区块哈希 |
| `block_identifier.number` | int64 | 区块高度 |
| `timestamp` | int64 | 区块时间，毫秒 |
| `transaction_balance_trace` | repeated TransactionBalanceTrace | 已记录的余额变动操作列表非空的交易条目 |

`TransactionBalanceTrace`（`balance_contract.proto`）：

| 字段 | 类型 | 说明 |
|---|---|---|
| `transaction_identifier` | bytes | 交易 ID |
| `operation` | repeated Operation | 多个 `(operation_identifier, address, amount)` 三元组 |
| `type` | string | 合约类型，如 `TransferContract` |
| `status` | string | 状态 |

响应示例（仅展示第一条追踪记录，实际响应包含 4 条记录）：

```json
{
  "block_identifier": {
    "hash": "0000000003fe262d52bfa4b2814f816fd2e57af5b98a33d60d8630a03a908e0e",
    "number": 66987565
  },
  "timestamp": 1777445121000,
  "transaction_balance_trace": [
    {
      "transaction_identifier": "ff44a2823a870c12f12a4ca6e7647650356bc2bb5e02c5855312cf2db4c950c1",
      "operation": [
        { "operation_identifier": 0, "address": "41f7c3feccb6461aab0fd25f61d9560645b08228cb", "amount": -267000 },
        { "operation_identifier": 1, "address": "41f7c3feccb6461aab0fd25f61d9560645b08228cb", "amount": -848000 },
        { "operation_identifier": 2, "address": "41b06b4139895c9f51c967c9f3d9089ca721e8e34c", "amount": 848000 }
      ],
      "type": "TransferContract",
      "status": "SUCCESS"
    }
  ]
}
```

节点必须已记录目标区块的余额变动。设置 `storage.balance.history.lookup = true`（等同于使用启动参数 `--history-balance-lookup`）即可开启余额变动追踪。查询已有记录不受当前设置影响，即使关闭追踪也能查询之前的记录。开启或重新开启追踪不会补齐缺失的历史记录。

### 异常响应

| 触发条件 | 响应 |
|---|---|
| 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| URL 编码的表单格式错误 | `{"Error": "INVALID form body"}` |
| Protobuf 字段解码失败 | `{"Error": "<decoder message>"}` |
| `number < 0` | `{"Error": "block_identifier number less than 0"}` |
| `hash` 缺失或解码后的哈希长度不为 32 字节 | `{"Error": "block_identifier hash length not equals 32"}` |
| 区块索引中找不到该区块高度 | `{"Error": "number: <number> is not found!"}` |
| `number` 与 `hash` 不匹配 | `{"Error": "number and hash do not match"}` |
| 该区块没有余额变动追踪记录 | `{"Error": "This block does not exist"}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
