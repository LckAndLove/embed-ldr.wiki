# 测试与验证

将证据分为三类：本仓库宿主自动化测试、真实第三方协议栈宿主集成测试，以及目标 MCU/ESC/主站的现场验证。通过前一类不能推导后一类已通过。

| 范围 | 已验证（宿主机自动化） | 尚未验证（待目标实机） |
| --- | --- | --- |
| 统一传输与单一目标注册表 | 同步/异步双向导入导出、`1..65535` 稀疏目标、ACL 权限、独占会话租约与 ABI 防混链测试 | 目标 32 位 MCU 外设中断/DMA 驱动与跨实例物理存储互斥 |
| 固件升级核心、`.efw` 与验签 | 同步/异步全路径模拟存储驱动测试；Monocypher 4.0.3 Ed25519ph 真实签名互操作测试 | 目标 MCU Flash 擦写时序、安全启动、防回滚掉电事务与断电恢复 |
| SOES 接入 | 固定上游四文件源码基线与宿主硬件端口桩集成测试 | 完整协议栈部署、真实 ESC 从站芯片与主站现场联调 |
| Beckhoff SSC 接入 | 同步适配器、单包 BUSY/重试门控及异步固件升级全链路宿主契约桩测试 | 商业 Beckhoff SSC 官方源码接入与 TwinCAT 实机时序联调 |
| `ecat-efw` CLI 工具 | macOS/Linux Python 全套回归及 Windows x64 独立可执行包测试 | 可执行文件代码签名与更多目标主机环境覆盖 |

## 仓库宿主测试

从仓库根目录执行：

```sh
make test
```

默认使用 `clang`，可通过 `CC` 覆盖。该目标编译并运行主机示例、EFW 包工具、核心与驱动 Mock、SSC 适配 Mock、异步核心及相关校验；还需要 Python 3 和 `pdftotext`。详细目标和依赖以 [`Makefile`](https://github.com/lckandyou-cmyk/ecat/blob/main/Makefile) 为准。需要单独运行某组异步用例时，可用 `make test-core-async`、`make test-target-async` 或 `make test-ssc-async`。

宿主用例验证软件契约和模拟故障路径，不测量目标 Flash 擦写时间、总线挂起、掉电原子性、真实 SSC 交互或真实主站行为。

## 多通道与边界测试

`make test` 包含单一目标注册表（含扩展目标 `T0005`～`TFFFF` 与静态 ABI 符号防混链检查）、ACL 权限、同步/异步双向传输、端点、端到端多通道仲裁以及静态库构建矩阵的宿主测试；也可单独运行：

```sh
make test-target-registry
make test-transfer-bidirectional
make test-transport-endpoint
make test-end-to-end
make test-upgrade-build
make test-asan
make test-sentinels
```

这些测试使用模拟驱动，不能证明物理通信、掉电恢复或实际 32 位设备运行。32 位目标交叉编译若环境不支持会明确跳过；即使编译成功也不代表已在目标动态运行。产品集成应验证各通道对各目标的允许/拒绝、导入导出、中断与超时、越界、失败清理及共享设备互斥。

## SOES 集成测试

SOES 源码不随仓库分发。需要先获取项目使用的固定版本，并按 [`examples/bootloader_soes/README.md`](https://github.com/lckandyou-cmyk/ecat/blob/main/examples/bootloader_soes/README.md) 选择其要求的文件目录，再运行：

```sh
make test-soes SOES_DIR=/path/to/soes-test-files SOES_HASH_STRICT=1
make test-bootloader SOES_DIR=/path/to/soes-test-files
```

目标会检查版本哈希并使用仓库中的宿主端口桩运行；哈希检查失败时应确认所取版本，不要直接对滚动分支忽略校验。该测试仍是宿主环境中的固定源码 Harness，不代表物理 ESC、完整板级端口或 TwinCAT 测试。

## SSC 与密码学后端

SSC 接口的 Mock 契约测试包含在宿主目标中，但仓库没有 Beckhoff SSC 源码，因此没有真实 SSC 构建或设备验证。可选 Monocypher 互操作测试需要仓库外的 Monocypher 4.0.3 源码目录：

```sh
make test-monocypher MONOCYPHER_DIR=/path/to/monocypher/src
```

测试具体依赖以 Makefile 检查为准。密码学库互操作测试不能替代设备密钥存储、目标板性能和启动策略验证。

## 产品硬件验证

使用具体 MCU、ESC、协议栈和主站复核分区边界、真实包分段、传输中止、擦写失败、回读校验、验签、防回滚、最终结果报告、掉电恢复、看门狗及启动交接。记录硬件修订、编译器、固件版本、协议栈版本和主站配置。当前仓库没有宣称完成完整真机升级闭环。
