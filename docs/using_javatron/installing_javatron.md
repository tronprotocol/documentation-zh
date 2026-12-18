# 部署 java-tron 节点

本文档将指导开发者如何在 `Linux` 或 `macOS` 操作系统上部署 TRON java-tron 节点。

java-tron 节点目前支持在 x86_64 和 arm64 架构上运行（arm64 架构的支持从 4.8.1 版本开始）。不同架构上，JDK 的支持情况：

- x86_64 架构上，目前仅支持 JDK 8（推荐 OpenJDK 8u514）
- arm64 架构上，目前仅支持 JDK 17（推荐 OpenJDK 17.0.21.1+2）。

## 硬件配置要求

运行 java-tron 节点所需的最小硬件配置如下：

* **CPU**: 8 核
* **内存**: 16 GB
* **SSD**: 3 TB
* **网络带宽**：100 Mbps

推荐的配置是：

* **CPU**: 16 核
* **内存**: 32 GB
* **SSD**: 3.5 TB+
* **网络带宽**：100 Mbps

对于作为**产块节点**的超级代表 (SR)，建议配置：

* **CPU**: 32 核
* **内存**: 64 GB
* **SSD**: 3.5 TB+
* **网络带宽**：100 Mbps


## 获取 java-tron 客户端

您可以在 [这里](https://github.com/tronprotocol/java-tron/releases) 直接下载官方提供的客户端，也可以自行通过编译源码来打包客户端。

### 编译 java-tron 前的先决条件 { #prerequisites-for-compiling-java-tron }

在编译 java-tron 之前，请确保您具备：

- 操作系统：`Linux` 或 `macOS`（不支持 `Windows`）。
- 已安装 Git 和根据您 CPU 架构安装的正确 JDK 版本。

步骤 1：验证 Git 是否安装

如果未安装 Git，请从 [https://git-scm.com/downloads](https://git-scm.com/downloads) 下载。

```bash
git --version
```

步骤 2：检查您的 CPU 架构并安装正确的 JDK

```bash
uname -m
```

- 如果您的架构是 `x86_64`（Intel/AMD 64 位）：
    - 安装 Java SE 8（JDK 8，推荐 OpenJDK 8u514）
    - 验证：

    ```bash
    java -version
    ```

    输出应显示以 `1.8` 开头的版本。

- 如果您的架构是 `arm64` 或 `aarch64`（Apple Silicon / ARM 服务器）：
    - 安装 Java SE 17（JDK 17，推荐 OpenJDK 17.0.21.1+2）
    - 验证：

    ```bash
    java -version
    ```

    输出应显示以 `17` 开头的版本。

### 编译 java-tron 源代码

1.  克隆仓库并切换到 `master` 分支：

    ```bash
    git clone https://github.com/tronprotocol/java-tron.git
    cd java-tron
    git checkout -t origin/master
    ```

2.  然后，运行以下命令来构建 java-tron：

    ```bash
    ./gradlew clean build -x test
    ```

    * 参数 `-x test` 表示跳过测试用例的执行。您可以移除此参数以在编译期间执行测试代码，但这将延长编译时间。
    * 如果构建因 `DependencyVerificationException` 失败，请使用 `--refresh-dependencies` 重试一次：

        ```bash
        ./gradlew clean build -x test --refresh-dependencies
        ```

        `--refresh-dependencies` 选项会刷新依赖项，但不会重新生成 `gradle/verification-metadata.xml`。如果依赖校验仍然失败，请勿仅为绕过校验而重新生成该元数据。请确认当前源码未被修改；如需进一步帮助，请联系 java-tron 维护者。

    * 编译完成后，`FullNode.jar` 文件将在 `java-tron/build/libs/` 目录中生成。

## 启动 java-tron 节点 { #starting-a-java-tron-node }

全节点作为 TRON 网络的入口，通过 HTTP 和 RPC API 提供完整接口。客户端可借助这些端点执行资产转账、部署智能合约并调用链上逻辑。全节点必须接入 TRON 网络，才能参与共识与交易处理。

### TRON 网络类型 { #network-types }

TRON 网络主要分为以下几类：

- **主网（Mainnet）**  
  承载真实价值（TRX、TRC-20 token 等）的公共区块链，由庞大的去中心化网络保障安全。

- **[Nile 测试网（Testnet）](https://nileex.io/)**  
  面向未来的测试网，新功能和治理提案会率先在此上线，供开发者体验，因此其代码版本通常领先于主网。

- **[Shasta 测试网](https://shasta.tronex.io/)**  
  与主网的特性和治理提案保持高度一致，网络参数及软件版本与主网同步，为开发者提供接近真实的最终测试环境。

- **私有网络**  
  由私人实体搭建的定制化 TRON 网络，用于测试、开发或特定业务场景。

启动全节点时，通过指定对应的配置文件即可选择网络：主网配置：[config.conf](https://github.com/tronprotocol/java-tron/blob/master/framework/src/main/resources/config.conf)；Nile 测试网配置：[config-nile.conf](https://github.com/tron-nile-testnet/nile-testnet/blob/master/framework/src/main/resources/config-nile.conf)

### 使用启动脚本 { #using-the-startup-scripts }

#### 使用 `start.sh` 启动和停止节点 { #starting-and-stopping-a-node-with-startsh }

请先确认 [JDK 版本要求](#prerequisites-for-compiling-java-tron)，将 [`start.sh`](https://github.com/tronprotocol/java-tron/blob/master/start.sh)、`FullNode.jar` 和 `config.conf` 放在同一目录下，然后在该目录中运行以下命令启动节点。如果脚本在节点目录中识别到匹配的进程，就会重启该节点。如果您之前手动启动了节点，请先将其停止，以免启动第二个实例。

```bash
bash start.sh --run
```

如需停止节点，请在同一目录中运行 `bash start.sh --stop`。

如需下载并启动主网节点，请运行 `bash start.sh --release --run`。脚本会将主网配置文件和适用于当前 CPU 架构的 JAR 文件下载到 `FullNode/` 目录，并在启动节点前验证 JAR 文件的 GPG 签名。有关运行环境要求和可用选项，请参阅[启动脚本使用指南](https://github.com/tronprotocol/java-tron/blob/master/shell.md)。

#### 使用 Docker 启动主网节点 { #starting-a-mainnet-node-with-docker }

请先确认已满足 [Docker 运行要求](https://github.com/tronprotocol/java-tron/blob/master/docker/docker.md#prerequisites)，然后在 java-tron 仓库根目录下运行以下命令。

```bash
bash docker/docker.sh --pull
bash docker/docker.sh --run
```

默认情况下，脚本将 HTTP 端口（`8090`）和 gRPC 端口（`50051`）绑定到宿主机的 `127.0.0.1`，并在宿主机的所有网络接口上通过 TCP 和 UDP 发布 P2P 端口 `18888`。有关配置选项，请参阅 [Docker 使用指南](https://github.com/tronprotocol/java-tron/blob/master/docker/docker.md)。

### 使用 `tcmalloc` 优化内存占用

在 Linux 上使用 `java -jar` 启动 java-tron 节点之前，请配置由 [gperftools](https://github.com/gperftools/gperftools) 提供的 `tcmalloc` 内存分配器，以帮助控制节点运行期间的内存占用。

!!! note
    此优化仅适用于 Linux。在 macOS 上直接运行 java-tron 时，无需配置 `tcmalloc`。

    4.8.1 及更高版本的 java-tron 官方 Docker 镜像已内置 `tcmalloc`，无需手动配置。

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

    对于其他受支持的 Linux 发行版，请使用该发行版的包管理器安装提供 `libtcmalloc.so.4` 的软件包。

2. **定位并预加载库**：

    库路径取决于 Linux 发行版和 CPU 架构。例如，基于 Debian 的 x86_64 系统通常将其安装在 `/usr/lib/x86_64-linux-gnu/` 目录下，而 ARM64 系统则使用 `/usr/lib/aarch64-linux-gnu/` 目录。请解析已安装库的路径，避免直接复制与特定架构绑定的路径：

    ```bash
    TCMALLOC_PATH="$(ldconfig -p | awk '$1 == "libtcmalloc.so.4" {print $NF; exit}')"

    if [ -z "$TCMALLOC_PATH" ]; then
        echo "libtcmalloc.so.4 was not found" >&2
        exit 1
    fi

    export LD_PRELOAD="$TCMALLOC_PATH"
    export TCMALLOC_RELEASE_RATE=10
    ```

    请在同一 Shell 中运行后续章节对应的 `java -jar` 启动命令，或将以上内容添加到节点启动脚本中的 Java 命令之前。

3. **验证是否已加载 `tcmalloc`**：

    启动 FullNode 后，检查进程的内存映射：

    ```bash
    FULLNODE_PID="$(pgrep -f 'FullNode.jar' | head -n 1)"
    grep tcmalloc "/proc/$FULLNODE_PID/maps"
    ```

    如果 `tcmalloc` 已生效，该命令将输出已加载的 `libtcmalloc` 库路径。

### 启动全节点连接主网 { #starting-a-fullnode-on-the-tron-main-network }

如果当前工作目录中不存在 `./config.conf`，以下命令将使用 JAR 中内置的 `config.conf` 启动主网 FullNode。如果存在 `./config.conf`，java-tron 会优先加载该文件。为避免歧义，可通过 `-c` 指定明确路径；完整的解析顺序请参阅[节点配置](configuration.md#configuration-files-and-precedence)。

```bash
nohup java -jar build/libs/FullNode.jar &
```

*   `nohup ... &`：在后台运行命令并忽略挂断信号。

> 对于生产环境部署或长期运行的主网节点，请参考下方 [主网 FullNode 部署的 JVM 参数优化](#mainnet-fullnode-jvm-tuning) 章节，以获取完整的 Java 启动命令。

使用以下命令查看全节点运行日志，可以看到区块同步进度，节点连接状态等信息：

```bash
tail -F ./logs/tron.log
```

使用 TRON 官方区块链浏览器 [TronScan](https://tronscan.org/#/) 查看主网交易、区块、账户、超级代表投票和治理指标等信息。

请参见后续章节，了解在 Nile 测试网和私有网络中部署全节点的详细说明。

#### 主网 FullNode 部署的 JVM 参数优化 { #mainnet-fullnode-jvm-tuning }

为了在连接主网时获得更高的效率和稳定性，请参考以下针对不同架构的完整Java程序启动命令：

##### x86_64（JDK 8）

```bash
nohup java -Xms9G -Xmx12G -XX:ReservedCodeCacheSize=256m \
             -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m \
             -XX:MaxDirectMemorySize=1G -XX:+PrintGCDetails \
             -XX:+PrintGCDateStamps  -Xloggc:gc.log \
             -XX:+UseConcMarkSweepGC -XX:NewRatio=3 \
             -XX:+CMSScavengeBeforeRemark -XX:+ParallelRefProcEnabled \
             -XX:+HeapDumpOnOutOfMemoryError \
             -XX:+UseCMSInitiatingOccupancyOnly  -XX:CMSInitiatingOccupancyFraction=70 \
             -jar build/libs/FullNode.jar -c framework/src/main/resources/config.conf &
```

##### arm64（JDK 17）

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

#### Java 启动参数解释

**通用内存参数：**

*   `-Xms` / `-Xmx`：设置 JVM 堆的初始值和最大值。
    * 对于最低硬件要求（16 GB RAM 的服务器）：建议 JDK 8 使用 `-Xms9G -Xmx12G`；JDK 17 使用 `-Xmx9G`。
    * 对于 RAM ≥32 GB 的服务器，建议将最大堆值（`-Xmx`）设置为总 RAM 的 40%，最小堆值设置为 `-Xms9G`。
*   `-XX:MetaspaceSize`：设置触发垃圾回收的元空间初始阈值。
*   `-XX:MaxMetaspaceSize`：设置元空间的最大值。
*   `-XX:MaxDirectMemorySize`：限制 NIO Direct Byte Buffers 使用的内存。
*   `-XX:ReservedCodeCacheSize`：设置 JIT 代码缓存的最大值。
*   `-XX:+UseCodeCacheFlushing`：允许 JVM 在代码缓存满时刷新它。
*   `-XX:+HeapDumpOnOutOfMemoryError`：如果发生 OutOfMemoryError，则将堆内存转储到文件。

**JDK 8（CMS GC）特有参数：**

*   `-XX:+UseConcMarkSweepGC`：启用并发标记清除（CMS）垃圾收集器。
*   `-XX:NewRatio=3`：设置老年代与新生代的比例为 3:1。
*   `-XX:+CMSScavengeBeforeRemark`：在 CMS 重新标记阶段之前触发一次 Minor GC，以减少暂停时间。
*   `-XX:+ParallelRefProcEnabled`：启用并行引用处理，以减少暂停时间。
*   `-XX:+UseCMSInitiatingOccupancyOnly` 和 `-XX:CMSInitiatingOccupancyFraction=70`：强制 CMS 在老年代使用率达到 70% 时开始回收。
*   `-XX:+PrintGCDetails`、`-XX:+PrintGCDateStamps`、`-Xloggc:gc.log`：传统的 GC 日志记录设置。

**JDK 17（ZGC）特有参数：**

*   `-XX:+UseZGC`：启用 ZGC，一种可扩展的低延迟垃圾收集器。
*   `-Xlog:gc...`：统一的 JVM 日志记录配置。示例配置了带有文件轮换（10 个文件，每个 100MB）的 GC 日志。

### 启动全节点连接 Nile 测试网 { #starting-a-fullnode-on-the-nile-test-network }

使用 `-c` 参数将节点指向对应网络的配置文件。由于 Nile 测试网可能包含主网尚未发布的新功能，**强烈建议**按照 [Nile 测试网源码编译指南](https://github.com/tron-nile-testnet/nile-testnet/blob/master/README.md#building-the-source-code) 编译源码。

```bash
nohup java -jar build/libs/FullNode.jar -c framework/src/main/resources/config-nile.conf &
```

Nile 相关资源：区块浏览器、水龙头、钱包、开发者文档及网络统计信息，请访问 [nileex.io](https://nileex.io/)。

### 接入 Shasta 测试网

Shasta 不接受公共节点连接同步区块，仅可通过 TronGrid 端点以 API 方式访问；详情见 [TronGrid 服务](https://developers.tron.network/docs/trongrid)。
Shasta 相关资源（浏览器、水龙头、钱包、开发者文档及网络统计）请访问 [shasta.tronex.io](https://shasta.tronex.io/)。

### 启动全节点连接私有网络

如需为测试或开发搭建私有网络，请遵循 [私有网络指南](private_network.md)。

### 启动固化节点 (SolidityNode)

固化节点仅从受信任的全节点同步固化区块。受信任全节点通过配置文件进行配置，端口号为全节点的 grpc 服务端口。

```properties
node {
  # trust node for solidity node
  # trustNode = "ip:port"
  trustNode = "127.0.0.1:50051"
  ...
}
```

从 4.8.1 版本开始，不再提供单独的 `SolidityNode.jar`。请通过向 `FullNode.jar` 传入 `--solidity` 参数来启动 SolidityNode，并根据本文开头所述的系统架构及对应 JDK 选择启动命令。

#### x86_64（JDK 8）

```bash
java -Xmx24G -XX:+UseConcMarkSweepGC \
    -jar build/libs/FullNode.jar --solidity \
    -c framework/src/main/resources/config.conf
```

#### arm64（JDK 17）

```bash
java -Xmx9G -XX:+UseZGC \
    -Xlog:gc,gc+heap:file=gc.log:time,tags,level:filecount=10,filesize=100M \
    -jar build/libs/FullNode.jar --solidity \
    -c framework/src/main/resources/config.conf
```

`-XX:+UseConcMarkSweepGC` 是 JDK 8 参数，在 JDK 17 中不可用。

#### 配置条件停机 { #configuring-conditional-shutdown }

固化节点支持与全节点相同的 `node.shutdown` 条件。节点持久化目标区块后，会在收到下一个区块时停机。全节点（FullNode）在即将停机时可能对交易广播请求返回 `SERVER_BUSY`。

请在 `BlockTime`、`BlockHeight` 和 `BlockCount` 中仅配置一项。例如：

```properties
node.shutdown = {
  # 启动时头块时间戳之后的第一个 08:59:54 UTC
  BlockTime = "54 59 08 * * ?"

  # 或者仅配置以下参数之一：
  # BlockHeight = 33350800
  # BlockCount = 12
}
```

| 参数 | 说明 |
|---|---|
| `BlockTime` | 使用 UTC 时间的 Quartz cron 表达式。节点启动时，以当前头块的时间戳为基准，计算此后第一个符合表达式的时刻，并将时间戳大于或等于该时刻的第一个区块作为目标区块。 |
| `BlockHeight` | 节点关闭时对应的目标持久化区块高度。请使用不低于节点当前头块高度的正数。负数按未配置处理。正数低于当前头块高度时，节点会启动失败。`0` 可以被接受，但通常不会形成有效的停机目标；如果当前头块高度也是 `0` 且未启用 `--p2p-disable`，节点会立即退出。请勿将 `0` 用作停机高度。 |
| `BlockCount` | 从节点启动开始，再同步多少个区块后关闭。请使用大于 `0` 的值。值为 `0` 时节点会启动失败，负数按未配置处理。 |

如果同时启用了多个停机条件，或者 `BlockTime` 无效，参数初始化会失败，节点不会启动。

### 启动出块节点 { #starting-a-block-production-node }

在上述全节点启动命令中添加 `--witness` 参数，`FullNode` 将作为**出块节点** (SR Node) 运行。出块节点除了支持全节点的所有功能外，还支持区块生产和交易打包。

**重要提示**:

* 请确保您拥有一个超级代表 (SR) 账户并获得了足够的投票。如果您获得了前 27 名的投票，您需要启动一个 SR 节点来参与区块生产。
    * 当节点账户尚未入选前 27 名 SR 时，使用 `--witness` 参数启动的节点仍会作为普通全节点运行。一旦该账户在维护阶段入选前 27 名 SR，节点就可以从接下来的 epoch 开始，在分配给它的出块时隙中出块。
* 在生产环境中，请将 SR 授权的出块签名私钥保存在[加密的 keystore 文件](#keystore-password)中，并在启动时输入密码。

通过 `localwitness` 或 `-p`（`--private-key`）提供明文私钥的方式均已弃用。以出块模式（`-w` 或 `--witness`）启动节点时，如果使用其中任一方式，节点会在日志中记录警告。

如果提供的私钥不是有效的 32 字节 secp256k1 私钥，节点将启动失败。以下示例展示了旧版 `localwitness` 的配置格式，其中的私钥仅显示首尾几位。

```json
localwitness = [
    650950B1...295BD812
]
```

!!! warning "保护好 SR 私钥"
    `localwitness` 列表以明文形式存储 SR 账户私钥，任何能读取该文件的人都可以接管你的 SR 产块权限，因此务必妥善保护：

    - 限制文件权限，仅允许节点属主读取配置文件：`chmod 600 config.conf`（若使用 keystore 文件，请对其执行相同操作）。
    - 切勿将含有真实私钥的配置文件提交到 Git——即使之后删除，私钥仍会保留在提交历史中。请将含密钥的文件放在仓库目录之外，并加入 `.gitignore`。

对于运行在高性能服务器（例如，≥ 64GB 内存）上的 SR 节点，强烈建议使用以下优化的 Java 启动命令。这些配置有助于提高出块的稳定性和效率。请选择适合您所在平台的命令。

如果使用加密的 keystore 文件，请先启动 `tmux` 或 `screen` 会话，在会话中以前台方式运行命令，并按提示输入密码。

#### 选项 1：JDK 8（x86_64 架构）

```bash
java -Xms9G -Xmx24G -XX:ReservedCodeCacheSize=256m \
    -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m \
    -XX:MaxDirectMemorySize=1G -XX:+PrintGCDetails \
    -XX:+PrintGCDateStamps  -Xloggc:gc.log \
    -XX:+UseConcMarkSweepGC -XX:NewRatio=3 \
    -XX:+CMSScavengeBeforeRemark -XX:+ParallelRefProcEnabled \
    -XX:+HeapDumpOnOutOfMemoryError \
    -XX:+UseCMSInitiatingOccupancyOnly  -XX:CMSInitiatingOccupancyFraction=70 \
    -jar build/libs/FullNode.jar --witness -c framework/src/main/resources/config.conf
```

#### 选项 2：JDK 17（arm64 架构）

```bash
java -Xms9G -Xmx24G -XX:+UseZGC \
    -Xlog:gc,gc+heap:file=gc.log:time,tags,level:filecount=10,filesize=100M \
    -XX:ReservedCodeCacheSize=256m \
    -XX:+UseCodeCacheFlushing \
    -XX:MetaspaceSize=256m \
    -XX:MaxMetaspaceSize=512m \
    -XX:MaxDirectMemorySize=1g \
    -XX:+HeapDumpOnOutOfMemoryError \
    -jar build/libs/FullNode.jar --witness -c framework/src/main/resources/config.conf
```

### 主从模式的出块全节点 { #master-slave-mode-for-block-production-fullnodes }

为了提高出块全节点的可靠性，可以部署多个相同账户的出块全节点，形成主从模式。当一个具有出块权限的账户部署大于等于两个节点时（推荐数量：2个，主节点及从节点各1个），需要完善各节点配置文件中的`node.backup`。`node.backup`的配置项说明如下：

```ini
node.backup {
  # udp listen port, each member should have the same configuration
  port = 10001

  # my priority, each member should use different priority
  priority = 8

  # time interval to send keepAlive message, each member should have the same configuration unit: ms
  keepAliveInterval = 3000

  # 对端节点的 IP 地址或域名列表，不能包含本机
  members = [
    # "ip-or-domain",
    # "ip-or-domain"
  ]
}
```

`members` 中的每个条目可以是域名、IPv4 地址或 IPv6 地址。成员条目中不能包含端口，所有成员统一使用 `node.backup.port` 单独配置的 UDP 端口。与对等节点连接列表中的 IPv6 地址不同，`node.backup.members` 中的 IPv6 地址不使用方括号，并且不能包含前导或尾随空白字符。

java-tron 在启动时会逐项校验备份成员，并将域名解析为 IP 地址。如果任一成员无法解析，参数初始化将失败，节点不会启动。节点启动后，`members` 中的域名会每 60 秒重新解析一次，以便 DNS 地址变更生效。如果刷新失败，java-tron 将继续使用之前解析得到的 IP 地址。

比如，某个具有出块权限的账户部署了2个节点，两个节点的ip分别为192.168.0.100，192.168.0.101，那么他们的`node.backup`配置需如下所示：

* ip为192.168.0.100的配置
  
```ini
node.backup {
  port = 10001
  priority = 8
  keepAliveInterval = 3000
  members = [
    "192.168.0.101"
  ]
}
```

* ip为192.168.0.101的配置

```ini
node.backup {
  port = 10001
  priority = 7
  keepAliveInterval = 3000
  members = [
    "192.168.0.100"
  ]
}
```

**注意**：

* 节点只有同步到最新状态时才会启动备份服务，最新状态的定义为：（节点的系统时间 - 最新同步成功的区块时间） < 区块生产间隔（每个slot的时间，当前为3s）
* 当一个priority高的节点出现故障失去主节点的身份，别的从节点竞争获得主节点的位置，在该priority高的节点恢复正常、重新具备出块的条件时，其不会自动获得主节点的身份，需要等到当前的主节点发生故障之后才能重新竞争获得。
* 主从切换需要的时间：当主节点发生故障，从节点切换为主节点的时间最少需要2*keepAliveTimeout，其中keepAliveTimeout=keepAliveInterval * 6。需要2个keepAliveTimeout是因为从节点切换为主节点中间需要经过预备状态(INIT)的过渡，即从节点(SLAVER) -> 预备节点(INIT) -> 主节点(MASTER)。

!!! warning "限制主从通信 UDP 端口的访问"
    如果您部署了一个主节点和一个从节点，请检查**两个节点**上的防火墙规则，确保用于传输 keep-alive 消息的主从通信 UDP 端口（`node.backup.port`，默认为 **10001**，或您自定义的端口）仅允许这两个节点通过该端口相互通信。

    keep-alive 消息缺少身份认证，且 UDP 源 IP 地址可以被伪造。请确保该端口无法从公网访问，以降低伪造的 keep-alive 消息干扰出块的风险。

## 优化与注意事项

### 加快节点数据同步

对于主网和 Nile 测试网，新节点启动后需要同步的数据量较大，将花费较长时间。您可以使用 [数据快照](backup_restore.md#data-snapshot-usage-steps) 来加快节点同步速度。

操作步骤如下：

1. 下载最新的数据快照。
2. 将其解压至 `tron` 项目的 `output-directory` 目录下。
3. 启动节点，节点将在数据快照的基础上继续同步。

### 使用 Keystore + 密码指定超级代表账户私钥 { #keystore-password }

为了避免以明文方式在配置文件中指定私钥，您可以选择使用 `keystore` 文件和密码的方式。

1. **配置步骤**:
    * 注释掉节点配置文件中的 `localwitness` 配置项。
    * 取消 `localwitnesskeystore` 配置项的注释，并填入 `keystore` 文件的路径。
    * 注意，`keystore` 文件需要放置在启动命令执行的当前目录或其子目录下。
        * 例如，如果当前目录是 `A`，`keystore` 文件的路径是 `A/B/localwitnesskeystore.json`，则配置应为：

        ```json
        localwitnesskeystore = ["B/localwitnesskeystore.json"]
        ```

    * 对于已有的 SR，keystore 必须加密当前在链上获准出块地址所对应的私钥。默认情况下，这是 SR 账户地址；如果已通过 SR 的 witness permission 将出块权限分配给其他地址，则应使用该授权地址对应的私钥。使用 Toolkit 的 [`keystore import`](toolkit.md#import-a-private-key) 从现有私钥创建加密 keystore：

        ```bash
        # 将当前获准用于区块签名的私钥加密到 keystore 中
        java -jar build/libs/Toolkit.jar keystore import
        ```

        如果获准用于区块签名的地址与 SR 账户地址不同，还需将 `localWitnessAccountAddress` 设置为 SR 账户的 Base58Check 地址：

        ```properties
        localWitnessAccountAddress = "SR_ACCOUNT_BASE58CHECK_ADDRESS"
        localwitnesskeystore = ["B/localwitnesskeystore.json"]
        ```

        请将地址占位符替换为 SR 账户地址，并将 keystore 路径调整为存储获准用于区块签名的私钥的文件路径。如果省略 `localWitnessAccountAddress`，java-tron 会将签名私钥派生的地址用作见证人账户地址。当该地址与 SR 账户地址不同时，节点将无法为该 SR 出块。

        迁移已有 SR 时，不要仅使用 `keystore new`：该命令会生成随机密钥，除非先将其派生地址配置为 SR 的 witness permission，否则该密钥无法为该 SR 出块。对于新的 SR 身份，或在有计划地轮换 witness permission 时，可以使用 [`keystore new`](toolkit.md#generate-a-keystore) 或 `wallet-cli` 的 `registerwallet` 命令生成新密钥，但必须在启动出块前完成相应的链上注册或权限更新。

        请使用上述 Toolkit 命令管理 keystore。FullNode 不再支持 `--keystore-factory`，也不再单独提供 `KeystoreFactory.jar`。

1. **启动出块节点**:

    * **不使用 `nohup` 命令，人机交互的方式启动节点（推荐）**
        * **注意事项**: 此方式在启动节点时需要人机交互输入密码。建议使用会话保持工具，例如 `screen` 或 `tmux`。

        在 x86_64（JDK 8）环境中：

        ```bash
        java -Xmx24G -XX:+UseConcMarkSweepGC \
            -jar build/libs/FullNode.jar --witness \
            -c framework/src/main/resources/config.conf
        ```

        在 arm64（JDK 17）环境中：

        ```bash
        java -Xmx24G -XX:+UseZGC \
            -Xlog:gc,gc+heap:file=gc.log:time,tags,level:filecount=10,filesize=100M \
            -jar build/libs/FullNode.jar --witness \
            -c framework/src/main/resources/config.conf
        ```

        * 在节点启动过程中，系统会提示您输入密码。正确输入密码后，节点将完成启动。

    * **使用 `nohup` 命令，直接在命令行中通过 `--password` 传入密码**

        在 x86_64（JDK 8）环境中：

        ```bash
        nohup java -Xmx24G -XX:+UseConcMarkSweepGC \
            -jar build/libs/FullNode.jar --witness \
            -c framework/src/main/resources/config.conf \
            --password "密码" > start.log 2>&1 &
        ```

        在 arm64（JDK 17）环境中：

        ```bash
        nohup java -Xmx24G -XX:+UseZGC \
            -Xlog:gc,gc+heap:file=gc.log:time,tags,level:filecount=10,filesize=100M \
            -jar build/libs/FullNode.jar --witness \
            -c framework/src/main/resources/config.conf \
            --password "密码" > start.log 2>&1 &
        ```
