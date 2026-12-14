# Install

[← back to README](../README.md)

## One command

```bash
npx skills add VitruvianBrain/sebi-order-decoder
```

Useful flags: `-g` (global), `-a claude-code -a cursor`, `--copy`, `--list`.

> **Private repo:** until public, the machine needs access to clone `VitruvianBrain/sebi-order-decoder`. Use the local script if you already have the clone.

## Local install

```bash
git clone https://github.com/VitruvianBrain/sebi-order-decoder.git
cd sebi-order-decoder
bash tools/install-skill.sh
```

Copies `skills/sebi-order-decoder/` → `~/.claude/skills/sebi-order-decoder/`. Override with `SKILLS_DIR=...`.

## Claude.ai

Zip the `skills/sebi-order-decoder` folder → Settings → Capabilities → Skills → upload.

## Codex

```bash
npx skills add VitruvianBrain/sebi-order-decoder -a codex -g
```

Keep the YAML `description` on one line (≤600 chars).

## Manual

```bash
mkdir -p ~/.claude/skills/sebi-order-decoder
cp skills/sebi-order-decoder/SKILL.md ~/.claude/skills/sebi-order-decoder/SKILL.md
```
