---
title: "Flask & Flame: A Water-Sort Game Made for Screen Readers"
date: 2026-12-09
draft: false
categories:
  - Gaming
tags:
  - accessibility
  - game-dev
  - blindness
  - screen-reader
  - alchemy
  - flask-flame
slug: flask-flame-launch
description: >
  I built a screen-reader-first water-sort game because the sorting games I love
  are built out of pictures. Version 1.0 is out now, free, with no ads.
---

Water-sort games are built out of pictures. You look at tubes of colored liquid, work out which color goes where, and pour. The fun is in the seeing.

There are exceptions. I play Boba Sort, ReSort, Decant, and SortSafe on my phone, and I can play them. But they're all on my phone, and phones are hard for me. They're fatiguing and spatial, and the board is hard to review. I can't just arrow through it. I have to swipe or explore by touch, so my energy goes into fighting the interface when it could go into the game. And none of them give me the kind of help I need to actually get good at the game.

So I built a sorting game for the browser, with a keyboard, and with the help built in.

## What Flask & Flame Is

[Flask & Flame](https://flask-flame.lanie.work) is a screen-reader-first water-sort alchemy game. You're an alchemist sorting potions between flasks. Pour a potion onto the same potion or into an empty flask, and one pour moves the whole top run of the same potion. Complete a flask with four layers of one potion and it locks in.

No timers, no drag-and-drop, no fail states. Every action is a button, and every change is announced by your screen reader. Your progress saves automatically in your browser. No account, no login.

I design and direct the game and work with AI-assisted implementation, the same way I build my other games. The code is [open source on GitHub](https://github.com/RareBird15/Flask-Flame).

## The Help Is the Point

The thing that makes Flask & Flame different from the games it resembles is the help.

Sorting games ask you to hold the whole board in your head. That's hard for anyone. For me, it's not just that I can't glance at the board. I have topographical agnosia, and memory issues that make holding a lot in my head impossible. So the game holds it for you instead.

- A text board view lists every flask and its contents top to bottom, always available.
- A pour preview says what a pour would uncover and what it would bury, before you make it.
- A pour finder lists every valid destination for the flask you picked.
- A count display shows how many of each potion you can see, against how many you need to finish.
- Hints come from a solver and explain why, not just what to do.
- A dead-end warning stops you before a pour that would strand a potion, and a stuck detector offers to undo back to the last good position.
- Unlimited undo, and a move history you can read.

Help is the design, not a cheat. The puzzle is still yours to solve. The game just makes sure you can see it.

There are a few twists. Some potions have crystallized at the bottom of a flask and can't be poured. Some layers are clouded, hidden until you uncover them. Some flasks are wax-sealed until you complete a named flask and the seal breaks.

## The Story

The 16 campaign levels tell a story. You're the Inheritor, an apprentice who inherits four alchemy shops from an old mentor, Master Maren, and finds their notes in each one. The Copper Kettle teaches the basics. The Verdant Greenhouse teaches patience. The Moonlit Still teaches precision, and that's where you find Citrine, a fifth potion. The Ember Vault holds the hardest brews and Maren's last note.

The story is flavor, not roleplay. A short note before each level, skippable, and the dailies and endless mode stay story-free.

## After the Story

The game keeps going after you finish the 16 levels. Two new puzzles every day, the Morning Brew and the Evening Distillation, plus an endless mode that serves fresh brews.

Every puzzle has a par, the fewest moves. Match par for three stars. Stars earn alchemist titles, from New Brewer to Keeper of the Flame.

There are soft sounds too, a gentle pour, a breaking wax seal, a quiet tinkle when a flask completes. Volume control and a mute. Sounds are never the only way information is presented.

## Play

[Play Flask & Flame](https://flask-flame.lanie.work). It's free, it runs in any browser, and the source is [open on GitHub](https://github.com/RareBird15/Flask-Flame). Version 1.0 is out now.

I've tested it with NVDA in Chrome. I'd especially love feedback from VoiceOver and JAWS users, and from anyone who plays it. What's fun? What's confusing? What breaks?

If the game is useful to you, you can support it through [Ko-fi](https://ko-fi.com/rarebird15), [GitHub Sponsors](https://github.com/sponsors/RareBird15), or [GoFundMe](https://gofund.me/ed28eefa0). It's free and always will be, with no ads. Support is appreciated and never expected.

## Why This Matters

I built Everrealm because I wanted a strategy game that worked with my access needs. I built Alembic for a smaller reason. Because the little games should be for us too.

Flask & Flame is the same reason, again. The sorting games are little games, five minutes while you wait, a puzzle before bed. Almost all of them are pictures. This one is words, and it's ours. Come play it. Tell me what breaks. Tell me what's fun. Tell me what's confusing. I built this for us, and I want it to be good.
