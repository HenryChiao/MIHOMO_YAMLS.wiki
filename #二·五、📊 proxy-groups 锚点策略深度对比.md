## 二·五、📊 proxy-groups 锚点策略深度对比

教程前面介绍了 iyyh 的"锚定组类型参数"风格。这里对比另一种完全不同的设计：**锚定 proxies 候选列表**，以及 TheFullSmart 中两者结合的综合风格。

---

**策略一：锚定"组类型"（iyyh 风格）**

```yaml
# 锚点存储的是：组的运行参数（type/url/interval/include-all 等）
g_urltest: &g_urltest
  type: url-test
  url: "https://www.gstatic.com/generate_204"
  interval: 300
  include-all: true
  hidden: true

# 使用时通过 filter 决定节点范围，proxies 手动指定跳转目标
- { name: "🇭🇰 香港-自动", <<: *g_urltest, filter: *FilterHK }
- { name: "🇸🇬 新加坡-自动", <<: *g_urltest, filter: *FilterSG }
```

---

**策略二：锚定"proxies 候选列表"（TheFullSmart 风格，来源：HenryChiao/MIHOMO_AIO）**

```yaml
# 锚点存储的是：功能组的完整候选跳转列表（不同优先级有不同列表）
SelectFB: &SelectFB {type: select, proxies: [故障转移, 香港策略, 狮城策略, 日本策略, 韩国策略, 美国策略, 台湾策略, 欧盟策略, 冷门自选, 全球手动, 直接连接]}
SelectPY: &SelectPY {type: select, proxies: [默认代理, 故障转移, 香港策略, 狮城策略, 日本策略, 韩国策略, 美国策略, 台湾策略, 欧盟策略, 冷门自选, 全球手动, 直接连接]}
SelectDC: &SelectDC {type: select, proxies: [直接连接, 默认代理, 故障转移, 香港策略, ...]}  # 直连优先
SelectHK: &SelectHK {type: select, proxies: [香港策略, 默认代理, 故障转移, 狮城策略, ...]}  # 香港优先
SelectUS: &SelectUS {type: select, proxies: [美国策略, 默认代理, 故障转移, 香港策略, ...]}  # 美国优先

# 使用时一行继承，功能组配置极度简洁
- {name: 油管视频, <<: *SelectPY, icon: "..."}   # 默认代理优先
- {name: 人工智能, <<: *SelectUS, icon: "..."}   # 美国优先
- {name: 国内流量, <<: *SelectDC, icon: "..."}   # 直连优先
- {name: 新闻媒体, <<: *SelectUS, icon: "..."}   # 美国优先
```

不同功能服务有不同的首选地区，通过 **多套 SelectXX 锚点**，功能组只需一行 `<<: *SelectUS` 就能表达"这个服务优先走美国"，无需重复写 proxies 列表。

| 对比项 | iyyh（锚定组类型）| TheFullSmart（锚定 proxies 列表）|
|--------|------------------|----------------------------------|
| 锚点存储内容 | 运行参数（type/interval/url）| 跳转目标列表（proxies 优先顺序）|
| 功能组个性化 | 每个功能组手写 proxies 列表 | 用不同 SelectXX 锚点表达优先级 |
| 地区组个性化 | 统一 include-all + filter | 需 include-all + filter 且在功能层通过 Select 锚点间接选地区 |
| 维护更新 | 加地区只改地区层 | 加地区要同步更新每个 SelectXX 锚点 |
| 适用场景 | 服务需求简单、地区较少 | 有明确地区偏好（AI→美、流媒体→港）的精细分流 |

---

**策略三：两层地区组架构——`策略` 入口 + `智能` 底层**

这是 TheFullSmart 与 iyyh 最显著的架构差异：

```yaml
# iyyh 风格：地区三合一，用户进入"香港"后手选"自动/回退/均衡"
- {name: "🇭🇰 香港", type: select, proxies: ["🇭🇰 香港-自动", "🇭🇰 香港-回退", "🇭🇰 香港-均衡"]}
- {name: "🇭🇰 香港-自动", <<: *g_urltest, filter: *FilterHK}
- {name: "🇭🇰 香港-回退", <<: *g_fallback, filter: *FilterHK}
- {name: "🇭🇰 香港-均衡", <<: *g_balance, filter: *FilterHK}

# TheFullSmart 风格：地区两层，入口层允许手选个别节点，底层用 smart 自动
- {name: 香港策略, type: select, proxies: [香港智能], include-all: true, filter: *FilterHK}
  # ↑ 入口层：平时走"香港智能"自动，也可手选某个具体节点（应急用）

- {name: 香港智能, <<: *BaseSmart, include-all: true, filter: *FilterHK,
   policy-priority: '优:2;中:1;备:0.2'}
  # ↑ 底层：type: smart 自动决策，hidden 对面板隐藏
```

---

**`type: smart` 组——TheFullSmart 的核心特性（教程其他地方均未提及）**

`type: smart` 是 mihomo 特有的代理组类型，使用机器学习（LightGBM）模型根据节点历史表现自动选择最优节点，而不是简单按延迟排序：

```yaml
BaseSmart: &BaseSmart
  type: smart
  interval: 200
  lazy: true
  url: 'https://www.google.com/generate_204'
  hidden: true
  uselightgbm: true    # 启用 LightGBM 模型（需要 mihomo 支持该特性）

# 关键特有参数：policy-priority
# 格式：'节点名关键词:权重' 用分号分隔
# 权重越大，该关键词匹配的节点优先级越高
- {name: 香港智能, <<: *BaseSmart, filter: *FilterHK, include-all: true,
   policy-priority: '优:2;中:1;备:0.2'}
# 效果：节点名含"优"的权重是"备"的 10 倍，smart 模型会更倾向选"优"质节点
# 适合有多机场且按名称前缀标注质量的用户（配合 override.additional-prefix 使用）
```

`policy-priority` 与 `override.additional-prefix` 配合使用效果最好：

```yaml
proxy-providers:
  优质机场: {<<: *BaseProvider, url: "...", override: {additional-prefix: '[优] '}}
  备用机场: {<<: *BaseProvider, url: "...", override: {additional-prefix: '[备] '}}

# 这样节点名变成 "[优] 香港01" / "[备] 香港01"
# policy-priority: '优:2;备:0.2' 即可按质量加权
```

| 对比项 | `url-test` | `fallback` | `load-balance` | `smart` |
|--------|------------|------------|----------------|---------|
| 选节点逻辑 | 最低延迟 | 按顺序回退 | 多节点分流 | ML 综合历史表现 |
| 适应抖动 | 差（频繁切换）| 差（固定顺序）| 中 | ✅ 好（有记忆）|
| 流量分布 | 全走最快 | 全走首个可用 | 均摊 | 按质量权重分配 |
| `policy-priority` | ❌ 不支持 | ❌ 不支持 | ❌ 不支持 | ✅ 支持 |
| 需要 mihomo 版本 | 通用 | 通用 | 通用 | 需支持 smart 特性 |
| 适合场景 | 延迟优先 | 稳定性优先 | 大流量分流 | 多机场质量分层 |

> **注意：** `type: smart` 和 `uselightgbm: true` 是 mihomo 的扩展特性，需要较新版本。如果版本不支持，配置会报错或降级。使用前确认内核版本。

---
