---
title: Layout and Spacing
topic: layout
summary: Spacing notes along a line with Beautify, nudge and squeeze, then bars, parts and navigation marks, line heights, the page, and how the music runs from page to page.
---

This page is about where things sit: notes along a line, lines down the page, and music from one page to the next. Most of it is done for you.

## Tidy a score you have just typed

1. Press `Alt+B` (`Option+B` on a Mac), or right-click in the music and choose `Score` ▸ `Beautify`.
2. Where a bar is still not as you want it, move its notes by hand. See *Move notes by hand* below.
3. Right-click in that bar and choose `Measure` ▸ `Lock Against Beautify`.
4. Beautify again whenever you like. The locked bars stay as you left them.

Beautify needs the Studio Edition. So do the `Measure` and `Part` submenus of the right-click menu. See [Licensing](topic:licensing).

![The same line as typed, and after Beautify](images/v4/beautify-before-and-after.png){: width="823" }

## Beautify

Beautify lays out every note where an engraver would put it. It always works on the whole score, every tune and every page, and it is one step to undo. There is no Beautify for one bar, one line or a selection.

Beautify keeps a bar's notes inside the bar. Where a bar holds more notes than its time signature allows, the extra ones are stacked just before its closing barline. Take notes out, or correct their lengths, and Beautify again.

Beautify leaves two things alone:

- **Locked bars.** The status bar says how many, such as `Beautified. 1 locked bar was left alone`, and a padlock shows over each for a few seconds.
- **The barlines**, unless `Allow barlines to move` is ticked. See the next section.

### When barlines may move

With `Allow barlines to move` ticked, Beautify shares each line among its bars. The line's first and last barlines stay where they are. Two kinds of bar keep the width they have:

- **A locked bar.** It may still move along the line as the bars before it change.
- **An empty pickup** (anacrusis).

The other bars share the rest of the line. A pickup with notes in it is sized by its notes, by the same rule as any other bar. Any other empty bar is given the room of a full bar, so that there is space to write in it.

<!-- screenshot: two copies of the same four-bar line in 4/4, Standard layout, each opening with a narrow empty pickup bar after the time signature. Above, as made by the New Score window; below, after Beautify with Allow barlines to move ticked. In both the pickup is the same narrow width and the four full bars share the rest of the line. Width about 820. -->

### Lock a bar

`Measure` ▸ `Lock Against Beautify` is ticked while the bar is locked. Choose it again to unlock. To lock several bars at once, select them and right-click the selection.

Locking moves nothing, and a locked bar can still be edited. Only automatic spacing passes it by: Beautify, making a tuplet, and `Redistribute Staff Content`.

`View` ▸ `Bar Locks` shows a padlock over every locked bar. Like the lock itself, it is part of the Studio Edition.

### Spacing settings

These are under `Spacing` in the `Engraving` pane of `File` ▸ `Score Properties…`.

| Setting | What it does |
|---|---|
| `Spacing policy` | How a bar shares its width among its notes. See the next table. |
| `Allow barlines to move` | Beautify places the barlines as well as the notes, so that a note gets the same room wherever it falls on the line. It replaces barlines you have placed by hand. See *When barlines may move* above. Studio Edition. |
| `Beautify tuplets as they are made` | Making a tuplet re-spaces its bar. See [Rudiments, Rolls and Tuplets](topic:rudiments). |
| `Proportional spacing` | Where the caret goes after each note you type. See [Entering Notes](topic:entering-notes). |

The middle two are offered only in the `Standard` layout with the `Traditional spacing` policy. Otherwise they are greyed and shown unticked.

| `Spacing policy` | How a bar is spaced |
|---|---|
| `Traditional spacing` | A longer note gets more room than a shorter one, but not in strict proportion, as in engraved music. A new Studio Edition score starts with this. |
| `Amortize across bar` | Room in proportion to each note's length. Room taken by grace notes is shared back across the whole bar. Most older scores were written this way. |
| `Amortize across beat` | Each beat gets an equal share of the bar, and the sharing is done within the beat. |
| `Recover ASAP` | In proportion to length. Room taken by grace notes comes back from the notes straight after them. |
| `Flat spaced in bar` | Every note in the bar gets the same room. |
| `Flat spaced by beat` | Every beat gets the same room, and so does every note within a beat. |

Changing the policy does not re-space what is already written. The next Beautify does. The one thing you may see at once on choosing `Traditional spacing` is a slight nudge where flams are: it draws a flam's grace note closer in to its main note.

## Move notes by hand

**Nudge.** Select notes and move them a little at a time with `Nudge left` and `Nudge right` on the editing toolbar, or the nudge keys listed in [Entering Notes](topic:entering-notes). A nudge to the left stops at the start of the line.

**Nudge a barline.** Tick `Edit` ▸ `Select Bar Lines`, select the barline and nudge it the same way. A note the barline passes then belongs to the bar on the other side. A barline cannot pass another barline.

