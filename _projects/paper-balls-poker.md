---
title: Paper Balls Poker
tagline: Planning poker for agile teams, no sign-up needed
summary: A real-time planning poker app. Create a session, share the link, and estimate together.
description: Paper Balls Poker is a real-time planning poker web app for agile teams. There are no accounts. Create a session, share the link, and vote.
year: 2025
platform: Any modern browser, including phones
stack: [Node.js, Express, Socket.IO]
links:
  - label: Source on GitHub
    url: https://github.com/scuciatto/paperballspoker
order: 3
---

Paper Balls Poker is a planning poker app for agile teams. Nobody needs an account. Create a session, share the link, and everyone joins with just a name.

Votes and participants update live over WebSockets. The deck is the usual Fibonacci set from 0 to 21, plus **?** for "no idea" and **☕** for "I need a break." Votes stay hidden until someone reveals them, and a reset starts the next round.

Sessions disappear when the last person disconnects, so there's nothing to clean up, and several teams can run sessions at the same time.

It's a small Node.js app: Express and Socket.IO on the server, and plain HTML, CSS, and JavaScript in the browser. To run it locally:

```sh
git clone https://github.com/scuciatto/paperballspoker.git
cd paperballspoker
npm install
npm start
```

Then open `http://localhost:3000`.
