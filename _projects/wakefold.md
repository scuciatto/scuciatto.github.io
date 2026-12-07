---
title: Wakefold
tagline: Meeting notes on your Mac
summary: A Mac app that records meetings, transcribes them, and writes structured notes without sending anything off your Mac.
description: Wakefold records your microphone and Mac audio, transcribes the conversation with WhisperKit, and writes structured notes with Apple's on-device model. Nothing leaves your Mac.
year: 2026
status: In development
status_detail: Version 0.1, being prepared for the Mac App Store
platform: Macs with Apple silicon, macOS 26 or later
stack: [Swift, SwiftUI, SwiftData, Core Audio, WhisperKit, Foundation Models]
icon: /assets/img/projects/wakefold/icon.png
image: /assets/img/projects/wakefold/og.jpg
order: 1
---

*The conversation moves on. What matters stays.*

Wakefold records a conversation, both your microphone and whatever your Mac is playing. Then it transcribes the recording with WhisperKit and writes structured notes with Apple's on-device language model. Normal processing never leaves your Mac. The only network request is a one-time download of the speech model.

{% include figure.html src="/assets/img/projects/wakefold/notes.png" alt="Wakefold's Notes view for a meeting called Launch planning, with the invited participants, a summary, topics, decisions, action items with owners, and an open question." caption="The Notes view. Meeting content in these screenshots is illustrative." width=1480 height=1060 %}

## What you get

Press Stop and Wakefold processes the recording in the background. The notes have a summary, the discussion grouped into topics, decisions with the reasoning people gave, and action items with owners, deadlines, and dependencies. Open questions get their own section. When a meeting covers dates, a schedule topic keeps milestones and follow-up meetings together.

The transcript gives every line a timestamp and a source: **You** for your microphone, **Others** for everything your Mac played. That's a split by audio source, not speaker diarization, and Wakefold doesn't pretend otherwise.

{% include figure.html src="/assets/img/projects/wakefold/transcript.png" alt="Wakefold's transcript view: timestamped lines, each labeled You or Others, from a short conversation about a customer pilot." caption="The transcript, labeled by audio source." width=1400 height=478 %}

Connect Apple Calendar and today's meetings appear in the main window and the menu bar. **Join & Record** starts capturing, then opens the Zoom, Google Meet, Microsoft Teams, Webex, or FaceTime link. The meeting title and invitees are saved with the recording. For a one-on-one, the other person's name helps the notes attribute statements and tasks. You still start and stop every recording yourself.

A few smaller things:

- Start and stop recordings from the menu bar, with a live waveform while you record.
- Edit the instructions used to write notes and to combine summaries of long recordings.
- Copy notes or transcripts as Markdown and rich text, or send them through the macOS share menu.
- Turn on an optional local MCP server so AI clients on the same Mac can start recordings and read transcripts and notes. It's off by default and requires a token.

{% include figure.html src="/assets/img/projects/wakefold/recording.png" alt="The recording screen: a red waveform, the title Launch planning, an elapsed time of 7:43, and a Stop button." caption="Recording in progress." width=310 height=361 %}

## Private by default

Audio, transcripts, and notes live in the app's sandbox on your Mac. Apple's on-device model writes the notes, so transcripts never go to a server. There are no accounts, no analytics, and no remote logging. The speech model, about 600 MB, downloads once from Hugging Face on first use. After that, transcription works offline.

## Why "Wakefold"

A ship leaves a wake behind as it moves through water. The vessel may already be gone, but its path stays visible for a while, and you can still reconstruct its course from it.

Conversations work in much the same way. They move quickly, change direction, and eventually end. What matters afterward is the trace they leave behind: decisions, ideas, context, open questions, and next steps. Wakefold is a place where that wake is kept.

The name is also about navigation. An agenda describes where a conversation was supposed to go. Its wake shows where it actually went, and that route is usually the one worth remembering.

## How it's built

Wakefold is written in Swift 6 with strict concurrency, using SwiftUI and SwiftData. Almost everything else comes from Apple's frameworks.

**Capture.** System audio comes from a Core Audio process tap, so Wakefold never starts a screen-sharing stream and never asks for screen recording permission. Microphone and system audio go to separate files.

**Speech gate.** Whisper tends to invent text when it hears silence, like a stray "Obrigado." or a subtitle credit. Before transcribing, Wakefold measures loudness in 30 ms frames and, for system audio, asks Apple's built-in sound classifier whether it's hearing speech. Only those ranges reach the model. A recording with no speech never loads it.

**Transcription.** WhisperKit runs a quantized Whisper large-v3 turbo model on the Mac. Each source gets its own language detection, so a call where each side speaks a different language works. Word timings merge the two sources in order, and echoes of the call are removed from your microphone track.

**Notes.** Apple's Foundation Models framework fills in the notes with guided generation, so there's no free-form text to parse. Long transcripts are split between segments, summarized chunk by chunk, and combined. Lists like decisions and action items merge in code. Only the summaries go back through the model.

**Recovery.** Each stage saves before the next one starts. If notes fail, the transcript stays. If transcription fails, the audio stays. A retry repeats only the stage that failed.

On a 2024 MacBook Pro with an M4 Pro, a 100-minute recording took about seven minutes to transcribe, and notes for a 30-minute meeting took about a minute. More than 200 tests written with Swift Testing cover the pipeline, persistence, and recovery, with fakes standing in for capture, transcription, and the language model.

## Status

I'm preparing version 0.1 for the Mac App Store. It needs a Mac with Apple silicon and macOS 26 or later. Notes also need Apple Intelligence; recording and transcription work without it.

I wrote about the scope decisions behind it in [What I left out of Wakefold 0.1](/blog/what-i-left-out-of-wakefold/).
