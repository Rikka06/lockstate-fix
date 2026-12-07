<div align="center">

<img src="assets/kirby-banner.svg" alt="Lockstate Fix - 安全启动状态修复模块" width="100%">

<br><br>

<img src="https://metaknee.neocities.org/welcome.gif" alt="Welcome" height="28">

<p>
  专为解决 Android 环境检测（如春秋检测）中「证书链篡改」异常而设计的轻量级 Root 模块。<br>
  通过将 <code>ro.secureboot.lockstate</code> 锁定为 <code>locked</code>，实现 <strong>免重启即时生效</strong> 与 <strong>开机持久化保持</strong>。
</p>

<p>
  <a href="https://github.com/Rikka06/lockstate-fix/releases">
    <img src="https://img.shields.io/github/v/release/Rikka06/lockstate-fix?style=for-the-badge&color=FF85B3&labelColor=5A2A6E" alt="GitHub Release">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-GPL%20v3-9B7EDE?style=for-the-badge&labelColor=5A2A6E" alt="License GPL v3">
  </a>
</p>

<p>
  <a href="https://kernelsu.org">
    <img src="https://img.shields.io/badge/KernelSU-Supported-7AE582?style=flat-square&labelColor=5A2A6E" alt="KernelSU">
  </a>
  <a href="https://github.com/tiann/KernelSU">
    <img src="https://img.shields.io/badge/SukiSU-Supported-C4A7E7?style=flat-square&labelColor=5A2A6E" alt="SukiSU">
  </a>
  <a href="https://github.com/bmax121/APatch">
    <img src="https://img.shields.io/badge/APatch-Supported-FF9ECE?style=flat-square&labelColor=5A2A6E" alt="APatch">
  </a>
  <a href="https://github.com/topjohnwu/Magisk">
    <img src="https://img.shields.io/badge/Magisk-Supported-8FD3FE?style=flat-square&labelColor=5A2A6E" alt="Magisk">
  </a>
</p>

<p>
  ✦ <a href="#快速下载">快速下载</a> ✦
  <a href="#效果对比">效果对比</a> ✦
  <a href="#核心特性">核心特性</a> ✦
  <a href="#安装使用">安装使用</a> ✦
  <a href="#工作原理">工作原理</a> ✦
  <a href="#交流与联系">交流与联系</a> ✦
</p>

<img src="https://metaknee.neocities.org/Blinkies/graphics/gif-longbuterflyblue.gif" alt="Blue Butterfly Divider">

</div>

## ✦ 快速下载

