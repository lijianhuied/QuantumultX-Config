# QuantumultX 自用优化配置

> ## ★ 国内手机请用这个订阅地址（v3 · jsDelivr CDN · 国内直连）
> ```
> https://cdn.jsdelivr.net/gh/lijianhuied/QuantumultX-Config@main/QuantumultX_v3.conf
> ```
>
> 备用（GitHub 原链，需手机已挂代理才能下载）：
> ```
> https://raw.githubusercontent.com/lijianhuied/QuantumultX-Config/main/QuantumultX_v3.conf
> ```

## 版本对照

| 文件 | 用途 |
|---|---|
| **`QuantumultX_v3.conf`** | **★ v3，强烈推荐**（语法正确 + 国内主流全量直连，1026 条规则） |
| `QuantumultX_v2.conf` | **有语法错误，不要用**（用了 regexp 规则，导入报错） |
| `QuantumultX_Final.conf` | v1（语法正确，但抖音精选仍打不开） |
| `QuantumultX_CDNv2.conf` / `QuantumultX_CDN.conf` | 早期版，**有语法错误，不要用** |
| `QuantumultX.conf` | 原始版（规则源走 raw，需代理） |

## v3 解决了什么

### 1. 「配置文件语法错误, line 158」的真正原因

v2 用了 `regexp` 规则，但 **Quantumult X 的 `filter_local` 只支持九种规则类型**：

> HOST、HOST-SUFFIX、HOST-WILDCARD、**HOST-KEYWORD**、USER-AGENT、
> IP-CIDR、IP6-CIDR、GEOIP、IP-ASN —— **不含 REGEXP**

所以 QX 解析器直接判语法错误。v3 全部改用 `host-keyword`：

```
host-keyword, .douyin, direct     # 只命中 xxx.douyin.*，不误伤 xxxdouyin.com
host-suffix, 163.com, direct       # 数字类用精确匹配，避免 xxx163evil.com 误伤
```

### 2. 抖音精选刷不出来

抖音精选走字节的 **snssdk / zijie / ztdcdn** 体系，
而 blackmatrix7 的 ChinaMax 里**这批域名缺失**（实测缺 34 个，含 `snssdk.com`、`ztdcdn.com`）。

v3 做了三层覆盖：
- **host-keyword × 240**：`.douyin` `.snssdk` `.zijie` `.byte*` `.volccdn` 等整族子域
- **host-suffix × 700**：含 300+ 字节系域名 + 全部国内主流 App/网站
- **ip-cidr × 88**：国内 IP 段（**不依赖 GeoLite2 数据库**）

⚠️ 若你没在圈 X「其他设置 → GeoLite2」填过数据库来源，`geoip, cn, direct` 是失效的，
ip-cidr 这 88 条能兜住。

### 3. DNS 侧

`dns_exclusion_list` 扩充到 30+ 国内域名（抖音系、字节系、阿里腾讯、B站、小红书、拼多多…），
全部走国内 DNS 解析，避免污染后拿到异常地址。

## 使用方法

1. Quantumult X → **配置** → 右上角「下载」→ 粘贴上面的 **v3 订阅链接**
2. 节点订阅**请在软件内单独添加**，不要写进本文件（文件是公开的）
3. 若某个 App 仍打不开，在 `[filter_local]` 补一行：
   ```
   host-suffix, 域名, direct
   ```

## 常见问题

**Q：导入报"无法连接服务器"？**
A：说明你在用 GitHub 原链。改用上面的 **jsDelivr CDN 地址**。

**Q：导入报"配置文件语法错误"？**
A：说明你在用旧版本（`QuantumultX_v2.conf` / `QuantumultX_CDN*.conf`）。
改用 `QuantumultX_v3.conf`。

**Q：抖音还是刷不出来？**
A：① 确认圈 X 已切到 v3；② 关闭「分流匹配优化」开关；③ 若仍不行，
把圈 X「日志」里该请求的域名发出来，我加进 `[filter_local]`。

**Q：微信转圈 / 消息收不到？**
A：已内置微信直连分流；若仍异常，关闭圈 X 的「兼容性增强」开关（会牺牲部分去广告效果）。

**Q：图标显示不出来？**
A：图标走 CDN 缓存，偶尔加载失败属正常，不影响功能。

**Q：为什么波点音乐没有 VIP 会员功能？**
A：付费内容的鉴权由服务器动态下发，本地重写规则无法伪造，也不属于规避版权保护措施的范围。
本配置提供的是**去广告**（屏蔽开屏与贴片）。

## 来源与致谢

- 基础配置：[墨鱼手记 @ddgksf2013](https://github.com/ddgksf2013/Profile)
- 国内直连规则：[blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)
- 广告规则：[Cats-Team/AdRules](https://github.com/Cats-Team/AdRules)
- 去广告重写：[ddgksf2013/Rewrite](https://github.com/ddgksf2013/Rewrite)
- CDN 加速：[jsDelivr](https://www.jsdelivr.com/)

---
*更新日期：2026-11-30*
