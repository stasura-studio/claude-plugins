---
name: english-only-check
description: Use before posting or editing any GitHub text (issue, PR, comment, commit message). Everything on GitHub is English only; scan for Cyrillic first.
---

# English-only check

Everything on GitHub is English only: issue and PR titles and bodies, commit messages, comments, review replies. No words from another language, not even in quotes or examples. Describe UI labels in English ("the Add tile", "search for car"). Only text the app shows its users, and the content of mockup pages, may use the app's own language.

## Before posting
Save the text to a file and scan it:

```
grep -nP '[\x{0400}-\x{04FF}]' text.md
```

No output means it is clean. If anything is found, rewrite that line in English and scan again.

## Also check
- Existing issue bodies before you PATCH them.
- PRs and comments written by the bot: fix them too.
- Commit messages before you push (`git log -1 --format=%B | grep -nP '[\x{0400}-\x{04FF}]'`).
