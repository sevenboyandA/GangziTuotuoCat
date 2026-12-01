# GangziTuotuoCat · 刚子与妥妥

GTCat 双猫协同桌面宠物，Windows 10 / 11 x64 发行版 **v0.3.46**。

左猫「刚子」响应鼠标操作，右猫「妥妥」响应键盘输入。功能包括拖动、抚摸、缩放与托盘菜单，详细说明见 [README-Windows.txt](README-Windows.txt)。

## 下载与运行

在本仓库的 [Releases](../../releases) 下载 `GTCat-Windows-x64-v0.3.46.zip` 并完整解压。

- 免安装：运行 `GTCat.exe`，保持 `Resources` 文件夹与程序位于同一目录。
- 安装：运行 `Install-GTCat.exe`，按照提示操作。
- 卸载：使用 `Uninstall-GTCat.exe` 或 Windows 已安装应用中的卸载入口。

## 发布与验证状态

本仓库提供现有 Windows 二进制发行文件及资源，目前不包含源代码，也不提供 macOS 版本。

已完成 ZIP CRC 检查、三个 EXE 的 SHA-256 校验以及 48 张 PNG 的文件校验；尚未完成 Windows 10/11 实机启动、交互、安装与卸载测试，因此本次发布不代表全部功能验收通过。三个 EXE 未包含嵌入式 Authenticode 签名。

发行 ZIP 的 SHA-256：

```text
0c09598074ac3ba7ca36ed8962556d32743c8428ac44e5f8f4513ff8e4cbf98d
```

各 EXE 校验值见 [SHA256SUMS.txt](SHA256SUMS.txt)。原始使用说明中涉及隐私、联网及卸载行为的声明，尚未通过源码审计与动态测试独立验证。

## 许可

保留原发行包的 [MIT License](LICENSE.txt) 与原作者版权信息。
