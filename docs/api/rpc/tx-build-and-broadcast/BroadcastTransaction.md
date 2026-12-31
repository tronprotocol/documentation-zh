# BroadcastTransaction

广播一笔已签名的交易。

- 服务：仅支持 `Wallet`

```protobuf
rpc BroadcastTransaction (Transaction) returns (Return) {}
```

`raw_data.contract` 必须且只能包含一个合约。请省略 `raw_data.auths` 或将其留空。任一项校验失败时，节点返回 `result = false` 和 `code = CONTRACT_VALIDATE_ERROR`。

相似 HTTP 接口见 [/wallet/broadcasttransaction](../../http/tx-build-and-broadcast/broadcasttransaction.md)。
