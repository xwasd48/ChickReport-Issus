# ChickReport Issue Tracker

This repository is dedicated to reporting bugs, requesting features, and providing general feedback for the **ChickReport** Minecraft plugin.  

## How to Report a Bug

Before opening an issue, please:

1. **Search existing issues** – your problem may already be reported or fixed.
2. **Update to the latest version** – the bug might already be resolved.
3. **Reproduce with minimal plugins** – test with only ChickReport and essential dependencies installed.

When creating a new issue, **fill in the template** and include the following information:

### Required Information

| Field | Example |
|-------|---------|
| **Minecraft version** | `1.20.4` |
| **Server software** | `Paper build 496`, `Purpur`, `Folia` |
| **ChickReport version** | `1.0.0` (check `/version ChickReport`) |
| **Relevant configuration** | Paste relevant sections from `config.yml`, `messages.yml`, or menu files (remove sensitive data) |
| **Steps to reproduce** | 1. Run command `...` 2. Click `...` 3. See error |
| **Expected behaviour** | What should have happened? |
| **Actual behaviour** | What actually happened? (include console errors) |

### Attachments（Optional)

- **Full server log** from startup to the error (use a paste site like [paste.gg](https://paste.gg) or [GitHub Gist](https://gist.github.com)).
- **Screenshots** of the GUI if the issue is visual.
- **Your `reports.yml`** (if the issue involves report data loss) – **remove player names/IPs first**.

## Feature Requests

We welcome suggestions! When proposing a new feature, please describe:

- What problem does it solve?
- How would you expect it to work? (commands, permissions, GUIs)
- Is it compatible with the existing plugin design?

## Common Mistakes

- **PlaceholderAPI placeholders not working** – Ensure PlaceholderAPI is installed and the ChickReport expansion is registered (`/papi list`). Placeholders are `%chickreport_<name>%`, not `%reported%`.
- **GUI lore not showing** – Check your `menu/*.yml` files for proper YAML list formatting. Each line must start with `- `.
- **Cross‑server reports not forwarding** – All servers must have `cross-server.enabled: true` and the same plugin version. Use the **BungeeCord** channel; no extra proxy config is needed.

## Security

**Never** post server IPs, player names, or other sensitive data in public issues. If you need to share private data, mention it in the issue and we'll provide a secure way to send it.

---

*Thank you for helping make ChickReport better!*  
bStats: [![bStats](https://bstats.org/signatures/bukkit/ChickReport.svg)](https://bstats.org/plugin/bukkit/ChickReport/32236)
