## 六·六、📊 `fake-ip-filter` 两种配置方式对比

传统写法和 TheFullSmart 的 `rule` 模式在维护性和精度上差异明显。

---

**方式一：传统域名列表（大多数教程的写法）**

```yaml
dns:
  fake-ip-filter:
    - "*.lan"
    - "*.local"
    - "localhost.ptlogin2.qq.com"
    - "+.push.apple.com"
    # 手动维护一个域名白名单列表
```

优点：简单直观，复制即用。缺点：列表手动维护，覆盖不全；无法引用 rule-providers，与规则集完全独立。

---

**方式二：`fake-ip-filter-mode: rule` — 基于规则集的精确控制（TheFullSmart 风格）**

```yaml
# 来源：HenryChiao/MIHOMO_AIO TheFullSmart_test_version.yaml
dns:
  fake-ip-filter-mode: rule    # 切换为规则模式，每条 filter 可单独指定 real-ip 或 fake-ip
  fake-ip-filter:
    # 直接引用 rule-providers，格式：RULE-SET,规则集名称,real-ip|fake-ip
    - RULE-SET,fakeip-filter,real-ip   # 这个规则集里的域名返回真实 IP（不造假）
    - RULE-SET,Private,real-ip         # 内网域名不造假
    - RULE-SET,Direct,real-ip          # 直连域名不造假
    - RULE-SET,China,real-ip           # 国内域名不造假

    - RULE-SET,AI,fake-ip              # AI 服务强制走 fake-ip（确保走代理路由）
    - RULE-SET,Telegram,fake-ip        # 电报强制 fake-ip
    - RULE-SET,Netflix,fake-ip         # 奈飞强制 fake-ip
    - DOMAIN-KEYWORD,speedtest,fake-ip # 关键词也可以用

    - MATCH,real-ip                    # 兜底：其余域名返回真实 IP
```

| 对比项 | 传统列表模式 | `rule` 模式 |
|--------|-------------|-------------|
| 配置来源 | 手写域名白名单 | 复用 rule-providers，与分流规则联动 |
| 维护成本 | 高（手动更新）| 低（规则集自动更新）|
| 精度 | 粗（只能指定 real-ip，无法强制 fake-ip）| 高（每条规则可单独指定 real-ip 或 fake-ip）|
| 强制 fake-ip | ❌ 不支持 | ✅ 支持，确保代理域名被路由层正确识别 |
| 复杂度 | 低 | 中（需要理解规则集与 DNS 的联动）|
| mihomo 版本要求 | 通用 | 需要较新版本支持 `fake-ip-filter-mode` |

> **实际意义：** `fake-ip-filter-mode: rule` 最大的价值在于可以**强制某些域名走 fake-ip**，确保它们被路由层以 fake-ip 形式识别进而走代理，而不是因为 fake-ip-filter 把它们放行了、让它们以真实 IP 绕过路由规则。

---
