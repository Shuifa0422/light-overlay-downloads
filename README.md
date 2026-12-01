# Light Overlay — 下载与测试

桌面上的小型硬件监控覆盖层：CPU、GPU、内存、显存、FPS，带一条 FPS 折线。
不注入游戏、不装驱动、不改系统设置。

## 下载

前往 [Releases](https://github.com/Shuifa0422/light-overlay-downloads/releases/latest) 页面，
下载最新的 `LightOverlay-x.y.z-setup.exe`。

| 版本 | 文件 | SHA-256 |
|---|---|---|
| 0.1.0 | `LightOverlay-0.1.0-setup.exe`（2.17 MB） | `52fb1a29fd762ec4f8431a7be2275887df39b8f7d1548c9813fb0467852f8a57` |

校验方法（可选，PowerShell）：

```powershell
Get-FileHash .\LightOverlay-0.1.0-setup.exe -Algorithm SHA256
```

## 安装

1. 双击安装包。
2. 若弹出 **“Windows 已保护你的电脑”**，点 **更多信息 → 仍要运行**。
   程序没有购买代码签名证书，这是未签名软件的常规提示，与你下载的站点无关。
3. 一路“下一步”。安装到当前用户目录，**安装过程不需要管理员权限**。

- 安装位置：`%LOCALAPPDATA%\Programs\Light Overlay`
- 卸载：Windows 设置 → 应用 → Light Overlay → 卸载

## 启动

双击桌面或开始菜单的 **Light Overlay**，Windows 会弹一次 UAC，**请点“是”**。
FPS 采集依赖系统的事件跟踪（ETW）实时会话，必须管理员权限；CPU / GPU / 内存 / 显存不需要。

不想提权也可以在命令行运行 `LightOverlay.exe --no-admin`：FPS 显示 `--`，其余指标正常。

### 热键

| 热键 | 作用 |
|---|---|
| `Ctrl + Alt + O` | 显示 / 隐藏覆盖层 |
| `Ctrl + Alt + Q` | 退出程序 |

托盘图标右键：设置 / 退出。

## 系统要求

- Windows 10 / 11，64 位
- 显卡：AMD 独显或核显可读到完整数据（占用、温度、功耗、显存）；
  NVIDIA / Intel 显卡只能读到占用率与显存，GPU 温度与功耗显示 `N/A`

## 已知限制

- GPU 温度、功耗来自 AMD ADLX，非 AMD 平台不可用。
- FPS 来自系统帧呈现事件，个别带反作弊保护的游戏可能采不到。
- 空闲资源占用：约 0.01% CPU（20 线程机器）、33 MB 内存、GPU 占用 0%。

## 反馈

请附上：Windows 版本、显卡型号、当时前台的程序（游戏名）、问题描述与截图。
崩溃或异常可在“事件查看器 → Windows 日志 → 应用程序”里找 LightOverlay 相关记录。

---

测试版，源码暂未公开。
