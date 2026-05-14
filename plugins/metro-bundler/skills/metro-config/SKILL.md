---
name: Metro Bundler Configuration
description: This skill should be used when the user asks to "create a metro.config.js", "set up metro config", "configure Metro for monorepo", "add custom resolver to Metro", "configure Metro watchFolders", "fix metro.config.js for React Native", "update Metro configuration for Expo", "add SVG support to Metro", "configure Metro aliases", or needs guidance on Metro configuration structure, resolver options, transformer options, or metro.config.js best practices for React Native or Expo projects.
version: 1.0.0
---

# Metro Bundler Configuration

## Overview

`metro.config.js` is the configuration file for Metro, the JavaScript bundler used by React Native and Expo. Most projects do not need a custom config — Metro's defaults are carefully chosen. Only create or edit `metro.config.js` when you have a specific requirement the defaults cannot satisfy.

**When to create metro.config.js:**
- Monorepo setup requiring `watchFolders`
- Adding file extension support (SVG, WASM, etc.)
- Custom resolver aliases
- Blocking specific modules from the bundle
- Configuring a custom transformer

**When NOT to create metro.config.js:**
- Changing port (use `--port` flag instead)
- Resetting the cache (use `--clear` / `--reset-cache` flag)
- Standard single-package projects with no custom requirements

## Base Config Pattern

### Bare React Native (0.72+)

```js
const { getDefaultConfig, mergeConfig } = require('@react-native/metro-config');

const defaultConfig = getDefaultConfig(__dirname);

/** @type {import('@react-native/metro-config').MetroConfig} */
const config = {
  // your overrides here
};

module.exports = mergeConfig(defaultConfig, config);
```

The `mergeConfig` wrapper is required from RN 0.72 onward. Assigning a plain object directly breaks default transformer settings.

### Expo (SDK 49+)

```js
const { getDefaultConfig } = require('expo/metro-config');

const config = getDefaultConfig(__dirname);

// your modifications to config here

module.exports = config;
```

Expo's `getDefaultConfig` returns a mutable object. Do not wrap it in `mergeConfig`.

## Key Configuration Options

### resolver

Controls how Metro locates modules.

```js
resolver: {
  // Extra node module aliases (monorepo or custom paths)
  extraNodeModules: {
    '@myorg/ui': path.resolve(__dirname, '../packages/ui'),
  },
  // Additional paths to search for node_modules
  nodeModulesPaths: [
    path.resolve(__dirname, '../../node_modules'), // monorepo root
  ],
  // Additional file extensions to resolve
  sourceExts: [...defaultConfig.resolver.sourceExts, 'svg'],
  // Block specific modules from bundling
  blockList: [/.*\.test\.(js|ts)x?$/],
},
```

**Critical rule for `extraNodeModules`**: every path listed here must also appear in `watchFolders`, otherwise Metro will resolve the file but will not watch it for changes.

### watchFolders

Tells Metro which directories outside the project root to monitor.

```js
watchFolders: [
  path.resolve(__dirname, '../..'), // monorepo root (watches all packages)
],
```

For Yarn/npm workspaces or pnpm monorepos, set this to the root of the workspace. Without it, Metro will not pick up changes in sibling packages.

### transformer

Controls the Babel/SWC transform pipeline.

```js
transformer: {
  babelTransformerPath: require.resolve('react-native-svg-transformer'),
  inlineRequires: true,
},
```

### SVG Support (Common Recipe)

Install: `npm install --save-dev react-native-svg-transformer react-native-svg`

```js
const { getDefaultConfig, mergeConfig } = require('@react-native/metro-config');
const defaultConfig = getDefaultConfig(__dirname);
const { assetExts, sourceExts } = defaultConfig.resolver;

module.exports = mergeConfig(defaultConfig, {
  transformer: {
    babelTransformerPath: require.resolve('react-native-svg-transformer'),
  },
  resolver: {
    assetExts: assetExts.filter(ext => ext !== 'svg'),
    sourceExts: [...sourceExts, 'svg'],
  },
});
```

Remove `svg` from `assetExts` and add it to `sourceExts` so Metro treats `.svg` files as code rather than static assets.

## Monorepo Configuration (Complete Example)

For a Yarn workspaces monorepo at `apps/mobile` with shared packages at `packages/*`:

```js
const path = require('path');
const { getDefaultConfig, mergeConfig } = require('@react-native/metro-config');

const projectRoot = __dirname;
const monorepoRoot = path.resolve(projectRoot, '../..');

const defaultConfig = getDefaultConfig(projectRoot);

module.exports = mergeConfig(defaultConfig, {
  watchFolders: [monorepoRoot],
  resolver: {
    nodeModulesPaths: [
      path.resolve(projectRoot, 'node_modules'),
      path.resolve(monorepoRoot, 'node_modules'),
    ],
  },
});
```

Do not set `disableHierarchicalLookup: true` unless you fully understand the impact — it prevents Metro from walking up the directory tree to find `node_modules`, which can break transitive dependencies.

## Common Mistakes

| Mistake | Effect | Fix |
|---|---|---|
| Not using `mergeConfig` in bare RN 0.72+ | Transform pipeline broken | Wrap with `mergeConfig(getDefaultConfig(__dirname), config)` |
| `extraNodeModules` without `watchFolders` | Hot reload doesn't work for linked packages | Add the same path to `watchFolders` |
| Hardcoded absolute paths | Config breaks on other machines | Use `path.resolve(__dirname, '...')` |
| Pinning `metro` in package.json for Expo | Version conflicts with Expo SDK | Remove from package.json, let Expo manage it |
| `sourceExts` overwrite instead of spread | Existing extensions dropped | Always spread: `[...defaultConfig.resolver.sourceExts, 'svg']` |

## Applying Changes

After editing `metro.config.js`, always restart Metro with cache cleared:
- Expo: `npx expo start --clear`
- Bare RN: `npx react-native start --reset-cache`

Changes to `metro.config.js` are not picked up by a running bundler.
