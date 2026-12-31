# Proxy Config · 代理配置

适用于 iOS 的 Shadowrocket 和 Stash 绕过大陆配置。局域网和中国大陆流量优先直连，Google 走代理，未匹配的流量交给当前代理节点。两个客户端使用不同的规则库，个别网站的分流结果可能不同。

## 下载与更新

在对应客户端导入主配置时，复制下表的 Raw 链接。节点订阅单独保存在设备上。

| 客户端 | 主配置 | 更新地址 |
| --- | --- | --- |
| Shadowrocket | [Bypass-China.ini](./Bypass-China.ini) | [Raw](https://raw.githubusercontent.com/XuanXiang007/proxy-config/main/Bypass-China.ini) |
| Stash 5.1+ | [Bypass-China-Stash.yaml](./Bypass-China-Stash.yaml) | [Raw](https://raw.githubusercontent.com/XuanXiang007/proxy-config/main/Bypass-China-Stash.yaml) |

## Shadowrocket

导入 INI 文件并选为当前配置，再选择已添加的代理节点。后续可通过文件中的 `update-url` 更新主配置。

局域网和 Apple 规则优先直连，随后依次判断 Google、中国大陆域名和已有目标 IP，最后走代理。外部规则来自 [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)，内容随上游更新。

## Stash

1. 在配置列表中选择「从 URL 下载」，粘贴 Stash 的 Raw 链接。
2. 在「覆写」中从 URL 导入 [节点订阅](https://raw.githubusercontent.com/XuanXiang007/proxy-config/main/Subscription.stoverride)，安装时在「机场订阅链接」填入完整订阅地址，保存并启用。若已启用旧版私人覆写，请先停用旧版。
3. 更新代理集，在 `PROXY` 中手动选择节点。初始选项 `REJECT` 会拒绝需要代理的连接。
4. 如需全天连接，在 Stash 中开启「保持运行」。

主配置只管理 DNS、分流与节点选择。订阅覆写提供远程代理集，每 24 小时检查更新。请勿提交含真实订阅地址的配置或覆写文件。

更换订阅时打开「节点订阅」→「参数」，修改后点「保存并应用」。[覆写模板](./Subscription.stoverride) 负责设置订阅地址、请求头和更新间隔。主配置会自动引入已启用覆写中的所有远程代理集。每台设备单独填写参数。

### 可选功能：五地自动测速与固定 SS 出口

保留「节点订阅」，在「覆写」中从 URL 导入 [VPS.stoverride](https://raw.githubusercontent.com/XuanXiang007/proxy-config/main/VPS.stoverride)。仅在本机输入 Shadowsocks 服务器 IP 或域名、SS 端口、加密方式和完整 SS 密码。请勿填写 SSH 登录凭据。此模板适用于无需插件的 SS 节点。

启用后在 `PROXY` 选择 `youtu`，延迟测试方式使用 HTTP HEAD。保留原分流规则，走代理的连接先经过机场，再从同一个 VPS 出口访问目标。要恢复原来的机场手选模式，停用此覆写并重新选择节点。

- 按生成时的节点名称匹配香港 14 条、日本 8 条、新加坡 8 条、美国 8 条和台湾 4 条，包含 2.5 倍线路。机场新增或改名后需要同步调整模板。
- 每 600 秒测试各条链路到 `http://www.gstatic.com/generate_204` 的延迟，超时 5 秒。当前链路健康时，候选链路快超过 100 毫秒才切换。定时探测会增加耗电和流量。
- 启用后检查出口 IP 是否为 VPS 的出口，尤其在机场节点改名、下线时。测速通过不代表 UDP 可用。

### 分流与 DNS

| 项目 | 行为 |
| --- | --- |
| UDP 443 | 优先拦截，包含大陆目标。TCP 443 不受这条规则影响 |
| Google | 命中 `GEOSITE,google` 时走 `PROXY` |
| 直连 | 局域网、中国公共 DNS 地址和域名、中国大陆 IP 与域名 |
| 其他目标 | 走 `PROXY`，切换节点时无需修改规则 |
| DNS | 默认 Fake IP，常规本地解析用腾讯和阿里普通 DNS。局域网指定后缀使用系统 DNS，部分 STUN 等域名返回真实地址 |
| IP 判断 | `no-resolve` 只检查已有 IP，避免为判断归属额外解析域名 |

[Stash 覆写说明](https://stash.wiki/configuration/override) · [Stash DNS 说明](https://stash.wiki/features/dns-server)

## Shadowrocket 字段参考

### General 字段

| 字段 | 作用 |
| --- | --- |
| `block-quic = all-proxy` | 阻断走代理路径的 QUIC，促使适用连接回落到 TCP。不是全局阻断所有 UDP。 |
| `ipv6 = false` | 禁用 IPv6。 |
| `prefer-ipv6 = false` | 不优先选择 IPv6。与禁用 IPv6 的方向一致。 |
| `udp-policy-not-supported-behaviour = REJECT` | 节点不支持 UDP 时拒绝对应请求，避免隐式回退。 |
| `dns-server` | 默认解析服务。Cloudflare DoH，`#proxy` 表示经代理访问。 |
| `direct-dns-server` | 直连流量的解析服务。当前为腾讯 DNS `119.29.29.29`。 |
| `proxy-dns-server` | 代理节点主机名的解析服务。当前也使用 `119.29.29.29`。 |
| `fallback-dns-server` | 默认 DNS 不可用时的备用服务。Google DoH，经代理访问。 |
| `dns-fallback-system = false` | 关闭向系统 DNS 的备用回退。 |
| `dns-direct-system = false` | 直连域名不采用系统 DNS。 |
| `dns-direct-fallback-proxy = false` | 直连解析失败时不改用代理解析。 |
| `hijack-dns` | 接管发往列出的 Google/Cloudflare 公共 DNS 地址的 53 端口查询。并非拦截一切 DNS 协议。 |
| `update-url` | Shadowrocket 主配置更新地址，已改为新的 `Bypass-China.ini` 路径。 |

### Rule 字段

| 规则 | 作用 |
| --- | --- |
| `RULE-SET / Lan` | 局域网规则集，`DIRECT` 直连。 |
| `DOMAIN-SET / Apple` | Apple 域名清单，`DIRECT` 直连。 |
| `RULE-SET / Apple` | Apple 补充规则集，`DIRECT` 直连。 |
| `RULE-SET / Google` | Google 规则集，交给 `PROXY`。 |
| `DOMAIN-SET / ChinaMaxNoIP` | 中国大陆域名清单，`DIRECT` 直连。 |
| `RULE-SET / ChinaMaxNoIP` | 中国大陆补充规则集，`DIRECT` 直连。 |
| `GEOIP,CN,DIRECT,no-resolve` | 已知目标 IP 属于中国大陆时直连。`no-resolve` 不为该规则单独解析域名。 |
| `FINAL,PROXY` | 最后兜底。未命中的流量代理。 |

`DOMAIN-SET` 用于域名清单，`RULE-SET` 用于规则清单。`DIRECT` 表示直连，`PROXY` 由 Shadowrocket 当前代理策略负责。先匹配的规则优先执行。
