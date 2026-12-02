# claude-plugins

Claude plugins and skills for Stasura Studio apps.

Marketplace: `stasura-plugins`. Plugin: `stasura` (PR loop, "Open it" link block, mockup-first, English-only check, design QA).

Use it in an app repo by adding to `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "stasura-plugins": { "source": { "source": "github", "repo": "stasura-studio/claude-plugins" } }
  },
  "enabledPlugins": { "stasura@stasura-plugins": true }
}
```

Rules: our own skills only until a third-party one is license-checked and every script in it is read. No secrets, hostnames or addresses in this public repo.

Install in Claude Code: `/plugin install stasura --marketplace stasura-studio/claude-plugins`
