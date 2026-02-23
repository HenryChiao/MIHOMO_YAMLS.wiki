## 二、用锚点统一管理 proxy-groups

这是进阶用户常见的写法，来自 [iyyh 的配置仓库](https://github.com/yyhhyyyyyy/selfproxy)：

```yaml
# ── 代理组基础参数锚点 ─────────────────────────────────────────
# 手动选择
g_select: &g_select
  type: select
  url: "https://www.gstatic.com/generate_204"
  include-all: true            # 自动包含所有 proxy-providers 的节点

# 自动测速（延迟最低）
g_urltest: &g_urltest
  type: url-test
  url: "https://www.gstatic.com/generate_204"
  interval: 300
  lazy: true
  tolerance: 50
  timeout: 2000
  max-failed-times: 3          # 连续失败 3 次触发重新检查
  include-all: true
  hidden: true                 # 在面板中隐藏（减少界面噪音）

# 自动回退（当前节点失败就切下一个）
g_fallback: &g_fallback
  type: fallback
  url: "https://www.gstatic.com/generate_204"
  interval: 300
  lazy: true
  timeout: 2000
  max-failed-times: 3
  include-all: true
  hidden: true

# 负载均衡（一致性散列）
g_balance: &g_balance
  type: load-balance
  strategy: consistent-hashing  # round-robin / consistent-hashing / sticky-sessions
  url: "https://www.gstatic.com/generate_204"
  interval: 300
  lazy: true
  timeout: 2000
  include-all: true
  hidden: true
```

---
