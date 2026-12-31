# /wallet/updateBrokerage

已注册的 SR 候选人可以修改自己的奖励分成比例（佣金）。新的佣金比例从下一个维护周期开始生效。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/UpdateBrokerageServlet.java`
- Method：`POST`
- Contract：`protocol.UpdateBrokerageContract`（`storage_contract.proto`）

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 已注册的 SR 候选人地址 |
| `brokerage` | int32 | 否 | 新佣金百分比 0–100；省略时默认为合法值 `0` |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `visible` | bool | 否 | 地址格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/updateBrokerage \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1",
  "brokerage": 20
}
'
```

## 响应

返回未签名 `protocol.Transaction`。

响应示例（`txID`、`ref_block_*`、`expiration`、`timestamp`、`raw_data_hex` 因构造时机而异）：

```json
{
  "visible": false,
  "txID": "63732aa3bc1e95227af2d09782d430f7032ee9500bf035d4fd82001f50744745",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "brokerage": 20,
            "owner_address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1"
          },
          "type_url": "type.googleapis.com/protocol.UpdateBrokerageContract"
        },
        "type": "UpdateBrokerageContract"
      }
    ],
    "ref_block_bytes": "27c9",
    "ref_block_hash": "c22bba19ac9d6cf3",
    "expiration": 1777446471000,
    "timestamp": 1777446411781
  },
  "raw_data_hex": "0a0227c92208c22bba19ac9d6cf340d88ac3c0dd335a55083112510a34747970652e676f6f676c65617069732e636f6d2f70726f746f636f6c2e55706461746542726f6b6572616765436f6e747261637412190a15419c7c7049d26108be0dcb5f78479c6ff27ba101d110147085bcbfc0dd33"
}
```

### 异常响应

| 触发条件 | 响应 |
|---|---|
| 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| URL 编码的表单格式错误 | `{"Error": "INVALID form body"}` |
| Protobuf 字段解码失败 | `{"Error": "<decoder message>"}` |
| `Permission_id` 未通过 32 位整数校验 | `{"Error": "invalid Permission_id: expect a 32-bit integer"}` |
| 链上未启用 ChangeDelegation 提案 | `{"Error": "contract type error, unexpected type [UpdateBrokerageContract]"}` |
| 解码后的 `owner_address` 无效 | `{"Error": "Invalid ownerAddress"}` |
| `brokerage` 不在 [0, 100] 范围内 | `{"Error": "Invalid brokerage"}` |
| `owner_address` 未注册为 SR 候选人 | `{"Error": "Not existed witness:<address hex>"}` |
| 存在该 SR 候选人的记录，但对应的账户不存在 | `{"Error": "Account does not exist"}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
