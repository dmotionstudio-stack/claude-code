# Metro Bundler Plugin

Helpers for developers working on React Native and Expo projects with Metro Bundler: start the bundler with the right command, and diagnose common problems.

## Overview

Metro is the JavaScript bundler for React Native and Expo. Getting it started correctly — and fixing it when something goes wrong — requires knowing which project type you have and which flags and config options apply. This plugin handles that automatically.

## Commands

### `/metro-bundler:metro-start`

Start Metro Bundler for the current project. Automatically detects whether you are using Expo or bare React Native and runs the correct command.

**Usage:**
```
/metro-bundler:metro-start
/metro-bundler:metro-start --reset-cache
/metro-bundler:metro-start --port 8082
/metro-bundler:metro-start --tunnel
```

**What it does:**
1. Reads `package.json` to detect project type and versions
2. Checks that `node_modules` is installed
3. Runs the correct start command (`npx expo start` or `npx react-native start`)
4. Detects port conflicts and offers to resolve them
5. Reports the Metro URL and how to open your app

**Flags:**
- `--reset-cache` — clears Metro's transform cache before starting
- `--port PORT` — start on a specific port (default: 8081)
- `--tunnel` — Expo only; exposes Metro over a public tunnel URL (requires `@expo/ngrok`)

### `/metro-bundler:metro-doctor`

Run a structured diagnostic on a Metro setup that is not working.

**Usage:**
```
/metro-bundler:metro-doctor
/metro-bundler:metro-doctor "Unable to resolve module react-navigation"
/metro-bundler:metro-doctor "Watchman error"
```

**What it checks:**
1. Port 8081 conflict — detects and offers to resolve
2. Stale Metro cache — flags `node_modules/.cache/metro` with clear command
3. Metro / React Native version compatibility
4. `metro.config.js` for common misconfigurations
5. Symptom-specific guidance when you describe the error

**Output:** A numbered diagnostic report sorted by severity with exact remediation commands.

## Agents

### `metro-diagnostician`

A deeper diagnostic agent for Metro failures that `/metro-doctor` could not resolve. Use it for:
- Cryptic Metro crash output (SIGABRT, transform failures)
- Module resolution failures in monorepos
- Babel / transform pipeline problems
- Watcher / filesystem limit errors

**Invoke by asking:**
```
"Launch the metro-diagnostician agent to investigate this crash"
"Use the metro-diagnostician to debug my monorepo resolver"
```

The agent reads your project files directly, classifies the failure category, and produces a root-cause report with ordered remediation steps.

## Skills

### `metro-config`

Activated automatically when you ask about Metro configuration. Covers:
- When to create `metro.config.js` (and when not to)
- Base config pattern for bare React Native vs Expo
- `resolver`, `watchFolders`, and `transformer` options
- Complete monorepo configuration example
- SVG support recipe
- Common configuration mistakes

**Trigger phrases:**
- "Create a metro.config.js for my project"
- "Configure Metro for monorepo"
- "Add SVG support to Metro"
- "Why is metro.config.js breaking my transforms?"

## Requirements

- Node.js installed
- `react-native` or `expo` in `package.json`
- `node_modules` installed (run `npm install`, `yarn`, or `bun install` first)
- For `--tunnel`: `@expo/ngrok` installed globally

## Quick Start

```
# Start Metro (auto-detects project type)
/metro-bundler:metro-start

# Something is wrong? Run diagnostics
/metro-bundler:metro-doctor

# Need to set up metro.config.js?
Ask: "Help me create a metro.config.js for my monorepo"
```

## Troubleshooting

**Command not appearing in `/help`** — Ensure the plugin is enabled in your Claude Code settings.

**"unknown" project type detected** — The plugin reads `package.json` to detect Expo vs bare React Native. Ensure you are running Claude Code from the project root where `package.json` lives.

**Metro starts but app won't connect** — Use `/metro-bundler:metro-doctor` — this typically indicates a network or simulator configuration issue rather than a Metro bundler problem.
