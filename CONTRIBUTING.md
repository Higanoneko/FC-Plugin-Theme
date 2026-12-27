# 向 FurryCons 主题商店投稿

## 准备作品

从[设计器与四套样式](https://github.com/Higanoneko/FEC-Plugin-Theme/releases/tag/v0.10.1)或 [template/](template/) 起步，参照[设计指南](docs/authoring.md)修改。用自己的主题 ID 和作者名。展会数据、图标、海报与说明均由插件生成。

- 列表和详情要能读清长标题、地点、编号、日期与提示。检查浅色、深色、缺图和长账号的换行。选择双列时请确认横向预览中的两列都能读清。
- ZIP 根目录只放 `theme.json` 和 `styles` 列出的 CSS。不要加入 HTML、模板、外链、可执行文件或资料。
- 把预览放在自己的仓库或投稿说明中，使用离线示例，避免含真实聊天、令牌与个人资料。
- 请确认你有权分享作品。保留来源说明，避免借用其他作者的名字或标识。

## 发布和收录

将 ZIP 上传至你自己仓库某个固定版本的 Release。下载刚发布的附件，用 PowerShell 计算摘要。

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath ./my-theme-1.0.0.zip).Hash.ToLowerInvariant()
```

向 [themes.yaml](themes.yaml) 提交只改自己条目的拉取请求。索引格式和商店名称保持原样。在 `themes` 下追加一项，参照已有条目核对下表。

| 键 | 核对内容 |
| --- | --- |
| `id`、`name`、`author`、`version` | 与作品声明逐字一致。版本使用三段数字 |
| `url` | 公开、无凭据、固定版本的 HTTPS 附件直链。不要填仓库首页、latest、Source code 或代理地址 |
| `sha256` | 实际附件的 64 位小写十六进制 SHA-256 |
| `compatibility` | 与作品声明一致。使用本套模板时填写 `0.10.1` 至 `1.0.0`（上限除外） |
| `description` | 简短说明视觉特点和适用场景 |

在拉取请求里附上源码链接、版本、预览与试用结果。更新时保持相同 ID、作者与发布来源，递增版本、发布新 ZIP、更新 URL 和摘要。请保留此前的附件。管理者可以先将候选 YAML 载入本地，再用试览检查效果，无须改变默认主题。
