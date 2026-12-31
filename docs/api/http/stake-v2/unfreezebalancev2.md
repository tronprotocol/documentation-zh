# /wallet/unfreezebalancev2

发起解冻申请（Stake 2.0）。等待期由链参数 `UNFREEZE_DELAY_DAYS` 决定，到期后通过 [`/wallet/withdrawexpireunfreeze`](withdrawexpireunfreeze.md) 提取。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/UnFreezeBalanceV2Servlet.java`
- Method：`POST`
- Contract：`protocol.UnfreezeBalanceV2Contract`

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 解冻账户地址 |
| `unfreeze_balance` | int64 | 是 | 解冻金额（sun），必须为正数，不能超过所选资源尚未代理的质押金额 |
| `resource` | enum | 否 | `BANDWIDTH`（默认）或 `ENERGY`。启用新资源模型后还可使用 `TRON_POWER`。 |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `visible` | bool | 否 | 地址格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/unfreezebalancev2 \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address":    "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "unfreeze_balance": 1000000000,
  "resource":         "ENERGY"
}
'
```

## 响应

如果发起账户在 Stake 2.0 下没有尚未代理的能量质押余额，示例请求会返回以下错误。

```json
{"Error": "no frozenBalance(Energy)"}
```

校验通过时返回未签名 `protocol.Transaction`，结构示意（`txID` / `ref_block_*` / `expiration` / `timestamp` / `raw_data_hex` 含义同 [`/wallet/createtransaction`](../tx-build-and-broadcast/createtransaction.md)）：

```json
{
  "visible": false,
  "txID": "<由 raw_data 计算>",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "owner_address":    "41dd791d6b49e190062d650e6a23c575510d35f2f9",
            "unfreeze_balance": 1000000000,
            "resource":         "ENERGY"
          },
          "type_url": "type.googleapis.com/protocol.UnfreezeBalanceV2Contract"
        },
        "type": "UnfreezeBalanceV2Contract"
      }
    ],
    "ref_block_bytes": "<由 trx.reference.block 选择的参考区块；默认：solid>",
    "ref_block_hash":  "<由 trx.reference.block 选择的参考区块；默认：solid>",
    "expiration":      "<头块时间戳 + trx.expiration.timeInMilliseconds（默认间隔：60_000 ms）>",
    "timestamp":       "<构造时的系统时间>"
  },
  "raw_data_hex": "<raw_data 的 protobuf 编码>"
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
| 链参数 #70（`UNFREEZE_DELAY_DAYS`）小于或等于 `0` | `{"Error": "Not support UnfreezeV2 transaction, need to be opened by the committee"}` |
| 解码后的 `owner_address` 无效 | `{"Error": "Invalid address"}` |
| 发起账户不存在 | `{"Error": "Account[<address>] does not exist"}` |
| `resource = BANDWIDTH`，但没有对应的冻结记录 | `{"Error": "no frozenBalance(BANDWIDTH)"}` |
| `resource = ENERGY`，但没有对应的冻结记录 | `{"Error": "no frozenBalance(Energy)"}` |
| 已启用新资源模型且 `resource = TRON_POWER`，但没有对应的冻结记录 | `{"Error": "no frozenBalance(TronPower)"}` |
| `resource = TRON_POWER`，但未启用新资源模型 | `{"Error": "ResourceCode error.valid ResourceCode[BANDWIDTH、Energy]"}` |
| `unfreeze_balance` 为零、负数或超过可用质押金额 | `{"Error": "Invalid unfreeze_balance, [<n>] is error"}` |
| 账户已有 32 笔尚未到期的解冻申请 | `{"Error": "Invalid unfreeze operation, unfreezing times is over limit"}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
