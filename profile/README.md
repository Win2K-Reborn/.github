# Win2K-Reborn

> **Run modern Windows applications natively on pure, unmodified Windows 2000 SP4 (5.00.2195) — with ZERO kernel modifications and ZERO `system32` pollution.**
>
> **在纯粹的原版 Windows 2000 SP4（5.00.2195）上原生运行现代 Windows 应用程序——零内核修改、不依赖扩展内核、不替换任何 `C:\WINNT\system32` 系统文件。**

---

## 📦 Repositories / 项目列表

| Repository / 仓库 | Description / 说明 | Status / 状态 |
| :--- | :--- | :--- |
| [**Win2K-Core**](https://github.com/Win2K-Reborn/Win2K-Core) | Zero-CRT user-mode Win32 API compatibility shims (`w2k_*.dll`), native Win2000 GUI installer stub, and debugging/profiling tools / 零 CRT 用户态兼容层、原生安装程序与调试工具集 | ✅ Active |
| [**WeChat-Win2K**](https://github.com/Win2K-Reborn/WeChat-Win2K) | **WeChat 3.2.1.156** for pure vanilla Windows 2000 SP4 (Login, Chat, Avatars, Images, Installer) / 原版 Win2000 微信 3.2.1.156 适配 | ✅ Working |
| [**QQ-Win2K**](https://github.com/Win2K-Reborn/QQ-Win2K) | **Tencent QQ 9.7.25.29417** for pure vanilla Windows 2000 SP4 (Login, Captcha, Chat, Image Viewer, Installer) / 原版 Win2000 腾讯 QQ 9.7.25 适配 | ✅ Working |
| **Steam-Win2K** | **Steam (Win7 Final)** for pure vanilla Windows 2000 SP4 | 🚧 Coming Soon |

---

## ⚖️ Philosophy & Legal / 理念与声明

- **Pure Vanilla Win2000 SP4**: Every project runs strictly in user mode inside its own application directory — never touches `ntoskrnl.exe` or `C:\WINNT\system32`.
- **100% Open Source (MIT)**: Only original C/Python source code, build scripts, and documentation are hosted here. No proprietary third-party binaries are redistributed.
