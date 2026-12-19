# meizi 的 Coda 插件源

为音乐 App **Coda** 提供的个人插件源，托管在 GitHub、通过 jsDelivr CDN 全球加速分发。
**只要不删除本仓库，插件源地址永久有效。**

## 插件源地址（在 App「添加插件源」中填写）

```
https://cdn.jsdelivr.net/gh/meizijiu-18/coda-plugins@main/index.json
```

备用地址（GitHub 原始地址，jsDelivr 打不开时用）：

```
https://raw.githubusercontent.com/meizijiu-18/coda-plugins/main/index.json
```

当前包含：

- 酷狗音乐 1.1.0
- 波点音乐 1.0.2
- 网易云音乐 1.1.0
- 汽水音乐 1.1.1
- QQ音乐 1.1.0
- Spotify 1.0.0
- 酷我音乐 1.20.6（群友提供）
- YouTube Music 1.2.9（群友提供，作者 FeoEarth）
- Apple Music 1.4.9（作者锅小洋，群友提供）
- 咪咕音乐 0.9.6（群友提供）
- ASMR 基佬中心 1.0.0（纯杂耍）
- Bilibili 1.2.6（群友提供，作者 FeoEarth）
- 映匣 2.3.4（群友提供，作者 Aloha）
- Apple Music 国区 1.4.9（作者锅小洋，群友提供）
- Emby 1.0.6（群友提供，作者 FeoEarth）
- YouTube 1.3.23（群友提供，作者 Aloha）

## 目录结构

```
coda-plugins/
├── index.json              # 插件源清单（由脚本自动生成，勿手动改）
├── plugins/                # 所有插件放这里（.codaplugin）
│   ├── kugou.codaplugin
│   ├── qq.codaplugin
│   ├── qishui.codaplugin
│   ├── netease.codaplugin
│   ├── bodian.codaplugin
│   ├── spotify.codaplugin
│   ├── kuwo.codaplugin          # 群友提供
│   ├── youtube-music.codaplugin  # 群友提供
│   ├── applemusic.codaplugin     # 作者锅小洋，群友提供
│   ├── migu.codaplugin           # 群友提供
│   ├── asmrgay.codaplugin        # 纯杂耍
│   ├── bilibili.codaplugin       # 群友提供，作者 FeoEarth
│   ├── aloha-channels.codaplugin  # 群友提供，作者 Aloha
│   ├── applemusic-cn.codaplugin  # 作者锅小洋，群友提供
│   ├── emby.codaplugin          # 群友提供，作者 FeoEarth
│   └── youtube.codaplugin       # 群友提供，作者 Aloha
└── tools/
    ├── build_index.py      # 扫描插件、计算 SHA256、生成 index.json
    └── 一键更新.command      # 双击即可完成全部更新
```

## 日常管理（无需懂代码）

### 新增 / 更新插件
1. 把新的（或更新版本的）`.codaplugin` 文件拖进 `plugins/` 文件夹，同名直接覆盖。
2. 双击运行 `tools/一键更新.command`。
3. 等待提示「更新完成」即可，脚本会自动生成清单、上传并刷新 CDN 缓存。

### 删除插件
1. 把 `plugins/` 里对应的 `.codaplugin` 移到废纸篓。
2. 双击 `一键更新.command`，清单会自动移除该插件。

> 手机端重新进入插件源即可看到最新内容；jsDelivr 缓存已由脚本自动刷新，一般几分钟内生效。

## 工作原理

- `build_index.py` 会读取每个 `.codaplugin`（本质是 ZIP）内的 `plugin.json`，
  提取名称、版本、描述，并对整个文件计算 SHA256 校验值，生成 App 要求的 `index.json`。
- 插件下载地址指向 jsDelivr：`https://cdn.jsdelivr.net/gh/用户名/仓库@分支/路径`。
- 一键脚本在推送后调用 `purge.jsdelivr.net` 主动刷新缓存，保证更新尽快生效。

## 常见问题

- **双击 .command 提示无法打开 / 没有权限**：在终端执行一次
  `chmod +x tools/一键更新.command`（本仓库已配置好，一般无需操作）。
- **推送失败**：运行 `gh auth status` 检查登录状态，失效则执行 `gh auth login` 重新授权。
- **想改插件源名称**：编辑 `tools/build_index.py` 顶部的 `SOURCE_NAME` 后重新运行一键更新。

## 版本记录

