## 📖 教程目录

* **[🏠 首页 (Home)](Home)**
  * [#写在最前](%23%E5%86%99%E5%9C%A8%E6%9C%80%E5%89%8D)
  * [#YAML 基础：动笔前必读](%23YAML%20%E5%9F%BA%E7%A1%80%EF%BC%9A%E5%8A%A8%E7%AC%94%E5%89%8D%E5%BF%85%E8%AF%BB)

* **[第一阶段：小白篇 —— 能跑起来就是胜利](%E7%AC%AC%E4%B8%80%E9%98%B6%E6%AE%B5%EF%BC%9A%E5%B0%8F%E7%99%BD%E7%AF%87%20%E2%80%94%E2%80%94%20%E8%83%BD%E8%B7%91%E8%B5%B7%E6%9D%A5%E5%B0%B1%E6%98%AF%E8%83%9C%E5%88%A9)**
  * [#一、配置文件的整体骨架](%23%E4%B8%80%E3%80%81%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E7%9A%84%E6%95%B4%E4%BD%93%E9%AA%A8%E6%9E%B6)
  * [#二、全局设置](%23%E4%BA%8C%E3%80%81%E5%85%A8%E5%B1%80%E8%AE%BE%E7%BD%AE)
  * [#三、DNS 配置](%23%E4%B8%89%E3%80%81DNS%20%E9%85%8D%E7%BD%AE)
  * [#四、域名嗅探（Sniff）](%23%E5%9B%9B%E3%80%81%E5%9F%9F%E5%90%8D%E5%97%85%E6%8E%A2%EF%BC%88Sniff%EF%BC%89)
  * [#五、出站代理节点（proxies）](%23%E4%BA%94%E3%80%81%E5%87%BA%E7%AB%99%E4%BB%A3%E7%90%86%E8%8A%82%E7%82%B9%EF%BC%88proxies%EF%BC%89)
  * [#六、代理提供者（proxy-providers）—— 机场订阅](%23%E5%85%AD%E3%80%81%E4%BB%A3%E7%90%86%E6%8F%90%E4%BE%9B%E8%80%85%EF%BC%88proxy-providers%EF%BC%89%E2%80%94%E2%80%94%20%E6%9C%BA%E5%9C%BA%E8%AE%A2%E9%98%85)
  * [#七、代理组（proxy-groups）—— 策略核心](%23%E4%B8%83%E3%80%81%E4%BB%A3%E7%90%86%E7%BB%84%EF%BC%88proxy-groups%EF%BC%89%E2%80%94%E2%80%94%20%E7%AD%96%E7%95%A5%E6%A0%B8%E5%BF%83)
  * [#八、路由规则（rules）](%23%E5%85%AB%E3%80%81%E8%B7%AF%E7%94%B1%E8%A7%84%E5%88%99%EF%BC%88rules%EF%BC%89)
  * [#九、最小可用完整示例](%23%E4%B9%9D%E3%80%81%E6%9C%80%E5%B0%8F%E5%8F%AF%E7%94%A8%E5%AE%8C%E6%95%B4%E7%A4%BA%E4%BE%8B)

* **[第二阶段：新手篇 —— 锚点、规则集、精准分流](%E7%AC%AC%E4%BA%8C%E9%98%B6%E6%AE%B5%EF%BC%9A%E6%96%B0%E6%89%8B%E7%AF%87%20%E2%80%94%E2%80%94%20%E9%94%9A%E7%82%B9%E3%80%81%E8%A7%84%E5%88%99%E9%9B%86%E3%80%81%E7%B2%BE%E5%87%86%E5%88%86%E6%B5%81)**
  * [#一、用锚点统一管理 proxy-providers](%23%E4%B8%80%E3%80%81%E7%94%A8%E9%94%9A%E7%82%B9%E7%BB%9F%E4%B8%80%E7%AE%A1%E7%90%86%20proxy-providers)
  * [#二、用锚点统一管理 proxy-groups](%23%E4%BA%8C%E3%80%81%E7%94%A8%E9%94%9A%E7%82%B9%E7%BB%9F%E4%B8%80%E7%AE%A1%E7%90%86%20proxy-groups)
  * [#二·五、📊 proxy-groups 锚点策略深度对比](%23%E4%BA%8C%C2%B7%E4%BA%94%E3%80%81%F0%9F%93%8A%20proxy-groups%20%E9%94%9A%E7%82%B9%E7%AD%96%E7%95%A5%E6%B7%B1%E5%BA%A6%E5%AF%B9%E6%AF%94)
  * [#三、节点过滤正则表达式](%23%E4%B8%89%E3%80%81%E8%8A%82%E7%82%B9%E8%BF%87%E6%BB%A4%E6%AD%A3%E5%88%99%E8%A1%A8%E8%BE%BE%E5%BC%8F)
  * [#三·一、📊 Filter 正则写法流派对比](%23%E4%B8%89%C2%B7%E4%B8%80%E3%80%81%F0%9F%93%8A%20Filter%20%E6%AD%A3%E5%88%99%E5%86%99%E6%B3%95%E6%B5%81%E6%B4%BE%E5%AF%B9%E6%AF%94)
  * [#三·五、📊 节点引入方式对比：`use` / `include-all` / 双层 `filter`](%23%E4%B8%89%C2%B7%E4%BA%94%E3%80%81%F0%9F%93%8A%20%E8%8A%82%E7%82%B9%E5%BC%95%E5%85%A5%E6%96%B9%E5%BC%8F%E5%AF%B9%E6%AF%94%EF%BC%9A%60use%60%20-%20%60include-all%60%20-%20%E5%8F%8C%E5%B1%82%20%60filter%60)
  * [#四、完整代理组设计](%23%E5%9B%9B%E3%80%81%E5%AE%8C%E6%95%B4%E4%BB%A3%E7%90%86%E7%BB%84%E8%AE%BE%E8%AE%A1)
  * [#四·五、📊 代理组架构设计流派对比](%23%E5%9B%9B%C2%B7%E4%BA%94%E3%80%81%F0%9F%93%8A%20%E4%BB%A3%E7%90%86%E7%BB%84%E6%9E%B6%E6%9E%84%E8%AE%BE%E8%AE%A1%E6%B5%81%E6%B4%BE%E5%AF%B9%E6%AF%94)
  * [#五、规则集（rule-providers）](%23%E4%BA%94%E3%80%81%E8%A7%84%E5%88%99%E9%9B%86%EF%BC%88rule-providers%EF%BC%89)
  * [#六、精准路由规则](%23%E5%85%AD%E3%80%81%E7%B2%BE%E5%87%86%E8%B7%AF%E7%94%B1%E8%A7%84%E5%88%99)
  * [#六·五、📊 规则集来源与格式对比](%23%E5%85%AD%C2%B7%E4%BA%94%E3%80%81%F0%9F%93%8A%20%E8%A7%84%E5%88%99%E9%9B%86%E6%9D%A5%E6%BA%90%E4%B8%8E%E6%A0%BC%E5%BC%8F%E5%AF%B9%E6%AF%94)
  * [#六·六、📊 `fake-ip-filter` 两种配置方式对比](%23%E5%85%AD%C2%B7%E5%85%AD%E3%80%81%F0%9F%93%8A%20%60fake-ip-filter%60%20%E4%B8%A4%E7%A7%8D%E9%85%8D%E7%BD%AE%E6%96%B9%E5%BC%8F%E5%AF%B9%E6%AF%94)
  * [#七、更精细的 DNS：nameserver-policy](%23%E4%B8%83%E3%80%81%E6%9B%B4%E7%B2%BE%E7%BB%86%E7%9A%84%20DNS%EF%BC%9Anameserver-policy)

* **[第三阶段：进阶篇 —— TUN、dialer-proxy、性能极致](%E7%AC%AC%E4%B8%89%E9%98%B6%E6%AE%B5%EF%BC%9A%E8%BF%9B%E9%98%B6%E7%AF%87%20%E2%80%94%E2%80%94%20TUN%E3%80%81dialer-proxy%E3%80%81%E6%80%A7%E8%83%BD%E6%9E%81%E8%87%B4)**
  * [#一、TUN 透明代理](%23%E4%B8%80%E3%80%81TUN%20%E9%80%8F%E6%98%8E%E4%BB%A3%E7%90%86)
  * [#二、dialer-proxy：代理链的正确姿势](%23%E4%BA%8C%E3%80%81dialer-proxy%EF%BC%9A%E4%BB%A3%E7%90%86%E9%93%BE%E7%9A%84%E6%AD%A3%E7%A1%AE%E5%A7%BF%E5%8A%BF)
  * [#三、WireGuard + dialer-proxy（WARP 套娃）](%23%E4%B8%89%E3%80%81WireGuard%20%2B%20dialer-proxy%EF%BC%88WARP%20%E5%A5%97%E5%A8%83%EF%BC%89)
  * [#三·五、📊 `listeners` 分区端口 vs 统一端口](%23%E4%B8%89%C2%B7%E4%BA%94%E3%80%81%F0%9F%93%8A%20%60listeners%60%20%E5%88%86%E5%8C%BA%E7%AB%AF%E5%8F%A3%20vs%20%E7%BB%9F%E4%B8%80%E7%AB%AF%E5%8F%A3)
  * [#三·六、📊 `tunnels` 直通隧道](%23%E4%B8%89%C2%B7%E5%85%AD%E3%80%81%F0%9F%93%8A%20%60tunnels%60%20%E7%9B%B4%E9%80%9A%E9%9A%A7%E9%81%93)
  * [#四、子规则（sub-rule）](%23%E5%9B%9B%E3%80%81%E5%AD%90%E8%A7%84%E5%88%99%EF%BC%88sub-rule%EF%BC%89)
  * [#五、性能调优](%23%E4%BA%94%E3%80%81%E6%80%A7%E8%83%BD%E8%B0%83%E4%BC%98)
  * [#六、进阶 DNS 完整配置](%23%E5%85%AD%E3%80%81%E8%BF%9B%E9%98%B6%20DNS%20%E5%AE%8C%E6%95%B4%E9%85%8D%E7%BD%AE)
  * [#六·五、📊 `nameserver-policy` 写法对比：geosite vs rule-set 引用](%23%E5%85%AD%C2%B7%E4%BA%94%E3%80%81%F0%9F%93%8A%20%60nameserver-policy%60%20%E5%86%99%E6%B3%95%E5%AF%B9%E6%AF%94%EF%BC%9Ageosite%20vs%20rule-set%20%E5%BC%95%E7%94%A8)
  * [#七、完整进阶配置模板](%23%E4%B8%83%E3%80%81%E5%AE%8C%E6%95%B4%E8%BF%9B%E9%98%B6%E9%85%8D%E7%BD%AE%E6%A8%A1%E6%9D%BF)
  * [#八、常见问题与排查](%23%E5%85%AB%E3%80%81%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E4%B8%8E%E6%8E%92%E6%9F%A5)
  * [#附录：推荐资源](%23%E9%99%84%E5%BD%95%EF%BC%9A%E6%8E%A8%E8%8D%90%E8%B5%84%E6%BA%90)