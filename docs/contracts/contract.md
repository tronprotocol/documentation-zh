# 智能合约

## 介绍

智能合约是一种能自动执行其条款的计算化交易协议。智能合约和普通合约一样，定义了参与者相关的条款和奖惩机制。一旦合约被启动，便能按照设定的条款执行，并自动检查所承诺的条款实施情形。
TRON 兼容以太坊（Ethereum）上采用 Solidity 编写的智能合约。你可以在 [TRON solidity 代码库](https://github.com/tronprotocol/solidity/releases) 中了解最新的版本。合约编写、编译完成后，部署到 TRON 公链上。部署后的合约，被触发时，就会在公链的各个节点上自动执行。

## 特性

TRON virtual machine 基于以太坊 Solidity 语言实现，兼容以太坊虚拟机的特性，但基于 TRON 自身属性也有部分的区别。

### 智能合约的定义

波场虚拟机运行的智能合约兼容以太坊智能合约特性，以 protobuf 的形式定义合约内容：

```solidity
message SmartContract {
  message ABI {
    message Entry {
      enum EntryType {
        UnknownEntryType = 0;
        Constructor = 1;
        Function = 2;
        Event = 3;
        Fallback = 4;
        Receive = 5;
        Error = 6;
      }
      message Param {
        bool indexed = 1;
        string name = 2;
        string type = 3;
      }
      enum StateMutabilityType {
        UnknownMutabilityType = 0;
        Pure = 1;
        View = 2;
        Nonpayable = 3;
        Payable = 4;
      }

      bool anonymous = 1;
      bool constant = 2;
      string name = 3;
      repeated Param inputs = 4;
      repeated Param outputs = 5;
      EntryType type = 6;
      bool payable = 7;
      StateMutabilityType stateMutability = 8;
    }
    repeated Entry entrys = 1;
  }
  bytes origin_address = 1;
  bytes contract_address = 2;
  ABI abi = 3;
  bytes bytecode = 4;
  int64 call_value = 5;
  int64 consume_user_resource_percent = 6;
  string name = 7;
  int64 origin_energy_limit = 8;
  bytes code_hash = 9;
  bytes trx_hash = 10;
  int32 version = 11;
}
```

- `origin_address`：合约创建者地址
- `contract_address`：合约地址
- `abi`：合约所有函数的接口信息
- `bytecode`：合约字节码
- `call_value`：部署时转入新合约的 TRX 金额，单位为 sun。
- `consume_user_resource_percent`：开发者设置的调用者的资源扣费百分比
- `name`：合约名称，不得超过 32 字节。该限制按 UTF-8 编码后的字节数计算，而不是按字符数计算
- `origin_energy_limit`：开发者设置的在一次合约调用过程中自己消耗的 energy 的上限，必须大于 0。对于之前老的合约，deploy 的时候没有提供设置该值的参数，会存成 0，但是会按照 1000 万 energy 上限计算，开发者可以通过 `updateEnergyLimit` 接口重新设置该值，设置新值时也必须大于 0
- `code_hash`：已部署合约运行时字节码的哈希。节点会自动计算该字段的值，因此构造 `CreateSmartContract` 消息时必须将该字段留空。`VERSION_4_8_2_2` 升级生效后，提供非空值会导致部署失败
- `trx_hash`：对于通过 TVM `CREATE2` 操作码创建的合约，节点会将该字段设置为根交易 ID。对于通过 `CREATE` 或 `DeployContract` API 创建的合约，该字段保持为空。构造 `CreateSmartContract` 消息时必须将该字段留空；`VERSION_4_8_2_2` 升级生效后，提供非空值会导致合约部署失败
- `version`：合约版本号。当网络激活了 `ALLOW_TVM_COMPATIBLE_EVM` 提案后，新部署的合约会被标记为 version 1，使运行时可以仅对这些合约启用 EVM 兼容行为；激活前部署的旧合约保持 version 0，沿用原 TVM 语义。截至撰写时该提案在主网尚未激活，因此主网上所有合约的 version 都是 0

通过另外两个 grpc message 类型 `CreateSmartContract` 和 `TriggerSmartContract` 来创建和使用 smart contract

### 合约函数的使用

#### constant function 和非 constant function

函数调用从对链上属性是否有更改可分为两种：constant function 和非 constant function。
Constant function 是指用 `view`/`pure` 修饰的函数。通过 `triggerConstantContract` 调用时，会在调用的节点上直接返回结果，不会广播交易。
非 constant function 可以修改链上数据，比如转账、修改合约内部变量等。只有以交易形式在链上成功执行，状态变更才会生效。

`triggerConstantContract` 在本地模拟执行，也可模拟非 `view`/`pure` 函数，不提交状态变更，也不广播交易。

**注意**：早期合约可能使用已废弃的 `constant` 函数修饰符。该修饰符仅是编译期标注，不会编进字节码，已部署的老合约照常运行；但用当前 TRON Solidity 编译器重新编译会报语法错——新合约请使用 `view`/`pure`。

#### 消息调用（message calls）

消息调用可以向其他的合约发起函数调用，也可以向合约的账户或非合约的账户转账 TRX。与普通的波场 `TriggerContract` 类似，消息调用也有调用的发起者、接受者、数据、转账金额、扣费以及返回值等属性。每一个消息调用都可以递归地生成新的消息调用。
合约可以决定在其内部的消息调用中，对于剩余的 energy 应发送和保留多少。如果在内部消息调用时发生了 `OutOfEnergyException` 异常（或其他任何异常），会返回 false，但不会以异常的形式抛出。此时，只有随该内部调用一起发送的 energy 会被消耗掉；如果不通过 `call.gas(x)`（chained 语法，Solidity 0.7.0 中已移除）或 `{gas: x, value: ...}`（options 语法，Solidity 0.6.2 引入）显式指定 energy 上限，则会把所有剩余 energy 都传入该内部调用。

#### 委托调用 / 代码调用 / 库（delegatecall/callcode/library）

有一种特殊类型的消息调用，被称为委托调用（`delegatecall`）。它和一般消息调用的区别在于，目标地址的代码将在发起调用的合约的上下文中执行，并且 `msg.sender` 和 `msg.value` 不变。这意味着一个合约可以在运行时从另外一个地址动态加载代码。存储、当前地址和余额都指向发起调用的合约，只有代码是从被调用地址获取的。这使得 Solidity 可以实现"库"能力：可复用的代码库可以放在一个合约的存储上，如用来实现复杂的数据结构的库。

#### CREATE 指令

该指令会创建一个新的合约并生成一个新的地址。与以太坊的主要区别在于：TRON 新合约地址的推导方式为 `sha3omit12(rootTransactionId || nonce)`——即把根交易 id 与 8 字节的 nonce 拼接后再做哈希（nonce 本身**不**预先哈希）；最终的 21 字节地址首字节为 `0x41` TRON 地址前缀。与以太坊不同（以太坊中 nonce 是发起账户的交易 nonce），TRON 这里的 `nonce` 是每个根交易范围内的计数器，每次内部动作（internal call、transfer、`CREATE`、suicide 等）都会自增，不只是在 `CREATE` 时才增。具体实现见 `TransactionUtil.generateContractAddress(byte[], long)`。

**注意**：与通过 gRPC `deployContract` 创建合约不同，由 `CREATE` 指令创建的合约不会保存合约的 abi。

当 `ALLOW_TVM_OSAKA` 激活时，`CREATE2` 达到最大调用深度会将零压入栈，
而不会继续尝试创建合约。

#### 内置功能与内置函数属性

1. TVM 兼容 Solidity 语言的转账形式，包括：

    - 在 constructor 中调用转账
    - 在合约内函数中调用转账
    - 通过 `transfer`、`send` 或携带非零 `value` 的 `call` 转账 TRX

    **注意**：TRON 的智能合约与 TRON 的系统合约不同。在 SOLIDITY_059 升级（链参数 `ALLOW_TVM_SOLIDITY_059`，由委员会 [提案 #29](https://tronscan.io/#/proposal/29) 激活）之前，从智能合约向不存在的账户转账会失败；激活之后，TVM 会在转账时自动创建目标账户，与系统合约行为一致。

2. 在合约内为超级节点投票以及提取投票奖励。由链参数 `ALLOW_TVM_VOTE` 启用，由委员会 [提案 #84](https://tronscan.io/#/proposal/84) 在主网激活。提供 `VOTEWITNESS` / `WITHDRAWREWARD` 操作码以及相关的只读预编译合约。执行时，TVM 会根据已激活的链参数选择 `VOTEWITNESS` 的 Energy 计算方式。当 `ALLOW_TVM_OSAKA` 已激活时，使用 `BigInteger` 处理动态数组的偏移、长度和内存边界，以防止 256 位回绕。否则，如果 `ALLOW_ENERGY_ADJUSTMENT` 已激活，则使用 Energy 调整计算方式；两个参数均未激活时，则使用未包含 Energy 调整和 Osaka 溢出保护的原始计算方式。

3. TRC-10 token 操作：向目标地址发送 TRC-10、查询某地址的 TRC-10 余额。由链参数 `ALLOW_TVM_TRANSFER_TRC10` 启用，由委员会 [提案 #15](https://tronscan.io/#/proposal/15) 在主网激活。

4. 在合约内质押 TRX 获取资源（Stake 2.0）、代理/取消代理资源、查询代理余额。当网络支持解冻延迟模型（Stake 2.0）时启用，目前已在主网激活。

5. 兼容大多数以太坊内置函数和预编译合约（覆盖 Constantinople、Istanbul、London、Shanghai、Cancun 升级，每个升级由独立的 `ALLOW_TVM_*` 链参数控制——已全部在主网激活，分别对应委员会提案 [#18](https://tronscan.io/#/proposal/18)、[#44](https://tronscan.io/#/proposal/44)、[#72](https://tronscan.io/#/proposal/72)、[#89](https://tronscan.io/#/proposal/89) 和 [#103](https://tronscan.io/#/proposal/103)）。`ALLOW_TVM_COMPATIBLE_EVM` 链参数从未提案，因此以太坊标准的 `RIPEMD160` 和 `BLAKE2F` 预编译合约尚未启用。

### 合约地址在 Solidity 语言的使用

以太坊虚拟机地址为 20 字节，而波场虚拟机解析地址为 21 字节。

#### 地址转换

在 Solidity 中使用的时候需要对波场地址做如下处理（推荐）：

```solidity
/**
 *  @dev    convert uint256 (HexString add 0x at beginning) TRON address to solidity address type
 *  @param  tronAddress uint256 tronAddress, begin with 0x, followed by HexString
 *  @return Solidity address type
 */
function convertFromTronInt(uint256 tronAddress) public view returns (address) {
    return address(tronAddress);
}
```

这与以太坊中将其他类型转换为 `address` 类型的语法相同。

#### 地址判断

在 Solidity 代码中直接填写地址时，必须使用去掉 TRON `41` 前缀后的 20 字节十六进制形式，并通过编译器的地址校验和检查。例如：

```solidity
function compareAddress(address tronAddress) public view returns (uint256) {
    // if (tronAddress == 0x41ca35b7d915458ef540ade6068dfe2f44e8fa733c) { // compile error
    if (tronAddress == 0xCA35b7d915458EF540aDe6068dFe2F44E8fa733c) { // right
        return 1;
    } else {
        return 0;
    }
}
```

从 wallet-cli 传入参数时使用 32 字节 ABI 编码的 21 字节 TRON 地址 `000000000000000000000041ca35b7d915458ef540ade6068dfe2f44e8fa733c`（前补 11 字节零，后接以 `41` 开头的 21 字节 TRON 地址），即正常的波场地址，会返回 1，判断正确。

#### 地址赋值

将地址赋给变量时，同样需要满足 20 字节格式和校验和要求：

```solidity
function assignAddress() public view {
    // address newAddress = 0x41ca35b7d915458ef540ade6068dfe2f44e8fa733c; // compile error
    address newAddress = 0xCA35b7d915458EF540aDe6068dFe2F44E8fa733c;
    // do something
}
```

如果想直接使用 base58 形式的波场地址字符串（如 `TLLM21wteSPs4hKjbxgmH1L6poyMjeTbHm`），先用 wallet-cli 或 TRON SDK 把它转换成 20 字节的 hex 形式，再赋给 Solidity 的 `address` 类型。

### 与以太坊有区别的特殊常量

#### 货币

TRON Solidity 编译器支持货币单位 `trx` 和 `sun`，其中 `1 trx = 1,000,000 sun`。单位名称区分大小写，仅支持小写。推荐使用 [TronIDE](https://developers.tron.network/docs/tron-ide) 编写、编译和部署 TRON 智能合约。

#### 区块相关

- `blockhash(uint blockNumber) returns (bytes32)`：指定区块的区块哈希——仅可用于最新的 256 个区块且不包括当前区块。**注意**：`block.blockhash(uint)` 形式在上游 Solidity 0.4.22 中被弃用，并在 0.5.0 中被移除；TRON 的 Solidity fork 自 `tv_0.4.24` 起继承了弃用，自 `tv_0.5.4` 起继承了移除——请改用顶层的 `blockhash(...)`

    如需访问更早的区块哈希，`ALLOW_TVM_PRAGUE` 链参数（ID 95）会在
    `0x0000F90827F1C53a10cb7A02335B175320002935` 地址部署
    [TIP-2935](https://github.com/tronprotocol/tips/blob/master/tip-2935.md)
    区块哈希历史合约。由于该历史合约的字节码使用了 `PUSH0`，因此必须先激活
    `ALLOW_TVM_SHANGHAI`，才能激活此参数。

    该合约使用包含 8191 个槽位的环形缓冲区存储父区块哈希。对于以 32 字节编码的
    区块号 `K`，当 `K` 位于 `[block.number - 8191, block.number - 1]`
    范围内时查询有效；查询未来区块或超出该窗口的区块会导致调用回滚。激活时不会
    回填更早区块的哈希，因此该缓冲区会在参数生效后逐步填充。

    该合约是对 `BLOCKHASH` 操作码的补充，并不会改变其行为。

- `block.basefee` (uint)：返回链参数中的网络能量费（`getEnergyFee`）；与以太坊基于每个区块的 EIP-1559 base fee 不同，该值只在委员会提案修改时才会变化。自 London 升级（`ALLOW_TVM_LONDON`）起可用，由委员会 [提案 #72](https://tronscan.io/#/proposal/72) 在主网激活
- `block.coinbase` (address)：产当前区块的超级节点地址
- `block.difficulty` (uint)：当前区块难度，波场不推荐使用，设置恒为 0
- `block.gaslimit` (uint)：当前区块 gas 限额，波场暂时不支持使用，暂时设置为 0
- `block.number` (uint)：当前区块号
- `block.timestamp` (uint)：当前区块以秒计的时间戳
- `gasleft() returns (uint256)`：剩余的 gas
- `msg.data` (bytes)：完整的 calldata
- `msg.gas` (uint)：剩余 gas，自 0.4.21 版本开始已经不推荐使用，由 `gasleft()` 代替
- `msg.sender` (address)：消息发送者（当前调用）
- `msg.sig` (bytes4)：calldata 的前 4 字节（也就是函数标识符）
- `msg.value` (uint)：随消息发送的 sun 的数量
- `now` (uint)：`block.timestamp` 的别名。在 Solidity 0.7.0 中已被移除；请改用 `block.timestamp`
- `tx.gasprice` (uint)：交易的 gas 价格，波场不推荐使用，设置值恒为 0
- `tx.origin` (address)：交易发起者

### 存储

当启用链参数 `ALLOW_OPTIMIZE_TVM_STORAGE_KEY` 时，TVM 使用基于完整 32 字节存储槽键的优化数据库键布局。这可以区分在旧布局下可能映射到同一条数据库记录的不同存储槽。TVM 优先按优化布局读取，并在满足条件时回退读取旧记录。写入合约存储时使用优化布局。仅读取旧记录不会将其迁移到新布局。

启用链参数 `ALLOW_OPTIMIZE_TVM_STORAGE_KEY` 后，TVM 还会对旧存储的读取进行保护：如果读取需要回退到旧布局，而 TVM 在本次执行过程中已记录另一个存储槽使用同一个旧数据库键，且对应的旧记录存在、其值不为 `null`，TVM 就会抛出超时异常，错误信息为 `CPU timeout for storage check`。

当未启用链参数 `ALLOW_OPTIMIZE_TVM_STORAGE_KEY`，且相应协议升级已在网络上生效时，TVM 会检查不同存储槽是否映射到同一条旧数据库记录。如果 TVM 检测到合约执行期间访问的不同存储槽映射到同一条旧数据库记录，就会抛出超时异常，错误信息为 `CPU timeout for storage check`。

### Energy

智能合约的每条指令在运行时都会消耗系统资源，我们以 `Energy` 作为资源消耗的单位。

### 执行时间限制

基础执行时限由链参数 `MAX_CPU_TIME_OF_ONE_TX` 决定，单位为毫秒，可通过委员会提案调整。在链参数查询 API 的返回结果中，该参数的 key 为 `getMaxCpuTimeOfOneTx`。

`vm.minTimeRatio` 和 `vm.maxTimeRatio` 用于在节点为验证区块而重新执行合约交易时调整本地执行时限。如果交易中记录的执行结果为 `OUT_OF_TIME`，节点会将基础时限乘以 `vm.minTimeRatio`；否则乘以 `vm.maxTimeRatio`。

对于 constant call，`vm.constantCallTimeoutMs` 为正值时会覆盖基础时限；为 `0` 时使用基础时限。详情请参阅 [TVM 与 constant call 配置](../using_javatron/configuration.md#tvm-and-constant-call-configuration)。

合约内部调用共用最外层执行的截止时间。

TVM 会在执行每条指令前检查该截止时间，包括内部调用的合约所执行的指令。启用 `ALLOW_ENERGY_ADJUSTMENT` 时，TVM 还会在最外层执行结束后再检查一次。

启用 `ALLOW_TVM_RESOURCE_OPTIMIZATION` 时，TVM 还会在执行完内部调用的合约代码或 `CREATE`、`CREATE2` 的初始化代码后检查是否超时。

预编译合约调用共用同一个执行截止时间。部分预编译合约（如 BN128 pairing）会在内部计算期间进行额外的截止时间检查。

超过截止时间会抛出超时异常。交易执行超时会耗尽分配给本次执行的剩余 Energy，并将内部交易标记为已拒绝。交易结果通常为 `OUT_OF_TIME`。如果最外层合约已执行 `REVERT`，随后在最后一次检查时发现超时，交易结果取决于 `ALLOW_TVM_RESOURCE_OPTIMIZATION` 是否启用。未启用时结果为 `REVERT`，启用后为 `OUT_OF_TIME`。有关超时对资源消耗的影响，请参阅[能量消耗](../mechanism-algorithm/resource.md#_12)。
