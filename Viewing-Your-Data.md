# 📊 Viewing Your Data

> **Track:** 🧑‍🔬 End user · The windows you watch and measure in: the live plot while a run streams, the trace organizer and inspector for finished conditions, and the session notebook you write in as it happens.

Two more windows have their own page: the **online analysis** window (one metric plotted across your conditions while they accumulate) and the **progress monitor** (how much of the schedule is done). See [[Online Analysis|Online-Analysis]].

## Which windows open, and where 🪟

At **Start** or **Preview**, MABR opens the windows you asked for and lays them out beside the main window. Nothing but the main window opens at launch, because there is nothing to watch until a schedule is running. The choice is **Settings ▸ Windows to open at Start**, one tick per window. It is remembered per rig and is saved in a configuration file. By default only the **Live plot** and the **Trace organizer** are ticked.

A tick opens or closes nothing when you click it. It only says what the *next* Start should bring up. Two rules override it:

- The trace organizer only opens at Start while **Settings ▸ Send blocks to trace organizer** is on. With that off, nothing would ever arrive in it.
- A **stimulation-only** run opens the progress monitor and nothing else, because nothing is recorded that could be plotted. See [[Special Modes]].

Every window remembers its position and size across sessions, and is pulled back onto the screen if the monitor it was on has gone. A saved configuration also carries the layout, so loading one moves the open windows to where they were when it was saved.

### The toolbar

The row of buttons under the main window's menus opens or raises each window:

| Button | Opens |
| --- | --- |
| Trace on axes | **Live plot**: raises it, or builds a fresh one if it was closed |
| Three rising points | **Online analysis**: a *new* window on every press ([[Online Analysis\|Online-Analysis]]) |
| Stack of traces | **Trace organizer** |
| Loudspeaker | **Stimulus viewer** (the loaded bank, not the data; see [[Designing Stimuli]]) |
| Three part-filled bars | **Progress monitor** ([[Online Analysis\|Online-Analysis]]) |
| Notepad | **Session notes** (below) |
| Three cascaded windows | **Bring all MABR windows to the front** |
| Pin | **Keep the MABR window on top** of other windows (remembered per rig) |
| Question mark | This wiki |

**Bring all to front** raises every MABR window, restoring any that were minimized, and gives focus back to the main window last. That includes windows the main window does not own, such as an inspector opened from the organizer or a static copy of an analysis plot. The notes, bring-to-front and pin buttons are **never disabled**. You are most likely to lose a viewer behind another program during a run, which is exactly when the other controls are locked.

> 🧭 **No zoom toolbar on the plots.** MATLAB normally shows zoom/pan icons when the pointer enters an axes. MABR switches them off on every plot it draws. The live views rescale themselves many times a second and would fight a zoom you had set. The windows that need interaction have their own controls instead: the trace organizer's toolbar and keys, and scroll-to-zoom in the trace inspector.

## Live Plot 📈

The run being recorded *right now*. A blocked run gives you one condition; an interleaved or shuffled run gives you every condition it mixes, each averaged on its own.

![The Live Plot in the grid layout, a Frequency × Level run](images/live-plot.png)

### Latest sweep

Across the top, on its own axes, is the most recent single sweep. This is your electrode monitor: a sweep that is railing, flat, or dominated by 60 Hz means the preparation needs attention. It turns **red** when that sweep was rejected as artifact. While rejections are happening, a red `N rejected (x%)` appears in its top-left corner. Nothing is shown there while every sweep is kept. The title gives the sweep count (`Latest sweep (128 / 512 sweeps)`), and in a mixed run it also names the condition the sweep came from.

The latest sweep has its own axes because one sweep is tens of times the size of an average. It keeps its own scale in every amplitude mode, and that scale moves in **1-2-5 steps** (…, 10, 20, 50, 100 µV, …) rather than following each sweep's peak. A scale that followed the peak would make every sweep look the same size, which hides the one thing you watch a raw sweep for: is this one bigger than the last? The scale steps **up** as soon as a sweep would not fit. It steps **down** only after the smaller step has been enough for about three-quarters of a second, so one large sweep does not leave the axis shrinking back over the quiet ones after it. It starts fresh at each new run.

The subtitle under it names the display filter chain in force, so a filtered view is never mistaken for the raw signal.

### Running means

