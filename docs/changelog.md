# Changelog

What is in each Tripod build, and what is known to be rough.

## 26.12.1 beta

Versions are now the year, month and release, with the channel after them.

- One row per Android phone. USB, wireless debugging and Device Companion show as badges on that row, and pulling the cable moves a running session to Device Companion.
- Device Companion: the pairing code is confirmed on the Mac and on the phone.
- Send an Android phone's or emulator's HTTP traffic through Packet Proxy, with the phone's own setting restored afterwards.
- App Data shows folder sizes, a read-only database view, and Save state and Compare. Agents can read app storage; writing to it waits for you.
- Recordings can show taps and swipes. Bug reports can include tap locations, off by default.
- Inputs right after a screen change no longer wait up to 1.5 s, and agent replies are about half the size.
- Text reading keeps working when the Neural Engine is busy.

Rough: real phones were not retested for this build.

## Beta 2 (0.1.0-beta.2)

Arrives through Check for Updates on Beta 1.

- Always Allow Agents on This Phone, per phone and off until you turn it on.
- `tripod test` runs YAML test files, runs workers in parallel, and with `--launch` starts every test on the app's first screen.
- Text reading on a live iPhone no longer fails on some frames.
- The agent pill matches the action bar.

Rough: the iPhone over Wi-Fi checks, a fresh install and the one-hour soak are still open.

## Beta 1 (0.1.0-beta.1)

Updates itself from here on. Install it by hand once over an alpha.

- Phones without Developer Mode: an iPhone through iPhone Mirroring, and Android through a companion app.
- Face ID, Touch ID and fingerprint on simulators and emulators, saved passwords, PINs and one-time codes typed only into apps you allow, and a saved passcode for a wired iPhone's lock screen.
- Permission prompts on real phones, off until you turn it on per device.
- Tests: plain-language steps that are saved after the first run and fixed when the app changes, `tripod test` across several devices with a report, and a GitHub Action for pull requests.
- Mac apps as a device, an action log, and CPU and memory per app.
- An iPhone reconnects over Wi-Fi when its cable comes out; emulators stop cleanly and keep their settings.
- Reports hide every device name and ID.

Rough: none of the new phone features has run on a real phone yet, and the fresh-install and one-hour soak checks are still open.

## Alpha 1

The first public build.

### In this build

- One window for iOS Simulators, Apple Watch simulators, Android emulators, iPhones and Android phones.
- **iOS + Android Lean pair.** One action starts an iPhone simulator and an Android emulator in Lean, side by side, with a memory and CPU readout and one Stop that restores what Lean changed.
- **Inspect mode** on the mirror: outline, pin, copy a selector, and measure gaps.
- Mirror input: mouse wheel scroll, trackpad pinch, Option-drag for two fingers, and Simulator-style Device menu keys with Shake, Android Back and rotation.
- Device windows that take the device's shape on a spring when it turns.
- Performance group with Live and Tune tabs, and a Build tab that keeps several project folders and runs Gradle projects on Android.
- Reconnect after a dropped stream or a Mac wake, and a visible takeover state when another tool drives a simulator's input.
- **Send Feedback** saves a redacted zip that you send yourself.
- Agents: the MCP server, the CLI, a `device_pair_*` tool set, and five skills installed for Claude Code, Codex and Cursor.
- Mobile web through the device's own browser. See [Mobile web](mobile-web.md).

### Known rough edges

- Apple Watch simulators support the screen, touch, crown and side button. Other tools on a watch are open.
- iPhone over Wi-Fi is the least tested route. Cable-free video and reconnect still need more testing.
- The pair's Lean selection targets iOS 27.2 simulators.
- A dedicated mobile web tool, a DOM inspector and page-level network capture do not exist yet.
- There are no published speed numbers. Each response carries its own timing, and we will publish what we measure, with the method.
- Several features are covered by device-free tests and have not yet been checked on every kind of device.
