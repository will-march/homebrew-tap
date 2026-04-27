# will-march/homebrew-tap

Homebrew tap for [Sweep](https://github.com/will-march/sweep).

## Install

```
brew tap will-march/tap
brew install --cask sweep
```

## Update

```
brew update
brew upgrade --cask sweep
```

## Uninstall (with state cleanup)

```
brew uninstall --cask --zap sweep
```

`--zap` removes `~/Library/Application Support/Sweep` (history, exclusions, schedule, restore log, threat definitions, icon cache, logs) and the launchd agent plist.
