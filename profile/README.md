# Win2K-Reborn

**中文** | [English](https://github.com/Win2K-Reborn/.github/blob/main/profile/README_EN.md)

> **在纯粹的原版 Windows 2000 SP4（5.00.2195）上原生运行现代 Windows 应用程序——零内核修改、不依赖黑翼猫扩展内核、不替换任何 `C:\WINNT\system32` 系统文件。**

---

## 📦 项目列表

| 仓库 | 说明 | 状态 |
| :--- | :--- | :--- |
| [**Win2K-Core**](https://github.com/Win2K-Reborn/Win2K-Core) | 零 CRT 用户态 Win32 API 兼容层（`w2k_*.dll`）、原生 Win2000 安装程序与诊断工具集 | ✅ 持续维护 |
| [**WeChat-Win2K**](https://github.com/Win2K-Reborn/WeChat-Win2K) | 原版 Windows 2000 SP4 适配 **微信 3.2.1.156**（登录、聊天、头像、图片、文件、安装包） | ✅ 完美运行 |
| [**QQ-Win2K**](https://github.com/Win2K-Reborn/QQ-Win2K) | 原版 Windows 2000 SP4 适配 **腾讯 QQ 9.7.25.29417**（密码框、验证码、聊天、图片查看器、安装包） | ✅ 完美运行 |
| **Steam-Win2K** | 原版 Windows 2000 SP4 适配 **Steam（Win7 最终版）** | 🚧 开发中 |

---

## ⚖️ 核心理念与版权声明

- **纯净原版 Win2000 SP4**：所有兼容层均严格运行在应用目录内的用户态（App-Local），绝不修改 `ntoskrnl.exe` 或 `C:\WINNT\system32`。
- **100% MIT 开源**：本组织下所有仓库仅包含原创 C/Python 源码、构建脚本与文档，**不包含任何第三方闭源二进制文件**。
