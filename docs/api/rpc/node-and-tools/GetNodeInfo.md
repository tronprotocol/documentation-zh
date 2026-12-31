# GetNodeInfo

获取本节点运行状态、版本、CPU、内存、线程/JVM/操作系统信息、最新区块及对等节点统计信息。

- 服务：仅支持 `Wallet`

```protobuf
rpc GetNodeInfo (EmptyMessage) returns (NodeInfo) {}
```

在 `peerInfoList` 中，`isActive` 为 `true` 表示出站连接，为 `false` 表示入站连接。`needSyncFromPeer` 表示本节点是否需要从对等节点同步区块，`needSyncFromUs` 表示对等节点是否需要从本节点同步区块。`syncFlag` 表示对等节点是否已断开连接。对于列表中的对等节点，该字段通常为 `false`。

节点处理此请求时不再检查死锁。即使 `machineInfo` 中的 `deadLockThreadCount` 为默认值 `0`，且 `deadLockThreadInfoList` 为空，也不能排除存在死锁的可能。

相似 HTTP 接口见 [/wallet/getnodeinfo](../../http/node-and-tools/getnodeinfo.md)。
