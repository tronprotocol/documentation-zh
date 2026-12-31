# eth_getBlockTransactionCountByNumber

按高度或 tag 查询区块内交易数。

- 源码：`framework/src/main/java/org/tron/core/services/jsonrpc/TronJsonRpcImpl.java#ethGetBlockTransactionCountByNumber`
- 端口：FullNode `8545` / Solidity `8555`

## 请求参数

| 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `params[0]` | string | 是 | 非负区块高度（`0x` 前缀 hex 或十进制）或 tag（`latest` / `earliest` / `finalized`；`pending` 和 `safe` 显式不支持） |

```bash
curl -X POST https://nile.trongrid.io/jsonrpc \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"eth_getBlockTransactionCountByNumber","params":["0x3fe1ca0"],"id":1}'
```

## 响应

交易数的 hex 编码。块不存在时返回 `null`。

在轻节点上，[`earliest` 对应的高度取决于回执存储情况](../index.md#historical-queries)。要查询创世区块的交易数，请使用 `0x0`。

下例为上面 curl 调用 Nile testnet 抓回的真实响应（块 `0x3fe1ca0` 共 4 笔交易）：

```json
{ "jsonrpc": "2.0", "id": 1, "result": "0x4" }
```

### 异常响应

| 触发条件 | 错误码 | message |
|---|---|---|
| `params[0]` 是 `pending` 或 `safe` | `-32602` | `TAG pending not supported` 或 `TAG safe not supported` |
| `params[0]` 既不是合法的非负 hex/十进制高度，也不是合法 tag | `-32602` | `invalid block number` |
| 请求的区块高度大于零，但低于轻节点保留的最早非创世区块的高度 | `4444` | `Pruned history unavailable` |
