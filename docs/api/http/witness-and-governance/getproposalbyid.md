# /wallet/getproposalbyid

按 ID 查询提案。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetProposalByIdServlet.java`
- Method：`GET` / `POST`
- Response：`protocol.Proposal`（`Tron.proto`）

## 请求参数

GET 从 URL 查询参数读取以下字段。POST 接受 JSON 请求体或 `application/x-www-form-urlencoded` 表单。

| 字段 | 方法 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| `id` | GET | int64 | 是 | 十进制提案 ID |
| `id` | POST | int64 | 是 | 提案 ID，使用数字或数字字符串。数字文本不得超过 64 个字符，且必须能精确转换为 int64。 |
| `visible` | GET / POST | bool | 否 | 地址格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getproposalbyid \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "id": 70
}
'
```

## 响应

| 字段 | 类型 | 说明 |
|---|---|---|
| `proposal_id` | int64 | 提案 ID |
| `proposer_address` | string | 提案人地址 |
| `parameters` | `map<int64, int64>` | 由 `key` 和 `value` 键值对组成的数组 |
| `expiration_time` | int64 | 过期时间（毫秒时间戳） |
| `create_time` | int64 | 创建时间（毫秒时间戳） |
| `approvals` | repeated string | 已赞成的 SR 地址 |
| `state` | enum | `PENDING`（默认值，在 JSON 中省略）/ `DISAPPROVED` / `APPROVED` / `CANCELED` |

响应示例（Nile，`id=70`，将 `getAccountUpgradeCost` 从 9999 TRX 降至 9997 TRX；过期前未达赞成阈值，`approvals` 字段不存在）：

```json
{
  "proposal_id": 70,
  "proposer_address": "412e9d9ea27e51b0307afc7ce64654cf9359b74cec",
  "parameters": [
    { "key": 1, "value": 9997000000 }
  ],
  "expiration_time": 1582381800000,
  "create_time": 1582381197000,
  "state": "DISAPPROVED"
}
```

不存在返回 `{}`。

### 异常响应

| 方法 | 触发条件 | 响应 |
|---|---|---|
| GET / POST | 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| GET | `id` 缺失或无法解析为 int64 | `{"Error": "internal server error"}` |
| POST | JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| POST | URL 编码的表单格式错误 | `{"Error": "INVALID form body"}` |
| POST | `id` 缺失，或值为 `null`、`""` 或 `"null"`（不区分大小写） | `{"Error": "key [id] does not exist"}` |
| POST | `id` 超过 64 个字符或无法精确转换为 int64 | `{"Error": "invalid key [id]: expect a 64-bit integer"}` |
| GET / POST | 服务器内部异常 | `{"Error": "internal server error"}` |
