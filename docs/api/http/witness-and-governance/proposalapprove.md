# /wallet/proposalapprove

已注册的 SR 候选人可以赞成提案或取消此前的赞成。提案表决时只统计活跃 SR 的赞成票。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/ProposalApproveServlet.java`
- Method：`POST`
- Contract：`protocol.ProposalApproveContract`

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 已注册的 SR 候选人地址 |
| `proposal_id` | int64 | 是 | 提案 ID |
| `is_add_approval` | bool | 否 | `true`=赞成，`false`=取消赞成；省略时默认为 `false` |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `visible` | bool | 否 | 地址格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/proposalapprove \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address":   "419c7c7049d26108be0dcb5f78479c6ff27ba101d1",
  "proposal_id":     1,
  "is_add_approval": true
}
'
```

## 响应

请从 [`/wallet/listproposals`](listproposals.md) 中选择尚未过期且处于待表决状态的提案。省略 `state` 表示状态为 `PENDING`。提交请求前请检查 `expiration_time`。如果提案 `1` 已过期，节点会返回以下错误。

```json
{"Error": "Proposal[1] expired"}
```

省略 `is_add_approval` 时，节点会构造一笔取消赞成的交易。如果该候选人此前未赞成该提案，请求会失败。

在提案 `1` 处于待表决状态时，投赞成票的未签名 `protocol.Transaction` 示例如下（`txID` / `ref_block_*` / `expiration` / `timestamp` / `raw_data_hex` 的含义同 [`/wallet/createtransaction`](../tx-build-and-broadcast/createtransaction.md)）。

```json
{
  "visible": false,
  "txID": "<由 raw_data 计算>",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "owner_address":   "419c7c7049d26108be0dcb5f78479c6ff27ba101d1",
            "proposal_id":     1,
            "is_add_approval": true
          },
          "type_url": "type.googleapis.com/protocol.ProposalApproveContract"
        },
        "type": "ProposalApproveContract"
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
| 发起账户不存在 | `{"Error": "Account[<address>] not exists"}` |
| `owner_address` 未注册为 SR 候选人 | `{"Error": "Witness[<address>] not exists"}` |
| 提案 ID 超过最新提案 ID，或数据库中没有对应的提案 | `{"Error": "Proposal[<id>] not exists"}` |
| 提案已过期 | `{"Error": "Proposal[<id>] expired"}` |
| 提案已撤销 | `{"Error": "Proposal[<id>] canceled"}` |
| `is_add_approval=false`，但此前未赞成该提案 | `{"Error": "Witness[<address>]has not approved proposal[<id>] before"}` |
| `is_add_approval=true`，但此前已赞成该提案 | `{"Error": "Witness[<address>]has approved proposal[<id>] before"}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
