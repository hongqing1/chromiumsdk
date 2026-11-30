# 自编译 Chromium WebView 编译记录

以后每次重编内核前先看这份记录，编完立刻把「相对上一版加了什么、产物是什么」追加到文末。不要只改 STATUS 里的当前状态。

- 源码树：`/workspace/crwebview-132`（`src` pin `132.0.6834.165` / `ae52d8c4c0bfd24c42595d7d168e1a267e99183b`）
- 重建 kit：`/workspace/chromiumsdk-132-kit`，以及 Windows `C:\Users\plaso\CursorBak\chromium132-validation\chromiumsdk`
- 当前文档基线提交：kit 分支 `v132.0.6834.165-arm64`（含 libcrwebview SONAME 补丁与本次发布记录）。旧发布 tag 仍指向 [`839e9e1`](https://github.com/hongqing1/chromiumsdk/commit/839e9e164fa50ebc511ab84a8d094d7ac0cbe8cc)，未移动。
- 发布页（新版本，保留旧包）：[v132.0.6834.165.1-arm64](https://github.com/hongqing1/chromiumsdk/releases/tag/v132.0.6834.165.1-arm64)
- 上一版发布页（official+ThinLTO，`libwebviewchromium.so`）：[v132.0.6834.165-arm64](https://github.com/hongqing1/chromiumsdk/releases/tag/v132.0.6834.165-arm64)
- 历史踩坑索引仍在 `docs/自编译Chromium内核方案.md` §12；本文件只记「每一次编译加了啥」。

## 以后再编译必须保留（除非单独写明要改）

GN（`gn/args.gn`，官方 Android 且 `chrome_pgo_phase != 1` 时会自动 `use_thin_lto=true`，不必再写）：

```
target_os = "android"
target_cpu = "arm64"
is_debug = false
is_component_build = false
is_official_build = true
dcheck_always_on = false
symbol_level = 0
blink_symbol_level = 0
proprietary_codecs = true
ffmpeg_branding = "Chrome"
use_official_google_api_keys = false
treat_warnings_as_errors = false
chrome_pgo_phase = 0
enable_resource_allowlist_generation = false
```

还有：

- 补丁按 kit `patches/` 全套打：`stock/001–003`，`chromium/0009–0014`，`crwebview/0020–0026`（含 Android 8 / TextureView / GLES / `ScopedAllowBlockingForTesting` / `QueryRenderMode`↔`g_use_vulkan`）。
- `icudtl.dat` / pak 在 APK 里必须 STORED（`noCompress` 含 `dat`），不能 DEFLATE。
- 不要开 `MULTI_PROCESS`，不要做模块裁剪，不要开 PGO（`chrome_pgo_phase` 必须为 0）。
- 应用侧课仓库不要顺手改；未经同意不要 push、不要移动 tag/Release、不要覆盖正式课包。

## 如何追加一条

复制下面模板，填「相对上一版新增/改动」和产物核对（路径、大小、SHA-256、so 的文件名与 `DT_SONAME`、`System.loadLibrary` 名字）：

```
### YYYY-MM-DD 标题

- 相对上一版新增/改动：
- 明确没改：
- 编译方式：全量 / 增量；源码树与 out 目录：
- 主 AAR：路径、字节、SHA-256
- so：文件名、SONAME、字节、SHA-256
- 资源 AAR：有没有改（没改就写未改）
- 备注（坑、验证、是否已发布）：
```

---

## 已发生的编译

### 2026-10-29 首次编出主 AAR（尚未 official / ThinLTO）

- 相对上一版新增/改动：从 Chromium 标签 `132.0.6834.165` 拉源；接入 crwebview `88f8fc85`；打 stock `001/002/003`（`Profile.java` 用 `0009` 修好）；再打 kit `chromium/0010–0014`、`crwebview/0020–0025`。为 Android 8 修了创建崩溃、无 Vulkan 时走 GLES、数据目录后缀；`HardwareView` 改为 TextureView。编译环境加了 Python 3.13 + 系统 protobuf 隔离（`scripts/bin` + `python-fix`）。收尾时 `draw_functor.cc` 改用 `ScopedAllowBlockingForTesting` 才编过。
- 明确没改：当时还不是 `is_official_build` + ThinLTO。
- 编译方式：全量；树 `/workspace/crwebview-132`，`src/out/crwebview_arm64`。
- 主 AAR（未注入 icu/pak 等资源）：`artifacts/crwebview-132.0.6834.165.aar.bak-noassets`，292284405 字节，SHA-256 `c566f8af2ae4ff56385d681a06292a392e974c8c963cdacf5b5c501dd6540e8a`。

### 2026-10-30 注入资源、补全资源 AAR，并修 GLES QueryRenderMode

- 相对上一版新增/改动：主 AAR 注入 icu / paks / `snapshot_blob_64`、83 个语言包；资源 AAR 按资源名合并 values，并把 content 的 R shim 做成 content∪ui。补丁 `0026`：`QueryRenderMode` 跟随 `g_use_vulkan`（默认 GLES）。
- 编译方式：资源打包 + 针对 `0026` 的增量 ninja。
- 主 AAR（GLES 修复后、draw-allow 再修前）：`artifacts/crwebview-132.0.6834.165.aar.bak-pre-drawallow`，109194997 字节，SHA-256 `d6f29984dea299b5cba6c16546e80432e83652a56c73330769993ea5d7251985`。
- 资源 AAR（此后未再换）：`artifacts/crwebview-res-132.0.6834.165.aar`，417970 字节，SHA-256 `ff45761430841c89dd67be521bb9843dd7ba74be75be451d96462b1ef6168149`。

### 2026-10-30 绘制路径再修（draw-allow / BaseSync）

- 相对上一版新增/改动：绘制路径补上 `ScopedAllowBlockingForTesting` 与 `ScopedAllowBaseSyncPrimitivesForTesting`（避免 DrawFunctor / 线程限制 FATAL）。中间产物按备份文件名排序如下，细节以当时 STATUS 为准。
- 主 AAR：
  - `bak-pre-basesync`，116115510 字节，SHA-256 `39998e0d0153d490217ff79ce849ecebea25cf1afb88f7369565df262df1c161`
  - `bak-pre-dcheckoff`，116114189 字节，SHA-256 `3397763e3ee645633b4a0df1cefa09dc8a452f24780779bc739b11ff042424eb`（MI PAD 4 作业绘制曾用这份验证通过）

### 2026-10-31 左右 DCHECK-off 发布包

- 相对上一版新增/改动：打出一份约 85.3M 的发布主包（`dcheck_always_on=false` 这一路的发布态）。同一份文件后来也被备份成 official 重编前的对照。
- 主 AAR：`artifacts/crwebview-132.0.6834.165.aar.bak-dcheckoff-published`（与 `bak-pre-official` 字节和哈希相同），89455481 字节，SHA-256 `a0f1109bf92fc7ab0b76d0f1b24150a382d4a1826a835e7dc5785d40db2eaa5b`。

### 2026-11-01 official + ThinLTO（当前已发布基线）

- 相对上一版新增/改动：`is_official_build=true`；显式 `chrome_pgo_phase=0`（不开 PGO）；`symbol_level=0` 搭配 ThinLTO 时必须 `enable_resource_allowlist_generation=false`，否则 pak allowlist 会按 0 个资源失败。official 构建还需要把 host 的 checkout_linux 依赖按 DEPS pin 补齐（wayland / libdrm / fontconfig，以及 bluez 的 `cros_system_api`）。
- 明确没改：资源 AAR；内核版本仍是 `132.0.6834.165`；so 文件名和 `DT_SONAME` 仍是 `libwebviewchromium.so`。
- 编译方式：全量 official 重编；树同上，`src/out/crwebview_arm64`（该 out 目录在 2026-11-28 已不在，只有源码和 artifacts）。
- 主 AAR：`artifacts/crwebview-132.0.6834.165.aar`，82943728 字节，SHA-256 `509925b359c05c3993c482e65c5f6c89db3fe8149c76c050dfcf916db116c49c`。已发布到上述 Release（同 tag 替换了上一份 DCHECK-off 包）。
- so：`libwebviewchromium.so`，156895600 字节，SHA-256 `630e1d91f8cdd6d0341b69d5a67b4559c08414a9069d938f36ec9361dc0c93e5`，`DT_SONAME`=`libwebviewchromium.so`。
- 资源 AAR：未改。
- 对应 kit 文档基线：`0cbdceb`。`args.gn` 以这份为准。

### 2026-11-02 之后到 2026-11-28：没有再重编内核

中间有过 Java overlay、多进程、隐私开关、预热和 `noCompress dat` 等应用/适配层改动，后来已回到 `0cbdceb` 基线。那些**不是**内核重编，不能当成下一轮 GN 或 so 的来源。低风险模块裁剪已评估收益很小，决定不做。

### 2026-11-28：so 改名为 `libcrwebview.so`（改 SONAME）

- 相对上一版新增/改动：相对 kit 基线 `0cbdceb` / official+ThinLTO 主 AAR，只改内核库名。GN 目标仍叫 `libwebviewchromium`，但 `output_name = "crwebview"`，产出 so 的文件名和 `DT_SONAME` 都是 `libcrwebview.so`。AAR 打包路径改为 `$root_build_dir/libcrwebview.so`；`NativeLibraries.LIBRARIES` 改为 `{"crwebview"}`（`preloadInZygote()` / `LibraryLoader` 按这个数组 `System.loadLibrary`，没有另写死的 `System.loadLibrary("webviewchromium")`）。新增 kit 补丁 `chromium/0015`、`crwebview/0027`，并更新了 `packaging/verify_aars.sh`。
- 明确没改：GN 开关（仍是 official + 默认 ThinLTO，`chrome_pgo_phase=0`，`enable_resource_allowlist_generation=false`）；`System.loadLibrary("webviewchromium_plat_support")` 保持原样（系统库，不能改名）；功能补丁集、PGO、MULTI_PROCESS、模块裁剪、资源 AAR、应用侧代码。课包未替换。旧 Release 已保留，本条产物另发为 `v132.0.6834.165.1-arm64`。
- 编译方式：全量；源码树 `/workspace/crwebview-132`（pin `132.0.6834.165` / `ae52d8c4c0`）；out 目录 `/workspace/crwebview-132/crwebview_arm64`（不用 `src/out/...`，避免箱子清理名为 out 的目录）。
- 版本号：`132.0.6834.165.1`（Chromium pin 仍是 132.0.6834.165，本地修订 `.1`）。发布 tag / Release：`v132.0.6834.165.1-arm64`。旧版 `v132.0.6834.165-arm64` 与 `crwebview-132.0.6834.165.aar` 原样保留，未覆盖、未移动 tag。
- 主 AAR：发布文件名 `crwebview-132.0.6834.165.1.aar`（与本地 `/workspace/crwebview-132/artifacts/crwebview-132.0.6834.165-libcrwebview.aar` 内容相同），82902307 字节，SHA-256 `b70019aa54afef1c9360f09f642aa7ea875ef35ffce83e8f2761a3d2ac12b956`。
- so：`libcrwebview.so`，`DT_SONAME`=`libcrwebview.so`，156895600 字节，SHA-256 `36a7cc6d744b817afe56ea68d4defa765cb262a459bc0bcb6d0a5af18cb8007d`。RELR=no；NEEDED 含 plat_support=no。NativeLibraries.LIBRARIES 已是 crwebview。
- 资源 AAR：未改（仍是 `artifacts/crwebview-res-132.0.6834.165.aar`）。
- 备注：`icudtl.dat`、`resources.pak`、`chrome_100_percent.pak`、`snapshot_blob_64.bin` 以及 81 个语言 pak 在主 AAR 中均为 STORED（注入脚本 `zip -0` assets）。`packaging/verify_aars.sh` 已通过：文件名和 `DT_SONAME` 都是 `libcrwebview.so`，`NativeLibraries.LIBRARIES={"crwebview"}`，`System.loadLibrary("webviewchromium_plat_support")` 未改，AAR 内无 `libwebviewchromium.so`，无 RELR。已发布的基线主 AAR `artifacts/crwebview-132.0.6834.165.aar`（82943728 字节，SHA-256 `509925b359c05c3993c482e65c5f6c89db3fe8149c76c050dfcf916db116c49c`）未覆盖。语言包比基线少 2 个伪区域 `ar-XB.pak` / `en-XA.pak`（本次 out 未生成，未从旧包回填）。编译过程：develop 因缺 host `gperf` 多次失败后停手；16:12 从 `[3288/32373]` 续编；16:49 host `color_data.o` 因 gperf 3.2 fallthrough 失败，已打 kit `0012` 并清理生成文件后于 16:51 续编；17:24–17:25 在 15Gi 无 swap 上 `-j6` 编大型 blink TU（`local_dom_window.o` / `local_frame_mojo_handler.o`）被 OOM 杀掉，17:27 起改为 `-j2` 增量续编至 2026-11-29 03:47 出包。已于 2026-11-30 作为新版本 `v132.0.6834.165.1-arm64` 推送到 GitHub 并发布 Release，未覆盖、未移动旧 tag/Release `v132.0.6834.165-arm64`。仍不替换课包。
