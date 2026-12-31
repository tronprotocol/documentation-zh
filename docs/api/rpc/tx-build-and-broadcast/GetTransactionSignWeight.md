# GetTransactionSignWeight

校验已部分签名的多签交易，返回当前权重和是否达到 threshold。

- 服务：仅支持 `Wallet`

```protobuf
rpc GetTransactionSignWeight (Transaction) returns (TransactionSignWeight) {}
```

`raw_data.contract` 必须且只能包含一个合约。合约数量校验失败时，节点将 `result.code` 设为 `OTHER_ERROR`。

每个签名的长度必须为 65–68 字节，并且必须通过严格的 ECDSA 校验。如果交易包含多个合约、签名数量超过链上规定的上限，或签名长度无效，响应中将不包含 `transaction`。其他校验失败时仍会返回 `transaction`，请通过 `result.code` 判断校验结果。

相似 HTTP 接口见 [/wallet/getsignweight](../../http/tx-build-and-broadcast/getsignweight.md)。
