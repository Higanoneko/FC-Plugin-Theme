# 只用 CSS 设计 FurryCons 主题

展会内容由插件填写。主办方、联系方式、展会日期、编号、地点、状态、海报、缺图提示、交互说明和数据来源由插件按实际情况显示。你可以专注于布局、配色和文字层级。

## 第一次设计

1. 下载[离线主题设计器](https://github.com/Higanoneko/FEC-Plugin-Theme/releases/download/v0.10.1/furrycons-theme-studio-v0.10.1.html)，保存为 HTML 文件，在浏览器中打开。无需安装 Python、AstrBot 或登录机器人。
2. 选择一个设计起点。初学者可以从「极简入门主题」开始，「爪印旅票」演示了票纸、邮戳和边缘装饰。Liquid Glass 和 Material You 展示两种完整的视觉风格。
3. 修改主色。试着把下面几行追加到 CSS 末尾，再切换列表、详情、浅色和深色。详情若开启封面取色，主色会跟随预览封面。
4. 给作品取一个名称和独立的主题 ID，署名后导出主题包。版本写成 `1.0.0` 这样的三段数字。后续发布保持 ID 和作者不变，递增版本。
5. 由机器人管理者在「FurryCons 快速配置 → 主题 → 本地主题包」导入导出的 ZIP。挑选长标题、缺图和跨页的列表试览，确认后再设置默认主题。

```css
.event-card {
  border-radius: 32px;
  border-inline-start: 8px solid var(--accent);
}
.event-number {
  background: var(--primary-container);
  color: var(--on-primary-container);
  padding: 4px 16px;
  border-radius: 100px;
}
```

设计器使用插件预先生成的示例画面，无需联网。每个起点的草稿在当前页面内独立保存，关闭前请导出。下次可解压导出的 ZIP，选择原起点并点「打开 CSS」载入 `style.css`。此操作只替换样式，请核对作品信息与主色。「恢复 CSS」只还原当前起点的样式。

## 可以分享什么

设计器导出的 ZIP 根目录只有 `theme.json` 和 `style.css`。前者记录作品信息、加载顺序和外观选项，由设计器生成。后者是你的设计。不要把说明文档、设计器、截图或整个仓库压进主题 ZIP。

[设计包](https://github.com/Higanoneko/FEC-Plugin-Theme/releases/download/v0.10.1/furrycons-theme-kit-v0.10.1.zip)包含本说明和四套可编辑样式。解压后可在任意文本编辑器中打开。两套完整设计按用途拆分为多个 CSS 文件，按各自的 `styles` 顺序加载。设计器会将同一套设计合并为单个 CSS 文件导出。

| 目录 | 看什么 |
| --- | --- |
| `examples/theme-starter/` | 从基础卡片与字级起步 |
| `examples/theme-pawline/` | 用纯 CSS 画边缘和邮戳，配合独立色值 |
| `themes/material/` | 色板、圆角色块、封面取色和多种排版 |
| `themes/liquidglass/` | 半透明面板、海报衔接和玻璃胶囊 |

手动打包时只选一套设计目录里的 `theme.json` 和它声明的 CSS 文件进行压缩。ZIP 根目录必须能直接看到 `theme.json`。格式 2 适用于插件 v0.7.0 起，具体上限见作品的兼容声明。旧版 HTML 主题不会执行。迁移时从新起点移植样式，原文件可保留备查。

[查看选择器与颜色参考](https://github.com/Higanoneko/FEC-Plugin-Theme/blob/main/docs/authoring.md) · [向主题商店投稿](https://github.com/Higanoneko/FEC-Plugin-Theme/blob/main/CONTRIBUTING.md)

## 选择器与配色

单列画面以 1080 像素为基准宽度，双列以 1920 像素为基准宽度。插件根据内容调整画布宽高。用语义类调整元素。长标题、两行地址、无图和动态提示都应有空间换行。避免依赖第几条记录、固定卡片高度或特定展会文字。

| 想调整的地方 | 选择器 |
| --- | --- |
| 页面底色和边距 | `.list-page`、`.detail-page` |
| 查询范围、数量和页码 | `.query-info`、`.query-range`、`.total`、`.page-number` |
| 整个列表与各项 | `.event-list`、`.event-card`、`.card-info` |
| 当前排版 | `.layout-compact`、`.layout-poster`、`.layout-grid` |
| 名称、编号和标志 | `.event-card h2`、`.event-title`、`.event-number`、`.brand-mark` |
| 开展倒计时和进度 | `.tag`、`.tag[data-phase="upcoming"]`、`.tag[data-phase="ongoing"]`、`.tag[data-phase="ended"]` |
| 日期、场地和提示 | `.event-fields`、`.field`、`.venue`、`.note` |
| 主办方联系方式 | `.event-contacts`、`.contact-list`、`.contact-item`、`.contact-label` |
| 海报与缺图状态 | `.poster-image`、`.poster-placeholder` |
| 详情标题、介绍和出处 | `.page-heading`、`.introduction-panel`、`.intro`、`.source-panel` |
| 操作说明 | `.hints` |
| 深色样式 | `html[data-mode="dark"]` |

插件按展会起止时刻和图片时区填写状态。为「距开展 3 天」「已结束 12 天」和「已改期 · 距开展 30 天」留出空间。取消和日期待定的展会会沿用通用的 `.tag` 样式。

联系方式由插件选择并填入。请在列表和详情预留自动换行空间，并试览一个群号、两个社交账号和缺少整行的效果。主题包里无需填写真实账号、API 地址或密钥。

常用 CSS 变量随主色和明暗模式变化。列表使用已保存的主色，允许封面取色的详情会生成临时色板。没有可用封面颜色时用主色。不要把编号、提示、发布日期等内容写进 CSS。

| 用途 | 建议使用的变量 |
| --- | --- |
| 品牌原色与可读的强调色 | `--primary`、`--accent` |
| 重点底色与文字 | `--primary-container`、`--on-primary-container` |
| 画布和卡片 | `--background`、`--surface`、`--surface-low`、`--surface-high` |
| 正文、次要文字和边线 | `--text`、`--muted`、`--outline` |
| 状态和提醒 | `--tag`、`--tag-text`、`--note` |

## 对齐与字重

插件 v0.10.1 起，主题框架为编号、缩写、状态、联系渠道、页码提供外框和内层 `.label-text`，统一处理水平和垂直居中。混排文字使用 `.row-text`，按行高和实际字形上下对齐，保留左侧文字起点。展名与主办方标志在 `.event-title` 内分列。展名换行时，框架按首行可见字形居中标志，后续各行沿用首行的文字起点和自然行高。

主题通常只需定义外框、字重和颜色。插件等字体加载和画布宽度稳定后再校准单行文字，正文和多行文本按行高自然排版。离线设计器提供通用样式和本机字体预览，最终的实际字形校准会在插件出图时执行。

```css
.event-number, .tag {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 2em;
  padding: .2em .65em;
  font-weight: var(--fec-emphasis, 600);
}
.field strong { font-weight: var(--fec-regular, 400); }
```

内嵌 MiSans VF 提供 `--fec-regular`（400）和 `--fec-emphasis`（450）。管理员选择其他字体时使用样式中的备用值。如果作品需要自行控制某组文字的位置，可在对应外框设置 `--fec-align: none`。用 `fc200`、`dsj`、中文状态和长地址检查行高、间距和换行，最后在管理页用真实字体试览。

## 手工制作样式包

使用设计器时可以略过本节。手工制作最小主题时，建立一个 `theme.json`，再把上面的 CSS 示例存为同目录的 `style.css`。更完整的版式可以从设计包的 `examples/theme-starter/` 复制。

```json
{
  "format_version": 2,
  "id": "quiet-lake",
  "name": "湖畔",
  "author": "湖边工作室",
  "version": "1.0.0",
  "compatibility": { "plugin_min": "0.7.0", "plugin_max_exclusive": "1.0.0" },
  "styles": ["style.css"],
  "layouts": ["compact"],
  "palette": { "detail": "cover" },
  "appearance": { "icons": "line" },
  "colors": { "primary": "#006b62", "mode": "light", "advanced": {} }
}
```

- `id` 用小写字母开头，长度 1 至 64，后续可用小写字母、数字、下划线或连字符。名称和作者分别为 1 至 100 个字符。三段版本号的每段最多三位。
- `styles` 按加载顺序列出 1 至 32 个 UTF-8 CSS 文件。每份最大 256 KiB，合计最大 1 MiB。除清单和已声明的样式外不要加入其他文件。预览设计器导出的单份 CSS 上限为 256 KiB。
- `colors.primary` 使用六位十六进制颜色，`mode` 选 `light` 或 `dark`。可在 `advanced` 中声明额外颜色，如 `"paper": {"label":"纸张","light":"#fbf4e3","dark":"#18201d"}`，在 CSS 中使用 `var(--paper)`。
- 默认单列。`layouts` 可声明 `compact`、`poster` 或两者。作者要制作双列宽图时，只声明 `"layouts": ["grid"]` 并在 CSS 中为 `.layout-grid` 设置两列。列数随主题固定，管理员无法把单列主题切成双列。旧包混合声明 `grid` 和其他版式时仍使用单列。`palette.detail` 可选 `primary` 或 `cover`。
- 插件 0.10.0 起，`"palette": {"detail": "cover", "scheme": "tonal-spot"}` 可选用 Material 3 的 Tonal Spot 色阶。使用时请把 `compatibility.plugin_min` 至少设为 `0.10.0`。使用 `--accent` 和 `--on-primary` 搭配文字与底色，`--primary` 保存原始种子色。原版 Material 主题和它的新副本自动选择这套色阶。
- `appearance` 只影响视觉风格。`icons` 为 `solid` 或 `line`，`backdrop` 为 `plain` 或 `poster`，`tones` 为 `palette` 或 `direct`，`heading` 为 `stacked` 或 `inline`。省略时使用各组第一项。
- 采用静态 CSS。渐变、网格、阴影和空的装饰伪元素都可以使用。资源引用只允许当前文档的 `url(#标识)`。禁止外链、导入、字体包、脚本、HTML、模板表达式、`attr()`、用 `content` 生成文字。字体、图标、海报、数据和兜底文案由插件提供。
- 管理员可替换默认的 MiSans VF。优先调整字号、字重与行高，给中英文换行预留空间。设计器在本机使用系统字体，最终请在插件里用实际字体试览。短页会按内容收边，避免写死整页高度。
- 交付前检查深浅模式、长文字、无海报、列表和详情。保留编号、状态、操作提示和来源的可见性。设计器提供固定示例，正式出图以管理员网页中的预览为准。

## 维护主题仓库

把导出的 ZIP 作为固定版本的 Release 附件上传，记录文件的 SHA-256，向[主题商店](https://github.com/Higanoneko/FEC-Plugin-Theme)提交一条索引记录。也可以自行维护 `themes.yaml`。**索引格式为 1，主题包格式为 2**。索引里的地址使用未拼接加速前缀的 HTTPS 链接。作者、名称、ID、版本和兼容范围应与 ZIP 中的声明一致。更新使用新的版本和下载地址，保留旧版本供旧插件使用。
