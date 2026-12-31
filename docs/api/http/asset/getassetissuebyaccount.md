# /wallet/getassetissuebyaccount

查询某账户作为发行方发行的所有 TRC-10。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetAssetIssueByAccountServlet.java`
- Method：`GET` / `POST`
- Response：`api.AssetIssueList`

## 请求参数

GET 从 URL 查询参数读取以下字段。POST 接受 JSON 请求体或 `application/x-www-form-urlencoded` 表单。

| 字段 | 方法 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| `address` | GET | string | 是 | 账户地址 |
| `address` | POST | string | 否 | 账户地址；省略时使用 Protobuf 空地址并返回 `{}` |
| `visible` | GET / POST | bool | 否 | 地址、文本字段格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getassetissuebyaccount \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "address": "41088a2bfcb1c7271029fd69a66859d55560895884"
}
'
```

## 响应

| 字段 | 类型 | 说明 |
|---|---|---|
| `assetIssue` | repeated AssetIssueContract | 该账户发行的 TRC-10 列表（结构见 `asset_issue_contract.proto`，字段同 [`/wallet/createassetissue`](createassetissue.md) 请求体） |

响应示例：

```json
{
  "assetIssue": [
    {
      "owner_address": "41088a2bfcb1c7271029fd69a66859d55560895884",
      "name": "54524e",
      "abbr": "544e",
      "total_supply": 100000000000000000,
      "frozen_supply": [{ "frozen_amount": 1, "frozen_days": 1 }],
      "trx_num": 1,
      "precision": 6,
      "num": 1,
      "start_time": 1737690890434,
      "end_time": 2053134849000,
      "vote_score": 1,
      "description": "7465737420747263313020636f696e20666f72206e696c65",
      "url": "68747470733a2f2f6e696c6565782e696f2f",
      "free_asset_net_limit": 10000,
      "public_free_asset_net_limit": 20000,
      "id": "1005416"
    }
  ]
}
```

未发行返回 `{}`。

### 异常响应

| 方法 | 触发条件 | 响应 |
|---|---|---|
| GET / POST | 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| GET | `address` 无法按十六进制解码（`visible=false`） | `{"Error": "internal server error"}` |
| GET | 长度为 34 个字符的 `address` 含有非法 Base58 字符（`visible=true`） | `{"Error": "INVALID address"}` |
| GET | `address` 的长度、前缀或校验和不正确（`visible=true`） | `{}` |
| POST | `address` 无法按十六进制解码（`visible=false`） | `{"Error": "<line>:<column>: INVALID hex String"}` |
| POST | `address` 不是有效的 Base58Check 地址（`visible=true`），原因可能是含有非法字符，或长度、前缀、校验和不正确 | `{"Error": "<line>:<column>: invalid address for field: protocol.Account.address"}` |
| POST | JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| POST | URL 编码的表单格式错误 | `{"Error": "INVALID form body"}` |
| POST | Protobuf 字段解码失败 | `{"Error": "<decoder message>"}` |
| GET / POST | 服务器内部异常 | `{"Error": "internal server error"}` |
