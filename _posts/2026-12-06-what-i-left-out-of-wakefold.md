---
title: What I left out of Wakefold 0.1
description: Wakefold records meetings and writes notes entirely on your Mac. Version 0.1 is defined as much by what it leaves out as by what it does.
image: /assets/img/projects/wakefold/og.jpg
---

Since October I've been building [Wakefold](/projects/wakefold/), a Mac app that records a meeting, transcribes it, and writes structured notes. Everything runs on your Mac. I'm now getting version 0.1 ready for the Mac App Store.

Its architecture document has a short list of things 0.1 deliberately doesn't do. That list shaped the app as much as the feature list did, so here it is, with the reasons.

## Your meetings stay on your Mac

Transcription runs on [WhisperKit](https://github.com/argmaxinc/WhisperKit) with a quantized Whisper large-v3 turbo model. Notes come from Apple's Foundation Models framework, which runs the on-device model behind Apple Intelligence. The only network request is a one-time download of the speech model, about 600 MB. There are no accounts, no analytics, and no remote logging.

The cost is model size. A small on-device model writes the notes, so the transcript stays the faithful record, and the app tells you to check the notes against it before relying on them.

## Transcription waits until you press Stop

Live transcription means buffering audio, reconciling partial results, more UI state, and more performance work. None of that was needed to find out whether the app is useful, so Wakefold transcribes after the recording ends.

On a 2024 MacBook Pro with an M4 Pro, a 100-minute recording took about seven minutes to transcribe. Notes for a 30-minute meeting took about a minute.

## You and Others, not speaker names

The transcript labels each line **You** (your microphone) or **Others** (everything your Mac played). That's a split by audio source. It isn't speaker diarization, and the app never presents it as such.

Calendar context fills part of the gap. When a recording starts from a one-on-one in Apple Calendar, the notes can attribute the other side's statements and commitments to that person, as long as the transcript supports it. In group meetings, names come only from what people say in the transcript.

## You press Record

Wakefold shows today's meetings and can open the Zoom, Google Meet, Teams, Webex, or FaceTime link for you. It still never starts or stops a recording on its own. You start it, and you stop it.

## Long meetings without RAG

Long transcripts don't fit in the on-device model's context window. Instead of embeddings and a vector database, Wakefold uses plain hierarchical summarization: split the transcript between segments, summarize each chunk, then combine. Decisions, action items, and open questions merge in code. Only the summaries go back through the model.

## What did make it in

A lot of what made it into 0.1 is about not losing work. Each processing stage saves before the next one starts. If notes fail, you keep the transcript. If transcription fails, you keep the audio. A retry repeats only the failed stage, and work interrupted by a crash or a force quit can be retried on the next launch.

Version 0.1 needs a Mac with Apple silicon, macOS 26 or later, and Apple Intelligence for the notes. I'll link to it from the [project page](/projects/wakefold/) once it's on the App Store.
