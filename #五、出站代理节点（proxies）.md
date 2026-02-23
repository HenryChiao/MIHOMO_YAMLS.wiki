## 五、出站代理节点（proxies）

手写自建节点，机场用户可直接跳到第六节用 `proxy-providers`。

```yaml
proxies:
  # ── Shadowsocks ─────────────────────────────────────────────
  - name: "我的SS节点"
    type: ss
    server: your.server.com
    port: 12345
    cipher: aes-128-gcm        # 常见加密：aes-128-gcm / chacha20-ietf-poly1305
    password: "your_password"
    udp: true

  # ── VMess + WebSocket + TLS ──────────────────────────────────
  - name: "我的VMess节点"
    type: vmess
    server: your.server.com
    port: 443
    uuid: "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
    alterId: 0                 # 建议为 0（AEAD 模式）
    cipher: auto
    tls: true
    network: ws
    ws-opts:
      path: "/your-path"
      headers:
        Host: your.server.com

  # ── VLESS + Reality（当前主流抗封锁方案）─────────────────────
  - name: "我的Reality节点"
    type: vless
    server: your.server.com
    port: 443
    uuid: "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
    network: tcp
    tls: true
    flow: xtls-rprx-vision     # Reality 必须
    client-fingerprint: chrome # TLS 指纹
    servername: www.apple.com  # 伪装域名（与服务端一致）
    reality-opts:
      public-key: "your_public_key"
      short-id: "your_short_id"
    udp: true

  # ── Hysteria2 ────────────────────────────────────────────────
  - name: "我的HY2节点"
    type: hysteria2
    server: your.server.com
    port: 443
    password: "your_password"
    sni: your.server.com
    udp: true
    skip-cert-verify: false    # 生产环境务必为 false
```

---
