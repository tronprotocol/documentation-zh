# java-tron JSON-RPC API 文档

本目录收录 `framework/src/main/java/org/tron/core/services/jsonrpc/` 下 JSON-RPC 接口的请求与响应规范。每个方法对应一个独立的 Markdown 文件，文件名与 `method` 字段一致（例如 `eth_blockNumber` → `eth_blockNumber.md`）。

## 服务与默认端口

* **FullNode JSON-RPC**
  * **默认端口**：`8545`（可通过 `node.jsonrpc.httpFullNodePort` 覆盖）
  * **启用开关**：`node.jsonrpc.httpFullNodeEnable`
  * **数据来源**：全量数据库（最新未固化区块立即可见）
* **Solidity JSON-RPC**
  * **默认端口**：`8555`（可通过 `node.jsonrpc.httpSolidityPort` 覆盖）
  * **启用开关**：`node.jsonrpc.httpSolidityEnable`
  * **数据来源**：仅固化（不可逆）数据

上述默认值在 `common/src/main/resources/reference.conf` 的 `node.jsonrpc` 配置块中定义。HTTP 接口路径恒为 `/jsonrpc`（见 `FullNodeJsonRpcHttpService.java`）。

**默认关闭**：`reference.conf` 将 `node.jsonrpc.httpFullNodeEnable` 和 `node.jsonrpc.httpSolidityEnable` 均设为 `false`。必须在节点的外部 `config.conf` 中显式将对应开关设为 `true` 才会随节点启动。此外，Solidity JSON-RPC 服务要求当前进程为 `FullNode`（不支持独立的 `SolidityNode` 进程，见 `JsonRpcServiceOnSolidity.java`）。

```hocon
node {
  jsonrpc {
    httpFullNodeEnable = true
    httpFullNodePort = 8545
    httpSolidityEnable = true
    httpSolidityPort = 8555
  }
}
```

**安全提示**：请勿将 `8545` 或 `8555` 端口直接暴露在公网环境中；如需对外提供服务，必须经由支持 TLS 加密、API Key 鉴权、方法白名单及单 IP 限流的反向代理或网关转发。

## 协议约定

