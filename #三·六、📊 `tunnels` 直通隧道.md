## 三·六、📊 `tunnels` 直通隧道

`tunnels` 是另一个教程中完全没有提及的特性。它的作用是：**把本地某个端口的 TCP/UDP 流量，通过指定的 proxy-group 直接转发到远端 IP:端口**，不依赖任何规则匹配。

```yaml
# 来源：HenryChiao/MIHOMO_AIO TheFullSmart_test_version.yaml
# 用途：把 Telegram 的 MTProto 服务器 IP 直接 tunnel 过去，绕过规则匹配延迟
tunnels:
  - {network: [tcp, udp], address: 0.0.0.0:9100, target: 91.108.56.147:443, proxy: "电报消息"}
  - {network: [tcp, udp], address: 0.0.0.0:9101, target: 91.108.56.117:443, proxy: "电报消息"}
  - {network: [tcp, udp], address: 0.0.0.0:9102, target: 149.154.167.91:443,  proxy: "电报消息"}
  - {network: [tcp, udp], address: 0.0.0.0:9103, target: 149.154.167.92:443,  proxy: "电报消息"}
```

配合 `hosts` 和 IP 映射一起使用，把 Telegram 客户端解析到的 IP 重定向到本地 tunnel 端口：

```yaml
hosts:
  # 把这些 Telegram IP 重映射，让所有请求通过 tunnel 走代理
  '91.108.56.100': [91.108.56.147, 91.108.56.117, 91.108.56.135]
  '91.108.56.101': [91.108.56.147, 91.108.56.117, 91.108.56.135]
```

**实际用途：**
- Telegram MTProto 直连优化：某些网络环境下 Telegram 规则匹配后仍然不稳定，通过 tunnel 强制绑定到代理
- 本地服务转发：把本地端口流量 tunnel 到远端服务，类似反向代理但通过代理链走

| 方式 | 规则依赖 | 适合场景 |
|------|----------|----------|
| 普通 `RULE-SET` 规则匹配 | 需要先匹配规则 | 通用分流 |
| `tunnels` 直通 | 无需规则，直接绑定 proxy-group | IP 固定的服务（Telegram/特定游戏服务器）|

> **注意：** `tunnels` 里写死了目标 IP，目标 IP 变动需手动更新。Telegram DC 的 IP 相对稳定，但也不是永久不变。如果 Telegram 上线新 DC，要补充新的 tunnel 条目。

---
