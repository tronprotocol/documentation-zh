# eth_call

只读调用智能合约（不上链、不消耗 energy）。

- 源码：`framework/src/main/java/org/tron/core/services/jsonrpc/TronJsonRpcImpl.java#getCall`
- 端口：FullNode `8545` / Solidity `8555`

## 请求参数

| 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `params[0]` | object | 是 | `CallArguments` 对象，见下表 |
| `params[1]` | string \| object | 是 | 区块标识：tag 字符串，或包含 `blockNumber`（非负 `0x`-hex 或十进制）或 `blockHash`（严格的 32 字节 hex）的对象。字符串 tag 只支持 `latest`；对象形式会检查引用区块是否存在，但执行仍使用 latest state |

`CallArguments` 字段（`framework/src/main/java/org/tron/core/services/jsonrpc/types/CallArguments.java`）：

| 字段 | 默认值 | 说明 |
|---|---|---|
| `from` | `0x0000000000000000000000000000000000000000` | 调用者地址。显式传入 `null` 时仍使用默认值 |
| `to` | 必填 | 合约地址 |
| `value` | `""` | 转入合约的 callValue（sun，hex） |
| `data` | `null` | calldata（4 字节 selector + ABI 编码参数） |
| `input` | `null` | `data` 的别名；两者同时设置时，`eth_call` 优先使用 `input` |
| `gas` / `gasPrice` / `nonce` | 不使用 | — |

`input` 使用更严格的 execution API hex 规则：必须带 `0x` 前缀，且 hex 位数为偶数；`""` 可作为空 bytes。`data` 为兼容旧客户端保留较宽松解析。

对于 `params[1]`，字符串 block tag 必须为 `latest`。EIP-1898 object 形式接受已存在的 `blockNumber` / `blockHash` 并检查该区块存在，但调用仍基于 latest state 执行，不做历史状态执行。额外的对象属性会被忽略；若两个 selector 同时存在，`blockNumber` 优先。

```bash
# 例：调用 Nile testnet 上 Tether USD（USDT）的 symbol() 函数
curl -X POST https://nile.trongrid.io/jsonrpc \
  -H 'Content-Type: application/json' \
  -d '{
    "jsonrpc":"2.0","id":1,"method":"eth_call",
    "params":[{
      "to":"0xeca9bc828a3005b9a3b909f2cc5c2a54794de05f",
      "data":"0x95d89b41"
    },"latest"]
  }'
```

## 响应

合约 `view` / `pure` 函数的返回值（拼接所有 `constantResult` 段），hex 编码。

下例为上面 curl 调用 Nile testnet 抓回的真实响应（USDT 的 `symbol()` 返回 ABI 编码后的字符串 `"USDT"`：偏移 `0x20` + 长度 `0x4` + UTF-8 字节 `5553445400...`）：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000000045553445400000000000000000000000000000000000000000000000000000000"
}
```

`eth_call` 通过节点的 constant call 路径执行，并受
[`vm.constantCallTimeoutMs`](../../../using_javatron/configuration.md#tvm-and-constant-call-configuration)
限制。默认值 `0` 使用网络的 `MAX_CPU_TIME_OF_ONE_TX` 限制；正值则设置
仅适用于 constant call 的执行时限，单位为毫秒。

### 异常响应

| 触发条件 | 错误码 | message |
|---|---|---|
| 两个参数均已传入，且 `params[0]` 为 `null` | `-32602` | `invalid params` |
| `params[1]` 既不是 string 也不是 object | `-32600` | `invalid json request` |
| `params[1]` object 形式中 `blockNumber` / `blockHash` 都缺失 | `-32600` | `invalid json request` |
| `params[1]` 中 `blockNumber` 不是合法的非负 hex/十进制高度 | `-32602` | `invalid block number` |
| `params[1]` 中 `blockHash` 不匹配 `(0x)?[0-9a-fA-F]{64}` | `-32602` | `invalid hash value` |
| `params[1]` 中指定的块不存在 | `-32000` | `header not found` 或 `header for hash not found` |
| `params[1]` 为 `earliest`、`pending`、`finalized` 或 `safe` 标签 | `-32602` | <code>TAG [earliest &#124; pending &#124; finalized &#124; safe] not supported</code> |
| 字符串形式的 `params[1]` 是具体 hex 或十进制高度（即便有效） | `-32602` | `QUANTITY not supported, just support TAG as latest` |
| `from` / `to` 地址非法 | `-32602` | 透传 message |
| `input` 不是严格 hex | `-32602` | 透传 `JsonRpcApiUtil.requireValidHex` 校验信息 |
| `data` 不是合法的宽松 hex | `-32602` | 透传 `JsonRpcApiUtil.requireValidHex` 校验信息 |
| `value` 不是合法 hex | `-32602` | `invalid param value: invalid hex number` |
| 合约校验失败（如 `to` 非合约、参数不匹配等） | `-32600` | `ContractValidateException` 透传 message（无 message 时 fallback `Contract validate error : `） |
| 合约执行返回 `REVERT` | `3` | `REVERT opcode executed`。如果 ABI 数据（不含 `Error(string)` 的选择器）不超过 4096 字节，且节点能从中解码出非空的 `Error(string)` 回滚原因，则会在消息末尾追加 `: <reason>`。`error.data` 为十六进制编码的回滚数据，数据为空时为 `"0x"` |
| 合约执行失败但未返回 `REVERT`（如能量耗尽） | `-32000` | 合约执行错误信息。若有返回数据，`error.data` 为其十六进制编码，否则为默认字符串 `"{}"` |
| constant call 处理过程中的其他异常 | `-32000` | 透传 message（双引号被替换为单引号） |
