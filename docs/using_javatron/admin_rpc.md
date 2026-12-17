# Admin JSON-RPC

FullNode 运维人员无需重启节点，即可查看连接、管理主动连接列表和封禁 IP 地址。您可以通过 Unix 域套接字（IPC）或专用 HTTP 接口 `POST /admin` 调用管理方法。两种访问方式默认均关闭，且独立于 `/jsonrpc` 路径下的[公共 JSON-RPC API](../api/json-rpc/index.md)。

在本机管理节点时，建议使用 IPC。请在[节点配置](configuration.md)中仅开启所需的访问方式，并重启节点使配置生效。

## 通过 IPC 连接 { #connect-over-ipc }

```hocon
node.admin.ipc {
  enable = true
  socketDirectory = ""
}
```

将 `socketDirectory` 留空可使用节点的输出目录，也可以指定 POSIX 文件系统上已有目录的绝对路径。应确保只有运行节点的用户或可信管理员能管理该目录。

节点启动时会创建 `<socket-root>/ipc` 子目录。如果该子目录已存在，节点将无法启动。完整路径 `<socket-root>/ipc/<pid>.sock` 编码后的长度不能超过 100 字节。

请使用运行节点的用户账号执行以下命令。将 `SOCKET` 设为[节点日志](logging.md)中 `IpcService started, listening on` 后显示的路径。节点重启后，该路径可能会变化。

```bash
SOCKET=/srv/tron/output-directory/ipc/12345.sock
java -jar FullNode.jar --attach "$SOCKET" --exec "admin_listActivePeers text"
```

该命令列出已连接的对等节点及其同步状态。如需以 JSON 格式输出，请省略 `text` 选项。

如需进入交互式控制台，请执行 `java -jar FullNode.jar --attach "$SOCKET"`。输入 `help` 查看命令列表，输入 `exit` 退出。`--exec` 必须与 `--attach` 一起使用，`--attach` 不能与 `-c` 或 `--config` 同时使用。

### IPC 目录已存在时如何处理 { #if-the-ipc-directory-already-exists }

如果残留的 `ipc` 目录导致节点启动失败，请先暂停自动重启，确认没有运行中的节点使用报错信息中指定的目录。仅删除确认已不再使用的套接字文件，再删除已清空的 `ipc` 目录。重启节点并验证连接正常后，再恢复自动重启。切勿在启动脚本中无条件删除 `ipc` 目录。

## 通过 HTTP 连接 { #connect-over-http }

!!! warning "Admin HTTP 未内置身份验证机制"
    请保留默认的回环地址。任何能访问该接口的用户都可以更改对等节点连接和持久化的 IP 封禁列表。如需远程访问，请将访问范围限制在可信的管理网络内，并在 java-tron 外部实施访问控制。

```hocon
node.admin.http {
  enable = true
  listenAddress = "127.0.0.1"
  port = 8575
  virtualHosts = ["localhost"]
}
```

`virtualHosts` 用于限制 HTTP 请求中的主机名，无法验证客户端身份。接口也接受 `127.0.0.1` 等 IP 地址。

以下只读请求可列出已连接的对等节点。

```bash
curl -sS http://127.0.0.1:8575/admin \
  -H 'Content-Type: application/json' \
  --data '{"jsonrpc":"2.0","id":1,"method":"admin_listActivePeers","params":[]}'
```

## 选择对等节点管理操作 { #choose-a-peer-operation }

`endpoint` 和 `ip` 均不支持域名。`endpoint` 需填写 IP 地址和端口，例如 `192.0.2.10:18888` 或 `[2001:db8::1]:18888`。要断开已有连接，请使用 `admin_listActivePeers` 返回的 `remoteAddress`。`ip` 只能填写 IPv4 或 IPv6 地址，不能带端口。

在 IPC 控制台中，将参数写在命令之后。在 JSON-RPC 请求中，将参数放入 `params` 数组。IPC 和 Admin HTTP 均不支持批量请求。

| 方法 | 参数 | 作用 |
|---|---|---|
| `admin_listActivePeers` | 无 | 列出当前入站和出站连接、连接数量及同步统计信息。 |
| `admin_addPeer` | `endpoint` | 添加主动连接的目标节点，不会将其 IP 设为可信地址。如果该 IP 已被封禁，则返回 `success: false`。 |
| `admin_removePeer` | `endpoint` | 从主动连接列表中移除目标节点，并断开与指定 IP 和端口匹配的连接。 |
| `admin_disconnectPeer` | `endpoint` | 断开与指定 IP 和端口匹配的所有连接。主动连接列表保持不变，因此双方仍可重新建立连接。 |
| `admin_blockIp` | `ip` | 断开与该 IP 的现有 P2P TCP 连接，并阻止建立新的入站和出站 P2P TCP 连接。封禁在重启后仍然生效，不影响 UDP 节点发现和 API 流量。 |
| `admin_unblockIp` | `ip` | 从持久化的封禁列表中移除该 IP。 |
| `admin_listBlockedIps` | 无 | 列出每个被封禁的 `ip` 及其封禁时间 `blockedAtMillis`（Unix 时间戳，单位为毫秒）。 |

通过管理接口对主动连接列表所做的更改仅在本次运行期间生效。如需在重启后保留更改，请修改 [`node.active`](connecting_to_tron.md#active-connection-active-peers)。将对等节点加入 `node.active` 后，节点还会在接收入站连接时将该对等节点的 IP 视为可信地址。`admin_removePeer` 不会撤销该信任。

当 `node.dynamicConfig.enable = true` 时，请通过配置文件修改主动连接列表。此时 `admin_addPeer` 和 `admin_removePeer` 均返回 `success: false`。

封禁列表最多可包含 10,000 个 IP 地址。达到上限后，使用 `admin_blockIp` 封禁新的 IP 地址会返回 `success: false`。

## 解读响应 { #interpret-the-response }

- **HTTP 或自定义 IPC 客户端** — 检查 JSON-RPC 响应中是否包含 `error` 字段，即使 HTTP 状态码为 `200` 也要检查。如果修改节点状态的操作返回了 `result`，请检查 `result.success`，失败时查看 `result.errorMessage`。
- **FullNode `--exec`** — 解析输出前先检查退出码。在 JSON 模式下，命令执行成功时客户端仅输出 `result` 的内容。执行失败时（包括返回 `success: false` 的情况），客户端将原因写入标准错误流，并以退出码 `1` 退出。如果请求超时，请先检查当前状态再重试。

`changed` 表示主动连接列表或封禁列表是否发生变化。请单独检查 `disconnectedCount`。即使 `changed` 为 `false`，也可能已断开连接。
