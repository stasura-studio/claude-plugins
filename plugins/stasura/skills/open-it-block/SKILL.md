---
name: open-it-block
description: Use whenever you write a reply, PR comment or chat message that mentions a PR. End it with an "Open it" block of full clickable links, never bare paths.
---

# Open it block

Every reply that mentions a PR ends with a block of **full, clickable URLs**. Never write a bare path or "see the preview".

## Order of a reply
1. One line: what you did.
2. The block below.
3. What you did NOT do or could not check.
4. The question, if any.

## The block
```
Open it:
- PR: https://github.com/<org>/<repo>/pull/<N>
- Preview: <preview-base-for-this-PR>/
- Changed page: <preview-base-for-this-PR>/<path>
- Screenshots: https://github.com/<org>/<repo>/pull/<N>#issuecomment-<id>
After this push, CI posts a NEW preview comment and a NEW before/after comment at the bottom, in about 4 minutes.
```

- The preview base comes from the repo's `CLAUDE.md` or repository variables. Do not invent a host and do not copy a host from another repo.
- List every changed page as its own full URL. For a mockup, use the served path (for example `/mockups/<name>`), not the repo folder path.
- Name the commit the preview shows. If the preview is older than the newest push, say so in the first line.

## Verify before saying "ready"
1. Check runs for the head commit: the build job must be `success`. If it failed, the deploy and screenshots are skipped and there is no preview.
2. If the newest run is `action_required`, the owner must click "Approve and run". Say it in the first line and link `https://github.com/<org>/<repo>/actions/runs/<run id>`.
3. Confirm the preview comment and the before/after comment exist for the newest commit.

Screenshots cover only pages the robot sees as changed. Sheets and opened rows are not in them: tell the owner to open those on the preview.
