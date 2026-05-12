# /translate-slides — Google Slides Auto-Translator

A Claude Code skill that automatically translates Google Slides presentations while preserving formatting, fonts, colors, and layout.

## What it does

1. **Preflight checks** — Detects your environment (CLI / Cowork), verifies Chrome DevTools MCP, Google account, and Apps Script access. Guides you through setup if anything is missing.
2. **Scans** all text from the presentation via Google Apps Script
3. **Translates** using glossary + LLM (longest-first matching to avoid partial replacement bugs)
4. **Applies** replacements via Apps Script `replaceAllText` (preserves all formatting)
5. **Verifies** by re-scanning for remaining source language text, auto-patches up to 5 rounds

## Supported languages

| From | To | Flag |
|------|----|------|
| Traditional Chinese | Japanese (Business) | `--lang ja` (default) |
| Traditional Chinese | English (Professional) | `--lang en` |
| Traditional Chinese | Korean (Business) | `--lang ko` |
| Traditional Chinese | Simplified Chinese | `--lang zh-cn` |

## Quick start

### 1. Install the skill

```bash
cp -r translate-slides ~/.claude/skills/
```

### 2. Setup environment

See [SETUP.md](SETUP.md) for detailed instructions. TL;DR:

- Install Node.js 18+
- Launch Chrome with `--remote-debugging-port=9222`
- Add Chrome DevTools MCP to Claude Code settings

### 3. Use it

```
/translate-slides https://docs.google.com/presentation/d/xxxxx/edit
```

Options:
- `--lang en` — translate to English instead of Japanese
- `--dry-run` — scan and preview only, don't modify the presentation

## File structure

```
translate-slides/
├── README.md           # This file
├── SKILL.md            # Skill definition (5-phase workflow)
├── SETUP.md            # Environment setup SOP
└── glossary/
    ├── zh-ja.yaml      # Chinese → Japanese glossary
    └── zh-en.yaml      # Chinese → English glossary
```

## Customizing the glossary

Edit `glossary/zh-ja.yaml` (or other language files) to add domain-specific terms:

```yaml
# Add your own terms
爆文: バズ投稿
開箱文: レビュー投稿
```

Terms in the glossary are applied directly without LLM translation, ensuring consistency.

## Requirements

- [Claude Code](https://claude.ai/claude-code) (CLI or Cowork)
- Chrome browser with remote debugging enabled
- [Chrome DevTools MCP](https://www.npmjs.com/package/@anthropic-ai/chrome-devtools-mcp)
- Google account with edit access to the target presentation

## How it works

The skill uses Google Apps Script's `replaceAllText` API which preserves all text formatting (bold, italic, font size, color, etc.) while replacing the content. Translation pairs are sorted longest-first to prevent partial match corruption.

Key lessons learned from real-world usage:
- GAS `Shape` has no `getHasText()` — use `getPageElements()` + `asShape().getText()` + try-catch
- Short replacements like `的` → `の` can break `効果的に` → need conflict detection
- Long sentence matching fails on whitespace differences → scan exact text first
- Multiple rounds (2-4) are typically needed for full coverage

## License

MIT
