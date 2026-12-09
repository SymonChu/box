#### Changelog 1.2.12 - 09-12-2026
- fix(mms): 开代理后彩信下载不下来。彩信走运营商的 mms/WAP APN，网关（如 10.0.0.172:80）只能从该 APN 内访问；此前 TUN/透明代理把彩信应用的流量全部接管，包发不出去也拉不回来，表现为一直「正在下载」/下载失败
- feat(service): 启动时按 `mms_packages`（精确）+ `mms_package_keywords`（包名包含）从 `packages.list` 解析彩信应用 UID，TUN 模式写进 `tun.exclude-uid`（core 模式同样生效，配置里没这个键会自动补一行）；透明代理模式（tproxy/redirect/mixed 以及 TUN+CNIP 策略路由）加 owner-uid RETURN 直连规则
- feat(settings): 新增 `mms_bypass` / `mms_packages` / `mms_package_keywords`，预置 AOSP、Google、三星、华为、荣耀、vivo、OPPO、一加、小米等常见彩信包名；升级后默认开启
- 注意: 彩信应用被排除出代理后，它自己的普通上网流量也走直连；若仍下不来，用 `pm list packages | grep -iE 'mms|messaging'` 查出本机包名加进 `mms_packages`
- 回归: settings.ini 解析、UID 解析（含无彩信应用/空表）、core 与 blacklist 两种模式的 exclude-uid 改写、重复启动幂等、YAML 合法性

#### Changelog 1.2.11 - 13-10-2026
- feat(webui): 新增本机订阅填写页（busybox httpd, 只监听 127.0.0.1:9099, 带访问令牌+URL 白名单），手机浏览器即可填订阅，不用改任何配置文件
- feat(service): 启动/重启自动拉起订阅页，停止时一并关闭；模块 WebUI 入口指向订阅填写页
- fix(cgi): urldecode 改为查表法（busybox ash 的 printf %b 不认 \xHH）
- 设置项: webui_enable/webui_port/webui_token（settings.ini）

#### Changelog 1.2.10 - 13-10-2026
- fix(mihomo): proxy-provider 补上 proxy: DIRECT，修复订阅更新一直 403（拉订阅请求此前会被分流规则送进代理节点，等于用机场节点问机场要订阅）
- fix(tool): update_mihomo_providers 自动生成的 provider 块同步补 proxy: DIRECT，避免覆盖用户手改

#### Changelog 1.2.8 - 13-06-2026
- fix(log): 统一脚本日志输出 (dfa2661)
- fix(net): 修复 TUN 模式下黑白名单与 fake-ip 连接异常 (ec78ef8)
- fix(net): 移除 net.inotify 并发锁，优化日志输出与防回环规则更新 (461f767)
- 提交上一版缺失的 box.tool 修改 (f98a590)
- feat: 优化网络规则刷新 (9f615f4)
- refactor: 重构代理规则与内核配置覆写，新增性能模式与其余模式 CNIP 兼容 (ea408a1)

#### Changelog 1.2.7 - 04-04-2026
- 重构网络与 iptables 规则框架，增强 TProxy/IPv6 与网络匹配稳定性
- 新增 CNIP（ipset）分流能力，并提供 upcnip 更新命令
- 安装恢复流程补充 gid.list.cfg

#### Changelog 1.2.6 - 06-11-2025
- 优化 WebUI 不再是固定 dashboard 目录
- 为模块安装新增删除更新残留选项，新增超时自动选择
- 为更新订阅新增自动修改 mihomo 的 proxy-providers 配置内容

#### Changelog 1.2.5 - 02-10-2025
- 优化安装脚本优化 service 的 singbox 部分内容
- 增加 GitHub Token 密钥填写
- 精简优化默认 mihomo 配置

#### Changelog 1.2.4 - 23-08-2025
- 优化与重构

# Changelog

