# Kick Monitor

A Chrome extension that automates chat engagement on [Kick.com](https://kick.com). Monitor multiple streamers, auto-open tabs when they go live, and participate in chat with parrot mode, W-spam detection, random emotes, and canned phrases.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f9b9bd57-b986-45e6-ae68-ffdbbdb8325f" alt="image">
</p>

---

## Features

### 📺 Streamer Monitoring
Register usernames and the extension automatically checks their live status every minute. Monitor multiple streamers simultaneously and see online/offline status in real time from the popup.

### 🔴 Auto-open tabs when going live
When a monitored streamer goes live, a new tab is automatically opened in the background. The tab only opens once per stream start — not repeatedly while they're live.

### 🔁 Re-open closed tabs
If you manually close a live streamer's tab, it will automatically reopen within a minute. Useful for streams you want to passively monitor.

### 🦜 Parrot Mode
Randomly repeats chat messages with a 15% probability, with a 15–35 second cooldown between posts. Pulls from a rolling pool of recent clean messages and filters out bot messages, commands (`!` / `$`), W-spam, and UI artifacts.

### 🏆 W-Spam Detection
Detects W-spam trends in chat. If 5 or more "W" messages are posted within 4 seconds, the extension automatically joins in. The length of the W sent matches the chat average. 3-second cooldown to prevent spam.

### 🎭 Random Global Emote
Sends a random Kick global emote every 2–5 minutes. Fetches the emote list from the Kick API on startup and falls back to a built-in list if the fetch fails.

### 💬 Canned Phrases
Registers custom phrases and automatically sends one at random every 2–5 minutes. Disabled by default — add phrases first, then enable.

---

## Installation

This extension is not published on the Chrome Web Store. Install it manually as an unpacked extension:

1. Download or clone this repository
2. Open `chrome://extensions` in Chrome
3. Enable **Developer mode** in the top-right
4. Click **Load unpacked** and select the extension folder
5. The Kick Monitor icon will appear in your toolbar

---

## Usage

1. Click the extension icon to open the popup
2. In the **Streamers** tab, add the usernames you want to monitor
3. In the **Settings** tab, toggle features on or off
4. Open any Kick channel page — chat automation activates automatically

The random emote and canned phrase timers automatically stop when a streamer goes offline and restart when they come back live.

---

## Settings Reference

| Setting | Default | Description |
|---|---|---|
| 🔴 Auto-open tabs when going live | ✅ On | Opens a tab when a monitored streamer goes live |
| 🔁 Re-open closed tabs | ✅ On | Re-opens a live streamer's tab if you close it |
| 🦜 Parrot Mode | ✅ On | Randomly repeats chat messages (15% chance, with cooldown) |
| 🏆 W-Spam Detection | ✅ On | Automatically joins W-spam trends in chat |
| 🎭 Random Global Emote | ✅ On | Sends a random emote every 2–5 minutes |
| 💬 Canned Phrases | ❌ Off | Sends a random saved phrase every 2–5 minutes |

Settings are saved to Chrome local storage and persist across sessions.

---

## Required Permissions

| Permission | Purpose |
|---|---|
| `storage` | Save streamer list and settings |
| `tabs` | Open and manage tabs for monitored streams |
| `alarms` | Poll streamer status every minute in the background |
| `scripting` | Inject content scripts into Kick pages |
| `https://kick.com/*` | Read chat and send messages on Kick pages |

---

## Notes

- The extension only works on `kick.com` pages
- Chat automation only runs while a streamer is online — all timers stop when they go offline
- Parrot mode waits until at least 15 messages have been pooled after page load before posting
- No chat data is stored externally or transmitted outside the extension
