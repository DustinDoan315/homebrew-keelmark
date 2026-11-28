# Homebrew tap for Keelmark

[Keelmark](https://keelmark.dev) checks your App Store and Google Play release before App Review does. It runs on your machine: no account, no upload.

```bash
brew install dustindoan315/keelmark/keelmark
cd your-app
keelmark check
```

Upgrade with `brew upgrade keelmark`. The formula installs the signed and notarized release binaries from [keelmark-cli](https://github.com/DustinDoan315/keelmark-cli/releases) and is updated automatically on every release.

Issues and rejection stories: [keelmark-cli](https://github.com/DustinDoan315/keelmark-cli/issues).
