---
name: mockup-first
description: Use for design tickets and any request for a mockup or bigger UI work. Build one static mockup page and a PR that says nothing is built; build the real feature only after the owner approves.
---

# Mockup first

Bigger UI work starts with a mockup the owner approves. Do this when the issue has the `design` label or asks for a mockup.

1. **Build nothing real.** Make ONE static page `site/mockups/issue-<N>.html` (or the repo's mockup folder) with realistic content, using only the design system: copy the `<head>` of the base template, then tokens and components. Several options go side by side as "Option A / Option B". Start the page with the note "Mockup for #<N>, not live yet".
2. **Open the PR** titled `Mockup: <short title>`. The body starts with this exact line, English only, under about 80 words:
   ```
   **MOCKUP ONLY, nothing is built yet. Merging this PR does not add the feature.**
   **What:** the screens shown (one line)
   **Check:** <full link to the mockup on this PR's preview> (light and dark). Reply "build it" on the PR to build it for real, or tell me what to change.
   Part of #<N>
   ```
   Use `Part of`, never `Closes`.
3. **Change requests** update the mockup only.
4. **Every message about a mockup PR ends with:** "Happy with it? Reply `build it` on the PR. Merging this PR as it is builds nothing."
5. **When the owner says to build it:** build the real feature on the same branch, exactly like the approved mockup. Remove the mockup file, rename the PR (drop "Mockup: "), end the body with `Closes #<N>`.
6. **If the owner merged a mockup PR,** say plainly that nothing was built. Start the build on a fresh branch from `main` with `Closes #<N>`.

A mockup PR with a missing or red preview is your bug: check the check runs first (see `open-it-block`).
