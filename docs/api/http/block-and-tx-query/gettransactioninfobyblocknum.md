# /wallet/gettransactioninfobyblocknum

按区块高度返回该区块所有交易的 `TransactionInfo`（执行结果）数组。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetTransactionInfoByBlockNumServlet.java`
- Method：`GET` / `POST`
- Request：`api.NumberMessage`
- Response：`api.TransactionInfoList`
- 支持固化接口：`/walletsolidity/gettransactioninfobyblocknum`

## 请求参数

GET 从 URL 查询参数读取以下字段。POST 接受 JSON 请求体或 `application/x-www-form-urlencoded` 表单。

| 字段 | 方法 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| `num` | GET | int64 | 是 | 区块高度 |
| `num` | POST | int64 | 否 | 区块高度；Protobuf 默认值 `0` 返回 `{}` |
| `visible` | GET / POST | bool | 否 | 地址、文本字段格式；`visible=true` 时 servlet 额外把 `log[].address`（EVM 20 字节）补 `0x41` 前缀后转 base58 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/gettransactioninfobyblocknum \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "num": 66987565
}
'
```

## 响应

返回 JSON 数组（与原 `TransactionInfoList.transactionInfo` 等价），每个元素结构同 [`/wallet/gettransactioninfobyid`](gettransactioninfobyid.md)。

> **注意**：在解析各个交易的 `log` 字段之前，请逐笔确认其结果为 "success"——这是保证数据一致性的推荐做法。

响应示例（区块高度 66987565 共 4 笔交易，截取前 2 笔）：

```json
[
  {
    "id": "ff44a2823a870c12f12a4ca6e7647650356bc2bb5e02c5855312cf2db4c950c1",
    "fee": 267000,
    "blockNumber": 66987565,
    "blockTimeStamp": 1777445121000,
    "contractResult": [""],
    "receipt": { "net_fee": 267000 }
  },
  {
    "id": "0419405287081aa44f4d78725e6fabac8d14e71abf9e28825ad4f4e61a5bccb7",
    "fee": 267000,
    "blockNumber": 66987565,
    "blockTimeStamp": 1777445121000,
    "contractResult": [""],
    "receipt": { "net_fee": 267000 }
  }
]
```

空区块（无交易）返回 `[]`；`num <= 0` 时返回 `{}`。

### 异常响应

| 方法 | 触发条件 | 响应 |
|---|---|---|
| GET / POST | 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| GET | `num` 缺失或不是有效的 `int64` 整数 | `{"Error": "internal server error"}` |
| POST | JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| POST | URL 编码的表单格式错误 | `{"Error": "INVALID form body"}` |
| POST | Protobuf 字段解码失败 | `{"Error": "<decoder message>"}` |
| GET / POST | 服务器内部异常 | `{"Error": "internal server error"}` |
