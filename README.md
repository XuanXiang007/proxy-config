# Proxy Config · 代理配置

适用于 iOS 的 Shadowrocket 和 Stash 绕过大陆配置。局域网和中国大陆流量优先直连，Google 走代理，未匹配的流量交给当前代理节点。两个客户端使用不同格式的规则库，个别网站的分流结果可能不同。

## 下载与更新

在对应客户端导入主配置时，复制下表的 Raw 链接。节点订阅单独保存在设备上。

| 客户端 | 主配置 | 更新地址 |
| --- | --- | --- |
| Shadowrocket | [Bypass-China.ini](./Bypass-China.ini) | [Raw](https://raw.githubusercontent.com/XuanXiang007/proxy-config/main/Bypass-China.ini) |
| Stash 5.1+ | [Bypass-China-Stash.yaml](./Bypass-China-Stash.yaml) | [Raw](https://raw.githubusercontent.com/XuanXiang007/proxy-config/main/Bypass-China-Stash.yaml) |

## Shadowrocket

在「配置」里从上表的 Raw 地址导入并选用 `Bypass-China.ini`。已导入过的设备可直接更新。首页「全局路由」选「配置」。只用一个节点时，在首页选中该节点即可。

### iPhone 和 iPad 的一次性设置

| 位置 | 建议 | 作用 |
| --- | --- | --- |
| 设置 → 代理 → 代理类型 | HTTP | 让支持系统代理的请求使用系统代理，其余由 TUN 接管 |
| 设置 → 按需求连接 → 始终开启 | 需要常驻时打开 | 断开或重启后自动重连 |
| 设置 → 延迟测试方法 | CONNECT | 用 HTTP 请求查看节点是否能访问测试站 |
| 首页 → 全局路由 → 启用回退 | 固定 VPS 时关闭 | 避免连接失败后从首页选中其他出口 |
| 首页 → 全局路由 → 分组 → 简单模式 | 固定 VPS 时关闭 | 让 `Relay` 只切换入口，保留首页选中的落地节点 |

这些开关由每台设备管理。无需开启全局「前置代理」、强制 TUN 模式、HTTPS 解密或长期日志。

### 五地入口与固定 SS 出口

> 原来用 `youtu` 双跳的用户更新后，请在本地 SS 节点的「代理通过」中重新选择 `Relay` 并保存。单跳用户无需设置此分组。

1. 首页将目标订阅的备注设为 `Airport`。打开配置内的代理分组 `Relay`，检查香港、日本、新加坡、美国、台湾的节点是否已匹配。
2. 在首页编辑本地 Shadowsocks 落地节点，点「代理通过」，选择 `Relay` 并保存。回到首页，**选中 SS 落地节点**。规则里的 `PROXY` 使用这个出口。直接指定 `Relay` 会跳过 VPS。
3. 打开代理网站核对出口 IP。切换 Wi-Fi 和蜂窝网络后，确认新连接仍从 VPS 出口访问。

`Relay` 按名称筛选订阅内的入口。测试地址为 `http://www.gstatic.com/generate_204`，周期 600 秒，超时 5 秒，切换公差 50 毫秒。分组按使用情况复测入口，没有逐条比较经同一 VPS 的双跳总延迟。中转节点丢失时拒绝连接，节点不支持 UDP 时拒绝相应请求。

### 网站分流

参考 [v2rayN 的绕过大陆规则](https://github.com/2dust/v2rayN/blob/7.25.6/v2rayN/ServiceLib/Sample/custom_routing_white)。[Google 域名](https://github.com/lyl2dora/surge-geosite/blob/domain-set/geosite-google.list)优先走代理，避免 `google.cn` 被大陆直连规则抢先匹配。[局域网域名和大陆域名](https://github.com/Loyalsoldier/surge-rules)、[局域网地址](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Shadowrocket/Lan)和已知大陆 IP 直连，其余走首页选中的代理。

小火箭配置额外将 [Apple 域名集](https://github.com/lyl2dora/surge-geosite/blob/domain-set/geosite-apple.list) 和 `17.0.0.0/8` 设为直连，方便 iCloud 同步和上传。第三方存储地址若未命中这些规则，仍按后续规则分流。

公共 DNS 目标也按上面的规则分流。小火箭使用自己的 GeoIP 库，个别 IP 的归属可能与 v2rayN 不同。`no-resolve` 避免为匹配 IP 额外查 DNS。局域网规则集包含 `198.18.0.0/15`，配置未将它排除在 TUN 之外。

保留 IPv4 设置。`block-quic = all-proxy` 只对代理连接拦截 UDP 443，直连仍可用 HTTP/3。

### DNS

| 场景 | 处理方式 |
| --- | --- |
| 普通网站 | TUN 接管的常规地址查询沿用 Fake IP 映射。代理域名可由远端解析 |
| 需要默认或备用 DNS | Cloudflare DoH 为主，Google DoH 备用，两者均设置 `#proxy` |
| 直连域名、代理节点主机名 | 使用阿里 DoH（`223.5.5.5`），建立代理时无需先连接代理 |
| 本机和局域网 | `localhost` 指向本机。`*.local`、`*.lan`、`*.home.arpa` 请求真实地址并指定系统解析，避免把内网名称交给公共 DoH |

`hijack-dns` 只接管列出的公共 DNS 地址的 53 端口查询。应用自带的加密 DNS 不在此范围内。遇到问题时，在「数据」下临时打开代理和 DNS 日志。检查 `www.bilibili.com` 是否直连、`www.google.cn` 和 `chatgpt.com` 是否走代理，排查完关闭日志。

### 后续更新

「更新配置」会覆盖远程文件中的本地修改，先备份自行添加的规则或分组。只刷新规则集可用「编译配置」。首页订阅和 SS 节点单独保留，切勿将私人订阅、节点地址或密码提交到公开仓库。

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
