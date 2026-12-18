# 连接 TRON 网络指南

TRON 网络分为以下几类：

- **主网（Mainnet）**
- **Nile 测试网**
- **Shasta 测试网**（目前不支持节点加入）
- **私有链（Private Network）**

本指南将介绍如何配置 java-tron 客户端连接到这些网络，涵盖基础配置网络、节点发现、节点连接，日志与节点状态验证以及如何排查连接问题。

> 本文是运维配置指南。关于 P2P 网络的内部原理（架构、区块同步与广播协议），请参阅 [P2P 网络深入解析](../developers/network.md)。



## 基础配置网络

通过修改当前[主网配置文件](https://github.com/tronprotocol/java-tron/blob/master/framework/src/main/resources/config.conf)中的以下关键项，可将 java-tron 节点接入指定网络。

### 网络标识（P2P 网络 ID）

P2P 网络 ID（`node.p2p.version`）指定希望加入的网络。主网配置如下：

```properties
node {
  ...
  p2p {
    version = 11111
  }
  ...
}
```

特别的：

- 主网：`version=11111`
- Nile 测试网：`version = 201910292`
- Shasta 测试网：`version = 1`
- 私链网络：自定义，设置成其它值

### 创世块（Genesis Block）

需保证创世块 `genesis.block` 的设置与网络中其它节点的相同，否则无法和其他节点建立连接。主网的 `genesis.block` 配置如下：

```properties
genesis.block = {
  # Reserve balance
  assets = [
    {
      accountName = "Zion"
      accountType = "AssetIssue"
      address = "TLLM21wteSPs4hKjbxgmH1L6poyMjeTbHm"
      balance = "99000000000000000"
    },
    {
      accountName = "Sun"
      accountType = "AssetIssue"
      address = "TXmVpin5vq5gdZsciyyjdZgKRUju4st1wM"
      balance = "0"
    },
    {
      accountName = "Blackhole"
      accountType = "AssetIssue"
      address = "TLsV52sRDL79HXGGm9yzwKibb6BeruhUzy"
      balance = "-9223372036854775808"
    }
  ]
  witnesses = [
    {
      address: THKJYuUmMKKARNf7s2VT51g5uPY6KEqnat,
      url = "http://GR1.com",
      voteCount = 100000026
    },
    {
      address: TVDmPWGYxgi5DNeW8hXrzrhY8Y6zgxPNg4,
      url = "http://GR2.com",
      voteCount = 100000025
    },
    {
      address: TWKZN1JJPFydd5rMgMCV5aZTSiwmoksSZv,
      url = "http://GR3.com",
      voteCount = 100000024
    },
    {
      address: TDarXEG2rAD57oa7JTK785Yb2Et32UzY32,
      url = "http://GR4.com",
      voteCount = 100000023
    },
    {
      address: TAmFfS4Tmm8yKeoqZN8x51ASwdQBdnVizt,
      url = "http://GR5.com",
      voteCount = 100000022
    },
    {
      address: TK6V5Pw2UWQWpySnZyCDZaAvu1y48oRgXN,
      url = "http://GR6.com",
      voteCount = 100000021
    },
    {
      address: TGqFJPFiEqdZx52ZR4QcKHz4Zr3QXA24VL,
      url = "http://GR7.com",
      voteCount = 100000020
    },
    {
      address: TC1ZCj9Ne3j5v3TLx5ZCDLD55MU9g3XqQW,
      url = "http://GR8.com",
      voteCount = 100000019
    },
    {
      address: TWm3id3mrQ42guf7c4oVpYExyTYnEGy3JL,
      url = "http://GR9.com",
      voteCount = 100000018
    },
    {
      address: TCvwc3FV3ssq2rD82rMmjhT4PVXYTsFcKV,
      url = "http://GR10.com",
      voteCount = 100000017
    },
    {
      address: TFuC2Qge4GxA2U9abKxk1pw3YZvGM5XRir,
      url = "http://GR11.com",
      voteCount = 100000016
    },
    {
      address: TNGoca1VHC6Y5Jd2B1VFpFEhizVk92Rz85,
      url = "http://GR12.com",
      voteCount = 100000015
    },
    {
      address: TLCjmH6SqGK8twZ9XrBDWpBbfyvEXihhNS,
      url = "http://GR13.com",
      voteCount = 100000014
    },
    {
      address: TEEzguTtCihbRPfjf1CvW8Euxz1kKuvtR9,
      url = "http://GR14.com",
      voteCount = 100000013
    },
    {
      address: TZHvwiw9cehbMxrtTbmAexm9oPo4eFFvLS,
      url = "http://GR15.com",
      voteCount = 100000012
    },
    {
      address: TGK6iAKgBmHeQyp5hn3imB71EDnFPkXiPR,
      url = "http://GR16.com",
      voteCount = 100000011
    },
    {
      address: TLaqfGrxZ3dykAFps7M2B4gETTX1yixPgN,
      url = "http://GR17.com",
      voteCount = 100000010
    },
    {
      address: TX3ZceVew6yLC5hWTXnjrUFtiFfUDGKGty,
      url = "http://GR18.com",
      voteCount = 100000009
    },
    {
      address: TYednHaV9zXpnPchSywVpnseQxY9Pxw4do,
      url = "http://GR19.com",
      voteCount = 100000008
    },
    {
      address: TCf5cqLffPccEY7hcsabiFnMfdipfyryvr,
      url = "http://GR20.com",
      voteCount = 100000007
    },
    {
      address: TAa14iLEKPAetX49mzaxZmH6saRxcX7dT5,
      url = "http://GR21.com",
      voteCount = 100000006
    },
    {
      address: TBYsHxDmFaRmfCF3jZNmgeJE8sDnTNKHbz,
      url = "http://GR22.com",
      voteCount = 100000005
    },
    {
      address: TEVAq8dmSQyTYK7uP1ZnZpa6MBVR83GsV6,
      url = "http://GR23.com",
      voteCount = 100000004
    },
    {
      address: TRKJzrZxN34YyB8aBqqPDt7g4fv6sieemz,
      url = "http://GR24.com",
      voteCount = 100000003
    },
    {
      address: TRMP6SKeFUt5NtMLzJv8kdpYuHRnEGjGfe,
      url = "http://GR25.com",
      voteCount = 100000002
    },
    {
      address: TDbNE1VajxjpgM5p7FyGNDASt3UVoFbiD3,
      url = "http://GR26.com",
      voteCount = 100000001
    },
    {
      address: TLTDZBcPoJ8tZ6TTEeEqEvwYFk2wgotSfD,
      url = "http://GR27.com",
      voteCount = 100000000
    }
  ]
  timestamp = "0" # 创世块时间戳，单位为毫秒
  parentHash = "0xe58f33f9baf9305dc6f82b9f1934ea8f0ade2defb951258d50167028c780351f"
}
```


## 节点发现

### 启用节点发现

节点发现通过配置文件开启和关闭。默认开启，相关配置项如下：

```properties
node.discovery = {
  ...
  enable = true
  ...
}
```


### 引导节点

java-tron 使用 [Kademlia](https://zh.wikipedia.org/wiki/Kademlia) 协议发现其他节点。节点发现需要引导节点 (boot 节点)，借助引导节点发现 TRON 网络中的其他节点。引导节点由两部分组成，一部分是种子节点，一部分是配置的主动连接节点，详情见[主动连接](#active-connection-active-peers)。

种子节点也由两部分组成：

#### 配置的 `seed.node.ip.list`

使用 `seed.node.ip.list` 初始化网络连接。应设置为在线稳定的全节点。每个条目可以使用 IPv4 地址、带方括号的 IPv6 地址或域名：


```properties
seed.node = {
  ip.list = [
    "3.225.171.164:18888",
    "52.8.46.215:18888",
    ...
    "18.163.230.203:18888"
    #"seed.example.com:18888", // 域名
    #"[2a05:d014:1f2f:2600:1b15:921:d60b:4c60]:18888", // use this if support ipv6
    #"[2600:1f18:7260:f400:8947:ebf3:78a0:282b]:18888", // use this if support ipv6
  ]
}
```

对于 TRON 主网，可以使用[社区公共节点](https://developers.tron.network/docs/networks#public-node)作为种子节点。如果想要获取最新的 `seed.node.ip.list`，可以在官方的[配置文件](https://github.com/tronprotocol/java-tron/blob/master/framework/src/main/resources/config.conf)中查看。
如果网卡支持 ipv6，可以使用上述列表中的 ipv6 地址格式的种子节点，将注释符 `#` 去掉即可。

#### 对等节点配置中的域名 { #domain-names-in-peer-configuration }

从 GreatVoyage-v4.8.2 开始，`seed.node.ip.list`、`node.active`、`node.passive` 和 `node.fastForward` 除了支持 IP 地址外，还支持使用 `hostname:port` 格式的域名。这四个配置项中的 IPv6 地址必须使用 `[IPv6-address]:port` 格式，并且不能包含前导或尾随空白字符。

`node.backup.members` 同样支持域名和 IP 地址，但其中的条目不能包含端口。该列表中的 IPv6 地址不使用方括号，并且不能包含前导或尾随空白字符。所有备份节点统一使用 `node.backup.port` 单独配置的端口。完整的备份节点配置和部署示例请参阅[主从模式的出块全节点](installing_javatron.md#master-slave-mode-for-block-production-fullnodes)。

java-tron 在启动时将配置的域名解析为 IP 地址。解析时首先使用操作系统解析器，因此会读取 `/etc/hosts` 等本地映射；如果解析失败或超时，则回退到内置的公共 DNS 解析器。解析时优先尝试 IPv4，失败后再尝试 IPv6。对于 `seed.node.ip.list`、`node.active`、`node.passive` 和 `node.fastForward`，同一列表中的域名会并行解析，无法解析的条目会被跳过。`node.backup.members` 则会逐项校验，其中任一成员无法解析都会导致参数初始化失败，节点无法启动。

只有 `node.backup.members` 中的域名会每 60 秒定时刷新，其他对等节点配置项中的域名不会自动刷新。

这些对等节点配置项中的域名使用普通的 DNS A/AAAA 记录解析，与通过 `node.dns.treeUrls` 配置的 DNS 树节点发现机制不同。

只有在自动检测 IPv4 地址失败且主机支持 IPv4 时，节点才会在 P2P 握手中通告 `node.discovery.external.ip` 指定的地址。该配置项可留空，也可填写不带端口的 IPv4 地址。虽然上述对等节点列表支持主机名和 IPv6 地址，但在此处填写这两类值会导致节点无法启动。可在启动日志中查看 `Local ipv4`，确认 P2P 握手实际使用的地址。

#### 从数据库中读取的持久化节点

持久化节点需要开启节点持久化服务。如果开启该功能，[路由表](https://zh.wikipedia.org/wiki/Kademlia#%E8%B7%AF%E7%94%B1%E8%A1%A8) 中的节点会被定时任务写入数据库，如果节点启动的时候基于此数据库，会从数据库中读取这些节点作为种子节点使用。相关配置项：

```properties
node.discovery = {
  ...
  persist = true
  ... 
}
```

节点发现基于 UDP 协议 (User Datagram Protocol)，绑定的默认端口是 `18888`，也可以绑定其他端口。相关配置项：

```properties
node {
  ...
  listen.port = 18888
  ...
}
```

### 关闭节点发现

在某些情况下（例如本地测试或节点固定的私有网络），可以通过设置 `node.discovery.enable = false` 关闭基于 UDP 的节点发现。

虽然阻断 `node.listen.port` 指定端口（默认 `18888`）的 UDP 通信不会关闭节点发现服务，但会阻止发现消息的发送或接收，从而实质上阻断基于 UDP 的节点发现。

关闭节点发现后，在相关 TCP P2P 端口可正常访问的前提下，节点仍可主动建立 TCP 连接（例如连接到 `node.active` 中配置的节点），也可接受 TCP 入站连接（例如来自 `node.passive` 中配置的节点）。

## 节点连接

### 节点连接数量

节点的连接数量由以下几个参数共同控制，通常需要配合调优：

- `node.maxConnections`：节点的最大连接数（默认值：30）。当连接数达到该上限后，来自非可信节点的被动连接会被拒绝。可信节点是指 IP 出现在 `node.passive`、`node.active` 或 `node.fastForward` 中的节点（这三处的 IP 都会被加入可信列表）。主动连接不受该限制约束：对 `node.active` 中配置的节点的主动连接，仅受 `node.active` 列表大小限制；对通过节点发现协议发现的节点的主动连接，由 `minConnections` 和 `minActiveConnections` 驱动（见下文）。
- `node.minConnections`：期望维持的最小总连接数，包含主动连接和被动连接（默认值：8）。当总连接数低于该值时，节点会向已发现的节点发起主动连接以补足。
- `node.minActiveConnections`：期望维持的对已发现节点的最小主动连接数（默认值：3）。即使总连接数已经达到或超过 `minConnections`，节点仍会持续向已发现的节点发起主动连接，直到该阈值被满足。
- `node.maxConnectionsWithSameIp`：同一 IP 地址的连接数限制（默认值：2），在接受来自非可信节点的被动连接，以及选择已发现节点以发起主动连接时进行检查。来自可信节点的被动连接，以及向 `node.active` 中配置的节点发起的主动连接，会跳过此项检查。

```properties
node {
  ...
  maxConnections = 30
  minConnections = 8
  minActiveConnections = 3
  maxConnectionsWithSameIp = 2
  ...
}
```

注意：`minConnections` 不能超过 `maxConnections`，`minActiveConnections` 不能超过 `minConnections`，否则节点会在启动时自动将其修正到合法范围内。

等待完成 P2P 握手的入站连接有单独的数量限制。每个 IP 地址最多可有 2 个等待握手的连接，可信 IP 地址也不例外。待握手连接总数达到 1,016 后，仅可信 IP 地址可使用剩余名额，总数上限为 1,024。调高 `node.maxConnections` 不会提高这些上限。


### 主动连接（Active Peers） { #active-connection-active-peers }

节点从配置的对等节点列表、节点发现机制和 DNS 树中选取主动连接的目标节点。

- 配置的主动节点(高优先级)，不依赖于节点发现，即使节点发现没有开启，当前节点也会主动向这些节点发起连接。相关配置项：

```properties
node {
  ...
  active = [
    # Active establish connection in any case
    # Sample entries:
    # "192.0.2.10:18888",
    # "active.example.com:18888"
  ]
  ...
 }
``` 

- 节点发现获取到的可连接节点(中优先级)
- DNS 节点（低优先级），通过 DNS 树获取备用节点，需要配置 `node.dns.treeUrls`，在前两个来源不足时使用，一般不会使用到：

  ```properties
  node {
    dns {
      # 用于获取节点的 DNS URL，格式为 tree://{pubkey}@{domain}，默认为空
      treeUrls = [
        #"tree://AKMQMNAJJBL73LXWPXDI4I5ZWWIZ4AWO34DWQ636QOBBXNFXH3LQS@main.trondisco.net",
      ]
    }
  }
  ```

  相比较传统的静态种子节点列表，DNS 树机制在 P2P 网络引导方面具有节点动态更新、不易受攻击等优势。

  如果您曾发布过 DNS 树，请参阅 [DNS 树迁移指南](https://github.com/tronprotocol/java-tron/blob/master/p2p/README.md#124-migration-for-previously-generated-tree-urls)，检查是否需要更新其 URL。

### 发布 DNS 节点列表 { #publishing-a-dns-node-list }

要发布 DNS 树，请设置 `node.dns.publish = true`，并在 `node.dns` 下配置以下参数。

- 填写 `dnsDomain`、`dnsPrivate`、`accessKeyId` 和 `accessKeySecret`。`dnsPrivate` 为签名私钥，应使用 64 个十六进制字符表示。请妥善保管私钥和 DNS 服务商的访问凭证。
- 将 `serverType` 设为 `"aws"` 并填写 `awsRegion`，或设为 `"aliyun"` 并填写 `aliyunDnsEndpoint`。
- 将 `changeThreshold` 设为正数，将 `maxMergeSize` 设为 1 至 5 之间的整数。设为 `0` 时使用各自的默认值，分别为 `0.1` 和 `5`。其他超出范围的值会导致节点无法启动。

### 在运行时管理对等节点 { #manage-peers-at-runtime }

使用 [Admin JSON-RPC](admin_rpc.md) 可在不重启节点的情况下查看连接、管理对等节点，以及封禁或解封 IP 地址。

### 被动连接

接收入站连接时，节点会将 `node.passive` 中的 IP 地址视为可信地址。可信节点可跳过常规的连接数检查，但仍受握手数量限制和手动 IP 封禁列表的约束。

```properties
node {
  ...
  passive = [
    # 允许入站连接的可信对等节点
    # Sample entries:
    # "192.0.2.20:18888",
    # "passive.example.com:18888"
  ]
  ...
 }
```

其他节点发现当前节点后，也可以主动向其发起连接。

和节点发现基于 UDP 协议不一样，节点连接基于 TCP 协议 (Transmission Control Protocol)，但是被动连接绑定的端口号和节点发现绑定的端口号是一样的。如果一个节点为了安全起见，不想有被动连接，可以通过防火墙关闭 TCP 18888 端口实现。如果某个节点关闭了被动连接，整个网络拓扑会变成如下图所示：

![image](https://raw.githubusercontent.com/tronprotocol/documentation-zh/master/images/network_topology.png)

## 日志与节点状态验证

### 查看同步日志

TRON 节点日志位于 `logs/tron.log`，可通过如下命令实时查看：

```bash
tail -F logs/tron.log
```

### 同步中日志示例：

```text
PushBlock block number: 76, cost/txs: 13/0 false.
Success process block Num:76,ID:000000000000004c9e3899ee9952a7f0d9e4f692c7070a48390e6fea8099432f.
```

### 生产区块日志示例（超级代表节点）：

```text
Generate block 79336 begin
Generate block 79336 success, trxs:0, pendingCount: 0, rePushCount: 0, postponedCount: 0
```

### 查询节点状态

使用 HTTP 接口获取当前节点运行状态：

```bash
curl http://127.0.0.1:8090/wallet/getnodeinfo
```

返回示例：

```json
{
  "activeConnectCount": 3,
    "beginSyncNum": 42518346,
    "block": "Num:42518365,ID:000000000288c75d1967232f1efe606ff90b9dd76660d7de8cc091849be6bf10",
    "cheatWitnessInfoMap": {
        ...
    },
    "configNodeInfo": {
        ...
        "codeVersion": "4.5.1",
        "dbVersion": 2,
        "discoverEnable": true,
        "listenPort": 18888,
        ...
    },
    "currentConnectCount": 18,
    "machineInfo": {
        ...
    },
    "passiveConnectCount": 15,
    "peerList": [
        ...
    ],
    "solidityBlock": "Num:42518347,ID:000000000288c74b723398aef104c585bad1c7cbade7793c5551466bd916feee",
    "totalFlow": 8735314
}
```

### 验证节点同步状态

将本地区块高度与同一网络中可信来源提供的区块高度进行比较。主网可以使用 [TRONSCAN 区块浏览器](https://tronscan.org/)，测试网则使用对应网络的区块浏览器。

```bash
curl http://127.0.0.1:8090/wallet/getnowblock
```

两次查询之间可能产生新区块，因此区块高度可能存在小幅差异。应检查本地区块高度是否持续增长，并与参考高度保持接近。仅凭高度一致不能确认同步正常；还应比较相同高度的区块 ID，以确认节点同步的是同一条链。

## 常见连接问题排查

遇到节点无法连接网络时，可参考以下问题排查：

- **本地时钟偏差**

    使用以下命令同步系统时间：

    ```bash
    sudo ntpdate -s time.nist.gov
    ```

- **UDP 被防火墙阻挡**

    节点发现协议依赖 UDP，如被防火墙阻断，可改用 `node.active` 指定固定节点。
  
- **未被动接受连接**

    检查监听端口和防火墙规则。如果对方是可信节点，请检查 `node.passive`，并确认其 IP 地址不在[手动封禁列表](admin_rpc.md#choose-a-peer-operation)中。
  
- **Shasta 测试网不支持新节点加入**，请选择 Nile 测试网。

## 连接私链网络

开发者可通过搭建私有 TRON 网络，获得更大的测试灵活性和控制能力。

### 配置要点：

- 使用私有的 `node.p2p.version` 值，确保不会与主网或测试网冲突

### 搭建参考：

- 请参考文档 [私链网络](private_network.md) 获取完整的私链部署说明。
