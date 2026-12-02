---
name: design-qa
description: Use after a UI change, and before saying a screen is ready. Render the screens with Playwright at phone size in light and dark, then check hierarchy, repeated blocks, fonts, tap targets and colour meaning.
---

# Design QA

Look at the real rendered result, not only the code.

## Render
1. Run the app locally the way the preview runs it (fake data, no real services).
2. With Playwright and Chrome, open each changed screen at phone size (390 x 844), in **light and dark**, animations off. Take a viewport screenshot and look at it. Full-page captures can show fixed bars floating mid-page; that is a capture artifact, not a bug.
3. Read the numbers on the screen. A number that looks wrong is traced before you report, never explained away.

## Check
- **One clear hero:** one primary thing per screen, one primary button.
- **Repeated blocks:** the same fact or list shown twice on one screen is a flaw. A number appears once per card.
- **Fonts really loaded:** in the page, `document.fonts.check('16px <brand font>')` is true and the network log has no font 404. A font named in CSS but never loaded is a flaw.
- **Tap targets:** every link and button is at least 44 x 44 px, measured with `getBoundingClientRect()`.
- **Colour means one thing:** use only the meanings the repo's `DESIGN.md` gives (for example colour = direction of money). No raw colours, sizes or fonts; use the tokens.
- **No sideways scroll** at 320, 360 and 390 px.
- **Both themes** are readable: contrast, borders, empty states.

## Report
List what you rendered and what you saw, one line per screen, and the flaws found with the page and the element. Say what you could not check. Use `open-it-block` for links.
