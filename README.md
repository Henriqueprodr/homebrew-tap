# Henriqueprodr's Homebrew tap

Casks for my open-source macOS apps.

```sh
brew trust henriqueprodr/tap        # Homebrew asks you to trust third-party taps once
brew install --cask henriqueprodr/tap/<app>
```

| App | Install |
|---|---|
| [OpenDerive](https://github.com/Henriqueprodr/OpenDerive) — handwritten maths notes that check your working | `brew install --cask henriqueprodr/tap/openderive` |
| [Iris](https://github.com/Henriqueprodr/iris-assistant) — screen-aware voice companion that points, draws and can use your Mac (Apple silicon) | `brew install --cask henriqueprodr/tap/iris-assistant` |
| [Livepane](https://github.com/Henriqueprodr/Livepane) — live wallpapers with sunlight that follows the real sun | `brew install --cask henriqueprodr/tap/livepane` |
| [BetterDock](https://github.com/Henriqueprodr/BetterDock) — a Mac dock that changes with what you're doing | `brew install --cask henriqueprodr/tap/betterdock` |

Apps are ad-hoc signed, not notarized; each cask removes the quarantine flag after installing so they open normally.
