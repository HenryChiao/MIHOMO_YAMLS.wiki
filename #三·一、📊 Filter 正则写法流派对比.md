## 三·一、📊 Filter 正则写法流派对比

不同配置在正则细节上差异很大，覆盖精度、可维护性、误杀率各有侧重。

---

**风格 A：iyyh 风格——中文关键词 + Emoji 为主**

```yaml
FilterHK: &FilterHK '^(?=.*(🇭🇰|港|HK|Hong Kong))(?!.*(回国|校园|游戏|剩余|到期|官网|客服|订阅|节点|过期|时间)).*$'
FilterJP: &FilterJP '^(?=.*(🇯🇵|日|JP|Japan|Tokyo|Osaka))(?!.*(回国|校园|游戏|剩余|到期|官网|客服|订阅|节点|过期|时间)).*$'
FilterUS: &FilterUS '^(?=.*(🇺🇸|美|US|United States|Los Angeles|Silicon|Seattle))(?!.*(回国|校园|游戏|剩余|到期|官网|客服|订阅|节点|过期|时间)).*$'
```

优点：排除词详尽，误杀率低，可读性好，便于人工检查。缺点：只匹配少量城市名，机场用 IATA 代码命名的节点容易漏掉；不加 `(?i)` 大小写敏感，`HK`/`hk` 都要手写。

---

**风格 B：TheFullSmart 风格——`(?i)` 内联 + IATA 机场代码（来源：HenryChiao/MIHOMO_AIO）**

```yaml
FilterHK: &FilterHK '^(?=.*(?i)(港|🇭🇰|HK|Hong|HKG))(?!.*(排除1|排除2|5x)).*$'
FilterJP: &FilterJP '^(?=.*(?i)(日|🇯🇵|JP|Japan|NRT|HND|KIX|CTS|FUK))(?!.*(尼日利亚|排除1|5x)).*$'
FilterUS: &FilterUS '^(?=.*(?i)(美|🇺🇸|US|USA|JFK|SJC|LAX|ORD|ATL|DFW|SFO|MIA|SEA|IAD))(?!.*(Plus|Australia|5x)).*$'

# "其他地区"专用 FilterOT：纯排除式，不写白名单，只排除已知地区
FilterOT: &FilterOT '^(?!.*(DIRECT|直接|美|港|台|日|韩|欧|🇭🇰|🇺🇸|🇯🇵|HK|TW|SG|JP|KR|US|NRT|LAX|HKG|TPE|SIN))'

# "全部有效节点" FilterAL：只排除垃圾/信息节点，不区分地区
FilterAL: &FilterAL '^(?!.*(DIRECT|直接|群|邀请|返利|循环|官网|客服|订阅|流量|到期|机场|过期|邮箱|工单|USE|TOTAL|EXPIRE|Panel|Author))'
```

`FilterOT` 是一个值得关注的设计：它用纯负向模式，把所有不在已知地区里的节点都兜住，用来构建"冷门地区"组，不需要逐一列举小众国家。

| 特性 | iyyh 风格 | TheFullSmart 风格 |
|------|-----------|-------------------|
| 大小写处理 | 手写大小写变体 | `(?i)` 内联，自动不区分大小写 |
| 机场代码覆盖 | 少量城市名 | IATA 三字码（NRT/LAX/HKG 等），覆盖率更高 |
| 排除词策略 | 详尽中文垃圾词列表 | 占位符 + 倍率词（`5x`），需针对自己机场修改 |
| "其他地区"处理 | 归入漏网之鱼 | 专用 `FilterOT` 负向捕捉 |
| "全部节点"处理 | 无专用 filter | `FilterAL` 只排垃圾词，覆盖所有有效节点 |
| 欧盟覆盖 | 不单独建组 | 穷举式 `FilterEU`，中文+Emoji+IATA 全覆盖 |

> **实际使用提示：** TheFullSmart 风格中的排除词 `排除1`/`排除2`/`5x` 都是占位符，使用前需替换成自己机场里实际需要排除的关键词（如倍率节点名称、特定套餐前缀等）。

---
