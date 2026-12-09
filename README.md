> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/job-matcher)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/job-matcher/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 🎯 job-matcher

**Find real open jobs on Greenhouse, Lever and Ashby boards that fit your resume, with gaps per job. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/job-matcher)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/job-matcher?style=social)](https://github.com/milad-ahmd/job-matcher)
![Category](https://img.shields.io/badge/category-Career-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/job-matcher/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- job-matcher
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/job-matcher /tmp/job-matcher
mkdir -p ~/.claude/skills && cp -r /tmp/job-matcher/skills/job-matcher ~/.claude/skills/
```

**Per project:** copy `skills/job-matcher` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/job-matcher/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Find backend jobs that fit my resume
Which of these companies are hiring for my profile
```

The full workflow, rules and output format are in [`SKILL.md`](skills/job-matcher/SKILL.md).

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
