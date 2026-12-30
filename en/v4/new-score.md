---
title: Starting a Score
topic: new-score
summary: Making a new score in two steps: the kind of tune, its time signature and tempo, then its name and layout.
---

A new score is made in the `Create New Score` window. It asks two things: what kind of tune you are writing, then what to call it and how to lay it out. When you finish, the score opens with its parts and bars already ruled, ready for notes.

## Make a score

1. Choose `File` ▸ `New…`, or press `Cmd+N` on a Mac or `Ctrl+N` on Windows and Linux. The `New` button on the toolbar does the same.
2. Under `What kind of tune?`, choose a tune type.
3. Check the `Time signature` and `Tempo`, and change them if you need to.
4. Choose `Next`.
5. Type a `Title`. Fill in `Author` and `Band` if you want them.
6. Check `Orientation`, `Parts` and the anacrusis.
7. Choose `Create Score`.

The score opens in a new tab. It has no file yet, so save it when you are ready. See [Files and Older Scores](topic:files).

`Cancel` closes the window at either step without making anything. The `Esc` key does the same, and so does `Cmd+.` on a Mac. `Back` returns from the second step to the first.

![The Create New Score window at step 1: eight tune types, nine time signatures and the tempo](images/v4/new-score-step-1.png){: width="532" }

## Step 1: the kind of tune

### Tune type

There are eight tune types. Click one, or move between them with the arrow keys. Double-clicking a tile chooses it and goes straight to step 2.

Some tune types set a starting time signature or tempo. Both can be changed straight away. A type that sets nothing leaves what was there.

| Tune type | Time signature it sets | Tempo it sets |
|---|---|---|
| `March` | none | 78 |
| `Strathspey` | 4/4 | 116 |
| `Reel` | 2/2 | 78 |
| `Hornpipe` | none | 82 |
| `Jig` | 6/8 | 120 |
| `Slow Air` | none | 64 |
| `Waltz` | none | none |
| `Fanfare` | none | none |

The window opens on `March`, in 2/4, at 78.

The tune type also decides how long a part is. A march in 4/4, 3/4 or 12/8 has four bars to a part. Everything else has eight.

### Time signature

Nine time signatures are shown as pictures: 2/4, 6/8, 4/4, 12/8, 3/4, 9/8, 2/2, the common time symbol and the cut common time symbol. Click the one you want.

For anything else, choose `Other time signatures`. You then get:

- two number boxes, the upper from 2 to 28 and the lower 2, 4 or 8;
- `Irregular grouping`, with boxes for the groups. Typing 2 and 3 over 8 gives a 5/8 bar grouped 2+3;
- `Display using the common time symbol` in 4/4, or `Display using the cut time symbol` in 2/2.

`Back to typical time signatures` returns to the nine pictures. An irregular grouping is dropped when you go back.

![The time signature set to 5/8 with an irregular grouping of 2 and 3](images/v4/new-score-other-time-signature.png){: width="532" }

### Tempo

Type the tempo in beats per minute. The note beside it shows what one beat is: a dotted crotchet in 6/8, for example. With an irregular grouping there is no single beat to count, so you type the number against the note shown.

### If the pictures are hard to read

The tune types and time signatures can be shown as drop-down lists with text instead of tiles and pictures. The time signature is then two lists, `Upper` and `Lower`. Set this in [Settings](topic:settings), under `Appearance`, with `Choose time signatures with`.

## Step 2: the score

The heading shows the tune type you chose, such as `New March`.

![The Create New Score window at step 2: title, author, band, orientation, parts and anacrusis](images/v4/new-score-step-2.png){: width="532" }

| Choice | What it sets |
|---|---|
| `Title` | The name of the tune. The box starts with the word "Title" selected, so type over it. |
| `Author` | Who wrote the score. |
| `Band` | The band the score is for. |
| `Save generated score` | Ticked, the `Save Score As…` window opens as soon as the score is made, offering the title as the file's name. Cancel it and the score stays open, not yet saved. Unticked, the score opens with no file until you save it. |
| `Orientation` | `Portrait` or `Landscape` paper. |
| `Parts` | How many parts to rule. It starts at 4. |
| `Anacrusis, % of a line` | Room for a pickup, as a percentage of the line's width. Leave it empty for no anacrusis. |

The paper size is not asked for. It comes from `New Score Defaults` in [Settings](topic:settings).

### Advanced options

Choose `Advanced options` to see the rest. The window keeps its size and scrolls down to show them.

