# AEO Grader (Black Raven Media)

Scores how AI answer engines describe a brand on a 100-point scale: Brand recognition /20, Market score /10, Presence quality /20, Brand sentiment /40, Share of voice /10. Every score comes from answers actually collected; engines not run are shown as "not run".

Engines: Claude (web search), ChatGPT, Google AI Mode, Google AI Overviews, plus live web search as a proxy baseline. All run signed out or with no memory.

## Structure

```
.claude-plugin/plugin.json       plugin manifest
.claude-plugin/marketplace.json  lets the repo be added as a plugin marketplace
skills/aeo-grader/SKILL.md       the grader instructions
```

## Install in Claude Code

```
/plugin marketplace add <github-owner>/aeo-grader
/plugin install aeo-grader@black-raven-aeo
```

The skill on its own (`skills/aeo-grader/SKILL.md`) can also be uploaded to Claude as a standalone skill.
