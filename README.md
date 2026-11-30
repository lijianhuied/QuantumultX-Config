# QuantumultX 自用优化配置

> ## ★ 国内手机请用这个订阅地址（jsDelivr CDN，国内直连）
> ```
> https://cdn.jsdelivr.net/gh/lijianhuied/QuantumultX-Config@main/QuantumultX_Final.conf
> ```
>
> 备用（GitHub 原链，需手机已挂代理才能下载）：
> ```
> https://raw.githubusercontent.com/lijianhuied/QuantumultX-Config/main/QuantumultX_Final.conf
> ```

## 为什么有多个版本

| 文件 | 用途 |
|---|---|
| **`QuantumultX_Final.conf`** | **★ 最终版，推荐使用**（CDN 版 + 语法已修复） |
| `QuantumultX_CDNv2.conf` | 早期 CDN 版，**[mitm] 段有重复 hostname，导入会报语法错误，不要用** |
| `QuantumultX_CDN.conf` | 同上，有语法错误，不要用 |
| `QuantumultX.conf` | 原始版（规则源走 raw.githubusercontent.com，需代理） |

⚠️ 早期版本存在 `[mitm]` 段 `hostname` 字段重复的问题，圈 X 会报
「配置文件语法错误, duplicated field」。已在新文件名 `QuantumultX_Final.conf` 中修复。

## 国内手机连不上 GitHub 的两个原因

1. **订阅链接本身**在 raw.githubusercontent.com → 换 jsDelivr CDN
2. **配置内的规则源**也在境外 → 即使配置下载成功，规则照样拉不下来 → 全部换 CDN

CDN 版把配置内**所有**境外引用（规则源、task 脚本、resource_parser、图标）全部换成 jsDelivr，
国内不挂代理也能完整加载。内容与原源逐个 MD5 校验一致。

## 这个配置解决什么问题

修复**「开了代理之后，抖音等国内网站/APP 打不开」**。

### 根因

原配置的国内直连分流用的是 `ASN.China.list`（按 ASN 运营商段分流），
而抖音、淘宝、京东这些站点主要走的是 **CDN 域名**，ASN 规则匹配不到 →
落到最后的 `final, 兜底分流` → 走代理出口 → 平台判定为异地 IP → 视频刷不出来、提示异地登录。

### 做了哪些改动

| 改动 | 说明 |
|---|---|
| 新增 **ChinaMax 国内直连全集** | blackmatrix7 的 12 万条国内域名直连规则，挂在 `[filter_remote]` 最前面，优先级最高 |
| 新增 **国内主流 App 本地直连兜底** | 抖音/字节系/淘宝/天猫/支付宝/京东/QQ/微信/B站/快手/小红书/美团/拼多多/银行/12306/音乐平台等 50+ 域名，写在 `[filter_local]`，不依赖远程更新 |
| **抖音系域名加入 `dns_exclusion_list`** | `douyin.com` / `byteimg.com` / `amemv.com` 等走国内 DNS 解析，避免被污染后拿到异常地址 |
| **兜底分流 `direct` 提到第一位** | 原来默认是「自动选择」（走代理），现在未收录的国内冷门站默认直连，不会再被代理 |
| **全部境外源换 jsDelivr CDN** | 国内手机不挂代理也能拉全配置与全部规则 |
| **波点音乐去广告** | 屏蔽开屏与贴片广告请求 |

### 原有能力全部保留

原配置 31 个远程规则源经检测**全部存活**，一个没删：规则修正、广告终结者、微信直连、苹果服务、国际媒体、哔哩哔哩、Spotify/油管/知乎/微博/高德/网易云/闲鱼净化、小红书去水印、百度网盘净化与倍速、微信解封 URL、BOXJS 等。

## 使用方法

1. Quantumult X → **配置** → 右上角「下载」→ 粘贴上面的 **CDN 版**订阅链接
2. 节点订阅**请在软件内单独添加**，不要写进本文件（文件是公开的）
3. 若某个 App 仍打不开，在 `[filter_local]` 补一行：
   ```
   host-suffix, 域名, direct
   ```

## 常见问题

**Q：点「下载」提示"无法连接服务器"？**
A：说明你在用 GitHub 原链。改用上面的 **jsDelivr CDN 地址**，国内直连可用。

**Q：抖音还是刷不出来？**
A：① 确认圈 X 已切到本配置；② 检查 `分流匹配优化` 开关是否关闭；③ 若仍不行，把具体域名发出来加进 `[filter_local]`。

**Q：微信转圈 / 消息收不到？**
A：已内置微信直连分流；若仍异常，关闭圈 X 的「兼容性增强」开关（会牺牲部分去广告效果）。

**Q：为什么波点音乐没有 VIP 会员功能？**
A：付费内容的鉴权由服务器动态下发，本地重写规则无法伪造，也不属于规避版权保护措施的范围。本配置提供的是**去广告**（屏蔽开屏与贴片）。

**Q：图标显示不出来？**
A：图标走 CDN 缓存，偶尔加载失败属正常，不影响功能。

## 来源与致谢

- 基础配置：[墨鱼手记 @ddgksf2013](https://github.com/ddgksf2013/Profile)
- 国内直连规则：[blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)
- 广告规则：[Cats-Team/AdRules](https://github.com/Cats-Team/AdRules)
- 去广告重写：[ddgksf2013/Rewrite](https://github.com/ddgksf2013/Rewrite)
- CDN 加速：[jsDelivr](https://www.jsdelivr.com/)

---
*更新日期：2026-11-30*
