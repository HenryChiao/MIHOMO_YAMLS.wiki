## 四、子规则（sub-rule）

子规则允许在命中某个规则后，进入一个子规则集进一步细分，实现嵌套分流：

```yaml
sub-rules:
  # 当流量进入流媒体规则后，进一步细分到具体平台
  streaming:
    - GEOSITE,netflix,🎬 Netflix
    - GEOSITE,youtube,📺 YouTube
    - GEOSITE,bilibili,DIRECT          # B站直连
    - GEOSITE,bahamut,🇹🇼 台湾         # 巴哈姆特需台湾节点
    - MATCH,📹 流媒体                   # 其他流媒体走通用组

proxy-groups:
  - name: "🎬 Netflix"
    type: select
    proxies: ["🇺🇸 美国", "🇸🇬 新加坡", "🇭🇰 香港"]

  - name: "📺 YouTube"
    type: select
    proxies: ["🇭🇰 香港", "🇸🇬 新加坡", "🇯🇵 日本"]

rules:
  # 流媒体流量进入子规则
  - RULE-SET,stream_non_ip,SUB-RULE,streaming
  # ... 其他规则
  - MATCH,🐟 漏网之鱼
```

---
