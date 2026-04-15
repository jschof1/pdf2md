# Changelog

All notable changes to pdf2md will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-04-15

### Added
- Initial release
- AI-powered PDF to Markdown conversion using Google Gemini
- Chunked processing for documents of any length
- Basic extraction mode (`--no-ai`) with no API key required
- Auto-installation of pymupdf dependency
- Configurable model (`--model`) and chunk size (`--chunk`)
- Quiet mode (`--quiet`)
- One-line curl installer
- Graceful fallback to raw text on API errors
- Colored terminal output with progress indicators
