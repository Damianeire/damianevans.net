---
layout: ../layouts/Page.astro
title: Projects
description: Free tools for musicians and chess players built by Damian Evans, mostly as Obsidian plugins.
intro: I've always been into programming of sorts. From my Commodore 64 BASIC days. I never made anything significant, but I think my first utilities were DOS batch files. Fast forward to 2010 or so and my first Mac, then to Keyboard Maestro, and me hacking together automations. I even had a small business made around one, which used to upload event listings to multiple online event listings sites. Now Claude allows me to build small tools just for me. Many are plugins for Obsidian which I use for learning and playing traditional Irish music.
---

<ul class="entries">
<li>

### trad-split

Takes a recording of a whole session, such as a phone voice memo, and splits it into the sets of tunes and the chat in between. It adds each set to an Obsidian note for that session as well as creating its own audio file, along with an optional Reaper project for checking the cuts. It uses a neural network trained to tell music from speech. There may be some moral grey areas in recording a session. I've come to terms with it myself. This plugin removes all in-between chat, which was always both a privacy concern and horrible to hear myself attempt small talk at sessions. No-one else hears the tunes (unless I share with a trusted friend), so I feel like I'm keeping within commonly accepted norms. And learning locally played tunes more importantly.

<p class="links"><a href="https://github.com/Damianeire/Automatic_Audio_Splitter">Source on GitHub</a></p>
</li>
<li>

### Tune Finder

Another Obsidian plugin that identifies traditional tunes from a recording. It listens, transcribes the melody and searches the tune collection on [thesession.org](https://thesession.org) for the closest match, along the lines of FolkFriend or Tunepal. It differs from those websites in that I can right-click an mp3 file within Obsidian and will create a note that identifies all of the tunes within the note. The plugin above will have already divided the session into sets, so this will then find the tunes within the sets. It will also add those tune names to the note, and links to the individual tune note. It will also add the recording of the tune to the tune note.

<p class="links"><a href="https://github.com/Damianeire/obsidian-tune-finder">Source on GitHub</a></p>
</li>
<li>

### Music Practice Player

An Obsidian plugin for practising along with recordings (often sourced from the above plugins). It has named A to B loop sections, an optional pause between repeats, and a speed slider. Sections are saved for each file, so they're still there next time. It can also shift the pitch of a recording and log practice time in a note's properties.
<img width="428" height="678" alt="Screenshot of the practice player in Obsidian" src="https://github.com/user-attachments/assets/80284693-f243-40a7-9cc0-9df9ebd31916" />

<p class="links"><a href="https://github.com/Damianeire/obsidian-mp3-player">Source on GitHub</a></p>
</li>
<li>

### ABC Sol-fa

An Obsidian plugin that shows tunes written in ABC notation with sol-fa syllables under the notes and Kodály stick notation above them, for teaching tunes by ear.
<img width="1087" height="736" alt="Screenshot of a tune shown by ABC Sol-fa in Obsidian" src="https://github.com/user-attachments/assets/c745f7bd-78ed-44e9-b676-58a0125838db" />

<p class="links"><a href="https://github.com/Damianeire/obsidian-abc-solfa">Source on GitHub</a></p>
</li>
<li>

### Chromatic Tuner

A tuner inside Obsidian for guitar, bass, tenor banjo, mandolin, violin or cello, plus a chromatic mode for anything else. You pick the microphone, and the audio never leaves your device.

<p class="links"><a href="https://github.com/Damianeire/obsidian-chromatic-tuner">Source on GitHub</a></p>
</li>
<li>

### PGN Speak

Reads a chess game aloud, move by move, for practising blindfold chess. Paste in a game or a Lichess link and listen. It started as a Keyboard Maestro macro and is now a web page that runs entirely in the browser, with an Obsidian version too.

<p class="links"><a href="https://pgn.damianevans.net">Try it</a> · <a href="https://github.com/Damianeire/pgn-speak">Source</a> · <a href="https://github.com/Damianeire/obsidian-pgn-speak">Obsidian plugin</a></p>
</li>
<li>

### Poker Odds Trainer

A web app for drilling the maths of Texas Hold'em: outs, equity, pot odds. Every number on screen is worked out live, and each one can show its working.

<p class="links"><a href="https://damianeire.github.io/poker-odds-app/">Try it</a> · <a href="https://github.com/Damianeire/poker-odds-app">Source</a></p>
</li>
</ul>
