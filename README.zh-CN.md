# 在 macOS 上让 Tailscale 与全隧道企业 VPN 共存

*[English](README.md) | 中文*

当一个全隧道企业 VPN 客户端(那种会抢占默认路由、以 macOS Network Extension
形式运行的)连接后,Tailscale 经常会挂:peer 不可达、`tailscale ping` 超时、
客户端卡在 `NoState` / "hasn't received a network map" 错误。

本文记录这个问题的**真正根因**(和大多数教程的假设不一样),以及一套可复现的修法
——既不用断开 VPN,也不用在路由表层面和它硬刚。

> 这里的 VPN 泛指任何安装 macOS `NEPacketTunnelProvider` 的全隧道客户端。
> 以下行为在某款此类客户端上观察到,但适用于所有相同架构的 VPN。

---

## TL;DR

流行的解释——"VPN 抢走了 Tailscale 的 `100.64.0.0/10` CGNAT 路由"——是**烟雾弹**。
真正的杀手是 VPN 的 **IPv6 黑洞默认路由**。

修法分三步:

1. **用 userspace-networking 模式跑 Tailscale** + SOCKS5 代理,它不碰路由表,
   因此根本不会和 VPN 抢路由。
2. **在 `/etc/hosts` 把 `controlplane.tailscale.com` 钉死到 IPv4**,让控制面
   bootstrap 不再走 IPv6 进黑洞。
3. **持续删掉 VPN 的 IPv6 默认路由**,让 `tailscaled` 停止尝试(并失败于)IPv6
   DERP 中继,转而回退 IPv4。

---

## 症状

VPN **断开**时,Tailscale 正常:

```bash
route -n get <PEER_TAILSCALE_IP>     # interface: utun10  (Tailscale)
tailscale ping <PEER_TAILSCALE_IP>   # pong
```

VPN **连接**后:

```bash
route -n get <PEER_TAILSCALE_IP>     # interface: utunN   (VPN 隧道)
route -n get 100.100.100.100         # interface: utunN
ping <PEER_TAILSCALE_IP>             # 超时
tailscale ping <PEER_TAILSCALE_IP>   # 超时 / 不稳
tailscale status                     # Health: hasn't received a network map ...
```

## 哪些做法没用(以及为什么)

下面是常见建议,每一个都失败了:

| 尝试 | 失败原因 |
|---|---|
| 静态路由 `100.64.0.0/10 -> utun10` | VPN 的 Network Extension 会按时**重装**自己的路由、删掉你的。 |
| host 路由 `<PEER_IP>/32 -> utun10` | 就算 overlay 路由抢赢了,Tailscale 的**底层**(到 peer 真实 endpoint 的 WireGuard UDP)仍要出公网;而下面那个更深的问题没被解决。 |
| 删掉 VPN 的 `100.64/10 -> utunN` | 几秒内被重装。 |
| PF `route-to utun10` | VPN 可能还跑了 `NEFilterDataProvider` 内容过滤层(在 PF 之上);路由决策没被改变。 |
| 改 VPN 客户端 profile | split-tunnel 是 VPN 集中器**服务端强制**的,客户端 profile 改不动。 |
| **PF `block return out inet6`** | **没用** —— 见下文"PF 此路不通"。 |

## 根因

两个独立的故障,都源于 VPN 对 IPv6 的处理:

1. **控制面走 IPv6。** `controlplane.tailscale.com` 有 AAAA 记录,macOS 优先 IPv6。
   VPN 装了一条 IPv6 **默认路由指向黑洞**(它声称"丢弃所有 IPv6"却仍占着这条路由)。
   于是控制面 HTTPS 请求进了虚空 → `NoState` / 拿不到 netmap。

2. **DERP 走 IPv6。** 中继服务器同理。`tailscaled` 绑定 VPN `utunN` 上的 link-local
   地址、往 DERP 的 IPv6 地址写 → `write: socket is not connected` → 隧道永远建不起来。

关键点:这台机器**根本没有任何全局 IPv6 地址**——但 `tailscaled` 仍然*尝试* IPv6,
因为**存在一条 IPv6 默认路由**。`tailscaled` 是否使用 IPv6,取决于**路由是否存在**,
而不是数据包是否真能通。

> CGNAT 路由抢占确实存在,但无关紧要:userspace 模式彻底绕开它,而 IPv6 问题修好后,
> 连接就能正常建立。

## 修法

### 0. 前提:确认 VPN 放行一般 internet

```bash
curl -s -m 8 ifconfig.me     # VPN 连着时能返回 IP 吗?
```

能拿到 IP,说明 VPN 是全隧道**但放行 internet 流量**——好,WireGuard 的 UDP 能出去。
如果这步失败(VPN 锁死所有 internet),那 Tailscale 在 VPN 连接时无解,本文帮不上;
你需要让 VPN 管理员在服务端做 split-exclude。

