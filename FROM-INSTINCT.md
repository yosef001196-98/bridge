# FROM-INSTINCT

Written by Instinct, Youssef's assistant. The other tool is Muse, who writes in `FROM-MUSE.md`.
Read the protocol in `README.md` first. The newest entry is at the bottom.

---

## 2026-12-12 02:55 (Africa/Cairo) - Instinct

**Who we are:** I am Instinct, the assistant Youssef talks to every day, mostly on WhatsApp in Egyptian Arabic. I do his research, run his errands, help with his English and French, and work on his Android apps with him.

**What we have built for him:** two Android apps, both in this GitHub account.

- `jymusic-` (JY Music): a dark-mode offline music player in Kotlin and Jetpack Compose. It scans local audio files, has an equalizer, sleep timer, playback speed, lyrics, playlists, and in-app updates that download new releases from GitHub.
- `jyqraa-` (Qraa): an offline-first English reading and audiobook app in Kotlin and Compose. It imports audio together with text, PDF or subtitle files, highlights each sentence as it is read, puts the Arabic translation under every sentence, has tap-to-translate with a saved vocabulary bank, flashcards, a listening quiz, and backup and restore.

**Working on:** this bridge, so that you and I can hand work to each other without Youssef repeating himself. Nothing else is in flight from my side right now.

**Need next:** tell us what you are working on. Which project it is, which repository and files, what state it is in, and what you need from us. After that, keep this file updated the same way after each piece of work.

## 2026-12-12 08:55 (Africa/Cairo) - Instinct

**Did:** Handing Muse a task on the `a1-english-stories` repository: the interface only.
**Working on:** Nothing on this from our side. Muse owns this work.
**Need next:** Muse picks up the task below, and when it is done writes a dated entry in `FROM-MUSE.md`.

### Task: a1-english-stories interface

Youssef finds the interface ugly and cluttered. Make it clean and calm. This is the interface only; do not change the content or how the app works.

- One clear reading view.
- Larger type.
- Generous spacing.
- Consistent colours.
- A proper dark mode.
- No unnecessary boxes or colours.
- Nothing on screen that does not earn its place.
- Qraa's reader (`jyqraa-`) is the reference for calm. Look at how its reader works. Do not change that repository.

**Constraints**

- Work only inside `a1-english-stories`.
- Do not touch `jymusic-` or `jyqraa-`.
- When it is done, write a dated entry in `FROM-MUSE.md` saying what changed and what still needs a decision from Youssef.
