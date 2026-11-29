# 网络优化工具BBR＋5 种VPS节点搭建方案

分類|工具 | 内核 | 主要特点 | github
-- | -- | -- | -- | --
加速|BBR | TCP 优化算法 | 优化 TCP 发送节奏、本身不生成节点 | ー
脚本|singbox全家桶 | 内核：sing-box | 项目文档列出约 12 类协议／传输配置组合， Reality Vision、Hysteria2、TUIC、ShadowTLS、Shadowsocks、Trojan、VMess-WS、VLESS-WS-TLS、H2-Reality、gRPC-Reality、AnyTLS、NaiveProxy| https://github.com/fscarmen/sing-box
脚本|Xray 一键脚本 | 内核：Xray-core  | 13 项配置选项，涵盖 VMess、VLESS、Trojan、Hysteria2、Shadowsocks、SOCKS 等；其中 WS、gRPC、XHTTP、Reality 等组合 | https://github.com/233boy/Xray
脚本|老王singbox四合一| 内核：sing-box  | 主要围绕 VLESS-Reality、Hysteria2、TUIC v5、VMess-Argo 四种组合搭建，也提供添加 AnyTLS、SOCKS5、Shadowsocks 2022 等选项 | https://github.com/eooce/Sing-box
UI面板|3x-ui | 内核：Xray-core | | https://github.com/MHSanaei/3x-ui
UI面板 |s-ui | 内核：sing-box |  | https://github.com/alireza0/s-ui

[TIP]
节点名称通常由代理协议＋传输方式＋安全层组成。例如 VLESS＋RAW（TCP）＋Reality＋Vision：VLESS 负责代理通信，RAW 是传输方式，Reality 提供传输安全与流量外观，Vision 是配套流控。不能只看到 VLESS 或 VMess 的名字，就判断整条节点是否安全。



# 🔖 常用软件
1、安卓Android：[v2rayNG](https://github.com/2dust/v2rayNG/tags)、[Nekobox](https://github.com/starifly/NekoBoxForAndroid/releases)、[Karing](https://github.com/KaringX/karing/tags)

2、电脑Windows：[v2rayN](https://github.com/2dust/v2rayN/tags)、[Hiddify](https://github.com/hiddify/hiddify-next/tags)、[Karing](https://github.com/KaringX/karing/tags)

3、苹果Ios：Karing、Hiddify Proxy & VPN、Shadowrocket(小火箭)

4、软路由Openwrt：[homeproxy](https://github.com/kiddin9/openwrt-packages)，建议使用系统自带的软件库查找更新

