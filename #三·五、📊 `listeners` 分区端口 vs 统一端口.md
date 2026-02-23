## 三·五、📊 `listeners` 分区端口 vs 统一端口

大多数教程只介绍 `mixed-port` 单一端口，但 TheFullSmart 使用 `listeners` 字段实现**每个地区固定一个端口**，这是一个进阶用法，适合软路由/服务器场景。

```yaml
# 来源：HenryChiao/MIHOMO_AIO TheFullSmart_test_version.yaml
listeners:
  # 入口型：Shadowsocks 协议，供远端设备接入
  - {name: SS-IN, type: shadowsocks, listen: '::', port: 10010,
     udp: true, password: yourpassword, cipher: aes-256-gcm}

  # 地区专用端口：每个端口绑定到对应的 proxy-group
  - {name: MIXED-FB, type: mixed, port: 49999, proxy: 故障转移}
  - {name: MIXED-HK, type: mixed, port: 50000, proxy: 香港策略}
  - {name: MIXED-SG, type: mixed, port: 50001, proxy: 狮城策略}
  - {name: MIXED-JP, type: mixed, port: 50002, proxy: 日本策略}
  - {name: MIXED-TW, type: mixed, port: 50003, proxy: 台湾策略}
  - {name: MIXED-US, type: mixed, port: 50004, proxy: 美国策略}
  - {name: MIXED-KR, type: mixed, port: 50005, proxy: 韩国策略}
  - {name: MIXED-DIRECT, type: mixed, port: 10086, proxy: 直接连接}
```

**使用场景：** 其他设备或应用将代理地址设为 `192.168.1.x:50000`，流量就自动走香港策略，不需要在应用内手动选组。适合：

- 软路由为局域网内不同设备分配不同出口（NAS走直连、游戏机走日本）
- 服务器上多个容器/服务需要不同地区出口
- 搭配 `liuran001` 配置里的 listeners 注释示例（`name: hk, port: 12991, proxy: 香港`）

| 方式 | 适合场景 | 复杂度 |
|------|----------|--------|
| 单 `mixed-port` | 个人电脑，手动在面板选组 | 低 |
| `listeners` 多端口 | 软路由/服务器，多设备/多服务分区出口 | 中 |

---
