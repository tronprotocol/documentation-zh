# /wallet/votewitnessaccount

构造一笔为超级代表（SR）候选人投票的未签名交易。交易执行后，本次投票将覆盖账户此前的全部投票。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/VoteWitnessAccountServlet.java`
- Method：`POST`
- Contract：`protocol.VoteWitnessContract`（`witness_contract.proto`）

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 投票账户地址 |
| `votes` | `array<Vote>` | 是 | 投票列表（1–30 项） |
| `votes[].vote_address` | string | 是 | SR 候选人地址 |
| `votes[].vote_count` | int64 | 是 | 票数，必须为正数。每票需要 1 TRON Power。 |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `visible` | bool | 否 | 地址格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/votewitnessaccount \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "votes": [
    {
      "vote_address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1",
      "vote_count": 100
    }
  ]
}
'
```

## 响应

总票数不能超过账户的 TRON Power。如果账户没有 TRON Power，示例中投 100 票的请求会失败。错误信息显示的是总票数乘以 1,000,000 后的数值。

```json
{"Error": "The total number of votes[100000000] is greater than the tronPower[0]"}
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
            "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
            "votes": [
              {
                "vote_address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1",
                "vote_count": 100
              }
            ]
          },
          "type_url": "type.googleapis.com/protocol.VoteWitnessContract"
        },
        "type": "VoteWitnessContract"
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
| 解码后的 `owner_address` 无效 | `{"Error": "Invalid address"}` |
| `votes` 列表为空 | `{"Error": "VoteNumber must more than 0"}` |
| `votes` 超过 30 项 | `{"Error": "VoteNumber more than maxVoteNumber 30"}` |
| 解码后的 `votes[].vote_address` 无效 | `{"Error": "Invalid vote address!"}` |
| `votes[].vote_count <= 0` | `{"Error": "vote count must be greater than 0"}` |
| 候选人地址没有对应的账户 | `{"Error": "Account[<address>] not exists"}` |
| 该地址未注册为 SR 候选人 | `{"Error": "Witness[<address>] not exists"}` |
| 发起账户不存在 | `{"Error": "Account[<address>] not exists"}` |
| 总票数超过账户的 TRON Power | `{"Error": "The total number of votes[<n>] is greater than the tronPower[<m>]"}` |
| 累加票数或将总票数乘以 1,000,000 时发生溢出 | `{"Error": "<overflow message>"}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
