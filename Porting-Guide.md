# MCU 移植指南

本指南给出移植顺序。具体地址、擦除粒度、写入单位和启动流程必须以目标芯片手册及产品分区布局为准；仓库示例中的数值仅供说明。

## 1. 收集目标平台信息

开始修改工程前记录：

- MCU、板卡修订版、Flash 类型和容量，以及启动映像布局。
- ESC/PDI 接口、从站协议栈及版本、EtherCAT 主站和工具链版本。
- FoE 邮箱大小、可用 RAM、写入最小单位、擦除扇区大小与最长操作时间。
- 应用映像校验方式、复位/启动交接方式、看门狗和断电恢复策略。

仓库不捆绑 SOES/SSC 第三方源码。真实 SSC 接口需按项目持有的准确版本适配。

## 2. 建立设备本地配置

从 [`include/ecat_foe_conf_template.h`](https://github.com/lckandyou-cmyk/ecat/blob/main/include/ecat_foe_conf_template.h) 复制并按工程配置 `ecat_foe_conf.h`（定义载荷上限、注册表槽位上限等编译期宏）。在 `ecat_foe_core_cfg_t` 中设置项目名与 ID、硬件 ID/版本及验签/防回滚策略；在单一 `ecat_target_registry_t` 的 `ecat_target_desc_t` 中为每个固件或数据目标注册目标 ID（`1..65535`）、本地容量（`max_size`）、写入对齐粒度（`write_unit`）以及同步或异步驱动回调。

物理基址、分区上限、目标 ID 映射和允许的硬件版本只能来自设备本地配置。不得使用 FoE 文件名、WRQ 参数或 EFW 包中的数据作为物理地址或擦写长度上限。确保每次地址与长度计算都不会越过分区，也不会覆盖 Bootloader、配置区或其他目标。

### 配置头与多编译单元

将模板复制到工程的配置目录，并保证核心及所有包含公开头文件的编译单元使用同一配置。Shell 命令中应保留宏值的双引号：

```sh
cc -Iinclude -I/path/to/config '-DECAT_FOE_CONFIG_HEADER="ecat_foe_conf.h"' -c src/ecat_foe_core.c
```

缓冲区或配置宏跨编译单元不一致时，会在链接阶段因 `ecat_foe_config_abi_v3_...` 符号不匹配报错。注册表的 `ECAT_TARGET_REGISTRY_MAX_BLOCKS` 和 `ECAT_TARGET_REGISTRY_MAX_ACL_RULES` 同样必须跨所有编译单元一致，错配或混用旧对象会产生 `ecat_target_registry_abi_v2_...` 链接错误；对应头文件要求编译器支持 `used` 和 `retain` 属性。

### 多目标与双向传输

`ecat_target_registry_t` 统一承载全部固件（`ECAT_TARGET_TYPE_FIRMWARE`）与普通数据（`ECAT_TARGET_TYPE_DATA`）目标，支持 `1..65535` 稀疏目标 ID，默认容量为 16 个槽位。初始化次序须先完成 `ecat_target_registry_init` 并注册目标描述符，再调用 `ecat_foe_core_init`（`cfg.registry = &registry`）与 `ecat_transfer_init(&transfer, &registry, &core)`。ACL 默认关闭，启用后须为所需通道和目标授予权限；自定义通道身份验证由集成方负责。

导出使用只读接口：无生命周期的纯 read 驱动要求 `read_open`、`read_close` 和 `io.init` 均为空；需要只读打开时必须提供成对的 `read_open` / `read_close`。仅有写生命周期 `io.init` 且没有安全只读关闭时，导出会被拒绝；不能把写提交或写中止用作只读关闭。完整流程见[多通道指南](https://github.com/lckandyou-cmyk/ecat/blob/main/docs/multichannel-bidirectional-framework.md)。

## 3. 实现目标驱动

根据 [`include/ecat_foe_target.h`](https://github.com/lckandyou-cmyk/ecat/blob/main/include/ecat_foe_target.h) 实现介质回调：

1. `init` 建立介质访问；若初始化失败，驱动自行清理部分资源。
2. `invalidate` 必须在任何擦除之前持久地清除旧镜像有效标记。
3. `erase_to` 按本地分区和扇区边界擦除到所需偏移。
4. `write` 只接受合法分区内、符合硬件写入对齐的写入。
5. `read` 从目标介质物理回读，供核心计算回读 CRC。
6. `finalize` 仅在完整性校验后提交有效标记；启用防回滚时改为实现符合断电恢复契约的 `finalize_with_version_floor` 联合提交。
7. `abort` 释放资源并维持无效状态，允许错误路径安全调用。

核心保证同步驱动初始化成功后任何异常至多调用一次 `abort`；成功提交后不会再为该会话调用它。异步固件目标通过 [`include/ecat_foe_target_async.h`](https://github.com/lckandyou-cmyk/ecat/blob/main/include/ecat_foe_target_async.h) 在 `driver.fw_async_ops` 中实现 `start/poll/abort/abort_session`：默认（`async_safe_session_abort = false`）当 `start(INIT)` 立即返回失败时由驱动自行回滚部分资源；仅当驱动显式置 `async_safe_session_abort = true`（承诺未执行 `invalidate` 前 `abort_session` 不破坏旧有效镜像）时，框架才会在 `INIT` 立即失败时调用一次 `abort_session`。驱动必须对具体芯片验证擦写原子性、对齐、缓存一致性、并发访问和掉电行为。单分区覆盖可能无法保留旧映像。

## 4. 接入协议栈并串行调度

按所用协议栈实现 FoE WRQ、DATA、ERR 和升级结束路径的适配。同步回调应确保不会被中断或多个任务并发重入核心。若使用异步目标接口，提供固定缓冲区和 start/poll 驱动操作，并从协议栈主循环规律推进；不要在硬件异步操作期间提前确认尚未完成的数据包。见[协议栈接入](https://github.com/lckandyou-cmyk/ecat/wiki/Stack-Integration)。

## 5. 真机验证门槛

在允许产品升级前，至少确认：

- 区域边界、最大有效映像、无效元数据和禁用目标都不能触及分区外内容。
- 擦除、写入、回读、提交和中止的故障注入都维持预期有效标记状态。
- 传输中断、看门狗复位和各关键写入点断电后的启动选择符合产品策略。
- 用真实从站协议栈和 EtherCAT 主站验证 FoE 分包、超时、重试、终止包、最终升级结果和状态切换。
- 验签、防回滚和升级结果报告按产品配置测试；宿主 Mock 不能证明密码学集成或掉电事务正确。

SOES 示例、配置说明与已知边界见 [`examples/bootloader_soes/README.md`](https://github.com/lckandyou-cmyk/ecat/blob/main/examples/bootloader_soes/README.md)。当前仓库验证覆盖和缺项见[测试与验证](https://github.com/lckandyou-cmyk/ecat/wiki/Testing)。
