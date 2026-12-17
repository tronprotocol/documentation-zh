# 部署 java-tron 节点

本文档将指导开发者如何在 `Linux` 或 `macOS` 操作系统上部署 TRON `java-tron` 节点。

`java-tron` 节点目前支持在 `x86_64` 和 `arm64` 架构上运行（`arm64` 架构的支持从 `4.8.1` 版本开始）。不同架构上的 JDK 支持情况如下：

* `x86_64` 架构：目前仅支持 JDK 8（推荐 OpenJDK `8u514`）
* `arm64` 架构：目前仅支持 JDK 17（推荐 OpenJDK `17.0.21.1+2`）

## 硬件配置要求

* **标准 FullNode 最低配置**
  * **CPU**：8 核
  * **内存**：16 GB
  * **SSD**：**4 TB+ NVMe SSD**（旧版 3 TB / 3.5 TB 已不足以应对主网持续增长）
  * **网络带宽**：100 Mbps
* **标准 FullNode 推荐配置**
  * **CPU**：16 核
  * **内存**：32 GB
  * **SSD**：**4 TB+ NVMe SSD**
  * **网络带宽**：100 Mbps
* **超级代表（SR）产块节点建议配置**
  * **CPU**：32 核
  * **内存**：64 GB
  * **SSD**：**4 TB+ NVMe SSD**
  * **网络带宽**：100 Mbps
* **Lite FullNode（轻量级全节点）配置**
  * **CPU**：8 核+
  * **内存**：16 GB+
  * **SSD**：500 GB+ NVMe SSD（初始快照占用约 500 GB 级别；仅保留最近 `65,536` 个区块的快照窗口，需定期重新裁剪）
  * **网络带宽**：100 Mbps

## 获取 java-tron 客户端

