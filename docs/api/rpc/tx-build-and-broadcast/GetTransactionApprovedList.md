# GetTransactionApprovedList

根据账户当前权限验证全部签名后，返回交易的签名地址。验证失败时返回错误，不返回已批准地址列表。

- 服务：仅支持 `Wallet`

```protobuf
rpc GetTransactionApprovedList (Transaction) returns (TransactionApprovedList) {}
```

`raw_data.contract` 必须且只能包含一个合约。合约数量校验失败时，节点将 `result.code` 设为 `OTHER_ERROR`。

本方法的严格签名校验规则及校验失败时 `transaction` 字段的返回规则均与 [`GetTransactionSignWeight`](GetTransactionSignWeight.md) 相同。

相似 HTTP 接口见 [/wallet/getapprovedlist](../../http/tx-build-and-broadcast/getapprovedlist.md)。
