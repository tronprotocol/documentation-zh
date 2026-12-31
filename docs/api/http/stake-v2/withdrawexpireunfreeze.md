# /wallet/withdrawexpireunfreeze

提取已到期的解冻 TRX 到余额（Stake 2.0）。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/WithdrawExpireUnfreezeServlet.java`
- Method：`POST`
- Contract：`protocol.WithdrawExpireUnfreezeContract`

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 账户地址 |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `visible` | bool | 否 | 地址格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/withdrawexpireunfreeze \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9"
}
'
```

## 响应

如果账户没有已到期且可提取的 TRX，节点会返回以下错误。

```json
{"Error": "no unFreeze balance to withdraw "}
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
          "type_url": "type.googleapis.com/protocol.WithdrawExpireUnfreezeContract"
        },
        "type": "WithdrawExpireUnfreezeContract"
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
| Protobuf 字段解码失败 | `{"Error": "<decoder message>"}` |
| `Permission_id` 未通过 32 位整数校验 | `{"Error": "invalid Permission_id: expect a 32-bit integer"}` |
| 链参数 #70（`UNFREEZE_DELAY_DAYS`）小于或等于 `0` | `{"Error": "Not support WithdrawExpireUnfreeze transaction, need to be opened by the committee"}` |
| 解码后的 `owner_address` 无效 | `{"Error": "Invalid address"}` |
| 发起账户不存在 | `{"Error": "Account[<address>] not exists"}` |
| 没有已到期且可提取的解冻余额 | `{"Error": "no unFreeze balance to withdraw "}` |
| 累加余额时溢出 | `{"Error": "<overflow message>"}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
