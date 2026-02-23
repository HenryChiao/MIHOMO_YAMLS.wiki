## 一、TUN 透明代理

### 什么是 TUN？

TUN 模式通过创建虚拟网卡，在**系统层面**接管所有流量。不需要应用程序支持代理协议，游戏、命令行工具（git、curl）、任何网络程序都会自动走代理，是目前最彻底的代理方式。

**前置条件：** 需要管理员 / root 权限运行 mihomo。

```yaml
tun:
  enable: true
  stack: mixed              # 协议栈：mixed（推荐）/ system / gvisor
                            # system：速度最快，兼容性最好，内存最低
                            # gvisor：用户态网络栈，UDP 支持更好，但性能略低
                            # mixed：TCP 走 system，UDP 走 gvisor，均衡之选
  device: mihomo            # 虚拟网卡名称（可自定义，Linux 下常见 tun0）
  dns-hijack:
    - "any:53"              # 劫持所有发往 53 端口的 DNS 请求
    - "tcp://any:53"        # 同时劫持 TCP 的 DNS
  auto-detect-interface: true   # 自动识别出口网卡（推荐）
  auto-route: true              # 自动配置系统路由表（TUN 接管全流量的关键）
  strict-route: true            # 严格路由：防止流量绕过 TUN（会影响某些 VPN 场景）
  mtu: 9000                     # MTU，适当提高减少分片（以太网推荐 1500，虚拟网络可更高）

  # 以下 IP 段排除在 TUN 之外（直接走本机网络）
  route-exclude-address:
    - "192.168.0.0/16"
    - "10.0.0.0/8"
    - "172.16.0.0/12"
    # 如果使用 ZeroTier / Tailscale 等内网穿透，把对应网段也加进来

  # gso: true               # 通用分段卸载（仅 Linux，可提升 UDP 性能）
  # gso-max-size: 65536
```

**三种协议栈速查：**

| 协议栈 | TCP 性能 | UDP 性能 | 内存占用 | 推荐场景 |
|--------|----------|----------|----------|----------|
| `system` | ⭐⭐⭐ 最快 | ⭐⭐ | 最低 | 日常主力 |
| `gvisor` | ⭐⭐ | ⭐⭐⭐ 最好 | 最高 | UDP 密集场景 |
| `mixed` | ⭐⭐⭐ | ⭐⭐⭐ | 居中 | **推荐，均衡** |

**TUN + Sniffer 必须同时开启：** TUN 模式拿到的是 IP 地址（因为流量在 IP 层就被截获了），没有域名信息。嗅探器负责从流量的应用层内容（TLS SNI、HTTP Host 等）中提取真实域名，再把这个域名映射回规则匹配。如果不开嗅探，基于域名的规则在 TUN 模式下几乎全部失效。

---
