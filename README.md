# Obsidian 本地知识库自动配置

`obsidian-vault-setup` 是一个面向 Codex 的本地 Skill，用来建立或补齐 Obsidian Vault 的目录骨架、核心插件配置、笔记模板与 Bases 数据库视图。

<!-- project-support:start -->
> 如果本项目对你或你的 AI 开发有帮助，下载使用或借鉴后，欢迎点个 [Star](https://github.com/EagleRanger/obsidian-vault-setup) 支持，也让更多有同类需求的人找到它。
<!-- project-support:end -->

## v1.0.1 更新

打包时保留 UTF-8 中文路径。已有笔记和自定义模板目录保持原样，核心插件列表变更前自动备份。若验收结果为 `custom_preserved_review_mapping`，请在 Obsidian 里确认现有模板目录与新模板的对应关系。

从[正式发布页](https://github.com/EagleRanger/obsidian-vault-setup/releases/latest) 选择自定义 ZIP。对照该版本 SHA-256，解压到新目录，进入含有 `distribution.json` 的目录，用 `python -B verify_distribution.py` 验证文件。

升级前将旧版备份到 Skill 搜索路径外，核对后再移出原目录。先在独立目录验证新版。需要回滚时，保留新目录并移到其他位置，确认原路径空闲后放回旧备份。 操作现有知识库前请另外备份笔记和配置。回退 Skill 不会自动还原知识库。

## 特点

- 不需要 Obsidian API、Copilot、第三方模型或云数据库。
- 默认只创建缺失内容，不覆盖已有笔记。
- 使用 Markdown 和属性作为事实源，`.base` 只负责本地数据库视图。
- Windows 提供一键脚本；macOS 可由 Codex 按同一模板非破坏性配置。
- 自带验收脚本与人工验收清单。

## 安装为 Codex Skill

将仓库克隆或下载后，把整个目录复制到 Codex 的 Skills 目录，并保持 `SKILL.md` 位于 Skill 根目录。

也可以下载 Releases 中的 ZIP，解压后安装 `obsidian-vault-setup` 文件夹。

## Windows 一键配置

双击：

```text
开始配置黑曜石.cmd
```

然后粘贴 Obsidian Vault 的完整路径。也可直接运行：

```powershell
powershell -NoProfile -File scripts/setup-obsidian-vault.ps1 -VaultPath "D:\你的知识库"
```

## macOS

本仓库不包含依赖 Windows 的二进制。让 Codex 读取 `SKILL.md`、`assets/vault-template` 与 `references/acceptance.md`，在目标 Vault 中创建相同结构即可；不得覆盖已有文件。

## 验收边界

脚本通过表示目录、模板、两个 `.base` 文件和核心插件配置已完成静态验收。接收方仍需在 Obsidian 中打开 `_数据库/知识总库.base`，完成一次界面确认。

## 隐私与安全

- 仓库不包含 API 密钥、Copilot 配置、云数据库配置或个人笔记。
- 不读取 `.obsidian/plugins/*/data.json`。
- 不修改 `workspace.json`，不安装社区插件。

## 许可证

[MIT](LICENSE)


<!-- windows-app-automation-collection:start -->
## 独立项目与总索引

本仓库是独立项目，源码、使用说明和发布下载均在本仓库维护。

[查看全部项目索引](https://github.com/EagleRanger/windows-app-automation-skills) · [下载本项目](https://github.com/EagleRanger/obsidian-vault-setup/releases/latest)。索引不代替本项目，也不是安装依赖。
<!-- windows-app-automation-collection:end -->
