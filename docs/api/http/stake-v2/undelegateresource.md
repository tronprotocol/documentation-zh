# /wallet/undelegateresource

撤销资源代理（Stake 2.0），收回代理量。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/UnDelegateResourceServlet.java`
- Method：`POST`
- Contract：`protocol.UnDelegateResourceContract`

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 出借方地址 |
| `receiver_address` | string | 是 | 接收方地址 |
| `balance` | int64 | 是 | 撤销代理的金额（sun），必须为正数，不能超过该资源的未锁定代理余额 |
| `resource` | enum | 否 | `BANDWIDTH` / `ENERGY` |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `visible` | bool | 否 | 地址格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/undelegateresource \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address":    "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "receiver_address": "4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a",
  "balance":          1000000000,
  "resource":         "ENERGY"
}
'
```

## 响应

如果出借方未向接收方代理 Stake 2.0 资源，节点会返回以下错误。

```json
{"Error": "delegated Resource does not exist"}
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
          "type_url": "type.googleapis.com/protocol.UnDelegateResourceContract"
        },
        "type": "UnDelegateResourceContract"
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
| 链参数 #70（`UNFREEZE_DELAY_DAYS`）小于或等于 `0` | `{"Error": "Not support unDelegate resource transaction, need to be opened by the committee"}` |
| 解码后的 `owner_address` 无效 | `{"Error": "Invalid address"}` |
| 发起账户不存在 | `{"Error": "Account[<address>] does not exist"}` |
| 解码后的 `receiver_address` 无效 | `{"Error": "Invalid receiverAddress"}` |
| `receiver_address == owner_address` | `{"Error": "receiverAddress must not be the same as ownerAddress"}` |
| 出借方未向接收方代理 Stake 2.0 资源 | `{"Error": "delegated Resource does not exist"}` |
| `balance <= 0` | `{"Error": "unDelegateBalance must be more than 0 TRX"}` |
| 未锁定的带宽不足 | `{"Error": "insufficient delegatedFrozenBalance(BANDWIDTH), request=<n>, unlock_balance=<m>"}` |
| 未锁定的能量不足 | `{"Error": "insufficient delegateFrozenBalance(Energy), request=<n>, unlock_balance=<m>"}` |
| `resource = TRON_POWER` | `{"Error": "ResourceCode error.valid ResourceCode[BANDWIDTH、Energy]"}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
