# /wallet/createassetissue

创建一笔 TRC-10 代币发行交易。

- 源码：`framework/src/main/java/org/tron/core/services/http/servlets/CreateAssetIssueServlet.java`
- Method：`POST`
- Contract：`protocol.AssetIssueContract`（`asset_issue_contract.proto`）

## 请求参数

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `owner_address` | string | 是 | 发行方地址 |
| `name` | string | 是 | 代币名称（hex 编码 UTF-8） |
| `abbr` | string | 否 | 缩写（hex 编码 UTF-8） |
| `total_supply` | int64 | 是 | 总发行量 |
| `frozen_supply` | repeated FrozenSupply | 否 | 冻结部分；元素 `{frozen_amount, frozen_days}` |
| `trx_num` | int32 | 是 | 兑换比例的分母，单位为 sun：`trx_num` sun 可以兑换 `num` 个代币最小单位 |
| `num` | int32 | 是 | 兑换比例的分子，单位为代币最小单位 |
| `precision` | int32 | 否 | 代币的小数位数 |
| `start_time` | int64 | 是 | 募集开始时间，毫秒 |
| `end_time` | int64 | 是 | 募集结束时间，毫秒 |
| `description` | string | 否 | 描述（hex UTF-8） |
| `url` | string | 是 | 项目 URL（hex UTF-8，长度 ≤ 256 字节） |
| `free_asset_net_limit` | int64 | 否 | 单个账户可用的该代币免费带宽 |
| `public_free_asset_net_limit` | int64 | 否 | 代币公共免费带宽 |
| `Permission_id` | int32 | 否 | 多签权限 ID。参见[通用约定](../index.md#common-conventions) |
| `visible` | bool | 否 | 地址、文本字段格式 |

购买获得的代币数量为 `floor(amount * num / trx_num)`，单位为代币最小单位；`amount` 的单位为 sun（1 TRX = 1,000,000 sun）。下方示例中，`trx_num=1`、`num=1` 表示每个代币最小单位的价格为 1 sun。

示例：

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/createassetissue \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "name": "44494345",
  "abbr": "44494345",
  "total_supply": 1000000000,
  "trx_num": 1,
  "num": 1,
  "start_time": 1900000000000,
  "end_time": 2000000000000,
  "description": "44494345",
  "url": "68747470733a2f2f747261782e696f"
}
'
```

## 响应

返回未签名 `protocol.Transaction`。上链后会得到一个 `assetIssueID`，可在 `TransactionInfo.assetIssueID` 中查看。

响应示例（`txID`、`ref_block_*`、`expiration`、`timestamp`、`raw_data_hex` 因构造时机而异；`start_time` 必须晚于当前出块时间）：

```json
{
  "visible": false,
  "txID": "a9c125300a5e5c6fa9490ab599b3f37db756aa1e421d883167955c91e4cfe409",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
            "name": "44494345",
            "abbr": "44494345",
            "total_supply": 1000000000,
            "trx_num": 1,
            "num": 1,
            "start_time": 1900000000000,
            "end_time": 2000000000000,
            "description": "44494345",
            "url": "68747470733a2f2f747261782e696f"
          },
          "type_url": "type.googleapis.com/protocol.AssetIssueContract"
        },
        "type": "AssetIssueContract"
      }
    ],
    "ref_block_bytes": "275a",
    "ref_block_hash": "8aeea897e90cdc79",
    "expiration": 1777446138000,
    "timestamp": 1777446080622
  },
  "raw_data_hex": "0a02275a22088aeea897e90cdc794090e1aec0dd335a8c0108061287010a2f747970652e676f6f676c65617069732e636f6d2f70726f746f636f6c2e41737365744973737565436f6e747261637412540a1541dd791d6b49e190062d650e6a23c575510d35f2f91204444943451a0444494345208094ebdc03300140014880f0cc86a6375080c0a8ca9a3aa2010444494345aa010f68747470733a2f2f747261782e696f70eea0abc0dd33"
}
```

费用：发行 TRC-10 需消耗一笔较高的 TRX 销毁（链参数 `getAssetIssueFee`，目前 1024 TRX）。

### 异常响应

| 触发条件 | 响应 |
|---|---|
| 请求体超过 [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413，或 HTTP 200 且响应体包含 `Error` 字段 |
| JSON 请求体格式错误 | `{"Error": "INVALID JSON body"}` |
| URL 编码的表单格式错误 | `{"Error": "INVALID form body"}` |
| Protobuf 字段解码失败 | `{"Error": "<decoder message>"}` |
| `Permission_id` 未通过 32 位整数校验 | `{"Error": "invalid Permission_id: expect a 32-bit integer"}` |
| `owner_address` 非法 | `{"Error": "Invalid ownerAddress"}` |
| `name` 非法（空、长度 > 32、含非法字符） | `{"Error": "Invalid assetName"}` |
| 已启用 `AllowSameTokenName`，且 `name` 解码后为 `trx`（不区分大小写） | `{"Error": "assetName can't be trx"}` |
| 已启用 `AllowSameTokenName`，且 `precision` 超出 `0`–`6` 的范围 | `{"Error": "precision cannot exceed 6"}` |
| `abbr` 非法 | `{"Error": "Invalid abbreviation for token"}` |
| `url` 非法 | `{"Error": "Invalid url"}` |
| `description` 非法（长度过长） | `{"Error": "Invalid description"}` |
| `start_time` 缺失 | `{"Error": "Start time should be not empty"}` |
| `end_time` 缺失 | `{"Error": "End time should be not empty"}` |
| `end_time <= start_time` | `{"Error": "End time should be greater than start time"}` |
| `start_time <= current block time` | `{"Error": "Start time should be greater than HeadBlockTime"}` |
| 已存在同名代币，且 `AllowSameTokenName = 0` | `{"Error": "Token exists"}`。启用该提案后，不同发行方可以使用相同的代币名称，代币通过 ID 区分 |
| `total_supply <= 0` | `{"Error": "TotalSupply must greater than 0!"}` |
| `trx_num <= 0` | `{"Error": "TrxNum must greater than 0!"}` |
| `num <= 0` | `{"Error": "Num must greater than 0!"}` |
| `public_free_asset_net_usage` 非 0 | `{"Error": "PublicFreeAssetNetUsage must be 0!"}` |
| `frozen_supply` 长度过长 | `{"Error": "Frozen supply list length is too long"}` |
| `free_asset_net_limit` 非法 | `{"Error": "Invalid FreeAssetNetLimit"}` |
| `public_free_asset_net_limit` 非法 | `{"Error": "Invalid PublicFreeAssetNetLimit"}` |
| `frozen_amount <= 0` | `{"Error": "Frozen supply must be greater than 0!"}` |
| `frozen_amount` 累加超过 `total_supply` | `{"Error": "Frozen supply cannot exceed total supply"}` |
| `frozen_days` 不在合法区间 | `{"Error": "frozenDuration must be less than <max> days and more than <min> days"}` |
| `start_time + frozen_days * 86400000` 的计算结果超出 `int64` 范围 | `{"Error": "Start time and frozen days would cause expire time overflow"}` |
| `owner_address` 账户不存在 | `{"Error": "Account not exists"}` |
| 该账户已发行过代币 | `{"Error": "An account can only issue one asset"}` |
| 账户余额不足以支付发行手续费 | `{"Error": "No enough balance for fee!"}` |
| 服务器内部异常 | `{"Error": "internal server error"}` |