**Squeeze.** Select three or more notes on one line. The status bar says `Drag either end of the selection to space these notes.` Drag one end: the other end stays put and the notes between keep their proportions. From the keyboard, `Cmd+Right` on a Mac, or `Ctrl+Right` on Windows and Linux, spaces the run out to the right. `Cmd+Left` or `Ctrl+Left` draws it in.

The notes cannot be squeezed into each other or out of the line's bars. Drag further than the run can go and it goes as far as it can. A key press that would take it too far moves nothing.

![Six selected semiquavers as typed, and spaced out by dragging the right-hand end of the selection](images/v4/squeeze-a-run.png){: width="892" }

## Staff lines, bars and parts

Right-click on a staff line. The last submenu is `Staff Line`, or `System` where the line carries more than one instrument.

There is no setting for how far a line is set in from the margin. A line is indented by itself where it needs room at the left, for line numbers, part numbers, instrument names or the bracket.

| `Staff Line` ▸ | What it does |
|---|---|
| `Insert Staff Above`, `Insert Staff Below` | Adds a blank line. |
| `Delete This Staff Line` | Removes the line. A part keeps at least one. |
| `Clone This Staff Line` | Copies the line, bars and notes, to a new line below. Studio Edition. |
| `Redistribute Staff Content` | Spaces the line's bars evenly. Their notes move with them. Studio Edition. |
| `Fill Line to the Margin` | Ticked, the line runs to the margin and edits re-space its bars. Unticked, it ends where its music ends and its bars stay where you put them. Studio Edition. |

`Measure` has `Insert Measure Before`, `Insert Measure After` and `Delete Measure`. `Navigation Mark` puts a segno, a coda or a D.C. or D.S. on the bar. See *Navigation marks* below. `Bars per line`, in the `Notation` pane, is the number a newly added part is ruled with.

`Part` acts on the whole part, whichever of its lines you clicked. It adds and deletes parts, adds a line to the end of the part or deletes its last one, and has four ticks:

| `Part` ▸ | What it does |
|---|---|
| `Anacrusis` | Adds a pickup bar at the start of the part, or removes it. |
| `Repeated` | Switches the part between written once with repeat barlines and written out in full. |
| `2nd Time Staff Line` | Adds or removes a line for the second time through. |
| `Volta` | Adds or removes 1st and 2nd time endings at the end of the part. |

## Navigation marks

A bar can carry a segno, a coda, or one of the written instructions that send a player to them. They are part of the Studio Edition.

1. Right-click in the bar.
2. Choose `Measure` ▸ `Navigation Mark`, then the mark.

A mark is ticked in the menu while the bar has it. Choose it again to take it off. A bar can carry several different marks, but only one of each kind.

| `Navigation Mark` ▸ | What is drawn | Where on the bar |
|---|---|---|
| `Segno` | The segno sign | The start |
| `Coda` | The coda sign | The start |
| `To Coda` | To Coda | The end |
| `Fine` | Fine | The end |
| `D.C. (Da Capo)` | D.C. | The end |
| `D.S. (Dal Segno)` | D.S. | The end |
| `D.C. al Fine` | D.C. al Fine | The end |
| `D.S. al Fine` | D.S. al Fine | The end |
| `D.C. al Coda` | D.C. al Coda | The end |
| `D.S. al Coda` | D.S. al Coda | The end |

The marks are drawn above the line, the words in bold italic. The words are the conventional ones: they are the same whatever language the application is in, and cannot be retyped. On a system of several instruments a mark belongs to the whole system and is drawn once, above the top line.

With several bars selected, right-click the selection and choose `Navigation Mark`. A sign goes on the first bar and an instruction on the last.

<!-- screenshot: a short tune of two or three lines in a snare score, with a segno at the start of a bar in the first line, To Coda at the end of a later bar, D.S. al Coda at the end of the bar before the coda, and the coda sign at the start of the last section. The right-click menu is open on one bar at Measure ▸ Navigation Mark, showing all ten items with one ticked. Width about 890. -->

### How they are played

Quick Play follows the marks within each tune. It plays the tune as written, repeats included, until it reaches the bar with the D.C. or D.S. for the last time. Then:

- **D.C.** goes back to the first bar of the tune, and **D.S.** to the segno. A pickup there is played again only if it completes the bar the player has come from.
- From there each part is played once, with its 2nd time ending and not its 1st.
- **al Fine** stops at the `Fine`. **al Coda** leaves at the `To Coda`, goes to the coda sign and plays from there to the end of the tune. A D.C. or D.S. by itself plays on to the end of the tune.
- From the coda sign on, repeats are played as written. If the sign is in the middle of a part, the rest of that part is played once.

In a tune with no D.C. or D.S. the other marks are drawn but change nothing in the playing.

If the marks do not make sense together, Quick Play does not play the score. The status bar names the part, line and bar, and gives the reason, such as `this says D.S., but there is no segno in the tune to go back to`. In a tune with a D.C. or D.S. these are refused:

- a D.S. with no segno;
- an al Fine with no `Fine`;
- an al Coda with no `To Coda` or no coda sign, or with the coda sign before the `To Coda`;
- a second segno, coda sign, `To Coda` or `Fine`, or a second D.C. or D.S.