- **2026-12-19**：新增 YouTube 插件（1.3.23，群友提供，作者 Aloha，需要 Coda 0.1.7 或更高版本；可收藏公开播放列表，支持搜索、登录、音乐库、推荐、探索、歌词与评论，未登录也可游客使用）。
- **2026-12-19**：新增 Emby 插件（1.0.6，群友提供，作者 FeoEarth，需要 Coda 0.1.7 或更高版本；用服务器账号或 Emby Connect 听音乐和视频，支持搜索、专辑、歌手、只读歌单和收藏）。
- **2026-12-19**：新增 Apple Music 国区插件（1.4.9，群友提供，作者锅小洋；目录固定取中国大陆区，登录外区账号也显示国区资源，资料库仍是账号自己的）。
- **2026-12-19**：新增映匣插件（2.3.4，群友提供，作者 Aloha；只做播放解析，六个通道按源顺序解析，无需登录）。
- **2026-12-19**：Apple Music 更新至 1.4.9（群友提供，作者锅小洋；昵称后显示账号真实区服，播放时到网易云 / 咪咕 / QQ 找同一录音的完整音频，30 秒试听碎片拒收并交回宿主换源，同艺人现场版标注「· 现场版」兜底，不跨艺人放翻唱）。
- **2026-12-18**：Bilibili 更新至 1.2.6（群友提供，作者 FeoEarth，需要 Coda 0.1.7 或更高版本）。
- **2026-12-18**：Apple Music 更新至 0.8.6（群友提供，作者锅小洋；播放时插件自己到网易云 / 咪咕找同一录音的完整音频出声，歌词取同一条录音，都没有再交回宿主换源）。
- **2026-12-17**：Bilibili 更新至 1.2.5（群友提供，作者 FeoEarth，需要 Coda 0.1.7 或更高版本）。
- **2026-12-17**：咪咕音乐更新至 0.9.6（群友提供）。
- **2026-12-17**：酷我音乐更新至 1.20.6（群友提供，需要 Coda 0.1.7 或更高版本）。
- **2026-12-17**：波点音乐更新至 1.0.2。
- **2026-12-17**：新增 Bilibili 插件（1.2.4，群友提供，作者 FeoEarth，需要 Coda 0.1.7 或更高版本；听哔哩哔哩音乐区、热歌、合集与多 P 视频，支持短信登录、扫码登录和收藏夹同步）。
- **2026-12-16**：新增 ASMR 基佬中心插件（1.0.0，纯杂耍，需要 Coda 0.1.6 或更高版本；浏览并播放第三方网盘音声，无需登录，部分作品为成人向）。
- 2026-12-16：Apple Music 更新到 0.2.19（群友提供，作者锅小洋）。

- **2026-12-16**：YouTube Music 更新至 1.2.9（群友提供，作者 FeoEarth，需要 Coda 0.1.7 或更高版本）。

- **2026-12-15**：新增咪咕音乐插件（0.9.2，群友提供；短信验证码与咪咕通行证扫码登录、搜索、歌词与试听地址解析）、YouTube Music 更新至 1.2.8（群友提供，需要 Coda 0.1.7 或更高版本）。
- **2026-12-15**：新增 Apple Music 插件（0.2.18，作者锅小洋，群友提供；通过网页会话登录同步资料库、歌单、收藏专辑与关注歌手，AM 曲目受 FairPlay 保护，无法在 Coda 内播放）。
- **2026-12-15**：酷我音乐更新至 1.20.0（群友提供）、YouTube Music 更新至 1.2.6（群友提供），均需要 Coda 0.1.7 或更高版本。
- **2026-12-15**：酷我音乐更新至 1.13.0（群友提供，需要 Coda 0.1.7 或更高版本）。
- **2026-12-14**：新增 YouTube Music 插件（1.2.5，群友提供，需要 Coda 0.1.7 或更高版本）。
- **2026-12-14**：新增酷我音乐插件（1.3.0，群友提供，需要 Coda 0.1.7 或更高版本）。
- **2026-12-14**：汽水音乐更新至 1.1.1。
- **2026-12-14**：新增 Spotify 插件（1.0.0，需要 Coda 0.1.7 或更高版本）。
- **1.1.0（2026-12-13）**：酷狗、网易云、汽水、QQ音乐更新到 1.1.0（新增短信/网页登录等），波点音乐保持 1.0.1 不变。
- **1.0.1（2026-12-13）**：五个插件同步更新到 1.0.1，与官方插件源保持一致。
- **1.0.0（2026-12-12）**：首版，包含酷狗音乐、波点音乐、网易云音乐、汽水音乐、QQ音乐五个插件。
