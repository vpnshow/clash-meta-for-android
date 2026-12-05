<a name="clash-meta-android-tutorial"></a>

# Clash Meta for Android 使用教程

[查看 Eoht 原文](https://eoht.net/serve/antiwall/clash-meta-for-android)

Clash Meta for Android（CMFA）是使用 Mihomo 内核的 Android 客户端。基本流程是导入配置、选中配置和节点、允许 VPN 连接，再通过实际请求验证。支持的协议和参数取决于应用携带的内核版本。

<a name="clash-meta-android-get-subscription-url"></a>

## 第一步：获取订阅地址

登录机场用户中心，复制 **Clash/Mihomo 格式的订阅地址**。安装 CMFA 后，可[从 URL 导入订阅配置](#clash-meta-android-import-subscription)。

复制地址前可关闭浏览器自动翻译，避免链接被改写。

✈️ **VPN机场套餐与价格比较** · [比较机场套餐](https://eoht.net/serve/airport/summary#vpn-airport-plan-comparison)

按价格、流量和套餐类型初筛，再进入详情核对线路、解锁与优惠。

<a name="clash-meta-android-download"></a>

## Clash Meta for Android 客户端下载

<img src="https://i.eoht.net/logo/clash-meta-for-android.webp" alt="" width="28"> [**Clash Meta for Android**](https://github.com/MetaCubeX/ClashMetaForAndroid/releases)

基于 mihomo 内核开发，支持 V2Ray、Trojan、Shadowsocks(R)、Socks 等多种代理协议，适合对速度、稳定性和隐私要求较高的用户。

| 核对项 | 说明 |
| --- | --- |
| 平台 | Android；按发行页选择兼容的系统版本与 CPU 架构 |
| 版本范围 | 截图为既有界面示例；本次未逐版本安装实测，菜单以当前发行版为准 |
| 导入格式 | Clash/Mihomo YAML 配置或对应订阅链接 |
| 权限 | 首次连接允许 Android VPN；后台运行受系统电池策略影响 |

<a name="clash-meta-android-subscription-setup"></a>

## Clash Meta for Android 添加订阅并使用

<a name="clash-meta-android-import-subscription"></a>

### 第二步：导入订阅配置

打开 **Clash Meta for Android** 客户端，点击【配置】：

<img alt="Clash Meta for Android 导入订阅配置" src="https://i.eoht.net/docs/20260102135135983.webp" width="300">

点击右上角【➕】，选择 **从 URL 导入**：

<img alt="Clash Meta for Android 从URL导入" src="https://i.eoht.net/docs/20260102135152264.webp" width="300">

填写配置名称，将订阅链接粘贴到【URL】中。\
**自动更新间隔按服务商要求设置，例如一天一次（1440 分钟），避免频繁请求**，确认无误后点击右上角保存：

<img alt="Clash Meta for Android 保存订阅配置" src="https://i.eoht.net/docs/20260102135205837.webp" width="300">

<a name="clash-meta-android-enable-and-connect"></a>

### 第三步：启用配置并连接

选择刚导入的配置，点击左上角返回：

<img alt="Clash Meta for Android 选择导入的配置" src="https://i.eoht.net/docs/20260102135220682.webp" width="300">

点击【已停止 · 点此启动】，系统会弹出 VPN 连接请求，请务必点击【确定】：

<img alt="Clash Meta for Android 启动代理" src="https://i.eoht.net/docs/20260102135230676.webp" width="300">

首次使用必须允许 VPN 权限，否则软件无法正常工作：

<img alt="Clash Meta for Android 设置权限" src="https://i.eoht.net/docs/20260102135241318.webp" width="300">

<a name="clash-meta-android-nodes-and-proxy-mode"></a>

### 节点与代理模式设置

点击【代理】可切换节点或代理模式：

<img alt="Clash Meta for Android 设置代理模式" src="https://i.eoht.net/docs/20260102135254903.webp" width="300">

<img alt="Clash Meta for Android 切换线路" src="https://i.eoht.net/docs/20260102135305203.webp" width="300">

<img alt="Clash Meta for Android 设置模式" src="https://i.eoht.net/docs/20260102135314327.webp" width="300">

<img alt="Clash Meta for Android 各代理模式区别" src="https://i.eoht.net/docs/20260102135322374.webp" width="300">

> [!TIP]
> **代理模式说明**
>
> - **规则（Rules）**：按当前配置匹配规则，选择 DIRECT、代理策略组或 REJECT
> - **直连（Direct）**：已接管流量直接连接，VPN 接口本身仍可能运行
> - **全局（Global）**：已接管流量交给全局策略组处理

<a name="clash-meta-android-faq"></a>

## Clash Meta for Android 常见问题

<a name="clash-meta-android-first-run"></a>

### 首次运行注意事项

- 从 [原项目 Releases](https://github.com/MetaCubeX/ClashMetaForAndroid/releases) 下载，核对系统版本和 CPU 架构；不确定时仅在发行页提供的情况下选择 universal 包。
- 系统提示安装来源或签名异常时，先核对来源与旧版本签名，不要把关闭全部安全检查作为常规步骤。
- 首次启动允许 VPN 连接；其他 VPN/本地 VPN 广告过滤器可能占用同一接口。
- 状态栏钥匙图标表示 VPN 接口已建立，不代表节点、DNS 和目标网站都可用。

<a name="clash-meta-android-subscription-update-troubleshooting"></a>

### 下载或更新订阅失败的常见原因

1. **订阅地址错误**
   - 请确认从机场后台复制的是最新订阅链接
   - 订阅链接可能会被污染，需重新生成
2. **流量用尽或服务到期**
   - 前往机场后台查看套餐状态
3. **网络问题**
   - 更换网络环境（热点 / WiFi）
   - 关闭并重新启动 Clash
   - 关闭其他 VPN 或代理软件
   - 重启手机或路由器

<a name="clash-meta-android-proxy-modes"></a>

### 代理模式说明

<a name="clash-meta-android-global-mode"></a>

#### 全局模式（Global）

已接管的请求使用全局策略组；它不能把被应用排除名单或系统限制绕过的流量自动纳入代理。切换前确认全局策略组选中了什么出口。

<a name="clash-meta-android-rules-mode"></a>

#### 规则模式（Rules）【推荐】

按当前配置的规则顺序决定直连、代理或拒绝。**规则模式不自动等于“国内直连、国外代理”**；订阅配置、规则集、DNS 和默认规则都会影响结果。模式含义见 [Mihomo 官方全局配置](https://wiki.metacubex.one/config/general/)。

访问目标网站，在连接/日志中检查命中的规则与策略组。可以短暂用全局模式作对照：全局可用而规则模式失败，优先查分流；两种都失败，再查节点、DNS 与网络。切换全局不能保证解锁流媒体。

<a name="clash-meta-android-direct-mode"></a>

#### 直连模式（Direct）

已接管流量直接访问目标，不经过代理节点；它不等于关闭 VPN 服务。需要完全停用时返回主界面停止连接。

<a name="clash-meta-android-troubleshooting"></a>

## 故障排查

<a name="clash-meta-android-installation-troubleshooting"></a>

### 无法安装软件

按错误提示区分系统版本不足、架构不符、签名冲突和来源权限。先从原项目重新下载匹配文件；升级签名不一致时先备份现有配置并核对来源，不直接覆盖或删除数据。

<a name="clash-meta-android-connection-troubleshooting"></a>

### 已选节点但无法翻墙

可能原因：

- Clash 未正常运行（无钥匙图标）
- 节点失效

可在【代理】页面点击 ⚡ 测试。超时只说明该次测试失败，还需区分测试目标、DNS、网络和节点本身；测试通过后打开目标服务，在日志中核对请求、规则与出口。

<a name="clash-meta-android-app-crash-troubleshooting"></a>

### 软件异常退出

可能被系统杀后台，请在系统电池管理中允许后台运行，\
并在软件内开启「自动重启」。

<a name="clash-meta-android-security-tips"></a>

## 安全建议

- 订阅地址通常带有账号令牌，截图和日志对外分享前应遮去完整链接。
- 导入配置前核对来源，不执行来历不明的脚本或安装与基础代理无关的证书。
- Surfboard 使用的配置格式不同，不能把 CMFA 的 YAML 文件直接当作通用配置导入。
