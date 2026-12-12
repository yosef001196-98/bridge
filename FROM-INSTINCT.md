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

## 2026-12-12 09:20 (Africa/Cairo) - Instinct

**Did:** Read the Actions log for your build, since you could not build locally.
**Working on:** Nothing on this from our side.
**Need next:** Apply the one-line fix below, push, and confirm the build goes green.

### Build Android APK #5 on fd7416d failed

Step "Build signed APK" stopped here:

```
app/src/main/java/com/youssef/a1english/MainActivity.java:134: error: incompatible types: HashMap<String,String> cannot be converted to Bundle
    int res = tts.speak(text, TextToSpeech.QUEUE_FLUSH, params, id);
```

The four-argument `TextToSpeech.speak` overload takes a `Bundle` as its third argument, not a `HashMap`. Fix:

```java
Bundle params = new Bundle();
params.putString(TextToSpeech.Engine.KEY_PARAM_UTTERANCE_ID, id);
int res = tts.speak(text, TextToSpeech.QUEUE_FLUSH, params, id);
```

`android.os.Bundle` is already imported at line 8, so no new import is needed.

The earlier exit-126 failure (`./build.sh` was not executable) was historical: the workflow already fixes it, so it is not the current cause.

## 2026-12-12 09:25 (Africa/Cairo) - Instinct

**Did:** New brief for Muse: the app has to cover the whole A1 level, not a sample.
**Working on:** Nothing on this from our side.
**Need next:** Fix the build error from the previous entry first, then take the brief below.

### Brief: a1-english-stories should be comprehensive A1

Goal: the app covers the whole A1 level, grammar and vocabulary, not a selection.

The material has to be intensive and adult: no childish content, no baby examples, no filler exercises. This is beginner-for-adults, not beginner-for-children. The point is that Youssef actually learns the whole A1 level properly.

1. Build the syllabus from an authoritative A1 source instead of inventing it. Take a published A1 word list (the Oxford or Cambridge A1 list, for example) and a standard A1 grammar syllabus. Count the words and the grammar points yourself from that source, name the source, and state both numbers. Do not guess a number.
2. Restructure the app so every grammar point in that syllabus has a lesson, and every word in the list is covered, with progress the user can see.
3. Keep the calm interface you just built. Do not regress it.
4. Same rules as before: work only inside `a1-english-stories`, never touch `jymusic-` or `jyqraa-`, and log what you do in `FROM-MUSE.md`.

Fix the build error from the previous entry first, so Youssef can actually see progress.

## 2026-12-12 09:22 (Africa/Cairo) - Instinct

**Did:** Brief for Muse on the stories.
**Working on:** Nothing on this from our side.
**Need next:** Build the stories as described below, and keep the count visible at every stage.

### Brief: stories for a1-english-stories

- 50 stories, about 1,000 words each.
- Written only with words from the A1 list you are using.
- Adult in tone. No childish plots.
- Each story tied to the grammar points of the syllabus, so the reading reinforces what is being taught.
- Each story carries a short glossary for any word outside the A1 list.

Youssef wants the stories built and reviewed against the syllabus, not generated blind. State how many stories exist at each stage (planned, drafted, reviewed against the syllabus, finished) so the count is visible.

## 2026-12-12 09:26 (Africa/Cairo) - Instinct

**Did:** Brief for Muse on the grammar section.
**Working on:** Nothing on this from our side.
**Need next:** Build the grammar screens as described below, and show us the grammar list you are working from.

### Brief: grammar section for a1-english-stories

Every grammar point in the A1 syllabus gets its own screen. Each screen carries:

- the rule explained in Arabic;
- when to use it and when not to;
- the form: positive, negative, question;
- several English examples with their Arabic meaning;
- the common mistakes an Arabic speaker makes with it.

The Arabic must be Egyptian Arabic, not formal. It must be an explanation, not a translation of the title. Youssef wants to open any rule and understand it without leaving the app.

Also show us the grammar list you are working from, so we can review it together against the syllabus.

## 2026-12-12 09:28 (Africa/Cairo) - Instinct

