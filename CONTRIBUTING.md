# 分享你的主题

主题作者维护自己的源码和发行包。在这里提交索引记录，就能让机器人管理者发现、试览并安装你的设计。

## 1. 确定标识并测试

- 新主题使用独立的 `id`，以小写英文字母开头，限 1–64 个小写字母、数字、下划线和连字符。更新时保留标识与作者，增加三段式版本号。
- 使用[开发包](https://github.com/Higanoneko/FEC-Plugin-Theme/releases)里的 `new` 创建主题，或复制 [template](template/) 后修改清单。用 `check` 试导入，分别测试长标题、缺图、延期活动、浅色与深色。建议打开生成的 PNG 看一遍。
- 主题包只包含清单、HTML、CSS、字体、图片等展示资源。不要加入脚本、外部网络依赖、聊天记录、配置备份或密钥。请确保你有权分享资产，说明字体与图像来源。

## 2. 发布有版本号的 ZIP

在开发包根目录运行以下示例。按实际情况替换目录名和版本。

```sh
uv run --no-dev python scripts/theme_dev.py pack moon dist/moon-v1.0.0.zip
uv run --no-dev python scripts/theme_dev.py check dist/moon-v1.0.0.zip
uv run --no-dev python scripts/theme_dev.py preview dist/moon-v1.0.0.zip previews --mode dark --sample-cover "#6a79dd"
```

将生成的 ZIP 作为自己仓库的 Release 附件上传。使用无需登录的 HTTPS 固定版本下载地址。安装器需要在 ZIP 根目录直接读到 `theme.json`。GitHub 自动生成的源码归档多一层目录，不能直接用来安装。

同一版本的文件内容保持不变。修订模板、清单、资源或重新打包导致摘要变化时，增加版本号再发布。维护仓库入口稳定有助于已安装的主题继续升级。

## 3. 更新索引

Fork 并克隆本仓库，将它与解压的开发包目录并排放置。以下命令从开发包根目录运行。请将示例中的 `OWNER`、仓库名、版本、文件名和简介替换成你已发布的内容。

```sh
uv run --no-dev python scripts/theme_dev.py index dist/moon-v1.0.0.zip ../FEC-Plugin-Theme/themes.yaml --url "https://github.com/OWNER/moon/releases/download/v1.0.0/moon-v1.0.0.zip" --description "靛蓝月色与留白，适合夜间群聊。"
uv run --no-dev python scripts/theme_dev.py verify-index ../FEC-Plugin-Theme/themes.yaml dist/moon-v1.0.0.zip
```

`index` 会从同一份 ZIP 提取名称、版本、作者、兼容区间和 SHA-256，保留其他作者的条目。`verify-index` 只读，省略 ZIP 时只检查 YAML 契约。可传入多个本地 ZIP 核对指定的条目。两条命令都不会替你发布文件或访问下载地址。

## 4. 提交 Pull Request

1. 检查变更仅涉及你的条目，每个标识只保留一个版本。
2. 在 PR 中附上源码仓库、版本固定的 Release、浅色与深色预览、兼容范围、素材来源和变更说明。
3. 维护者从无登录环境重新下载对应 ZIP，校验摘要与清单，在临时主题目录试导入、渲染、检查布局与来源后合并。若新版本更换发布者或下载来源，请说明迁移原因。

如果你只希望维护私有的主题清单，可以复制 [空白索引](examples/themes.yaml)，修改名称后对自己的文件使用相同命令。管理员可从本地文件载入。
