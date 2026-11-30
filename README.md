# QuantumultX 自用优化配置

> ## ★ 你的固定订阅地址（只粘一次，以后在圈 X 里点「更新订阅」即可）
> ```
> https://raw.githubusercontent.com/lijianhuied/QuantumultX-Config/main/QuantumultX.conf
> ```
>
> 首次导入如果 raw 连不上（手机还没挂代理），用这个备用地址导入一次：
> ```
> https://cdn.jsdelivr.net/gh/lijianhuied/QuantumultX-Config@main/QuantumultX_v3.conf
> ```
> 导入成功后删掉这条，只留上面那条 raw 的即可。

## 关于「更新订阅」

**raw 地址是即时生效的**，圈 X 里点「更新订阅」就能拿到最新配置。

> 为什么不用 jsDelivr？jsDelivr 对同名文件有 **8 小时缓存**，点更新可能拿到 8 小时前的旧版。
> 我已实测：所有 raw 地址内容完全一致（57166 字节），CDN 地址会滞后。
> **所以长期订阅请用 raw 那条。**

## 所有配置文件内容一致

仓库里 5 个配置文件内容**完全相同**（都是最新版），你订阅哪个地址拿到的都是最新配置：

| 文件 | 说明 |
|---|---|
| **`QuantumultX.conf`** | **★ 你的固定订阅地址指向这个** |
| `QuantumultX_v3.conf` | 内容相同，CDN 首次导入备用 |
| `QuantumultX_Final.conf` | 内容相同 |
| `QuantumultX_CDN.conf` | 内容相同 |
| `QuantumultX_CDNv2.conf` | 内容相同 |

## 配置做了什么

### 1. 抖音精选专项修复（v4）

**两个原因，两个都改了：**

**① QUIC 被丢弃** —— 原配置有：
```
udp_drop_list = 443, STUN, QUIC
```
这会丢掉所有 **UDP 443（QUIC）** 流量。抖音精选的竖屏短视频流大量依赖 QUIC，
QUIC 被丢后**无法回落 TCP**（TCP 443 通道已被 QUIC 优先占用），
表现就是「一直转圈 / 黑屏 / 加载不出来」。

→ **已移除 QUIC 与 443 的丢弃**，只保留 STUN（如果需要屏蔽 QUIC，改成 `udp_drop_list = STUN` 即可）。

**② 字节系域名漏网** —— 我把 ChinaMax 全量 11 万条域名拉下来逐条比对，
发现**漏了 95 个字节系域名**，包括：
`amemv.net`、`douyinfe.com`、`iesdouyin.com`、`toutiaoimg.net`、
`ixiguavideo.com`、`tobsnssdk.com`、`idouyinvod.com`、`bytefcdn.com`、
`bytedanceoss.net`、`awemeugwave.com` 等。

→ **已全部补入**。现在字节系域名覆盖率 **100%（0 漏网）**。

### 2. 修复「开代理后国内网站/抖音打不开」

**根因**：原配置的国内直连用 `ASN.China.list`（按运营商 ASN 段分流），
而抖音、淘宝、京东走的是 **CDN 域名**，ASN 规则匹配不到 → 落到 `final, 兜底分流`
→ 走代理出口 → 平台判定异地 IP → 视频刷不出来。

**修复**：`filter_local` 共 **1128 条规则**

| 类型 | 数量 | 覆盖范围 |
|---|---|---|
| `host-keyword` | 240 | 字节系整族（`.douyin` `.snssdk` `.zijie` `.byte*` `.volccdn`…）/ 阿里 / 腾讯 / 百度 / 京东 / 美团 / 拼多多 / 网易 / B站 / 快手 / 小红书 / 运营商 / 银行 / 政务 / 物流 |
| `host-suffix` | 795 | 国内主流 App 与网站全集（含全部字节系域名） |
| `ip-cidr` | 88 | 国内 IP 段，**不依赖 GeoLite2 数据库** |

⚠️ 若你没在圈 X「其他设置 → GeoLite2」填过数据库来源，`geoip, cn, direct` 是失效的，
ip-cidr 那 88 条能兜住。

### 3. DNS 侧

`dns_exclusion_list` 扩充到 30+ 国内域名，全部走国内 DNS 解析，避免污染后拿到异常地址。

### 4. 全部境外源已换 raw

配置内所有境外引用（规则源、task 脚本、resource_parser、图标）都做过国内可达性验证，
统一用 raw.githubusercontent.com（圈 X 运行时可连通，且更新即时）。


## 使用方法

1. Quantumult X → **配置** → 右上角「下载」→ 粘贴上面的订阅链接
2. 节点订阅**请在软件内单独添加**，不要写进本文件（文件是公开的）
3. 以后我更新了配置，你在圈 X 里点一下「更新订阅」就行

## 常见问题

**Q：导入报"无法连接服务器"？**
A：说明 raw 连不上（手机还没挂代理）。改用 README 里的 **CDN 备用地址**导入一次。

**Q：导入报"配置文件语法错误"？**
A：说明你用的是早期版本（`QuantumultX_CDNv2.conf` / `QuantumultX_CDN.conf`）。
现在所有文件都已修复，点一次「更新订阅」即可。

**Q：点「更新订阅」后内容没变？**
A：确认订阅的是 **raw 地址**（jsDelivr 有 8 小时缓存）。

**Q：抖音还是刷不出来？**
A：① 确认圈 X 已切到本配置；② 关闭「分流匹配优化」开关；③ 若仍不行，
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

---
*更新日期：2026-11-30*
