# claude-skill-strategic-compact-plus

![hero](assets/hero.png)

![License: MIT](https://img.shields.io/badge/license-MIT-blue) ![Works with Claude Code](https://img.shields.io/badge/works%20with-Claude%20Code-orange) ![Skill version 1.0](https://img.shields.io/badge/skill-v1.0-blue) ![Zero dependencies](https://img.shields.io/badge/dependencies-zero-orange)

> **Built on [affaan-m/ECC](https://github.com/affaan-m/ECC)** by @affaan-m (237,742 stars, MIT). All credit for the original idea to them. This fork improves and repackages it; upstream license preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).

**A Claude Code skill that recommends manual context compaction at logical task boundaries, preserving critical state without interrupting active work.**

Built for developers using Claude Code across long, multi-phase sessions. It plugs into your existing workflow and helps you decide when `/compact` is useful, and when current context is still essential.

## 🎯 Why

Automatic compaction can arrive during implementation or debugging.

Raw token and tool-call counts do not reveal whether the current task is at a safe stopping point.

Important paths, decisions, failures, and next actions can disappear when state is not recorded first.

Strategic Compact combines measurable signals with a simple rule: compact at logical boundaries, not merely because a threshold was crossed.

## ⚡ Install

```bash
mkdir -p ~/.claude/skills/strategic-compact-plus && curl -fsSL https://raw.githubusercontent.com/OWNER/claude-skill-strategic-compact-plus/main/skill/SKILL.md -o ~/.claude/skills/strategic-compact-plus/SKILL.md
```

Replace `OWNER` with the GitHub account hosting this repository.

## 🧭 Usage

Ask Claude Code to evaluate the current session before moving to another task:

```text
Use strategic-compact to decide whether I should compact before starting the authentication refactor.
```

Expected output:

```text
Compact now. The previous debugging task is complete and the refactor is unrelated.

Before running /compact, save:
1. The confirmed root cause and fix
2. Relevant file paths and symbols
3. Test commands and results
4. The refactor objective and exact next action
```

If you are mid-implementation, waiting on a test, or still using recently gathered details, the skill should recommend continuing without compaction.

The core principles are:

1. Prefer logical workflow boundaries.
2. Save essential state before compacting.
3. Never interrupt tightly coupled work.
4. Treat token and tool-call thresholds as signals, not commands.
5. Fail open when hook data is unavailable or malformed.

## 🔧 What we changed vs upstream

- Clarified that compaction should happen at logical task boundaries, not merely when token or tool-call thresholds are crossed.
- Added explicit safety guarantees: the hook only recommends, fails open, and never compacts, modifies files, blocks tools, sends telemetry, or uses the network.
- Expanded the decision guide with mid-implementation, failed-approach, debugging, and unrelated-task scenarios.
- Reorganized the hook mechanics into clearer context-size, tool-call, and malformed-data sections while preserving the original defaults.
- Strengthened setup guidance by requiring hooks to be merged with existing configuration and adding installation checks.

## 📄 License

Released under the MIT License. The upstream MIT license and attribution are preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).