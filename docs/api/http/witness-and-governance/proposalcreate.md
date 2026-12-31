# /wallet/proposalcreate

已注册的 SR 候选人可以发起修改链参数的提案。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/ProposalCreateServlet.java`
- Method：`POST`
- Contract：`protocol.ProposalCreateContract`（`proposal_contract.proto`）

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 已注册的 SR 候选人地址 |
| `parameters` | array<{key, value}> | 是 | 提案参数项；`key` 为参数编号，`value` 为目标取值 |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `visible` | bool | 否 | 地址格式 |

提案参数项的 `key` 使用链参数的数字编号，而 [`/wallet/getchainparameters`](getchainparameters.md) 响应中的 `key` 使用字符串参数名。例如，提案参数编号 `20` 对应查询响应中的 `getAllowMultiSign`。

网络支持参数 `101`（`CLOSE_EXCHANGE`）后，每次提案只能将 `getCloseExchange` 提高一级（`0 → 1 → 2`）。同一提案可同时设置参数 `101` 和其他有效参数。如果 `getCloseExchange` 已为 `1` 或 `2`，新提案就不能再设置参数 `12`（`EXCHANGE_CREATE_FEE`）或 `98`（`ALLOW_HARDEN_EXCHANGE_CALCULATION`）。

> 请将 `parameters` 作为数组提交，每个元素的格式为 `{"key": N, "value": V}`。如果使用 `{"20": 1}` 这样的映射，解析后该项的键和值均为 `0`，无法通过参数 `0` 的校验。

示例（创建提案，将 20 号链参数 `getAllowMultiSign` 设为 1）：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/proposalcreate \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1",
  "parameters": [
    {"key": 20, "value": 1}
  ]
}
'
```

## 响应

返回未签名 `protocol.Transaction`。

响应示例（`txID`、`ref_block_*`、`expiration`、`timestamp`、`raw_data_hex` 因构造时机而异）：

```json
{
  "visible": false,
  "txID": "e7676fa5abbca3ad505d1272c6231246e0906bf49613b60e608455bcefb7da56",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "owner_address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1",
            "parameters": [
              { "key": 20, "value": 1 }
            ]
          },
          "type_url": "type.googleapis.com/protocol.ProposalCreateContract"
        },
        "type": "ProposalCreateContract"
      }
    ],
    "ref_block_bytes": "27e2",
    "ref_block_hash": "c4c88851291881b3",
    "expiration": 1777446546000,
    "timestamp": 1777446488573
  },
  "raw_data_hex": "0a0227e22208c4c88851291881b340d0d4c7c0dd335a58081012540a33747970652e676f6f676c65617069732e636f6d2f70726f746f636f6c2e50726f706f73616c437265617465436f6e7472616374121d0a15419c7c7049d26108be0dcb5f78479c6ff27ba101d112040814100170fd93c4c0dd33"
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
| `parameters` 为空 | `{"Error": "This proposal has no parameter."}` |
| 其他参数无效或未满足前置条件 | `{"Error": "<validation message>"}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
