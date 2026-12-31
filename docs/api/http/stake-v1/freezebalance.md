# /wallet/freezebalance

> **仅适用于 Stake 1.0**。当链参数 #70（`UNFREEZE_DELAY_DAYS`）大于 `0` 时，本接口不再接受新的质押请求。请改用 [`/wallet/freezebalancev2`](../stake-v2/freezebalancev2.md)。

冻结 TRX 获取带宽或能量，可代理给他人。当节点设置 `block.checkFrozenTime=1` 时，冻结时长必须恰好为 3 天。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/FreezeBalanceServlet.java`
- Method：`POST`
- Contract：`protocol.FreezeBalanceContract`（`balance_contract.proto`）

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 冻结账户地址 |
| `frozen_balance` | int64 | 是 | 冻结金额（sun），至少为 1,000,000 sun（1 TRX） |
| `frozen_duration` | int64 | 否 | 冻结天数；省略时默认为 `0`。当 `block.checkFrozenTime=1` 时，必须恰好为 `3`。 |
| `resource` | enum | 否 | `BANDWIDTH` / `ENERGY`；链启用新资源模型时也接受 `TRON_POWER`。默认 `BANDWIDTH` |
| `receiver_address` | string | 否 | 启用资源代理时填写接收方地址。为自己质押时请省略该字段。 |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `visible` | bool | 否 | 地址格式 |

`resource=TRON_POWER` 时请省略 `receiver_address`。TRON Power 不能代理给其他账户。

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/freezebalance \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address":   "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "frozen_balance":  1000000000,
  "frozen_duration": 3,
  "resource":        "BANDWIDTH"
}
'
```

## 响应

启用 Stake 2.0 后，即使请求满足其他校验条件，节点仍会返回以下错误。

```json
{"Error": "freeze v2 is open, old freeze is closed"}
```

在允许使用 Stake 1.0 冻结 TRX 的链上，合法请求会返回未签名的 `protocol.Transaction`。结构示意如下（`txID` / `ref_block_*` / `expiration` / `timestamp` / `raw_data_hex` 的含义同 [`/wallet/createtransaction`](../tx-build-and-broadcast/createtransaction.md)）。

```json
{
  "visible": false,
  "txID": "<由 raw_data 计算>",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
              "owner_address":   "41dd791d6b49e190062d650e6a23c575510d35f2f9",
              "frozen_balance":  1000000000,
              "frozen_duration": 3
          },
          "type_url": "type.googleapis.com/protocol.FreezeBalanceContract"
        },
        "type": "FreezeBalanceContract"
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
| 链参数 #70（`UNFREEZE_DELAY_DAYS`）大于 `0` | `{"Error": "freeze v2 is open, old freeze is closed"}` |
| `owner_address` 不是有效的 21 字节地址 | `{"Error": "Invalid address"}` |
| `owner_address` 对应的账户在链上不存在 | `{"Error": "Account[<addr>] not exists"}` |
| `frozen_balance <= 0` | `{"Error": "frozenBalance must be positive"}` |
| `0 < frozen_balance < 1_000_000` | `{"Error": "frozenBalance must be greater than or equal to 1 TRX"}` |
| 账户已有的冻结记录数不在 `{0,1}` 范围内 | `{"Error": "frozenCount must be 0 or 1"}` |
| `frozen_balance` 超过账户余额 | `{"Error": "frozenBalance must be less than or equal to accountBalance"}` |
| `block.checkFrozenTime=1` 时，`frozen_duration` 不为 `3` | `{"Error": "frozenDuration must be less than <max> days and more than <min> days"}` |
| `resource = TRON_POWER`，但未启用新资源模型 | `{"Error": "ResourceCode error, valid ResourceCode[BANDWIDTH、ENERGY]"}` |
| 已启用新资源模型，`resource = TRON_POWER` 且 `receiver_address` 非空 | `{"Error": "TRON_POWER is not allowed to delegate to other accounts."}` |
| `receiver_address == owner_address` | `{"Error": "receiverAddress must not be the same as ownerAddress"}` |
| `receiver_address` 不是有效的 21 字节地址 | `{"Error": "Invalid receiverAddress"}` |
| `receiver_address` 对应的账户在链上不存在 | `{"Error": "Account[<addr>] not exists"}` |
| `receiver_address` 为合约地址且已启用 `AllowTvmConstantinople` | `{"Error": "Do not allow delegate resources to contract addresses"}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
