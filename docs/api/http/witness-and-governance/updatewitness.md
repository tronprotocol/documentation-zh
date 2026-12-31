# /wallet/updatewitness

修改 SR 候选人 URL（仅候选人本人）。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/UpdateWitnessServlet.java`
- Method：`POST`
- Contract：`protocol.WitnessUpdateContract`

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 候选人地址 |
| `update_url` | string | 是 | 新 URL（1–256 字节）。默认将 UTF-8 字节编码为十六进制字符串，`visible=true` 时使用明文。 |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `visible` | bool | 否 | 地址、文本字段格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/updatewitness \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1",
  "update_url":    "68747470733a2f2f747261782e696f"
}
'
```

## 响应

返回未签名 `protocol.Transaction`。

响应示例（`txID`、`ref_block_*`、`expiration`、`timestamp`、`raw_data_hex` 因构造时机而异）：

```json
{
  "visible": false,
  "txID": "9452c5a333ccd579a720e406c2acb0b11d26cad7a8c01876ba3cfddc10f250b5",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "owner_address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1",
            "update_url": "68747470733a2f2f747261782e696f"
          },
          "type_url": "type.googleapis.com/protocol.WitnessUpdateContract"
        },
        "type": "WitnessUpdateContract"
      }
    ],
    "ref_block_bytes": "27c7",
    "ref_block_hash": "e51bd4751a4d7222",
    "expiration": 1777446465000,
    "timestamp": 1777446406948
  },
  "raw_data_hex": "0a0227c72208e51bd4751a4d722240e8dbc2c0dd335a620808125e0a32747970652e676f6f676c65617069732e636f6d2f70726f746f636f6c2e5769746e657373557064617465436f6e747261637412280a15419c7c7049d26108be0dcb5f78479c6ff27ba101d1620f68747470733a2f2f747261782e696f70a496bfc0dd33"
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
| 发起账户不存在 | `{"Error": "account does not exist"}` |
| `update_url` 无效（为空或过长） | `{"Error": "Invalid url"}` |
| 该地址未注册为 SR 候选人 | `{"Error": "Witness does not exist"}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
