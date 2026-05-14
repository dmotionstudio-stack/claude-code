---
description: Diagnose Metro Bundler issues in an Expo or React Native project
argument-hint: "[symptom description]"
allowed-tools: Bash(node:*), Bash(npx:*), Bash(cat:*), Bash(ls:*), Bash(lsof:*), Bash(netstat:*)
---

## Diagnostic Context

- Project type: !`cat package.json 2>/dev/null | python3 -c "import sys,json; p=json.load(sys.stdin); deps={**p.get('dependencies',{}), **p.get('devDependencies',{})}; print('expo' if 'expo' in deps else 'react-native' if 'react-native' in deps else 'unknown')" 2>/dev/null || echo "unknown"`
- React Native version: !`cat package.json 2>/dev/null | python3 -c "import sys,json; p=json.load(sys.stdin); deps={**p.get('dependencies',{}), **p.get('devDependencies',{})}; print(deps.get('react-native','not installed'))" 2>/dev/null`
- Expo version: !`cat package.json 2>/dev/null | python3 -c "import sys,json; p=json.load(sys.stdin); deps={**p.get('dependencies',{}), **p.get('devDependencies',{})}; print(deps.get('expo','not installed'))" 2>/dev/null`
- Metro version: !`cat node_modules/metro/package.json 2>/dev/null | python3 -c "import sys,json; print(json.load(sys.stdin).get('version','not found'))" 2>/dev/null || echo "not found"`
- metro.config.js: !`cat metro.config.js 2>/dev/null || cat metro.config.ts 2>/dev/null || echo "none"`
- Port 8081 in use: !`lsof -ti:8081 2>/dev/null | head -1 || echo "free"`
- Metro cache present: !`ls -d node_modules/.cache/metro 2>/dev/null && echo "yes" || echo "no"`
- Symptom: $ARGUMENTS

## Your Task

Run a structured diagnostic sequence and produce a prioritised list of findings with remediation steps.

### Phase 1 — Port conflict

If port 8081 is occupied (not "free"):
- Report: "Port 8081 is in use by PID [PID]."
- Offer two options: (a) kill the process with `kill -9 [PID]`, (b) start Metro on a different port with `--port 8082`.

### Phase 2 — Cache check

If Metro cache is present (`yes`), note that a stale cache can cause transform errors, missing modules, or stale bundle output.
- Remediation: `npx expo start --clear` (Expo) or `npx react-native start --reset-cache` (bare RN).

### Phase 3 — Version compatibility

Check whether the installed `metro` version is compatible with the installed `react-native` version using this matrix:
- react-native 0.73.x → metro ^0.80
- react-native 0.72.x → metro ^0.76
- react-native 0.71.x → metro ^0.73
- react-native 0.70.x → metro ^0.72
- For Expo projects: metro is managed by Expo SDK and should not be pinned manually in package.json

If a mismatch is detected, warn the user and recommend `npx expo install --fix` (Expo) or the React Native upgrade helper.

### Phase 4 — metro.config.js review

If a metro.config.js/ts is present in the context above, scan it for common misconfigurations:
- Missing `mergeConfig(getDefaultConfig(__dirname), ...)` wrapper (required for bare RN 0.72+)
- `extraNodeModules` entries without corresponding `watchFolders` entries
- Hardcoded absolute paths that will break on other machines
- `sourceExts` overwritten without spreading the defaults

Report each issue with the specific config section and a corrected snippet.

If no config file is present, note that Metro's defaults are in use — only suggest creating one if the user has a specific customisation need.

### Phase 5 — Symptom-specific guidance

If $ARGUMENTS contains a symptom, address it specifically:
- "Unable to resolve module" → check `resolver.extraNodeModules`, `nodeModulesPaths`, and whether the package is installed
- "Watchman" errors → advise `watchman watch-del-all && watchman shutdown-server`, then restart
- "EMFILE" or "too many open files" → advise `ulimit -n 65536`
- "bundleTransformer" or transform errors → likely metro/babel config issue; clear cache and check `babel.config.js`
- Any other symptom → surface it clearly and note that the metro-diagnostician agent can do deeper analysis

### Output Format

Present findings as a numbered list ordered by severity:

```
## Metro Bundler Diagnostic Report

1. [CRITICAL] Port conflict — PID 12345 is using port 8081
   Fix: kill -9 12345

2. [WARNING] Stale Metro cache detected
   Fix: npx expo start --clear

3. [INFO] No metro.config.js found — default config in use
   Note: Only create one if you need customisation

No further issues detected.
```

If the project type is "unknown", ask the user to clarify before running diagnostics that depend on project type.
