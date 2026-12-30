---
title: Instruments and Staves
topic: instruments
summary: Writing snare, tenor, bass and drum kit, together on one system or alone, and the five-line staves of the tenor and the kit.
---

A score can be written for more than one instrument. Each instrument has a line of its own, the lines of a system are joined by a bracket, and you can show, print or export any of them by themselves. A tenor can be written on one line, as a snare is, or at pitch on a five-line stave. A drum kit is always written on a five-line stave.

## Which scores can have this

Only a score in the `Standard` general layout can have a second instrument or a five-line stave. A score keeps the general layout it was created with, so a score in the `DrumScoreEditor` layout cannot gain either, and cannot be written for a drum kit. Its one instrument can still be changed to a `Tenor` or a `Bass`. The general layout is chosen when the score is made, and a new score can start as a tenor, bass or drum kit score: see [Starting a Score](topic:new-score).

Adding or changing instruments, and choosing which are on a line or shown, needs the Studio Edition. See [Licensing](topic:licensing).

The Community Edition does not open a score that has more than one instrument on a system, or a tenor on a five-line stave. It tells you which the score has and leaves the file unchanged. A score written for a drum kit alone does open.

## Add a tenor and a bass to a score

This starts from a snare score in the `Standard` layout.

1. Choose `File` ▸ `Score Properties…` and open the `Notation` pane.
2. Under `Instruments`, choose `Add Instrument`. A second row appears, set to `Tenor`.
3. In the tenor's row, choose its stave: `One line` or `Five lines`. Choose now. Once the tenor has notes its stave cannot be changed.
4. Choose `Add Instrument` again. The third row is set to `Bass`.
5. Type the name you want for each instrument, then choose `OK`.

Every system of the score now has three lines, the new ones empty and ready to write on. Declaring an instrument in the table writes it on every system, so there is nothing else to do; one `Undo` takes the whole change back.

Until 4.1.0 the table only said which instruments a score had, and each line then had to be ticked by hand on its own `Instruments` menu. That second pass has gone, and with it the `Whole Tune` items that made it bearable.

![Score Properties, Notation pane: three instrument rows, each with its On every system box ticked, and Add Instrument and Show names below](images/v4/score-properties-instruments.png){: width="810" }

### For every new score

The same table is in `Settings` ▸ `New Score Defaults` ▸ `Notation`. What you list there is what each new score is written for, and a new score has a line for every instrument on every system from the start. A tune you add to a score later is written for that score's own instruments.

## The instrument table

Each row is one instrument. The order of the rows is the order the lines are drawn in, top to bottom. The controls have no headings: rest the pointer on one to see what it is.

| In a row | What it sets |
|---|---|
| Type | `Snare`, `Tenor`, `Bass` or `Drum Kit`. `Drum Kit` is listed in the `Standard` layout only, and only while the instrument has no notes. |
| Name | What the instrument is called on the page and in the menus. A new row is named for its type in small letters, so type it as you want it printed. |
| Stave | `One line` or `Five lines`. Tenor rows only. |
| `Hands` | Bass rows only. See *The bass without hands* below. |
| `On every system` | Whether every system of the score is written for this instrument. See *Which systems an instrument is on* below. |
| Clef | `None`, `Unpitched`, `Treble` or `Bass`. A new tenor or bass starts in the bass clef, a snare or a drum kit in the unpitched clef. |
| ▲ and ▼ | Move the instrument up or down the system. |
| − | Removes the instrument. In `Score Properties…` this also removes everything written for it. |

What the table will not let you do:

- **Add a second instrument outside the `Standard` layout.** `Add Instrument` is greyed, and says "More than one instrument is only offered in the Standard layout.".
- **Choose `Five lines` outside the `Standard` layout.**
- **Change the stave of an instrument that has notes.** A note on one line and a note on five are written differently, and one is never turned into the other. A tenor on five lines, or a drum kit, that has notes keeps its type as well.
- **Turn an instrument that has notes into a drum kit.** `Drum Kit` is not in its list of types.
- **Choose the clef of a tenor on five lines or of a drum kit.** The tenor's is always the bass clef and the kit's is always the unpitched clef.
- **Remove the last instrument.**
- **Untick `Clef on every line`** while the score has more than one instrument. Each line has to say which instrument it is.

## How a system is drawn

