# Shadowrocket 绕过大陆配置

适用于 iPhone 和 iPad。局域网、国内常用网站和命中 Apple 规则的流量直连，命中 Google 规则的域名优先走代理，其余流量交给首页选中的节点。

## 快速导入

在小火箭「配置」页从 URL 导入[主配置](./Bypass-China.ini)。复制下方地址，或长按[配置直链](https://raw.githubusercontent.com/XuanXiang007/proxy-config/main/Bypass-China.ini)复制链接。

```text
https://raw.githubusercontent.com/XuanXiang007/proxy-config/main/Bypass-China.ini
```

1. 选中 `Bypass-China.ini`，点「使用配置」。在「编辑配置」里确认「规则集 URL」显示 **5/5**。
2. 回到首页，将「全局路由」设为「配置」。主配置不含节点，请在首页添加订阅或本地节点。
3. 首次连接前，按下表设置代理类型。单跳时直接选中节点并连接。需要固定 VPS 出口时，按下方双跳步骤设置。

### iPhone 和 iPad 设置

| 位置 | 建议 |
| --- | --- |
| 设置 → 代理 → 代理类型 | 日常推荐 **None（纯 TUN）** |
| 设置 → UDP → 启用转发 | 需要通过代理转发 UDP 时开启，并确认所用节点支持且已启用 UDP 转发 |
| 设置 → 延迟测试方法 | 选 CONNECT，检查节点能否访问测试站 |
| 设置 → 按需求连接 → 始终开启 | 需要自动重连时开启。断线期间仍可能有流量绕过代理 |

**选 None 后仍会按规则分流。** 小火箭通过 TUN 接管流量，不再设置系统 HTTP 代理。首页「全局路由」保持「配置」，直连和代理仍由下方规则决定。

代理类型在每台设备上单独设置，无需修改 `Bypass-China.ini`。如果某个 App 在纯 TUN 下连接异常，可切回 **HTTP**（系统 HTTP 代理配合 TUN），断开并重新连接后再测试。

使用本配置无需开启全局「前置代理」或 HTTPS 解密。

## 可选双跳 · 固定 VPS 出口

设备先连接 `Relay` 选出的入口，再经 VPS 上的 Shadowsocks（SS）节点访问目标。**首页选 SS，SS 的「代理通过」选 Relay。** 直接选中入口会跳过 VPS。

1. 在首页把入口订阅的备注设为 `Airport`。打开配置中的 `Relay` 分组，确认候选节点符合预期。筛选条件是名称包含「香港」「日本」「新加坡」「美国」「台湾」中的任意一个。
2. 编辑本地 SS 节点，点「代理通过」，选 `Relay` 并保存。旧配置的分组名如果不同，更新后要重新绑定。
3. 在「全局路由」里关闭「启用回退」，并在「分组」里关闭「简单模式」。回到首页选中 SS 节点并连接。
4. 检查出口 IP 是否属于 VPS，同时核对新连接使用的中转入口。更新订阅或在 Wi-Fi 和蜂窝网络之间切换后，再检查一次。

`Relay` 通过 `http://www.gstatic.com/generate_204` 测试入口，参数为 `interval=600`、`timeout=5`、`tolerance=50`。测速结果只反映入口访问测试站的表现，无法判断经 VPS 的完整链路延迟。

`close-if-proxy-chain-missing` 用于在客户端识别到中转引用丢失时拒绝连接。分组为空或全部超时时，仍需检查候选节点和实际连接路径。

## 分流顺序

规则参考 [v2rayN 的绕过大陆规则](https://github.com/2dust/v2rayN/blob/7.25.6/v2rayN/ServiceLib/Sample/custom_routing_white)，按以下顺序匹配。

| 顺序 | 匹配范围 | 策略 |
| --- | --- | --- |
| 1 | [Google 域名集](https://github.com/lyl2dora/surge-geosite/blob/domain-set/geosite-google.list)，包括 `google.cn` | 代理 |
| 2 | [Private 域名集](https://github.com/Loyalsoldier/surge-rules/blob/release/private.txt) 和 [LAN 规则集](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/Shadowrocket/Lan/Lan.list) | 直连 |
| 3 | [Apple 域名集](https://github.com/lyl2dora/surge-geosite/blob/domain-set/geosite-apple.list) 和 `17.0.0.0/8` | 直连 |
| 4 | [国内直连域名集](https://github.com/Loyalsoldier/surge-rules/blob/release/direct.txt) 和 GeoIP 判定为中国大陆的已知 IP | 直连 |
| 5 | 其余请求 | 代理 |

- **iCloud** 常用的同步和上传域名由 Apple 规则覆盖。未命中的第三方服务继续按后续规则分流。
- **IP 匹配**使用 `no-resolve`，避免为判断 IP 归属额外查询 DNS。LAN 规则包含 `198.18.0.0/15`，配置没有将该网段排除在 TUN 之外。
- **QUIC** 仅对走代理的连接启用屏蔽，直连仍可尝试 HTTP/3。代理节点不支持 UDP 时，配置要求拒绝相应的 UDP 请求。

## DNS

| 场景 | 解析方式 |
| --- | --- |
| TUN 接管的常规地址查询 | 沿用 Fake IP 映射，代理目标域名可由远端解析 |
| 默认与备用 DNS | Cloudflare DoH 为主，Google DoH 备用，两者均设置 `#proxy` |
| 命中直连域名规则的请求 | 阿里 DoH（`223.5.5.5`） |
| 代理节点本身的域名 | 同样使用阿里 DoH，建立连接前可直接解析节点地址 |
| 本机和指定的局域网名称 | `localhost` 指向 `127.0.0.1`。对 `*.local`、`*.lan`、`*.home.arpa` 请求真实地址并指定系统解析 |

其他命中直连规则的内网名称未必使用系统 DNS。`hijack-dns` 仅针对配置列出的 7 个 IPv4 地址的 53 端口，应用自带的加密 DNS 不在此范围内。

## 更新与排查

- **更新主配置**前备份自己添加的规则和分组。「更新配置」会用远端文件覆盖本地修改。
- **刷新规则集**可用「编译配置」。如果「规则集 URL」未显示 **5/5**，先重试失败项，再使用或编译配置。单项下载成功后仍需重新编译。
- **检查分流**时，在「数据」中临时打开代理和 DNS 日志。用新连接检查 `www.bilibili.com` 是否直连、`www.google.cn` 和 `chatgpt.com` 是否走代理。检查 iCloud 时，上传一个小文件并查看实际传输连接的策略。排查完关闭日志。
- **更新订阅**在首页单独进行。如已开启 iCloud 同步，节点信息可能同步到其他设备。请勿将私人订阅链接、节点凭据或未脱敏日志提交到公开仓库。