* **传输方式**：仅支持 HTTP `POST`，请求体需符合 [JSON-RPC 2.0](https://www.jsonrpc.org/specification) 规范：`{"jsonrpc":"2.0","method":"...","params":[...],"id":1}`。
* **JSON 请求解析限制**：节点解析 JSON 请求时，最大嵌套深度为 `20` 层，单次请求 token 数量上限为 `100,000`；超出任一限制的请求将直接解析失败。
* **HTTP 状态码**：请求进入 `JsonRpcServlet` 后，JSON-RPC 协议或业务错误通常以 **HTTP `200`** 配合响应体中的 `error` 对象返回；传输层拒绝（如请求体过大）仍会在 servlet 分发前返回非 200 状态码（如 **HTTP `413`**）。
* **数值与计价单位编码**：响应中的 quantity 使用无前导零的 `0x` 前缀紧凑十六进制字符串（零值编码为 `0x0`）。区块查询 selector 额外接受非负十进制整数，因为 `JsonRpcApiUtil.parseBlockNumber` 同时支持十进制和 `0x` 前缀输入。注意：`eth_gasPrice`（Energy 单价）与 `eth_getBalance` 返回值的单位均为 **`sun`**（$1\text{ TRX} = 10^6\text{ sun}$），而非以太坊的 `wei`（$10^{18}$）。
* **地址编码**：状态查询、合约调用及交易构造接口仅接受十六进制地址：20 字节 EVM 风格地址，或以 `41` 开头的 21 字节 TRON 十六进制地址（均可带或不带 `0x` 前缀）。`JsonRpcApiUtil.addressCompatibleToByteArray` 不接受 Base58Check（`T...`）格式地址。日志过滤器要求使用 **20 字节**十六进制地址。
* **调用数据字段（`data` 与 `input`）**：`eth_call`、`eth_estimateGas` 和 `buildTransaction` 同时接受 `data` 与 `input`。`input` 遵循严格的 execution API 十六进制规则（非空时必须带 `0x` 前缀且长度为偶数；空字符串表示空 bytes）；`data` 为兼容旧客户端保留较宽松解析。
* **区块标签（block tag）与状态范围**：在 `latest` / `earliest` / `pending` / `finalized` / `safe` 中，由于 `java-tron` FullNode 仅维护当前状态树而不保留任意历史高度的归档状态树，各方法支持范围严格受限：
  * **区块查询方法**（如 `eth_getBlockByNumber`、`eth_getBlockReceipts`）接受 `latest`、`earliest` 和 `finalized`；`pending` 和 `safe` 显式不支持，抛出 `-32602 TAG pending not supported` 或 `-32602 TAG safe not supported`。
  * **状态查询与模拟方法**（`eth_getBalance`、`eth_getStorageAt`、`eth_getCode`、`eth_call`）**仅支持 `latest`**（在 `8545` 端口对应最新块头，在 `8555` 端口对应固化块头）；传入 `earliest` / `pending` / `finalized` / `safe` 抛出 `-32602 TAG [earliest | pending | finalized | safe] not supported`，传入具体区块高度抛出 `-32602 QUANTITY not supported, just support TAG as latest`。
  * **过滤器创建（`eth_newFilter`）** 不支持 `finalized`（抛出 `-32602 invalid block range params`），也不支持 `pending` 和 `safe`（抛出对应的 `TAG ... not supported`）。

## 异常响应

<!-- BEGIN GENERATED JSON-RPC ERROR CATALOG -->
### JSON-RPC 错误目录

Catalog ID 和重试分类由 `openrpc.json` 的 `x-tron-error-model` 定义。它们是机器可读的文档分类，并非 `java-tron` 在线上响应中返回的字段。

`自动重试` 与 catalog 的 `retryable` 完全对应：仅“是”允许自动重放同一逻辑操作；有条件的重试类别在满足“范围 / 操作”前置条件之前仍为“否”。

先评估 `sharedCatalogIds` 引用的可执行匹配，再通过方法的 `x-tron-error-catalog` 限定候选错误。`sourceException` 是源码元数据，非线上字段。如果 `-32000` 或 `-32005` 等重用错误码仍匹配多个候选项，应将响应分类为 `UNKNOWN`，不得自动重试。

* **`JSON_RPC_PARSE_ERROR`**
  * **线上信号**：`error.code` = `-32700`
  * **源码声明**：—
  * **含义**：请求体不是有效的 JSON。
  * **自动重试 / 重试类别**：否（`AFTER_REQUEST_REBUILD`）
  * **范围 / 操作**：修正 JSON 语法，或缩减超出 parser 限制的结构后重新提交。
* **`JSON_RPC_INVALID_REQUEST`**
  * **线上信号**：`error.code` = `-32600`
  * **源码声明**：`JsonRpcInvalidRequestException`
  * **含义**：JSON-RPC 协议结构无效，或方法级请求/合约参数校验失败。
  * **自动重试 / 重试类别**：否（`AFTER_REQUEST_REBUILD`）
  * **范围 / 操作**：修正 JSON-RPC envelope、无效 batch item 或方法请求参数后重新提交。
* **`JSON_RPC_METHOD_NOT_FOUND`**
  * **线上信号**：`error.code` = `-32601`
  * **源码声明**：`JsonRpcMethodNotFoundException`
  * **含义**：当前节点或端口不可用或不支持请求的 method。
  * **自动重试 / 重试类别**：否（`AFTER_STATE_CHANGE`）
  * **范围 / 操作**：切换至兼容的节点/端口，或等待节点配置变更后再试。
* **`JSON_RPC_INVALID_PARAMS`**
  * **线上信号**：`error.code` = `-32602`
  * **源码声明**：`JsonRpcInvalidParamsException`
  * **含义**：一个或多个方法参数无法绑定或未通过校验。
  * **自动重试 / 重试类别**：否（`AFTER_REQUEST_REBUILD`）
  * **范围 / 操作**：修正参数数量、类型、格式、block tag 或范围后重新提交。
* **`JSON_RPC_SERVLET_INTERNAL_ERROR`**
  * **线上信号**：`error.code` = `-32603` 且 `error.message` = `Internal error`
  * **源码声明**：—
  * **含义**：JSON-RPC servlet 捕获到未预期的兜底异常。
  * **自动重试 / 重试类别**：否（`UNKNOWN`）
  * **范围 / 操作**：检查节点日志或切换至其他健康节点；不得仅依据此兜底分类自动重试。
* **`JSON_RPC_CONTRACT_REVERT`（`java-tron v4.8.3+`）**
  * **线上信号**：`error.code` = `3`（`error.data` 附带 ABI 编码的 revert 原因载荷）
  * **源码声明**：`eth_call` / `eth_estimateGas` 中的合约执行 `REVERT`
  * **含义**：智能合约在模拟调用或 Gas/Energy 估算阶段触发回滚。
  * **自动重试 / 重试类别**：否（`AFTER_REQUEST_REBUILD`）
  * **范围 / 操作**：解析 `error.data` 获取回滚原因，调整调用参数或链上前置状态后再提交。
* **`JSON_RPC_RESPONSE_TOO_LARGE`**
  * **线上信号**：`error.code` = `-32003` 且 `error.message` 以 `Response exceeds the limit of ` 开头
  * **源码声明**：—
  * **含义**：编码后的 JSON-RPC 响应超过 `maxResponseSize`（在 `v4.8.3+` 的批处理截断机制中，已成功编码的前序子项将被保留，仅对超限的后续子项返回 `-32003`）。
  * **自动重试 / 重试类别**：否（`AFTER_REQUEST_REBUILD`）
  * **范围 / 操作**：缩小或拆分查询或 batch，使响应大小不超过 `maxResponseSize`。
* **`JSON_RPC_BATCH_TOO_LARGE`**
  * **线上信号**：`error.code` = `-32005` 且 `error.message` 以 `Batch size ` 开头
  * **源码声明**：—
  * **含义**：请求 batch 条目数超过 `maxBatchSize` 限制。
  * **自动重试 / 重试类别**：否（`AFTER_REQUEST_REBUILD`）
  * **范围 / 操作**：拆分 batch，确保每个请求的条目数不超过 `maxBatchSize`。
* **`JSON_RPC_FILTER_LIMIT_EXCEEDED`**
  * **线上信号**：`error.code` = `-32005`
  * **源码声明**：`JsonRpcExceedLimitException`
  * **含义**：节点已达活跃 filter 数量上限。
  * **自动重试 / 重试类别**：否（`AFTER_STATE_CHANGE`）
  * **范围 / 操作**：仅在 filter 容量释放后重试，或切换至其他节点。
* **`JSON_RPC_TOO_MANY_RESULTS`**
  * **线上信号**：`error.code` = `-32005`
  * **源码声明**：`JsonRpcTooManyResultException`
  * **含义**：日志查询将返回的结果数超过节点限制。
  * **自动重试 / 重试类别**：否（`AFTER_REQUEST_REBUILD`）
  * **范围 / 操作**：缩小 block 范围、address 或 topic 条件后重新提交。
* **`JSON_RPC_UNDERLYING_INTERNAL_ERROR`**
  * **线上信号**：`error.code` = `-32001` 加 fallback 匹配
  * **源码声明**：`JsonRpcInternalException`；message 元数据 `<underlying exception message>`
  * **含义**：链标识查询失败，并返回底层异常消息。
  * **自动重试 / 重试类别**：否（`UNKNOWN`）
  * **范围 / 操作**：检查返回消息和节点上下文；未确认瞬时原因前不得自动重试。
* **`JSON_RPC_INTERNAL_ERROR`**
  * **线上信号**：`error.code` = `-32000`
  * **源码声明**：`JsonRpcInternalException`
  * **含义**：方法引发了 `java-tron` JSON-RPC 内部错误。
  * **自动重试 / 重试类别**：否（`UNKNOWN`）
  * **范围 / 操作**：检查 `error.message` 和节点日志；无更具体分类时不得自动重试。
* **`JSON_RPC_ITEM_NOT_FOUND`**
  * **线上信号**：`error.code` = `-32000`
  * **源码声明**：`ItemNotFoundException`
  * **含义**：请求的 filter、区块项或缓存项不存在。
  * **自动重试 / 重试类别**：否（`AFTER_STATE_CHANGE`）
  * **范围 / 操作**：重新创建已过期的 filter、等待数据可用，或切换至持有目标数据的节点。
* **`JSON_RPC_BAD_ITEM`**
  * **线上信号**：`error.code` = `-32000`
  * **源码声明**：`BadItemException`
  * **含义**：日志处理遇到无效的底层数据库项。
  * **自动重试 / 重试类别**：否（`UNKNOWN`）
  * **范围 / 操作**：检查无效底层项和查询上下文；不得自动重试。
* **`JSON_RPC_EXECUTION_ERROR`**
  * **线上信号**：`error.code` = `-32000`
  * **源码声明**：`ExecutionException`
  * **含义**：异步日志查询执行失败。
  * **自动重试 / 重试类别**：否（`UNKNOWN`）
  * **范围 / 操作**：排查异步执行失败原因及节点日志后再决定是否重试。
* **`JSON_RPC_INTERRUPTED`**
  * **线上信号**：`error.code` = `-32000`
  * **源码声明**：`InterruptedException`
  * **含义**：日志查询执行声明了 `InterruptedException`，但线上响应无法安全区分其与其他 `-32000` 错误。
  * **自动重试 / 重试类别**：否（`UNKNOWN`）
  * **范围 / 操作**：线上响应存在歧义，不得自动重试。
* **`JSON_RPC_PRUNED_HISTORY_UNAVAILABLE`（`java-tron v4.8.3+`）**
  * **线上信号**：`error.code` = `4444`（`Pruned history unavailable`）
  * **源码声明**：Lite FullNode 历史区间校验
  * **含义**：请求的区块高度或范围低于 Lite FullNode 保留的快照起始高度。
  * **自动重试 / 重试类别**：否（`AFTER_STATE_CHANGE`）
  * **范围 / 操作**：将历史查询路由至保留全量历史的标准 FullNode，或仅查询不低于当前 Lite FullNode 最低可用高度的数据。
* **`JSON_RPC_RATE_LIMITED`**
  * **线上信号**：JSON-RPC envelope 之外的 HTTP `200`，且 `$.Error` 包含 `lack of computing resources`
  * **源码声明**：—
  * **含义**：共享 servlet 限流器在写入 JSON-RPC envelope 前拒绝了请求。
  * **自动重试 / 重试类别**：是（`SAFE_WITH_BACKOFF`）
  * **范围 / 操作**：使用带抖动（jitter）的指数退避机制自动重试；响应不包含 `Retry-After` 请求头。
* **`JSON_RPC_REQUEST_TOO_LARGE`**
  * **线上信号**：JSON-RPC envelope 之外的 HTTP `413`
  * **源码声明**：—
  * **含义**：HTTP 请求体在 servlet dispatch 前超过了 `node.jsonrpc.maxMessageSize`。
  * **自动重试 / 重试类别**：否（`AFTER_REQUEST_REBUILD`）
  * **范围 / 操作**：缩减 HTTP 请求体大小后重新提交。
<!-- END GENERATED JSON-RPC ERROR CATALOG -->

错误响应示例：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32602,
    "message": "invalid hash value",
    "data": "{}"
  }
}
```

**注意**：`node.disabledApi` **不影响 JSON-RPC**。要禁用 JSON-RPC 服务，请将 `node.jsonrpc.httpFullNodeEnable` 或 `node.jsonrpc.httpSolidityEnable` 设为 `false`。

有关配置优先级、所有 API 服务端口以及重启要求，请参阅[节点配置](../../using_javatron/configuration.md)。

## 节点信息 / 链身份

* [`web3_clientVersion`](node/web3_clientVersion.md) — 返回客户端版本字符串。
* [`web3_sha3`](node/web3_sha3.md) — 计算给定十六进制输入的 Keccak-256 哈希。
* [`net_version`](node/net_version.md) — 返回网络 ID（与 `eth_chainId` 相同）。
* [`net_listening`](node/net_listening.md) — 指示节点是否正在监听 P2P 连接。
* [`net_peerCount`](node/net_peerCount.md) — 返回当前已连接的对等节点数量。
* [`eth_chainId`](node/eth_chainId.md) — 返回 chainId（创世区块哈希后 4 字节）。
* [`eth_protocolVersion`](node/eth_protocolVersion.md) — 返回当前区块头的协议版本号。
* [`eth_syncing`](node/eth_syncing.md) — 返回节点同步状态（已同步时返回 `false`）。
* [`eth_blockNumber`](node/eth_blockNumber.md) — 返回最新区块高度（`8545`）或固化区块高度（`8555`）。
* [`eth_gasPrice`](node/eth_gasPrice.md) — 返回当前网络 Energy 单价（单位：`sun`）。

## 区块 / 交易查询

* [`eth_getBlockByHash`](block-and-tx-query/eth_getBlockByHash.md) — 按区块哈希查询区块。
* [`eth_getBlockByNumber`](block-and-tx-query/eth_getBlockByNumber.md) — 按区块高度或支持的 tag（`latest` / `earliest` / `finalized`）查询区块。
* [`eth_getBlockTransactionCountByHash`](block-and-tx-query/eth_getBlockTransactionCountByHash.md) — 按区块哈希查询块内交易数量。
* [`eth_getBlockTransactionCountByNumber`](block-and-tx-query/eth_getBlockTransactionCountByNumber.md) — 按区块高度或 tag 查询块内交易数量。
* [`eth_getTransactionByHash`](block-and-tx-query/eth_getTransactionByHash.md) — 按 `txid` 查询交易详情。
* [`eth_getTransactionByBlockHashAndIndex`](block-and-tx-query/eth_getTransactionByBlockHashAndIndex.md) — 按区块哈希与从 0 开始的交易索引查询交易。
* [`eth_getTransactionByBlockNumberAndIndex`](block-and-tx-query/eth_getTransactionByBlockNumberAndIndex.md) — 按区块高度/tag 与交易索引查询交易。
* [`eth_getTransactionReceipt`](block-and-tx-query/eth_getTransactionReceipt.md) — 按 `txid` 查询交易回执。
* [`eth_getBlockReceipts`](block-and-tx-query/eth_getBlockReceipts.md) — 返回整块交易回执列表。

## 账户状态

* [`eth_getBalance`](account/eth_getBalance.md) — 查询账户原生 TRX 余额（单位：`sun`，仅支持 `latest`）。
* [`eth_getStorageAt`](account/eth_getStorageAt.md) — 读取合约 32 字节存储槽（仅支持 `latest`）。
* [`eth_getCode`](account/eth_getCode.md) — 返回合约 runtime 字节码（仅支持 `latest`）。

## 智能合约调用

* [`eth_call`](smart-contract/eth_call.md) — 只读模拟调用合约（仅支持 `latest`；触发 `REVERT` 时返回错误码 `3`）。
* [`eth_estimateGas`](smart-contract/eth_estimateGas.md) — 估算合约调用或部署所需的 Energy 消耗。

## 日志 / 过滤器

* [`eth_getLogs`](filter/eth_getLogs.md) — 一次性日志查询。
* [`eth_newFilter`](filter/eth_newFilter.md) — 注册有状态事件日志 filter。
* [`eth_newBlockFilter`](filter/eth_newBlockFilter.md) — 注册有状态新块通知 filter。
* [`eth_uninstallFilter`](filter/eth_uninstallFilter.md) — 卸载指定 ID 的 filter。
* [`eth_getFilterChanges`](filter/eth_getFilterChanges.md) — 拉取并清空 filter 自上次轮询以来的增量结果。
* [`eth_getFilterLogs`](filter/eth_getFilterLogs.md) — 拉取指定 log filter 的全量匹配日志（不清空）。

### JSON-RPC 限制与过滤器默认值

以下参数定义在 `common/src/main/resources/reference.conf` 的 `node.jsonrpc` 配置块中：

* **`maxBlockRange`**（默认值：`5000`）— `eth_getLogs` 与 `eth_getFilterLogs` 单次允许的 `[fromBlock, toBlock]` 区块跨度上限。
* **`maxAddressSize`**（默认值：`1000`）— 单次 filter 请求允许的合约地址数量上限。
* **`maxSubTopics`**（默认值：`1000`）— 单个 topic slot 允许的 OR 候选值数量上限。
* **`maxBlockFilterNum`**（默认值：`50000`）— 单节点同时存活的 block filter 数量上限。
* **`maxLogFilterNum`**（默认值：`20000`）— 单节点同时存活的 log filter 数量上限。
* **`maxBatchSize`**（默认值：`100`）— 单次 JSON-RPC batch 请求允许的最大条目数。
* **`maxResponseSize`**（默认值：`26214400`）— 编码后的响应体大小上限，单位为 bytes（`25 MiB`）。
* **`maxMessageSize`**（默认值：`4194304`）— JSON-RPC 请求体大小上限，单位为 bytes（约 `4 MiB`），独立于 HTTP/gRPC 限制。

## 交易构造

* [`buildTransaction`](tx-build/buildTransaction.md) — 构造未签名交易（仅 FullNode `8545` 端口；支持 TRX 转账 / TRC-10 转账 / 部署合约 / 触发合约）。

**广播说明**：JSON-RPC 不提供交易广播接口；签名完成后，请通过 FullNode HTTP 接口（[`/wallet/broadcasttransaction`](../http/tx-build-and-broadcast/broadcasttransaction.md) 或 [`/wallet/broadcasthex`](../http/tx-build-and-broadcast/broadcasthex.md)）或 gRPC 接口广播。

## 兼容桩方法

TRON 采用 DPoS 共识，不存在 PoW 工作量证明、uncle 区块或矿工概念。以下方法仅提供兼容性响应：

* [`eth_coinbase`](stub/eth_coinbase.md)
  * **返回**：从节点配置的 witness 私钥派生出的地址中，第一个出现在链上活跃 witness 列表中的地址。
  * **行为说明**：需要启用 witness 模式（`--witness`）；无匹配地址时抛出 `-32000 etherbase must be explicitly specified`。
* [`eth_accounts`](stub/eth_accounts.md)
  * **返回**：`[]`（空数组）。
  * **行为说明**：`java-tron` 节点不通过 JSON-RPC 托管用户私钥。
* [`eth_getWork`](stub/eth_getWork.md)
  * **返回**：`[blockHash, null, null]`。
  * **行为说明**：返回当前区块哈希以及两个 `null` 占位符，用于兼容 PoW 客户端。