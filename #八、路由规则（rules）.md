## 八、路由规则（rules）

**极其重要的规则顺序原则：把所有非 IP 类规则写在 IP 类规则之前。**

原因：在 fake-ip 模式下，当规则是域名类（如 `DOMAIN-SUFFIX`、`GEOSITE`），mihomo 不需要做 DNS 解析就能匹配。但一旦遇到 IP 类规则（`IP-CIDR`、`GEOIP`），mihomo 就要先做 DNS 解析得到真实 IP 再来匹配。代理流量不应该在本地做 DNS 解析——如果在 `GEOSITE,CN,DIRECT` 之前用了 `GEOIP,CN,DIRECT`，所有域名流量都会被强制 DNS 解析一次，既慢又可能引起污染。

```yaml
rules:
  # ── 非 IP 类规则（不触发 DNS 解析）─────────────────────── ──
  - DOMAIN,localhost,DIRECT
  - DOMAIN-SUFFIX,local,DIRECT

  # 国内域名直连（域名数据库匹配，不解析 DNS）
  - GEOSITE,CN,DIRECT

  # ── IP 类规则（会触发 DNS 解析，放在最后）────────────────────
  - GEOIP,LAN,DIRECT,no-resolve      # 私有 IP 直连
  - GEOIP,CN,DIRECT                   # 国内 IP 直连

  # ── 最终兜底：必须存在且是最后一条 ──────────────────────────
  - MATCH,🐟 漏网之鱼
```

**`no-resolve` 说明：** 在 IP 类规则后面加 `no-resolve`，对于还没解析成 IP 的域名流量，直接跳过这条规则（不做 DNS 解析），等后续规则处理。这样可以避免不必要的 DNS 查询。

---
