# YT-relay: download and install

**[Download the latest version](https://github.com/Janesh-e/yt-relay-releases/releases/latest)**. Under **Assets**, pick the file for your computer:

| Computer | File |
| --- | --- |
| Windows 10 / 11 | `YT-relay-Setup-<version>.exe` |
| Mac (Intel or Apple Silicon) | `YT-relay-<version>-mac.dmg` |

This is a test version. It works until **20 December 2026**.

## Windows

1. Run `YT-relay-Setup-<version>.exe`.
2. Windows may show **"Windows protected your PC"** because the test build has no paid code-signing certificate. Click **More info**, then **Run anyway**.
3. Follow the installer. YT-relay opens when it finishes and adds a desktop shortcut.

**Updates:** YT-relay checks for new versions by itself, downloads them in the background and asks you to restart. Nothing else to do.

## Mac

1. Open `YT-relay-<version>-mac.dmg` and drag **YT-relay** onto **Applications**.
2. Open YT-relay from Applications. macOS says it **"cannot verify"** the app, because the test build is not registered with Apple. Click **Done** (not Move to Trash).
3. Open **System Settings → Privacy & Security**, scroll down to the line about YT-relay and click **Open Anyway**. Enter your password, then click **Open Anyway** again.
   You only do this once.

If macOS instead says the app **"is damaged and can't be opened"**, open **Terminal** and run this, then open YT-relay again:

```
xattr -dr com.apple.quarantine /Applications/YT-relay.app
```

**Updates:** when a new version is out, YT-relay tells you and opens the download. Quit YT-relay, open the new `.dmg` and drag YT-relay into Applications, choosing **Replace**. Your channels and settings are kept.

## First run

YT-relay shows a setup guide that connects it to your own Google Cloud project (about 10 minutes, once), then you connect each YouTube channel.
