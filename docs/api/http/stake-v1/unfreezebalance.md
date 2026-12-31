# /wallet/unfreezebalance

> **存量保留**：与 `freezebalance` 不同，本接口在 Stake 2.0 启用后**仍可正常调用**——`UnfreezeBalanceActuator` 没有 `supportUnfreezeDelay` 网关，存量 V1 仓位需要通过它解冻。新业务请使用 [`/wallet/unfreezebalancev2`](../stake-v2/unfreezebalancev2.md)。

解冻已到期的 Stake 1.0 资产。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/UnFreezeBalanceServlet.java`
- Method：`POST`
- Contract：`protocol.UnfreezeBalanceContract`

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 解冻账户地址 |
| `resource` | enum | 否 | `BANDWIDTH` / `ENERGY`；链启用新资源模型时也接受 `TRON_POWER`。默认 `BANDWIDTH` |
| `receiver_address` | string | 否 | 代理时填代理目标地址 |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `visible` | bool | 否 | 地址格式 |

仅在启用新资源模型且解冻账户自身的质押时才能使用 `TRON_POWER`。解冻已代理的质押时仅支持 `BANDWIDTH` 和 `ENERGY`。

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/unfreezebalance \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "resource":      "BANDWIDTH"
}
'
```

## 响应

如果账户没有为获取带宽而冻结的 Stake 1.0 余额，示例请求会返回以下错误。

```json
{"Error": "no frozenBalance(BANDWIDTH)"}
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
              "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9"
          },
          "type_url": "type.googleapis.com/protocol.UnfreezeBalanceContract"
        },
        "type": "UnfreezeBalanceContract"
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
| `owner_address` 不是有效的 21 字节地址 | `{"Error": "Invalid address"}` |
| `owner_address` 对应的账户在链上不存在 | `{"Error": "Account[<addr>] does not exist"}` |
| `receiver_address == owner_address` | `{"Error": "receiverAddress must not be the same as ownerAddress"}` |
| `receiver_address` 不是有效的 21 字节地址 | `{"Error": "Invalid receiverAddress"}` |
| 已设置 `receiver_address`，但 `AllowTvmConstantinople=0` 且接收方账户不存在 | `{"Error": "Receiver Account[<addr>] does not exist"}` |
| 已设置 `receiver_address`，但没有从出借方到该接收方的资源代理记录 | `{"Error": "delegated Resource does not exist"}` |
| 解冻已代理的 `BANDWIDTH` 时，代理记录中的带宽冻结金额为 0 | `{"Error": "no delegatedFrozenBalance(BANDWIDTH)"}` |
| 解冻已代理的 `ENERGY` 时，代理记录中的能量冻结金额为 0 | `{"Error": "no delegateFrozenBalance(Energy)"}` |
| 接收方账户中记录的受托冻结金额小于代理金额。此项检查适用于 `AllowTvmConstantinople=0` 的情况，也适用于 `AllowTvmSolidity059!=1` 且接收方为已存在的非合约账户的情况 | `{"Error": "AcquiredDelegatedFrozenBalanceFor<Resource>[<X>] < delegated<Resource>[<Y>]"}` |
| 解冻已代理的资源时，代理尚未到期 | `{"Error": "It's not time to unfreeze."}` |
| 解冻自身的 `BANDWIDTH` 时，账户没有对应的冻结记录 | `{"Error": "no frozenBalance(BANDWIDTH)"}` |
| 解冻自身的 `BANDWIDTH` 时，所有冻结记录均未到期 | `{"Error": "It's not time to unfreeze(BANDWIDTH)."}` |
| 解冻自身的 `ENERGY` 时，账户没有对应的冻结记录 | `{"Error": "no frozenBalance(Energy)"}` |
| 解冻自身的 `ENERGY` 时，冻结尚未到期 | `{"Error": "It's not time to unfreeze(Energy)."}` |
| 启用新资源模型后，账户没有为获取 TRON Power 而冻结的 TRX | `{"Error": "no frozenBalance(TronPower)"}` |
| 用于获取 TRON Power 的质押尚未到期 | `{"Error": "It's not time to unfreeze(TronPower)."}` |
| 解冻已代理的质押时选择了 `resource = TRON_POWER`，或在未启用新资源模型时为自己的质押选择了该资源类型 | `{"Error": "ResourceCode error.valid ResourceCode[BANDWIDTH、Energy]"}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
