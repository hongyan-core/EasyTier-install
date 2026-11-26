# EasyTier 安装脚本（本地定制仓库）

本仓库只保留定制安装脚本和许可证，**不包含 EasyTier 源码**。二进制包直接取自 GitHub 官方 Releases。

源码、文档和问题反馈请访问官方代码仓库：<https://github.com/EasyTier/EasyTier>

- 官方文档：<https://easytier.cn/>
- 官方预编译包（安装脚本的下载源）：<https://github.com/EasyTier/EasyTier/releases>

## 本仓库内容

| 文件 | 说明 |
| --- | --- |
| `install.sh` | Linux 安装 / 更新 / 卸载，支持五种模式 |
| `LICENSE` | 许可证，见文件原文 |

## 五种安装模式

| 模式 | 说明 | 建 TUN | 监听端口 | 配置 / 服务 |
| --- | --- | --- | --- | --- |
| `relay` 中继 | 不建 TUN，只转发流量，几乎零特权 | 否 | 是 | `default.conf` / `easytier@default` |
| `client` 客户端 | 建 TUN 加入网络，连接中继，不监听 | 是 | 否 | `client.conf` / `easytier@client` |
| `hybrid` 混合 | 建 TUN 加入网络，同时监听端口给其他节点中继 | 是 | 是 | `hybrid.conf` / `easytier@hybrid` |
| `forward` 中继+端口转发 | no_tun 加入虚拟网络，低端口监听并转发到虚拟 IP | 否 | 是 | `forward.conf` / `easytier@forward` |
| `oneway` 单向客户端 | no_tun 加入虚拟网络，不监听端口，可被虚拟网访问，靠 `port_forward` 主动访问别人 | 否 | 否 | `oneway.conf` / `easytier@oneway` |

一键卸载使用独立命令 `./install.sh uninstall`，**不经过安装流程、不询问网络名等安装参数**：停止所有 `easytier@*` 实例，清理服务文件、软链、udev 规则和安装目录。卸载时会询问是否同时删除 `easytier` 系统用户，默认保留；非交互环境可用 `--remove-user` 删除、`--keep-user` 保留。

脚本安装时按模式最小化询问，**业务参数没有预设默认值**：

- 所有模式：选择模式、输入网络名、端口。
- 客户端 / 混合 / 端口转发 / 单向客户端：再输入网络密钥、中继节点地址，并选择 DHCP 或静态 IP（选静态 IP 时再填虚拟 IP）。no_tun 节点自身也需要虚拟 IP，否则无法稳定学习到转发目标的路由。
- 端口转发和单向客户端的具体 `[[port_forward]]` 规则不在安装时录入，安装完成时会打印配置模板，按需追加到 `forward.conf` / `oneway.conf` 后重启服务。单向客户端默认不监听端口，只能被虚拟网访问；要主动访问别人必须配置 `[[port_forward]]`。
- 如果 `forward` 节点就部署在中继服务器本机，必须删除 `forward.conf` 中的两段 `[[peer]]`（或改成另一台中继的地址），否则会连接自己并报 `peer id conflict, are you connecting to yourself?`。

实例名、hostname、machine_id、TUN 设备名由脚本按模式自动生成，无需输入。

需要自动化时可用 `--mode`、`--network-name`、`--version`、`--ipv4`、`--dhcp` 等参数，详见：

```bash
bash install.sh help
```

## 安装

```bash
curl -fsSL "https://git.rao.jx.cn/hongyan/EasyTier/raw/branch/main/install.sh" -o /tmp/easytier-install.sh
sudo bash /tmp/easytier-install.sh install
```

其他命令：

```bash
sudo bash /tmp/easytier-install.sh update      # 从 GitHub 官方 Releases 更新
sudo bash /tmp/easytier-install.sh uninstall   # 卸载
```

脚本需要 root 运行，依赖 `curl` 与 `unzip`。默认安装目录 `/opt/easytier`，配置在 `/opt/easytier/config/`，服务实例名取决于所选模式。

```bash
systemctl status easytier@default     # 或 easytier@client / easytier@hybrid / easytier@forward
journalctl -u easytier@client -n 50 --no-pager
```

