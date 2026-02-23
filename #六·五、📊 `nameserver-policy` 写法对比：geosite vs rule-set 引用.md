## 六·五、📊 `nameserver-policy` 写法对比：geosite vs rule-set 引用

`nameserver-policy` 支持两种键格式，在精度和维护性上差异明显。

---

**写法一：`geosite:` 引用（iyyh 风格，简洁）**

```yaml
nameserver-policy:
  "geosite:cn,private":
    - https://223.5.5.5/dns-query
    - https://doh.pub/dns-query
  "geosite:geolocation-!cn":
    - "tls://8.8.8.8"
    - "tls://1.1.1.1"
```

优点：写法简洁，不需要额外引用 rule-providers，GeoSite 数据库自动维护。缺点：依赖 GeoSite 数据库，精度取决于数据库质量；`geolocation-!cn` 是内置标签，覆盖范围较粗。

---

**写法二：`rule-set:` 引用（TheFullSmart 风格，与分流规则联动）**

```yaml
# 来源：HenryChiao/MIHOMO_AIO TheFullSmart_test_version.yaml
# 直接引用 rule-providers 里已经定义好的规则集
nameserver-policy:
  # 这些规则集内的域名用国内 DNS
  "rule-set:LocationDKS,Private,Direct,XPTV,Download,AppleCN,China":
    - 1.12.12.12
    - 180.184.1.1
  # 这些规则集内的域名用国外 DNS
  "rule-set:Github,AI,Speedtest,Twitter,Telegram,SocialMedia,Games,Proxy":
    - https://8.8.8.8/dns-query#RULES&ecs=223.5.5.0/24
    - https://cloudflare-dns.com/dns-query
  # 关键词匹配也支持
  "domain-keyword:speedtest":
    - https://8.8.8.8/dns-query
```

注意其中的 `#RULES&ecs=223.5.5.0/24` 参数：
- `#RULES` 表示这个 DNS 请求也遵循路由规则（即这条 DNS 请求本身也走代理）
- `ecs=223.5.5.0/24` 是 DNS ECS（EDNS Client Subnet）参数，告诉 DNS 服务器客户端在中国大陆，使 CDN 能返回更适合的 IP（即使 DNS 请求走了代理，CDN 也知道"用户在哪"）

**DNS 锚点写法：** TheFullSmart 还把 DNS 服务器列表也做成锚点，减少重复：

```yaml
# 国内 DNS 列表锚点
direct-dns: &direct-dns
  - 'https://dns.alidns.com/dns-query#DIRECT'
  - 'https://doh.pub/dns-query#DIRECT&h3=false'  # h3=false 禁用 HTTP/3（稳定性）

# 国外 DNS 列表锚点
global-dns: &global-dns
  - "https://1.1.1.1/dns-query"
  - "https://dns.google/dns-query"
  - "https://dns.quad9.net/dns-query"
  - "tls://cloudflare-dns.com:853"
  - "tls://dns.google:853"

# 使用锚点引用
dns:
  nameserver-policy:
    "rule-set:China,Private": *direct-dns   # 引用国内 DNS 锚点
    "rule-set:Proxy,AI":      *global-dns   # 引用国外 DNS 锚点
```

| 对比项 | geosite 写法 | rule-set 写法 |
|--------|-------------|--------------|
| 与分流规则联动 | ❌ 独立维护 | ✅ 同一套规则集，改一处生效 |
| 精度控制 | 依赖 GeoSite 数据库质量 | 精确到具体服务分类 |
| ECS 支持 | 需手动在 nameserver 行加 `#RULES&ecs=` | 同上，但配合服务分类更精确 |
| 配置复杂度 | 低 | 中（需要 rule-providers 已定义）|
| DNS 列表复用 | 需重复写 | ✅ 可用锚点统一管理 DNS 服务器列表 |

---
