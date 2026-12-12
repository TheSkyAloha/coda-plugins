# meizi 的 Coda 插件源

为音乐 App **Coda** 提供的个人插件源，托管在 GitHub、通过 jsDelivr CDN 全球加速分发。
**只要不删除本仓库，插件源地址永久有效。**

## 插件源地址（在 App「添加插件源」中填写）

```
https://cdn.jsdelivr.net/gh/meizijiu-18/coda-plugins@main/index.json
```

当前包含：酷狗音乐、波点音乐、网易云音乐、汽水音乐、QQ音乐。

## 目录结构

```
coda-plugins/
├── index.json              # 插件源清单（由脚本自动生成，勿手动改）
├── plugins/                # 所有插件放这里（.codaplugin）
│   ├── kugou.codaplugin
│   ├── qq.codaplugin
│   ├── qishui.codaplugin
│   ├── netease.codaplugin
│   └── bodian.codaplugin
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
