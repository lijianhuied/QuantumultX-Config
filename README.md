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

## 仓库文件

| 文件 | 说明 |
|---|---|
| **`QuantumultX.conf`** | **★ 你的订阅地址指向这个**（含最新全部修复） |
| `ChinaIP.list` | 7456 段国内 IP 直连列表（被配置远程引用） |
| `QuantumultX_v3.conf` / `_Final` / `_CDN` / `_CDNv2` | 内容与主配置完全一致，任意地址都可订阅 |
| `README.md` | 本说明 |

## 「抖音主站能刷、抖音精选不能刷」——共修 5 处

### 1. QUIC 被丢弃（最可能的主因）

原配置：
```
udp_drop_list = 443, STUN, QUIC
```
这会丢掉**所有 UDP 443（QUIC）**。抖音精选的竖屏短视频流大量依赖 QUIC，
被丢后**无法回落 TCP**（TCP 443 通道已被 QUIC 优先占用）→ 表现为一直转圈 / 黑屏。

→ **已移除 QUIC 与 443 的丢弃**，只保留 STUN（需要屏蔽 QUIC 时改成 `udp_drop_list = STUN`）。

### 2. 字节系域名漏网 95 个

我把 ChinaMax 全量 11 万条域名拉下来逐条比对，发现漏了 95 个字节域名：
`amemv.net`、`douyinfe.com`、`iesdouyin.com`、`toutiaoimg.net`、
`ixiguavideo.com`、`tobsnssdk.com`、`idouyinvod.com`、`bytefcdn.com`、
`bytedanceoss.net`、`awemeugwave.com` 等。

→ **已全部补入**，字节系域名覆盖率 **100%（0 漏网）**。

### 3. HTTPDNS 让域名规则全部失效（关键机制）

抖音等 App **自行解析域名（HTTPDNS）**，此时 QX 看到的是 **IP 而不是域名** →
所有 `host-suffix` / `host-keyword` 规则**完全失效**，只有 IP 段规则能兜住。

→ 新增远程规则源 **`ChinaIP.list`（7456 段完整国内 IP）**，放在 `filter_remote` 最前面，
优先级最高，且**不依赖 GeoLite2 数据库**。

### 4. DNS 污染

原 `dns_exclusion_list` 含抖音/字节系域名，这些域名走**系统 DNS（运营商 DNS）**，
运营商 DNS 会返回污染地址或 0 条记录。

→ 已移除字节系，让它们走 QX 自己的 `223.5.5.5` / `119.29.29.29`。

### 5. 节点测速全失败

日志里的 `QTXURLChecker: Resolve domain get 0 A and AAAA record for www.gstatic.com`
→ 部分机场的 V6 节点解析不了 gstatic.com，导致**所有节点延迟都测不出来**。

→ `server_check_url` 改为 `http://connectivitycheck.gstatic.com/generate_204`。

## 配置总览

`filter_local` **1040 条**：

| 类型 | 数量 | 覆盖 |
|---|---|---|
| `host-keyword` | 240 | 字节系整族（`.douyin` `.snssdk` `.zijie` `.byte*` `.volccdn`…）/ 阿里 / 腾讯 / 百度 / 京东 / 美团 / 拼多多 / 网易 / B站 / 快手 / 小红书 / 运营商 / 银行 / 政务 / 物流 |
| `host-suffix` | 795 | 国内主流 App 与网站全集（含全部字节系域名） |
| 远程 `ChinaIP.list` | 7456 | 国内 IP 段（HTTPDNS 场景兜底，不依赖 GeoLite2） |

⚠️ 若你没在圈 X「其他设置 → GeoLite2」填过数据库来源，`geoip, cn, direct` 是失效的，
IP 段规则能兜住。

## 使用方法

1. Quantumult X → **配置** → 右上角「下载」→ 粘贴上面的订阅链接
2. 节点订阅**请在软件内单独添加**，不要写进本文件（文件是公开的）
3. 以后我更新了配置，你在圈 X 里点一下「更新订阅」就行

## 常见问题

**Q：导入报"无法连接服务器"？**
A：说明 raw 连不上。改用 README 里的 **CDN 备用地址**导入一次。

**Q：导入报"配置文件语法错误"？**
A：说明用的是早期版本。点一次「更新订阅」即可（现在所有文件都已修复）。

**Q：点「更新订阅」后内容没变？**
A：确认订阅的是 **raw 地址**（jsDelivr 有 8 小时缓存）。

**Q：抖音精选还是刷不出来？**
A：需要**请求级别的日志**才能定位。圈 X 内「日志」页面只有系统级输出，
请到 **右下角小风车 → 活动（Activity）**，刷一次抖音精选，把活动记录里的
`douyin` / `snssdk` / `amemv` / `byte` 相关行发我，我据此加规则。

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
- 国内 IP 段：[17mon/china_ip_list](https://github.com/17mon/china_ip_list)
- 广告规则：[Cats-Team/AdRules](https://github.com/Cats-Team/AdRules)
- 去广告重写：[ddgksf2013/Rewrite](https://github.com/ddgksf2013/Rewrite)

---
*更新日期：2026-11-30*
