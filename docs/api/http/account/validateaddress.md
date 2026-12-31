# /wallet/validateaddress

校验地址格式合法性（hex / base58check / base64 自动识别）。**不查链**，只做编码 + checksum 校验。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/ValidateAddressServlet.java`
- Method：`GET` / `POST`

## 请求参数

GET 从 URL 查询参数读取以下字段；POST 从 JSON 请求体读取。

| 字段 | 方法 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| `address` | GET | string | 是 | 待校验地址，自动按长度判断格式：42 字符 hex / 34 字符 base58check / 28 字符 base64 |
| `address` | POST | string | 否 | 待校验地址。省略时，节点返回 `result=false` 和 `message="Invalid address"` |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/validateaddress \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{ "address": "41dd791d6b49e190062d650e6a23c575510d35f2f9" }
'
```

## 响应

| 字段 | 类型 | 说明 |
|---|---|---|
| `result` | bool | 是否合法 |
| `message` | string | `Hex string format` / `Base58check format` / `Base64 format` / `Length error` / `Invalid address` |

响应示例：

```json
{ "result": true, "message": "Hex string format" }
```

### 异常响应

地址校验失败时，节点返回 `result=false` 和 `message`。如果无法解析 JSON 请求体，节点会跳过地址校验。

| 方法 | 触发条件 | 响应 |
|---|---|---|
| GET / POST | 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体为空 |
| GET / POST | 地址长度与支持的三种长度均不匹配 | `{"result": false, "message": "Length error"}` |
| GET / POST | 地址缺失、解码失败、前缀无效或校验和错误 | `{"result": false, "message": "Invalid address"}` |
| POST | JSON 请求体格式错误 | HTTP 200，响应体为空 |