| Choice | What it sets |
|---|---|
| `Repeat dots on each part` | Ticked, each part is written once with repeat dots. Unticked, each part is written out in full, at twice the number of bars. A strathspey or reel is not doubled. |
| `Bars per line` | How many bars go on each line. It starts at 4. |
| `General layout` | `DrumScoreEditor` or `Standard`. In `DrumScoreEditor` the time signature sits in an area of its own, apart from the music, and there is no clef. |
| `Instrument` | What the score is written for. See *The instrument* below. Studio Edition only. |
| `Clef` | `None`, `Unpitched`, `Treble` or `Bass`. `Standard` layout only. It follows `Instrument`, and cannot be changed for a tenor on five lines or a drum kit. |
| `Clef on every line` | Draws the clef at the start of every line. `Standard` layout only, and not available when `Clef` is `None`. |
| `Inline time signature` | Draws the time signature on the first line of music instead of in an area of its own. `Standard` layout only. |
| `Header design` | Which of your saved header designs the score starts with. |
| `Footer design` | Which of your saved footer designs the score starts with. |

<!-- screenshot: retake of new-score-step-2-advanced.png for 4.2: step 2 with Advanced options open in the Studio Edition, General layout set to Standard, the new Instrument row under it showing Snare, then Clef showing Unpitched, and the header and footer design rows -->
![Step 2 with Advanced options open: repeat dots, bars per line, general layout, clef, and header and footer design](images/v4/new-score-step-2-advanced.png){: width="532" }

`Header design` and `Footer design` only appear once you have saved a design. A header design is saved for one layout, so the list changes with `General layout`, and the row disappears if you have none for that layout. Choose `Built-in` for the plain header or footer.

To save a design, right-click the header or footer of a score you have arranged and choose `Save Header as Design` or `Save Footer as Design`. See [Text and Headers](topic:text-and-headers).

### The instrument

`Instrument` says what the first line of each system is written for. The choices depend on `General layout`:

| Choice | Offered in | Clef it starts with |
|---|---|---|
| `Snare` | Both layouts | `Unpitched` |
| `Tenor, one line` | Both layouts | `Bass` |
| `Tenor, five lines` | `Standard` only | `Bass`, and it cannot be changed |
| `Bass` | Both layouts | `Bass` |
| `Drum Kit` | `Standard` only | `Unpitched`, and it cannot be changed |

If you choose `Tenor, five lines` and then change `General layout` to `DrumScoreEditor`, the row shows `Tenor, one line`. A `Drum Kit` becomes a `Snare`. Change back to `Standard` and your choice returns.

`Clef` follows the instrument. A clef you have picked yourself, such as `Treble` or `None`, is kept when you go between a snare, a tenor on one line and a bass. The clef is drawn in the `Standard` layout only.

The row starts at the first instrument listed in `Settings` ▸ `New Score Defaults` ▸ `Notation`. If you list several there, a new score in the `Standard` layout is written for all of them, and this row changes the first one only. `Clef` is the first instrument's too, and every line has a clef whether or not `Clef on every line` is ticked. A score in the `DrumScoreEditor` layout is written for one instrument.

Choose a tenor's stave now. Once the tenor has notes, it cannot go from one line to five or back. See [Instruments and Staves](topic:instruments).

In the Community Edition there is no `Instrument` row, and a new score is written for a snare.

<!-- screenshot: the Instrument pop-up open in step 2 with General layout set to Standard, listing Snare; Tenor, one line; Tenor, five lines; Bass; Drum Kit -->

## Where the starting values come from

In the Studio Edition, the window opens with your own defaults. `Author`, `Band`, `Orientation`, the anacrusis, `Repeat dots on each part`, `General layout`, `Instrument`, `Clef`, `Clef on every line` and `Inline time signature` all start as `New Score Defaults` in [Settings](topic:settings) has them. `Save generated score` starts ticked if you have ticked `Prefer saving scores on creation` in `Settings` ▸ `Files`. What you choose in the window is used for this score only. It does not change your defaults.

In the Community Edition, the window opens with fixed starting values, and `Author` and `Band` start empty.

## After the score is made

The score is ruled with the parts, bars per line and repeats you asked for. In the Studio Edition, if the lines do not fit on one page, it runs on to as many pages as it needs. A Community Edition score keeps to one page, with its staff lines spread evenly down it.

Your choices are written into the score. Changing `New Score Defaults` later does not change a score you have already made.

To look at them afterwards, choose `File` ▸ `Score Properties…`, or the `Properties` button on the toolbar. See [Score Properties](topic:score-properties). Three choices are fixed once the score is made. They are shown there but cannot be changed: the general layout, `Inline time signature` and the anacrusis.
