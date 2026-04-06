# Contributing to Multi-Senior Agent

Thank you for your interest in contributing! This project thrives on community input — better prompts, more use cases, and real-world feedback make the skill sharper for everyone.

---

## Ways to Contribute

### 🐛 Report a Bug or Unexpected Behavior
If the skill produced a poor output on a specific AI model or request type, open an issue with:
- The AI model you used (Claude, GPT-4, Gemini, etc.)
- The request you made
- What the output was
- What you expected instead

### 💡 Suggest an Improvement
Open an issue with the label `enhancement`. Describe the scenario where the skill falls short and what a better behavior would look like.

### 🌍 Add a Domain-Specific Variant
If you've adapted the skill for a specific domain (e.g., "Senior Engineering Council", "Senior Marketing Council"), we'd love to include it as a variant. Open a PR with your variant in a `/variants` folder.

### ✍️ Improve the Documentation
Typos, unclear instructions, missing examples — all PRs welcome. Especially useful: real-world output examples showing the skill working well across different domains.

### 🔁 Improve the Core Skill
If you have a prompt engineering improvement that makes outputs more consistent, insightful, or better structured — open a PR with a before/after example demonstrating the difference.

---

## How to Submit a Pull Request

1. Fork the repository
2. Create a branch: `git checkout -b your-feature-name`
3. Make your changes
4. Test by running the updated `SKILL.md` against at least 3 different prompts on your preferred LLM
5. Commit with a clear message: `git commit -m "improve: [what you changed and why]"`
6. Push and open a PR against `main`

### PR Description Template
```
## What this changes
[One paragraph describing the change]

## Why
[What problem does this solve or what does it improve?]

## Tested on
- [ ] Claude
- [ ] GPT-4 / GPT-4o
- [ ] Gemini
- [ ] Other: ___

## Example output (before / after or new scenario)
[Paste a real output showing the improvement]
```

---

## What We're Not Looking For

- Changes that break compatibility with any major LLM
- Outputs that hardcode a fixed list of profiles (the skill must remain dynamic)
- Additions that require external tools, APIs, or plugins

---

## Questions?

Open an issue with the label `question`. We're happy to help.
