## 三、DNS 配置

### 为什么需要配置 DNS？

当你访问 `google.com`，你的设备需要先把域名解析成 IP。如果用运营商的默认 DNS，它会对很多国外域名返回错误或污染的 IP，导致代理失效。

mihomo 内置了一个 DNS 服务器，它会：
1. 拦截所有 DNS 请求，按规则处理
2. 国内域名走国内 DNS，解析快且准
3. 国外域名的解析通过代理完成，得到正确 IP

### 关于 "DNS 泄露"

很多教程把"DNS 泄露"描述得非常可怕，但这个问题其实被过度渲染了。DNS 泄露的本质是：**访问国外域名时，DNS 查询用的是国内 DNS 而非代理侧 DNS**，可能导致 CDN 解析不优化（你连的是代理节点，但 DNS 告诉 CDN 你在中国，CDN 给你分配了国内节点）。这会影响访问速度，但不是什么隐私灾难。**关键在于：分流规则写好，非直连流量不在本地做 DNS 解析，这才是真正重要的。**（参考：[iyyh 的分析](https://iyyh.net/posts/mihomo-self-config) 与 [SukkA 的文章](https://blog.skk.moe/post/lets-talk-about-dns-cdn-fake-ip/)）

### fake-ip 模式（新手推荐）

```yaml
dns:
  enable: true
  listen: 0.0.0.0:1053
  ipv6: false
  prefer-h3: true               # 优先使用 HTTP/3 协议（DoH3），更快
  enhanced-mode: fake-ip        # 推荐模式，速度快，与规则配合最好
  fake-ip-range: 198.18.0.1/16

  # fake-ip 白名单：这些域名不返回假 IP，直接正常解析
  # 主要是局域网服务、NTP、游戏 STUN 等不适合 fake-ip 的场景
  fake-ip-filter:
    - "*.lan"
    - "*.local"
    - "*.localhost"
    - "time.windows.com"
    - "time.nist.gov"
    - "time.apple.com"
    - "+.stun.*.*"
    - "+.stun.*.*.*"
    - "+.xboxlive.com"
    - "+.nintendo.net"

  # respect-rules: true         # DNS 解析遵循路由规则（如需国外域名走代理 DNS，开启此项）

  # 解析代理节点域名用的 DNS（避免代理节点域名本身被污染）
  proxy-server-nameserver:
    - https://223.5.5.5/dns-query
    - https://doh.pub/dns-query

  # 默认 nameserver：国内 DNS，并发查询取最快结果
  nameserver:
    - system                           # 当地运营商 DNS（一般最快）
    - https://223.5.5.5/dns-query      # 阿里 DoH
    - https://doh.pub/dns-query        # 腾讯 DoH
```

**什么是 fake-ip？** mihomo 收到 DNS 查询时，立刻返回一个假 IP（如 `198.18.0.1`）并在内部建立映射。当流量发到这个假 IP，mihomo 知道它对应的真实域名，然后按**域名规则**决定直连或走代理。这样规则匹配在 DNS 解析完成之前就发生了，速度极快，且代理流量不需要在本地做 DNS 解析。

**关于 `fallback` 的重要说明：** 很多老教程要求配置 `fallback`，但它有一个关键问题——一旦配置了 `fallback`，mihomo 会**等待 fallback DNS 的结果**才继续，即使 `nameserver` 已经返回了结果。这会使所有 DNS 查询都变慢。更好的方案是直接用 `nameserver-policy` 分域名精细控制（见第二阶段）。

---
