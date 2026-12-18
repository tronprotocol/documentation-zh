# 事件订阅

TRON 提供了强大的事件订阅机制，使开发者能够实时捕获链上关键事件，例如交易状态、合约调用和区块生成，从而构建功能丰富的去中心化应用（DApps）。

TRON 支持两种事件订阅方式，开发者可根据不同的使用场景进行选择：

* [本地事件插件订阅](#local-event-plugin-subscription-recommended)
* [内置消息队列（ZeroMQ）订阅](#built-in-message-queue-subscription-zeromq)

## 本地事件插件订阅（推荐） { #local-event-plugin-subscription-recommended }

该方式基于可扩展的插件架构，可将链上事件实时或批量持久化到外部系统，如 **MongoDB** 数据库或 **Kafka** 消息队列。此方案专为对事件可靠性、持久化和数据分析有较高要求的生产环境而设计。

这种方式有如下优势：

- **多样化的插件支持：** 目前支持 Kafka 和 MongoDB。
- **丰富的数据类型：** 可订阅区块、交易、智能合约事件及日志。
- **支持复杂过滤：** 可根据特定条件过滤事件。
- **历史事件回溯：** V2.0 框架支持从指定区块高度开始同步历史事件。
- **生产级可靠性：** 推荐用于需要数据完整性和可靠性的场景。

!!! note "版本兼容性"

    从 java-tron v4.8.2 起，事件插件必须声明 `Plugin-Version` 为 **3.0.0 或更高版本**。较旧的事件插件构建（例如 2.2.0）会在节点启动时被拒绝，因为它们依赖的库已不再随 java-tron 打包。如果配置了不兼容的插件，节点会在事件订阅初始化阶段失败，而不是静默丢弃事件消息。


### 事件服务框架

Java-tron 当前支持两个事件服务框架版本：`V1.0` 和 `V2.0`。

- **V1.0：** 仅支持新区块产生时的实时事件推送。
- **V2.0：** **推荐使用**，新增了历史事件回溯功能，支持从指定区块高度开始同步历史事件。

详细对比与选择建议请参考：[事件服务框架 V2.0 介绍](https://medium.com/tronnetwork/event-service-framework-v2-0-0622f2f07249)。

**事件服务工作流程：**

1.  **事件采集：** TRON 节点从链上区块中获取事件信息。
2.  **事件入队：** 将事件封装并写入事件缓存队列。
3.  **插件消费：** 事件插件异步消费队列数据。
4.  **事件推送：** 插件将数据推送到目标系统（例如 Kafka 或 MongoDB）。
5.  **业务处理：** 外部业务应用持续消费这些事件数据。


#### 如何迁移至新版事件服务（V2.0）

新版 `V2.0` 事件服务框架引入了历史事件回溯功能，并对事件推送机制进行了全面优化。以下是迁移至 `V2.0` 的操作步骤。

**迁移前评估**

在迁移之前，请考虑以下因素：

- 内部交易日志支持： `V2.0` 暂不支持内部交易日志（`internalTransactionList` 字段为 `null`，而非空数组）。如果您的业务依赖此字段，请继续使用 `V1.0`。
- 插件版本： 请使用 `3.0.0` 或更高版本的事件插件。java-tron v4.8.2 会在启动时拒绝更旧的插件包。

**迁移操作步骤**

##### 步骤 1：获取新版事件插件

你可以从 GitHub 获取源码并自行构建，或直接下载官方发布的版本。

* 通过源码构建

```bash
git clone git@github.com:tronprotocol/event-plugin.git
cd event-plugin
git checkout master
./gradlew build
```

构建完成后，生成的 `.zip` 文件即为插件包。

* 直接下载官方发布版本

访问 [event-plugin Releases 页面](https://github.com/tronprotocol/event-plugin/releases) 下载最新插件包。

##### 步骤 2：修改 FullNode 配置

在 `config.conf` 文件中，将事件服务版本修改为使用`V2.0`，值为 1 。

```properties
event.subscribe.enable = true
event.subscribe.version = 1 # 1 表示 V2.0，0 表示 V1.0
```

##### 步骤 3：配置事件插件

新版插件的配置方式与旧版基本一致，你可以参考如下文档进行部署：

- [事件插件部署(MongoDB)](#use-mongodb)
- [事件插件部署(Kafka)](#use-kafka)

##### 步骤 4（可选）：配置历史事件同步起点

如果你需要从指定区块高度开始同步历史事件，请在配置文件中加入以下配置。

```properties
event.subscribe.startSyncBlockNum = <block_height>
```

##### 步骤 5：启动 FullNode 和插件

完成上述配置后，正常启动 `FullNode` 即可。`event.subscribe.enable = true` 会从配置文件启用事件订阅。

```bash
java -jar build/libs/FullNode.jar -c framework/src/main/resources/config.conf
```

### Kafka 事件订阅插件部署与使用指南 { #use-kafka }

本指南旨在帮助开发者高效搭建并运行 TRON Kafka 事件订阅插件，用以监听 TRON 链上事件。我们将从环境准备讲起，一步步带您完成部署、配置和最终验证。主要步骤包括：

- [检查系统配置](#kafka-system-requirements)
- [编译事件插件](#compiling-the-kafka-event-plugin)
- [部署并运行 Kafka](#deploying-and-running-kafka)
- [配置事件订阅规则](#configuring-event-subscription-rules)
- [创建 Kafka 订阅 Topic](#creating-the-kafka-subscription-topic)
- [启动事件订阅节点](#start-the-node)

#### 推荐系统配置 { #kafka-system-requirements }

为确保 TRON 节点和事件订阅服务的稳定运行，建议采用以下系统配置：

*   **CPU**：16 核或更高
*   **RAM**：32 GB 或更高
*   **SSD**：2.5 TB 或更大存储空间
*   **操作系统**：Linux 或 macOS

#### 编译 Kafka 事件订阅插件 { #compiling-the-kafka-event-plugin }

首先，您需要从 GitHub 仓库克隆 `event-plugin` 项目，并进行编译以生成插件的 `.zip` 文件。请按照以下步骤操作：

```bash
git clone https://github.com/tronprotocol/event-plugin.git
cd event-plugin
./gradlew build
```

编译成功后，您将在 `event-plugin/build/plugins/` 目录下找到生成的 `.zip` 插件文件，例如 `plugin-kafka-*.zip`。java-tron v4.8.2 及以后，请选择 `Plugin-Version` 为 `3.0.0` 或更高版本的插件包。

#### 部署并运行 Kafka { #deploying-and-running-kafka }

##### 步骤 1：安装 Kafka

在 Linux 环境下，请按照以下步骤安装 Kafka：

```bash
cd /usr/local
wget https://archive.apache.org/dist/kafka/2.8.0/kafka_2.13-2.8.0.tgz
tar -xzf kafka_2.13-2.8.0.tgz
```

##### 步骤 2：运行 Kafka

在 Linux 环境下，请按照以下步骤启动 ZooKeeper 服务和 Kafka Broker 服务：

```bash
cd /usr/local/kafka_2.13-2.8.0
# 启动 ZooKeeper 服务
bin/zookeeper-server-start.sh config/zookeeper.properties &
# 启动 Kafka Broker 服务
bin/kafka-server-start.sh config/server.properties &
```

#### 配置事件订阅 { #configuring-event-subscription-rules }

为了支持 Kafka 事件订阅，您需要修改 Fullnode 节点的配置文件 (`config.conf`)，配置 `event.subscribe` 配置项。

```properties
event.subscribe = {
  enable = true
  version = 1
  startSyncBlockNum = 0

  native = {
    useNativeQueue = false
  }

  path = ""
  server = ""
  dbconfig = ""
  contractParse = true
  topics = []
  filter = {}
}
```

**字段解析**：

*   `version`：事件服务框架版本。`1` 表示使用 V2.0 版本，`0` 表示使用 V1.0 版本。若未配置，默认使用 V1.0。
*   `enable`：事件订阅的全局开关。如果为 `false`，则事件订阅被禁用，插件路径、topics 和 filter 配置都不会生效，除非同时指定了兼容保留的 `--es` 命令行参数。
*   `startSyncBlockNum`：V2.0 版本新增功能，支持从本地历史区块处理并推送事件，满足历史数据订阅需求。
    *   当 `startSyncBlockNum <= 0` 时，表示关闭历史事件同步功能；
    *   当 `startSyncBlockNum > 0` 时，表示开启该功能，并从指定区块高度开始同步历史事件。**注意**：启用该功能时建议使用最新版本的事件插件。
*   `native.useNativeQueue`：是否使用内置消息队列（ZeroMQ）订阅事件。如果需要支持 Kafka 事件订阅，请确保此字段为 `false`，否则 Kafka 事件订阅将无法生效。
*   `path`：你实际构建或下载的插件 ZIP 文件的本地绝对路径，例如 `plugin-kafka-3.0.0.zip`。java-tron v4.8.2 及以后，插件包必须声明 `Plugin-Version` 为 `3.0.0` 或更高版本。请确保路径正确，否则无法加载。
*   `server`：Kafka 服务器地址，使用 `ip:port` 的格式。Kafka 默认端口号是 `9092`，请确保端口号正确，并确保 Kafka 服务可访问。
*   `dbconfig`：此配置项仅针对 MongoDB 插件，对于 Kafka 插件请忽略。
*   `contractParse`：控制是否对合约日志进行 ABI 解码。设为 `true`（默认值）时，匹配合约 ABI 中非匿名事件定义的日志会被解码为 `contractevent` 合约事件；未匹配的日志保留原始数据，作为 `contractlog` 合约日志处理。设为 `false` 时，跳过 ABI 解码，所有日志均作为原始 `contractlog` 合约日志处理。相同规则也适用于 `solidityevent` 和 `soliditylog`。实际推送需要启用相应订阅。
*   `topics`：配置订阅的事件，详情请参看接下来的[事件类型](#event-types)章节。
*   `filter`：过滤参数，详情请参看[事件过滤](#event-filtering)章节。


#### 事件类型 { #event-types }

TRON 事件订阅支持 `block`、`transaction`、`contractevent`、`contractlog`、`solidity`、`solidityevent`、`soliditylog` 7 种类型的事件订阅。开发者需要根据业务需求进行配置，**建议只订阅 1-2 种事件类型，订阅过多类型可能导致性能下降。**

当发生主链切换（chain reorganization / reorg），导致此前推送过的区块被回滚时，节点会将已回滚的实时 `block`、`transaction`、`contractevent` 和 `contractlog` 事件重新推送，并标记为 `removed=true`；随后以 `removed=false` 正常推送新主链分支上的事件。下游消费者应将 `removed=true` 的事件消息视为回滚信号，对同一 block / transaction / log 之前已消费的事件进行撤销或标记。固化类事件（`solidified=true`、`solidityevent` 和 `soliditylog`）只表示已固化的数据；被回滚的合约事件和日志不会被缓存进 solidity 事件/日志队列。

##### 1. 交易事件 { #transaction-event }

用于订阅交易相关的事件信息。

配置示例：

```properties
event.subscribe.topics = [
  {
    triggerName = "transaction"
    enable = false
    topic = "transaction"
    solidified = false
    ethCompatible = false
  }
]
```

参数说明：

- `triggerName`: 事件类型标识，交易事件固定为 `"transaction"`。
- `enable`: 是否订阅此类型的事件。
- `topic`: 接收此类型事件的 Kafka 主题名称或 MongoDB 集合名称。该参数值需与 MongoDB 或 Kafka 的配置保持一致。
- `solidified`: 如果设为 `true`，则仅推送已固化区块中的交易事件。
- `ethCompatible`: 如果设为 `true`，将包含 ETH 兼容字段（如 `transactionIndex`, `logList`）。

交易事件中包含的主要字段：

- `transactionId`: 交易哈希。
- `blockNumber`: 区块高度。
- `energyUsageTotal`: 交易消耗的能量（Energy）总量。
- `energyFee`: 为支付能量费用而燃烧的 TRX 数量（以 `sun` 为单位）。
- `energyUnitPrice`: 区块时间戳对应的能量单价（以 `sun` 为单位）。仅当 `ethCompatible = true` 且能获取区块内所有交易的执行结果时才填充此字段，默认值为 `0`。
- `removed`: 如果该交易事件因主链切换而被回滚，则为 `true`；否则为 `false`。

更多字段请参考 [TransactionLogTrigger](https://github.com/tronprotocol/java-tron/blob/develop/common/src/main/java/org/tron/common/logsfilter/trigger/TransactionLogTrigger.java)。

##### 2. 区块事件 { #block-event }

用于订阅区块生成信息。

配置示例：

```properties
event.subscribe.topics = [
  {
    triggerName = "block"
    enable = false
    topic = "block"
    solidified = false
  }
]
```

区块事件中包含的主要字段：

- `blockHash`: 区块哈希。
- `blockNumber`: 区块高度。
- `transactionSize`: 区块中包含的交易数量。
- `latestSolidifiedBlockNumber`: 最新的固化块的高度
- `transactionList`: 交易哈希列表
- `removed`: 如果该区块事件因主链切换而被回滚，则为 `true`；否则为 `false`。

更多字段请参考 [BlockLogTrigger](https://github.com/tronprotocol/java-tron/blob/develop/common/src/main/java/org/tron/common/logsfilter/trigger/BlockLogTrigger.java)。

##### 3. 合约事件与日志 { #contract-event-and-log }

用于订阅智能合约事件和日志。

配置示例：

```properties
event.subscribe.topics = [
  {
    triggerName = "contractevent"
    enable = false
    topic = "contractevent"
  },
  {
    triggerName = "contractlog"
    enable = false
    topic = "contractlog"
  },
  {
    triggerName = "solidityevent"
    enable = false
    topic = "solidityevent"
  },
  {
    triggerName = "soliditylog"
    enable = false
    topic = "soliditylog"
  }
]
```

- `contractevent`: 订阅在启用 `contractParse` 时根据合约 ABI 解码得到的合约事件。
- `contractlog`: 订阅原始合约日志。默认配置下，不包含通过 ABI 解码得到的合约事件所对应的原始日志，除非启用 `redundancy`。
- `solidityevent`: 与 `contractevent` 对应，仅推送固化区块中的事件。
- `soliditylog`: 与 `contractlog` 对应，仅推送固化区块中的日志，解码和冗余推送规则相同。

启用 `contractParse` 后，解码器会跳过超出以下限制的 ABI 或单个事件定义。

- **每个 ABI**：最多包含 1,024 个条目，其中非匿名事件最多 512 个。
- **每个事件定义**：最多包含 64 个输入参数。事件名、参数名和参数类型各自不得超过 256 个 UTF-16 代码单元。

如需接收未匹配任何事件定义的原始日志，请订阅 `contractlog` 或 `soliditylog`。

合约事件中包含的主要字段：

- `transactionId`: 交易哈希。
- `contractAddress`: 合约地址。
- `blockNumber`: 合约事件所在的区块高度。
- `removed`: 如果该合约事件/日志因主链切换而被回滚，则为 `true`；否则为 `false`。`solidityevent` 和 `soliditylog` 不会推送回滚条目，因为它们只在数据固化后才发出。

更多字段请参考 [ContractEventTrigger](https://github.com/tronprotocol/java-tron/blob/develop/common/src/main/java/org/tron/common/logsfilter/trigger/ContractEventTrigger.java) 和  [ContractLogTrigger](https://github.com/tronprotocol/java-tron/blob/develop/common/src/main/java/org/tron/common/logsfilter/trigger/ContractLogTrigger.java)。

###### 事件过滤 { #event-filtering }

`合约事件`与`合约日志事件`订阅支持通过 `filter` 字段对事件进行过滤，可以指定区块范围 (`fromblock` - `toblock`)、特定合约地址 (`contractAddress`) 或特定合约主题 (`contractTopic`)，为开发者提供更高效、更精准的事件订阅服务。

```hocon
filter = {
  fromblock = "" // 查询范围的起始区块号，可以是空字符串、"earliest" 或指定的区块号。
  toblock = "" // 查询范围的结束区块号，可以是空字符串、"latest" 或指定的区块号。
  contractAddress = [
    "" // 您希望订阅的合约地址。如果设置为空字符串，将接收所有合约地址的日志/事件。
  ]

  contractTopic = [
    "" // 您希望订阅的合约主题。如果设置为空字符串，将接收所有合约主题的日志/事件。
  ]
}
```



##### 4. 固化块通知事件 { #solidified-block-notification-event }

用于实时获取最新固化块高度，适用于需要同步最新固化状态的场景。

配置示例：

```properties
event.subscribe.topics = [
  {
    triggerName = "solidity"
    enable = true
    topic = "solidity"
  }
]
```

固化块通知事件中包含的主要字段：

- `latestSolidifiedBlockNumber`: 最新固化块高度。
- `timeStamp`: 区块时间戳。

更多字段请参考 [SolidityTrigger](https://github.com/tronprotocol/java-tron/blob/develop/common/src/main/java/org/tron/common/logsfilter/trigger/SolidityTrigger.java)。



#### 创建 Kafka 订阅 Topic { #creating-the-kafka-subscription-topic }

Kafka 订阅 Topic 的名称必须与 `event.subscribe` 配置中 `topics` 字段的 `topic` 配置项一致。例如，如果开发者需要订阅 `block` 事件，并在 `triggerName = "block"` 的配置项中设置 `topic = "block"`，则需要在 Kafka 中创建名为 `"block"` 的 Topic，用于接收区块事件。

在 Linux 环境下，创建 Kafka Topic 的命令如下：

```bash
bin/kafka-topics.sh --create --topic block --bootstrap-server localhost:9092
```

#### 启动事件订阅节点 { #start-the-node }

完成上述配置后，正常启动 Fullnode 节点即可。`event.subscribe.enable = true` 会启用事件订阅功能。兼容保留的 `--es` 参数仍映射到同一开关，但推荐使用配置文件字段。

```bash
java -jar build/libs/FullNode.jar -c framework/src/main/resources/config.conf
```

##### 验证插件加载

您可以通过查看 Fullnode 日志来验证 Kafka 事件插件是否成功加载：

```bash
grep -i eventplugin logs/tron.log
```

如果日志中出现类似以下字样，则表明事件订阅插件已成功加载：

```text
[o.t.c.l.EventPluginLoader] 'your plugin path/plugin-kafka-*.zip' loaded
```

##### 验证事件订阅

在启动 FullNode 前，请在 `event.subscribe.topics` 中找到 `triggerName = "block"` 的配置项，并设置 `enable = true` 和 `topic = "block"`。上面的区块事件配置示例默认关闭了该订阅。

执行 `kafka-console-consumer.sh` 脚本，获取 Kafka 中 Topic 为 `"block"` 的消息，以验证事件订阅是否成功。

在 Linux 环境下，命令如下：

```bash
bin/kafka-console-consumer.sh --topic block --from-beginning --bootstrap-server localhost:9092
```

如果控制台出现类似以下 JSON 格式的输出，则表明事件订阅成功：

```json
{
	"timeStamp": 1539973125000,
	"triggerName": "blockTrigger",
	"blockNumber": 3341315,
	"blockHash": "000000000032fc03440362c3d42eb05e79e8a1aef77fe31c7879d23a750f2a31",
	"transactionSize": 16,
	"latestSolidifiedBlockNumber": 3341297,
	"removed": false,
	"transactionList": ["8757f846e541b51b5692a2370327f4b8031125f4557f8ad4b1037d4452616d39", "f6adab7814b34e5e756170f93a31a0c3393c5d99eff11e30271916375adc7467", ..., "89bcbcd063a48ef4a5678a033acf5edbb6b17419a3c91eb0479a3c8598774b43"]
}
```

### MongoDB 事件订阅插件部署与使用指南 { #use-mongodb }

本指南旨在帮助开发者快速部署和使用 TRON MongoDB 事件订阅插件，实现链上事件的实时数据采集、持久化存储与查询。我们将从环境准备讲起，一步步带您完成部署、配置和使用，主要流程包括：

- [检查系统配置](#mongodb-system-requirements)
- [了解系统架构](#understanding-system-architecture)
- [部署事件订阅插件](#deploying-the-event-plugin)
- [安装并配置 MongoDB](#deploying-the-mongodb)
- [部署事件查询服务](#deploying-the-event-query-service)
- [启动服务并验证数据](#starting-and-verifying)
- [调用 API 查询事件](#using-the-tron-event-query-service-api)


#### 推荐系统配置 { #mongodb-system-requirements }

为了确保 TRON 节点与事件服务的高效稳定运行，推荐以下配置：

*   **CPU**：16 核及以上
*   **RAM**：32 GB 或更高
*   **SSD**：2.5 TB 以上
*   **操作系统**：Linux 或 macOS

#### 系统架构与工作机制 { #understanding-system-architecture }

TRON MongoDB 事件订阅系统包含三大核心模块：

1. 事件订阅插件：加载到 TRON 节点中，接收节点传入的事件数据，并写入 MongoDB。
2. MongoDB 数据库：事件数据持久化存储层。
3. 事件查询服务：提供 HTTP API，供外部查询事件数据。

#### 部署事件订阅插件 { #deploying-the-event-plugin }

##### 1. 构建插件

```bash
git clone https://github.com/tronprotocol/event-plugin.git
cd event-plugin
./gradlew build
```

构建完成后，生成的插件文件：

```text
event-plugin/build/plugins/plugin-mongodb-*.zip
```

##### 2. FullNode 节点配置

在 FullNode 配置文件 `config.conf` 中添加如下内容：

```javascript
event.subscribe = {
  enable = true
  version = 1
  startSyncBlockNum = 0

  native = {
    useNativeQueue = false
  }
  path = "/deploy/fullnode/event-plugin/build/plugins/<plugin-mongodb-x.x.x.zip>"
  server = "127.0.0.1:27017"
  dbconfig = "eventlog|<eventlog-username>|<eventlog-password>"
  topics = [
    {
      triggerName = "block"
      enable = false
      topic = "block"
      solidified = false
    },
    {
      triggerName = "transaction"
      enable = false
      topic = "transaction"
      solidified = false
      ethCompatible = false
    },
    {
      triggerName = "contractevent"
      enable = false
      topic = "contractevent"
    },
    {
      triggerName = "contractlog"
      enable = false
      topic = "contractlog"
      redundancy = false
    },
    {
      triggerName = "solidity"
      enable = true
      topic = "solidity"
    },
    {
      triggerName = "solidityevent"
      enable = false
      topic = "solidityevent"
    },
    {
      triggerName = "soliditylog"
      enable = false
      topic = "soliditylog"
      redundancy = false
    }
  ]

  filter = {
    fromblock = ""
    toblock = ""
    contractAddress = ["" ]
    contractTopic = [""]
  }
}
```

**字段解析**：

*   `version`：事件服务框架版本。`1` 表示使用 V2.0 版本，`0` 表示使用 V1.0 版本。若未配置，默认使用 V1.0。
*   `enable`：事件订阅的全局开关。如果为 `false`，则事件订阅被禁用，插件路径、topics 和 filter 配置都不会生效，除非同时指定了兼容保留的 `--es` 命令行参数。
*   `startSyncBlockNum`：V2.0 版本新增支持从本地历史区块中处理并推送事件，可满足用户对历史数据的订阅需求。当 `startSyncBlockNum <= 0` 时，表示关闭历史事件同步功能；当 `startSyncBlockNum > 0` 时，表示开启该功能，并从指定区块高度开始同步历史事件。**注意**：启用该功能时建议使用最新版本的事件插件。
*   `native.useNativeQueue`：是否使用内置消息队列（ZeroMQ）订阅事件。`true` 表示使用内置消息队列，`false` 表示使用插件订阅事件。这里需设置成 `false`。
*   `path`：插件的绝对路径。请将占位符 `<plugin-mongodb-x.x.x.zip>` 替换为你实际构建或下载的 ZIP 文件名，例如 `"/deploy/fullnode/event-plugin/build/plugins/plugin-mongodb-3.0.0.zip"`。java-tron v4.8.2 及以后，插件包必须声明 `Plugin-Version` 为 `3.0.0` 或更高版本。
*   `server`：目标服务器地址，即 MongoDB 的地址和端口，例如 `"127.0.0.1:27017"`。
*   `dbconfig`：MongoDB 数据库配置，格式为：`数据库名|用户名|密码`，例如 `"eventlog|<eventlog-username>|<eventlog-password>"`。
*   `topics`：目前支持七种事件类型：`block`、`transaction`、`contractevent`、`contractlog`、`solidity`、`solidityevent` 和 `soliditylog`。详细信息请参考 [事件类型](#event-types) 章节。
    *   `triggerName`：事件类型标识，需使用上述预定义名称。
    *   `enable`：是否启用该事件订阅。`true` 为开启，`false` 为禁用。
    *   `topic`：MongoDB 中接收事件的集合名称，可修改。
    *   `redundancy`：仅用于 `contractlog` 与 `soliditylog`。设为 `true` 时，已启用的日志订阅还会包含通过 ABI 解码得到的合约事件所对应的原始日志，无论对应的 `contractevent` 或 `solidityevent` 订阅是否启用。默认为 `false`。
*   `filter`：事件过滤条件。
    *   `fromblock`：查询范围的起始区块号，可以是""、`"earliest"` （从创世区块开始查询） 或指定的区块号。
    *   `toblock`：查询范围的结束区块号，可以是""、`"latest"` （最新区块） 或指定的区块号。
    *   `contractAddress`：您希望订阅的合约地址列表。如果设置为空字符串，将接收所有合约地址的日志/事件。
    *   `contractTopic`：您希望订阅的合约主题列表。如果设置为空字符串，将接收所有合约主题的日志/事件。

#### 安装与配置 MongoDB { #deploying-the-mongodb }

MongoDB 将用于存储 TRON 事件数据。请按照以下步骤安装和配置 MongoDB：

##### 1. 安装 MongoDB

首先，创建 MongoDB 的安装目录，并下载、解压 MongoDB 安装包：

```bash
mkdir /home/java-tron
cd /home/java-tron
curl -O https://fastdl.mongodb.org/linux/mongodb-linux-x86_64-4.0.4.tgz
tar zxvf mongodb-linux-x86_64-4.0.4.tgz
mv mongodb-linux-x86_64-4.0.4 mongodb
```

##### 2. 设置环境变量

为了便于后续操作，请设置 MongoDB 的环境变量：

```bash
export MONGOPATH=/home/java-tron/mongodb/
export PATH=$PATH:$MONGOPATH/bin
```

##### 3. 配置 MongoDB

创建 MongoDB 的日志和数据目录，并创建配置文件 `mgdb.conf`：

```bash
mkdir -p /home/java-tron/mongodb/{log,data}
cd /home/java-tron/mongodb/log/ && touch mongodb.log && cd -
vim /home/java-tron/mongodb/mgdb.conf
```

将以下内容写入 `mgdb.conf` 文件中，请确保 `dbpath` 和 `logpath` 使用绝对路径：

```properties
dbpath=/home/java-tron/mongodb/data
logpath=/home/java-tron/mongodb/log/mongodb.log
port=27017
logappend=true
fork=true
bind_ip=0.0.0.0
auth=true
wiredTigerCacheSizeGB=2
```

重要配置说明：

*   `bind_ip=0.0.0.0`：必须配置为 `0.0.0.0`，否则将拒绝远程连接。
*   `wiredTigerCacheSizeGB`：必须配置此参数以防止内存溢出 (OOM) 问题。

##### 4. 启动 MongoDB

使用配置文件启动 MongoDB 服务：

```bash
mongod --config /home/java-tron/mongodb/mgdb.conf &
```

##### 5. 创建管理员用户和数据库用户

连接到 MongoDB 并创建管理员用户，然后创建用于事件订阅的数据库和用户：

```text
mongo
use admin
db.createUser({user:"<admin-username>",pwd:"<admin-password>",roles:[{role:"root",db:"admin"}]})

db.auth("<admin-username>", "<admin-password>")
use eventlog
db.createUser({user:"<eventlog-username>",pwd:"<eventlog-password>",roles:[{role:"dbOwner",db:"eventlog"}]})
```

#### 部署事件查询服务（Event Query Service） { #deploying-the-event-query-service }

事件查询服务提供 HTTP 接口，用于查询 MongoDB 中存储的事件数据。该服务依赖 Java 环境。

**注意**：x86_64架构上请使用JDK 8（推荐最新的小版本），arm64架构上请使用JDK 17

##### 步骤 1：下载源码

克隆 `tron-eventquery` 项目源码：

```bash
git clone https://github.com/tronprotocol/tron-eventquery.git
cd tron-eventquery
```

##### 步骤 2：构建服务

下载 Maven 并使用 Maven 构建 `tron-eventquery` 服务：

```bash
wget https://archive.apache.org/dist/maven/maven-3/3.5.4/binaries/apache-maven-3.5.4-bin.tar.gz --no-check-certificate
tar zxvf apache-maven-3.5.4-bin.tar.gz
export M2_HOME=$HOME/maven/apache-maven-3.5.4
export PATH=$PATH:$M2_HOME/bin
mvn --version
mvn package
```

命令执行成功后，将在 `tron-eventquery/target` 目录下生成 JAR 包，并在 `tron-eventquery/`目录下生成配置文件`config.conf`。

**注意：下述配置仅供参考。在生产环境中，请务必为 MongoDB 设置强密码，不要使用硬编码的明文密码。**

配置文件内容示例如下：

```properties
mongo.host=127.0.0.1
mongo.port=27017
mongo.dbname=eventlog
mongo.username=${MONGO_USERNAME}  # 示例: tron
mongo.password=${MONGO_PASSWORD}  # 生产环境中务必使用强密码
mongo.connectionsPerHost=8
mongo.threadsAllowedToBlockForConnectionMultiplier=4
```

请根据您的 MongoDB 配置修改 `mongo.host`、`mongo.port`、`mongo.dbname`、`mongo.username` 和 `mongo.password`。

##### 步骤 3：启动 TRON Event Query Service

启动 `tron-eventquery` 服务并创建数据库索引：

```bash
sh deploy.sh
sh insertIndex.sh
```

**注意**：默认端口为 `8080`。如需修改，请编辑 `deploy.sh` 脚本，例如：

```bash
nohup java -jar -Dserver.port=8081 target/troneventquery-1.0.0-SNAPSHOT.jar 2>&1 &
```

#### 启动服务与验证数据 { #starting-and-verifying }

完成上述部署步骤后，您可以启动 TRON FullNode 节点并验证事件订阅服务是否正常工作。

##### 启动 FullNode 节点

**重要提示**：在启动 FullNode 节点之前，请确保 MongoDB 服务已成功启动。

启动 FullNode 节点的命令如下。请确保配置中包含 `event.subscribe.enable = true`。

```bash
java -jar build/libs/FullNode.jar -c framework/src/main/resources/config.conf
```

有关 FullNode 节点的安装，请参考 [部署 FullNode](../using_javatron/installing_javatron.md) 文档。

##### 验证插件加载

您可以通过查看 FullNode 日志来验证事件插件是否成功加载：

```bash
tail -F logs/tron.log | grep -i eventplugin
```

如果看到类似以下字样，则表示插件已成功加载：

```text
o.t.c.l.EventPluginLoader 'your plugin path/plugin-mongodb-*.zip' loaded
```

##### 验证数据是否存入 MongoDB

上面的配置只启用了 `solidity` 事件，并设置了 `topic = "solidity"`，因此插件会将这些事件写入 MongoDB 的 `solidity` 集合。节点会自动为新固化的区块生成事件。运行以下命令连接 MongoDB，并查询 `solidity` 集合，验证事件数据是否已成功存储：

```bash
mongo 127.0.0.1:27017
use eventlog
db.auth("<eventlog-username>", "<eventlog-password>")
show collections
db.solidity.find()
```

如果查询返回事件数据，则说明这些数据已成功存储。否则，请查看 FullNode 日志逐步排查问题。


#### 调用 API 查询事件 { #using-the-tron-event-query-service-api }

TRON Event Query Service 提供了一系列 HTTP API 接口，用于查询 MongoDB 中存储的事件数据。具体 API 及其用法请参考[Event Query Service HTTP API](https://github.com/tronprotocol/tron-eventquery?tab=readme-ov-file#main-http-service)。



## 内置消息队列订阅（ZeroMQ） { #built-in-message-queue-subscription-zeromq }

Java-tron 节点内置 **ZeroMQ** 消息队列，提供轻量级的事件推送能力。这种方式无需部署额外插件，适用于对实时性要求较高，但不需要存储事件的简单场景，例如快速原型开发和测试。

这种方式有如下优势：

- **无需部署插件：** 直接连接 TRON 节点即可订阅。
- **低延迟：** 针对实时事件推送进行了优化。
- **轻量级：** 适合快速原型开发和测试环境。

因此，当您希望快速、高效地接入事件流，并不依赖持久化能力时，使用 **内置 ZeroMQ 消息队列** 将是更轻便、直接的选择。本指南将详细介绍如何通过 Java-tron 内置的消息队列来订阅事件。


### 配置节点

要通过 Java-tron 内置的 ZeroMQ 实现事件订阅，需在节点的配置文件中启用内置消息队列功能。具体操作如下：

```properties
event.subscribe = {
  enable = true
  native = {
    useNativeQueue = true
    bindport = 5555
    sendqueuelength = 1000
  }

  ......

  topics = [
    {
      triggerName = "block"
      enable = true
      topic = "block"
    },
    ......
  ]
}
```

* `native.useNativeQueue`: `true` 为使用内置消息队列，`false` 为使用事件插件
* `enable`: 事件订阅的全局开关。内置队列必须将其设为 `true` 才能推送事件，除非同时指定了兼容保留的 `--es` 命令行参数。
* `native.bindport`: ZeroMQ 发布者绑定端口。本例中为 `5555`，所以订阅者应连接的发布者地址为`"tcp://127.0.0.1:5555"`
* `native.sendqueuelength`: ZeroMQ 为每个订阅者维护的发送队列最多可容纳的消息数。如果订阅者接收过慢，队列满后可能会丢失消息。设为 `0` 或负数时，节点使用默认值 1,000 条。
* `topics`: 订阅的 [事件类型](#event-types)，包括区块类型、交易类型等

使用 V2.0 事件服务框架时，ZeroMQ 也支持历史事件回溯。将 `event.subscribe.version` 设为 `1`，并将 `event.subscribe.startSyncBlockNum` 设为大于 `0` 的区块高度，作为历史事件回溯的起点。历史回溯过程中，只处理高度低于节点最新固化区块高度的区块。节点必须保存生成所订阅事件所需的历史数据。事件会根据节点本地保存的区块链数据重新生成，并通过 ZeroMQ 发布。

### 启动节点

事件订阅服务默认为关闭状态，应在 `config.conf` 中通过 `event.subscribe.enable = true` 启用。启动命令如下：

```bash
java -jar build/libs/FullNode.jar -c framework/src/main/resources/config.conf
```

### 准备事件订阅脚本

本文以 Node.js 为例来说明如何订阅事件。

首先，安装 `ZeroMQ` 库：

```bash
npm install zeromq@5
```

然后，编写订阅者代码：

```javascript
// subscriber.js
var zmq = require("zeromq");
var sock = zmq.socket("sub");

sock.connect("tcp://127.0.0.1:5555");
sock.subscribe("block");
console.log("Subscriber connected to port 5555");

sock.on("message", function(topic, message) {
  console.log(
    "received a message related to:",
    Buffer.from(topic).toString(),
    ", containing message:",
    Buffer.from(message).toString()
  );
});
```

本示例将订阅者连接到了节点事件发布者，并订阅了 `block` 事件。

### 启动订阅者

Node.js 启动命令如下：

```bash
node subscriber.js

> Subscriber connected to port 5555
```

当节点有新的区块时，该订阅者将收到区块事件，输出信息如下：

```text
received a message related to: blockTrigger, containing message: {"timeStamp":1678343709000,"triggerName":"blockTrigger","blockNumber":1361,"blockHash":"00000000000005519b3995cd638753a862c812d1bda11de14bbfaa5ad3383280","transactionSize":0,"latestSolidifiedBlockNumber":1361,"removed":false,"transactionList":[]}
received a message related to: blockTrigger, containing message: {"timeStamp":1678343712000,"triggerName":"blockTrigger","blockNumber":1362,"blockHash":"0000000000000552d53d1bdd9929e4533a983f14df8931ee9b3bf6d6c74a47b0","transactionSize":0,"latestSolidifiedBlockNumber":1362,"removed":false,"transactionList":[]}
```


