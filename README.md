# FaceBiometricFix (PGIM10)

面向 OPPO PGIM10（ColorOS 14 / Android 14，SDK 34）的 LSPosed 模块，基于
[WAYYYAW/FaceBiometricFix](https://github.com/WAYYYAW/FaceBiometricFix) 适配，使用
libxposed API 102。

> 非官方衍生版本。与上游作者、OPPO、Google、LSPosed、libxposed 无隶属关系，也未获得其认可或支持。

## 功能

- 修正 ColorOS 14 在面部传感器上报私有强度 `4095` 时，普通应用 BiometricPrompt
  预检被判定为强度不足的问题。
- 仅影响普通应用的 `PreAuthInfo` 预检路径。
- `com.android.systemui` 与 `com.coloros.codebook` 保持原生路径。
- 不修改锁屏逻辑，也不做全局的硬件强度覆写。

## 环境

- OPPO PGIM10，ColorOS 14 / Android 14（SDK 34）。
- 支持 libxposed API 102 的 LSPosed。
- 作用域：系统框架（`system`）。

## 安装

1. 通过 LSPosed 管理器或本模块仓库的 Release 安装 APK。
2. 在 LSPosed 管理器中启用 **FaceBiometricFix (PGIM10)**。
3. 作用域选择 **系统框架**。
4. 重启设备。

## 版本与包名

- 应用包名：`io.github.pensivecar5231.facebiometricfix`
- 当前版本：v1.1（versionCode 2）
- v1.1 按 LSPosed 模块仓库要求更改了应用包名，Hook 逻辑未变。
- v1.1 与旧版 v1.0（`com.dsh.facebiometricfix`）是两个不同的应用，请勿同时启用。

## 验证记录

v1.0 已在目标 PGIM10 上启用并重启验证，LSPosed 日志中出现:

```text
OK: PreAuthInfo app context hook
OK: app-only 4095 strength check
Bypassing 4095 strength for com.azure.authenticator (requested=15)
```

v1.1 仅更改包名与版本号，Hook 逻辑与 v1.0 相同。

## 风险

本模块会放宽普通应用的生物识别强度要求，可能影响设备安全策略和应用对生物识别的依赖。
请在自有设备上使用，并自行评估风险。回滚方法：在 LSPosed 管理器中停用模块并重启，
或卸载模块应用。

## 源码、许可与版权

- 源码与完整文档：https://github.com/PensiveCar5231/FaceBiometricFix-PGIM10
- 本版本源码标签：https://github.com/PensiveCar5231/FaceBiometricFix-PGIM10/tree/v1.1
- 更新记录：https://github.com/PensiveCar5231/FaceBiometricFix-PGIM10/releases
- 许可：GPL-3.0-only，完整文本见本仓库 `LICENSE`。
- 本适配版权：Copyright (C) 2026 PensiveCar5231。
- 上游版权：Copyright (C) 2026 WAYYYAW 及 FaceBiometricFix 贡献者。
- 详细版权、署名、第三方组件与再分发说明：
  [COPYRIGHT.md](https://github.com/PensiveCar5231/FaceBiometricFix-PGIM10/blob/main/COPYRIGHT.md) /
  [COPYRIGHT.zh-CN.md](https://github.com/PensiveCar5231/FaceBiometricFix-PGIM10/blob/main/COPYRIGHT.zh-CN.md)。
