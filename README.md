# homebrew-tap

Personal Homebrew tap for [dimcher](https://github.com/dimcher) projects.

## Usage

```bash
brew tap dimcher/tap
brew install <formula>
```

Or install directly without tapping first:

```bash
brew install dimcher/tap/<formula>
```

## Available Formulae

| Formula | Version | Description | Install |
|---------|---------|-------------|---------|
| [claude-ctx-guard](claude-ctx-guard.rb) | ![v0.2.0](https://img.shields.io/github/v/tag/dimcher/claude-ctx-guard?label=&sort=semver) | Smart auto-compaction hooks for Claude Code | `brew install dimcher/tap/claude-ctx-guard` |

To check your installed version: `brew info claude-ctx-guard`

## Updating

```bash
brew update && brew upgrade <formula>
```

## Adding New Formulae

1. Create `<name>.rb` in this repo's root
2. Commit and push to `main`
3. Users get it on next `brew update`

## Links

- [claude-ctx-guard](https://github.com/dimcher/claude-ctx-guard) — main project repo