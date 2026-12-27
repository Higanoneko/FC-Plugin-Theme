# FurryCons 主题包制作指南

**适用插件 v0.6.x · 包格式 1 · 模板数据 2**。一个主题由清单、列表模板、详情模板和包内资源组成。查询、编号、缩写、交互规则和图片缓存由插件负责。作者可以只改 HTML 与 CSS。

## 十分钟做出第一张图

下载并解压[独立开发包](https://github.com/Higanoneko/FEC-Plugin-Theme/releases)，在解压后的 `furrycons-theme-kit` 根目录使用 Python 3.12 及以上。已有开发环境和 Playwright Chromium 时可以直接从第三行开始。正式安装的插件 ZIP 只包含运行所需内容。

```sh
uv sync
uv run python -m playwright install chromium
uv run python scripts/theme_dev.py new my-theme --from starter --name "山海" --author "小蓝"
uv run python scripts/theme_dev.py check my-theme
uv run python scripts/theme_dev.py preview my-theme previews --mode light --sample-cover "#d04569"
uv run python scripts/theme_dev.py preview my-theme previews --mode dark
uv run python scripts/theme_dev.py pack my-theme dist/my-theme.zip
uv run python scripts/theme_dev.py preview dist/my-theme.zip previews --mode dark --sample-cover "#888888"
```

打开 `previews` 中的 PNG。第一组可以检查详情随封面取色，第二组用于看缺图状态，第三组用灰色封面检查回退。预览会在临时目录试导入，使用示例数据和本机 Chromium 离线绘制。无需 AstrBot 或 API Key。预览目录和输出 ZIP 放在主题目录外，同名输出会更新。

- **从零开始**。用 `--from starter` 创建只有五个文件的紧凑列表主题。先改 `_style.html` 的字体和间距，再改 `_event.html` 里的共用信息。单独改 `list.html` 或 `detail.html` 可以调整两种页面。清单在 `theme.json`。
- **从完整主题开始**。省略 `--from` 或指定 `--from material` 得到 [Google Material You](https://github.com/Higanoneko/FEC-Plugin-Theme-Material/blob/v1.4.0/theme/theme.json)，用 `--from liquidglass` 得到 [Apple Liquid Glass](https://github.com/Higanoneko/FEC-Plugin-Theme-LiquidGlass/blob/v1.4.0/theme/theme.json)。用 `--layout grid` 或 `--layout poster` 预览其他已声明排版。
- **每次修改后**。运行 `check` 做静态校验和 ZIP 试导入。按报错中的相对文件名和可用行号修改模板，再用 `preview` 检查效果。两条命令都接受目录和 ZIP。可另加 `--id my-theme` 指定新建主题标识，新建目录须不存在。
- **在网页中复核**。机器人管理者进入「快速配置 → 主题 → 已安装」，导入 ZIP，切换浅色和深色，用示例或已缓存的展会查看列表和详情。未保存的配色仅供预览。

## 打包与安装

ZIP 根目录直接放 `theme.json`、两类 HTML 和引用到的资源。不要再套一层文件夹。下方是 UTF-8 声明样例。若实现了多种排版，可以在顶层额外声明 `"layouts": ["compact", "poster", "grid"]`，也可以只声明支持的子集。

```json
{
  "format_version": 1,
  "data_version": 2,
  "id": "my-theme",
  "name": "我的主题",
  "version": "1.0.0",
  "author": "主题作者",
  "compatibility": {"plugin_min": "0.4.0", "plugin_max_exclusive": "1.0.0"},
  "templates": {"list": "list.html", "detail": "detail.html"},
  "layouts": ["compact"],
  "palette": {"detail": "cover"},
  "colors": {
    "primary": "#405f91",
    "mode": "light",
    "advanced": {
      "background": {"label": "背景", "light": "#f4f6fc", "dark": "#141923"},
      "surface": {"label": "卡片", "light": "#ffffff", "dark": "#212938"},
      "text": {"label": "正文", "light": "#1b2436", "dark": "#eef2fa"},
      "muted": {"label": "次要文字", "light": "#576478", "dark": "#b4bfd2"}
    }
  }
}
```

版本与兼容区间采用三个非负整数 `MAJOR.MINOR.PATCH`。使用大于或等于 `plugin_min` 且低于 `plugin_max_exclusive` 的插件版本。`id` 和高级配色标识限 1–64 个小写字母、数字、下划线或连字符，以小写字母开头。颜色为六位十六进制。明暗模式为 `light` 或 `dark`。`advanced` 可以是空对象。

在开发包根目录执行 `python scripts/build_theme.py themes/material dist/material-theme.zip` 可打包内置样例。自制包请将输入目录换成自己的副本。机器人管理者可在网页的「本地主题包」中导入新主题。更新已有主题时，选中相同标识的本地主题，再点「更新所选本地主题」。旧包会备份，配色和默认设置会保留。

## 维护主题仓库

[商店索引与入门模板](https://github.com/Higanoneko/FEC-Plugin-Theme) · [发布与投稿指南](https://github.com/Higanoneko/FEC-Plugin-Theme/blob/main/CONTRIBUTING.md) · [开发包下载](https://github.com/Higanoneko/FEC-Plugin-Theme/releases)

可以从开发包的 `examples/theme-repository/themes.yaml` 空白索引起步，或由工具自动创建。下面接着使用上面打包的「山海」，在本机生成一份主题索引。命令中的地址仅作占位，工具不会联网。正式分发前，请换成这份 ZIP 的公开下载直链并重新运行命令。

```sh
uv run python scripts/theme_dev.py index dist/my-theme.zip dist/themes.yaml --name "山海集" --url https://example.org/themes/my-theme.zip --description "紧凑列表，详情随封面取色"
uv run python scripts/theme_dev.py verify-index dist/themes.yaml dist/my-theme.zip
```

`verify-index` 只读。它会检查整个 YAML 和你传入的每份 ZIP，逐项核对作者、标识、版本、名称、兼容声明和 SHA-256。可以省略 ZIP 只检查索引格式。

- 新建索引时用 `--name` 指定仓库名。收录其他作者的作品时，换用对方的 ZIP 和直链，沿用同一个索引文件，省略仓库名。工具会试导入每次指定的 ZIP，读取清单并计算 SHA-256。
- 发布新版时，保留标识和作者，提高版本号，重新打包。相同标识只更新原位置，省略 `--description` 会保留简介。同版本可更换下载地址或简介。开发工具与管理页导出使用相同的固定 ZIP 元数据，文件时间变化不会改变校验值。工具会拒绝降低版本，或在同一版本下替换 ZIP 内容。不同作者使用同一标识时，先为新主题更换标识。
- 工具会校验原索引和更新后的完整索引，再替换文件。校验失败会保留原件。保存时会重新排版 YAML，手写注释不会保留。

### 索引格式

`themes.yaml` 使用 UTF-8，最大 256 KiB。根字段为 `format_version`（整数 1）、`name`（仓库名）和 `themes`（最多 128 项）。仓库名、主题名和作者各限 80 字。标识不能重复。请勿添加未知字段、重复字段、锚点或别名。

| 每项字段 | 填写规则 |
| --- | --- |
| `id`、`name`、`author`、`version` | 与 ZIP 内的 `theme.json` 一致 |
| `url` | 公开 HTTPS 直链，最多 2048 字。去掉凭据、查询参数、片段和加速前缀 |
| `sha256` | 最终分发的 ZIP 的 SHA-256，64 位十六进制文本 |
| `description` | 可选，单行简介，最多 240 字 |
| `compatibility` | 可选，同时填写 `plugin_min` 和 `plugin_max_exclusive`，与清单一致 |

仓库可同时收录面向不同插件版本的主题。请用兼容的开发包试导入各自的 ZIP。机器人管理者可在网页「主题 → 主题仓库」载入本地索引，或填写索引地址并手动刷新。GitHub 加速地址由管理者单独配置。浏览索引不会安装主题。可点「试览」临时下载，用示例数据查看两种图片。试览升级版时会使用已有配色。管理者确认安装后，插件会核对摘要、清单和兼容范围，不兼容的主题无法安装。安装后可在「已安装」中单独设置全局或指定会话的默认主题。

## 模板拿到的数据

每个模板输出包含 `html`、`head`、`body` 的完整文档。数据使用 Jinja2 沙箱和自动 HTML 转义，访问不存在的字段会报错。字段未明确时保留数据中的提示。日期、排序、筛选、编号和交互提示都由插件计算。

### 列表 · `query`

| 字段 | 用途 |
| --- | --- |
| `range` | 完整查询范围，含可能的旧缓存说明与获取时间 |
| `display_range`、`fetched_at` | 分开展示范围与数据时间。没有独立时间时后者为空。v0.6.1 起，日期查询的默认时区在展示范围中写作「北京时间」，完整的 `range` 保留 `Asia/Shanghai`。名称搜索中的文字照原样显示 |
| `code` | 兼容旧模板的空字符串。场次请用 `event.code` |
| `command_entry` | 当前主入口名，不含唤醒前缀。操作示例直接使用 `hints` |
| `page`、`pages` | 从 1 开始的当前页和总页数。全部结果单图为 1/1 |
| `total`、`matched_total` | 实际收录场数、应用上限前的匹配场数。后者更大时说明截取的数量 |
| `layout` | 本次生效的排版。显示顺序为从左到右、从上到下 |
| `events` | 本页的展会数组，顺序已固定。不能使用本页循环下标重新编号 |
| `hints` | 有效操作提示数组，按顺序逐条显示。会随所在页、个人时效、开关和平台能力变化 |
| `theme_key` | 所用主题的完整标识 |

每场提供 `number`、`code`、`abbreviation`、`schedule_note` 和展会字段。`number` 是整个查询内从 1 开始的整数。`code` 已包含配置的前缀，例如 `fc9`。`abbreviation` 可能为空。日期待定时优先展示 `schedule_note`，避免把旧日程当成生效日期。导入检查要求编号、非空缩写、操作提示、名称、状态、日程、地区和来源可见。

```html
{% if query.matched_total > query.total %}
  <p>匹配 {{ query.matched_total }} 场，按上限收录前 {{ query.total }} 场</p>
{% endif %}
{% for event in query.events %}
  <h2>{{ event.code }}　{{ event.name }}
    {% if event.abbreviation %}<small>{{ event.abbreviation }}</small>{% endif %}
  </h2>
{% endfor %}
{% for hint in query.hints %}<p>{{ hint }}</p>{% endfor %}
```

这段示例只演示交互字段的写法。完整列表可参考 [Material 列表](https://github.com/Higanoneko/FEC-Plugin-Theme-Material/blob/v1.4.0/theme/list.html)。同一份数据应能显示首尾页、单页、截取提示和自定义前缀。请勿在模板中写死 `fc`、`p`、`/FEC` 或 5 分钟。

### 详情 · `event`

列表与详情共用展名。v0.6.0 起，`event.name` 已经是自动补全且去重后的完整展名，直接展示即可。原题为「3.0」、主办方为「拼兽聚」时，`event.name` 为「拼兽聚 3.0」。`event.original_name` 保留原题，缺失时为空，`event.organization_name` 单独提供主办方。兼容旧版插件的主题可用 `event.original_name is defined` 区分是否需要另起主办方一行。不要自行把主办方再次拼到标题前。

- 展示 `name`、`status_label`、`start_label`、`end_label`、`timezone`、`region`、`address` 和 `source`。状态判断可用 `status`。
- 展示 `introduction_type` 和 `introduction`，保留介绍换行。长地址、链接与名称要允许换行。
- 从列表选展时可使用 `event.code` 和 `event.abbreviation`。无编号时省略这一行，如 `{% if event.code|default('') %}{{ event.code }}{% endif %}`。旧字段 `event.id` 只返回展示编号或空字符串。请原样展示来源，勿自行拼装详情地址。
- 旧版数据 2 的包仍可安装。数据版本 1 的旧包请先升级声明、编号和操作提示。

### 图片

`event.poster` 与 `event.organizer_logo` 为空或含 `url`、`width`、`height` 的对象，列表和详情共用。另有 `organization_name` 和 `poster_note`。先判断图片是否存在，再引用 `<img src="{{ event.poster.url }}">`。资源来自本次渲染提供的受控 URL，不能拼装外部地址或本地路径。官方图片由插件缓存复用 7 天，不会写进导出 ZIP。

海报可带 `edge_colors`，其中 `top`、`middle`、`bottom` 是可见左边缘三段的颜色。全透明图使用 `transparent`。内置模板让图片右对齐，设置 `height:100%`、`width:auto` 和 `max-width:none`，按高度等比显示。用边缘取色延展空白区，模糊层与清晰图片连续过渡。缺图时保留文字。

### 配色与明暗模式

两类模板都可读取 `theme.key`、`theme.id`、`theme.name`、`theme.version`、`theme.mode`、`theme.colors`、`theme.palette` 和 `theme.origin`。另存副本会复制当前配色，导出 ZIP 仅携带声明、模板与资源。

- **固定配色**使用 `theme.colors.primary` 和 `theme.colors.高级颜色名`。对应清单中当前明暗模式的值与管理员的覆盖值。省略顶层 `palette` 时，管理页隐藏详情配色选择。
- **动态配色**在清单顶层声明 `"palette": {"detail": "cover"}`，并在样式中使用 `theme.palette`。列表以主色为基础，详情从当前官方海报的有效颜色中取代表色。透明、灰白、缺图和解码失败时回到主色。取色只作用于当前详情，复用缓存，不更改保存的主色。用 `"primary"` 作为 `detail` 的值可默认沿用主色，管理员仍能选择自动取色。
- **管理员覆盖**优先于同名派生色。自定义配色后请检查文字与填充色的对比度。内置 Material You 以蓝色 `#0b57d0` 为初始主色，浅色和深色均按可读性调整。

| `theme.palette` 字段 | 用途 |
| --- | --- |
| `source`、`seed` | 实际来源为 `primary` 或 `cover`，以及本次用于生成色阶的颜色 |
| `primary`、`on_primary` | 强调色与其上的文字 |
| `primary_container`、`on_primary_container` | 主色面与其上的文字。同样提供 `secondary` 与 `tertiary` 两组容器色 |
| `background`、`surface`、`surface_low`、`surface_high` | 页面和不同层级的卡片 |
| `text`、`muted`、`outline`、`note`、`tag`、`tag_text` | 正文、辅助文字、边线、提示、标签面与标签文字 |

```html
<style>
  body { background: {{ theme.palette.background }}; color: {{ theme.palette.text }}; }
  .badge { background: {{ theme.palette.primary }}; color: {{ theme.palette.on_primary }}; }
</style>
```

Liquid Glass 使用文字强调色的 20% 淡染色胶囊。折射、高光和阴影限于装饰层，文字保持清晰。详情背景复用当前海报。页面高度超过 8192 px 时，根元素带 `long-image` 类，内置样例会停用容易造成漏绘的 `backdrop-filter`。长图仍须保留全部卡片、编号和末尾提示。

## 沙箱、资源与检查

- 支持循环、条件、`include`、`extends`、`block` 和包内 `asset('路径')`。开放的展示过滤器包括 `escape`、`e`、`default`、`length`、`join`、`upper`、`lower`、`replace`、`truncate`、`string`。禁止任意函数调用、宏、导入、运算表达式和对象修改。
- CSS 相对路径以当前 CSS 文件为准。可以引用文档内的固定 SVG 滤镜，例如 `url('#fc-capsule-refraction')`。使用 `@font-face` 声明 `FurryCons` 字体，`https://furrycons.invalid/font.otf` 由插件离线提供。禁止脚本、外部网络和读取宿主文件。
- ZIP 上限 32 MiB，解压总量上限 64 MiB，最多 256 个文件。允许 HTML、CSS、JSON、PNG、JPG、JPEG、WebP、GIF、OTF、TTF、WOFF、WOFF2、TXT 和 Markdown。拒绝绝对路径、`..`、反斜线、链接、系统保留名、重复路径和仅大小写不同的路径。
- 在「主题管理」检查浅色和深色下的列表图与详情图，逐一预览声明过的排版。重点核对长名称、缺图、延期、末页和缩略图的可读性。
