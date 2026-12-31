# eth_getBlockByNumber

按高度或 tag 查询区块。

- 源码：`framework/src/main/java/org/tron/core/services/jsonrpc/TronJsonRpcImpl.java#ethGetBlockByNumber`
- 端口：FullNode `8545` / Solidity `8555`

## 请求参数

| 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `params[0]` | string | 是 | 非负区块高度（`0x` 前缀 hex 或十进制）或 tag：`latest` / `earliest` / `finalized`（`pending` 和 `safe` 显式不支持，见异常响应） |
| `params[1]` | bool | 是 | 是否返回完整交易对象 |

tag 含义：

| tag | 解析 |
|---|---|
| `latest` | 最新块（FullNode 端口） / 最新固化块（Solidity） |
| `earliest` | 在 FullNode 上指创世区块。在轻节点上，[`earliest` 对应的高度取决于回执存储情况](../index.md#historical-queries)。要明确指定创世区块，请使用 `0x0`。 |
| `finalized` | 最新固化块 |

```bash
curl -X POST https://nile.trongrid.io/jsonrpc \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["0x3fe1c00", false],"id":1}'
```

## 响应

`BlockResult` 对象（字段见 [`eth_getBlockByHash`](eth_getBlockByHash.md)），未找到返回 `null`。

下例为 Nile testnet 真实响应（块高 `0x3fe1c00` = 66984960，可在 [Nile Tronscan](https://nile.tronscan.org/#/block/66984960) 反查）：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "number": "0x3fe1c00",
    "hash": "0x0000000003fe1c00462b498ddae67717e96c785078adb5ccb7279148916e6f97",
    "parentHash": "0x0000000003fe1bff062fa008dcd68f6ab2a96a25bc175df22a04baa0cd391573",
    "miner": "0xa234e405a2c6fd67cdd4d0ea2f6188f65534c8b1",
    "timestamp": "0x69f18a5c",
    "size": "0x73d",
    "transactionsRoot": "0xfda5b0a23514a969259ae378185fc833e2c4e35874ee2f8b6d26d15acd976c6e",
    "stateRoot": "0x",
    "transactions": [
      "0x95aad4dfc3d5d389291c093425d06b2ce5a97b5b4953645316371158ebde3f27",
      "0x3142278c604b0c1ebcc9dd3644d89c4af690a923b4e78636ef58c60355dc325e",
      "0x5391938f5e61ad803a553710121ea5c158df4c3d7fc8d924e7138b550bb1bc7a",
      "0x04e8f7f804d0028a9b766e833710a4e01a7e5adf6156c286fb51d9803df18d65",
      "0x54cdfa7c97baea20cd559ca744e55f5e93aaa35c8e2e7e056f14caa79e5c1dee",
      "0x37b9671f6388eb45fd6497a635dc171f683f1e995f1e3d8f468f71c53fc59374",
      "0xd60d78362788faf992decd5022babdbfd9b2ae4e8a5e15646623dcef6f02f668",
      "0x496b12de5debec7697a29e63157fcc6b53be4fec4c9401a8245a8b3e430d8e72"
    ],
    "uncles": [],
    "gasLimit": "0x0",
    "gasUsed": "0x0",
    "difficulty": "0x0",
    "totalDifficulty": "0x0",
    "extraData": "0x",
    "logsBloom": "0x0000...0000",
    "nonce": "0x0000000000000000",
    "sha3Uncles": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "receiptsRoot": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "mixHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "baseFeePerGas": "0x0"
  }
}
```

> `logsBloom` 实际是 256 字节全 0，此处省略；其它字段为节点真实返回值。

### 异常响应

| 触发条件 | 错误码 | message |
|---|---|---|
| `params[0]` 是 `pending` 或 `safe` | `-32602` | `TAG pending not supported` 或 `TAG safe not supported` |
| `params[0]` 既不是合法的非负 hex/十进制高度，也不是合法 tag | `-32602` | `invalid block number` |
| `params[0]` 有效，且 `params[1]`（`fullTransactionObjects`）为 `null` | `-32602` | `invalid params` |
| 请求的区块高度大于零，但低于轻节点保留的最早非创世区块的高度 | `4444` | `Pruned history unavailable` |