脚本会创建专用用户 `easytier`，二进制归 `root:root`，只把配置与日志目录交给运行用户；客户端/混合模式加 `CAP_NET_ADMIN` 并放行 tun 设备；端口转发模式是 `no_tun`，只需 `CAP_NET_BIND_SERVICE`，使专用用户能监听 1024 以下端口，通过用户态协议栈把流量送进虚拟网。systemd drop-in 与 `setcap` 都会按模式设置对应 capability。

## 各模式的 systemd 运维命令

同一台机器脚本只保留一个实例；如需换模式，先停旧实例再重新用另一种模式安装。

| 模式 | 服务名 | 配置文件 |
| --- | --- | --- |
| `relay` | `easytier@default` | `/opt/easytier/config/default.conf` |
| `client` | `easytier@client` | `/opt/easytier/config/client.conf` |
| `hybrid` | `easytier@hybrid` | `/opt/easytier/config/hybrid.conf` |
| `forward` | `easytier@forward` | `/opt/easytier/config/forward.conf` |
| `oneway` | `easytier@oneway` | `/opt/easytier/config/oneway.conf` |

把 `SERVICE` 换成上表里的服务名即可：

```bash
SERVICE=easytier@client

systemctl status "$SERVICE"
systemctl start "$SERVICE"
systemctl stop "$SERVICE"
systemctl restart "$SERVICE"

# 开机自启 / 取消自启（安装时已 enable）
systemctl enable "$SERVICE"
systemctl disable --now "$SERVICE"

# 日志
journalctl -u "$SERVICE" -n 50 --no-pager
journalctl -u "$SERVICE" -f

# 查看所有实例
systemctl list-units 'easytier@*' --all
systemctl list-unit-files 'easytier@*'
```

改完配置后必须 `systemctl restart "$SERVICE"` 才生效。卸载用 `./install.sh uninstall`，它会停掉所有 `easytier@*` 实例。

## no_tun 与虚拟 IP 的访问关系

`ipv4` / `dhcp` 是给节点在 EasyTier 虚拟网里分配地址；`no_tun` 只是不创建内核 `tun0`、不把虚拟网段写进系统路由表。两者互不影响：no_tun 节点同样可以有虚拟 IP、可以被 ping。

| 能力 | no_tun（`relay` / `forward` / `oneway`） | 建 TUN（`client` / `hybrid`） |
| --- | --- | --- |
| 被其他节点用虚拟 IP ping / 访问 | 可以 | 可以 |
| 本机任意程序直接访问 `192.168.199.x` | 不行（流量走宿主物理网络） | 可以（走 `tun0`） |
| 本机端口经 `[[port_forward]]` 转发到虚拟 IP | 可以 | 可以 |
| 需要 `CAP_NET_ADMIN` / `/dev/net/tun` | 不需要 | 需要 |

验证本机有没有走 TUN：

```bash
ip route get 192.168.199.3
```

如果输出不是经过 `tun0`，说明本机普通程序不会自动走虚拟网。

**其他机器怎么访问这台节点上的服务：**

- 已加入虚拟网的机器：直接用这台节点的虚拟 IP，例如 `curl http://192.168.199.2:8080`。服务需在节点上监听（建议 `0.0.0.0:8080`）。
- 公网或未加入虚拟网的机器：只能访问 `[[port_forward]]` 里声明并放通防火墙的端口。若要暴露节点自身的服务，把 `dst_addr` 写成该节点自己的虚拟 IP，例如：

```toml
[[port_forward]]
bind_addr = "0.0.0.0:8080"
dst_addr = "192.168.199.2:8080"
proto = "tcp"
```

然后 `systemctl restart easytier@forward`，并在 `ufw` 和云安全组放行 `8080/tcp`。`dst_addr` 必须是虚拟网 IPv4:端口，不能写公网 IP 或域名。

## 二进制来源

`install.sh` 通过 GitHub API 获取 release：不传 `--version` 时默认使用官方 `main` 分支的 nightly 构建（当前资产如 `easytier-linux-x86_64-v2.7.1.zip`）；如需固定稳定版本（例如中继与客户端版本一致），使用：

```bash
sudo bash /tmp/easytier-install.sh install --version v2.6.4
sudo bash /tmp/easytier-install.sh update --version v2.6.4
```

遇到 GitHub API 限流时可传 `--token <GitHub token>`。

## 许可证

见仓库 [LICENSE](LICENSE) 文件。EasyTier 源码版权归官方项目所有，本仓库仅提供定制安装脚本。
