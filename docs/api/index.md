# java-tron API 接口

java-tron 节点提供三套公共 API。它们底层能力大体一致，区别在于传输方式、编码格式以及生态适配。请优先按照客户端环境选择，仅当某个方法只有特定 API 才支持时再以"功能覆盖"为依据。

## 如何选择

| 需求 | 推荐方案 | 原因 |
|---|---|---|
| 在浏览器、移动端或任意 HTTP 客户端中调用 | **HTTP 接口** | `POST` / `GET`（部分支持），无需代码生成，节点上方法覆盖最广 |
| 用强类型语言（Java、Go、Rust、C++）做服务端对接，且对延迟或吞吐有要求 | **gRPC 接口** | 基于 HTTP/2 长连接，protobuf 编码，客户端代码可由 `.proto` 自动生成，无需手写网络层 |
| 通过 web3.js、ethers.js 等客户端进行以太坊风格的查询和合约调用 | **JSON-RPC 接口** | 支持部分 `eth_*` / `net_*` / `web3_*` 方法 |

如果暂时无法决定：先从 **HTTP 接口** 入手。它部署成本最低，方法覆盖最广。如果 JSON-RPC 支持的以太坊风格查询和调用适合你的客户端，可以使用 JSON-RPC；当性能分析显示 HTTP 通路是瓶颈时，再考虑 gRPC。

注意事项：

- 三套 API 使用同一底层数据库。能否查询历史数据取决于所用的 API 和节点保留的数据。
- 每套 API 的 Solidity 后缀变体仅返回固化数据（即已超过不可逆阈值的区块）。需要终局性时使用，代价是约 1 分钟的滞后。

## 参考索引

- [HTTP 接口参考](http/index.md) —— `/wallet/*` 与 `/walletsolidity/*`（部分支持）下的端点，按功能模块组织
- [gRPC 接口参考](rpc/index.md) —— `protocol.Wallet` / `protocol.WalletSolidity`（部分支持）方法，按功能模块组织
- [JSON-RPC 接口参考](json-rpc/index.md) —— `eth_*` / `net_*` / `web3_*` 方法以及 Tron 专属的 `buildTransaction`，按功能模块组织
- [机器可读 API 定义](interface-definitions.md) —— HTTP 的 OpenAPI 定义以及 JSON-RPC 的 OpenRPC 定义

如需管理节点和对等连接，请参阅 [Admin JSON-RPC](../using_javatron/admin_rpc.md)。该服务使用独立的 HTTP 端点或 IPC，默认关闭。
