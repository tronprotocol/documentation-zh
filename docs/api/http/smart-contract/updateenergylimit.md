# /wallet/updateenergylimit

修改合约 `origin_energy_limit`（仅部署者）。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/UpdateEnergyLimitServlet.java`
- Method：`POST`
- Contract：`protocol.UpdateEnergyLimitContract`

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 部署者地址 |
| `contract_address` | string | 是 | 合约地址 |
| `origin_energy_limit` | int64 | 是 | 部署者承担能量上限 |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `visible` | bool | 否 | 地址格式 |

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/updateenergylimit \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address":       "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "contract_address":    "41eca9bc828a3005b9a3b909f2cc5c2a54794de05f",
  "origin_energy_limit": 10000000
}
'
```

## 响应

示例中的 `owner_address` 与合约的 `origin_address`（部署者地址）不一致。

```json
{"Error": "Account[41dd791d6b49e190062d650e6a23c575510d35f2f9] is not the owner of the contract"}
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
              "owner_address":       "4165fa68800fff5a10346d1a3aa1fb2ce92f2e2971",
              "contract_address":    "41eca9bc828a3005b9a3b909f2cc5c2a54794de05f",
              "origin_energy_limit": 10000000
          },
          "type_url": "type.googleapis.com/protocol.UpdateEnergyLimitContract"
        },
        "type": "UpdateEnergyLimitContract"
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
| 最新区块高度低于配置的 ENERGY_LIMIT 生效高度（`enery.limit.block.num`） | `{"Error": "contract type error, unexpected type [UpdateEnergyLimitContract]"}` |
| 解码后的 `owner_address` 无效 | `{"Error": "Invalid address"}` |
| 发起账户不存在 | `{"Error": "Account[<address>] does not exist"}` |
| `origin_energy_limit <= 0` | `{"Error": "origin energy limit must be > 0"}` |
| 合约地址不存在 | `{"Error": "Contract does not exist"}` |
| 发起账户不是合约部署者 | `{"Error": "Account[<address>] is not the owner of the contract"}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