您可以在 [Releases 页面](https://github.com/tronprotocol/java-tron/releases) 直接下载官方提供的预编译客户端，也可以自行通过编译源码来打包。

**安全校验（必须执行）：** 下载预编译的 `FullNode.jar` 或 `Toolkit.jar` 后，务必使用官方发布公钥校验对应的 `.sig` GPG 签名，防止供应链篡改：

```bash
# 下载对应版本的 .jar 与 .sig 文件后执行校验
gpg --verify FullNode.jar.sig FullNode.jar
```

### 编译 java-tron 前的先决条件

* **操作系统**：`Linux` 或 `macOS`（不支持 `Windows`）。
* **工具链**：已安装 Git 和与当前 CPU 架构匹配的 JDK 版本。

步骤 1：验证 Git 是否安装（未安装请前往 [https://git-scm.com/downloads](https://git-scm.com/downloads) 下载）

```bash
git --version
```

步骤 2：检查 CPU 架构并安装对应的 JDK

```bash
uname -m
```

* **`x86_64`（Intel/AMD 64 位）**：安装 Java SE 8（JDK 8，推荐 OpenJDK `8u514`），执行 `java -version`，输出应以 `1.8` 开头。
* **`arm64` 或 `aarch64`（Apple Silicon / ARM 服务器）**：安装 Java SE 17（JDK 17，推荐 OpenJDK `17.0.21.1+2`），执行 `java -version`，输出应以 `17` 开头。

### 编译 java-tron 源代码

1. 克隆仓库并切换到 `master` 分支：

```bash
git clone [https://github.com/tronprotocol/java-tron.git](https://github.com/tronprotocol/java-tron.git)
cd java-tron
git checkout -t origin/master
```

2. 运行以下命令构建 `java-tron`：

```bash
./gradlew clean build -x test
```

* 参数 `-x test` 表示跳过测试用例执行；移除此参数将在编译期间运行测试，但会显著延长构建时间。
* 若构建因 `DependencyVerificationException` 失败，请使用 `--refresh-dependencies` 重试一次：

```bash
./gradlew clean build -x test --refresh-dependencies
```

* `--refresh-dependencies` 会刷新依赖项，但不会重新生成 `gradle/verification-metadata.xml`。如果依赖校验仍然失败，请勿为绕过校验而擅自重新生成该元数据；请核查源码未被修改，并联系 `java-tron` 维护者。
* 编译完成后，`FullNode.jar` 将生成于 `java-tron/build/libs/` 目录中。

## 启动 java-tron 节点

全节点作为 TRON 网络入口，通过 HTTP、gRPC 与 JSON-RPC 提供接口，参与共识与交易处理。

### TRON 网络类型

* **主网（Mainnet）**：承载真实价值（TRX、TRC-20 等）的公共区块链。配置文件：[config.conf](https://github.com/tronprotocol/java-tron/blob/master/framework/src/main/resources/config.conf)。
* **[Nile 测试网（Testnet）](https://nileex.io/)**：新功能与治理提案率先上线的测试网，代码版本通常领先主网。配置文件：[config-nile.conf](https://github.com/tron-nile-testnet/nile-testnet/blob/master/framework/src/main/resources/config-nile.conf)。
* **[Shasta 测试网](https://shasta.tronex.io/)**：参数与软件版本同主网保持同步的最终测试环境。
* **私有网络**：用于测试、开发或特定业务场景的定制化 TRON 网络。

**配置 hygiene 警告：** 通过 `-c` 传入的配置文件必须是**完整的配置副本**。传入仅包含少量覆盖字段的“稀疏配置文件”会导致其余参数回退至内部 `reference.conf` 默认值，而不会自动与主网 `config.conf` 合并。此外，切勿将 `seed.node.ip.list` 中的引导节点 IP 填入 `node.active`，否则会触发频繁断连及 `TIME_BANNED` 封禁。

### 使用 `tcmalloc` 优化内存占用

在 Linux 上使用 `java -jar` 启动节点前，请配置由 [gperftools](https://github.com/gperftools/gperftools) 提供的 `tcmalloc` 内存分配器以抑制运行期内存碎片与膨胀。

**适用说明：** 此优化仅适用于 Linux；macOS 无需配置。`4.8.1` 及更高版本的官方 Docker 镜像已内置 `tcmalloc`，无需手动配置。

1. **安装 gperftools 运行库**：

* **Ubuntu 22.04**：

```bash
sudo apt update
sudo apt install libgoogle-perftools4
```

* **Ubuntu 24.04 / Ubuntu 26.04 / Debian 13**：

```bash
sudo apt update
sudo apt install libgoogle-perftools4t64
```

其他受支持的 Linux 发行版请通过对应包管理器安装包含 `libtcmalloc.so.4` 的软件包。

2. **定位并预加载库**（避免写死架构相关路径）：

```bash
TCMALLOC_PATH="$(ldconfig -p | awk '$1 == "libtcmalloc.so.4" {print $NF; exit}')"

if [ -z "$TCMALLOC_PATH" ]; then
    echo "libtcmalloc.so.4 was not found" >&2
    exit 1
fi

export LD_PRELOAD="$TCMALLOC_PATH"
export TCMALLOC_RELEASE_RATE=10
```

请在同一 Shell 中运行后续 `java -jar` 启动命令，或将上述脚本置于启动脚本中 Java 命令之前。

3. **验证是否已加载 `tcmalloc`**：

```bash
FULLNODE_PID="$(pgrep -f 'FullNode.jar' | head -n 1)"
grep tcmalloc "/proc/$FULLNODE_PID/maps"
```

### 启动全节点连接主网

如果当前工作目录中不存在 `./config.conf`，以下命令将加载 JAR 内置的 `config.conf`；若存在 `./config.conf`，则优先加载它。生产环境建议通过 `-c` 显式指定完整配置文件路径：

```bash
nohup java -jar build/libs/FullNode.jar &
```

使用以下命令查看运行日志与区块同步进度：

```bash
tail -F ./logs/tron.log
```

**生产提示：** 长期运行或生产环境的主网节点，请使用下方 JVM 参数优化后的完整启动命令。

#### 主网 FullNode 部署的 JVM 参数优化

**不同内存规格推荐堆映射（`-Xmx`）：**
* **16 GB RAM（最低规格）**：JDK 8 使用 `-Xms9G -Xmx12G`；JDK 17 使用 `-Xmx9G`。
* **32 GB RAM（推荐规格）**：建议 `-Xmx` 设为总内存的约 40%，即 **`-Xms9G -Xmx13G`**。
* **64 GB RAM（SR / 高性能节点）**：建议使用 **`-Xms9G -Xmx24G`**。

**x86_64（JDK 8，以 16 GB 基线为例；32 GB 服务器请将 `-Xmx12G` 调整为 `-Xmx13G`）：**

```bash
nohup java -Xms9G -Xmx12G -XX:ReservedCodeCacheSize=256m \
    -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m \
    -XX:MaxDirectMemorySize=1G -XX:+PrintGCDetails \
    -XX:+PrintGCDateStamps -Xloggc:gc.log \
    -XX:+UseConcMarkSweepGC -XX:NewRatio=3 \
    -XX:+CMSScavengeBeforeRemark -XX:+ParallelRefProcEnabled \
    -XX:+HeapDumpOnOutOfMemoryError \
    -XX:+UseCMSInitiatingOccupancyOnly -XX:CMSInitiatingOccupancyFraction=70 \
    -jar build/libs/FullNode.jar -c framework/src/main/resources/config.conf &
```

**arm64（JDK 17，以 16 GB 基线为例；32 GB 服务器请将 `-Xmx9G` 调整为 `-Xmx13G`）：**

```bash
nohup java -Xmx9G -XX:+UseZGC \
    -Xlog:gc,gc+heap:file=gc.log:time,tags,level:filecount=10,filesize=100M \
    -XX:ReservedCodeCacheSize=256m \
    -XX:+UseCodeCacheFlushing \
    -XX:MetaspaceSize=256m \
    -XX:MaxMetaspaceSize=512m \
    -XX:MaxDirectMemorySize=1g \
    -XX:+HeapDumpOnOutOfMemoryError \
    -jar build/libs/FullNode.jar -c framework/src/main/resources/config.conf &
```

#### Java 启动参数说明

* **通用内存参数**：
  * `-Xms` / `-Xmx`：JVM 堆初始值与最大值。
  * `-XX:MetaspaceSize` / `-XX:MaxMetaspaceSize`：元空间 GC 初始触发阈值与上限。
  * `-XX:MaxDirectMemorySize`：限制 NIO 堆外直接内存使用量。
  * `-XX:ReservedCodeCacheSize`：JIT 代码缓存上限；`-XX:+UseCodeCacheFlushing` 允许缓存满时自动回收。
  * `-XX:+HeapDumpOnOutOfMemoryError`：发生 OOM 时导出堆转储文件。
* **JDK 8（CMS GC）特有参数**：
  * `-XX:+UseConcMarkSweepGC`：启用并发标记清除收集器。
  * `-XX:NewRatio=3`：老年代与新生代比例设为 3:1。
  * `-XX:+CMSScavengeBeforeRemark`：重新标记前先触发一次 Minor GC 缩短停顿。
  * `-XX:+ParallelRefProcEnabled`：启用并行引用处理。
  * `-XX:+UseCMSInitiatingOccupancyOnly` 与 `-XX:CMSInitiatingOccupancyFraction=70`：老年代占比达 70% 时强制启动回收。
* **JDK 17（ZGC）特有参数**：
  * `-XX:+UseZGC`：启用可扩展低延迟垃圾收集器 ZGC。
  * `-Xlog:gc...`：统一 JVM GC 日志轮转（最多保留 10 个文件，每个 100 MB）。

### 启动全节点连接 Nile / Shasta / 私有网络

* **Nile 测试网**：由于可能包含主网未发布特性，强烈建议按 [Nile 源码编译指南](https://github.com/tron-nile-testnet/nile-testnet/blob/master/README.md#building-the-source-code) 编译后启动：

```bash
nohup java -jar build/libs/FullNode.jar -c framework/src/main/resources/config-nile.conf &
```

* **Shasta 测试网**：不开放公共节点 P2P 同步，仅能通过 [TronGrid 端点](https://developers.tron.network/docs/trongrid) 以 API 方式访问。相关资源（浏览器、水龙头、钱包、开发者文档及网络统计）请访问 [shasta.tronex.io](https://shasta.tronex.io/)。
* **私有网络**：请参阅 [私有网络指南](private_network.md)。

### 启动固化节点（SolidityNode）

固化节点仅从受信任的全节点（gRPC 端口 `50051`）同步固化区块：

```hocon
node {
  trustNode = "127.0.0.1:50051"
}
```

从 `4.8.1` 版本开始不再提供独立的 `SolidityNode.jar`，请向 `FullNode.jar` 传入 `--solidity` 参数启动：

* **x86_64（JDK 8）**：

```bash
java -Xmx24G -XX:+UseConcMarkSweepGC \
    -jar build/libs/FullNode.jar --solidity \
    -c framework/src/main/resources/config.conf
```

* **arm64（JDK 17）**：

```bash
java -Xmx9G -XX:+UseZGC \
    -Xlog:gc,gc+heap:file=gc.log:time,tags,level:filecount=10,filesize=100M \
    -jar build/libs/FullNode.jar --solidity \
    -c framework/src/main/resources/config.conf
```

**端口绑定偏移提示：** 在 `--solidity` 模式下，固化 gRPC 查询接口绑定在 `node.rpc.port`（默认 **`50051`**），而不是标准 FullNode 上的 `node.rpc.solidityPort`（`50061`）。

#### 配置条件停机

请在 `BlockTime`、`BlockHeight` 与 `BlockCount` 中仅配置一项（同时配置多项或 `BlockTime` 无效会导致启动失败）：

```hocon
node.shutdown = {
  # 与已持久化区块头时间匹配的 Quartz cron 表达式
  BlockTime = "54 59 08 * * ?"
  # 或者仅配置以下参数之一：
  # BlockHeight = 33350800
  # BlockCount = 12
}
```

* **`BlockTime`**：Quartz cron 表达式，节点持久化满足条件的区块后自动关闭。
* **`BlockHeight`**：目标持久化区块高度。请使用不低于当前头块高度的正数；正数低于头块高度会启动失败；负数按未配置处理；切勿将 `0` 用作停机高度。
* **`BlockCount`**：从启动起再同步指定数量区块后关闭。必须大于 `0`；值为 `0` 启动失败，负数按未配置处理。

### 启动轻量级全节点（Lite FullNode）

磁盘资源受限时，可通过 `Toolkit.jar db lite` 对主网快照执行裁剪后启动 Lite FullNode（仅保留最近 `65,536` 个区块的快照窗口，需定期重新裁剪）。

**历史裁剪报错说明（`java-tron v4.8.3+`）：** 当通过 API 或 JSON-RPC 查询低于 Lite FullNode 最低保留高度的历史区块、回执或日志时，节点将返回明确的错误码 **`4444`**（`Pruned history unavailable`）。

### 启动离线只读查询节点

如需在完全隔绝 P2P 网络的环境下执行本地数据检索与离线审计，可在启动命令中加入 `--p2p-disable true`。

### 启动出块节点（SR Node）

在启动命令中添加 `--witness` 参数即可作为出块节点运行。账户未进入前 27 名 SR 时仍按普通全节点运行；进入前 27 名后自下一维护周期起参与出块。

**保护好 SR 私钥：**
* 生产环境**强烈推荐使用 Keystore + 密码方式**替代明文 `localwitness`。
* 若临时使用 `config.conf`，务必限制文件权限为 `chmod 600 config.conf`（对 keystore 执行同等操作），且绝不可提交至 Git 仓库。

### 统一 SR Keystore + 密码配置流程

1. 注释掉 `config.conf` 中的 `localwitness`，取消 `localwitnesskeystore` 注释并填入相对路径（文件需位于启动目录或其子目录下）：

```hocon
localWitnessAccountAddress = "SR_ACCOUNT_BASE58CHECK_ADDRESS"
localwitnesskeystore = ["B/localwitnesskeystore.json"]
```

* 若获准出块的私钥对应地址与 SR 账户地址不同（如已通过 `witness permission` 委派权限），必须填写 `localWitnessAccountAddress` 为 SR 账户的 Base58Check 地址；否则节点无法为该 SR 出块。
* 使用 `Toolkit.jar` 导入现有私钥生成加密 keystore（`FullNode.jar --keystore-factory` 已弃用，自 `4.8.1` 起不再提供独立 `KeystoreFactory.jar`）：

```bash
java -jar build/libs/Toolkit.jar keystore import
```

2. **安全启动出块节点（严禁在命令行使用明文 `--password`）：**

**安全警告：** 切勿在 `nohup` 或脚本命令行中直接传入 `--password "your_password"`，这会导致 keystore 密码直接暴露在 `ps aux`、`/proc/<pid>/cmdline` 以及 Shell 历史记录中。请在 `tmux` / `screen` 会话中通过**人机交互方式**输入密码，或通过受保护的 `systemd` 凭据机制注入：

* **x86_64（JDK 8，64 GB SR 节点）**：

```bash
java -Xms9G -Xmx24G -XX:ReservedCodeCacheSize=256m \
    -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m \
    -XX:MaxDirectMemorySize=1G -XX:+PrintGCDetails \
    -XX:+PrintGCDateStamps -Xloggc:gc.log \
    -XX:+UseConcMarkSweepGC -XX:NewRatio=3 \
    -XX:+CMSScavengeBeforeRemark -XX:+ParallelRefProcEnabled \
    -XX:+HeapDumpOnOutOfMemoryError \
    -XX:+UseCMSInitiatingOccupancyOnly -XX:CMSInitiatingOccupancyFraction=70 \
    -jar build/libs/FullNode.jar --witness \
    -c framework/src/main/resources/config.conf
```

* **arm64（JDK 17，64 GB SR 节点）**：

```bash
java -Xms9G -Xmx24G -XX:+UseZGC \
    -Xlog:gc,gc+heap:file=gc.log:time,tags,level:filecount=10,filesize=100M \
    -XX:ReservedCodeCacheSize=256m \
    -XX:+UseCodeCacheFlushing \
    -XX:MetaspaceSize=256m \
    -XX:MaxMetaspaceSize=512m \
    -XX:MaxDirectMemorySize=1g \
    -XX:+HeapDumpOnOutOfMemoryError \
    -jar build/libs/FullNode.jar --witness \
    -c framework/src/main/resources/config.conf
```

### 主从模式的出块全节点

部署两个及以上同账户 SR 节点时，需配置 `node.backup`（`members` 仅填对端 IP 或不含方括号的 IPv6 地址，不含端口号与本机地址；域名每 60 秒重新解析一次）：

```hocon
node.backup {
  port = 10001
  priority = 8
  keepAliveInterval = 3000
  members = [
    "192.168.0.101"
  ]
}
```

**核心运行机制：**
* 仅当 `(系统时间 - 最新区块时间) < 3s`（同步至最新状态）时备份服务才会启动。
* 高优先级节点故障恢复后不会自动抢回主节点身份，须待当前主节点故障后重新竞争。
* **主从切换时间**：主节点故障后，从节点切换为主节点至少需要 `2 * keepAliveTimeout`，其中 **`keepAliveTimeout = keepAliveInterval * 6`**（默认约 18s，双阶段 `SLAVER -> INIT -> MASTER` 最少约 **36s**）。
* **安全警告**：keep-alive UDP 报文无身份认证且源 IP 可伪造，必须在双节点防火墙中限制 `10001/udp` 仅允许配对 SR 节点内网互访，严禁暴露公网。

## 优雅停机与 SR 零停机升级规范

* **严禁使用 `SIGKILL`（`kill -9`）**：强杀进程会导致 LevelDB/RocksDB 数据库损坏及状态不一致，停机或重启务必发送 **`SIGTERM`**（`kill <PID>`）等待节点完成数据刷盘并安全退出。
* **SR 零停机升级流程**：先升级并确认备用 SR 节点完成同步；平滑排空/下线原主节点（发送 `SIGTERM`）使备用节点接管出块；再完成原主节点版本升级与启动追块。

## 在线节点与对等节点管理（`java-tron v4.8.3+`）

`java-tron v4.8.3+` 新增 Admin JSON-RPC 接口（支持 `admin_listActivePeers`、`admin_addPeer`、`admin_removePeer`、`admin_disconnectPeer` 及持久化封禁 `admin_blockIp`），可通过本地 IPC 或仅限回环地址的 HTTP 调用：

### 1. 使用本地 IPC（推荐）

```bash
# 单次命令行执行（适合本地监控脚本）
java -jar build/libs/FullNode.jar \
  --attach output-directory/ipc/<PID>.sock \
  --exec "admin_listActivePeers text"
```

**IPC 运维约束：**
* **路径长度与权限**：自定义 `socketDirectory` 必须是支持 POSIX 权限的已存在绝对路径，完整编码后的 socket 路径不得超过 **100 字节**；同主机多实例需使用独立目录。
* **孤儿 Socket 清理**：异常崩溃可能遗留 `.sock` 文件并阻塞重启；删除前务必通过 `pgrep -f FullNode.jar` 确认无存活节点进程占用。

### 2. 启用独立 Admin HTTP（仅限本机自动化）

在 `config.conf` 中显式添加以下配置（默认模板未包含以防误暴露）：

```hocon
node.admin.http {
  enable = true
  listenAddress = "127.0.0.1"
  port = 8575
  virtualHosts = ["localhost"]
}
```

**安全警告：** Admin HTTP 接口**无任何内置身份认证**，务必死锁绑定 `127.0.0.1` 回环地址，严禁对外暴露。

## 默认网络端口与防火墙策略

* **P2P 共识与区块传播**
  * **配置键**：`node.listen.port`
  * **默认端口与协议**：`18888`（**TCP 与 UDP**）
  * **防火墙策略**：**公网放行（`0.0.0.0/0`）** — TCP 负责区块/交易传播，UDP 负责 Kademlia DHT 节点发现。
* **FullNode HTTP API（最新块头）**
  * **配置键**：`node.http.fullNodePort`
  * **默认端口与协议**：`8090`（TCP）
  * **防火墙策略**：**仅限内网 / 可信网关**
* **Solidity HTTP API（固化状态）**
  * **配置键**：`node.http.solidityPort`
  * **默认端口与协议**：`8091`（TCP）
  * **防火墙策略**：**仅限内网 / 可信网关**
* **PBFT HTTP API**
  * **配置键**：`node.http.PBFTPort`
  * **默认端口与协议**：`8092`（TCP）
  * **防火墙策略**：**仅限内网 / 可信网关**
* **FullNode gRPC API（最新块头）**
  * **配置键**：`node.rpc.port`
  * **默认端口与协议**：`50051`（TCP）
  * **防火墙策略**：**仅限内网 / 可信网关**（同时作为 SolidityNode 的 `trustNode` 上游及 `--solidity` 模式固化查询端口）
* **Solidity gRPC API（固化状态）**
  * **配置键**：`node.rpc.solidityPort`
  * **默认端口与协议**：`50061`（TCP）
  * **防火墙策略**：**仅限内网 / 可信网关**
* **PBFT gRPC API**
  * **配置键**：`node.rpc.PBFTPort`
  * **默认端口与协议**：`50071`（TCP）
  * **防火墙策略**：**仅限内网 / 可信网关**
* **以太坊兼容 JSON-RPC**
  * **配置键**：`node.jsonrpc.httpFullNodePort`
  * **默认端口与协议**：`8545`（TCP）
  * **防火墙策略**：**仅限内网 / 可信网关**（默认关闭）
* **Admin JSON-RPC HTTP（`java-tron v4.8.3+`）**
  * **配置键**：`node.admin.http.port`
  * **默认端口与协议**：`8575`（TCP）
  * **防火墙策略**：**仅限本机回环（`127.0.0.1`）**（默认关闭，无内置鉴权）
* **ZeroMQ 事件推送**
  * **配置键**：`event.subscribe.native.bindport`
  * **默认端口与协议**：`5555`（TCP）
  * **防火墙策略**：**仅限内网索引器网络**（默认关闭）
* **SR 主从协调通信**
  * **配置键**：`node.backup.port`
  * **默认端口与协议**：`10001`（**UDP**）
  * **防火墙策略**：**严格私有白名单（仅限配对 SR 节点）**
* **Prometheus 监控指标**
  * **配置键**：`node.metrics.prometheus.port`
  * **默认端口与协议**：`9527`（TCP）
  * **防火墙策略**：**仅限内网监控网络**（默认关闭）

### 生产边界安全规则
1. **入站默认拒绝**：云安全组与宿主机防火墙（`ufw` / `iptables` / `nftables`）仅对公网 `0.0.0.0/0` 放行 `18888/tcp` 与 `18888/udp`，拦截所有其他端口的外部入站流量。
2. **公网 RPC 网关终结**：对外提供 RPC 服务必须经由 Nginx / Envoy 等网关终结 TLS、API Key 鉴权、方法白名单与单 IP 限流后再转发至内网 `java-tron` 端口。
3. **隔离 SR 主从 UDP 流量**：将 `10001/udp` 绑定至私有 VPC 或 WireGuard 隧道，仅允许配对 SR 节点源 IP 通信。