# OpenD2K 中文版 · 交接报告

> 最后更新：2026-12-08
> 仓库：https://github.com/YYEWEI/opend2k-cn
> 上游：https://github.com/OpenD2K/opend2k （GPL-3.0-or-later）

---

## 一、这个项目是什么

给 [OpenD2K](https://github.com/OpenD2K/opend2k)（《沙丘 2000》的原生开源重制版）加三样东西：

1. **简体中文界面** —— 选项页一键切换 `Chinese UI → On`
2. **Android「选择文件夹」功能** —— 数据页直接选中已解包的 `Dune 2000` 文件夹，不用非得走 `.exe` 安装包导入
3. **中文字体** —— CI 自动生成 Noto Sans CJK 精简子集并嵌入二进制

不改动上游游戏逻辑，只做增量补丁。

---

## 二、当前状态

| 项目 | 状态 |
|---|---|
| `cn.patch`（28345 字节，9 个文件改动） | ✅ 已提交到仓库 |
| `README.md` / `BUILD.md` | ✅ 已提交 |
| GitHub Actions workflow | ❌ 推不上去（见「已知问题 1」） |
| 补丁在 base commit 上可 apply | ✅ 已验证 `git apply --check` 通过 |
| 本地 arm64 编译 | ❌ 放弃（见「为什么走云端」） |
| 云端编译 | ⏳ 未跑通（workflow 未推上去） |

**上游基准 commit：`37f3f294cab5c3b5349e3e479de60508124e3fce`**（= 上游当前 main HEAD）
补丁就是基于这个 commit 生成的，`git apply` 能干净打上。

---

## 三、补丁改了什么（9 个文件）

### 1. `CMakeLists.txt` (+2 行)
Android 分支加入新源文件：
```cmake
target_sources(d2k_frontend PRIVATE src/platform/folder_picker_android.cpp)
```

### 2. `android/app/src/main/java/org/opend2k/FolderBridge.java`（新增 117 行）
Android 文件夹选择器的 Java 层：

- `pick(Activity, ctx, destDir)` —— 发起 `Intent.ACTION_OPEN_DOCUMENT_TREE` 系统选择器
- `onActivityResult(...)` —— 接住结果，起后台线程递归复制整个目录树
- 复制用 `DocumentsContract` 遍历（兼容各厂商文件管理器）
- 复制到 app 私有目录，找到含 `data/` 的子目录后回调 native
- 通过 `nativeOnFolder` / `nativeOnFolderProgress` 把结果和进度回传 C++

**为什么需要它**：SDL3 在 Android 上 `SDL_ShowOpenFolderDialog` 直接返回 `SDL_Unsupported()`（源码 `src/dialog/android/SDL_androiddialog.c` 里 `SDL_FILEDIALOG_OPENFOLDER` 分支）。所以上游的「选择文件夹」在安卓根本不工作。

### 3. `src/platform/folder_picker.hpp`（新增 16 行）
C++ 侧接口：`available()` / `pick()` / `done()` / `consume()` / `progress()`。

### 4. `src/platform/folder_picker_android.cpp`（新增 98 行）
JNI 桥接：
- `bridgeClass()` 用 activity 的 classloader 反射加载 `org.opend2k.FolderBridge`（worker 线程 `FindClass` 找不到 app 类，必须走 classloader —— 这是从上游 `http_client_android.cpp` 抄的正确写法）
- `pick()` 调 Java 静态方法
- `Java_org_opend2k_FolderBridge_nativeOnFolder*` 两个 JNI 导出函数接收回调
- 用 `std::atomic<Pending*>` 管理一次性结果，`consume()` 取走后 `delete`

### 5. `src/platform/menu.cpp`（+26 行）
四处改动：

**(a) include**
```cpp
#if defined(__ANDROID__)
#include "platform/folder_picker.hpp"
#endif
```

**(b) 选项页加中文开关**（`pageOptions`）
```cpp
const bool zh = settings_.language == "zh" || settings_.language.rfind("zh-", 0) == 0;
if (ui_.choice(R(x, y, w, h), tr("Chinese UI"), zh ? 1 : 0, {tr("Off"), tr("On")})) {
    settings_.language = zh ? "en" : "zh";
    settings_.languageText = settings_.languageVoices = settings_.languageMovies = "";
}
```
同时 `tabRows` 从 `+4` 改 `+5`（多一行）。

**(c) `requestFolder()` Android 分支**
```cpp
#if defined(__ANDROID__)
if (folderpicker::available()) {
    folderPending_ = true;
    folderpicker::pick(documentsDir());   // Android/data/com.opend2k.app/files
    return;
}
#endif
```

**(d) 数据页加按钮 + 轮询结果**
```cpp
// documentsSection 里，Android 分支最前面：
if (ui_.button({...}, tr("Choose folder (game data)..."), ButtonStyle::Primary)) requestFolder();

// pageDataDir 里轮询：
#if defined(__ANDROID__)
if (folderpicker::done()) {
    auto fr = folderpicker::consume();
    folderPending_ = false;
    if (fr.ok) { pickedFolder_ = fr.path; folderPicked_ = true; }
    else if (...) dataDirError = trs("Folder import failed: %s", fr.error);
}
#endif
```
结果回填到 `pickedFolder_` 后复用上游原有逻辑（`normalizeDataDir` → `MenuResult::DataDirChosen`），没有另造一套。

### 6. `src/render/ui_text.cpp`（+9 行）
```cpp
#include "render/ui_text_zh.inc"

void setUiLanguage(const std::string& code) {
    lang = code == "zh" || code.rfind("zh-", 0) == 0 ? 5
         : code == "fr" ? 1 : code == "de" ? 2 : code == "es" ? 3 : code.rfind("ru", 0) == 0 ? 4 : 0;
}

const char* tr(const char* english) {
    if (!english) return english;
    if (lang == 5) {                    // 中文覆盖表，未命中回落英文
        const char* z = zh::lookup(english);
        return z && *z ? z : english;
    }
    if (lang == 0) return english;
    ...
}
```
**语言索引**：0=en 1=fr 2=de 3=es 4=ru **5=zh**（新增）。

### 7. `src/render/ui_text_zh.inc`（新增 94 行）
中文覆盖表，`unordered_map<string_view, const char*>`，key 是英文原文、value 是 UTF-8 中文。

覆盖约 **230 条**高频 UI 文本：通用按钮（开/关/返回/确定）、主菜单（战役/遭遇战/多人游戏）、选项页（画面/声音/控制/分辨率/全屏）、游戏内（建筑/步兵/车辆/修理/出售/升级/星际港）、数据页（选择文件夹/解包）、多人（互联网/局域网/房间码）。

**没命中的 key 自动回落英文** —— 所以不会出现空字符串，最差就是英文。

### 8. `tools/make_zh_font.py`（新增 48 行）
CI 里跑，做两件事：
1. 从 `ui_text_zh.inc` 正则抽出所有汉字（`[\u4e00-\u9fff]`）
2. 用 fontTools 从 `NotoSansCJK-Regular.ttc` 生成只含这些字的子集（约 139 KB），覆盖掉 `third_party/fonts/play/Play-{Regular,Bold}.ttf`

**为什么必须换字体**：上游 `cmake/EmbedFonts.cmake` 把 Play.ttf 编译期嵌进二进制，Play 字体只有拉丁+西里尔字形，**没有汉字**。不换字体，中文全是方块。

### 9. `tools/patch_sdl_folder_bridge.sh`（新增 28 行）
CI 里给 SDL 源码打补丁：在 `SDLActivity.java` 的 `onActivityResult` 最前面插一行转发：
```java
if (org.opend2k.FolderBridge.onActivityResult(requestCode, resultCode, data)) return;
```
否则 SDL 会自己吞掉 activity result，FolderBridge 永远收不到。

---

## 四、为什么走云端（本地踩过的坑）

本地是 **vivo V2111A / Android 11 / aarch64** 的 Termux 环境，试过完整本地编译，卡在工具链架构上：

| 工具 | 问题 |
|---|---|
| `aapt2` | AGP 只发 x86-64 二进制，arm64 跑不了（`cannot execute: required file not found`） |
| NDK `clang` | NDK r28 只有 `prebuilt/linux-x86_64`，没有 aarch64 版 |
| `clang-scan-deps` | 同上，x86-64 |
| `binfmt_misc` | 内核没启用注册接口（`/proc/sys/fs/binfmt_misc/` 空），qemu 透明模拟走不通 |
| SDL3 3.4.20 | GitHub 直连反复超时；apt 只有 3.2.10，缺 30+ 个 3.4 专属 API（GPU RenderState、PINCH 手势、LoadPNG） |

**绕过尝试**（部分成功，记录备查）：
- aapt2：`/root/bin/aapt2` 包装脚本 → 调 Termux 的 arm64 aapt2 + `LD_LIBRARY_PATH`
- NDK clang：把 `prebuilt/linux-x86_64/bin/*` 换成 shell wrapper → 调系统 `/usr/bin/clang --target=aarch64-linux-android26 --sysroot=...`
- libgcc：wrapper 加 `-L/usr/lib/gcc/aarch64-linux-gnu/14`
- SDL3：`gh-proxy.com` 镜像下载成功（sha256 校验通过）

结果：CMake 配置通过、native 编译跑到 **369/470**，最后挂在两个 C++ 错误上（`/tmp` 被清空，日志丢失，未能定位）。

**结论**：GitHub Actions 的 `ubuntu-24.04` runner 是 x86-64，NDK/SDK/CMake 全部原生可用，这些坑一个都不存在。所以改走云端。

---

## 五、云端方案怎么工作

仓库里只有 **4 个文件**（不放 1200 个源码文件）：

```
cn.patch                       28 KB   全部改动
.github/workflows/build.yml    ~2 KB   构建流程
README.md / BUILD.md / HANDOFF.md
```

workflow 流程：
1. `actions/checkout` 拉**上游 OpenD2K**，`ref: 37f3f29`（锁定基准）
2. 再 checkout 本仓库到 `patchrepo/`
3. `git apply ../patchrepo/cn.patch`
4. 装 JDK 17 + Android SDK 35 + NDK 27.2 + CMake 3.31.6
5. 下载 SDL 3.4.20（带 sha256 校验）
6. `bash src/tools/patch_sdl_folder_bridge.sh /tmp/sdl3`
7. `python3 tools/make_zh_font.py`（生成中文字体子集）
8. `./gradlew assembleDebug`
9. 上传 `OpenD2K-CN.apk` 到 Artifacts

**触发方式**：push 到 main 自动跑；或在 Actions 页手动 `Run workflow`。

---

## 六、已知问题

### 1. workflow 文件推不上去（当前阻塞）

提交 `.github/workflows/build.yml` 反复报 **404 Not Found**，而普通路径（`BUILD.md`、`cn.patch`、`README.md`）提交正常。

**原因**：GitHub 对 `.github/workflows/` 下的文件要求 token 带 `workflow` scope，当前自动化 token 没有。

**解决**（三选一）：
- **A（推荐）** 在 GitHub 网页上手动新建 `.github/workflows/build.yml`，内容复制本仓库 `BUILD.md` 里的 YAML
- B 给 token 补 `workflow` scope 后重新提交
- C 用个人 PAT（带 `workflow` scope）本地 `git push`

### 2. 中文只覆盖 UI 层，游戏内文本仍是英文

`ui_text_zh.inc` 管的是 **OpenD2K 自己画的界面**（菜单、选项、按钮、提示）。

**游戏本体文本**（单位名、建筑名、任务简报、过场字幕）来自游戏数据里的 `UI_DATA/Text.UIB`，那是另一套。要汉化它需要：
- 解析 `Text.UIB`（格式已知：`u32 count` + `count × {u16 keyLen, key, u16 valLen, val}`，共 1429 条）
- 但游戏内文本用**点位图字体** `FONT.FNT`（256 字形），没有汉字 —— 换字库要重做 bitmap font，工作量大
- 折中：Enhanced/3D 模式走 Play 字体（已换中文），Original 模式仍会显示方块/英文

### 3. APK 是 debug 签名

上游 release 签名私钥在作者手里（`docs/android.md` 有说明）。我们的 APK 只能 debug 签名，**装之前必须卸载原版**，游戏数据要重新导入一次。

### 4. 本地编译未完成

native 编译到 369/470 挂了两个 C++ 错误，`/tmp` 被清空导致日志丢失，未定位。云端如果也报错，需要看 Actions 日志再修。

### 5. `third_party/fonts/zh/NotoSansSC-subset.ttf` 未提交

本地有这个文件（139 KB），但 CI 里会重新生成，所以仓库里不放二进制。

---

## 七、下一步

**优先级 1：让 workflow 跑起来**
1. 手动在 GitHub 网页建 `.github/workflows/build.yml`（内容见 `BUILD.md`）
2. 等 Actions 跑完，看日志
3. 如果有 C++ 编译错误，大概率是：
   - `folder_picker.hpp` 的 `#if __cplusplus >= 201703L` 判断太保守 → 改成直接 `#include <string>`
   - JNI 函数签名和 Java `native` 声明不匹配
   - `documentsDir()` 需要 `platform/data_dir.hpp`（已 include，确认一下）

**优先级 2：验证功能**
- 装上 APK，选项页看有没有 `Chinese UI` 这一行
- 打开开关，菜单应该变中文
- 数据页看有没有「选择文件夹（游戏数据）...」按钮
- 点它，系统文件选择器应该弹出，选中 `Dune 2000` 文件夹后自动复制

**优先级 3：扩大汉化**
- 往 `ui_text_zh.inc` 加条目（key 必须是 `ui_text_*.inc` 里的英文原文，一字不差）
- 加完 `make_zh_font.py` 会自动把新汉字收进字体子集
- 想汉化游戏本体文本 → 需要另做 `Text.UIB` 汉化 + bitmap font，是独立工程

**优先级 4：上游贡献（可选）**
「选择文件夹」这个功能对上游也有价值（安卓上 SDL 不支持文件夹对话框是个真实缺陷）。可以考虑给 OpenD2K 提 PR。

---

## 八、关键文件速查

| 路径 | 作用 |
|---|---|
| `cn.patch` | 全部改动，28345 字节，9 文件 |
| `src/render/ui_text_zh.inc` | 中文覆盖表，~230 条 |
| `src/platform/folder_picker_android.cpp` | 文件夹选择 JNI 桥 |
| `android/app/src/main/java/org/opend2k/FolderBridge.java` | 文件夹选择 Java 层 |
| `tools/make_zh_font.py` | 中文字体子集生成 |
| `tools/patch_sdl_folder_bridge.sh` | SDL activity result 转发补丁 |
| `third_party/fonts/zh/NotoSansSC-subset.ttf` | 本地生成的字体（CI 会重建） |

---

## 九、参考

- 上游仓库：https://github.com/OpenD2K/opend2k
- 上游 Android 文档：`docs/android.md`（数据目录、签名、构建要求）
- 上游语言文档：`docs/languages.md`（语言机制、Text.UIB、字体、编码）
- SDL3 文件夹对话框限制：`src/dialog/android/SDL_androiddialog.c` 的 `SDL_FILEDIALOG_OPENFOLDER` 分支
- 游戏数据（免费）：https://gruntmods.com/dune_2000_gruntmods_edition/

---

## 十、许可

- 上游 OpenD2K：**GPL-3.0-or-later**
- 本补丁：同样 **GPL-3.0-or-later**
- 中文字体子集：源自 Noto Sans CJK（**SIL OFL 1.1**）
- 游戏数据：不属于本仓库，需自备（Gruntmods Edition 免费）

---

*本报告记录真实踩坑过程，供后续接手者少走弯路。*
