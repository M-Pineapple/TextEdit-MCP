# Changelog

All notable changes to TextEdit MCP will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.2] - 2026-12-16

### Added

- Linux build support, `Dockerfile`, and GitHub Actions CI workflow (#7, #9).
- README demo GIF (#5) and `SECURITY.md` with private vulnerability reporting instructions.
- Prebuilt universal macOS release binary and Homebrew formula support.

### Fixed

- MCP JSON-RPC protocol compliance for `ping`, `prompts/list`, and unknown methods (#8).

## [1.0.1] - 2026-10-13

### Security

Document creation is limited to new `.rtf` files inside the home folder. Hidden folders, overwrites of existing files, and paths that would leave the home folder are refused.

Please update to this release.

## [1.0.0] - 2025-01-03

### Added
- Initial release of TextEdit MCP
- Rich text formatting (bold, italic, strikethrough)
- Text colors (red, blue, green)
- Highlighting in 4 colors (yellow, cyan, green, orange)
- Real RTF tables with borders and cell formatting
- Clickable hyperlinks
- Bullet and numbered lists
- Three document templates (Business, Technical, Meeting)
- Markdown-like formatting syntax
- Full macOS TextEdit compatibility
- Claude Desktop MCP integration
- Automatic installer script

### Technical Features
- Built with Swift 5.9+ for macOS
- Native NSAttributedString implementation
- NSTextTable for proper RTF table generation
- Model Context Protocol (MCP) server
- Zero external dependencies
- Comprehensive error handling and logging

---

Created by Pineapple 🍍