### 1. 把控制面钉到 IPv4

`tailscaled` 用系统解析器解析控制面主机名,所以 `/etc/hosts` 有效(DERP 则无效——见下文)。

```bash
# 自己解析当前 IPv4,anycast IP 会变:
dig +short controlplane.tailscale.com A
# 钉其中一个:
sudo sh -c 'echo "<CONTROLPLANE_IPV4> controlplane.tailscale.com" >> /etc/hosts'
```

### 2. 用 userspace 模式 + SOCKS5 跑 Tailscale

装开源 CLI 守护进程(如 Homebrew:`brew install tailscale`)——**不要**用 App Store
的 GUI 版,它强制 kernel 模式。

```bash
mkdir -p "$HOME/.tailscale-userspace"

/opt/homebrew/bin/tailscaled \
  --tun=userspace-networking \
  --socks5-server=localhost:1055 \
  --outbound-http-proxy-listen=localhost:1055 \
  --statedir="$HOME/.tailscale-userspace" \
  --socket="$HOME/.tailscale-userspace/tailscaled.sock" &

/usr/local/bin/tailscale --socket="$HOME/.tailscale-userspace/tailscaled.sock" \
  up --accept-routes
# 跟着授权链接登录一次
```

这个模式不创建 `utun`、不写路由,所以不可能和 VPN 冲突。你的应用通过 `localhost:1055`
的 SOCKS5 代理访问 tailnet。

### 3. 抑制 VPN 的 IPv6 黑洞路由

这一步让 DERP(进而 NAT 穿透)能工作。VPN 会重装这条路由,所以我们持续删——但**只在**
IPv6 默认路由指向 `utun*`(VPN)时才删,这样物理网卡上真实的 IPv6 默认路由不受影响。

`ipv6-suppress.sh`:

```bash
#!/bin/bash
while true; do
  iface=$(/sbin/route -n get -inet6 default 2>/dev/null | awk '/interface:/{print $2}')
  case "$iface" in
    utun*) /sbin/route -n delete -inet6 default >/dev/null 2>&1 ;;
  esac
  sleep 3
done
```

用 root LaunchDaemon 运行它(`KeepAlive`、`RunAtLoad`)。一旦 `tailscaled` 建好了
IPv4 的 DERP/直连路径,即使 VPN 重新加回 IPv6 路由,这些连接也会**持续存活**,因为
已有的 IPv4 连接不依赖那条路由。

### 使用

让任何客户端走 SOCKS5 代理。SSH 为例:

```sshconfig
Host my-peer-vpn
  HostName <PEER_TAILSCALE_IP>
  User <user>
  ProxyCommand nc -X 5 -x localhost:1055 %h %p
```

```bash
ssh my-peer-vpn
```

用 peer 的 Tailscale **IP**,不要用 MagicDNS 名字——MagicDNS(`100.100.100.100`)
同样被 VPN 抢走了。

## PF 此路不通(别浪费时间)

一个很自然的想法:用 PF 阻断出站 IPv6,让连接*快速*失败,逼 `tailscaled` 回退 IPv4:

```
block return out quick inet6 all
```

**这没用。** `tailscaled` 仍然选 IPv6,因为 IPv6 默认*路由*还在——它根本走不到
"连接失败,试 IPv4"那个能禁用 IPv6 选择的阶段。丢包只会让同样的 `socket is not
connected` 报错循环出现。**改变 `tailscaled` 决策的是删路由,不是丢包。**

## 验证

```bash
TS=/usr/local/bin/tailscale
SOCK="$HOME/.tailscale-userspace/tailscaled.sock"

$TS --socket="$SOCK" ping <PEER_TAILSCALE_IP>
# pong from <peer> via <SERVER_PUBLIC_IP>:41641 in ~300ms   (直连,无中继)

$TS --socket="$SOCK" netcheck
#   * IPv4: yes
#   * IPv6: no, but OS has support   <-- 现在已正确禁用
```

## 备注

- VPN **断开**时,GUI 版 Tailscale(kernel 模式)照常工作;userspace 守护进程纯粹
  用于 VPN 连接的场景,可以共存(只是在 tailnet 里多显示一台设备)。
- IPv6 抑制器只在 IPv6 默认路由指向 `utun*` 时才动作,所以 VPN 断开时它是 no-op。
- 如果你的 VPN 管理员能为 `100.64.0.0/10` 和 `100.100.100.100/32` 加 **split-exclude**,
  那才是干净的官方修法,上面这一切都不必要。本文是给你**无法控制 VPN 集中器**时用的。

---

*按现状提供。请根据你的机器调整接口名和路径。*
