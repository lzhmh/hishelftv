# 嗨视货架 ShelfTV 1.7.0

仿 [Open Shelf](https://github.com/wingedpanther/openshelf) 思路做的国内可用Android TV 开源应用货架：
包名 `io.hishelf.tv`，遥控器全程可操作，装到电视/盒子上就能搜索、下载、安装应用。

Open Shelf 本质上做三件事：把官方应用和GitHub 上的开源 TV 应用列成目录、按盒子架构挑对的 APK、装完还能检查更新。

| | Open Shelf | 嗨视货架 |
|---|---|---|
| 目录来源 | GitHub 每周重新扫一遍，3000 个海外 TV 应用 | 内置 12 个官方应用（浅绿）+ 默认接入口（浅紫）+ 自己额外导入的目录（浅橙，可加任意多份） |
| 下载地址 | github.com releases | 国内高校开源镜像（清华 TUNA / 南阳理工）、国内官网 CDN、GitHub 走 ghproxy.net 加速前缀 |
| 目录维护 | 作者写爬虫 | 你写 JSON，或只写 `owner/repo` 让应用自己去取最新版 |
| 装不进去时 | 提示品牌步骤 | 内置手机推送、本地 APK 扫描、Shizuku 入口 |

## 功能

- **首页**：左侧分类（全部/应用市场/播放器/媒体中心/影视/工具/桌面/投屏），右侧横向卡片行，焦点放大高亮。
  遥控器 **上下** 移动左侧光标，右侧内容立刻跟着换；**按右键**直接从当前分类跳到右侧第一张卡片，不用先按 OK；行末再按右键不会退出应用，**按左键**回到左侧当前分类。
  **上键**从左侧首项或右侧第一排一键跳到顶部「搜索」行，左侧列表到底再按下会落到下面固定的「⏻ 退出」行，从「退出」再往下回到「全部」；顶部「搜索」行再按上也会落到「退出」行，顶和底是可循环的
- **卡片三色**：浅绿 = 内置 12 个官方应用，浅紫 = 默认接入口拉来的目录，浅橙 = 自己额外导入的目录。
  右侧面板最下面是一整行固定的底栏：左边一行小字「共 N 个应用 ｜ 内置/默认/其它 ｜ ← 回分类 → 进列表 ↑ 搜索」，中间三色图例
  （浅绿外框加深绿、浅紫外框加深紫，各 3dp 稍宽深色边框；浅橙保持原来的细边），最右边是红色小字警示语，整行不吃焦点
- **优先级**：同一个包名同时出现在多个来源时，**内置 > 默认导入 > 其它导入**，卡片的底色和实际下载的地址都用优先级最高的那条，导入的低优先级条目会被去重掉
- **退出方式**：只有两种 —— 左侧最下面固定的「⏻ 退出」行按 OK，或遥控器**连按两次返回键**（第一次提示「再按一次返回键退出」）。在左侧面板按**左键不会退出**，按键被直接吃掉
- **底栏警示**：图例「-其它导入」后面跟着红色小字「内置官方应用其它链接谨慎使用！」，提醒目录里的第三方直链不是官方签名渠道
- **搜索**：应用名、包名、简介、拼音首字母都能搜（例：`dbsc` → 当贝市场）
- **详情页**：版本、大小、包名、简介；按钮随状态变 安装 / 更新 / 打开 / 去官网下载
- **下载安装**：自建断点展示（进度、速度、已下/总量），下完交给系统安装器；Android 8+ 会引导开「安装未知应用」开关
- **已安装**：列出机器上所有应用，能启动、卸载，商店里有的会标「可更新」
- **本地导入**：自动扫 Download 目录、U 盘、应用自己的推送目录，也能用系统文件选择器指定一个 APK 文件夹
- **手机推送**：电视上开一个 8899 端口的网页，手机扫码 → 浏览器选 APK → 上传后电视直接弹安装
- **设置**：默认导入接入口（浅紫）、其它导入地址（浅橙，可加多个、可删）、GitHub 加速前缀（ghproxy.net / gh-proxy 备用 / 直连）、刷新目录、安装权限、清缓存
- **按 ABI 选包**：arm64 盒子拿 arm64 包，老盒子拿 arm 包（Kodi、SmartTube、TVBox 等）

## 安装

1. 把 `嗨视货架-v1.7.0.apk` 拷到 U 盘插电视，用电视的文件管理器点开安装；
   或者先装「当贝市场/沙发管家」，用它里面的「远程推送/U盘安装」装这个 APK。
2. 也可以用 adb：`adb connect 盒子IP:5555` → `adb install 嗨视货架-v1.7.0.apk`
3. 第一次点「安装」时，系统会让你允许「嗨视货架安装未知应用」，打开一次即可。
4. 装好后如果电视桌面找不到图标，去「应用」里翻，或者用当贝桌面之类的第三方桌面。

装不进去的常见原因：盒子禁止第三方安装（运营商定制机居多）。这时用应用里的「手机推送」也没用，
需要先用 adb 或 Shizuku 提权，或者换一个能装的市场。

## 内置目录（12 个，断网兜底）

| 应用 | 分类 | 下载源 | 说明 |
|---|---|---|---|
| 当贝市场 | 应用市场 | 当贝官网 CDN | `update` 通道永远最新；有 leanback，全架构 |
| 沙发管家 | 应用市场 | 沙发网 CDN | `latest` 通道；有 leanback |
| 当贝桌面 | 桌面 | 当贝官网 CDN | 4.1.7，全架构 |
| 互传 | 工具 | GitHub Releases | 作者自研，手机↔电视直传 |
| 当贝投屏 | 投屏 | 官网页面 | AirPlay / DLNA / Miracast，无直链 |
| MusicFree | 播放器 | GitHub Releases | 手机端音乐播放器，按 ABI 选包 |
| Aerial 桌面 | 桌面 | GitHub Releases | 仿 Apple TV 的干净桌面，取 standard 版 |
| 羽乒赛务 | 体育 | GitHub Releases | 作者自研，羽毛球/乒乓球赛事 |
| TVBee 助手 | 工具 | GitHub Releases | 口令 / 远程推送装 APK |
| 云视听极光 | 影视 | 腾讯官方 CDN | 4.7.0.1023 |
| 云视听极光极速版 | 影视 | 腾讯官方 CDN | 4.7.2.30000，低配盒子用 |
| TVBox | 影视 | GitHub Releases | 壳，源自己配，abi 双包 |

另外 13 个（Kodi、Jellyfin 电视版、SmartTube、mpv-android、Shizuku、当贝市场极速版、哈趣影视、当贝音乐、BesTV 当贝健身、当贝助手、当贝播放器、沙发桌面、沙发助手）不打包进 APK，全部放在远程目录 `catalog.json` 里，由默认接入口拉取（浅紫卡片）。

**默认接入口**（`Prefs.DEFAULT_CATALOG_URL`）：首次启动或缓存超过 6 小时会在后台静默拉一次，失败不打扰用户，直接回退到 12 条内置。

**其它导入**（浅橙）：默认预置了一份 OpenShelf 官方目录做示例（3582 条开源应用，缓存 24 小时），
在「设置 → 其它导入」里可以删掉，也可以再加任意多份自己的目录地址。存的是裸地址，
拉取时如果加速前缀选了 ghproxy，会自动补成 `https://ghproxy.net/<裸地址>` 再下载，缓存仍按裸地址记。

三个来源合并规则：按 **`pkg`** 去重，**内置 > 默认导入 > 其它导入**，同包名只保留优先级最高的那条
（1.4 以前是按 `id` 让远程覆盖内置，v1.5 起改成按包名 + 来源优先级，避免导入的目录把内置条目顶成别的下载地址或别的颜色）。

## 目录 JSON 格式

`app/src/main/assets/catalog.json`，也可以自己托管一份放网上，在设置里填地址热更新：

```json
{
  "schema": 1,
  "updated": "2026-12-29",
  "apps": [
    {
      "id": "kodi",
      "name": "Kodi",
      "pkg": "org.xbmc.kodi",
      "category": "播放器",
      "summary": "简介，详情页整段显示",
      "pinyin": "kodi",
      "tags": ["播放器", "开源"],
      "apk": "",
      "abi": {
        "arm64-v8a": "https://…/kodi-arm64.apk",
        "armeabi-v7a": "https://…/kodi-arm.apk"
      },
      "page": "https://kodi.tv/download/android",
      "versionName": "21.2",
      "versionCode": 0,
      "size": 0,
      "source": "清华 TUNA 镜像"
    }
  ]
}
```

字段说明：

- `id` 必填且唯一；`pkg` 必填，用来判断装没装、要不要更新
- `apk`：直链；`abi`：按架构给不同直链（优先于 `apk`）；`repo`：只写 `owner/repo`，安装时实时查 GitHub 最新 release 并自动挑 APK
- 三者至少有一个，否则按钮变成「去官网下载」，点开 `page`
- `pinyin` 供搜索用（首字母或全拼都行）；`size` 单位字节，`0` 则不显示
- 合并按 `pkg` 去重，优先级 内置 > 默认导入 > 其它导入

### 也认 OpenShelf 的目录格式

把别人的目录直接当「其它导入」塞进来也能解析，以下字段会自动映射，不用手工转换：

| OpenShelf 字段 | 映射到 |
|---|---|
| `package` | `pkg` |
| `apks[].url` + `apks[].abi` | `apk` / `abi`（按 abi 拆，安装时挑设备架构） |
| `apks[].size` | `size` |
| `art.icon` | `icon` |
| `room` | `category`（保留英文房间名） |
| `note` / `desc` | `summary` |
| `repo` | `repo`，`page` 缺省时用 `https://github.com/<repo>` |

注意这类目录动辄 3000+ 条，解析放在后台线程做，首屏先出内置目录再补上导入的部分。

想加一个 GitHub 上的开源应用，最短写法就三行：

```json
{ "id": "xxx", "name": "XXX", "pkg": "com.xxx.yyy", "category": "工具", "repo": "owner/repo" }
```

## 编译

环境：JDK 17、Android SDK Platform 34、Build Tools 34.0.0、Gradle 8.7（项目已带 wrapper）。

```bash
# 1. 指定 SDK 路径
echo 'sdk.dir=/path/to/android-sdk' > local.properties

# 2. 编译
./gradlew assembleRelease      # Windows: gradlew.bat assembleRelease

# 产物：app/build/outputs/apk/release/app-release.apk
```

- 依赖与插件全部走 `maven.aliyun.com`（见 `settings.gradle.kts`），国内编译不用代理。
  Gradle 发行版也在 wrapper 里指向 `mirrors.cloud.tencent.com`。
- 本项目在这台机器上实测：Gradle 8.7 + JDK 17.0.21 + SDK 34，`BUILD SUCCESSFUL`，APK 3.13 MB。
- 不想装 SDK 的话，用 Android Studio 打开根目录直接 Run 也行。


## 结构

```
app/src/main/java/io/hishelf/tv/
├── data/          CatalogRepository（目录加载/合并/刷新）、CatalogCache（按源分文件缓存）、InstalledRepository、Prefs
├── model/         AppItem
├── net/           PushServer（局域网手机推送，自带极简 HTTP + multipart 解析）
├── ui/            MainActivity、DetailActivity、SearchActivity、InstalledActivity、
│                  LocalApkActivity、SettingsActivity、PushActivity、Adapters
└── util/          Downloader、ApkInstaller、ApkScanner、GitHubResolver、ImageLoader、QrUtil
app/src/main/assets/catalog.json   内置目录
```

## 已知限制

- 没有做静默安装：所有安装都要过系统安装器（无 root 时唯一合法路径）。Android 12+ 对「商店类应用」有免确认的通道，需要申请 `INSTALL_PACKAGES` 系统权限，普通签名拿不到。
- 目录里的应用版权归各自作者，这里只负责找包和搬运；TVBox 这类「壳」的合规性取决于你自己配的源。
- 图标没做缓存落盘，每次冷启动会重新拉；目录里没给 `icon` 的条目用首字母色块代替。
- 手机推送端口固定 8899，被占用时需要在设置里重启应用。
- 导入超大的目录（比如 OpenShelf 的 3582 条）首屏会慢一两秒：目录解析在后台线程做，先显示内置 12 条，解析完再整体刷新一次列表；低配盒子内存吃紧时可能解析失败，那就只在设置里删掉这个导入。

## 图标

应用图标是「电视 + 店铺门头 + 购物袋」的组合，五档 mipmap（48/72/96/144/192）配 320×180、480×270 两档 leanback banner；
原图存在 `docs/icon-512.png` 和 `docs/banner-1280.png`，想换直接替换同名资源即可。


## 下载后另存（装不上时的兜底）

每次点「安装/更新」下载完，除了交给系统安装器，还会在 **`Download/hishelfTV/`** 里留一份 APK，
文件名是「应用名-版本号.apk」（例如 `Kodi-21.2.apk`）。

电视固件拦安装、系统安装器点了没反应时，用电视机自带的文件管理器进 `下载/hishelfTV` 手动点开装，
或者拷到 U 盘插到别的机器装。Android 10 及以上走 MediaStore 写入公共下载目录，不需要额外权限；
老系统走 File 写入（需要存储权限）。

## 目录托管（热更新）

内置目录已经包含「互传」，不托管也能用。想热更新就在设置里填一个「目录源地址」，指向一份 catalog.json 即可。

**关键前提：托管地址必须允许匿名 GET。** 实测 `git.acwing.com` 全站要登录——
`/-/raw/main/catalog.json` 返回的是 28KB 的 `<title>Sign in · GitLab</title>` 登录页，
不是文件内容，商店解析出来是空目录，会报「目录里没有应用」。所以 acwing 的仓库可以放源码，
不适合当目录源。

能用的地址（都实测 200）：

| 托管 | 地址写法 |
|---|---|
| GitHub + ghproxy | `https://ghproxy.net/https://raw.githubusercontent.com/<用户>/<仓库>/main/catalog.json` |
| jsDelivr（推荐，国内快） | `https://cdn.jsdelivr.net/gh/<用户>/<仓库>@main/catalog.json` |
| Gitee（项目要公开） | `https://gitee.com/<用户>/<仓库>/raw/master/catalog.json` |

GitLab 类实例只有在允许匿名读取时才能直接用 `/-/raw/<分支>/catalog.json`；
需要登录的实例（包括 acwing）电视端拿不到内容。

刷新方式：设置 → 默认导入（选地址）或其它导入（加地址）→ 点「刷新目录」。
拉下来的 JSON 按地址分别缓存在 `filesDir/catalogs/` 里，断网也能用上次的；合并按 `pkg` 去重、内置优先。
