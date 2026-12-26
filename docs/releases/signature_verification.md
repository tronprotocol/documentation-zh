# 验证 java-tron 发布包签名 { #java-tron }

在首次运行或升级 java-tron 之前，请验证所下载文件的数字签名，以确认文件由 java-tron 官方发布，且在签名后未被修改。
{ #overview }

java-tron 的签名方式因版本而异。GreatVoyage-v4.7.0.1 及后续版本使用 [GPG 验签](#gpg)，更早的版本使用 [TRON 账户验签](#tron)。

## 使用 GPG 验签 { #gpg }

使用 GPG 验签时，需要准备 JAR 文件、对应的签名文件以及用于验签的公钥。GPG 使用公钥验证文件的数字签名，您还需核对公钥指纹，以确认签名者的身份。

### 1. 根据版本和签名文件选择公钥 { #keys-by-version }

打开 [GitHub Releases](https://github.com/tronprotocol/java-tron/releases)，找到目标版本，在 **Assets** 列表中查看 JAR 文件及其对应的签名文件。

由于 java-tron 的签名密钥发生过变更，即使签名文件名相同，不同版本也可能需要使用不同的公钥验签。

下文将更换前后的签名密钥分别称为「旧密钥」和「新密钥」，对应的公钥分别称为「旧公钥」和「新公钥」。

下表以 `FullNode.jar` 为例，列出了各版本的签名文件及对应的公钥。

| java-tron 版本 | 签名文件 | 验签公钥 |
| :--- | :--- | :--- |
| GreatVoyage-v4.7.0.1 至 GreatVoyage-v4.8.3（含） | `FullNode.jar.sig` | [旧公钥](#release-keys) |
| 仅 GreatVoyage-v4.8.3 | `FullNode.jar.new.sig` | [新公钥](#release-keys) |
| GreatVoyage-v4.8.3 之后 | `FullNode.jar.sig` | [新公钥](#release-keys) |

[GreatVoyage-v4.8.3](https://github.com/tronprotocol/java-tron/releases/tag/GreatVoyage-v4.8.3) 是更换签名密钥的过渡版本，为同一个 `FullNode.jar` 提供了两份签名：

- `FullNode.jar.sig`：使用旧密钥生成。
- `FullNode.jar.new.sig`：使用新密钥生成。

**选择其中一份签名文件，并使用对应的公钥验签即可，无需同时验证两份签名。**

从 **Assets** 列表中下载 JAR 文件和选定的签名文件，并将两者保存在同一目录下。

下文以 GreatVoyage-v4.8.3 的 `FullNode.jar` 和 `FullNode.jar.new.sig` 为例，演示如何使用新公钥验签。

### 2. 安装 GPG 并导入公钥 { #import-key }

#### 安装 GPG

建议使用仍受官方维护的 GnuPG 版本。如果尚未安装 GPG，请根据操作系统选择安装命令：

- **macOS（Homebrew）**：`brew install gnupg`
- **Debian 或 Ubuntu**：`sudo apt install gnupg`

#### 导入所需的公钥

根据[第 1 步的对照表](#keys-by-version)，导入与签名文件对应的公钥。已导入的公钥无需重复导入。如果本地公钥长期未更新，建议在验签前刷新公钥信息，以获取密钥吊销、有效期变更等信息。

**首次使用新公钥时，请确保本地已导入新旧两把公钥。** 旧公钥用于[验证密钥迁移声明](#confirm-the-new-key)，新公钥用于验证 JAR 文件的签名。

**导入新公钥**

```bash
gpg --keyserver hkps://keyserver.ubuntu.com --recv-keys EF0DEC5E337108873D7F6CD8F250625566821CF5
```

**导入旧公钥**

```bash
gpg --keyserver hkps://keyserver.ubuntu.com --recv-keys 07B23298AEA4E006BD9A42DE785FB96D2C7C3CA5
```

如果公钥服务器返回 `No data`，请重试对应的导入命令。

#### 核对公钥指纹

在 GPG 的密钥列表中，主密钥和子密钥各有独立的指纹：

- **主密钥（`pub`）** 用于认证子密钥。确认签名者身份时，请核对完整的主密钥指纹。
- **签名子密钥（`sub`，标记为 `[S]`）** 用于签署发布文件。验签时，GPG 可能同时显示主密钥和签名子密钥的指纹。

新旧密钥使用相同的用户 ID（`build_tron <build@tron.network>`）。请勿仅凭用户 ID 或短密钥 ID 判断公钥是否正确。

运行 `gpg --fingerprint` 查看本地公钥的指纹。`pub` 下方是主密钥的完整指纹；部分 GPG 版本还会在 `sub` 下方显示子密钥的指纹。**首次使用新公钥时，请分别核对新旧两把公钥的主密钥指纹。**

查看新公钥的指纹：

```bash
gpg --fingerprint EF0DEC5E337108873D7F6CD8F250625566821CF5
```

查看旧公钥的指纹：

```bash
gpg --fingerprint 07B23298AEA4E006BD9A42DE785FB96D2C7C3CA5
```

请将命令输出中 `pub` 下方的完整指纹与下方列出的[官方主密钥指纹](#release-keys)逐位比对。比对时可忽略空格。

如果找不到公钥，请重新导入；如果指纹不匹配，请停止验签。

#### java-tron 官方发布密钥指纹 { #release-keys }

```text
新密钥
pub: EF0D EC5E 3371 0887 3D7F 6CD8 F250 6255 6682 1CF5
sub: A00C 68FF 75A2 E766 F17F 4E89 5537 B049 7A79 1BAA

旧密钥
pub: 07B2 3298 AEA4 E006 BD9A 42DE 785F B96D 2C7C 3CA5
sub: 1254 F859 D2B1 BD9F 66E7 107D F859 BCB4 4A28 290B
```

### 3. 首次使用新公钥时，验证迁移声明 { #confirm-the-new-key }

java-tron 在更换签名密钥时发布了由旧密钥签署的迁移声明，其中包含新主密钥的指纹。首次使用新公钥时，请验证该声明，以确认新公钥的真实性。

如果使用旧公钥验证 JAR 文件的签名，或此前已成功验证迁移声明并确认新公钥的指纹与声明一致，可直接进入[第 4 步](#verify-file)。

打开 [java-tron 密钥迁移声明](https://github.com/tronprotocol/java-tron/blob/GreatVoyage-v4.8.3/docs/gpg-transition.asc)，点击 **Download raw file**，下载原始文件 `gpg-transition.asc`。

在文件所在目录执行以下命令。`--verify` 验证声明的签名，`--output -` 在终端中显示已签名的正文。

```bash
gpg --output - --verify gpg-transition.asc
```

下文以英文环境下的 GPG 输出为例。实际提示信息可能因 GPG 版本和系统语言设置而有所不同。

**如果 GPG 提示签署迁移声明的主密钥或签名子密钥已被吊销，请停止验证，并查阅 [java-tron 发布说明](https://github.com/tronprotocol/java-tron/releases)及官方安全公告。**

命令输出包括 GPG 的验签结果和迁移声明的正文。请依次完成以下两项检查：

**先确认声明由旧密钥签署。** 在 GPG 的验签结果中，确认出现 `Good signature`（完好的签名），且 `using RSA key` 后的完整指纹与[旧签名子密钥的指纹](#release-keys)一致：

```text
gpg:                using RSA key 1254F859D2B1BD9F66E7107DF859BCB44A28290B
gpg: Good signature from "build_tron <build@tron.network>" [unknown]
```

如果 `using RSA key` 后只显示密钥 ID，请执行以下命令，查看实际签署声明的子密钥指纹：

```bash
gpg --status-fd 1 --verify gpg-transition.asc
```

如果输出中出现 `[GNUPG:] REVKEYSIG`，即使同时出现 `VALIDSIG`，也请停止验证。否则，找到以 `[GNUPG:] VALIDSIG` 开头的行，将紧跟在 `VALIDSIG` 后的完整指纹与第 2 步中「旧密钥」下的 `sub` 值逐位比对。请勿仅比对密钥 ID 或指纹的末尾几位。

**再确认新公钥与声明一致。** 在第一条命令输出的声明正文中找到 `They will transition to the following new GPG key:`，将该段的 `primary key` 与第 2 步查到的新主密钥指纹逐位比对。比对时可忽略空格。

```text
primary key: EF0DEC5E337108873D7F6CD8F250625566821CF5
```

两项检查均通过后，再用新公钥验证 JAR 文件的签名。如果其中任一项检查未通过，请勿使用新公钥。若 GPG 提示密钥已过期或未受信任，请参阅[常见提示及处理方式](#gpg-messages)。

### 4. 验证发布文件的签名 { #verify-file }

在终端中进入 JAR 文件和签名文件所在的目录。验签命令的格式如下：

```text
gpg --verify <签名文件> <发布文件>
```

请将 `<签名文件>` 和 `<发布文件>` 替换为实际下载的文件名，不保留尖括号。GPG 会根据签名文件中的信息自动查找对应的公钥，无需在命令中指定公钥。

本例下载的签名文件为 `FullNode.jar.new.sig`，验签命令如下：

```bash
gpg --verify FullNode.jar.new.sig FullNode.jar
```

### 5. 核对验签结果 { #check-result }

执行上述命令后，GPG 的部分输出如下：

```text
gpg:                using RSA key A00C68FF75A2E766F17F4E895537B0497A791BAA
gpg: Good signature from "build_tron <build@tron.network>" [unknown]
Primary key fingerprint: EF0D EC5E 3371 0887 3D7F  6CD8 F250 6255 6682 1CF5
```

只有同时满足以下三个条件，验签才通过：

- **签名有效**：GPG 显示 `Good signature`（完好的签名），表示签名与 JAR 文件的内容匹配。
- **主密钥指纹匹配**：验签结果中的主密钥指纹与[第 1 步](#keys-by-version)所选公钥的[官方指纹](#release-keys)一致。
- **无密钥吊销警告**：GPG 未提示主密钥或签名子密钥已被吊销。

本例使用新公钥。请将 `Primary key fingerprint` 一行的完整指纹与第 2 步中「新密钥」下的 `pub` 值逐位比对。比对时可忽略空格。

如果验签结果中未显示 `Primary key fingerprint`，请参阅下文的[未显示主密钥指纹时如何处理](#missing-primary-fingerprint)。

**如果以上任一条件不满足，或无法确认主密钥指纹，请勿运行该文件。** 请根据 GPG 的输出查阅[常见提示及处理方式](#gpg-messages)。

#### 未显示主密钥指纹时如何处理 { #missing-primary-fingerprint }

如果 GPG 未显示 `Primary key fingerprint`，可使用验签结果中 `using RSA key` 后的签名子密钥指纹查询对应的主密钥。

本例中，签名子密钥的指纹为 `A00C68FF75A2E766F17F4E895537B0497A791BAA`。查询命令如下：

```bash
gpg --fingerprint A00C68FF75A2E766F17F4E895537B0497A791BAA
```

验证其他版本或签名文件时，请将示例中的指纹替换为本次验签输出中的签名子密钥指纹。如果 `using RSA key` 后只显示密钥 ID，可将该 ID 作为 `gpg --fingerprint` 的参数。

**密钥 ID 仅用于查找公钥。** 请将查询结果中 `pub` 下方的完整指纹与第 2 步中对应的[官方主密钥指纹](#release-keys)逐位比对。如果查询结果包含多把公钥，或无法确认实际签名所用的密钥，请勿运行该文件。

### 常见提示及处理方式 { #gpg-messages }

下表列出了英文环境下常见的 GPG 提示及处理方式。实际提示可能因 GPG 版本和系统语言设置而有所不同。

| GPG 提示 | 含义和处理方式 |
| :--- | :--- |
| `no valid OpenPGP data found` | GPG 未能识别有效的 OpenPGP 数据。请检查签名文件或密钥迁移声明是否完整，并确认下载的是原始文件，而不是 GitHub 网页。 |
| `Can't check signature: No public key` | GPG 未找到所需的公钥。请按[第 2 步](#import-key)导入对应的公钥，再重新验签。验证迁移声明时需要旧公钥。 |
| `BAD signature`（已损坏的签名） | 签名与文件不匹配。先检查两者是否来自同一版本、文件名是否对应，再重新下载并验签。 |
| `WARNING: This key has been revoked ...`、`WARNING: This subkey has been revoked ...` 或 `REVKEYSIG` | 主密钥或签名子密钥已被吊销。即使 GPG 显示 `Good signature`，也请停止验证。若正在验证迁移声明，请勿据此信任新公钥；若正在验证 JAR 文件，请勿运行该文件。请查阅 [java-tron 发布说明](https://github.com/tronprotocol/java-tron/releases)及官方安全公告，确认后续处理方式。 |
| `WARNING: This key is not certified with a trusted signature!` | GPG 无法通过本地信任关系确认密钥持有者的身份。确认签名有效、完整的主密钥指纹匹配且未收到密钥吊销警告后，可以忽略这条信任警告。 |
| `Note: This key has expired!` | 旧签名子密钥于 2027 年 1 月 3 日到期。到期前生成的签名不会因子密钥到期而失效。仍须核对签名和主密钥指纹，并确认 GPG 未提示密钥已被吊销。 |

## 使用 TRON 账户验签 { #tron }

在 GreatVoyage-v4.7.0.1 之前，java-tron 使用 TRON 账户对发布文件的 SHA-256 哈希值进行签名。官方签名账户的地址为 `TKeAcHxgErbVXrG3N3TZiSV6AT566BHTj2`。

验签时，先确认本地文件的哈希值与发布记录一致，再验证该哈希值的签名是否来自上述账户。**两项检查缺一不可。**

下文以 `Odyssey-3.7` 的 `FullNode.jar` 为例。请从[历史版本签名信息](#historical-version-signature-information)或 [java-tron 发布页](https://github.com/tronprotocol/java-tron/releases)查找所下载版本的记录。验证 `FullNode.jar` 时，请使用同一版本下的 `FullNode sha256sum` 和 `FullNode signature`，不要混用 `SolidityNode` 的记录。

### 1. 核对文件的 SHA-256 哈希值 { #check-sha256 }

在文件所在目录中，根据操作系统选择一条命令执行。验证其他文件时，请将 `FullNode.jar` 替换为实际文件名。

- **macOS**：`shasum -a 256 FullNode.jar`
- **Linux**：`sha256sum FullNode.jar`

命令输出的第一列是本地文件的 SHA-256 哈希值。请将这 64 个十六进制字符与发布记录中的 `sha256sum` 逐位比对。本例的预期值为：

```text
2fca93b09da4ac62641e03838e77fce99b4711ddb0c09aa91656c80fc9556d2e
```

如果两者不一致，请勿使用该文件。确认版本和文件名后，重新下载并核对。

### 2. 验证哈希值的签名 { #check-tron-signature }

[TronWeb](https://tronweb.network/docu/docs/intro/) 的 `Trx.verifySignature` 用于验证哈希值的签名是否来自指定的 TRON 账户。该方法**不会读取本地 JAR 文件**。

验证其他版本或文件时，必须使用本地计算的 SHA-256 哈希值和对应的官方签名替换示例参数。直接运行未经修改的示例，只能验证示例中的哈希值与签名是否匹配。

确认第 1 步中的哈希值一致后，在已安装 Node.js 和 npm 的环境中执行以下命令。如果当前项目已安装 TronWeb，可跳过安装步骤。

```bash
npm install tronweb
```

在安装 TronWeb 的项目目录中运行以下示例。`Trx.verifySignature` 的三个参数按以下顺序填写：

| 参数 | 填写内容 |
| :--- | :--- |
| 第一个参数：文件哈希值 | 使用第 1 步计算出的 SHA-256 哈希值，不包含文件名。 |
| 第二个参数：签名账户地址 | 保留示例中的官方签名账户地址。 |
| 第三个参数：签名 | 使用发布记录中与版本和文件名对应的 `signature` 值。 |

```bash
node -e 'const { Trx } = require("tronweb");
console.log(Trx.verifySignature(
  "2fca93b09da4ac62641e03838e77fce99b4711ddb0c09aa91656c80fc9556d2e",
  "TKeAcHxgErbVXrG3N3TZiSV6AT566BHTj2",
  "21435e32131feb6d00ba8048df04e112e02569ec851064d8ecad2d4dd5da44b7628ddce16823dadfff6fd683fc58cee74964970621a845ee459e2c96a750de551b"
))'
```

如果命令输出 `true`，且传入的哈希值与第 1 步核对过的本地文件哈希值一致，则验签通过。

如果验签失败或命令执行异常，请根据以下情况排查：

- **返回 `false` 或提示参数错误**：检查哈希值、签名账户地址和签名是否正确、完整。
- **找不到 `node` 命令**：检查 Node.js 是否已正确安装。
- **找不到 `tronweb` 模块**：确认已安装 TronWeb，并在安装该模块的项目目录中运行示例。

**验签通过前，请勿运行该文件。**

### 历史版本签名信息 { #historical-version-signature-information }

按版本找到对应文件。`sha256sum` 是文件的 SHA-256 哈希值，`signature` 是对该哈希值生成的签名。

#### Odyssey-3.7

```text
FullNode sha256sum: 2fca93b09da4ac62641e03838e77fce99b4711ddb0c09aa91656c80fc9556d2e
FullNode signature: 21435e32131feb6d00ba8048df04e112e02569ec851064d8ecad2d4dd5da44b7628ddce16823dadfff6fd683fc58cee74964970621a845ee459e2c96a750de551b
SolidityNode sha256sum: fcdea8b3e511306218ba442fb0828f0413574012d646c39c212a59f6ba5844bc
SolidityNode signature: 6dcad6e02f17467e5cfebeefa0f9963da08e7da10feebefdec47d689fecc30f104c9b7f5e784b883e7ceb786fe55188356c42c306d727fb7819eed2a71f788361c
```

#### GreatVoyage-4.0.0

```text
FullNode sha256sum: d3f8f9fde64bdefaadae784d09de97172e5e8a3fe539217e12b89963983a530d
FullNode signature: e788dbaf2fe35f099f65b2403cfb0d7cbe7f4611f8c5ff8151e4bd84ae468d2e541043c9cde9e74500003027ae9f25cdda81a9bcd60abb45ca7a69f965f4dcc71c
SolidityNode sha256sum: adddf88423c6c31f1f25ed39b10779c24dd7cdcf37f2325c02b2f2ecfc97e1f6
SolidityNode signature: e3b9859f178f7851dedb7a0a8deb715e5f1e3af10b1064c36f2727ec2b8825510df4fd7b09d7d049204e5df3e8d5b87778e83a15ca96ce786f7977a6cb48bca91b
```

#### GreatVoyage-4.1.1

```text
FullNode sha256sum: 30e716b86b879af1e006c2b463903ae3835e239e32e2b01c2a1b903a153897fe
FullNode signature: 5faee65a448bb9aa77835992ca3d24e50d8a76b7934f80664ad38e83179c8114278fdef4494de7231f8e40de86461676a7aa4a54c795f4c692e91d90e156ec471b
SolidityNode sha256sum: 10a160181053b421109ecace74df5fc0f8860bc8a70181add65fd9a292c35a44
SolidityNode signature: 1d1413b13adf7778f9a720294eca066ac728ad636d166505276f5ff1f63973c100c04778f937f240f10107edb7de477604857867fc4dbdb68238169c978fc3da1b
```

#### GreatVoyage-v4.1.2

```text
FullNode sha256sum: 4ded44b6c1a3dbd25212e14ab413142b5463dcbf30a528f83ded529048542547
FullNode signature: 57a094c1b8a5ec301ef913eb718de2498b5695eb999530863df05252ba8919ba6866c8490e29d36f7dbf34537c898ece5ef0111efb134419c3a5fd6fc9ec03b81c
SolidityNode sha256sum: 3db36cadbd1f7641aafc8164983f28df4b7ceff8174e090327ed407012cf12cb
SolidityNode signature: d07604f6811cbed628dd6e5c07880c2fdd3025848fd5365925531c7748467d5228fea2e18326864acc27f3b51c73b364fa44c450d8ec4b5080a7ddb7566724701c
```

#### GreatVoyage-v4.1.3(Thales)

```text
FullNode sha256sum: c5fb99ad5b024bb7877118f30fb6065f6e6febd11a3cfa241521cbed73cca181
FullNode signature: d80ec371e791c4316925d80ff3400cf51b14c8a4d4c696b7817c517eb094823622932b45b9b37f9e9657513c3eddb1134fbbb1ee56727c0957e8a3b40c67409b1c
SolidityNode sha256sum: 4b941d71b561a8b2e0b97d7498823d900eaf287910eea1eaafc649f5aad14036
SolidityNode signature: f8a8e8d411b009d02986cad1e19e745f8107384a274f146bcae60c570111b13556ff9ab528eb5d1fb4734bd4ef488ade4038781d06ab6420e35f28be6135fe9b1c
```

#### GreatVoyage-v4.2.0(Plato)

```text
FullNode sha256sum:
bbf103432be016b582452137b4862140af15ccf7c5daa9be738450705317fdb8
FullNode signature:
326701699a5eb8d497eb454b5b74c1559961417fb6f262b4e6314052d73f5977312e0450937fa485236f51f706b434acf8659ce1325d704097c5748629e736ef1c
SolidityNode sha256sum:
1db544cbca9dc814683ccf9bef28f7d6ca4469289052230394aaf4e3bcd08615
SolidityNode signature:
47fea27df940db0d2a4c0abf6d06969882c027bc4f17449205a28ae5cd25b8ba5339e21f105fe1c25e799d0f4ffea64a15046b9baf5b54341411b5180da439011b
```

#### GreatVoyage-v4.2.1(Origen)

```text
FullNode sha256sum:
9888710c915a4027f1bc3dcb1d5d983e0c00d4c438f6fa307d412f62ff6862ea
FullNode signature:
6e7d8ef9d033ebf9213118b7511f4ecc5def97442844fbd34de3ef76dd417a0d45da3e2e70fc213475d7fc0a44df1c54732874d858ec980159c5dbffc975680a1c
SolidityNode sha256sum:
c70edffa3022e9c25bf845ee978e3500c3ada89b473d895a715acf1738b83f10
SolidityNode signature:
0e366acce33bb7c6b02fa143a57d9380c94d3513a9fba8692efe2862a8f7df93156edbddd075f1844f2f81398b14f2db6a03e21f0f6b8ab25649fae4dc16ae731b
```

#### GreatVoyage-v4.2.2(Lucretius)

```text
FullNode sha256sum:
8a7f8143b3351ea6b5d8e3dfc857b09256d363d4907ba3ab0288f67f77c2a58f
FullNode signature:
71c6300ace5cbf16d78a32aa4602c3f129cb768e32acffaecd17b4134b5955bf37efda1d27025e894e521184a21174e5eddf4e7d1f86761657827795cbddfcfd1c
SolidityNode sha256sum:
2d0d5334a232b7b74df8ed3211d9e0ac957894f81e9172010732f2159da261ad
SolidityNode signature:
0696f8cb3c65324c4b04f9ecf89d939bf7e1b955144e3fe75eeca6bd4c639e463afbe24e31ae38a6889d4d0649ae03fafeeb7c337b34a36fbac33962f64651671b
```

#### GreatVoyage-v4.2.2.1(Epictetus)

```text
FullNode sha256sum:
8bd040a8db16ccba3e957ed3558b82d145928153a53f9688302849658a72f9bc
FullNode signature:
3137a8ba8fa5556e4c4a7597aec8f5f46ebb79a64edcf9e2925d2e3314afde3e0f42fd4080e5e4f4d3d1eff263d30478b0322e6dbcc71c43b534f614004b5c561b
SolidityNode sha256sum:
ee8abd39732e4901828a61124880f1d2eab62f7f3d97150f1e1921bf7da10e54
SolidityNode signature:
092b08184677449dd283a31cc486f994166cd9f5ad312a9c80d3e06689ec540774ac9a1334dffeb6412039ed70ee912ead39c4025dd69b688ea9df4dd831b5771c
```

#### GreatVoyage-v4.3.0(Bacon)

```text
FullNode sha256sum:
b5e993800cea5ca040758dd6b3c7438def03cbf1358468beb76ea45399a59298
FullNode signature:
8da6ac58129d78d948810e4bc7372dd8aef5232bfbc4c33ad8fb21e88314e3d97dd77509e0f03a98da32679495152ccd4a9d07541589822e5cf5d3d4f61877191b
SolidityNode sha256sum:
446a4736901958a450e4e95aaca99a63957163854fb32d25eed84600e6996668
SolidityNode signature:
c27ffde8ce88ee14689e15a9d5c3fb2d2a9d180ea43b45046131df8ac5481fae2588621b395ad7031ed49d65ddd020b3ce084537e3f527d8a5a979f8c65265561c
```

#### GreatVoyage-v4.4.0(Rousseau)

```text
FullNode sha256sum:
bf7f962846f75139dd89ac6da32074cad33b2e172c0749abbed8773cc1ab1a37
FullNode signature:
56ed97f3451e3d731f799bad952750d56aa78a9a91a2688b4d6b956328ede7e01bae78037ad6ef1f9c682b566e954dfb958271f006e5cf0dcace5768d76fda6e1b
SolidityNode sha256sum:
9dac37763ddf75c07335ec070f837b63ee46b698066dd25c4756ad40f8750d5f
SolidityNode signature:
cc4325c085719e3e5045b5c6c2553d7adc9c735419618f7afad06c3a532da0ed46906ae9b2dadb15d7f94150268d5ecdc7fd2741693991586d50da30a8d917071b
```

#### GreatVoyage-v4.4.1(Protagoras)

```text
FullNode sha256sum:
4a32918849dc8a7fedcb637ff4939389363726cb16c6a581e39253260668ee04
FullNode signature:
fd747f61705ef045143bd2d55b278ca347904323711e2e86b11cf1dd203f198443ab1a399767a570005bd5b2ea283187ccc41557ffb79c959b018e8d798b96f81c
SolidityNode sha256sum:
b6a06d3b19f41591bd8c01f35e78b316ab8e9ad4c0740128fc95ba52d3106f34
SolidityNode signature:
d2836bda30fd25c89494ae7a12b5357bc9e725c9e2c655fb0a9158a4bee881693ea869defe650b0b4f190458a5268f1c121e73c8305cc81a408e62fca0d234c51b
```

#### GreatVoyage-v4.4.2(Augustinus)

```text
FullNode sha256sum:
70eba12350fa21e1b261927093090e7bdf0765592d19433c594149bd3707ef0a
FullNode signature:
14430f463e6fab3dd247aca6267b6aaf2f1869b455d95aee297208bd1561c6c67559d9c535e63e74bbef604141cc4ceec78367a75e6ca4d4ceb6513019329c9b1b
SolidityNode sha256sum:
f08438e093cc1091859f0ee9dbc7e79b0d5d9068facd4e6485374baa3acf59d1
SolidityNode signature:
f3935dfe4af9601cf102c975ed2eebbd4b42160e8746c0d0b21ffbd2fbd4b6f374257b1bc0e948909a9ef343d2cc70671961c8f7a992b6cd123f9ad3c8c323391c
```

#### GreatVoyage-v4.4.3(Pythagoras)

```text
FullNode sha256sum:
c07637a1a4a9a289218554f4714caef90032e267b068411c7dd818d4af45e39f
FullNode signature:
2bf8d65adf556fe2c04b739c1f4e6e73058914cf642a7806ff85e57be2ff122e35cbf3d67b0bc8bad4fb827198ffd8e06f60111a167ecb0b3db0d8e571b8c67b1c
SolidityNode sha256sum:
64f4614160b9330d0a9e984686b66fa16e9aecf7ae16e32b8cc7c32f52694eef
SolidityNode signature:
dc0f910555a23667d682a6775588de90592ede44f76a32b12ea8f89fa7dcc937274cc3a44b20da49726323cc9f476d42caa318c338858474f02bf98cc398bca81c
```

#### GreatVoyage-v4.4.4(Plotinus)

```text
FullNode sha256sum:
0264d382489dae5bf1d340030c1892b0a7aeb9364cb9380c034e159c9eb9a269
FullNode signature:
70cdece8c3510ce4d7d84d5d2c8b53895397c0134d73d681b6b41d4de80d74ce2c2760fdf080ff0ce8c0989246377fca529cb1a2e85e1936755abef4be64f0971b
SolidityNode sha256sum:
b58e7b8b0f97eb2a7a0ce5c5aeb2ce070192ca82c96adc8568aabe4f3407d873
SolidityNode signature:
26da2e507bbd7e82e0170039cc1c0e42332fb2dfc755aeb385240f0a93125b6c0f1e943ccf1a4e9bfec7fdd4d8a26375a38e030e0b8b69af3e2c181bf08444111b
```

#### GreatVoyage-v4.4.5(Cicero)

```text
FullNode sha256sum:
8115e887e5af5768e8ab967f8e7bc024af94bda31be7f3dbc30934b42489d988
FullNode signature:
1a02f26eb6065efe5697123528f32ea352d813f9e5acf5936407ad8899c4019539e31b257cafe34b9f8045602f5a4f381b3dd8252a30bb9daf52aeeb078b54711b
SolidityNode sha256sum:
95884a07dcbb1531ec7ae20b7162cab3bb9c4bd2e300447c01c4772e02b24a20
SolidityNode signature:
8adab9501bbb2a3d9f3055c91e819f86081df9b92228a86afb7f0a27165a42690dbeb50f0f1fd1f7180b51809a291c5ff3860e49f888cf0ba87b401d3dda6e271c
```

#### GreatVoyage-v4.4.6(David)

```text
FullNode sha256sum:
eaf213f6e6cd9913f9f27bf72a42209c1a0f0fce9841c1d6bd680d879d7d6f85
FullNode signature:
064abe833436b3a2e9b66406abf81d12a20f9d28ef669abe7c87c0d750e58cf10c1e65de6fbd0fc368022f93e4c330b42ea9775ead91962480436985c90ad3b11c
SolidityNode sha256sum:
c3e9ccc1a4d2aac4c081ae01db86a0901b6f3506e3f8a953315e47ae274a98c1
SolidityNode signature:
a03d5d6f0e6c6b869f2e545d8c3ff8a4fed569508e9abe4219271d8bf25dfb015e242add8fd2ab6b8b412dd6b393639517957877e8eb7c07ff43a1351a88d62f1b
```

#### GreatVoyage-v4.5.1(Tertullian)

```text
FullNode sha256sum:
db3c75d7854dcf241558c2942b9a582f478c00a88b6f7a7e5ff8a653a8d4c59a
FullNode signature:
61ba205f28c3bc7fa228c27e4e3b4d460ef4fad75ca1d38d82540d45eea2d3d720196b607cd45c560db7a749d05bfe8089c61fba5843e98d61fec90f1591f2861b
SolidityNode sha256sum:
537a81bd781d416229de5e0875247160f2569c378c8eed703203d0acca5be5f1
SolidityNode signature:
a736f9de5425562a2af188c547245f9b4da6d793728bc767242e3df75fa104f61ce978b62fc5cea7f6008bdb51faa9510ff5633702cdb1ddca29cb06a18920d21c
```

#### GreatVoyage-v4.5.2 (Aurelius)

```text
FullNode sha256sum:
60e959ccde3ff90c10b503bb25edf37684845e358df2ad64b2b330712b30c177
FullNode signature:
f2f4b6050e639047857c5b5331eb006dcc9c1e0427bac4ae3d934f7436080785472ead691aa16e6a5aed3c2932fb279ce8ab3580449071b878e0d31fdf01f0371c
SolidityNode sha256sum:
4783b8abef12a6c7b8319f3e8960c1d3126edcc521ac1fc3429fe2870cab91b0
SolidityNode signature:
afb5db2467ce9f5445679df53e2fecfaed3c4a2d0ca2ba88b65e621aa2d37a9e6aab06b30052a9381087d0164cb5c347d710b2b1c59e6f7c7107deacfd1cfc961b
```

#### GreatVoyage-v4.6.0 (Socrates)

```text
FullNode sha256sum:
598589d428085e25c838552970844b0ba00248ad92873bd2ad25b35f37db7a5b
FullNode signature:
d3bcfa1bea64b7e58cb94603563cb0c5e47bc20316f61b0dfc966fb64ae846f21b8f917a63328416993f524f4de55ddf5083f163b1fe1b811a9a6f4532725c8e1c
SolidityNode sha256sum:
ee37a425a84677063b6ea44ed073b8260e336586a61debc10ce0b1544bf7db6a
SolidityNode signature:
332c273ef1cdae8dc39c76a83b38750a74b3dd1b915e49698e4ae6870cfed49a1449e8d8db995c7a6be2295e2603efedb0f3e8e906ac7681583c5023b28a521d1b
```