| 获取方式 | 下载地址 | 文件大小 | 说明 |
| :--- | :--- | :---: | :--- |
| **GitHub Releases** | [前往最新稳定版](https://github.com/Rikka06/lockstate-fix/releases/latest) | `2.84 KB` | 推荐，包含完整版本更新说明 |
| **仓库直链** | [LockstateFix-v1.0.0.zip](https://github.com/Rikka06/lockstate-fix/raw/main/LockstateFix-v1.0.0.zip) | `2.84 KB` | 直接下载当前主分支打包文件 |

<details>
<summary>🔎 查看文件 SHA-256 校验码</summary>

```text
59d9a60bd9fe8e1959c9fdad3e408ad4327cb0398768a6901082a87e8ba07fc7  LockstateFix-v1.0.0.zip
```

</details>

<div align="center">
  <img src="https://metaknee.neocities.org/Blinkies/graphics/heartdiv.gif" alt="Heart Divider">
</div>

## ✦ 效果对比

<div align="center">

| 修复前 · 提示证书链篡改 | 修复后 · 状态正常锁定 |
| :---: | :---: |
| <img src="assets/problem_cert_chain.jpg" alt="修复前：提示证书链篡改" width="300"> | <img src="assets/solution_fixed.jpg" alt="修复后：状态锁定正常" width="300"> |

</div>

<div align="center">
  <img src="https://metaknee.neocities.org/Blinkies/graphics/gif-longbuterflyblue.gif" alt="Blue Butterfly Divider">
</div>

## ✦ 核心特性

- **⚡ 免重启即刷即用**：安装脚本在刷入阶段直接写入系统属性，完成后即可直接打开检测软件验证，无需重启。
- **🔒 开机持久化锁定**：结合静态属性声明与开机自启脚本，防止设备重启后属性值回退导致检测重新报错。
- **✨ 状态感知与一键自检**：模块卡片动态显示 `[已锁定]` 状态标签，在管理器中点击 **Action** 按钮即可随时自检并修复。
- **☁️ 零后台极简纯净**：仅在安装、开机初始化与手动自检时触发，无常驻守护进程，零内存与电量占用。

### 兼容环境

| 维度 | 兼容范围 |
| :--- | :--- |
| **Root 框架** | KernelSU / SukiSU / APatch / Magisk |
| **系统版本** | Android 9 及以上 |
| **处理器架构** | ARM64 / ARM / x86_64 |

<div align="center">
  <img src="https://metaknee.neocities.org/Blinkies/graphics/heartdiv.gif" alt="Heart Divider">
</div>

## ✦ 安装使用

1. 从上方 [快速下载](#快速下载) 获取最新的 `LockstateFix-v1.0.0.zip` 模块包。
2. 打开手机上的 **KernelSU / SukiSU / APatch / Magisk** 管理器。
3. 进入「模块」页面，选择「从本地安装」并刷入下载的 ZIP 文件。
4. 刷入完成后属性即刻生效，直接打开检测应用测试即可；后续正常重启设备也会自动保持锁定。

> [!TIP]
> 如需随时核验锁定状态，可在 Root 管理器的模块卡片中点击 **执行 / Action** 按钮，脚本将自动检测并在未锁定时即时修复。

<div align="center">
  <img src="https://metaknee.neocities.org/Blinkies/graphics/gif-longbuterflyblue.gif" alt="Blue Butterfly Divider">
</div>

## ✦ 工作原理

部分环境检测工具会读取系统属性 `ro.secureboot.lockstate`，当该属性值不为 `locked` 时即判定为证书链异常。本模块通过 `resetprop` 将属性安全重写为锁定状态：

```bash
resetprop -n ro.secureboot.lockstate locked
```

<details>
<summary>📂 查看模块文件与生命周期说明</summary>

| 文件 | 触发时机 | 职责 |
| :--- | :--- | :--- |
| `system.prop` | 系统启动早期 | 静态声明 `ro.secureboot.lockstate=locked` |
| `customize.sh` | 模块安装阶段 | 检测运行环境，立即锁定属性并配置脚本权限 |
| `service.sh` | 开机完成后 | 二次校验并保底锁定，同步更新模块卡片状态标签 |
| `action.sh` | 手动点击 Action | 输出当前属性值，若检测到异常则即时执行修复 |

</details>

<div align="center">
  <img src="https://metaknee.neocities.org/Blinkies/graphics/heartdiv.gif" alt="Heart Divider">
</div>

## ✦ 致谢与参考

- **核心属性思路**：酷安 [@JeTeeZnTmaxQwQ](https://www.coolapk.com/feed/73437573?s=MWM0NTlmY2MzNjYyOTBnNmE5NTkxZmF6a1651)
- **检测参考文档**：[Chunqiu-Detector-Problem-solution](https://github.com/mingzun09/Chunqiu-Detector-Problem-solution)
- **编写辅助**：Gemini 3.7 Flash
- **像素动图素材**：[metaknee.neocities.org](https://metaknee.neocities.org/)

## ✦ 交流与联系

| 平台 | 信息 / 入口 |
| :--- | :--- |
| **开发者** | XIAN |
| **QQ 交流群** | `605389940` |
| **酷安** | [访问主页 @XIAN](https://www.coolapk.com/u/3564176) |
| **哔哩哔哩** | [访问个人空间](https://b23.tv/Zks8L7W) |
| **抖音** | [访问主页](https://v.douyin.com/oFVtoEuk6yQ/) |

## ✦ 开源协议

本项目基于 [GPL-3.0 License](LICENSE) 开源。

<div align="center">

<br>

<img src="https://metaknee.neocities.org/Blinkies/privacy-is-a-hr.gif" alt="Privacy is a human right">

<br><br>

<img src="https://metaknee.neocities.org/Blinkies/graphics/flowerfield.gif" alt="Flower Field Footer">

</div>
