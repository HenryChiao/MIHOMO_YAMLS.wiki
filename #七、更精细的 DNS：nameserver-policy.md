## 七、更精细的 DNS：nameserver-policy

当你有了清晰的规则集后，可以用 `nameserver-policy` 替代 `fallback`，实现真正的"自家人用自家 DNS"：

```yaml
dns:
  enable: true
  listen: 0.0.0.0:1053
  ipv6: false
  prefer-h3: true
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  respect-rules: true          # DNS 解析遵守路由规则：代理域名走代理侧解析

  proxy-server-nameserver:
    - https://223.5.5.5/dns-query
    - https://doh.pub/dns-query

  # nameserver-policy：指定特定域名走特定 DNS（优先级最高）
  nameserver-policy:
    # 国内主要厂商用自家 DNS，解析结果最准确
    "geosite:cn,private":
      - https://223.5.5.5/dns-query
      - https://doh.pub/dns-query
    # 国外域名走加密 DNS（配合 respect-rules 会走代理）
    "geosite:geolocation-!cn":
      - "tls://8.8.8.8"
      - "tls://1.1.1.1"
    # 也可以使用 SukkA 的 nameserver-policy（质量极高）
    # 参见：https://ruleset.skk.moe/Internal/clash_nameserver_policy.yaml

  # 默认 nameserver（nameserver-policy 未覆盖的域名使用这里）
  nameserver:
    - system
    - https://223.5.5.5/dns-query
    - https://doh.pub/dns-query
```

---
