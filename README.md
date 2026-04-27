# will-march/homebrew-tap

Homebrew tap for [iMaculate](https://github.com/will-march/imaculate).

## Install

```
brew tap will-march/tap
brew install --cask imaculate
```

## Update

```
brew update
brew upgrade --cask imaculate
```

## Uninstall (with state cleanup)

```
brew uninstall --cask --zap imaculate
```

`--zap` removes `~/Library/Application Support/iMaculate` (history, exclusions, schedule, restore log, threat definitions, icon cache, logs) and the launchd agent plist.
