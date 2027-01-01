# Win2K-Reborn

[中文](https://github.com/Win2K-Reborn) | **English**

> **Run modern Windows applications natively on pure, unmodified Windows 2000 SP4 (5.00.2195) — with ZERO kernel modifications and ZERO `system32` pollution.**

---

## 📦 Repositories

| Repository | Description | Status |
| :--- | :--- | :--- |
| [**Win2K-Core**](https://github.com/Win2K-Reborn/Win2K-Core/blob/main/README_EN.md) | Zero-CRT user-mode Win32 API compatibility shims (`w2k_*.dll`), native Win2000 GUI installer stub, and debugging/profiling tools | ✅ Active |
| [**WeChat-Win2K**](https://github.com/Win2K-Reborn/WeChat-Win2K/blob/main/README_EN.md) | **WeChat 3.2.1.156** for pure vanilla Windows 2000 SP4 (Login, Chat, Avatars, Images, Installer) | ✅ Working |
| [**QQ-Win2K**](https://github.com/Win2K-Reborn/QQ-Win2K/blob/main/README_EN.md) | **Tencent QQ 9.7.25.29417** for pure vanilla Windows 2000 SP4 (Login, Captcha, Chat, Image Viewer, Installer) | ✅ Working |
| **Steam-Win2K** | **Steam (Win7 Final)** for pure vanilla Windows 2000 SP4 | 🚧 Coming Soon |

---

## ⚖️ Philosophy & Legal

- **Pure Vanilla Win2000 SP4**: Every project runs strictly in user mode inside its own application directory — never touches `ntoskrnl.exe` or `C:\WINNT\system32`.
- **100% Open Source (MIT)**: Only original C/Python source code, build scripts, and documentation are hosted here. No proprietary third-party binaries are redistributed.
