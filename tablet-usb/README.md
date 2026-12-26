# 平板 USB 联网

查看连接、运行日志和故障提示。暂停仅影响本次插线；登录联网登记与当前连接分开。

## 构建与启动

从仓库根目录执行：

```powershell
pwsh -NoProfile -File .\tablet-usb\build.ps1 -OutputDirectory .\tablet-usb\build-stage
```

此命令只生成暂存程序，**暂存 EXE 不能直接运行**：它固定读取 `D:\APP\Android\tablet-usb\tablet-usb.ps1`。核对并测试暂存 EXE 后，须显式部署为 `D:\APP\Android\tablet-usb\bin\TabletUsb.exe`，并确保该目录旁有对应版本的脚本，再从快捷方式或该部署路径启动。暂存程序可能连接到那一路径下已有的安装，不会自动使用本仓库的引擎副本。

## 使用前请确认

默认部署到 D:\APP\Android\tablet-usb，配套 platform-tools、PowerShell 7.2+。模块面向兼容的已授权 Android 设备，需要 Magisk、USB 调试与 Windows ICS。不要在不支持的机型安装模块。--startup 是真实联网操作，不是离线测试。
