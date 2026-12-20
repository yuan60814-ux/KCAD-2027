# KCAD 2027

**个人和商业使用均免费的二维 CAD** · Free 2D CAD for personal and commercial use

[下载安装包 · Download](https://github.com/yuan60814-ux/KCAD-2027/releases/latest)　·　[视频教程](https://cad.kambide.xyz/tutorial/)　·　[插件 SDK](https://github.com/yuan60814-ux/KCAD-SDK)　·　[反馈问题](https://github.com/yuan60814-ux/KCAD-2027/issues)　·　[English](#english)

用 KCAD 绘制机械零件图，编辑轮廓，添加尺寸和剖面线。工作图纸保存为 `.kcad`，与其他 CAD 交换图形时可导出 DXF。需要处理 DWG 时，请先用其他工具转换为 DXF。

[![KCAD 2027 中的传动法兰图纸，左侧为带尺寸标注的主视图，右侧为剖视图和局部放大图](KCAD-2027-Flange.png)](KCAD-2027-Flange.kcad)

[下载法兰练习图](https://raw.githubusercontent.com/yuan60814-ux/KCAD-2027/main/KCAD-2027-Flange.kcad) · [观看 48 秒介绍](https://cad.kambide.xyz/free27/KCAD-2027-Free.mp4) · [访问官网](https://cad.kambide.xyz/)

## 第一次画图

1. 打开 [Releases](https://github.com/yuan60814-ux/KCAD-2027/releases)。在 **Assets** 中选择与你的系统匹配的安装包。GitHub 自动生成的 `Source code` 压缩包只包含这个仓库中的文档和练习资料。
2. 启动 KCAD，按 `Ctrl+N` 建立空白图纸。依次输入 `REC`、`0,0`、`@80,40`，每次按回车，画出 80 × 40 的矩形。
3. 输入 `C`，依次指定圆心 `40,20` 和半径 `10`。输入 `Z` 再输入 `E`，让图形充满视图。
4. 按 `Ctrl+S` 保存工作图。想练习阵列与标注，可以打开上方的传动法兰图，对照[系列教程](https://cad.kambide.xyz/tutorial/)第 8–11 课操作。

| 绘图 | 编辑 | 辅助操作 |
| --- | --- | --- |
| `L` 直线 | `M` 移动 | `F3` 对象捕捉 |
| `C` 圆 | `CO` 复制 | `F8` 正交 |
| `REC` 矩形 | `TR` 修剪 | `DI` 测量距离 |

## 手册与插件

[简体中文](KCAD-Manual-zh.md) · [繁體中文](KCAD-Manual-zh_TW.md) · [English](KCAD-Manual-en.md) · [日本語](KCAD-Manual-ja.md) · [Русский](KCAD-Manual-ru.md)

Windows 开发者可以使用 [KCAD-SDK](https://github.com/yuan60814-ux/KCAD-SDK) 为 KCAD 添加菜单、绘图命令和几何测量工具。SDK 免费提供，允许开发免费或收费插件。插件与主程序运行在同一进程中，请只安装可信来源的 DLL。

遇到问题时，请在 [Issues](https://github.com/yuan60814-ux/KCAD-2027/issues) 说明系统版本、KCAD 版本、操作步骤和实际结果。公开提交前请移除客户资料、保密图纸和本机路径。

## English

KCAD 2027 is a desktop 2D drafting application for mechanical drawings. Use layers, object snaps, arrays, dimensions and hatching to turn a part outline into a drawing. Save your working file in KCAD format and use DXF for exchange. Convert DWG files to DXF before opening them.

- **Install** from [release assets](https://github.com/yuan60814-ux/KCAD-2027/releases/latest). GitHub’s automatic source archives contain the public documentation and sample drawing.
- **Draw** a rectangle by entering `REC`, `0,0` and `@80,40` in sequence. Press Enter after each input. Use `C`, `40,20` and `10` to add a centered circle.
- **Learn** with the [English manual](KCAD-Manual-en.md), [tutorials](https://cad.kambide.xyz/en/tutorial/) and [sample drawing](https://raw.githubusercontent.com/yuan60814-ux/KCAD-2027/main/KCAD-2027-Flange.kcad).
- **Extend** KCAD with [the Windows x64 plug-in SDK](https://github.com/yuan60814-ux/KCAD-SDK). You can develop free or paid plug-ins. Install DLLs only from sources you trust.
- **Report** reproducible problems in [Issues](https://github.com/yuan60814-ux/KCAD-2027/issues). Remove confidential data and personal information before posting.

[使用许可与第三方组件 · License and third-party components](NOTICE.md)　·　[Website](https://cad.kambide.xyz/en/)
