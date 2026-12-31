# /wallet/freezebalancev2

冻结 TRX 获取带宽 / 能量 / TronPower（Stake 2.0）。无固定冻结期。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/FreezeBalanceV2Servlet.java`
- Method：`POST`
- Contract：`protocol.FreezeBalanceV2Contract`（`balance_contract.proto`）

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 冻结账户地址 |
| `frozen_balance` | int64 | 是 | 冻结金额（sun），至少为 1,000,000 sun（1 TRX） |
| `resource` | enum | 否 | `BANDWIDTH`（默认）或 `ENERGY`。启用新资源模型后还可使用 `TRON_POWER`。 |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `visible` | bool | 否 | 地址格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/freezebalancev2 \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address":  "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "frozen_balance": 1000000000,
  "resource":       "ENERGY"
}
'
```

## 响应

返回未签名 `protocol.Transaction`。

响应示例（`txID`、`ref_block_*`、`expiration`、`timestamp`、`raw_data_hex` 因构造时机而异）：

```json
{
  "visible": false,
  "txID": "081256264131fbc9f3d4686aab15ae69c0e77b39d276367c11a7ab13e39747ec",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "resource": "ENERGY",
            "frozen_balance": 1000000000,
            "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9"
          },
          "type_url": "type.googleapis.com/protocol.FreezeBalanceV2Contract"
        },
        "type": "FreezeBalanceV2Contract"
      }
    ],
    "ref_block_bytes": "283b",
    "ref_block_hash": "51bf0b88daaaea37",
    "expiration": 1777446819000,
    "timestamp": 1777446761432
  },
  "raw_data_hex": "0a02283b220851bf0b88daaaea3740b8a9d8c0dd335a5b083612570a34747970652e676f6f676c65617069732e636f6d2f70726f746f636f6c2e467265657a6542616c616e63655632436f6e7472616374121f0a1541dd791d6b49e190062d650e6a23c575510d35f2f9108094ebdc03180170d8e7d4c0dd33"
}
```

### 异常响应

| 触发条件 | 响应 |
|---|---|
| 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| URL 编码的表单格式错误 | `{"Error": "INVALID form body"}` |
| Protobuf 解码失败，例如 `resource` 的名称或编号无法识别 | `{"Error": "<decoder message>"}` |
| `Permission_id` 未通过 32 位整数校验 | `{"Error": "invalid Permission_id: expect a 32-bit integer"}` |
| 链参数 #70（`UNFREEZE_DELAY_DAYS`）小于或等于 `0` | `{"Error": "Not support FreezeV2 transaction, need to be opened by the committee"}` |
| 解码后的 `owner_address` 无效 | `{"Error": "Invalid address"}` |
| 发起账户不存在 | `{"Error": "Account[<address>] not exists"}` |
| `frozen_balance <= 0` | `{"Error": "frozenBalance must be positive"}` |
| `0 < frozen_balance < 1_000_000` | `{"Error": "frozenBalance must be greater than or equal to 1 TRX"}` |
| `frozen_balance` 超过账户余额 | `{"Error": "frozenBalance must be less than or equal to accountBalance"}` |
| `resource = TRON_POWER`，但未启用新资源模型 | `{"Error": "ResourceCode error, valid ResourceCode[BANDWIDTH、ENERGY]"}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
