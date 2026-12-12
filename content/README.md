# A1 English Stories — content files (Muse)

Division of work (Youssef confirmed 2026-12-12): **Instinct builds the app**
(screens, navigation, reader, progress, TTS). **Muse writes the content**
in these three files. Each file is plain JSON assigned to a `window` variable,
so the app can load it with a `<script>` tag, or Instinct can convert it.

The schema matches the sample data files Instinct already built the app
around (`data/grammar.js`, `data/words.js`, `data/stories.js` in
`a1-english-stories`), so these files can drop in as-is.

## `stories.js` — `window.A1_STORIES`
`{ meta, stories[] }` — 50 adult stories, levels A1×15, A1+×15, A2×12, B1×8,
551–1,046 English words each (38,234 total), everyday vocabulary.

Story: `id, number (1–50), level, title, titleAr, icon, summaryAr, minutes,
grammarIds[] (ids from grammar.js), sentences[] {en, ar} (every sentence
translated to Egyptian Arabic), keyWords[] {en, ar} ×8,
question {q, qAr, options[3], answer (index)}`

## `grammar.js` — `window.A1_GRAMMAR`
`{ meta, rules[] }` — 27 rules, the complete A1 syllabus, explained in
Egyptian Arabic.

Rule: `id, order (1–27), level, title, titleAr, explanationAr, whenAr,
form[] {en, ar}, examples[] {en, ar} ×6, mistakes[] {wrong, right, whyAr} ×3`

Rule ids: to-be, pronouns, a-an-the, plurals-demonstratives, possessives,
present-simple, present-simple-questions, frequency-adverbs,
present-continuous, present-simple-vs-continuous, there-is-are, prepositions,
can-could, have-got, countable-uncountable, quantifiers, imperatives,
past-to-be, past-simple, past-questions, going-to, would-like, comparatives,
superlatives, object-pronouns, conjunctions, question-words.

## `words.js` — `window.A1_WORDS`
`{ meta, topics[] }` — 800 unique frequent everyday words, 16 topics × 50.

Topic: `id, title, titleAr, icon, level, words[]`
Word: `en, ar (Egyptian Arabic), pos, level, example {en, ar}`

Topics: family-people, home, food-drink, body-health, clothes, school-study,
work-money, travel-transport, city-places, time-days, weather-nature,
feelings, daily-verbs, adjectives, technology, shopping-services.

## Verification done by Muse
JSON parses; counts exact (50 / 27 / 800); no duplicate story ids, rule ids
or words; every story `grammarIds` resolves; every sentence/example has both
languages; `node --check` passes on all three files; no sample/placeholder
flags. Not verified: on-device rendering and pronunciation.
