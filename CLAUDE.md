# Consult - Claude Code Project Instructions

## Project Overview

**Consult** provides second-opinion consultation protocol for Claude Code, orchestrating queries to other LLM models and CLI harnesses.

**Purpose**: Plugin that enables safe, disciplined cross-model consultations. Unlike direct CLI calls, Consult enforces role-clause safety contracts, sandbox isolation, and adoption discipline.

---

## Structure

```
consult/
├── consult/                  # BUNDLE (installed to ~/.claude/consult)
├── skills/
│   └── ask/
│       └── SKILL.md          # Main consultation skill
├── .claude-plugin/
│   └── plugin.json
└── install.sh
```

---

## Targets

| Target | Model Family | Method | Auto-trigger |
|--------|-------------|--------|--------------|
| agy | Google (Gemini) | Antigravity CLI | Yes |
| opus | Anthropic (Opus 5) | Agent fork / CLI | No |
| fable | Anthropic (Fable 5) | Agent fork / CLI | No |
| codex | OpenAI (GPT-6.2 Astra) | Codex CLI | Yes |

---

## Commands

| Command | Purpose |
|---------|---------|
| `/consult:ask` | Consult another model (default: agy + codex) |
| `/consult:ask <target>` | Consult specific target |

---

## Development Notes

- **Bundle pattern**: consultation specs inside `consult/consult/`
- **Safety-first**: every path enforces role clause + sandbox
- **No em dashes**: use `--` throughout all files

---

## Releasing — mandatory workflow

Every plugin modification MUST follow this sequence. No exceptions.

### 1. Bump version

Patch for fixes/tweaks, minor for new skills or behavioral changes.
Update `.claude-plugin/plugin.json` and `install.sh` header.

### 2. Commit and push

```bash
git add -A && git commit -m "bump: vX.Y.Z — <what changed>"
git tag -a vX.Y.Z -m "<what changed>"
git push && git push origin vX.Y.Z
```

### 3. Run install.sh

```bash
~/work/sources/continuum/gradients/consult/install.sh
```

install.sh clones from GitHub remote — push must land first.

### 4. Verify the cache matches the release

install.sh refreshes the marketplace (`claude plugin marketplace update daviguides`),
runs `claude plugin update` (`install` the first time), and exits non-zero unless
`installed_plugins.json` records the released version and commit. Confirm independently:

```bash
claude plugin list | grep -A1 "consult@daviguides"    # Version: X.Y.Z
python3 -c "import json,os; print(json.load(open(os.path.expanduser('~/.claude/plugins/installed_plugins.json')))['plugins']['consult@daviguides'][0]['gitCommitSha'])"
git rev-parse "vX.Y.Z^{commit}"                        # must match the sha above
```

Do NOT report done while version or commit differ.
