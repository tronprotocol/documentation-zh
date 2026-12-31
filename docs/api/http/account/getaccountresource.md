# /wallet/getaccountresource

查询账户的带宽（Net）+ 能量（Energy）+ TronPower 资源使用情况。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/GetAccountResourceServlet.java`
- Method：`GET` / `POST`

## 请求参数

GET 从 URL 查询参数读取以下字段。POST 接受 JSON 请求体或 `application/x-www-form-urlencoded` 表单。

| 字段 | 方法 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| `address` | GET | string | 是 | 账户地址 |
| `address` | POST | string | 否 | 账户地址；省略时转换为空地址并返回 `{}` |
| `visible` | GET / POST | bool | 否 | 地址格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getaccountresource \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "address": "41dd791d6b49e190062d650e6a23c575510d35f2f9"
}
'
```

## 响应

返回 `api.AccountResourceMessage`（`api.proto`）：

| 字段 | 类型 | 说明 |
|---|---|---|
| `freeNetUsed` | int64 | 已使用的免费带宽 |
| `freeNetLimit` | int64 | 每个账户的免费带宽总额度，由可通过治理提案修改的链参数设定。已使用的免费带宽会在 24 小时恢复窗口内逐步恢复可用。 |
| `NetUsed` / `NetLimit` | int64 | 质押带宽 |
| `assetNetUsed` / `assetNetLimit` | map | TRC-10 各自带宽 |
| `TotalNetLimit` / `TotalNetWeight` | int64 | 全网带宽配额、全网质押 |
| `EnergyUsed` / `EnergyLimit` | int64 | 能量 |
| `TotalEnergyLimit` / `TotalEnergyWeight` | int64 | 全网能量配额、全网质押 |
| `tronPowerUsed` / `tronPowerLimit` | int64 | 投票权 |
| `TotalTronPowerWeight` | int64 | 全网投票权总量 |
| `storageUsed` / `storageLimit` | int64 | 存储（已不使用） |

响应示例：

```json
{
  "freeNetUsed": 441,
  "freeNetLimit": 600,
  "assetNetUsed": [
    { "key": "1005416", "value": 0 }
  ],
  "assetNetLimit": [
    { "key": "1005416", "value": 10000 }
  ],
  "TotalNetLimit": 43200000000,
  "TotalNetWeight": 68305209098,
  "TotalEnergyLimit": 180000000000,
  "TotalEnergyWeight": 2411528185
}
```

`address` 缺失或对应账户不存在均返回 `{}`。

### 异常响应

| 方法 | 触发条件 | 响应 |
|---|---|---|
| GET / POST | 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| GET / POST | `address` 无法按十六进制解码（`visible=false`） | `{"Error": "internal server error"}` |
| GET / POST | 长度为 34 个字符的 `address` 含有非法 Base58 字符（`visible=true`） | `{"Error": "INVALID address"}` |
| GET / POST | `address` 的长度、前缀或校验和不正确（`visible=true`） | `{}` |
| POST | JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| POST | URL 编码的表单格式错误 | `{"Error": "INVALID form body"}` |
| GET / POST | 服务器内部异常 | `{"Error": "internal server error"}` |
