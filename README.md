<div align="center">
  <img src="assets/feather.png" alt="Worth Knowing" width="128" height="128">

  <h1>worth knowing</h1>

  <p><strong>Learn the domain while you work in it.</strong></p>

  <p>
    <a href="https://github.com/gomzkov/worth-knowing/stargazers"><img src="https://img.shields.io/github/stars/gomzkov/worth-knowing?style=flat&color=111827" alt="GitHub stars"></a>
    <a href="https://skills.sh"><img src="https://img.shields.io/badge/agents-Claude%20Code%20%C2%B7%20Cursor%20%C2%B7%20Codex-111827" alt="Works with Claude Code, Cursor and Codex"></a>
    <a href="https://github.com/gomzkov/worth-knowing/commits/main"><img src="https://img.shields.io/github/last-commit/gomzkov/worth-knowing?color=111827" alt="Last commit"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-111827.svg" alt="MIT license"></a>
  </p>
</div>

<br>

The fastest way to learn a domain is to spend time working in it.

The problem is that useful details often sit just outside the question you knew to ask. A default that changes an implementation. A limit you only discover in production. The origin of a convention that suddenly makes the whole system easier to understand.

**Worth Knowing adds those details while you work.** Every few substantive replies, your AI adds one short, practical piece of knowledge about the domain already in front of you.

## Install

```bash
npx skills add gomzkov/worth-knowing
```

This uses the open [skills](https://skills.sh) CLI, which installs the skill for Claude Code, Cursor, Codex and the other agents it supports. Add `-g -y` for a global install with no prompts.

To remove it:

```bash
npx skills remove worth-knowing
```

## How it works

Worth Knowing is a single [skill](SKILL.md). It waits until the answer is complete, then occasionally adds one useful detail:

> **Worth knowing:** A JWT travels with every authenticated request, so adding claims increases bandwidth on every call and can eventually hit proxy header limits.

Each detail is:

- **Collected in the context of real work.** It comes from what you are actually doing.
- **Short and practical.** One useful line, not another explanation to read.
- **Relevant to the current domain.** No generic trivia or random facts.
- **Worth remembering later.** Defaults, limits, numbers, mechanisms, origins, use cases, and conventions.

It does not browse the web, call another service, or interrupt the answer. If there is nothing useful to add, it stays quiet.

## Examples

### Software

> **Worth knowing:** SQLite's `INTEGER PRIMARY KEY` is an alias for the internal row ID, but adding `AUTOINCREMENT` changes reuse behavior and adds overhead.

### Product

> **Worth knowing:** A five-point satisfaction scale often produces a ceiling effect, while a seven-point scale gives satisfied users room to distinguish “good” from “excellent.”

### Design

> **Worth knowing:** Optical alignment often places a play icon slightly to the right of mathematical center because the triangle carries more visual weight on its left edge.

### History

> **Worth knowing:** The QWERTY layout was shaped by early typewriter mechanics, which is why modern keyboards still carry constraints from machines with physical typebars.

## License

[MIT](LICENSE) © [Evgeni Gomziakov](https://github.com/gomzkov)
