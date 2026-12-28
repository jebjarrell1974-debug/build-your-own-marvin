# Build your own Marvin

A step-by-step guide to your own AI helper: one that lives in Telegram on your phone, remembers what you tell it, sends you a morning brief and finds you new music.

Marvin is mine. I'm a DJ, not a programmer, and I built him by talking to an AI. This is the plan I'd hand a friend who wants one, using a single computer.

## How to use this guide

Paste this to the AI you already use, along with this page:

> Coach me through building this, one step at a time. Give me one step, wait until I say it worked, then give me the next. Before you tell me something is installed or running, have me run a command that proves it. Ask me what I want my helper to do and sound like, and build mine, not a copy of Marvin.

Then start at step 1 of the [build order](#build-order). Steps 1 to 7 give you a helper that chats and remembers. Everything after that is extra.

**What it costs:** Telegram and every tool here are free. The AI model charges by use, and light use on a cheap model is small change. Set a spending limit in your AI account on day one.

## Why it works

Five choices do most of the work. Copy all five.

1. **Telegram is the front end.** It's free, it's on every phone, and voice notes and buttons are built in. The bot answers one person, you, and ignores everyone else.
2. **A persona file.** One page of text says who your helper is, what you like, and the rules: never make things up, say where a fact came from, say when you're not sure. There's a [starter](persona.example.md) here.
3. **Memory in plain files.** Facts, to-dos, likes and passes sit in small text files that it reads before it answers. You can open and fix them yourself.
4. **A cheap model for easy things.** Simple messages go to a cheap model and hard ones to a strong one. Every call's cost is logged, so you can ask what it's costing you.
5. **Jobs on a timer.** Briefs, reminders and music picks go out by themselves.

```mermaid
flowchart LR
  You([You, in Telegram]) <--> Bot[Your bot]
  Bot <--> Files[(Memory files)]
  Bot <--> Model[AI model]
  Timer[Timers] --> Bot
  Bot --> Music[Music search]
```

## What it can do

| Feature | How it works |
|---|---|
| Chat with memory | Each message goes to the model with the persona, your memory file, open to-dos and the end of today's log |
| `/remember`, `/task`, `/note` | Adds a dated line to a text file |
| Voice notes | A speech-to-text service turns them into words, then they're handled like typed messages |
| Briefs | Searches the web and sums up only what the search returned, with links |
| Reminders | Checks a small file every 20 seconds and pings you when one is due |
| Music discovery | Finds new tracks, learns from your likes and passes, and never sends one twice |
| `/cost` | Adds up what the model calls have cost |

## Music that learns your taste

This is the part I use every day. Swap music for whatever you're into: books, sneakers, used synths.

**The files:** a few lines of taste in the persona, a list of favorite artists and genres, a likes file, a passes file, and a list of everything already sent.

**The daily run:**

1. **Search by genre and month**, with your favorites first. [yt-dlp](https://github.com/yt-dlp/yt-dlp) can search YouTube and print the details without downloading anything:

   ```bash
   yt-dlp --no-playlist --dump-json --no-download "ytsearch5:new tech house December 2026"
   ```

2. **Add charts and similar artists** from [ListenBrainz](https://listenbrainz.org) and [Last.fm](https://www.last.fm/api). Both are free, and Last.fm needs a free key.
3. **Filter hard.** Drop anything over 8 minutes, anything with mix, set, megamix, playlist or full album in the title, anything older than 120 days, and anything you've already had.
4. **Send one message per track**, with the title, date, length, a link to play it, and two buttons: like and pass.
5. **Learn from the buttons.** Each tap adds a line to a file, and the next search reads it.

**On rights:** have it send you links to play or buy. Only download what's yours to download, like your own work, promos sent to you and free releases.

**Worth knowing:** Spotify [closed its recommendations and audio features](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) to new apps in November 2024, so guides that rely on them no longer work.

## Build order

Do one, check it, then move on.

1. **Install the basics:** [Node.js](https://nodejs.org) LTS, [Git](https://git-scm.com) and a text editor such as [VS Code](https://code.visualstudio.com).
   *Check:* `node -v` and `git --version` both print a version.
2. **Make the bot.** In Telegram, message `@BotFather`, create a bot, and put its token in a file called `.env` in your project folder. Add `.env` to `.gitignore` right away.
   *Check:* `git status` doesn't list `.env`.
3. **Say hello.** A small script with [grammY](https://grammy.dev) or [node-telegram-bot-api](https://www.npmjs.com/package/node-telegram-bot-api) that repeats what you send and prints your chat id. Then lock it to that one id.
   *Check:* it answers you and ignores a friend.
4. **Give it a brain and a persona.** Add one AI model and your persona file. Log what every call costs, and add `/cost`.
   *Check:* it answers in character, and `/cost` shows a number.
5. **Teach it to say no.** See the first lesson below.
   *Check:* "restart the server" gets an honest no and not a fake "done".
6. **Add memory.** `MEMORY.md`, `TODO.md` and a daily log, with `/remember`, `/task` and `/note`.
   *Check:* tell it a fact, restart the bot, and ask for the fact.
7. **Keep it alive.** Run it with [pm2](https://pm2.keymetrics.io) or as a system service so it restarts by itself.
   *Check:* restart the computer and message the bot without touching anything else.
8. **Music, first version.** The search and filters above, behind a `/music` command. Install yt-dlp, ffmpeg and [Deno](https://deno.com), which yt-dlp [recommends for YouTube](https://github.com/yt-dlp/yt-dlp/wiki/EJS).
   *Check:* `/music` returns real, recent, single tracks.
9. **Like and pass.** The two buttons, the files, and favorites feeding back into the search.
   *Check:* a passed track never comes back.
10. **Put it on a timer.** A daily music drop and a morning brief.
    *Check:* it arrives without a command.
11. **Voice notes.** Turn them into text with a speech-to-text service.
    *Check:* a spoken "remember" lands in memory.
12. **Back it up.** Once a week, copy the folder somewhere else.
    *Check:* open the copy and find yesterday's note in it.

## Lessons learned the hard way

Marvin's worst habit was saying a job was done when it wasn't. Most of these fix that.

1. **Don't let the model answer commands it can't carry out.** Ask a model to restart something and it will happily say "done". When a message is clearly an order, like restart, install or delete, and no code handles it, have plain code answer "I can't do that" with a list of what it can.
2. **Never report what you didn't check.** Marvin used to say a download was ready when it was only waiting in line. Now it looks for the file first.
3. **Make every tool end with a count.** "Got 18 of 25, 4 already had, 3 failed" lets the bot tell the truth about a job that half worked.
4. **Check the links in a brief.** I use a small [citation checker](https://github.com/jebjarrell1974-debug/citation-checker) with no AI in it.
5. **Log what each call costs.** I once found that my briefs were all using the most expensive model.
6. **Delete dead features.** Code that never runs still confuses the next fix.
7. **Keep secrets in one file** that never gets shared, pasted into a chat or put on GitHub.
8. **Commit before every change.** When an edit breaks the bot, you can go back.

## Keep it private

- **Open no ports.** The bot reaches out to Telegram, a setup called long polling, so nothing on the internet needs to reach in.
- **Answer one person.** Check the chat id on every message and every button.
- **What you type goes to Telegram and to your AI company.** Bot chats aren't end-to-end encrypted, so keep passwords and account numbers out.
- **If you add a dashboard,** keep it on `127.0.0.1` and reach it from your phone with a private network such as [Tailscale](https://tailscale.com).

## If it runs on a laptop

- Set it never to sleep while plugged in, and to do nothing when the lid closes. The bot is off whenever the laptop is.
- Telegram keeps your messages for up to 24 hours, so it catches up when the laptop wakes. Timers that came due while it slept are missed, so have it send a late morning brief when it starts.
- Later you can move the same folder to a small computer that's always on.

## Look before you build

Ready-made helpers exist, and one may be all you need: [OpenClaw](https://github.com/openclaw/openclaw), [Hermes Agent](https://github.com/NousResearch/hermes-agent) from Nous Research, and [n8n](https://n8n.io) for drag-and-drop automations. Building your own takes longer, but you'll know how every part works.

---

By Jeb, written with Claude. Free to share and change with credit, under [CC BY 4.0](LICENSE).