Below the latest sweep is **one running average per condition the run presents**, built only from the sweeps that passed the artifact criterion. It is mostly noise at first. Then the time-locked response emerges as the background averages away.

**Conditions are named by their parameters.** A bank rarely varies along one dimension; the usual ABR run is a Frequency × Level grid. So the averages are:

- **labelled** by the parameters your bank varies (`8 kHz, 30 dB`, rather than a raw stimulus ID). A parameter that is the same everywhere in the bank never appears. A blocked run's single mean gets the same name in its axes title (`8 kHz, 30 dB — mean of 512 sweeps`).
- **ordered** by those parameters, not by the order the schedule presented them in, so a level series reads as a series.
- **grouped** by one parameter. Each group gets its own colour, and its members shade from pale to full along the other parameter, so a level series looks like a series rather than five unrelated colours.

A bank with no parameters, only IDs, is shown the way it always was: labelled by ID, in presentation order.

### The four layouts

| Means | What you get | Use it when |
| --- | --- | --- |
| **Overlaid** | Every average on one axes, with a legend (up to 12) | Comparing a few conditions directly |
| **Separate** | One small panel per condition, titled with its name and running sweep count | Many conditions, or conditions of very different sizes |
| **Grid** | One tile per condition: groups across the columns, the other parameter up the rows with the largest at the top. A missing condition leaves a hole where it belongs | A Frequency × Level run. This is the live version of the grid the offline analysis draws |
| **Stacked** | One axes per group, its conditions offset into a stack and named on the y axis | Reading a threshold series as it fills in. The y-axis labels *are* the condition names, so no legend is needed |

![The Live Plot in the stacked layout, with SEM bands](images/live-plot-stacked.png)

### The control strip

| Control | What it does |
| --- | --- |
| **Means** | *Overlaid* · *Separate* · *Grid* · *Stacked*, as above |
| **Group** | The parameter the conditions are grouped by. *Auto* uses Frequency when your bank varies it, otherwise the parameter with the fewest distinct values (so a grid comes out wide and short). *None* turns grouping off, or you can pick a parameter by name. The menu lists only the parameters this bank varies. A run that varies just one parameter is left ungrouped, because that one parameter *is* the series |
| **Time (ms)** | The displayed window, **−2 to 10** by default. Negative time is the pre-onset baseline, which shows what "no response" looks like on this preparation today. Widening it past what was recorded stops at the recorded edge |
| **Amp** | *Auto (each)*: every mean scaled to its own peak, useful when levels differ by 40 dB. *Auto (shared)*, the default: one scale for all, which is the only way to see an amplitude difference between conditions. *Manual*: pinned to the ± value in µV you type beside it, so nothing moves between refreshes. Overlaid means share one axes, so *each* acts as *shared* there. In **Stacked**, the same choice sets the spacing between traces |
| **Analysis…** | Opens another [[online analysis window\|Online-Analysis]]. Watching the traces is often when you start wondering whether the response is growing with level |

### Error bands (right-click)

Right-click the means and choose **Error band**. Each average gets a shaded band in its own colour:

