# 架构概览

## 组件边界

ECAT 将升级与双向数据传输拆成五层：

| 层 | 职责 | 仓库入口 |
| --- | --- | --- |
| EFW 工具 | 将现有映像封装为包，并检查格式、元数据、签名和 CRC | [`ecat-efw`](https://github.com/lckandyou-cmyk/ecat/blob/main/ecat-efw)、[`tools/`](https://github.com/lckandyou-cmyk/ecat/blob/main/tools) |
| 协议与通道适配 | 将 SOES / SSC FoE 回调、宿主文件流或自定义端点事件映射至统一传输层 | [`include/ecat_foe_soes.h`](https://github.com/lckandyou-cmyk/ecat/blob/main/include/ecat_foe_soes.h)、[`include/ecat_foe_ssc.h`](https://github.com/lckandyou-cmyk/ecat/blob/main/include/ecat_foe_ssc.h)、[`include/ecat_transport_endpoint.h`](https://github.com/lckandyou-cmyk/ecat/blob/main/include/ecat_transport_endpoint.h) |
| 统一传输与目标注册 | 独占会话租约仲裁、单一目标注册表、ACL 检查及同步/异步双向流调度 | [`include/ecat_transfer.h`](https://github.com/lckandyou-cmyk/ecat/blob/main/include/ecat_transfer.h)、[`include/ecat_target_registry.h`](https://github.com/lckandyou-cmyk/ecat/blob/main/include/ecat_target_registry.h) |
| 固件升级核心 | 验证 EFW 头与身份策略、执行擦写/回读双重 CRC、可选验签与防回滚提交 | [`include/ecat_foe_core.h`](https://github.com/lckandyou-cmyk/ecat/blob/main/include/ecat_foe_core.h)、[`include/ecat_foe_core_async.h`](https://github.com/lckandyou-cmyk/ecat/blob/main/include/ecat_foe_core_async.h) |
| 目标存储驱动 | 通过设备本地分区配置执行同步或异步擦写、回读、失效标记和提交 | [`include/ecat_foe_target.h`](https://github.com/lckandyou-cmyk/ecat/blob/main/include/ecat_foe_target.h)、[`include/ecat_foe_target_async.h`](https://github.com/lckandyou-cmyk/ecat/blob/main/include/ecat_foe_target_async.h) |

项目不包含 EtherCAT 协议栈、MCU 厂商 Flash 驱动或 Bootloader 启动交接逻辑。集成工程负责串行化协议栈与核心调用，并提供设备本地身份、分区、升级结果和失败恢复策略。

## 多入口与单一目标注册表

FoE（SOES / SSC）、宿主文件流参考入口（[`include/ecat_transfer_file.h`](https://github.com/lckandyou-cmyk/ecat/blob/main/include/ecat_transfer_file.h)）与自定义双向通道（`ecat_transport_endpoint_t`）统一接入 `ecat_transfer_t` 并共享同一个 `ecat_target_registry_t`（旧兼容包装已移除）。共享一个核心的传输管理器复用同一独占租约，调用必须串行化；独立管理器共享物理设备时，集成方须另行保证板级互斥。

`ecat_target_registry_t` 是全库固件（`ECAT_TARGET_TYPE_FIRMWARE`）与普通数据（`ECAT_TARGET_TYPE_DATA`）目标的唯一权威配置：支持任意非零 `uint16_t` 稀疏目标 ID（`1..65535`，其中 `1..4` 规范名为 `MCU`/`FPGA`/`SII`/`EEPROM`，`5..65535` 唯一规范名为 `T0005`～`TFFFF`），总槽位数受 `ECAT_TARGET_REGISTRY_MAX_BLOCKS` 静态约束（默认 16），全程零动态内存分配。ACL 默认关闭，启用白名单后按通道、目标和读写方向校验权限；ACL 不提供通道身份认证。签名验证及防回滚依设备本地配置决定，不能假设默认开启。

FoE 是默认构建入口，文件流参考入口可选；仓库没有内置 UART/CAN 等物理通信驱动。`ecat_transfer_t` 同时支持同步与非阻塞异步的固件及数据导入/导出调度（原生 SOES 仍为纯同步协议机，遇到异步目标会在前置钩子拒绝）。详细架构与契约见[统一传输架构](https://github.com/lckandyou-cmyk/ecat/blob/main/docs/architecture/unified-transfer-architecture.md)、[可注册固件目标设计](https://github.com/lckandyou-cmyk/ecat/blob/main/docs/architecture/custom-firmware-targets.md)与[多通道与目标区块指南](https://github.com/lckandyou-cmyk/ecat/blob/main/docs/multichannel-bidirectional-framework.md)。

## 固件数据流

```text
应用映像 .bin
  → ecat-efw pack 生成 .efw
  → EtherCAT 主站通过 FoE 发送
  → 从站协议栈适配器处理 WRQ / DATA / ERR
  → 核心解析头部、校验项目/硬件/目标及载荷
  → 本地存储驱动失效标记、擦除和写入
  → 核心比较传输 CRC 与物理回读 CRC
  → 可选验签及本地策略检查
  → 驱动提交镜像有效标记
```

这是一种责任划分示意。EFW 中的项目、硬件和目标信息用于兼容性检查，不能决定物理地址。写入基址与上限完全来自设备本地驱动配置。

## 会话与提交

同步驱动路径的关键顺序是先初始化驱动并使旧有效标记失效，再按需擦除和写入；数据完整后从目标存储回读校验，成功才提交有效标记。中途失败应由驱动清理并保持映像无效。驱动契约、失败回调语义和防回滚模式见 [`include/ecat_foe_target.h`](https://github.com/lckandyou-cmyk/ecat/blob/main/include/ecat_foe_target.h)。

异步路径使用固定缓冲区和调用方提供的 start/poll 操作，在应用主循环推进耗时操作；协议栈可在操作未完成时对同一数据包返回 BUSY，收到匹配重试后再确认。异步接口不替应用决定 Flash 控制器、超时和调度策略。具体接入示例见 [`examples/ssc_async/README.md`](https://github.com/lckandyou-cmyk/ecat/blob/main/examples/ssc_async/README.md)。

## 安全与验证边界

- CRC32 用于发现意外损坏，不认证发布者。
- Ed25519ph 验签默认关闭；启用时由设备本地配置受信公钥和验签后端。验签不能替代启动映像检查、防回滚或掉电恢复。
- 单分区设备可能在校验完成前已擦除旧映像；“失败时保持无效”不等于“断电后仍有可启动旧固件”。
- 宿主模拟可验证逻辑契约，不能证明真实 Flash、ESC、协议栈或主站行为。当前范围见[验证状态](https://github.com/lckandyou-cmyk/ecat/wiki/Testing)。

更多设计背景和限制见 [`docs/architecture/SAD-v0.1.md`](https://github.com/lckandyou-cmyk/ecat/blob/main/docs/architecture/SAD-v0.1.md)、[`docs/architecture/soes-integration-options.md`](https://github.com/lckandyou-cmyk/ecat/blob/main/docs/architecture/soes-integration-options.md) 及 [EFW v2 格式规范](https://github.com/lckandyou-cmyk/ecat/blob/main/docs/spec/efw-format-v0.2.md)。
