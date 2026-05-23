---
description: Create a commit message by analyzing git diffs
allowed-tools:Bash(git status:*), Bash(git diff --staged),Bash(git commit:*)
---

## Your Task:
Analyze the above staged git changs and create a commit message.  Use present tense and explain "why" something has changes, not just "what" has changed

## Run these commands:

```bash
git status
git diff --staged
```
## Commit types with emojis:
Only use the following emojis:
- -) 'feat' - New feature
- -( 'fix' - Bug fix

## Format:
Use the following format for making the comming message:
```
<emoji> <type>:<concise_description>
<optional_body_explaining_why>
```

## Output:
1. show cummary of chantes currently staged
2. Propose commit messag with appopriate emoji
3. Ask for confirmation before commiting

Do not auto-commit -wait for user approval, and oly commit if the user says so.