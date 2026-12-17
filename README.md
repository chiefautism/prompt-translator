# Prompt Translator

An agent skill ([`SKILL.md`](./SKILL.md)) that translates raw, spoken, colloquial, or vibe-based descriptions into **precise, canonical domain terminology** and high-signal AI prompts — while teaching you the exact vocabulary behind your ideas.

## Install

Using the [skills CLI](https://skills.sh):

```bash
npx skills add chiefautism/prompt-translator
```

Or copy [`SKILL.md`](./SKILL.md) directly into your agent's skills directory (e.g. `~/.agents/skills/prompt-translator/SKILL.md` or `.claude/skills/prompt-translator/SKILL.md`).

## Modes

- **Translate** *(default)* — Paste a raw idea, voice transcript, or messy prompt to get a crisp **Translated Prompt**, a compact **Terminology Map**, and optional **Quick Swaps**.
- **Name That Thing** — Ask *"what's it called when..."* to get the canonical term, close cousins, and a ready-to-use prompt snippet.
- **Live Translator** — Say *"translator mode"* to stay in ultra-lean translation mode until you say *"stop"* or *"run it"*.
- **Translate & Execute** — Say *"translate and build/do this"* to lock in the terminology first, then execute immediately.
