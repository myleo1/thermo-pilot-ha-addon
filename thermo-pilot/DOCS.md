# ThermoPilot Home Assistant Add-on 使用说明

ThermoPilot 是第三方全本地化燃气壁挂炉与水地暖智能控制引擎，内置 5 步初始化向导、动态多房间看板、燃气阶梯账本与单向消息中心。

- **完整文档**：https://wiki-thermo.leosgo.com
- **在线演示**：https://thermo-demo.leosgo.com

## 核心特性（Add-on 版）

1. **零门槛连接当前 Home Assistant**：启动后自动通过 Supervisor 代理与令牌连接当前 HA，无需手动创建长期访问令牌（Long-Lived Access Token），也无需填写 `ha_url`。
2. **自动发现 Mosquitto**：首次启动自动尝试从 Supervisor 读取本机 Mosquitto 服务地址与认证账密（如使用外部 MQTT Broker，可在向导或设置页手动修改）。
3. **侧边栏 Ingress 免重复登录**：默认开启 `ingress_auto_auth`，从 HA 侧边栏打开时自动信任来自 Supervisor（`172.30.32.2`）的请求；若额外映射了 `8095` 独立端口，建议在设置页设置 ≥8 位管理密码。
4. **数据持久化与授权不丢失**：SQLite 历史库、每日热备与激活凭证统一保存在 Add-on 专属 `/data` 目录，随 HA 备份与加载项升级完整保留。

## 首次启动步骤

1. 在加载项页点击 **启动**，并建议勾选 **在侧边栏显示** 与 **看门狗**；
2. 点击左侧 **ThermoPilot** 进入看板；
3. 按提示完成激活与 **5 步初始化向导**（首次默认开启「试运行模式」，核对无误后再关闭）。

## 关于 PWA 锁屏推送

Home Assistant 侧边栏（Ingress）运行在动态子路径 iframe 中，浏览器不支持注册 Service Worker 锁屏推送。如需手机锁屏通知，请在「配置 → 网络」中打开 `8095/tcp` 端口并通过 HTTPS 反代访问，或在 ThermoPilot 设置页配置企业微信 / 钉钉 / 飞书 / Bark / Server酱 等外部通知通道。
