# /wallet/transferasset

TRC-10 代币转账。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/TransferAssetServlet.java`
- Method：`POST`
- Contract：`protocol.TransferAssetContract`（`asset_issue_contract.proto`）

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 发起方 |
| `to_address` | string | 是 | 接收方 |
| `asset_name` | string | 是 | 代币 ID（自 `ALLOW_SAME_TOKEN_NAME` 提案生效后是字符串形式的代币 ID，如 `1000001`，hex UTF-8 编码） |
| `amount` | int64 | 是 | 转账数量（最小单位） |
| `extra_data` | string | 否 | 交易备注；`visible=true` 时为普通文本，`visible=false` 时为 hex |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `visible` | bool | 否 | 地址、文本字段格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/transferasset \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "to_address":    "4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a",
  "asset_name":    "31303035343136",
  "amount": 100
}
'
```

## 响应

返回未签名 `protocol.Transaction`。

响应示例（`asset_name` `31303035343136` 解码为代币 ID `1005416`；`txID`、`ref_block_*`、`expiration`、`timestamp`、`raw_data_hex` 因构造时机而异）：

```json
{
  "visible": false,
  "txID": "7a8b50753079977b2cc0ddc19309c568e5bcaa8d2d865b3d96b40719b1b8df6f",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "amount": 100,
            "asset_name": "31303035343136",
            "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
            "to_address": "4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a"
          },
          "type_url": "type.googleapis.com/protocol.TransferAssetContract"
        },
        "type": "TransferAssetContract"
      }
    ],
    "ref_block_bytes": "2765",
    "ref_block_hash": "d2e724f76534cfc4",
    "expiration": 1777446171000,
    "timestamp": 1777446111063
  },
  "raw_data_hex": "0a0227652208d2e724f76534cfc440f8e2b0c0dd335a730802126f0a32747970652e676f6f676c65617069732e636f6d2f70726f746f636f6c2e5472616e736665724173736574436f6e747261637412390a0731303035343136121541dd791d6b49e190062d650e6a23c575510d35f2f91a154192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a206470d78eadc0dd33"
}
```

### 异常响应

| 触发条件 | 响应 |
|---|---|
| 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| Protobuf 字段解码失败 | `{"Error": "<decoder message>"}` |
| `Permission_id` 未通过 32 位整数校验 | `{"Error": "invalid Permission_id: expect a 32-bit integer"}` |
| `visible=false`，且 `extra_data` 无法按十六进制解码 | `{"Error": "internal server error"}` |
| `owner_address` 非法 | `{"Error": "Invalid ownerAddress"}` |
| `to_address` 非法 | `{"Error": "Invalid toAddress"}` |
| `amount <= 0` | `{"Error": "Amount must be greater than 0."}` |
| 转账给自己 | `{"Error": "Cannot transfer asset to yourself."}` |
| 发起账户不存在 | `{"Error": "No owner account!"}` |
| 指定的代币不存在 | `{"Error": "No asset!"}` |
| 发起账户没有该代币的余额 | `{"Error": "assetBalance must be greater than 0."}` |
| 发起账户的该代币余额不足 | `{"Error": "assetBalance is not sufficient."}` |
| 接收方为合约地址，且已启用 `ForbidTransferToContract` 提案 | `{"Error": "Cannot transfer asset to smartContract."}` |
| 接收方的代币余额超出 `int64` 范围 | `{"Error": "long overflow"}` |
| 接收方账户不存在，且发起账户余额不足以支付账户创建费 | `{"Error": "Validate TransferAssetActuator error, insufficient fee."}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
