# vaiarla/homebrew-tap

Homebrew tap for [3D Viewainius](https://github.com/vaiarla/3d-viewainius), a macOS app that shows the 3D model Claude Code is editing, live.

```sh
brew install --cask vaiarla/tap/3d-viewainius
```

Needs a Mac with Apple Silicon and macOS 13 or later. The app is not notarized by Apple yet: if macOS blocks the first launch, open System Settings › Privacy & Security and click **Open Anyway**.

The cask is updated by the app's release script (`mac/release.sh` in the app's repository) with each release.
