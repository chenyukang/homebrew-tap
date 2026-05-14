# chenyukang Homebrew tap

Homebrew formulas for chenyukang tools.

## ghr

Install the GitHub review TUI:

```bash
brew install chenyukang/tap/ghr-cli
```

The formula is named `ghr-cli` because Homebrew core already has an unrelated
`ghr` formula. The installed executable is still `ghr`.

After installation, authenticate GitHub CLI and start `ghr`:

```bash
gh auth login
ghr
```
