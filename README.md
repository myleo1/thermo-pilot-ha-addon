# ThermoPilot Home Assistant Add-on 仓库

本仓库为 **ThermoPilot**（第三方全本地化燃气壁挂炉与水地暖智能控制引擎）的 Home Assistant 加载项（Add-on）商店元数据仓库。

- **使用文档（Wiki）**：https://wiki-thermo.leosgo.com
- **在线演示（Demo）**：https://thermo-demo.leosgo.com
- **容器镜像**：`ghcr.io/myleo1/thermo-pilot`（支持 `amd64` / `aarch64`）

## 一键添加仓库到 Home Assistant

1. 打开 Home Assistant → **设置 → 加载项 → 加载项商店**；
2. 点击右上角 `⋮` → **仓库**；
3. 添加本仓库地址：
   ```text
   https://github.com/myleo1/thermo-pilot-ha-addon
   ```
4. 刷新商店，找到 **ThermoPilot** 点击 **安装** → **启动** → 勾选「在侧边栏显示」。

> 本仓库仅包含 Add-on 清单、图标与中文文档，不包含 ThermoPilot 源码。
