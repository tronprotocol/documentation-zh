# /wallet/createwitness

申请成为超级代表（SR）候选人。费用由当前链参数 `getAccountUpgradeCost` 决定，单位为 sun；默认值为 9,999,000,000 sun（9999 TRX）。治理提案可以修改该费用。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/CreateWitnessServlet.java`
- Method：`POST`
- Contract：`protocol.WitnessCreateContract`

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 申请账户地址 |
| `url` | string | 是 | 候选人 URL（1–256 字节）。默认将 UTF-8 字节编码为十六进制字符串，`visible=true` 时使用明文 |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `visible` | bool | 否 | 地址、文本字段格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/createwitness \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "url":           "68747470733a2f2f747261782e696f"
}
'
```

## 响应

如果账户余额低于当前链参数 `getAccountUpgradeCost` 的值，节点会返回以下错误。

```json
{"Error": "balance < AccountUpgradeCost"}
```

校验通过时返回未签名 `protocol.Transaction`，结构示意（`txID` / `ref_block_*` / `expiration` / `timestamp` / `raw_data_hex` 含义同 [`/wallet/createtransaction`](../tx-build-and-broadcast/createtransaction.md)）：

```json
{
  "visible": false,
  "txID": "<由 raw_data 计算>",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
            "url":           "68747470733a2f2f747261782e696f"
          },
          "type_url": "type.googleapis.com/protocol.WitnessCreateContract"
        },
        "type": "WitnessCreateContract"
      }
    ],
    "ref_block_bytes": "<由 trx.reference.block 选择的参考区块；默认：solid>",
    "ref_block_hash":  "<由 trx.reference.block 选择的参考区块；默认：solid>",
    "expiration":      "<头块时间戳 + trx.expiration.timeInMilliseconds（默认间隔：60_000 ms）>",
    "timestamp":       "<构造时的系统时间>"
  },
  "raw_data_hex": "<raw_data 的 protobuf 编码>"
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
| 解码后的 `owner_address` 无效 | `{"Error": "Invalid address"}` |
| `url` 无效（为空或过长） | `{"Error": "Invalid url"}` |
| 发起账户不存在 | `{"Error": "account[<address>] not exists"}` |
| 该地址已注册为 SR 候选人 | `{"Error": "Witness[<address>] has existed"}` |
| 账户余额低于 `AccountUpgradeCost`（默认 9999 TRX） | `{"Error": "balance < AccountUpgradeCost"}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
