---
title: Rocket Native
tagline: A small native Mac client for Rocket.Chat
summary: An experimental native Mac client for Rocket.Chat, built on its own zero-dependency Swift SDK.
description: Rocket Native is an experimental native macOS client for Rocket.Chat, written in SwiftUI on top of a zero-dependency Swift SDK. The app bundle is about 3 MB.
year: 2026
status: Experiment
platform: macOS
stack: [Swift, SwiftUI, SQLite]
links:
  - label: Source on GitHub
    url: https://github.com/scuciatto/rocket-native
order: 2
---

Rocket Native is an experiment in building a Rocket.Chat client for the Mac with a small footprint. The app bundle is about 3 MB and uses about 95 MB of memory at launch. It's a personal project, not an official Rocket.Chat app.

It has two parts. **RocketChatSDK** is a Swift package with zero third-party dependencies. **RocketNative** is the SwiftUI app built on top of it.

## REST for requests, a stream for realtime

Every request and action goes through Rocket.Chat's REST API. Rocket.Chat is retiring its DDP methods in favor of REST, so the SDK never calls them. The DDP streamer isn't deprecated, and it still carries the realtime parts over a WebSocket: new messages, typing indicators, and presence.

The source of truth is delta-sync polling, with the server's `_updatedAt` timestamps as high-water marks. That has a useful side effect. A poll after the Mac wakes up, or after the network drops, is also the recovery path, so there's no separate reconnect logic. The poller respects Rocket.Chat's rate-limit headers and backs off on 429s. While the WebSocket is healthy, polling slows down and acts as a safety net. If the socket goes away, the app falls back to plain polling.

Rooms, messages, and sync marks persist in SQLite through the system's libsqlite3, so there are still no third-party dependencies. A cold launch shows cached history right away, and the first sync is a delta instead of a full download.

## What works

- Login with two-factor authentication (TOTP or an emailed code), with sessions restored from the Keychain.
- A live sidebar with unread and mention badges.
- Markdown, standard and custom emoji, and reactions.
- Attachments, including drag-and-drop uploads.
- Threads, search inside a room with ⌘F, and a ⌘K switcher for jumping to channels or starting a DM.
- Typing indicators, and presence dots for DMs.
- Messages appear the moment you send them and get a retry marker if they fail.

It's been tested live against Rocket.Chat 7.0 and 8.6.0. It also builds without Xcode: `make run-app` assembles the app bundle and launches it.
