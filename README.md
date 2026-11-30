# Karumi Sense for Mac (beta)

**[Download the latest version](https://github.com/karumi-inc/karumi-sense-releases/releases/latest/download/Karumi-Sense-arm64.dmg)** · Requires macOS 14.2 or later on a Mac with Apple silicon.

## Install

1. Open **Karumi-Sense-arm64.dmg** and drag **Karumi Sense** onto **Applications**.
2. Open **Karumi Sense** from Applications. It runs in the menu bar and a floating window, not the Dock.
3. During the beta, macOS says it can't verify the developer the first time. Click **Done**, then go to **System Settings → Privacy & Security**, scroll to **Security** and click **Open Anyway**. You only do this once.
4. Sign in with your Karumi account.
5. Allow **Microphone** and **System Audio Recording** when macOS asks.

## Troubleshooting

- **Your side isn't transcribed:** System Settings → Privacy & Security → Microphone → turn on Karumi Sense.
- **The other side isn't heard:** System Settings → Privacy & Security → Screen & System Audio Recording → System Audio Recording Only → turn on Karumi Sense.
- Then quit and reopen Karumi Sense.

## Verify a download

Each release includes a `.sha256` file:

```
shasum -a 256 -c Karumi-Sense-arm64.dmg.sha256
```

This repository only hosts installers.
