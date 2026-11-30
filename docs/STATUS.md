# Build status (kit mirror)

**State:** LIBCRWEBVIEW_132.0.6834.165.1 published（主 AAR：official+ThinLTO，so 已改名为 `libcrwebview.so`；资源 AAR 未改）
**Pin:** 132.0.6834.165 / crwebview 88f8fc85（本地修订 `.1`）
**Updated:** 2026-11-30 Asia/Shanghai（新 Release `v132.0.6834.165.1-arm64`；旧 tag `v132.0.6834.165-arm64` 仍为 839e9e1，未移动、未覆盖）

每次内核编译的增量与产物记录见 [`docs/COMPILE_LOG.md`](COMPILE_LOG.md)，再编译前先看，编完追加一条。

## Artifacts

### 新版本 GitHub Release [v132.0.6834.165.1-arm64](https://github.com/hongqing1/chromiumsdk/releases/tag/v132.0.6834.165.1-arm64)

| File | Size | Notes |
|------|------|-------|
| `crwebview-132.0.6834.165.1.aar` | ~79.1M (82902307) | official+ThinLTO；so / `DT_SONAME` = `libcrwebview.so`；`NativeLibraries.LIBRARIES={"crwebview"}`；SHA-256 `b70019aa54afef1c9360f09f642aa7ea875ef35ffce83e8f2761a3d2ac12b956`；injected locales=81（无伪区域 `ar-XB` / `en-XA`） |
| `crwebview-res-132.0.6834.165.aar` | ~409K (417970) | 与上一版相同，未改 |

### 上一版 GitHub Release [v132.0.6834.165-arm64](https://github.com/hongqing1/chromiumsdk/releases/tag/v132.0.6834.165-arm64)（保留）

| File | Size | Notes |
|------|------|-------|
| `crwebview-132.0.6834.165.aar` | ~79.1M (82943728) | official+ThinLTO；`libwebviewchromium.so`；SHA-256 `509925b359c05c3993c482e65c5f6c89db3fe8149c76c050dfcf916db116c49c`；tag 仍 839e9e1 |
| `crwebview-res-132.0.6834.165.aar` | ~409K (417970) | content∪ui R shim（方案 §7.4）；未改 |

## Latest

- 2026-11-30 Asia/Shanghai: published `132.0.6834.165.1` as new Release `v132.0.6834.165.1-arm64` (`libcrwebview.so` SONAME). Previous `v132.0.6834.165-arm64` / `crwebview-132.0.6834.165.aar` kept as-is; old tag still **839e9e1** (not moved).
- official+ThinLTO first published 2026-11-01 Asia/Shanghai on the previous tag. `enable_resource_allowlist_generation=false` required with `symbol_level=0`+ThinLTO (§12.17 / §7.2).
- App `origin/crwebview` tip **c8f90eac** (ThinLTO + noCompress dat restore). Local HEAD **630cd0965** removed login `about:blank` prewarm for A/B (§12.19).
- §12.18: dropping `dat` from `noCompress` → `icudtl.dat` DEFLATE → `icu_util` Invalid FD → crash (Prewarmer SIGTRAP when prewarm present). tip `6b321628` FAIL / `852bcddc` restore PASS (cold ~738 / hot ~718 vs ThinLTO `290c8219` 730/675).
- Perf (MI PAD 4, ThinLTO `290c8219`): cold mark→DrawFunctor ~730ms / hot ~675ms; FATAL=0 incl. homework.
- APK ~344MB vs commercial ~318MB era (~+25MB): not mainly so unc size; icudtl STORED ~+5.5 + other .so zip ~8–9 + dex zip ~6.5. Modest shrink without big changes exhausted on dat path (§9.1).
