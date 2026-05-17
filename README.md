# ios-swift-adam

Adam's personal Claude Code plugin for iOS/Swift projects.

## What's included

| Component | Description |
|---|---|
| `/ios-project-setup-adam` skill | One-command full project setup (CLAUDE.md, hooks, agent, skill) |
| `/update-architecture` skill | Updates ARCHITECTURE.md after coding sessions |
| `claude-md-reviewer` agent | Compliance sweep against all CLAUDE.md rules |

## Install

```bash
claude plugins install github:adamrais/ios-swift-adam
```

## Usage

On a new iOS project:

```
/ios-project-setup-adam
```

After a coding session that touched Swift files:

```
/update-architecture
```

To review code against all CLAUDE.md rules, spawn the `claude-md-reviewer` agent or say "review my changes".
