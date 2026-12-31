# /wallet/getassetissuelistbyname

按代币名称查询所有同名 TRC-10。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetAssetIssueListByNameServlet.java`
- Method：`GET` / `POST`
- Response：`api.AssetIssueList`
- 支持固化接口：`/walletsolidity/getassetissuelistbyname`

## 请求参数

GET 从 URL 查询参数读取以下字段。POST 接受 JSON 请求体或 `application/x-www-form-urlencoded` 表单。

| 字段 | 方法 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| `value` | GET | string | 是 | 代币名称。`visible=false` 时使用 UTF-8 字节的十六进制表示，`visible=true` 时使用明文 |
| `value` | POST | string | 否 | 编码方式与 GET 相同。在 `visible=false` 时省略该字段会返回 `{}` |
| `visible` | GET / POST | bool | 否 | 地址、文本字段格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getassetissuelistbyname \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "value": "54524e"
}
'
```

## 响应

| 字段 | 类型 | 说明 |
|---|---|---|
| `assetIssue` | repeated AssetIssueContract | 所有同名代币 |

响应示例（Nile name `54524e` 解码为 `TRN`，存在两个同名代币，截取前 2 项）：

```json
{
  "assetIssue": [
    {
      "owner_address": "414607716a6ca8fe2dc8f9e27c349a435191e48639",
      "name": "54524e",
      "abbr": "544e",
      "total_supply": 100000000000000000,
      "frozen_supply": [{ "frozen_amount": 1, "frozen_days": 1 }],
      "trx_num": 1,
      "num": 1,
      "start_time": 1737613011138,
      "end_time": 2053134849000,
      "description": "74726964656e74",
      "url": "68747470733a2f2f7777772e74726964656e742e636f6d",
      "free_asset_net_limit": 20,
      "public_free_asset_net_limit": 1,
      "id": "1005415"
    },
    {
      "owner_address": "41088a2bfcb1c7271029fd69a66859d55560895884",
      "name": "54524e",
      "abbr": "544e",
      "total_supply": 100000000000000000,
      "trx_num": 1,
      "precision": 6,
      "num": 1,
      "id": "1005416"
    }
  ]
}
```

无匹配返回 `{}`。

### 异常响应

| 方法 | 触发条件 | 响应 |
|---|---|---|
| GET / POST | 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| GET / POST | `value` 无法按十六进制解码（`visible=false`）或缺失（`visible=true`） | `{"Error": "internal server error"}` |
| POST | JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| POST | URL 编码的表单格式错误 | `{"Error": "INVALID form body"}` |
| GET / POST | 服务器内部异常 | `{"Error": "internal server error"}` |
