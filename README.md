# FGO Waltz 离线 APK

FGO Waltz（*Fate/Grand Order Waltz in the Moonlight / Lostroom*）官方于 2020 年关服后
的**离线可玩版 Android APK**。

## 这是什么

原版 APK 启动后会从 `dress-asset.fate-go.jp` CDN 下载约 850 MB 的资源，关服后下不动，
游戏直接卡死。本仓库的 APK 把所有可获得的离线数据**嵌入 APK**，并抹掉所有死链 URL，
装到手机上即可离线运行。

## 怎么做到的

| 层 | 处理 |
|----|------|
| Bundle（角色 / 动画 / 曲谱） | 120 个原始 `.bundle` 文件塞进 `assets/aa/Android/Android/` |
| CPK 音频（BGM / 人声 / 音效） | 102 个 `.cpk.bytes` + `_info.json` 塞进 `assets/cache/Download/` |
| Catalog 索引 | `assets/aa/Android/catalog.json` 中 120 个 CDN URL 改为本地 RuntimePath；22 个缺失的 `ch001_*` 角色包指向 `__missing__` 占位 |
| Settings | `m_DisableCatalogUpdateOnStart=true`，不再校 CDN hash |
| Classes.dex | 注入 `com.aniplex.fgowaltz.WaltzInit` 静态类；`UnityPlayerActivity.onCreate()` 开头调用 `WaltzInit.init(this)`，首启自动把 CPK 从 assets 复制到 app 私有 cache |
| Binary 抹 URL | `global-metadata.dat` 中 `dress-status.fate-go.jp`、`dress-asset.fate-go.jp`、`www.fate-go.jp` 三处 URL 按位置 NUL 填充 |

签名：Android debug keystore（v1 + v2 + v3）。

## 安装

1. 下载 [Release v1.0.0](https://github.com/486vs101/fgo-waltz-offline/releases) 中的 `fgo-waltz-offline-1.2.2.apk`（约 1020 MB）
2. **先卸载已装的官方版**（debug keystore 跟官方签名不同，不能覆盖）
3. 手机允许"未知来源安装"后点击 APK 安装，或 `adb install -r fgo-waltz-offline-1.2.2.apk`
4. **首次启动会卡 30 秒~1 分钟**：后台自动复制 315 MB CPK 到私有 cache
5. 之后秒进

## 已知限制

- **22 个 `ch001_*` 角色 bundle 备份里缺失**，对应角色（部分贞德、玛丽、BB 等变体）加载失败或不可选
- **libil2cpp.so 主程序未反编译/未 patch**，如果游戏 C# 代码里有除 catalog 外的额外网络/鉴权检查，启动可能仍有问题
- 联网下载的 webview 新闻页（`webview-news/howto/`）已失效，菜单里相关入口会空白但不影响打歌
- AR 扫描（Vuforia）需要相机对实体裙子，不能用，但本来就跟离线打歌无关

## 技术细节

详见 `BUILD.md`（如果想自己复现构建过程）。

## 法律声明

- 原版游戏版权归 Aniplex / TYPE-MOON 所有
- 本仓库**不包含任何版权素材的源代码或工程文件**，只分发嵌入离线数据的修改版 APK
- 仅供已拥有原版游戏的玩家在关服后继续游玩