A system has one line for each instrument written on it. A bracket at the left joins them.

| Setting | Where | What it does |
|---|---|---|
| `Show names` | `Notation` pane | Writes each instrument's name at the left of its line, before the bracket. `Off`, `First system of a tune` or `Every system`. `First system of a tune` also names any system whose instruments are not those of the system before it. |
| `Space between instruments` | `Engraving` pane | The clear space between the lines of one system. It follows `Space between lines` until you type a value of its own. |
| `Join Barlines` | Right-click a system, `System` ▸ `Join Barlines` | Ticked, the barlines run through the gaps between the lines. They stop short of any words or figures in the gap. It is set for one system at a time. |

Names are drawn in the same font as the line numbers. With line numbers on, every instrument's line has a number of its own, because the numbers count lines and not systems. A part's number, where parts are numbered, stands beside the top line of the system only.

A 1st or 2nd time bracket, and words written on a barline or over a bar, are drawn on the top line of the system only.

![A system of snare, tenor on five lines and bass: bracket and names at the left, barlines joined through the gaps](images/v4/instruments-system.png){: width="819" }

### Which systems an instrument is on

Not every system needs every instrument. There are two places to say so, and which you use depends on how much of the score you mean.

**The whole score: the `On every system` box** in the instrument table. It is ticked when every system is written for that instrument, and it is read from the music each time you open `Score Properties…` — nothing is stored, so the box always says what the score is actually like.

- **Tick it** and the instrument is written on every system.
- **Clear it** and the instrument comes off every system. It stays in the table, ready to be put back wherever you want it.

**One system: its own `Instruments` menu.** Right-click a system and choose `System` ▸ `Instruments`, then tick or untick an instrument to put it on that system or take it off it.

**So an instrument on one system only** is both of those in turn: clear the box in the table, choose `OK`, then tick that instrument on the system you want. The box will show cleared from then on, because not every system has it.

Taking a line off removes what was written on it. You are told how many bars would go and offered `Hide Instead`, which keeps the music and only takes the lines out of view; `Undo` puts a removal back. A system always keeps at least one line, so a system written for nothing else keeps its instrument whatever the box says.

The box is greyed while a score has one instrument: its one line has nowhere else to be.

A line or a part that you insert is given the same instruments as the one beside it.

With `Show names` set to `First system of a tune`, a system whose instruments are not those of the system before it is named as well. So taking an instrument off the first system of a tune usually means the second system is named too — that is the one place a reader could not otherwise tell which line is which.

Right-click menus cannot be pictured here.

## Showing only some instruments

`View` ▸ `Instruments` has a tick for each instrument in the score. Untick one to hide its lines. The systems close up and the pages are flowed again, so a snare part can be taken from a full score.

While any instrument is hidden:

- a bar across the top says which are showing, and "Editing is paused while instruments are hidden". Choose `Show All` to edit again;
- printing, and export to PDF and to a picture, give the pages as you see them;
- the score itself is not changed. Saving keeps every instrument.

![The score with only the snare shown, and the banner with its Show All button above the page](images/v4/instruments-hidden.png){: width="900" }

## Writing on a system

The caret stands on one instrument's line, and what you type goes on that line. See [Entering Notes](topic:entering-notes) for moving it between lines.

To move notes to another instrument, select them and drag them onto that instrument's line of the same system. A tenor flourish can be dragged to another line the same way. Barlines belong to the whole system and stay where they are.

A note on a five-line stave says what it is by its height, and a note on a one-line staff has no height to say it with. So notes cannot be dragged or pasted between a five-line tenor or a drum kit and a snare, a bass or a one-line tenor. Rests can.

## The tenor on five lines

Set a tenor to `Five lines` in the instrument table, or start a new score with one: see [Starting a Score](topic:new-score). It is written in the bass clef with a key signature of two sharps, F and C. It has seven notes and no others:

| | Lowest | | | | | | Highest |
|---|---|---|---|---|---|---|---|
| Note | B | C♯ | D | E | F♯ | G | A |

They run from the second line of the stave up to the top line, so there are no ledger lines and no accidentals. Hands are not shown. Every stem points down, and flourishes are drawn higher so that they clear the stave.

