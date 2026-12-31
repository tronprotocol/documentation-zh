# /wallet/delegateresource

把已冻结资源代理给其他账户使用（Stake 2.0）。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/DelegateResourceServlet.java`
- Method：`POST`
- Contract：`protocol.DelegateResourceContract`

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 出借方地址 |
| `receiver_address` | string | 是 | 接收方地址 |
| `balance` | int64 | 是 | 代理对应的冻结金额（sun），至少为 1,000,000 sun（1 TRX） |
| `resource` | enum | 否 | `BANDWIDTH` / `ENERGY` |
| `lock` | bool | 否 | 是否锁定代理；默认为 `false`。为 `true` 时，锁定期结束前不能撤销代理 |
| `lock_period` | int64 | 否 | `lock=true` 时的锁定时长，以区块数计；省略或为 `0` 时使用 `86_400` 个区块（3 天）。代理要求 #70 `UNFREEZE_DELAY_DAYS` > `0`；自定义锁定期还要求 #78 `MAX_DELEGATE_LOCK_PERIOD` > `86_400` |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `visible` | bool | 否 | 地址格式 |

当 `lock=true` 且已启用自定义锁定期时，`lock_period` 必须非负且不能超过 #78 `MAX_DELEGATE_LOCK_PERIOD` 的值。当 `lock=true` 且未启用自定义锁定期时，`lock_period` 会被忽略，使用默认的 3 天。

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/delegateresource \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address":    "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "receiver_address": "4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a",
  "balance":          1000000000,
  "resource":         "ENERGY",
  "lock":             false
}
'
```

## 响应

如果请求的代理金额超过出借方可用于代理能量的质押金额，节点会返回以下错误。

```json
{"Error": "delegateBalance must be less than or equal to available FreezeEnergyV2 balance"}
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
            "receiver_address": "4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a",
            "balance":          1000000000,
            "resource":         "ENERGY"
          },
          "type_url": "type.googleapis.com/protocol.DelegateResourceContract"
        },
        "type": "DelegateResourceContract"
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
| 链上未启用资源代理 | `{"Error": "No support for resource delegate"}` |
| 链参数 #70（`UNFREEZE_DELAY_DAYS`）小于或等于 `0` | `{"Error": "Not support Delegate resource transaction, need to be opened by the committee"}` |
| 解码后的 `owner_address` 无效 | `{"Error": "Invalid address"}` |
| 发起账户不存在 | `{"Error": "Account[<address>] not exists"}` |
| `balance < 1_000_000`（不足 1 TRX） | `{"Error": "delegateBalance must be greater than or equal to 1 TRX"}` |
| 可代理的带宽不足 | `{"Error": "delegateBalance must be less than or equal to available FreezeBandwidthV2 balance"}` |
| 可代理的能量不足 | `{"Error": "delegateBalance must be less than or equal to available FreezeEnergyV2 balance"}` |
| `resource = TRON_POWER` | `{"Error": "ResourceCode error, valid ResourceCode[BANDWIDTH、ENERGY]"}` |
| 解码后的 `receiver_address` 无效 | `{"Error": "Invalid receiverAddress"}` |
| `receiver_address == owner_address` | `{"Error": "receiverAddress must not be the same as ownerAddress"}` |
| 接收方账户不存在 | `{"Error": "Account[<address>] not exists"}` |
| `lock=true` 且链参数 #78（`MAX_DELEGATE_LOCK_PERIOD`）允许自定义锁定期时，实际生效的 `lock_period` 超出允许范围 | `{"Error": "The lock period of delegate resource cannot be less than 0 and cannot exceed <max>!"}` |
| `lock=true` 且已启用自定义锁定期时，新的锁定期短于同一接收方同一资源的剩余锁定时间 | `{"Error": "The lock period for <Resource> this time cannot be less than the remaining time[<n>ms] of the last lock period for <Resource>!"}` |
| 接收方地址为合约地址 | `{"Error": "Do not allow delegate resources to contract addresses"}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