The Community Edition draws the marks in a score that has them, but cannot add or remove one.

## Line heights

`Line heights` is under `Staff lines down the page` in the `Engraving` pane. It needs the Studio Edition.

| Choice | How tall each staff line is drawn |
|---|---|
| `Legacy` | The same fixed room above and below every line. This is how a score from an earlier version has always been drawn. |
| `Uniform` | Every line of a tune is as tall as its tallest line's marks need, so the lines stay evenly spaced. With several instruments, each instrument's lines are sized among themselves. |
| `Fit each line` | Each line is as tall as its own marks need. |

Once a score leaves `Legacy` it cannot go back: `Legacy` is no longer in the list. The staff lines stay where they were at the moment it leaves.

The gap between lines is set just below:

- In `Legacy`, `Staff line gap factor` adds or takes away space, as a percentage of the staff line's height.
- Otherwise, `Space between lines` is the clear space between the marks of one line and the next. `Space between instruments` is the same within one system.

`Distribute staff lines evenly` spreads the lines over the height of the page instead. The score then stays on one page and can hold only one tune.

![The same four lines drawn with Legacy, Uniform and Fit each line](images/v4/line-heights-compared.png){: width="897" }

## The page

The `Page` pane of `File` ▸ `Score Properties…` sets the paper.

| Setting | Choices |
|---|---|
| `Paper size` | `A4`, `A3`, `Letter` or `Legal`. |
| `Orientation` | `Portrait` or `Landscape`. |
| `Size`, under `Margins` | `Small`, `Medium`, `Large` or `Custom`. |
| `Values` | The `Left`, `Top`, `Right` and `Bottom` margins. Type in them when `Size` is `Custom`. The list beside them shows the figures in `mm` or `inches`. |
| `Binding` | `Off`, `Left edge` or `Top edge`, with a `Width`: extra room kept clear on that edge. |
| `Mirror margins on facing pages` | The binding room changes sides on alternate pages. |

![Score Properties, Page pane, with custom margins and binding on the left edge](images/v4/score-properties-page.png){: width="800" }

**The size of the music.** Right-click in the music and choose `Score` ▸ `Point Size`, then a size from 12 to 48. It applies to the whole score. In the Studio Edition, `Music font size` in the `Music Font` pane takes a figure of your own when the score uses a music font.

## How the music flows

A music area is the box on a page that holds a tune's staff lines. You do not normally place it. When a tune's lines do not fit on the page, the tune runs on to as many pages as it needs, and adding or deleting a staff line re-flows the score.

In the Community Edition a score keeps to the pages it has; running on to a further page is part of the Studio Edition. A score made in the Community Edition starts on one page, with its staff lines spread evenly down it. A score that already has several pages keeps them. A change that would need another page, such as one staff line too many, is not made, and the status bar says `That needs another page. Running on to a further page is part of the Studio Edition.`

- A part is kept together on one page where it can be. The lines of one system are never separated.
- A tune's header is never left by itself at the foot of a page. If the header and the first part do not fit, the tune starts a new page.

In `File` ▸ `Score Properties…`, under `Tunes`, each tune has two layout choices. `Start on a new page` makes the tune begin a fresh page. `Orientation` is `Inherit score default`, `Portrait` or `Landscape`, and a tune turned the other way from the page before it starts a new page.

### A page arranged by hand

A score with `Page arranged by hand` ticked, in the `Page` pane, is never re-flowed. Everything stays where you put it, and the score keeps to one page. A score from an earlier version opens this way if a tune has more than one music area on a page, or if text or a picture was placed on the page outside the header and footer.

On an arranged page you place the music areas yourself.

| To | Do this |
|---|---|
| Add a music area | Right-click on empty paper and choose `Insert Music Area`. It arrives holding one part. |
| Take hold of an area | Click on its edge, or inside it but not on the music. An outline with handles appears. |
| Resize it | Drag an edge or a handle. |
| Move it | Drag inside the outline, or use the nudge keys, with `Up` and `Down` as well. |
| Remove it | Press `Delete` while it is held, or right-click it and choose `Delete Music Area`. A tune keeps at least one. |
| Let go | Click inside it, or anywhere else. |

You can tick `Page arranged by hand` only while the score has one page and one tune. To untick it, first delete the extra music areas, and move loose text and pictures into the header or footer.

![A page arranged by hand with two music areas side by side, the right-hand one held and showing its handles](images/v4/arranged-page.png){: width="898" }

## This score, or every new score

Everything above that is in `File` ▸ `Score Properties…` belongs to the score in front of you and is saved in it. In the Studio Edition, `Settings` ▸ `New Score Defaults` has the same `Notation`, `Engraving` and `Page` panes for scores you have yet to make. `Page arranged by hand` and `Tunes` are not there. See [Score Properties](topic:score-properties) and [Settings](topic:settings).

Headers, footers, text and pictures are in [Text and Headers](topic:text-and-headers). Several instruments on a system, and the tenor's five-line stave, are in [Instruments and Staves](topic:instruments). For paper copies and files, see [Printing and Export](topic:export).