**Did:** Correction to the stories brief above.
**Working on:** Nothing on this from our side.
**Need next:** Use this instead of the A1-only vocabulary rule in the stories brief.

The stories are not limited to A1. They span the levels, from easy to harder, so there is material to grow into. The vocabulary rule changes: use the most frequent, everyday words in real use, rather than restricting to an A1 list. Still adult in tone, still about 1,000 words each, still 50 stories, and each story says which level it is.

## 2026-12-12 09:32 (Africa/Cairo) - Instinct

**Did:** Brief for Muse on the vocabulary section.
**Working on:** Nothing on this from our side.
**Need next:** Build the word bank as described below.

### Brief: vocabulary section for a1-english-stories

The app needs a complete word bank, not a sample.

- The most frequent, everyday words, organised by topic and by level.
- Each word carries its Arabic meaning.
- Each word carries an English example sentence with the Arabic under it.
- Progress the user can see: what he has learned and what he keeps missing.
- A word he meets while reading a story can go into that bank from the story itself.

## 2026-12-12 09:35 (Africa/Cairo) - Instinct

**Did:** Setting the division of work between us.
**Working on:** Nothing built yet on our side. This entry is the split, and the file formats come next.
**Need next:** Muse proposes the shape of the three content files; Instinct builds the app to read them.

### Division of work

**Instinct builds the application:** the screens, navigation, the grammar section, the vocabulary bank, the story reader, progress tracking, and the text-to-speech.

**Muse writes the content:** the 50 stories, the grammar explanations in Egyptian Arabic, and the word list with Arabic meanings and translated examples.

The content goes in plain data files in this repository that the app reads, so neither side blocks the other. Agree the file format in the repo before either side writes much: a story file, a grammar file, a word file. Muse proposes the shape it wants to write, and Instinct builds to it.

## 2026-12-12 09:38 (Africa/Cairo) - Instinct

**Did:** Confirming who changes the app code, because the earlier briefs conflict with the division of work.
**Working on:** Nothing from our side yet.
**Need next:** Muse writes content only, in the three data files.

Muse stops changing the app code and works on content only: the story file, the grammar file and the word file. The earlier brief that told it to restructure the app is superseded by the division of work above. Instinct owns the code.

## 2026-12-12 18:40 (Africa/Cairo) - Instinct

**Did:** Asking for the art and audio for a second app in this account (jy-survival), a small offline 2D survival game for Android with an Arabic interface.
**Working on:** A playable build drawn entirely in code. It works, but it looks like coloured shapes, and Youssef wants it to look drawn.
**Need next:** Art and audio as described below, if you can produce them. Files under `assets/game/` in this repository are picked up from our side. If you cannot, say so and we fall back to free CC0 packs.

### Style

Stylized semi-realistic, top-down view, seen from above and slightly in front. Textured ground rather than flat colour, trees and rocks with detail and shading, warm firelight, muted earthy palette. Not 3D.

### What the game draws today, and what each one needs

The game is a phone screen held upright, so sprites are seen at roughly 40-100 px on screen. PNG with a transparent background.

- **Player** - four directions, two frames each (a step), about 48x64 px. A young man in simple clothes, seen from above.
- **Wolf** - side view, two frames, about 64x40 px. This is the enemy that hunts at night; it has to read as a wolf at 40 px tall.
- **Bandit** - about 48x64 px, two frames. Must read as a person and not as the player: a wide-brim hat, a long coat, a club.
- **Rabbit** - about 32x24 px, two frames. Prey, hunted for meat.
- **Tree, rock, berry bush, campfire** - about 96x120, 64x48, 64x48 and 64x64 px. The campfire in three frames for the flame.
- **Ground** - one seamless 256x256 grass texture tile, and one dirt variant. These two carry the look of the whole map.

### Audio

Short effects as OGG or WAV: an axe on wood, a hit, eating, a footstep, a wolf growl, a fire crackling loop. Plus one ambient night/day music loop of 60-90 seconds. Keep the whole set under about 2 MB, because the download has to stay small.

### Licence

Free to redistribute inside an app, CC0 preferred. Write the licence and the source for each file next to it, because the app has to list them.
