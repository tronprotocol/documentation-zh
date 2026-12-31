# /wallet/getpaginatednowwitnesslist

分页查询所有 SR 候选人，按当前总票数排序。总票数包含当前周期的投票变化；结果不限于 27 位活跃 SR，也不限于 `isJobs=true` 的候选人。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetPaginatedNowWitnessListServlet.java`
- Method：`GET` / `POST`
- Response：`api.WitnessList`
- 支持固化接口：`/walletsolidity/getpaginatednowwitnesslist`

## 请求参数

GET 从 URL 查询参数读取以下字段。POST 接受 JSON 请求体或 `application/x-www-form-urlencoded` 表单。

| 字段 | 方法 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| `offset` | GET | int64 | 是 | 起始偏移量 |
| `offset` | POST | int64 | 否 | 起始偏移；Protobuf 默认值为 `0` |
| `limit` | GET | int64 | 是 | 每页条数，上限为 1000 |
| `limit` | POST | int64 | 否 | 分页大小，上限为 1000；Protobuf 默认值为 `0`，此时返回 `{}` |
| `visible` | GET / POST | bool | 否 | 地址格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getpaginatednowwitnesslist \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "offset": 0,
  "limit": 2
}
'
```

## 响应

字段同 [`/wallet/listwitnesses`](listwitnesses.md)，但在排序和分页前，`voteCount` 已包含当前周期的投票变化。`/wallet/listwitnesses` 返回的是已存储的票数。

`limit <= 0`、`offset < 0` 或偏移超出候选人列表时返回 `{}`。`limit` 大于 1000 时会自动按 1000 处理；下一页的偏移应增加实际返回的条目数。

响应示例（Nile，limit=2；`voteCount`、`latestBlockNum`、`latestSlotNum` 等随时间变化）：

```json
{
  "witnesses": [
    {
      "address": "41608e7e1c6f6dcc1679ea512503e41ca0254e0948",
      "voteCount": 5405850746,
      "url": "http://sr-8.com",
      "totalProduced": 1891250,
      "totalMissed": 456,
      "latestBlockNum": 66987972,
      "latestSlotNum": 592482114,
      "isJobs": true
    },
    {
      "address": "4139e58c94e9877bbe5556ee7acc6d6d428a3929e9",
      "voteCount": 2322234750,
      "url": "http://sr-27.com",
      "totalProduced": 1896883,
      "totalMissed": 619,
      "latestBlockNum": 66987973,
      "latestSlotNum": 592482115,
      "isJobs": true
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
| POST | URL 编码的表单格式错误 | `{"Error": "INVALID form body"}` |
| POST | Protobuf 字段解码失败 | `{"Error": "<decoder message>"}` |
| GET / POST | FullNode 在维护期间查询最新区块状态 | `{"Error": "Service temporarily unavailable during maintenance period. Please try again later."}` |
| GET / POST | 服务器内部异常 | `{"Error": "internal server error"}` |
