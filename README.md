# LastClipboard Homebrew tap

Install [LastClipboard](https://lastclipboard.github.io/lastclipboard/), a free clipboard history app for Mac:

```bash
brew tap lastclipboard/tap
brew trust --cask lastclipboard/tap/lastclipboard
brew install --cask lastclipboard/tap/lastclipboard
```

The `brew trust` line is needed on newer Homebrew versions, which do not load casks from
third-party taps until you trust them. On older versions, skip it.

LastClipboard is not signed with a paid Apple certificate. On first launch, open
System Settings → Privacy & Security and click **Open Anyway**.

Made by [Amrita Chandra Das](https://amrita.bd) at [VideoCutStudio](https://videocutstudio.com).
