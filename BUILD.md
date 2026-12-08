# 构建说明

## 方式一：GitHub Actions（推荐）

本仓库设计为「只放补丁 + workflow」。完整 workflow 内容见下，可直接复制到 `.github/workflows/build.yml`。

> 注意：GitHub 要求 `.github/workflows/` 下的文件由带 `workflow` scope 的 token 提交，自动化工具可能推不上去。如 Actions 页看不到 workflow，请手动创建一次。

```yaml
name: Build OpenD2K CN
on:
  push:
    branches: [main, master]
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
        with:
          repository: OpenD2K/opend2k
          ref: 37f3f29
          path: src
      - uses: actions/checkout@v4
        with:
          path: patchrepo
      - working-directory: src
        run: git apply --verbose ../patchrepo/cn.patch
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: android-actions/setup-android@v3
      - run: |
          sdkmanager --install "platforms;android-35" "build-tools;35.0.0" "ndk;27.2.12479018" "cmake;3.31.6" "platform-tools"
          yes | sdkmanager --licenses > /dev/null 2>&1 || true
      - run: |
          curl -fsSL -o /tmp/SDL3.tar.gz https://github.com/libsdl-org/SDL/releases/download/release-3.4.20/SDL3-3.4.20.tar.gz
          echo "f3bb06f55bed9557227a700af2ea62e49497ebdf58037732a731a5fb3ef8581f  /tmp/SDL3.tar.gz" | sha256sum -c -
          mkdir -p /tmp/sdl3 && tar -xzf /tmp/SDL3.tar.gz -C /tmp/sdl3 --strip-components=1
      - run: bash src/tools/patch_sdl_folder_bridge.sh /tmp/sdl3
      - working-directory: src
        run: |
          pip3 install --quiet fonttools brotli
          python3 tools/make_zh_font.py
      - working-directory: src
        run: printf 'sdk.dir=%s\nsdl.dir=/tmp/sdl3\n' "$ANDROID_HOME" > android/local.properties
      - working-directory: src/android
        run: |
          chmod +x gradlew
          ./gradlew assembleDebug --no-daemon --stacktrace
      - run: |
          mkdir -p out
          cp src/android/app/build/outputs/apk/debug/*.apk out/OpenD2K-CN.apk
          sha256sum out/OpenD2K-CN.apk | tee out/OpenD2K-CN.apk.sha256
      - uses: actions/upload-artifact@v4
        with:
          name: OpenD2K-CN-APK
          path: out/*
          retention-days: 90
```

产物在 Actions 运行页的 **Artifacts → OpenD2K-CN-APK** 下载。

---

## 方式二：本地构建（Linux x86-64）

需要 x86-64 Linux。arm64（如 Termux）会有工具链问题，详见 `HANDOFF.md` 第四节。

```bash
git clone https://github.com/OpenD2K/opend2k.git src
cd src && git checkout 37f3f29
git apply ../cn.patch

curl -fsSL -o /tmp/SDL3.tar.gz https://github.com/libsdl-org/SDL/releases/download/release-3.4.20/SDL3-3.4.20.tar.gz
mkdir -p /tmp/sdl3 && tar -xzf /tmp/SDL3.tar.gz -C /tmp/sdl3 --strip-components=1
bash tools/patch_sdl_folder_bridge.sh /tmp/sdl3

pip3 install fonttools brotli
python3 tools/make_zh_font.py

printf 'sdk.dir=%s\nsdl.dir=/tmp/sdl3\n' "$ANDROID_HOME" > android/local.properties
cd android && ./gradlew assembleDebug
```

产物：`android/app/build/outputs/apk/debug/app-debug.apk`

环境要求：JDK 17、Android SDK platform 35 + build-tools 35.0.0、NDK 27.2.12479018、CMake 3.31.6。

---

## 安装

APK 是 **debug 签名**，和上游 release 版冲突，必须先卸载：

```bash
adb uninstall com.opend2k.app
adb install OpenD2K-CN.apk
```

卸载会清掉游戏数据，装好后需重新导入。

---

## 使用

**切中文**：`Options → General → Chinese UI → On`（或改 `settings.ini` 的 `language=zh`）

**导入数据**：数据页 → `选择文件夹（游戏数据）...` → 选中含 `data/` 的 `Dune 2000` 文件夹

游戏数据免费下载：https://gruntmods.com/dune_2000_gruntmods_edition/

---

## 故障排查

| 现象 | 处理 |
|---|---|
| 中文显示方块 | `make_zh_font.py` 没跑成功 |
| 没有 `Chinese UI` 选项 | 补丁没打上，查 `ui_text.cpp` 的 `lang == 5` |
| 「选择文件夹」无反应 | `patch_sdl_folder_bridge.sh` 没跑 |
| 安装报签名冲突 | 先 `adb uninstall com.opend2k.app` |
| Actions apply 失败 | 上游改了文件，需重新生成补丁 |
