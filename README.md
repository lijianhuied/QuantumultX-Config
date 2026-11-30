# QuantumultX 自用优化配置

> ## ★ 国内手机请用这个订阅地址（v2 · jsDelivr CDN · 国内直连）
> ```
> https://cdn.jsdelivr.net/gh/lijianhuied/QuantumultX-Config@main/QuantumultX_v2.conf
> ```
>
> 备用（GitHub 原链，需手机已挂代理才能下载）：
> ```
> https://raw.githubusercontent.com/lijianhuied/QuantumultX-Config/main/QuantumultX_v2.conf
> ```

## 版本对照

| 文件 | 用途 |
|---|---|
| **`QuantumultX_v2.conf`** | **★ v2，强烈推荐**（修复抖音精选 + 国内主流全量直连，797 条规则） |
| `QuantumultX_Final.conf` | v1（语法已修复，但抖音精选仍打不开） |
| `QuantumultX_CDNv2.conf` / `QuantumultX_CDN.conf` | 早期版，**有语法错误，不要用** |
| `QuantumultX.conf` | 原始版（规则源走 raw，需代理） |

## v2 解决了什么

### 1. 抖音精选刷不出来

抖音精选（以及番茄、头条等字节系子产品）走的是字节的 **snssdk / zijie / ztdcdn** 体系，
而 blackmatrix7 的 ChinaMax 里**这批域名缺失**（实测缺 34 个，包括 `snssdk.com`、`ztdcdn.com`、
`byteintl.com`）——域名匹配不到 → 走代理 → 判定异地 → 精选流加载失败。

**解决方式**：新增 **17 条 regexp 规则**，一次性兜住整个字节系（含所有没被列举的冷门子域）：

```
regexp,.*\.(douyin|amemv|snssdk|zijie|ztdcdn|bytedance|byted|byteimg|...)\..*$, direct
```

域名再怎么变都追得上，比逐条列举稳得多。同时补全了 **300+ 个字节系域名**。

### 2. 国内主流网址全量直连

v2 的 `[filter_local]` 共 **797 条规则**：

| 规则类型 | 数量 | 覆盖范围 |
|---|---|---|
| `regexp` | 17 | 字节/阿里/腾讯/百度/京东/美团/拼多多/哔哩/网易/快手/小红书/招聘/房产/教育/医疗/运营商/物流/视频等整族子域 |
| `host-suffix` | 687 | 国内主流 App 与网站（含 300+ 字节系） |
| `ip-cidr` | 88 | 国内 IP 段 |

⚠️ **ip-cidr 那 88 条很关键**：如果你没在圈 X「其他设置 → GeoLite2」里填过数据库来源，
`geoip, cn, direct` 是**完全失效**的，这段 IP 规则能兜住。

### 3. DNS 侧

`dns_exclusion_list` 扩充到 30+ 国内域名（抖音系、字节系、阿里腾讯、B站、小红书、拼多多…），
全部走国内 DNS 解析，避免污染后拿到异常地址。

## 使用方法

1. Quantumult X → **配置** → 右上角「下载」→ 粘贴上面的 **v2 订阅链接**
2. 节点订阅**请在软件内单独添加**，不要写进本文件（文件是公开的）
3. 若某个 App 仍打不开，在 `[filter_local]` 补一行：
   ```
   host-suffix, 域名, direct
   ```

## 常见问题

**Q：导入时报"无法连接服务器"？**
A：说明你在用 GitHub 原链。改用上面的 **jsDelivr CDN 地址**。

**Q：导入报"配置文件语法错误, duplicated field"？**
A：说明你在用旧版本（`QuantumultX_CDNv2.conf` / `QuantumultX_CDN.conf`）。
改用 `QuantumultX_v2.conf`。

**Q：抖音还是刷不出来？**
A：① 确认圈 X 已切到 v2；② 关闭「分流匹配优化」开关；③ 若仍不行，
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
