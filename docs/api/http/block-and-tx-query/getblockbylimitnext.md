# /wallet/getblockbylimitnext

获取区间 `[startNum, endNum)` 的区块列表（不包含 endNum）。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetBlockByLimitNextServlet.java`
- Method：`GET` / `POST`
- Request：`api.BlockLimit`
- 支持固化接口：`/walletsolidity/getblockbylimitnext`

## 请求参数

GET 从 URL 查询参数读取以下字段。POST 接受 JSON 请求体或 `application/x-www-form-urlencoded` 表单。

| 字段 | 方法 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| `startNum` | GET | int64 | 是 | 起始区块高度（包含） |
| `startNum` | POST | int64 | 否 | 起始区块高度（包含）；Protobuf 默认值为 `0` |
| `endNum` | GET | int64 | 是 | 结束区块高度（不包含） |
| `endNum` | POST | int64 | 否 | 结束区块高度（不包含）；Protobuf 默认值为 `0` |
| `visible` | GET / POST | bool | 否 | 地址、文本字段格式 |

`endNum` 必须为正数且大于 `startNum`。查询范围最多包含 100 个区块。

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getblockbylimitnext \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{ "startNum": 66987565, "endNum": 66987567 }
'
```

## 响应

返回 `api.BlockList`：

| 字段 | 类型 | 说明 |
|---|---|---|
| `block` | repeated Block | 区块数组 |

响应示例（省略 `transactions` 内容）：

```json
{
  "block": [
    {
      "blockID": "0000000003fe262d52bfa4b2814f816fd2e57af5b98a33d60d8630a03a908e0e",
      "block_header": {
        "raw_data": {
          "number": 66987565,
          "txTrieRoot": "faf8fe3858339ead25cc892461c82a59b84dca4a51c45b026676bf3f45a352a2",
          "witness_address": "41b2f713d57dbcec679d93a8849fa0cd0e4db594ba",
          "parentHash": "0000000003fe262c85cd6b02033f4c3e5c1efa35de256a17bd906dc61fb1aeed",
          "version": 34,
          "timestamp": 1777445121000
        },
        "witness_signature": "5b3cf6cb15d52947989f7726f4907a144b39ccd667a1a0f98707b40cdfe65b96173ddf34ae8dcc5e78f136e0cf903a15c7128984aa2191f02333209d1879d3f900"
      },
      "transactions": [ /* ... */ ]
    },
    {
      "blockID": "0000000003fe262e...",
      "block_header": { /* ... */ },
      "transactions": [ /* ... */ ]
    }
  ]
}
```

范围无效时返回 `{}`。范围有效但其中没有可用区块时，返回 `{"block":[]}`。

### 异常响应

| 方法 | 触发条件 | 响应 |
|---|---|---|
| GET / POST | 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| GET | `startNum` 或 `endNum` 缺失，或不是有效的 `int64` 整数 | `{"Error": "internal server error"}` |
| POST | JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| POST | URL 编码的表单格式错误 | `{"Error": "INVALID form body"}` |
| POST | Protobuf 字段解码失败 | `{"Error": "<decoder message>"}` |
| GET / POST | 服务器内部异常 | `{"Error": "internal server error"}` |
