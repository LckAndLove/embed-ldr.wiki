# ECAT Wiki

ECAT 是面向嵌入式设备的纯 C99 固件升级与双向数据传输组件：以单一 `ecat_target_registry_t` 统一承载固件与数据目标（支持 `1..65535` 非零稀疏目标编号且全程零动态内存分配），默认提供 EtherCAT FoE 固件升级入口，并支持可定制通道与同步/异步双向导入导出。本 Wiki 汇总快速上手、系统架构、移植、协议栈接入、固件包工具和故障排查资料。

> **项目状态。** 统一传输管理、单一目标注册表（`1..65535`）、同步/异步双向流、`.efw` 校验与 Ed25519ph 验签、固定上游 SOES 基线及 SSC 同步/异步契约桩均已通过宿主机全量测试；目标 32 位 MCU Flash 掉电恢复、商业 Beckhoff SSC 官方源码栈与 EtherCAT 主站现场联调仍须在产品硬件上实测确认。本 Wiki 严格标明结论的验证范围。

## 导航

- [快速开始](https://github.com/lckandyou-cmyk/ecat/wiki/Getting-Started)
- [多通道与目标区块指南](https://github.com/lckandyou-cmyk/ecat/blob/main/docs/multichannel-bidirectional-framework.md)
- [架构概览](https://github.com/lckandyou-cmyk/ecat/wiki/Architecture)
- [MCU 移植指南](https://github.com/lckandyou-cmyk/ecat/wiki/Porting-Guide)
- [协议栈接入](https://github.com/lckandyou-cmyk/ecat/wiki/Stack-Integration)
- [EFW 打包与签名工具](https://github.com/lckandyou-cmyk/ecat/wiki/EFW-Tooling)
- [测试与验证](https://github.com/lckandyou-cmyk/ecat/wiki/Testing)
- [故障排查](https://github.com/lckandyou-cmyk/ecat/wiki/Troubleshooting)
- [文档约定](https://github.com/lckandyou-cmyk/ecat/wiki/Documentation-Conventions)

## 仓库中的规范资料

- [项目 README](https://github.com/lckandyou-cmyk/ecat/blob/main/README.md)
- [EFW v2 格式规范](https://github.com/lckandyou-cmyk/ecat/blob/main/docs/spec/efw-format-v0.2.md)
- [统一传输架构](https://github.com/lckandyou-cmyk/ecat/blob/main/docs/architecture/unified-transfer-architecture.md)
- [可注册固件目标设计](https://github.com/lckandyou-cmyk/ecat/blob/main/docs/architecture/custom-firmware-targets.md)
- [系统架构说明 (历史基线)](https://github.com/lckandyou-cmyk/ecat/blob/main/docs/architecture/SAD-v0.1.md)
- [SOES 接入分析](https://github.com/lckandyou-cmyk/ecat/blob/main/docs/architecture/soes-integration-options.md)

此 Wiki 是面向集成者的操作入口；格式规范和架构设计文档仍以仓库 `docs/` 中的原始文件为准。
