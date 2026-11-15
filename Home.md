# ECAT Wiki

ECAT 是面向嵌入式设备的 C99 固件升级与数据传输组件：默认提供 EtherCAT FoE 固件升级入口，也提供目标注册、可定制通道和同步双向数据导入/导出接口。本 Wiki 汇总快速上手、系统架构、移植、协议栈接入、固件包工具和故障排查资料。

> 项目仍处于研发阶段。宿主测试不能替代目标 MCU、真实协议栈和主站上的联调验证。本文会标明结论的验证范围。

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
- [系统架构说明](https://github.com/lckandyou-cmyk/ecat/blob/main/docs/architecture/SAD-v0.1.md)
- [SOES 接入分析](https://github.com/lckandyou-cmyk/ecat/blob/main/docs/architecture/soes-integration-options.md)

此 Wiki 是面向集成者的操作入口；格式规范和架构设计文档仍以仓库 `docs/` 中的原始文件为准。