Writing at a pitch, chords, and moving a note-head up or down are described in [Entering Notes](topic:entering-notes), under *A tenor on five lines*. Flourishes are on the `Tenor` tab of the note toolbox: see [Rudiments, Rolls and Tuplets](topic:rudiments).

![Two bars of a tenor on five lines: bass clef, two sharps, single notes, chords and a flourish above the stave](images/v4/tenor-stave.png){: width="822" }

## The drum kit

A drum kit is one instrument for one player, written on a single five-line stave in the unpitched (percussion) clef, with no key signature. There is no kit on one line. Every stem points up, hands and feet alike, and hands are not shown. It needs the `Standard` general layout, and making one needs the Studio Edition.

There are two ways to have one:

- **Start a new score for a drum kit.** See [Starting a Score](topic:new-score).
- **Change a row of the instrument table.** Choose `Drum Kit` as the type, on an instrument that has no notes yet. `Add Instrument` never makes a kit by itself: add a row, then change its type. The row then has no choice of stave, and its clef is fixed.

A kit can be the score's only instrument, or one line of a system with others.

### Where each piece is written

A place on the stave and a note-head together say which piece is struck. From the top of the stave down:

| Piece | Where it sits | Note-head |
|---|---|---|
| Crash | On the first ledger line above the stave | Cross |
| Hi-Hat | In the space above the top line | Cross |
| Ride | On the top line | Cross |
| High Tom | In the top space | Plain |
| Mid Tom | On the fourth line up | Plain |
| Snare | In the third space up | Plain |
| Floor Tom | In the second space up | Plain |
| Bass Drum | In the bottom space | Plain |
| Hi-Hat Foot | In the space below the bottom line | Cross |

Pieces struck together share one stem. An open hi-hat has a small circle above it and a closed one a plus sign.

The bottom, second and middle lines belong to no piece. You can write a note there: it has a plain head, and the editor calls the place `Line 1`, `Line 2` or `Line 3`, counting up from the bottom.

<!-- screenshot: one bar of a drum kit line in the Standard layout, close up: percussion clef, five-line stave, stems up. Closed hi-hat quavers throughout, bass drum on beats 1 and 3, snare on beats 2 and 4, the last hi-hat marked open with its circle above the beam, then a second bar with a crash on beat 1 and a run down high tom, mid tom and floor tom -->

Writing the notes is described in [Entering Notes](topic:entering-notes), under *A drum kit*.

### What a kit does not have

These are pipe band writing, and are not offered on a kit's line. Where one has a key, the status bar says so when you press it.

- Unison.
- The open drag, the Swiss ruff and the ruff. The flam and the drag are there.
- Ghost notes and tenor flourishes.
- `Swap Hands`.
- A stroke count for a roll. The roll is written with its slashes, and no count is printed under it.

## The bass without hands

A bass part is often written for its rhythm alone. Untick `Hands` in a bass row and every note of that instrument is written on the line, with the line through the middle of the note-head, instead of above or below it.

- Whatever way you enter a note on that line, it is written without a hand.
- Notes already on the line are rewritten the same way.
- If you tick `Hands` again, every note on the line becomes a right-hand note, and you set the left hands again yourself.

## Pens for a one-line tenor

On one line, tenor corps mark each drum with a highlight pen. In the `Highlighters` pane, under `Pens and pitches`, choose the note and octave each pen stands for. A note on a tenor line highlighted with that pen is then played back at that note. Pens mean nothing to a five-line stave, where the note-head gives the pitch.

## Playing and exporting

Quick Play plays every instrument's line together. A five-line tenor sounds the pitches written, chords included.

Each piece of a drum kit has its own sound, and pieces written on one note sound together. The hi-hat is heard closed unless it is marked open. A cross where the snare is written sounds as a side stick. A plain note tied from the one before it is left to ring and is not struck again.

The kit is played with standard (General MIDI) drum sounds, which the editor cannot yet write into a file. In a video, a kit line left synthesised is silent, and the studio warns you. Record a take of it to include it.

MusicXML export writes one part for each instrument, in the order of the table. A five-line tenor is written at its pitches, in the bass clef with two sharps. A drum kit is written as a percussion part on five lines that names each piece, with its place on the stave, its note-head and any open or closed hi-hat. See [Printing and Export](topic:export).

When you open a MusicXML file, a part on five lines in the percussion clef, or one that names at least three drum kit sounds, is read as a drum kit.
