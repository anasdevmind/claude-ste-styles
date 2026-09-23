# STE output styles for Claude Code

Two [output styles](https://docs.claude.com/en/docs/claude-code/output-styles) that make Claude Code write all prose in Simplified Technical English (ASD-STE100): short active sentences, one meaning for each word, no filler.

| Style | What it does |
|---|---|
| `ASD-STE100` | Normal engineering work. All replies, commits, comments, and docs follow the STE rules. |
| `Explanatory STE` | The same rules, plus short `★ Insight` notes that explain the choices in your codebase. |

Code, identifiers, paths, commands, and quoted output are not changed.

## Install

Run these 2 commands inside Claude Code:

```
/plugin marketplace add AnasOkasha-chambaam/claude-ste-styles
/plugin install ste-styles@ste-styles
```

Then run `/output-style` and select `ste-styles:ASD-STE100` or `ste-styles:Explanatory STE`.

To set it in a settings file instead:

```json
{ "outputStyle": "ste-styles:ASD-STE100" }
```

## Update

```
/plugin marketplace update ste-styles
```

## Install without the plugin

Copy the files in [`output-styles/`](output-styles) to `~/.claude/output-styles/` (for you) or `.claude/output-styles/` (for one project). The names are then `ASD-STE100` and `Explanatory STE`, without the prefix. You do not get updates this way.

## License

MIT
