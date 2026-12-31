# /wallet/getblockbylatestnum

获取最新的 N 个区块。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetBlockByLatestNumServlet.java`
- Method：`GET` / `POST`
- Request：`api.NumberMessage`
- 支持固化接口：`/walletsolidity/getblockbylatestnum`

## 请求参数

GET 从 URL 查询参数读取以下字段。POST 接受 JSON 请求体或 `application/x-www-form-urlencoded` 表单。

| 字段 | 方法 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| `num` | GET | int64 | 是 | 要获取的最新区块数量（1–99） |
| `num` | POST | int64 | 否 | 要获取的最新区块数量（1–99）。默认值为 `0`，此时返回 `{}` |
| `visible` | GET / POST | bool | 否 | 地址、文本字段格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getblockbylatestnum \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{ "num": 2 }
'
```

## 响应

返回 `api.BlockList`，按区块高度升序排列（从旧到新）；字段同 [`/wallet/getblockbylimitnext`](getblockbylimitnext.md)。

响应示例（最近 2 个 Nile 区块，省略 `transactions` 内容）：

```json
{
  "block": [
    {
      "blockID": "0000000003fe266bf6b6d392f654dc2e5011601546ed04623d9fcc4e9d439a25",
      "block_header": { /* ... */ },
      "transactions": [ /* ... */ ]
    },
    {
      "blockID": "0000000003fe266c55d8ec678995cff469dd46ee18671a96f5866f8cb227eed8",
      "block_header": {
        "raw_data": {
          "number": 66987628,
          "txTrieRoot": "1e45d06980078902492470bbce85cf652261f50881503ee81df6fd041af98848",
          "witness_address": "416606973497a56dcfcedb684e60a2386f2ae39db5",
          "parentHash": "0000000003fe266bf6b6d392f654dc2e5011601546ed04623d9fcc4e9d439a25",
          "version": 34,
          "timestamp": 1777445310000
        },
        "witness_signature": "22bb7fdb5cdd33b8eca9104925f0dbd89f65d8e6ee4f7eed6f21d81b1428977e521865406b3ef70abc77b051d930081c2b9e368dc3f2c20c4b5e31187ba945bd00"
      },
      "transactions": [ /* ... */ ]
    }
  ]
}
```

### 异常响应

| 方法 | 触发条件 | 响应 |
|---|---|---|
| GET / POST | 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| GET | `num` 缺失或不是有效的 `int64` 整数 | `{"Error": "internal server error"}` |
| POST | JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| POST | URL 编码的表单格式错误 | `{"Error": "INVALID form body"}` |
| POST | Protobuf 字段解码失败 | `{"Error": "<decoder message>"}` |
| GET / POST | `num` 是有效的 `int64` 整数，但超出 1–99 的范围 | `{}` |
| GET / POST | 服务器内部异常 | `{"Error": "internal server error"}` |
