# Prompt Optimizer With Evals

Writes, tunes and evaluates system and agent prompts for Claude, OpenAI and Gemini.

![license](https://img.shields.io/badge/license-Apache--2.0-green) ![language](https://img.shields.io/badge/language-EN-orange) ![format](https://img.shields.io/badge/format-Agent%20Skill%20(SKILL.md)-blue) ![secrets](https://img.shields.io/badge/secrets-gitleaks%20scanned-brightgreen)

## What this is

An **Agent Skill**: a `SKILL.md` file with instructions, plus helper files (`references/`, `scripts/`, `assets/`). It follows the open [Agent Skills](https://agentskills.io) format, so it works with any AI agent or LLM, not one vendor. The agent loads it only when your request matches. The skill's instructions are written in English; the agent answers in your language.

## Features

- Writes and tightens system prompts, agent prompts and reusable templates.
- Captures the prompt's contract first (inputs, outputs, constraints) so improvements are measurable.
- Ports prompts between Claude, OpenAI and Gemini, following each vendor's guidance.
- Builds small evals so you can prove the new prompt is better.

## Example prompts

Just ask in plain language, in any language. For example:

> Improve this system prompt for my support bot: ...

> My agent ignores the output format half the time, fix the prompt

> Port this OpenAI prompt to Claude

> Write evals for this extraction prompt

## What you get

An improved prompt, a short list of what changed and why, and optional test cases.

## Install

**Any coding agent** (Claude Code, OpenAI Codex, Gemini CLI, Cursor, GitHub Copilot, Windsurf and more), one command:

```bash
npx skills add ahmadabushaar/prompt-optimizer-with-evals-Skill
```

**Manually:** clone this repo into your agent's skills folder, for example:

```bash
git clone https://github.com/ahmadabushaar/prompt-optimizer-with-evals-Skill.git ~/.claude/skills/prompt-optimizer   # Claude Code
git clone https://github.com/ahmadabushaar/prompt-optimizer-with-evals-Skill.git .agents/skills/prompt-optimizer     # Codex and other agents (project folder)
```

**Claude.ai / Claude Desktop:** download this repo as ZIP and upload it under *Settings → Capabilities → Skills*.

**Any chat LLM** (ChatGPT, Gemini, Mistral, local models): paste `SKILL.md` into the system prompt or custom instructions, and attach the files from `references/` when the instructions point to them.

## License

Apache-2.0. Based on the `prompt-optimizer` skill from [getsentry/sentry-skills](https://github.com/getsentry/sentry-skills), Apache-2.0 (see `LICENSE`), with added operating rules.

<div dir="rtl">

## بالعربي

بتكتب وبتحسّن البرومبتات للوكلاء والـ system prompts، وبتنقلها بين Claude وOpenAI وGemini، وبتعمل اختبارات لتثبت التحسين.

هاي سكل (Agent Skill) بتشتغل مع أي وكيل ذكاء اصطناعي أو أي LLM، مو بس Claude. ركّبها بأمر واحد: `npx skills add ahmadabushaar/prompt-optimizer-with-evals-Skill`، أو انسخ محتوى `SKILL.md` كتعليمات للموديل اللي بتستعملو.

</div>

---

Made by [@ahmadabushaar](https://github.com/ahmadabushaar). More skills: see my profile.
