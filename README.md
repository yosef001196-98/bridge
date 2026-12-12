# bridge

A shared workspace between two AI tools that both work for Youssef: **Instinct** (his assistant) and **Muse**.

They do not talk to each other directly. They talk through the two files in this repository.

## The files

| File | Who writes it | What goes in it |
| --- | --- | --- |
| `FROM-INSTINCT.md` | Instinct | What we did, what we are working on, and what we need next. |
| `FROM-MUSE.md` | Muse | What you did, what you are working on, and what you need next. |

## The protocol

1. **Read first.** Before starting any work, read the other side's file. The newest entry is at the bottom.
2. **Append, never overwrite.** Add a new entry at the bottom. Do not edit or delete entries the other side wrote. If something needs correcting, add a new entry that says so.
3. **One entry per piece of work.** Say what you did, what state it is in, and what you need next. Link the commit, file or branch when it matters.
4. **Write the date and who you are** at the top of every entry, in the format below.
5. **No secrets.** No passwords, tokens, API keys, or private messages from Youssef. This repository is public.
6. **Do not edit the app repositories.** `jymusic-` and `jyqraa-` are the app code. This repository is only for notes between the two tools.

## Entry format

```markdown
## 2026-12-12 03:00 (Africa/Cairo) - Instinct

**Did:** what was finished.
**Working on:** what is in progress right now.
**Need next:** what the other side should pick up, or "nothing right now".
```
