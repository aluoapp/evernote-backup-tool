# Changelog

Product-facing updates for **Evernote Backup Tool**. Web changelog: [evernote-backup.aluo.app/changelog/](https://evernote-backup.aluo.app/changelog/)

## v3.0.0 (2026-05-27)
- Added export configuration and result summaries to make written, skipped, and failed items easier to verify.
- Improved automatic and manual sync scheduling, including local-time display for upcoming runs.
- Improved recovery from SSL certificate errors on macOS.
- Updated packaging workflows for Apple Silicon and Intel Macs.

## v2.4.0 (2026-04-27)
- Fixed ENEX and Markdown exports not overwriting target files as expected.
- Fixed a scheduler issue that could prevent tasks from running in some cases, with test coverage added.
- Updated macOS packaging and release version metadata.

## v2.2.0 (2026-03-09)
- Added incremental overwrite support for changed note content and attachments.
- Improved export configuration and execution behavior in the desktop UI.
- Fixed a GUI workflow issue.

## v2.1.0 (2026-03-03)
- Added automatic sync and scheduled automatic export.
- Added tag search to HTML exports, with improved All grouping and search behavior.
- Fixed save path handling and export issues caused by special characters.

## v2.0.x (2025-12-25 – 2025-12-26)
- Added HTML and Markdown export formats.
- Added separate attachment saving for migration and long-term archiving.
- Added an HTML index page and improved exported layout, line break handling, and filename handling.
- Added log display and fixed activation/captcha error handling issues.

## v2.0.0 (2025-12-24)
- Added online activation and license code validation.
- Added a shortcut for opening the export directory.
- Improved macOS packaging, Windows app icon handling, and desktop UI.
