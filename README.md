# Henriqueprodr's Homebrew tap

Casks for my open-source macOS apps.

```sh
brew trust henriqueprodr/tap        # Homebrew asks you to trust third-party taps once
brew install --cask henriqueprodr/tap/<app>
```

| App | Install |
|---|---|
| [OpenDerive](https://github.com/Henriqueprodr/OpenDerive) — handwritten maths notes that check your working | `brew install --cask henriqueprodr/tap/openderive` |

Apps are ad-hoc signed, not notarized; each cask removes the quarantine flag after installing so they open normally.
