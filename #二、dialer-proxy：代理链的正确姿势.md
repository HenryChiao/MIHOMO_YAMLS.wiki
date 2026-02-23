## 二、dialer-proxy：代理链的正确姿势

### relay 已废弃，请用 dialer-proxy

`relay` 类型的 proxy-group 在官方文档中已明确标注"即将废弃"，且存在 mux 多路复用场景下的问题。**现在正确的代理链写法是 `dialer-proxy`**，它写在 proxy 节点的配置上，而不是 proxy-group 类型。

### dialer-proxy 的原理

```
内核 ─── 落地节点(出口) ──→ 前置节点包装 ═══ 前置节点 ══→ 落地节点服务端 ─→ 目标
```

最终效果：
- 目标网站只看到**落地节点**的 IP
- 你的宽带运营商只看到你在连接**前置节点**
- 前置节点只知道它在帮你连接落地节点

### 场景一：用订阅节点作为前置，连接自建 VPS

```yaml
proxies:
  # 你自己在 VPS 上搭建的落地节点（出口 IP 是你 VPS 的 IP）
  - name: "我的VPS-落地"
    type: ss
    server: your-vps.com
    port: 12345
    cipher: aes-128-gcm
    password: "vps_password"
    udp: true
    dialer-proxy: "🎯 节点选择"   # 通过这个代理组来连接落地节点

proxy-providers:
  机场A:
    type: http
    url: "https://airport.com/subscribe?token=xxx"
    interval: 86400
    path: ./proxy_providers/airport-a.yaml
    health-check: { enable: true, url: "https://www.gstatic.com/generate_204", interval: 300, lazy: true }

proxy-groups:
  - name: "🎯 节点选择"    # 前置节点：从机场订阅里选
    type: select
    include-all: true

  # 流量走向：浏览器 → mihomo → 机场节点（前置）→ 我的VPS（落地）→ 目标网站
  - name: "🔗 VPS落地"
    type: select
    proxies: ["我的VPS-落地"]

rules:
  - MATCH,🔗 VPS落地
```

**注意：** 落地节点建议使用简单协议（`ss`、`vmess`），**不要**用 UDP 类协议（`hysteria2`、`tuic`、`wg`）作为落地，因为前置节点到落地节点的连接是 TCP，UDP 落地在这种链路下无法正常工作。

### 场景二：通过 proxy-providers override 批量设置前置

```yaml
proxies:
  - name: "前置节点"
    type: ss
    server: your-relay.com
    port: 12345
    cipher: aes-128-gcm
    password: "relay_password"

proxy-providers:
  # 这个 provider 里所有节点都经由"前置节点"转发
  落地节点池:
    type: http
    url: "https://landing-nodes.com/subscribe?token=xxx"
    interval: 86400
    path: ./proxy_providers/landing.yaml
    health-check: { enable: true, url: "https://www.gstatic.com/generate_204", interval: 300 }
    override:
      dialer-proxy: "前置节点"    # provider 里所有节点都走这个前置

proxy-groups:
  - name: "🔗 链式代理"
    type: select
    use: ["落地节点池"]

rules:
  - MATCH,🔗 链式代理
```

### relay 迁移到 dialer-proxy

如果你之前有这样的 relay 配置：

```yaml
# ❌ 旧写法（relay 已废弃）
proxy-groups:
  - name: "链式"
    type: relay
    proxies: ["前置选择", "落地选择"]
  - name: "前置选择"
    type: select
    proxies: ["proxy1", "proxy2"]
  - name: "落地选择"
    type: select
    proxies: ["proxy3", "proxy4"]
```

迁移后的正确写法：

```yaml
# ✅ 新写法（dialer-proxy）
proxies:
  - { name: "proxy1", type: "socks", ... }
  - { name: "proxy2", type: "socks", ... }

proxy-groups:
  - name: "前置选择"
    type: select
    proxies: ["proxy1", "proxy2"]

  # 落地节点放进 proxy-providers（inline 类型或 http/file 类型）
  # 通过 override.dialer-proxy 批量指定前置
  - name: "落地选择"
    type: select
    use: ["落地provider"]

proxy-providers:
  落地provider:
    type: inline
    override:
      dialer-proxy: "前置选择"   # 所有落地节点都经过"前置选择"这个组
    payload:
      - { name: "proxy3", type: "socks", ... }
      - { name: "proxy4", type: "socks", ... }
```

---
