# /wallet/getReward

查询账户可领取的奖励总额，单位为 sun。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetRewardServlet.java`
- Method：`GET` / `POST`
- 支持固化接口：`/walletsolidity/getReward`

## 请求参数

GET 从 URL 查询参数读取 `address`。使用 POST 时，请在 JSON 请求体或 URL 编码的表单中提供 `address`，并设置相应的 `Content-Type`。

| 字段 | 方法 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| `address` | GET / POST | string | 是 | 投票账户或 SR 地址，使用 Base58Check 格式或以 `41` 开头的 42 位十六进制字符串 |
| `visible` | GET / POST | bool | 否 | 忽略此字段。节点自动识别地址格式。 |
| `int64_as_string` | GET | bool | 否 | 仅 GET；为 `true` 时将 `reward` 作为 JSON 字符串返回 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getReward \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1"
}
'
```

## 响应

| 字段 | 类型 | 说明 |
|---|---|---|
| `reward` | int64 | 可领取的奖励总额；单位 sun（1 TRX = 1e6 sun） |

响应示例（Nile，sr-15 当前累计奖励，约 29994831 TRX）：

```json
{ "reward": 29994831460307 }
```

如果地址有效但没有可领取的奖励，则返回 `{"reward": 0}`（GET 请求设置 `int64_as_string=true` 时返回 `{"reward": "0"}`）。

使用 GET 请求并添加 `?int64_as_string=true` 时：

```json
{ "reward": "29994831460307" }
```

提取使用 [`/wallet/withdrawbalance`](withdrawbalance.md)。

### 异常响应

| 方法 | 触发条件 | 响应 |
|---|---|---|
| GET / POST | 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| GET / POST | `address` 缺失、为空或仅包含空白字符，或地址格式不符合 Base58Check 或十六进制地址的要求 | `{"Error": "INVALID address"}` |
| POST | JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| GET / POST | 服务器内部异常 | `{"Error": "internal server error"}` |
