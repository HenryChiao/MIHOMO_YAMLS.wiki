## 一、用锚点统一管理 proxy-providers

```yaml
# ── 锚点定义区（键名随意，mihomo 会忽略不认识的顶层键）─────────
# 订阅提供者基础参数锚点
p: &p
  type: http
  interval: 86400
  path: ./proxy_providers/  # 注意：每个 provider 要有不同的 path！
  health-check:
    enable: true
    url: "https://www.gstatic.com/generate_204"
    interval: 300
    timeout: 5000
    lazy: true
  filter: "^(?!.*(剩余|到期|官网|免费|试用|套餐|重置|过期|流量|时间|有效|网址|禁止|邮箱|发布|客服|订阅|节点)).*$"

proxy-providers:
  机场A:
    <<: *p
    url: "https://airport-a.com/subscribe?token=xxx"
    path: ./proxy_providers/airport-a.yaml

  机场B:
    <<: *p
    url: "https://airport-b.com/subscribe?token=xxx"
    path: ./proxy_providers/airport-b.yaml
    interval: 43200           # 单独覆盖：这个机场每 12 小时更新（比锚点的 86400 更短）
```

---
