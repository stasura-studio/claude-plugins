---
name: pr-loop
description: Use for every code change in an app repo. One branch, tests, a PR with the standard body, wait for checks and review, then ask "Should I merge?". Never merge or push to main without the owner's OK.
---

# PR loop

Follow these steps in order for every change.

1. **Read first.** Read the repo's `CLAUDE.md` (and `DESIGN.md` for UI work) before changing anything. App facts live there; this skill holds only the process.
2. **One branch per change**, named `claude/<short-name>`. Never push to `main`. Do not start a name with `claude/auto-` unless a scheduled task owns that ticket.
3. **Change, then test.** Add a test for every new route or rule. Run the repo's test command until green.
4. **Before any push to an existing PR branch**, check the PR is still open:
   `gh api repos/<org>/<repo>/pulls/<N> --jq '.state, .merged'`
   If it is merged, branch fresh from `main` and open a new PR.
5. **Open the PR with REST** (GraphQL and `gh pr create` may not work from chat):
   `gh api repos/<org>/<repo>/pulls -f title=... -f head=... -f base=main -f body=...`
   Body, English only, under about 80 words, exactly this shape:
   ```
   **What:** one line, or up to 3 one-line bullets
   **Check:** 1-2 steps to try on the preview (full links)
   Screens: /page, /other-page   (optional)
   Closes #<issue>
   ```
   Use `Part of #<issue>` when the PR does only part of the ticket. Never `Closes` for partial work.
6. **Wait for CI** (about 4 minutes). Read the check runs:
   `gh api repos/<org>/<repo>/commits/<sha>/check-runs --jq '.check_runs[] | "\(.name): \(.status)/\(.conclusion)"'`
   If the build job failed, there is no preview. Fix it before saying anything is ready.
7. **Review.** Fix items under "Fix before merging" in the same PR, one round only. Leave "For the follow-up ticket" items alone.
8. **Report** with the `open-it-block` skill, then ask: "Should I merge?"
9. **Merge only after a clear yes**, squash. Never merge on your own. Releases are the owner's job.

Never write the bot's mention handle in a title or body you open yourself; it starts the bot. Say "the bot".
