# Evernote Backup Tool（公式デスクトップ版リリース＆Issue トラッカー）

> **リポジトリについて**：本リポジトリは macOS / Windows 向け買い切りデスクトップアプリ **[Evernote Backup Tool](https://evernote-backup.aluo.app/ja/)** の公式インストーラー、SHA-256 チェックサム、変更履歴、不具合・移行互換性フィードバックを管理する公開リポジトリです（商用アプリのソースコードは含まれません）。  
> オープンソース CLI をお探しの場合は [`vzhd1701/evernote-backup`](https://github.com/vzhd1701/evernote-backup)（MIT）または弊社の `.enex` 検証 CLI [`aluoapp/enex-audit`](https://github.com/aluoapp/enex-audit) をご覧ください。

> [English](README.md) · [简体中文](README.zh-CN.md) · [日本語ダウンロードページ](https://evernote-backup.aluo.app/ja/download/) · [Evernote 解約とバックアップガイド](https://evernote-backup.aluo.app/ja/how-to-cancel-evernote-subscription/)

## 主な特徴

- **完全ローカル同期＆検証レポート**：アカウント全体のノートと添付ファイルをローカル SQLite に同期し、解約前に検証レポートで欠損を確認可能。
- **3 形式同時書き出し**：**`.enex`**、**検索可能なオフライン HTML**、**Obsidian 対応 Markdown** に対応。
- **買い切り・サブスクなし**：まず 50 件のノート（添付ファイル含む）を無料試用可能。買い切りパックは 1,000 件 $29 / 10,000 件 $49 / 50,000 件 $79（追加購入可能・無期限）。

## v3.0.0 ダウンロード＆SHA-256

| OS | アーキテクチャ | ファイル | SHA-256 |
| :--- | :--- | :--- | :--- |
| macOS | Apple Silicon (M1–M4) | [`Evernote-Backup-Tool-3.0.0-macOS-arm64.dmg`](https://download.evernote-backup.aluo.app/download/Evernote-Backup-Tool-3.0.0-macOS-arm64.dmg) | `269cbccc9f162422e646c44259daea7376d80ad459f6479bc3921b3e0f54eac9` |
| macOS | Intel (`x86_64`) | [`Evernote-Backup-Tool-3.0.0-macOS-x86_64.dmg`](https://download.evernote-backup.aluo.app/download/Evernote-Backup-Tool-3.0.0-macOS-x86_64.dmg) | `336cfba0c931d34f4827677b6fafe5f369f7ee4137a32875ca329c967a23abb7` |
| Windows | 64-bit (`x64`) | [`evernote-backup-gui-3.0.0.zip`](https://download.evernote-backup.aluo.app/download/evernote-backup-gui-3.0.0.zip) | `57a5731fcf3dc0c5360ecacbf8a101e59f9736c213822bfe0f8a0bc150ec6e46` |

## サポート

- 不具合・移行先アプリとの互換性報告：[GitHub Issues](https://github.com/aluoapp/evernote-backup-tool/issues/new/choose)
- ライセンスキー・決済・返金のお問い合わせ：**`support@aluo.app`**
