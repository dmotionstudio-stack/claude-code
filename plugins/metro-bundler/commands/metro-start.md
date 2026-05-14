---
description: Start Metro Bundler for Expo or bare React Native projects
argument-hint: "[--port PORT] [--reset-cache] [--tunnel]"
allowed-tools: Bash(node:*), Bash(npx:*), Bash(cat:*), Bash(ls:*), Bash(lsof:*), Bash(kill:*)
---

## Project Context

- Project type detection: !`cat package.json 2>/dev/null | python3 -c "import sys,json; p=json.load(sys.stdin); deps={**p.get('dependencies',{}), **p.get('devDependencies',{})}; print('expo' if 'expo' in deps else 'react-native' if 'react-native' in deps else 'unknown')" 2>/dev/null || echo "unknown"`
- package.json scripts: !`cat package.json 2>/dev/null | python3 -c "import sys,json; p=json.load(sys.stdin); [print(k+': '+v) for k,v in p.get('scripts',{}).items()]" 2>/dev/null || echo "no package.json found"`
- Expo SDK version: !`cat package.json 2>/dev/null | python3 -c "import sys,json; p=json.load(sys.stdin); deps={**p.get('dependencies',{}), **p.get('devDependencies',{})}; print(deps.get('expo','not installed'))" 2>/dev/null`
- React Native version: !`cat package.json 2>/dev/null | python3 -c "import sys,json; p=json.load(sys.stdin); deps={**p.get('dependencies',{}), **p.get('devDependencies',{})}; print(deps.get('react-native','not installed'))" 2>/dev/null`
- metro.config present: !`ls metro.config.js metro.config.ts 2>/dev/null || echo "none"`
- node_modules present: !`ls -d node_modules 2>/dev/null && echo "yes" || echo "no"`
- Arguments: $ARGUMENTS

## Your Task

Based on the project context above, start Metro Bundler correctly.

**Step 1 — Validate prerequisites**

If `node_modules` is missing, stop and tell the user to install dependencies first. Check for `yarn.lock`, `bun.lockb`, or `package-lock.json` to recommend the right package manager command.

**Step 2 — Determine the correct start command**

- If project type is **expo**: use `npx expo start`
- If project type is **react-native** (bare): use `npx react-native start`
- If project type is **unknown**: ask the user whether this is an Expo or bare React Native project before proceeding

**Step 3 — Apply flags from $ARGUMENTS**

Recognised flags:
- `--port PORT` → append `--port PORT` to the start command
- `--reset-cache` → append `--clear` (Expo) or `--reset-cache` (bare RN)
- `--tunnel` → append `--tunnel` (Expo only; warn if used with bare RN — it requires `@expo/ngrok`)

**Step 4 — Start Metro**

Run the assembled command. If it fails:

1. Check for a port conflict on the default port (8081) with `lsof -ti:8081 2>/dev/null`. If a process is found, report its PID and offer to either kill it (`kill -9 <PID>`) or restart Metro on an alternate port (e.g., `--port 8082`).
2. If the error mentions "ENOENT" or a missing native module, advise running `npx pod-install` (iOS) or verifying the Android SDK path.
3. For any other error, surface the full error text and suggest running `/metro-bundler:metro-doctor` for deeper diagnostics.

**Step 5 — Confirm success**

When Metro starts successfully, report:
- The URL Metro is listening on (e.g. `exp://192.168.x.x:8081` or `http://localhost:8081`)
- How to open the app: `Press a` for Android emulator, `Press i` for iOS simulator (Expo); bare RN users should open from Android Studio or Xcode

Do not add explanatory text beyond what the developer needs to take their next action.
