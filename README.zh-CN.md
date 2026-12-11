# Evernote Backup Tool（官方桌面端发布、校验与反馈仓库）

> **仓库说明**：本仓库用于发布 **[Evernote Backup Tool](https://evernote-backup.aluo.app/zh-cn/)**（macOS & Windows 买断制桌面客户端）的官方安装包镜像、SHA-256 校验和、公开更新日志与 Bug / 迁移兼容性反馈，不包含商业桌面端源码。  
> 寻找开源命令行版本？请访问 [`vzhd1701/evernote-backup`](https://github.com/vzhd1701/evernote-backup)（MIT），或使用我们开源的 `.enex` 校验工具 [`aluoapp/enex-audit`](https://github.com/aluoapp/enex-audit)。

> [English](README.md) · [日本語](README.ja.md) · [中文官网下载](https://evernote-backup.aluo.app/zh-cn/download/) · [印象笔记备份指南](https://evernote-backup.aluo.app/zh-cn/yinxiang-backup/)

## 核心功能

- **支持 Evernote 国际版与印象笔记（Yinxiang）**：一键本地 SQLite 增量同步，无需终端配置。
- **完整本地校验报告**：在取消订阅前直观核对已同步笔记本、笔记、附件及失败重试项。
- **多格式离线导出**：同时支持 **`.enex`**、**带索引与搜索的离线 HTML** 及 **Obsidian 就绪 Markdown**（含 YAML frontmatter 与附件目录）。
- **定时自动同步与增量覆盖**：仅重写发生变化的笔记与附件，适合长期备份到本地硬盘或云盘。

## v3.0.0 官方下载与 SHA-256 校验

| 平台 | 架构 | 安装包 | SHA-256 |
| :--- | :--- | :--- | :--- |
| macOS | Apple Silicon (M1–M4) | [`Evernote-Backup-Tool-3.0.0-macOS-arm64.dmg`](https://download.evernote-backup.aluo.app/download/Evernote-Backup-Tool-3.0.0-macOS-arm64.dmg) | `269cbccc9f162422e646c44259daea7376d80ad459f6479bc3921b3e0f54eac9` |
| macOS | Intel (`x86_64`) | [`Evernote-Backup-Tool-3.0.0-macOS-x86_64.dmg`](https://download.evernote-backup.aluo.app/download/Evernote-Backup-Tool-3.0.0-macOS-x86_64.dmg) | `336cfba0c931d34f4827677b6fafe5f369f7ee4137a32875ca329c967a23abb7` |
| Windows | 64 位 (`x64`) | [`evernote-backup-gui-3.0.0.zip`](https://download.evernote-backup.aluo.app/download/evernote-backup-gui-3.0.0.zip) | `57a5731fcf3dc0c5360ecacbf8a101e59f9736c213822bfe0f8a0bc150ec6e46` |

## 免费试用与一次性额度包

- **免费试用（无需银行卡）**：完整同步账号、查看本地校验报告，并免费导出 **50 条不同笔记及其全部附件**（ENEX / HTML / Markdown 全部可用）。
- **一次性付费额度包（无订阅、永不过期、可叠加）**：1,000 条 $29 · 10,000 条 $49 · 50,000 条 $79。同一笔记换格式或重复导出只计一次。

## 问题反馈与联系

- **Bug / 导出兼容性反馈**：请通过 [GitHub Issues](https://github.com/aluoapp/evernote-backup-tool/issues/new/choose) 提交（切勿贴出激活码或个人笔记隐私）。
- **订单 / 激活码 / 退款支持**：请发邮件至 **`support@aluo.app`**。
