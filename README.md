# Git Blame & Shame

> A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that runs `git blame` and delivers a theatrical courtroom-style roast of whoever wrote the code you're complaining about.

Ever look at a function and think *"who wrote this?"* — now Claude will actually find out and tell you, with dramatic flair.

## Installation

**Via [Skills CLI](https://skills.sh):**

```bash
npx skills add willypt/git-blame-shame
```

**Manual install:**

Clone this repo into your Claude Code skills directory:

```bash
git clone git@github.com:willypt/git-blame-shame.git ~/.claude/skills/git-blame-shame
```

## How It Works

When you express frustration about code quality while working with Claude Code, the skill automatically:

1. Runs `git blame -L` on the offending lines
2. Identifies the author(s), dates, and commit messages
3. Delivers a dramatic, courtroom-style roast
4. Then proceeds with the actual refactor/fix

No slash command needed — it activates based on natural language.

## Trigger Phrases

The skill activates when you say things like:

| Phrase | Shame Level |
|--------|------------|
| "this is so stupid" | Medium |
| "who wrote this" | High |
| "this code is messy" | Medium |
| "what were they thinking" | High |
| "the previous engineer messed this up" | Maximum |
| "terrible code" / "this is trash" | High |
| "poorly written" / "doesn't work correctly" | Medium |

## Example

**You:** *"Refactor this `createToken` function, it looks stupid"*

**Claude:**

> Ladies and gentlemen of the jury, I present to you the case of **The `any`-typed Token Factory**, a crime scene spanning **3 years and 4 engineers**.
>
> **The Original Sin** — **dev-abc**, December 14, 2020. The function was born with `user: any` and `Promise<any>`. The defendant offered no types, no remorse, and no explanation.
>
> **The Accomplices:**
> - **dev-xyz** (March 2021) — Built the `if/else` role ladder and used bracket notation on an object they created themselves.
> - **dev-123** (October 2022) — Left a TODO: *"define a token creation payload type"*. The comment has been aging like milk for years.
>
> **Exhibit A:** `user: any` — the signature of surrender.
> **Exhibit B:** A function call with 4 mystery arguments: `(id, '', null, '')`.

*Then Claude proceeds to actually refactor the function with proper types.*

## What Gets Roasted

The skill calls out common code sins:

- `any` types everywhere
- Nested if/else chains
- Vague commit messages ("fix", "update", "wip")
- TODO comments older than your last promotion
- Copy-pasted code blocks
- Missing error handling
- Functions doing 47 things at once

## Self-Roast Mode

If `git blame` reveals that **you** wrote the bad code, expect an extra-spicy self-roast. No one is safe.

## Important

- The roast is the appetizer, not the main course — the actual fix always follows
- Tone is theatrical and fun, never genuinely mean-spirited
- Works in any git repository

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- A git repository (so `git blame` has something to work with)
- Code bad enough to trigger frustration

## License

[MIT](LICENSE)
