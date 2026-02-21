# Git Blame & Shame

A Claude Code skill that automatically runs `git blame` and delivers a theatrical courtroom-style roast of whoever wrote the bad code you're complaining about.

## Installation

```bash
npx skills add willypt/git-blame-shame
```

## How It Works

When you express frustration about code quality while refactoring, the skill automatically:

1. Runs `git blame` on the offending lines
2. Identifies the author(s) and their commit messages
3. Delivers a dramatic roast before proceeding with the actual fix

## Trigger Phrases

The skill activates when you say things like:

- "this is so stupid"
- "who wrote this"
- "this code is messy"
- "what were they thinking"
- "the previous engineer messed this up"
- "terrible code"
- "poorly written"

## Example

You: "Refactor this createToken function, it looks stupid"

Claude will:
1. Run `git blame` on the function
2. Respond with something like:

> Ladies and gentlemen of the jury, I present the case of the untyped token factory.
>
> **The Original Sin** — **john-doe**, December 2020. The function was born with `user: any` and `Promise<any>`. The defendant offered no types, no remorse.
>
> **Exhibit A:** A TODO comment from 2022 saying "add types" — still unresolved. A confession followed by inaction.

3. Then actually refactor the code properly

## Notes

- The roast is the appetizer, not the main course — the actual fix always follows
- If you wrote the bad code yourself, expect an extra-spicy self-roast
- Tone is theatrical and fun, never genuinely mean

## License

MIT
