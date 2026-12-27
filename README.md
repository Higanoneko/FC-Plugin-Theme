# FurryCons 主题商店

为 [AstrBot FurryCons 展会图片插件](https://github.com/Higanoneko/astrbot_plugin_furrycons)挑选或设计外观。插件统一生成展会内容。作者只需要处理排版、色彩和视觉细节。

**[离线主题设计器](https://github.com/Higanoneko/FEC-Plugin-Theme/releases/download/v0.10.1/furrycons-theme-studio-v0.10.1.html)** · [四套设计起点](https://github.com/Higanoneko/FEC-Plugin-Theme/releases/download/v0.10.1/furrycons-theme-kit-v0.10.1.zip) · [样式指南](docs/authoring.md) · [投稿](CONTRIBUTING.md)

[![离线设计器中的列表预览与 CSS 编辑区](docs/studio.png)](docs/studio.png)

## 挑选主题

| 作品 | 特点 | 版本 |
| --- | --- | --- |
| [Apple Liquid Glass](https://github.com/Higanoneko/FEC-Plugin-Theme-LiquidGlass) | 玻璃卡片、柔和的海报过渡与半透明标签 | [2.0.1](https://github.com/Higanoneko/FEC-Plugin-Theme-LiquidGlass/releases/tag/v2.0.1) |
| [Google Material You](https://github.com/Higanoneko/FEC-Plugin-Theme-Material) | 默认蓝色，详情从封面生成配色 | [2.0.1](https://github.com/Higanoneko/FEC-Plugin-Theme-Material/releases/tag/v2.0.1) |

这两款主题从插件 v0.7.0 起内置，推荐搭配 v0.10.1 或更新版本使用字形校准。需要独立更新时，机器人管理者打开「FurryCons 快速配置 → 主题 → 主题仓库 → 来源与加速」，点「填入官方索引」并刷新，或使用下面的地址。

```text
https://github.com/Higanoneko/FEC-Plugin-Theme/blob/main/themes.yaml
```

也可以下载 [themes.yaml](themes.yaml) 后从本地载入。选中作品，试览列表和详情，确认后安装。设置默认主题是单独的操作。安装包只使用主题 Release 的 ZIP 附件。

若需要加速 GitHub 下载，在单独的加速栏填写 `https://v4.gh-proxy.org` 这样的前缀。程序会拼出 `https://v4.gh-proxy.org/https://github.com/…`。允许 HTTP 或 HTTPS，推荐可验证的 HTTPS 服务。不使用加速时留空。请勿在地址中填写凭据。

## 做自己的设计

1. 下载上方单文件设计器并在浏览器里打开。选择极简入门、爪印旅票、Liquid Glass 或 Material You。
2. 调整主色与 CSS。列表默认单列。选择 Liquid Glass 或 Material You 时，可以在「列表列数」切换成双列宽图。用列表、详情、明暗切换检查效果，写好作品名称、ID、版本和自己的署名。
3. 导出 ZIP，包内只有 `theme.json` 与 `style.css`。需要继续编辑时，解压并在原设计起点打开 CSS，核对作品信息和主色。
4. 想从文件起步，可复制 [template/](template/) 的两个文件。也可以下载设计包，在编辑器里阅读四套完整设计。提交作品前阅读[投稿说明](CONTRIBUTING.md)。

设计器使用插件生成的固定样例，无需启动机器人或访问展会接口。实际展名、编号、地点、状态、来源和提示均由插件填写。项目不收录 HTML 模板、脚本或展会资料。

设计器使用系统字体。正式出图由管理员选择字体，默认 MiSans VF。编号、状态和页码可用内外两层元素居中，示例见[对齐与字重](docs/authoring.md#对齐与字重)。

## 维护自己的索引

复制[空白索引](examples/themes.yaml)，参照 [themes.yaml](themes.yaml) 一项一项添加作品。索引格式为 1，主题包格式为 2。ZIP 下载地址须指向固定版本、使用原始 HTTPS 链接，摘要来自实际下载的文件。商店只在管理员手动刷新后读取新索引。

v0.7.0 以前的插件可使用[历史索引](https://github.com/Higanoneko/FEC-Plugin-Theme/blob/v0.6.1/themes.yaml)和各主题 v1.4.0 的旧版附件。升级后请切换到当前索引。
