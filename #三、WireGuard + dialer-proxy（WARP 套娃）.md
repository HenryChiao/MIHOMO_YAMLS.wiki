## 三、WireGuard + dialer-proxy（WARP 套娃）

这是一个常见的进阶用法：让 WireGuard/WARP 节点通过另一个代理节点建立连接。

```yaml
proxies:
  # 前置节点（SS/VMess/Trojan 等，负责连到 WireGuard 服务器）
  - name: "🚀 前置"
    type: ss
    server: your.relay.com
    port: 12345
    cipher: aes-128-gcm
    password: "password"

  # WireGuard 节点（通过前置节点建立 WG 隧道）
  - name: "☁️ WARP"
    type: wireguard
    server: engage.cloudflareclient.com
    port: 2408
    ip: "172.16.0.2/32"
    private-key: "your_private_key"
    public-key: "bmXOC+F1FxEMF9dyiK2H5/1SUtzH0JuVo51h2wPfgyo="
    udp: true
    mtu: 1280
    dialer-proxy: "🚀 前置"        # WARP 通过前置节点建立连接
    remote-dns-resolve: true
    dns:
      - https://dns.cloudflare.com/dns-query
```

---
