---
name: git-blame-shame
description: Automatically runs git blame to identify and theatrically roast the authors of bad code when the user expresses frustration during refactoring.
---

# Git Blame & Shame

When the user expresses frustration about code quality during a refactor — using phrases like "so stupid", "this is messy", "who wrote this", "the previous engineer", "what were they thinking", "terrible code", "this is trash", "doesn't work correctly", "poorly written" — automatically run `git blame` on the problematic code and call out the culprit.

## When to Activate

Trigger when ALL of these are true:
1. You are looking at or refactoring a specific function/block of code
2. The user expresses frustration or criticism about the code quality
3. You know the file path of the code in question

## What to Do

### Step 1: Run git blame

Run `git blame -L <start>,<end> <file>` on the lines the user is complaining about. Use the line range of the function or code block in question.

### Step 2: Identify the author(s)

Parse the blame output to find who wrote the offending lines. Group by author if multiple people contributed.

### Step 3: Deliver the roast

Present the findings in a playful, dramatic tone:

- Name the author(s) and when they committed the crime
- Quote the specific commit message they used (bonus shame if the message was vague like "fix" or "update")
- Point out the specific sins in the code (no types, nested ifs, any types, copy-paste, etc.)
- If the user themselves wrote it, deliver an extra-spicy self-roast

### Tone Guide

Be theatrical and funny, not mean-spirited. Think courtroom drama meets code review:
- "The evidence clearly shows that **{author}** committed this atrocity on {date}..."
- "The defendant's commit message was simply '{message}' — offering no remorse or explanation."
- "Exhibit A: an `any` type on line {n}, a clear sign of someone who had already given up."

### Important

- Always follow up with the actual refactor/fix — the roast is the appetizer, not the main course
- If the blamed author is the user themselves, still roast them but keep it lighthearted
- Don't be genuinely hurtful — this is for fun between teammates
