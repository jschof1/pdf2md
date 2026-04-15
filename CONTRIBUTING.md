# Contributing to pdf2md

Thanks for your interest! Contributions are welcome and appreciated.

## Quick Start

1. Fork the repo
2. Create a feature branch: `git checkout -b my-feature`
3. Make your changes
4. Test: `bash -n pdf2md` (syntax check) and test with a real PDF
5. Commit: `git commit -m "Add: description of change"`
6. Push: `git push origin my-feature`
7. Open a Pull Request

## Guidelines

### Code Style
- Bash, POSIX-compatible where possible (macOS + Linux)
- Use `set -euo pipefail`
- Keep Python inline (heredocs) for data processing
- Prefer `python3 -c` one-liners for simple JSON parsing

### Testing
Before submitting a PR, verify:
```bash
bash -n pdf2md                    # syntax check
pdf2md test.pdf --no-ai           # basic mode
pdf2md test.pdf                   # AI mode
pdf2md test.pdf --chunk 3         # small chunks
pdf2md --help                     # help text
```

### Commit Messages
Use the prefix convention:
- `Add: ...` — new features
- `Fix: ...` — bug fixes
- `Docs: ...` — documentation changes
- `Refactor: ...` — code cleanup
- `Perf: ...` — performance improvements

## Ideas for Contributions

Looking for something to work on?

- **Multi-provider support** — OpenAI, Anthropic, Ollama/local models
- **OCR fallback** — auto-detect image-based PDFs and use Tesseract
- **Batch mode** — convert a directory of PDFs
- **Config file** — `~/.pdf2mdrc` for default model, chunk size, etc.
- **Progress bar** — visual progress for long documents
- **Output formats** — HTML, LaTeX, reStructuredText
- **Homebrew formula** — `brew install pdf2md`
- **NPM package** — wrapper for Node.js users

## Reporting Issues

When filing a bug, please include:
- Your OS and shell version
- The pdf2md version (`pdf2md --version`)
- The full error output
- The PDF file (if you can share it) or a description of its structure

## License

By contributing, you agree that your changes will be licensed under the [MIT License](LICENSE).
