# Tripod

Tripod is a Mac app that shows and controls iOS Simulators, Android emulators, iPhones and Android phones in one window, and lets coding agents drive them through MCP and a CLI.

This repository holds the docs and the issue tracker for the beta. The app itself is not open source.

## Get the beta

The beta is a signed, notarized DMG. Open it, drag Tripod into Applications and open it. It updates itself from then on.

You need:

- A Mac with Apple silicon on macOS 26.4 or later.
- Xcode, for iOS simulators.
- The Android SDK in `~/Library/Android/sdk`, for Android emulators.

Real phones need no SDK. See [Getting started](docs/getting-started.md).

## Docs

- [Getting started](docs/getting-started.md)
- [Devices](docs/devices.md): simulators, emulators, iPhone and Android phones
- [Agents](docs/agents.md): MCP and CLI setup for coding agents
- [Panes and tools](docs/panes-and-tools.md)
- [Mobile web](docs/mobile-web.md)
- [Lean pair](docs/lean-pair.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Feedback and privacy](docs/feedback-and-privacy.md)
- [Changelog](docs/changelog.md)

## Report a bug

Open an [issue](../../issues/new/choose). The fastest fix comes with a report: in Tripod choose **Help > Send Feedback**, save the zip and attach it. You see everything in it before it is saved, and nothing leaves your Mac unless you send it.

## Privacy

No account, no analytics, no cloud. Screens, OCR and logs stay on your Mac. Whatever an agent reads from a device goes to the model provider you connected the agent to.
