# OpenD2K 中文版

> 给 [OpenD2K](https://github.com/OpenD2K/opend2k)（《沙丘 2000》原生开源重制版）加简体中文界面和 Android 文件夹选择功能。

[![License: GPL-3.0-or-later](https://img.shields.io/badge/License-GPL--3.0--or--later-blue.svg)](https://www.gnu.org/licenses/gpl-3.0.html)

---

## 这是什么

[OpenD2K](https://github.com/OpenD2K/opend2k) 是一个用现代 C++ 重写的《沙丘 2000》（Westwood, 1998），支持 Windows / macOS / Linux / Android / iOS。它本身不含游戏数据，需要你自备。

本项目是它的**增量补丁**，加了三样东西：

### 1. 简体中文界面

选项页一键切换 `Chinese UI → On`，覆盖约 230 条高频 UI 文本：菜单、选项、按钮、提示、多人游戏、数据页。

未翻译的条目自动回落英文，不会出现空白。

### 2. Android「选择文件夹」

上游在 Android 上**不支持**选择文件夹 —— SDL3 的 `SDL_ShowOpenFolderDialog` 在安卓直接返回 `SDL_Unsupported()`（见 `src/dialog/android/SDL_androiddialog.c`）。

这意味着安卓用户只能通过 `.exe` 安装包导入游戏数据，没法直接用已经解包好的 `Dune 2000` 文件夹。

本补丁用 `ACTION_OPEN_DOCUMENT_TREE` + JNI 桥接补上了这个能力：

- 数据页新增「**选择文件夹（游戏数据）...**」按钮
- 调起系统文件选择器，选中文件夹后自动递归复制进 app 私有目录
- 复制完成自动识别，无需再手动指定路径

### 3. 中文字体

OpenD2K 的 UI 字体（Play.ttf）是**编译期嵌入二进制**的，只有拉丁 + 西里尔字形，没有汉字。

本补丁在构建时自动从 Noto Sans CJK 生成只含所需汉字的子集（约 139 KB），替换掉嵌入字体。

---

## 快速开始

### 下载

到 [Actions](../../actions) 页找最近一次成功的构建，下载 **Artifacts → OpenD2K-CN-APK**。

或者自己构建，见 [BUILD.md](BUILD.md)。

### 安装

APK 是 **debug 签名**，和上游 release 版冲突，必须先卸载：

```bash
adb uninstall com.opend2k.app
adb install OpenD2K-CN.apk
```

### 使用

1. **切中文**：`Options → General → Chinese UI → On`
2. **导入游戏数据**：数据页 → `选择文件夹（游戏数据）...` → 选中含 `data/` 的 `Dune 2000` 文件夹

游戏数据免费下载：[Dune 2000 Gruntmods Edition](https://gruntmods.com/dune_2000_gruntmods_edition/)（362 MB）

---

## 仓库结构

本仓库**不含上游源码**，只放补丁和构建流程：

```
cn.patch                        全部改动（9 个文件，28 KB）
.github/workflows/build.yml     云端构建流程
BUILD.md                        构建与安装说明
HANDOFF.md                      交接报告（踩坑记录、已知问题、下一步）
README.md
```

构建时 workflow 自动：
1. checkout 上游 OpenD2K（锁定 `37f3f29`）
2. `git apply cn.patch`
3. 下载 SDL 3.4.20
4. 给 SDL 打 activity-result 转发补丁
5. 生成中文字体子集
6. `./gradlew assembleDebug`
7. 上传 APK

---

## 补丁改了什么

| 文件 | 改动 |
|---|---|
| `CMakeLists.txt` | Android 分支加入 `folder_picker_android.cpp` |
| `android/.../FolderBridge.java` | **新增** 文件夹选择 Java 层（ACTION_OPEN_DOCUMENT_TREE + 递归复制） |
| `src/platform/folder_picker.hpp` | **新增** C++ 接口 |
| `src/platform/folder_picker_android.cpp` | **新增** JNI 桥接 |
| `src/platform/menu.cpp` | 加中文开关、加「选择文件夹」按钮、接结果 |
| `src/render/ui_text.cpp` | 加 `zh` 语言分支（lang=5） |
| `src/render/ui_text_zh.inc` | **新增** 中文覆盖表（~230 条） |
| `tools/make_zh_font.py` | **新增** 中文字体子集生成 |
| `tools/patch_sdl_folder_bridge.sh` | **新增** SDL activity result 转发补丁 |

详细说明见 [HANDOFF.md](HANDOFF.md)。

---

## 已知限制

- **游戏本体文本仍是英文**：单位名、任务简报、过场字幕来自游戏数据里的 `Text.UIB`，用的是点位图字体，汉化是独立工程
- **Original 图形模式下中文可能显示异常**：该模式用游戏自带 bitmap font，没有汉字字形；Enhanced / 3D 模式正常
- **debug 签名**：无法覆盖安装上游版本
- **3D 模式在 Android 上未经充分测试**（上游已知问题），建议用 Enhanced 2D

---

## 致谢

- [OpenD2K](https://github.com/OpenD2K/opend2k) —— 整个游戏引擎
- [SDL](https://libsdl.org) —— 跨平台层
- [Gruntmods](https://gruntmods.com) —— 免费的游戏数据
- [Noto Sans CJK](https://fonts.google.com/noto/specimen/Noto+Sans+SC) —— 中文字体（SIL OFL 1.1）

---

## 许可

- 上游 OpenD2K：**GPL-3.0-or-later**
- 本补丁：**GPL-3.0-or-later**
- 中文字体子集：**SIL OFL 1.1**（源自 Noto Sans CJK）
- 游戏数据：不属于本仓库，需自备

《沙丘 2000》© Westwood Studios / Electronic Arts。本项目是非官方粉丝作品，与 EA 无关。
