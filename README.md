# FC-Plugin-Theme · FurryCons 主题商店

作者 **Higanoneko**

为 [FurryCons 兽展查询插件](https://github.com/Higanoneko/astrbot_plugin_furrycons)挑选或设计外观。插件统一生成展会内容。作者只需要处理排版、色彩和视觉细节。

**[轻量版设计器](https://github.com/Higanoneko/FC-Plugin-Theme/releases/download/v1.0.2/furrycons-theme-studio-v1.0.2.html)** · [完整版设计器](https://github.com/Higanoneko/FC-Plugin-Theme/releases/download/v1.0.2/furrycons-theme-studio-full-v1.0.2.zip) · [四套设计起点](https://github.com/Higanoneko/FC-Plugin-Theme/releases/download/v1.0.2/furrycons-theme-kit-v1.0.2.zip) · [样式指南](docs/authoring.md) · [投稿](CONTRIBUTING.md)

[![离线设计器中的列表预览与 CSS 编辑区](docs/studio.png)](docs/studio.png)

## 挑选主题

| 作品 | 特点 | 版本 |
| --- | --- | --- |
| [Apple Liquid Glass](https://github.com/Higanoneko/FC-Plugin-Theme-LiquidGlass) | 玻璃卡片、柔和的海报过渡与半透明标签 | [1.0.0](https://github.com/Higanoneko/FC-Plugin-Theme-LiquidGlass/releases/tag/v1.0.0) |
| [Google Material You](https://github.com/Higanoneko/FC-Plugin-Theme-Material) | 默认蓝色，详情从封面生成配色 | [1.0.0](https://github.com/Higanoneko/FC-Plugin-Theme-Material/releases/tag/v1.0.0) |

[FurryCons 兽展查询插件](https://github.com/Higanoneko/astrbot_plugin_furrycons) v1.0.0 内置这两款主题，默认使用 Material You。需要独立更新时，机器人管理者打开「快速配置 → 主题 → 主题仓库 → 来源与加速」，点「填入官方索引」并刷新，或使用下面的地址。

```text
https://github.com/Higanoneko/FC-Plugin-Theme/blob/main/themes.yaml
```

也可以下载 [themes.yaml](themes.yaml) 后从本地载入。选中作品，试览列表和详情，确认后安装。设置默认主题是单独的操作。安装包只使用主题 Release 的 ZIP 附件。

若需要加速 GitHub 下载，在单独的加速栏填写 `https://v4.gh-proxy.org` 这样的前缀。程序会拼出 `https://v4.gh-proxy.org/https://github.com/…`。允许 HTTP 或 HTTPS，推荐可验证的 HTTPS 服务。不使用加速时留空。请勿在地址中填写凭据。

插件 1.0.0 已内置两套正式版 1.0.0 主题。开发期安装过独立副本时，可以直接选用内置主题，无需覆盖旧文件。

## 做自己的设计

1. 轻量版用浏览器直接打开。完整版解压后打开 `index.html`，可对比 MiSans VF 和系统字体。选择极简入门、爪印旅票、Liquid Glass 或 Material You。
2. 调整主色与 CSS。列表默认单列。选择 Liquid Glass 或 Material You 时，可以在「列表列数」切换成双列宽图。用列表、详情、明暗切换检查效果，写好作品名称、ID、版本和自己的署名。
3. 导出 ZIP，包内只有 `theme.json` 与 `style.css`。需要继续编辑时，解压并在原设计起点打开 CSS，核对作品信息和主色。
4. 想从文件起步，可复制 [template/](template/) 的两个文件。也可以下载设计包，在编辑器里阅读四套完整设计。提交作品前阅读[投稿说明](CONTRIBUTING.md)。

完整版使用小米 MiSans VF 原件，随应用保留字体版权和[许可](https://hyperos.mi.com/font/zh/download/)。发布作品时只导出自己的样式和清单。

设计器使用插件生成的固定样例，无需启动机器人或访问展会接口。实际展名、编号、地点、状态、来源和提示均由插件填写。项目不收录 HTML 模板、脚本或展会资料。

完整版设计器使用 MiSans VF，可切换系统字体。轻量版仅使用系统字体。插件首次聊天出图时自动下载 MiSans VF，失败或缺字使用系统字体。管理员可自行选用字体。编号、状态和页码可用内外两层元素居中，示例见[对齐与字重](docs/authoring.md#对齐与字重)。

## 维护自己的索引

复制[空白索引](examples/themes.yaml)，参照 [themes.yaml](themes.yaml) 一项一项添加作品。索引格式为 1，主题包格式为 2。ZIP 下载地址须指向固定版本、使用原始 HTTPS 链接，摘要来自实际下载的文件。商店只在管理员手动刷新后读取新索引。
