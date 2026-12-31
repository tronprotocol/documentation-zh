# /wallet/getpaginatedproposallist

分页获取提案列表。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetPaginatedProposalListServlet.java`
- Method：`GET` / `POST`
- Response：`api.ProposalList`

## 请求参数

GET 从 URL 查询参数读取以下字段；POST 从 JSON 请求体读取。

| 字段 | 方法 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| `offset` | GET | int64 | 是 | 从 ID 为 `offset + 1` 的提案开始查询 |
| `offset` | POST | int64 | 否 | 从 ID 为 `offset + 1` 的提案开始查询；Protobuf 默认值为 `0` |
| `limit` | GET | int64 | 是 | 每页条数，上限为 1000 |
| `limit` | POST | int64 | 否 | 分页大小，上限为 1000；Protobuf 默认值为 `0`，此时返回 `{}` |
| `visible` | GET / POST | bool | 否 | 地址格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getpaginatedproposallist \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "offset": 0,
  "limit": 1
}
'
```

## 响应

字段同 [`/wallet/listproposals`](listproposals.md)。如果 `offset` 为负数或大于等于最新提案 ID，或 `limit` 小于等于零，则返回 `{}`。

响应示例（Nile，`limit=1`，仅展示一条赞成记录）：

```json
{
  "proposals": [
    {
      "proposal_id": 1,
      "proposer_address": "41217179d498883cdbda5699402905d1feb258796c",
      "parameters": [
        { "key": 9,  "value": 1 },
        { "key": 10, "value": 1 }
      ],
      "expiration_time": 1572597600000,
      "create_time": 1572596523000,
      "approvals": [
        "41217179d498883cdbda5699402905d1feb258796c"
      ],
      "state": "APPROVED"
    }
  ]
}
```

### 异常响应

| 方法 | 触发条件 | 响应 |
|---|---|---|
| GET / POST | 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| GET | 缺少 `offset` 或 `limit`，或其中任一参数无法解析为 int64 | `{"Error": "internal server error"}` |
| POST | JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| POST | Protobuf 字段解码失败 | `{"Error": "<decoder message>"}` |
| GET / POST | 服务器内部异常 | `{"Error": "internal server error"}` |
