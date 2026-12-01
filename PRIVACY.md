# Privacy Policy — HomeLab Manager

*Last updated: November 30, 2026*

**HomeLab Manager** is a companion app for self-hosted HomeLab Manager servers ([alvesd/homelab on Docker Hub](https://hub.docker.com/r/alvesd/homelab)).

## Data Not Collected

The developer **does not collect, store, track, sell, or share** any personal data, usage analytics, crash telemetry, location history, or advertising identifiers from HomeLab Manager on Android, Wear OS, iOS, iPadOS, or watchOS.

## User-Configured Self-Hosted Connections

- **Self-Hosted Server Access:** The app connects directly over HTTPS (or your local network) to the self-hosted HomeLab Manager server URL that you configure, including any optional Cloudflare Access tunnel you operate.
- **Optional Push Notifications:** If you enable push notifications, your device registers a push token (via Firebase Cloud Messaging / Apple Push Notification service / Expo Push Service) with your own self-hosted server solely to deliver alerts you configure.

## On-Device Storage

Server URLs, session tokens, biometric lock preferences, and any optional Cloudflare Access credentials you enter are stored **only on your own devices** (using Android Keystore, iOS Keychain, and encrypted companion watch storage). They are never transmitted to the developer or any third party for tracking or advertising.

## Changes & Support

If you have questions or need support, please open an issue at:
https://github.com/alvesd/homelab-assets/issues
