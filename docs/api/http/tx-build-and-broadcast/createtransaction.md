# /wallet/createtransaction

创建一笔 TRX 转账（`TransferContract`）的未签名交易。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/TransferServlet.java`
- Method：`POST`
- Contract：`protocol.TransferContract`（`balance_contract.proto`）

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 发起方地址 |
| `to_address` | string | 是 | 接收方地址 |
| `amount` | int64 | 是 | 金额，sun（1 TRX = 1e6 sun） |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `extra_data` | string | 否 | 写入 `raw_data.data`；`visible=true` 时为普通文本，`visible=false` 时为 hex |
| `visible` | bool | 否 | 地址格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/createtransaction \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "to_address":    "4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a",
  "amount":        1000000
}
'
```

## 响应

返回未签名 `protocol.Transaction`（含 `txID`、`raw_data`、`raw_data_hex`，`signature` 为空）。响应示例（Nile 实抓）：

```json
{
  "visible": false,
  "txID": "6303c7639f591407ef9f34a7ac8c9c9a21151f5a6af21924502515734fc267ab",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "amount":        1000000,
            "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
            "to_address":    "4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a"
          },
          "type_url": "type.googleapis.com/protocol.TransferContract"
        },
        "type": "TransferContract"
      }
    ],
    "ref_block_bytes": "2927",
    "ref_block_hash":  "939ece39d08a7abe",
    "expiration":      1777447527000,
    "timestamp":       1777447470038
  },
  "raw_data_hex": "0a0229272208939ece39d08a7abe40d8c483c1dd335a67080112630a2d747970652e676f6f676c65617069732e636f6d2f70726f746f636f6c2e5472616e73666572436f6e747261637412320a1541dd791d6b49e190062d650e6a23c575510d35f2f912154192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a18c0843d70d68780c1dd33"
}
```

> 这些字段随构造时机变化。`ref_block_bytes` / `ref_block_hash` 由 `trx.reference.block` 决定：`solid`（默认值）选择最新固化块；包括 `head` 在内的其他值选择头块。`expiration` 为头块时间戳加上 `trx.expiration.timeInMilliseconds`（默认值为 `60_000` ms）。交易的 `timestamp` 独立记录构造时的系统时间。`raw_data_hex` 是 `raw_data` 的 protobuf 编码；`txID` 是该编码的 SHA256 哈希，签名针对这个哈希进行。其他交易构造接口使用相同的参考区块和时间戳规则。

### 异常响应

| 触发条件 | 响应 |
|---|---|
| 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| JSON 格式错误，或 JSON 值不是对象 | `{"Error": "INVALID JSON body"}` |
| 字段类型不匹配或地址解码失败 | `{"Error": "<decoder message>"}` |
| `Permission_id` 未通过 32 位整数校验 | `{"Error": "invalid Permission_id: expect a 32-bit integer"}` |
| `visible=false`，且 `extra_data` 无法按十六进制解码 | `{"Error": "internal server error"}` |
| 解码后的 `owner_address` 不是有效的 21 字节地址 | `{"Error": "Invalid ownerAddress!"}` |
| 解码后的 `to_address` 不是有效的 21 字节地址 | `{"Error": "Invalid toAddress!"}` |
| `to_address == owner_address` | `{"Error": "Cannot transfer TRX to yourself."}` |
| 链上不存在 `owner_address` 对应的账户 | `{"Error": "Validate TransferContract error, no OwnerAccount."}` |
| `amount <= 0` | `{"Error": "Amount must be greater than 0."}` |
| `to_address` 为合约地址，且已启用 `ForbidTransferToContract` 提案 | `{"Error": "Cannot transfer TRX to a smartContract."}` |
| `to_address` 为 v1 合约地址，已启用 `AllowTvmCompatibleEvm` 且未启用 `ForbidTransferToContract` | `{"Error": "Cannot transfer TRX to a smartContract which version is one. Instead please use TriggerSmartContract "}` |
| 余额不足以支付 `amount + fee`（当收款方为新账户时，`fee` 包含由链参数 `getCreateNewAccountFeeInSystemContract` 设定的账户创建费，单位为 sun） | `{"Error": "Validate TransferContract error, balance is not sufficient."}` |
| `amount + fee` 或收款方的新余额超出 `int64` 范围 | `{"Error": "long overflow"}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
