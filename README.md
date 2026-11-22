# QPushBulletDesktop

A Qt desktop app for Pushbullet on Linux. Read phone notifications, browse SMS across your devices, and send notes, links, and texts.

[Download for Linux](https://github.com/Shin-Aska/QPushBulletDesktop/releases/latest) · [Screenshots](#screenshots) · [Changelog](CHANGELOG.md)

![pbdesk Summary showing follow-ups, conversation highlights, and recent notifications](docs/screenshots/summary.png)

The optional **Summary** view collects recent notifications and texts. Use presets to pick the time window, devices, and conversations, then search or pin saved summaries in **History**.

## Install on Linux

Download the AppImage and matching `SHA256SUMS` file into a writable folder. For 1.0.0, verify the download before launching it.

```bash
sha256sum --check --ignore-missing pbdesk-1.0.0-SHA256SUMS &&
  chmod +x pbdesk-1.0.0-x86_64.AppImage &&
  ./pbdesk-1.0.0-x86_64.AppImage
```

The AppImage bundles Python, Qt, and SQLCipher. The tested setup is Kubuntu 26.04 with KDE Plasma 6, Wayland, and KWallet.

The database lives next to the AppImage by default. To upgrade, replace the AppImage in the same folder and keep your private state directory and KWallet entries. [AppImage guide](docs/appimage.md)

## Setup

1. On first launch, follow **Protect your local history** to set up encryption with KWallet. Keep any recovery key separate from the database. [Encrypted history and recovery](docs/encrypted-history.md)
2. Add a Pushbullet access token in **Settings → Account**.
3. On Android, sign in to Pushbullet with the same account and grant the SMS and notification permissions you want to use. Check your phones in **Settings → Devices**.

For summaries and editable SMS reply drafts, add your OpenAI API key in **Settings → AI**. Automatic summaries send eligible cached text to OpenAI. Reply drafts use the conversation messages you select. [Privacy policy](PRIVACY.md)

## Screenshots

All screenshots use fictional data.

### Notifications

Search pushes and mirrored phone notifications, or filter by source device.

![Notifications inbox with a calendar reminder selected](docs/screenshots/notifications-inbox.png)

### SMS

**All devices** shows conversations with their phone labels. Review the destination and content before approving a note, link, or SMS for sending.

![All devices SMS view showing two phones, a selected conversation, and the reply composer](docs/screenshots/sms-all-devices.png)

## Documentation

- [Capabilities](docs/capabilities.md) · [Configuration](docs/configuration.md) · [Architecture](docs/architecture.md)
- [AppImage CI builds](https://github.com/Shin-Aska/QPushBulletDesktop/actions/workflows/appimage.yml) · [Release notes](docs/release-notes-1.0.0.md) · [Release plan](docs/release-plan.md)

## License

pbdesk is an independent Pushbullet client. Release assets include third-party notices and corresponding source for the bundled libraries. [GPL-3.0-only license](LICENSE) · [Rebuild and library replacement](packaging/REBUILDING.md)
