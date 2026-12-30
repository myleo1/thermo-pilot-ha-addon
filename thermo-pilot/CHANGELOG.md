# 更新日志

## 1.2.2

- 修复威能官方网关（`ha_vaillant`）一键自动匹配漏配回水温度的问题，补齐真实英文实体后缀 `*_return_flow_temperature`。
- 自动匹配升级为同设备前缀精确匹配优先并排除后缀冲突（`flow_temp` 排除 `*_return_flow_temperature`，`fault` 排除 `*_gateway_fault_list_1`），并为 `ebus_status` 补充 `binary_sensor.*_ebus_status` 兜底。

## 1.2.1

- 修复威能官方网关（`ha_vaillant`）与 `eBUS` `Currenterror` 收到 `65535` / `0xFFFF` / 全 `F` 空故障槽占位值时每 30 分钟误报「锅炉故障」的问题，真实故障码仍正常告警。
- 更新故障列表传感器提示说明。

## 1.2.0

- 首发 Home Assistant Add-on（支持 `amd64` / `aarch64` 双架构）。
- 支持 HA 侧边栏 Ingress 相对路径与默认免重复登录（`ingress_auto_auth`）。
- 支持 Supervisor 自动连接当前 HA（免填地址与长期访问令牌，Token 不落盘）。
- 支持 MQTT 用户名/密码认证及首次启动自动发现本机 Mosquitto 服务。
- 扩充 MQTT Discovery 实体：新增供水温度、回水温度、燃烧调制比例、瞬时功率、水压、今日采暖估气/估费、火焰/水泵/生活热水状态及「快捷模式」`select` 控制实体。