| Choice | Shows | Read it when |
| --- | --- | --- |
| **None** | Nothing (the default) | |
| **± 1 SD** | How much a *single sweep* varies | You want the noise floor. It does **not** shrink as sweeps accumulate, because it describes the recording, not the average |
| **± 1 SEM** | How precisely the *mean* is known | You want to know whether the average has settled. This is the band that visibly tightens as the run goes on |
| **90 / 95 / 99% confidence** | The confidence interval for the mean (Student's t) | You want a stated criterion. The t distribution keeps it honest over the first few sweeps |

A condition with fewer than two clean sweeps gets **no** band, not a band of zero width, which would claim a precision nothing has shown yet. The y label names the statistic (`Mean ± 1 SEM (µV)`), or in *Stacked* the axes title does, so a screenshot is never ambiguous.

SEM and confidence bands are included in the amplitude scaling, so turning one on widens the axes to fit it. An SD band deliberately is **not** included, and will run off the axes. On an ABR the spread of single sweeps is tens of times the average, and scaling to it would flatten every mean to a line. The band running off the axes is the SD band doing its job, not a bug.

### What it remembers

The layout, grouping, time window, amplitude mode and manual limit, and error band are **remembered between sessions**, so the next live plot opens looking the way you left the last one. Only your own choices in the strip and the right-click menu are saved. They are also part of a saved configuration.

The plot refreshes about 20 times a second and clears at the start of each run. What it shows about artifacts is a *preview* of your criterion applied as sweeps arrive. The verdict that reaches the file is made when the condition finalizes.

> 🧭 **The correlation bar has gone.** Earlier versions drew an onset-contrast correlation bar beside the latest sweep. It has been removed from the view. The correlation is still computed, still drives the **Correlation Threshold** advance criterion, and is still shown as `r =` in the Run panel. See [[Running an Experiment]].

Developer details: [[mabr.ui.LivePlot|mabr.ui.LivePlot-Class-Reference]].

## Trace Organizer 📚

Every finished condition stacked on one time axis, which is how a level series is read:

![The Trace Organizer](images/trace-organizer.png)

Leave it open during a run and it fills in as each block completes, without taking focus. This depends on **Settings ▸ Send blocks to trace organizer** (on by default). With it off, the organizer opens **empty** when you press its button, which is what you want for loading a saved `.torg` view, and an organizer already open stops receiving blocks but keeps the traces it has. You can change the setting mid-run.

Each trace is the condition's mean, with artifact-flagged sweeps excluded, and is labelled with its stimulus ID. A per-trace gain is shown on the label (`x4`) when it is not 1×. Closing the window keeps the traces, and the toolbar button brings them back.

Every command is reachable three ways: the menu bar (**Amplitude**, **Spacing**, **Traces**, **Band**, **Peaks**, **File**), the right-click menu, and the keyboard. Press `F1` for the full list:

| Key | Action |
| --- | --- |
| `Up` / `Down` | Amplitude of the selection (or of all traces, when nothing is selected) |
| `Shift+Up` / `Shift+Down` | Stack spacing |
| `Ctrl+Up` / `Ctrl+Down` | Move the selected trace up or down the stack |
| `0` / `n` / `r` | Reset gain · per-trace vs. common normalization · restack evenly |
| `a` / `Esc` | Select all / none |
| `l` | Show or hide the stimulus ID labels |
| `p` / `c` | Mark peaks · clear markers |
| `b` | Cycle the error band |
| `i` | Inspect the selected trace (same as double-click) |
| `h` / `Delete` | Hide/show · remove the selection |
| `Ctrl+N` | Session notes |
| `Ctrl+S` / `Ctrl+O` | Save · load the view |

**Error bands** work here too, from the **Band** menu: ± 1 SD, ± 1 SEM, 90/95/99% confidence, or a **bootstrap interval** (a percentile bootstrap of the mean, which assumes nothing about the distribution of a sweep). The sweeps travel with each trace from a finished block, so you can change the band after the fact, including on a reloaded view. A trace without its sweeps (from an older `.torg` file) simply has no band. Bands are left out of the shared normalization, so use the spacing controls if they crowd each other.

**Save/load** (`Ctrl+S` / `Ctrl+O`) writes a `.torg` file holding the waveforms, their sweeps, *and* the complete display state: gains, order, colours, markers, spacing, band settings, and the session notes. A view you laid out comes back exactly. Markers are stored as sample positions, so they survive rescaling. Older `.torg` files still load; they just lack the fields added since.

**Notes are shared.** The organizer's notepad button, **File ▸ Session notes…**, and `Ctrl+N` open the *same* notebook as the main window's, so a note written while looking at a trace goes into the same log and the same files. A standalone organizer (opened with no acquisition running) has its own notebook, and loading a `.torg` into it brings that file's notes with it. An organizer attached to a live session will **not** let a loaded view replace the notebook you are still writing in. The status line tells you the file's notes were not adopted.

Drag a trace up or down to reorder it. When reading a level series, amplitude shrinks and peaks shift later as level falls, and the lowest level with a repeatable waveform is the visual threshold. For an objective threshold, see [[Analyzing Your Data]].

Developer details: [[mabr.ui.TraceOrganizer|mabr.ui.TraceOrganizer-Class-Reference]].

## Trace Inspector 🔬

**Double-click a trace** (or press `i`, or use **Peaks ▸ Inspect trace…**) to measure it. The stack scales every trace to one shared scale, which is right for reading a series but useless for measuring. The inspector shows one trace at full size, in microvolts:

![The Trace Inspector](images/trace-inspector.png)

**Waves are table rows**: a name, a search window in ms after onset, and Peak or Trough. Waves I–V come pre-filled, and your edited windows are remembered for next time.

- **Opening it detects peaks automatically**, but only for waves not already placed. You see picks straight away on a new trace, and nothing you placed earlier is recomputed without your asking.
- **Auto-detect** (`a`) recomputes *every* enabled wave. Use it to re-find a wave after widening its window. Detection picks the most prominent peak in the window. A window with no turning point still reports its best sample, so a wrong window shows up as a wrong number rather than a blank.
- **Click** the trace with a row selected to place that wave; it snaps to the nearest peak within the Snap distance. **Drag** a marker anywhere. It may leave its window, because the window only tells Auto-detect where to look. Nudge with `Left`/`Right` (`Shift` = 10 samples). `Delete` clears the selected wave and `c` clears them all.
- **Smooth** smooths the view *and* the detection together, so you never pick peaks off one signal while looking at another. The raw trace stays drawn underneath, and nothing smoothed is ever stored.
- **Scroll** to zoom the time axis, and press `f` to fit it again.

The table shows latency and amplitude per wave, and the summary underneath gives interpeak intervals (I–III, III–V, I–V). **Copy table** puts the numbers on the clipboard for a spreadsheet.

**Apply & Close** (`Enter`) writes the markers onto the organizer's trace, and they are saved with the `.torg` view. **Cancel** (`Esc`) writes nothing. Reopening a marked trace loads its markers into the table, so a second pass edits the first.

Developer details: [[mabr.ui.TraceInspector|mabr.ui.TraceInspector-Class-Reference]].

## Session Notes 📝

A notebook for what happened *while* it happened: "ear plug slipped", "impedance 3.2 k", "animal moved". The alternative is reconstructing it afterwards from file timestamps. Open it with the **notepad** button on the main window's toolbar (or in the trace organizer). It is never disabled, because the moments worth noting are usually the busy ones.

![The session notebook](images/notes.png)

Type in the field at the bottom and press **Enter** (or **Add**). Each note is stamped with **where in the experiment** it was taken, not just the time:

```
[09:03:11] impedance 3.2k on both electrodes
[R02 S0128 09:17:05] ear plug slipped
```

A note taken during a run carries the run number and the sweep count *within that run* (the same number the Run panel shows). A note taken while nothing is acquiring carries only the time, since there is no run to name. You can take notes before the first Start; the notebook exists from the moment MABR opens.

**Where the notes go:**

- **Into every file the session writes, in full**: each `.abr` (`ABR_Data.Notes`), each `.stimlog`, and each saved `.torg` view. Each file carries the whole log as it stood when the file was written, so no file depends on another, and a session recovered from one surviving `.abr` still has its notebook.
- **Into a plain-text journal**, `<subject>_Notes_<yyMMddTHHmmss>.notes` in the output folder, rewritten on every note from the first real **Start** onwards. It is plain text on purpose: it exists to survive a crash, and you can open it in any text editor without MATLAB. A **Preview** writes no journal (Preview writes no files at all), and neither does a run with no output folder. The notes are still kept, and still go into any file a later real run writes.

**Right-click the log** for:

- **Editable**: the log is read-only until you tick this, so you cannot type into the record when you meant the entry field. Tick it to fix a typo in a note taken one-handed at the bench. Each edited line keeps its original stamp. The setting is remembered.
- **Copy All**
- **Clear Notes…** (asks first)

Any number of notebook windows can be open on one session, such as the main window's and the organizer's, and they stay in step: a note committed in one appears in the others.

Notes are data, not settings, so they are **not** saved in a configuration file.

Developer details: [[mabr.ui.Notes|mabr.ui.Notes-Class-Reference]] (the window) and [[mabr.data.SessionNotes|mabr.data.SessionNotes-Class-Reference]] (the store, stamps, and journal).

## Stimulus Viewer 🔊

Not a data viewer: the loudspeaker button inspects the *loaded bank*, showing each entry's waveform, magnitude spectrum, and parameters, with overlaid spectra sharing one 0 dB reference. See [[Designing Stimuli]].

---

⬅️ [[Running an Experiment]] · ➡️ **Next:** [[Online Analysis|Online-Analysis]] · [[Analyzing Your Data]]
