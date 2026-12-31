# /wallet/createaccount

构造一笔用于创建新账户的未签名交易。新账户以被动方式激活。交易执行时，由付费方（`owner_address`）支付激活费用，并在指定地址（`account_address`）创建新账户。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/CreateAccountServlet.java`
- Method：`POST`
- Contract：`protocol.AccountCreateContract`（`account_contract.proto`）

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 付费方地址 |
| `account_address` | string | 是 | 待创建的新账户地址 |
| `type` | enum | 否 | Protobuf 解析器接受枚举名称或对应的数字，可选值为 `Normal`（`0`，默认值）、`AssetIssue`（`1`）和 `Contract`（`2`）。只有 `Normal` 类型的账户创建交易才能进入交易池 |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `visible` | bool | 否 | 地址格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/createaccount \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "account_address": "4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a"
}
'
```

## 响应

返回未签名的 `protocol.Transaction`，包含 `txID`、`raw_data` 和 `raw_data_hex`，不包含 `signature`。在本地签名后，通过 [`/wallet/broadcasttransaction`](../tx-build-and-broadcast/broadcasttransaction.md) 或 [`/wallet/broadcasthex`](../tx-build-and-broadcast/broadcasthex.md) 广播交易。

广播 `type` 为 `AssetIssue` 或 `Contract` 的交易时，节点会返回 `CONTRACT_VALIDATE_ERROR`。如需部署智能合约，请使用 [`/wallet/deploycontract`](../smart-contract/deploycontract.md)。

响应示例（`txID`、`ref_block_bytes`、`ref_block_hash`、`expiration`、`timestamp`、`raw_data_hex` 由当前节点高度决定，每次调用都会变化）：

```json
{
  "visible": false,
  "txID": "411bbca37a92b5a9554274c5f0f05b0e486136d3bfe072c1c6454460b5290df3",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
            "account_address": "4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a"
          },
          "type_url": "type.googleapis.com/protocol.AccountCreateContract"
        },
        "type": "AccountCreateContract"
      }
    ],
    "ref_block_bytes": "26fc",
    "ref_block_hash": "e6e9a02b83e65c03",
    "expiration": 1777445856000,
    "timestamp": 1777445797130
  },
  "raw_data_hex": "0a0226fc2208e6e9a02b83e65c034080c69dc0dd335a6612640a32747970652e676f6f676c65617069732e636f6d2f70726f746f636f6c2e4163636f756e74437265617465436f6e7472616374122e0a1541dd791d6b49e190062d650e6a23c575510d35f2f912154192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a708afa99c0dd33"
}
```

交易执行时，会从 `owner_address` 扣除额外的账户创建费用。费用由链参数 `getCreateNewAccountFeeInSystemContract` 决定（当前主网值为 1,000,000 sun，即 1 TRX）。

### 异常响应

| 触发条件 | 响应 |
|---|---|
| 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| URL 编码的表单格式错误 | `{"Error": "INVALID form body"}` |
| Protobuf 字段解码失败 | `{"Error": "<decoder message>"}` |
| `Permission_id` 未通过 32 位整数校验 | `{"Error": "invalid Permission_id: expect a 32-bit integer"}` |
| `owner_address` 不是 21 字节合法地址 | `{"Error": "Invalid ownerAddress"}` |
| `owner_address` 对应的账户在链上不存在 | `{"Error": "Account[<addr>] not exists"}` |
| `owner_address` 余额不足以支付激活费用 | `{"Error": "Validate CreateAccountActuator error, insufficient fee."}` |
| `account_address` 不是 21 字节合法地址 | `{"Error": "Invalid account address"}` |
| `account_address` 已存在 | `{"Error": "Account has existed"}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
