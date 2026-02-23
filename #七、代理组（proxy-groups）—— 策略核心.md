## 七、代理组（proxy-groups）—— 策略核心

新手可先用这套简洁结构，理解逻辑后再扩展。

```yaml
proxy-groups:
  # 顶层入口：手动选哪个就用哪个
  - name: "🚀 节点选择"
    type: select
    include-all: true          # include-all: true 自动包含所有 proxy-providers 的节点
    proxies:
      - "♻️ 自动选择"
      - DIRECT

  # 自动选择延迟最低的节点
  - name: "♻️ 自动选择"
    type: url-test
    include-all: true
    url: "https://www.gstatic.com/generate_204"
    interval: 300
    tolerance: 50              # 延迟差在 50ms 内不触发切换，避免抖动
    timeout: 2000
    lazy: true

  # 兜底：所有未匹配规则的流量
  - name: "🐟 漏网之鱼"
    type: select
    proxies:
      - "🚀 节点选择"
      - DIRECT
```

**`include-all` 说明：** 设置为 `true` 后，代理组会自动包含所有 `proxy-providers` 里的所有节点，不需要逐个在 `use:` 里列出 provider 名字。大大简化了配置。

---
