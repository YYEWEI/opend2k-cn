# OpenD2K 中文版 · 交接报告

**生成日期**：2026-12-09
**状态**：🟢 已交付（APK 编译成功、文件整理完毕、仓库已开源）
**仓库**：https://github.com/YYEWEI/opend2k-cn
**上游**：https://github.com/OpenD2K/opend2k （GPL-3.0-or-later）

---

## 一、一句话说清这是什么

给 [OpenD2K](https://github.com/OpenD2K/opend2k)（《沙丘 2000》的原生开源重制版）打了三样补丁：

1. **简体中文界面** —— 选项页一键切换，覆盖约 230 条高频 UI 文本
2. **Android「选择文件夹」功能** —— 直接选已解包的 `Dune 2000` 目录，不用非得走 `.exe` 导入
3. **中文字体** —— 构建时自动从 Noto Sans CJK 生成精简子集，替换编译期嵌入的 Play.ttf

不改上游游戏逻辑，纯增量补丁，9 个文件，28 KB。

---

## 二、交付状态

| 项目 | 状态 | 证据 |
|---|---|---|
| `cn.patch`（28,391 字节，9 文件） | ✅ | `git apply --check` 在上游 `37f3f29` 上通过 |
| GitHub Actions 构建 | ✅ | run `48096857055`，全 16 步绿 |
| APK 产物 | ✅ | 92,348,229 字节 |
| APK SHA-256 | ✅ | `5731aaceeda3b270ae112e8dfd06f1d019f81ad6bef29b05fbc5fc5f1f5bf7ed` |
| native 库 | ✅ | `libmain.so` / `libSDL3.so` / `libc++_shared.so`（arm64-v8a + x86_64） |
| `FolderBridge` 类进 dex | ✅ | classes2.dex + classes3.dex 共 5 处引用 |
| 中文字符串进 `libmain.so` | ✅ | `选择文件夹（游戏数据）...`、`中文界面` 均命中 |
| APK 签名 | ✅ | v2/v3 签名块 @ offset 92,313,108 |
| 游戏数据解包 | ✅ | 8,637 个 data 文件 / 958 个任务 / 43 个非空 VQA / 1.7 GB |
| 目录整理 | ✅ | ①装 ②导 ③可选 + `_archive` |

---

## 三、当前目录结构（用户视角）

```
/storage/emulated/0/dsh/opend2k/
├── ①先装这个-OpenD2K-CN.apk      89 MB    游戏程序
├── ②再导入这个文件夹/            1.7 GB   游戏数据  ← 导入这个
│   └── Dune 2000/
│       ├── data/                8,637 文件（含 UI_DATA/Missions）
│       └── movies/              43 个过场 VQA
├── ③可选-高清美术包/             1.1 GB   画质 MOD，四个包
├── 读我-操作步骤.txt                      给用户的分步说明
└── _archive/                     1.1 GB   构建过程与备份
    ├── 文档/                              README / BUILD / 本报告
    ├── 原始安装包/                        两个 .exe（备用导入方案）
    └── 构建相关/                          源码、补丁、artifact、发布包
```

---

## 四、补丁改了什么

### 4.1 `CMakeLists.txt`（+2 行）

Android 分支加入新源文件：

```cmake
elseif(ANDROID)
    target_sources(d2k_frontend PRIVATE src/platform/http_client_android.cpp)
    target_compile_definitions(d2k_frontend PRIVATE D2K_HTTP_HAVE_NATIVE=1)
    # 新增
    target_sources(d2k_frontend PRIVATE src/platform/folder_picker_android.cpp)
```

### 4.2 `android/app/src/main/java/org/opend2k/FolderBridge.java`（新增 117 行）

Android 文件夹选择器的 Java 层。

**为什么必须自己写**：SDL3 在 Android 上 `SDL_ShowOpenFolderDialog` 直接返回 `SDL_Unsupported()`。源码位置 `src/dialog/android/SDL_androiddialog.c`：

```c
case SDL_FILEDIALOG_OPENFOLDER:
    SDL_Unsupported();
    callback(userdata, NULL, -1);
    return;
```

也就是说，**上游的「选择文件夹」在安卓上根本不工作**。这是上游的真实缺陷。

实现要点：
- `pick(Activity, ctx, destDir)` 发起 `Intent.ACTION_OPEN_DOCUMENT_TREE`
- `onActivityResult(...)` 接结果，起后台线程递归复制目录树
- 用 `DocumentsContract.buildChildDocumentsUriUsingTree` 遍历（兼容各厂商文件管理器）
- 复制到 app 私有目录后，检查有无 `data/`；没有就看下一层（容忍用户选到父目录）
- 通过 `nativeOnFolder` / `nativeOnFolderProgress` 回传路径和进度

### 4.3 `src/platform/folder_picker.hpp`（新增 15 行）

C++ 侧接口：`available()` / `pick()` / `done()` / `consume()` / `progress()`。

### 4.4 `src/platform/folder_picker_android.cpp`（新增 98 行）

JNI 桥接。关键点：

**classloader 反射加载**——worker 线程的 `FindClass` 只能看到系统类，找不到 app 自己的类，必须走 activity 的 classloader。这是照抄上游 `http_client_android.cpp` 的写法：

```cpp
jclass actCls = env->GetObjectClass(activity);
jmethodID getLoader = env->GetMethodID(actCls, "getClassLoader", "()Ljava/lang/ClassLoader;");
jobject loader = env->CallObjectMethod(activity, getLoader);
jclass loaderCls = env->FindClass("java/lang/ClassLoader");
jmethodID loadClass = env->GetMethodID(loaderCls, "loadClass", "(Ljava/lang/String;)Ljava/lang/Class;");
jstring name = env->NewStringUTF("org.opend2k.FolderBridge");
jobject c = env->CallObjectMethod(loader, loadClass, name);
```

**结果管理**：`std::atomic<Pending*>`，`consume()` 取走后 `delete`，避免泄漏。

### 4.5 `src/platform/menu.cpp`（+26 行，4 处）

**(a) include**

```cpp
#if defined(__ANDROID__)
#include "platform/folder_picker.hpp"
#endif
```

**(b) 选项页加中文开关**（`pageOptions`）

```cpp
{
    // ui_.choice 的第三参数是 int&，必须传左值
    int zh = (settings_.language == "zh" || settings_.language.rfind("zh-", 0) == 0) ? 1 : 0;
    if (ui_.choice(R(x, y, w, h), tr("Chinese UI"), zh, {tr("Off"), tr("On")})) {
        settings_.language = zh ? "zh" : "en";
        settings_.languageText = settings_.languageVoices = settings_.languageMovies = "";
    }
}
```

同时 `tabRows` 从 `+4` 改 `+5`（多一行）。

**(c) `requestFolder()` 走新通道**

```cpp
void Menu::requestFolder() {
#if defined(__ANDROID__)
    if (folderpicker::available()) {
        { std::lock_guard lock(folderMutex_); if (folderPending_) return; folderPending_ = true; }
        folderpicker::pick(documentsDir());   // Android/data/com.opend2k.app/files
        return;
    }
#endif
    // 原有 SDL 桌面实现
    SDL_ShowOpenFolderDialog(...);
}
```

**(d) 数据页加按钮 + 轮询结果**

```cpp
// documentsSection，Android 分支最前面
if (ui_.button({cx - bw/2, y, bw, bh}, tr("Choose folder (game data)..."), ButtonStyle::Primary))
    requestFolder();

// pageDataDir 里轮询
#if defined(__ANDROID__)
if (folderpicker::done()) {
    auto fr = folderpicker::consume();
    folderPending_ = false;
    if (fr.ok) { pickedFolder_ = fr.path; folderPicked_ = true; }
    else if (!fr.error.empty() && fr.error != "cancelled")
        dataDirError = trs("Folder import failed: %s", fr.error);
}
#endif
```

结果回填 `pickedFolder_` 后，**复用上游原有逻辑**（`normalizeDataDir` → `MenuResult::DataDirChosen`），没有另造一套。

### 4.6 `src/render/ui_text.cpp`（+9 行）

```cpp
#include "render/ui_text_zh.inc"

void setUiLanguage(const std::string& code) {
    lang = code == "zh" || code.rfind("zh-", 0) == 0 ? 5
         : code == "fr" ? 1 : code == "de" ? 2 : code == "es" ? 3 : code.rfind("ru", 0) == 0 ? 4 : 0;
}

const char* tr(const char* english) {
    if (!english) return english;
    if (lang == 5) {                       // 中文覆盖表，未命中回落英文
        const char* z = zh::lookup(english);
        return z && *z ? z : english;
    }
    if (lang == 0) return english;
    ...
}
```

语言索引：`0=en 1=fr 2=de 3=es 4=ru` → **新增 5=zh**。

### 4.7 `src/render/ui_text_zh.inc`（新增 94 行）

中文覆盖表，`unordered_map<string_view, const char*>`，key 是英文原文，value 是 UTF-8 中文。

覆盖约 **230 条**：通用按钮、主菜单、选项页、游戏内面板、数据页、多人游戏。

**设计取舍**：不做完整翻译，只覆盖高频项。未命中的 key 自动回落英文——**永远不会出现空白或乱码**，最差就是英文。这样即使只译了一半，界面也完全可用。

### 4.8 `tools/make_zh_font.py`（新增 48 行）

CI 构建前跑，两步：

1. 从 `ui_text_zh.inc` 正则抽所有汉字 `[\u4e00-\u9fff]`
2. 用 fontTools 从 `NotoSansCJK-Regular.ttc` 生成只含这些字的子集（约 139 KB），覆盖 `third_party/fonts/play/Play-{Regular,Bold}.ttf`

**为什么必须换字体**：上游 `cmake/EmbedFonts.cmake` 把 Play.ttf **编译期嵌进二进制**，而 Play 只有拉丁 + 西里尔字形，**零汉字**。不换字体，中文全是方块。

换完后 ASCII 仍正常（Noto 子集含拉丁字母）。

### 4.9 `tools/patch_sdl_folder_bridge.sh`（新增 28 行）

CI 里给 SDL 源码打补丁，在 `SDLActivity.java` 的 `onActivityResult` 最前面插一行：

```java
if (org.opend2k.FolderBridge.onActivityResult(requestCode, resultCode, data)) return;
```

**为什么必须**：SDL 会自己吞掉 activity result（它内部用 `mFileDialogState.requestCode` 判断），不转发的话 FolderBridge 永远收不到回调。

---

## 五、构建链路

仓库**只放补丁和 workflow**，不存 1200 个源码文件。workflow 运行时拉上游。

```
1. checkout OpenD2K/opend2k @ 37f3f294cab5c3b5349e3e479de60508124e3fce
2. checkout 本仓库 → patchrepo/
3. git apply ../patchrepo/cn.patch
4. JDK 17 + Android SDK 35 + NDK 27.2 + CMake 3.31.6
5. 下载 SDL 3.4.20（sha256 校验 f3bb06f5...）
6. bash src/tools/patch_sdl_folder_bridge.sh /tmp/sdl3
7. sudo apt-get install fonts-noto-cjk
8. python3 tools/make_zh_font.py
9. patch app/build.gradle 加 -DCMAKE_CXX_SCAN_FOR_MODULES=OFF
10. ./gradlew assembleDebug
11. 收集 APK + sha256 → 上传 artifact
```

**触发**：push 到 main 自动跑，或 Actions 页 `Run workflow`。

**为什么走云端而不是本地**：本地是 vivo V2111A / Android 11 / aarch64 Termux，工具链架构不匹配（详见第六节）。`ubuntu-24.04` runner 是 x86-64，NDK/SDK/CMake 全部原生可用。

---

## 六、踩坑实录

### 6.1 本地 arm64 环境（已放弃，记录备查）

| 工具 | 问题 |
|---|---|
| `aapt2` | AGP 只发 x86-64 二进制，arm64 报 `cannot execute: required file not found` |
| NDK `clang` | NDK r28 只有 `prebuilt/linux-x86_64`，无 aarch64 版 |
| `clang-scan-deps` | 同上 |
| `binfmt_misc` | 内核未启用注册接口（`/proc/sys/fs/binfmt_misc/` 空），qemu 透明模拟走不通 |
| SDL3 3.4.20 | GitHub 直连反复超时；apt 只有 3.2.10，缺 30+ 个 3.4 专属 API |

**绕过尝试**（部分成功）：
- aapt2：`/root/bin/aapt2` 包装脚本 → 调 Termux 的 arm64 aapt2 + `LD_LIBRARY_PATH`
- NDK clang：把 `prebuilt/linux-x86_64/bin/*` 换成 shell wrapper → 调系统 `/usr/bin/clang --target=aarch64-linux-android26 --sysroot=...`
- libgcc：wrapper 加 `-L/usr/lib/gcc/aarch64-linux-gnu/14`
- SDL3：`gh-proxy.com` 镜像下载成功（sha256 校验通过）

结果：CMake 配置通过、native 编译跑到 **369/470** 后挂掉。当时 `/tmp` 被清空，日志丢失，未能定位。**后来在 CI 上发现了真凶**——就是 6.2 的第 4 个坑（`ui_.choice` 的 `int&`），本地大概率也是它。

### 6.2 CI 上的四个坑（逐个击破）

**① `ref: 37f3f29` 被当成分支名**

```
git fetch ... +refs/heads/37f3f29*:refs/remotes/origin/37f3f29*
The process '/usr/bin/git' failed with exit code 1
```

`actions/checkout` 对短 SHA 会拼成 `refs/heads/<sha>`。**改完整 40 位 SHA 解决。**

**② `setup-android@v3` 装已下架的 `tools` 包**

```
sdkmanager tools → exit code 1
```

该 action 默认 `packages: 'tools platform-tools'`，而 `tools` 早已从 SDK 仓库移除。
**改为显式 `packages: 'platforms;android-35 build-tools;35.0.0 platform-tools'`，NDK/CMake 另起一步。**

**③ PCH 由不同分支的编译器生成**

```
error: PCH file built from a different branch
((https://android.googlesource.com/toolchain/llvm-project d8003a456...)) than the compiler ((1ubuntu1))
```

CMake 用 NDK 的 `clang++` 生成 `cmake_pch.hxx.pch`，但 C++ 模块扫描调的是**系统的** `/usr/bin/clang-scan-deps-18`（runner 预装），两者不是同一次 LLVM 构建。
**修复：cmake 加 `-DCMAKE_CXX_SCAN_FOR_MODULES=OFF`。**

**④ `ui_.choice()` 需要 `int&` 左值**

```
src/platform/menu.cpp:1477:61: error: non-const lvalue reference to type 'int'
cannot bind to a temporary of type 'int'
```

我最初写的是 `ui_.choice(..., zh ? 1 : 0, ...)`，传的是临时值。签名是 `bool choice(..., int& index, ...)`。
**改用局部变量 `int zh = ...`。**

顺手还修了 `folder_picker.hpp` 里 `#if __cplusplus >= 201703L #include <string> #endif` 这个隐患——条件 include 一旦不成立，后面用 `std::string` 就编译不过，改成无条件 include。

### 6.3 偶发问题

- **NDK 下载损坏**：`Error on ZipFile unknown archive`（约 1 GB）。**重跑一次即可**，不用改配置。
- **artifact 下载慢**：54 MB 在这里约 1 MB/分钟，断点续传 10 轮才下完。浏览器直接下更快。

---

## 七、仓库权限踩的坑（非技术问题）

往 `.github/workflows/` 写文件时，DSH 集成的 GitHub 工具一直返回 **404**，而普通路径（`cn.patch`、`README.md`）正常。

**根因**：GitHub 要求写 workflow 文件的 token 带 `workflow` scope。集成 token 只有 `Contents: write`。

**排查路径**：
1. `github_pat_` 开头（fine-grained）→ 需要给目标仓库单独勾 `Contents: Read and write` + `Workflows: Read and write`
2. `ghp_` 开头（classic）→ 看 `x-oauth-scopes` 响应头，需要 `repo` + `workflow`

最终用一个带 `repo, workflow` 的 classic PAT 推送成功。

**给后来者的建议**：涉及 `.github/workflows/` 的自动化，先确认 token scope，别在 404 上浪费时间。

---

## 八、已知限制

### 8.1 中文只覆盖 UI 层

`ui_text_zh.inc` 管的是 **OpenD2K 自己画的界面**（菜单、选项、按钮、提示）。

**游戏本体文本仍是英文**：单位名、建筑名、任务简报、过场字幕来自游戏数据里的 `UI_DATA/Text.UIB`（1429 条），是另一套系统。

要汉化它得先解决字体：游戏内文本走**点位图字体** `FONT.FNT`（256 字形，无汉字）。两条路：
- 重做 bitmap font 塞入汉字字形（工作量大，但 Original 图形模式也能显示中文）
- 只在 Enhanced/3D 模式用 TTF 渲染游戏文本（要改渲染路径）

### 8.2 Original 图形模式中文可能异常

该模式用游戏自带 bitmap font，没有汉字字形。Enhanced / 3D 模式走 Play 字体（已换中文子集），正常。

### 8.3 debug 签名

上游 release 签名私钥在作者手里（`docs/android.md` 有说明）。我们只能 debug 签名，**安装前必须卸载官方版**，游戏数据要重新导入。

### 8.4 中文覆盖范围有限

约 230 条，`ui_text_*.inc` 总共约 1287 行，还有大量空间未译。

---

## 九、后续路线

**优先级 1：验证功能**
装 APK 后逐项确认：
- `Options → General` 有 `Chinese UI` 行，切 `On` 菜单变中文
- 数据页有「选择文件夹（游戏数据）...」
- 点击后系统选择器弹出，选中含 `data/` 的目录能自动复制识别

**优先级 2：扩大汉化**
往 `ui_text_zh.inc` 加条目，key 必须是 `ui_text_*.inc` 里的英文原文，一字不差。加完 `make_zh_font.py` 会自动把新汉字收进字体子集，不用手动处理字体。

**优先级 3：游戏本体文本**
独立工程，见 8.1。

**优先级 4：上游贡献（建议做）**
「选择文件夹」对上游有真实价值——安卓上 SDL 不支持文件夹对话框是实际缺陷。可以考虑给 OpenD2K 提 PR，但注意上游对 UI 改动可能有自己的设计意见。补丁结构干净（独立文件 + 条件编译），PR 友好度不错。

---

## 十、关键文件速查

| 路径 | 作用 |
|---|---|
| `_archive/构建相关/cn.patch` | 全部改动，28,391 字节，9 文件 |
| `_archive/构建相关/src/` | 打过补丁的完整源码（含 git 历史） |
| `_archive/构建相关/src/src/render/ui_text_zh.inc` | 中文覆盖表 |
| `_archive/构建相关/src/src/platform/folder_picker_android.cpp` | 文件夹选择 JNI 桥 |
| `_archive/构建相关/src/android/app/src/main/java/org/opend2k/FolderBridge.java` | 文件夹选择 Java 层 |
| `_archive/构建相关/src/tools/make_zh_font.py` | 中文字体子集生成 |
| `_archive/构建相关/src/tools/patch_sdl_folder_bridge.sh` | SDL activity result 转发补丁 |
| `_archive/原始安装包/*.exe` | 原始数据包（备用导入方案） |
| `_archive/文档/` | README / BUILD / 旧版交接报告 |

---

## 十一、参考

- 上游仓库：https://github.com/OpenD2K/opend2k
- `docs/android.md` —— 数据目录、签名、构建要求
- `docs/languages.md` —— 语言机制、Text.UIB、字体、编码
- SDL 文件夹对话框限制：`src/dialog/android/SDL_androiddialog.c` 的 `SDL_FILEDIALOG_OPENFOLDER` 分支
- 游戏数据：https://gruntmods.com/dune_2000_gruntmods_edition/

---

## 十二、许可

- 上游 OpenD2K：**GPL-3.0-or-later**
- 本补丁：**GPL-3.0-or-later**
- 中文字体子集：**SIL OFL 1.1**（源自 Noto Sans CJK）
- 游戏数据：不属于本仓库，需自备（Gruntmods Edition 免费）

《沙丘 2000》© Westwood Studios / Electronic Arts。本项目是非官方粉丝作品，与 EA 无关。

---

*本报告基于实际构建过程编写，所有状态均已核验。踩坑记录保留完整决策链，供后续接手者参考。*
