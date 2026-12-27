# FEC Plugin Themes

为 [FurryCons 展会图片插件](https://github.com/Higanoneko/astrbot_plugin_furrycons) 制作和分享主题。这里维护 [themes.yaml](themes.yaml)、[五文件模板](template/)和[独立开发包](https://github.com/Higanoneko/FEC-Plugin-Theme/releases)。每个主题在自己的仓库维护源码与版本。

| [Apple Liquid Glass](https://github.com/Higanoneko/FEC-Plugin-Theme-LiquidGlass) | [Google Material You](https://github.com/Higanoneko/FEC-Plugin-Theme-Material) |
| --- | --- |
| [![深色玻璃主题的列表](https://raw.githubusercontent.com/Higanoneko/FEC-Plugin-Theme-LiquidGlass/v1.4.0/docs/dark-list.png)](https://github.com/Higanoneko/FEC-Plugin-Theme-LiquidGlass#readme) | [![浅色蓝色主题的列表](https://raw.githubusercontent.com/Higanoneko/FEC-Plugin-Theme-Material/v1.4.0/docs/light-list.png)](https://github.com/Higanoneko/FEC-Plugin-Theme-Material#readme) |
| 半透明卡片与玻璃胶囊 · [下载主题](https://github.com/Higanoneko/FEC-Plugin-Theme-LiquidGlass/releases/latest) | 蓝色列表与封面取色详情 · [下载主题](https://github.com/Higanoneko/FEC-Plugin-Theme-Material/releases/latest) |

每个主题的主页都提供列表和详情的深浅色预览。图片由本地渲染器生成，使用虚构的活动与示意封面。

## 在 AstrBot 安装

1. 管理员进入插件网页的「主题外观 → 主题仓库 → 来源与加速」。
2. v0.6.0 起可点「填入官方索引」。v0.5.x 可粘贴下面的地址。选择刷新后才会读取索引。
3. 先试览列表与详情，再选择安装。安装完成后，可设置全局默认或为特定会话指定主题。

```text
https://github.com/Higanoneko/FEC-Plugin-Theme/blob/main/themes.yaml
```

如果已经在使用插件内置的同款主题，可以继续使用。仓库安装的副本独立保存，便于单独更新和配色。使用其他作者的索引时，请先确认来源和下载站。管理员也可下载 [YAML 文件](https://raw.githubusercontent.com/Higanoneko/FEC-Plugin-Theme/main/themes.yaml)导入。

**可选加速**　「GitHub 加速前缀」留空即直连。例如填写 `https://v4.gh-proxy.org`，GitHub 下载地址会以 `https://v4.gh-proxy.org/https://github.com/` 开头。请只使用自己信任的服务。第三方代理会接触下载内容，摘要验证的信任基础是你采用的索引。

## 制作第一个主题

下载 [furrycons-theme-kit-v0.6.1.zip](https://github.com/Higanoneko/FEC-Plugin-Theme/releases/download/v0.6.1/furrycons-theme-kit-v0.6.1.zip)，解压后进入 `furrycons-theme-kit`。准备 Python 3.12 或更高版本与 uv。首次安装依赖和 Chromium 需联网，之后可离线开发，无需机器人和 API Key。

```sh
uv sync --locked --no-dev
uv run --no-dev python -m playwright install chromium
uv run --no-dev python scripts/theme_dev.py new moon --from starter --name "月下" --author "你的名字"
uv run --no-dev python scripts/theme_dev.py preview moon previews --mode light --sample-cover "#d75172"
```

打开 `previews` 中的列表与详情 PNG，试着改动 `moon/_style.html` 中的间距，重新预览。想从现有设计开始，可以将 `--from starter` 换成 `--from material`、`--from liquidglass` 或 `--from pawline`。

| 文件 | 从这里开始 |
| --- | --- |
| [theme.json](template/theme.json) | 标识、作者、版本、布局和默认颜色 |
| [_style.html](template/_style.html) | 字体、间距和色彩 |
| [_event.html](template/_event.html) | 列表和详情共用的展会信息 |
| [list.html](template/list.html) | 查询范围、编号、分页和交互提示 |
| [detail.html](template/detail.html) | 单场展会、介绍与数据来源 |

```sh
uv run --no-dev python scripts/theme_dev.py check moon
uv run --no-dev python scripts/theme_dev.py pack moon dist/moon.zip
uv run --no-dev python scripts/theme_dev.py preview dist/moon.zip previews --mode dark
```

[模板数据、图片与配色参考](docs/authoring.md) · [发布自己的 ZIP 并提交到索引](CONTRIBUTING.md) · [空白索引](examples/themes.yaml)
