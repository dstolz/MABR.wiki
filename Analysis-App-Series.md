# 📉 Analysis App: the Series tab

> **Analysis App guide:** [[Overview|Analysis-App]] · [[Session & Grid|Analysis-App-Session-and-Grid]] · [[Series|Analysis-App-Series]] · [[Trials|Analysis-App-Trials]] · [[Study|Analysis-App-Study]] · [[Batch, review & export|Analysis-App-Batch-Review-and-Export]] · [[Settings|Analysis-App-Settings]] · [[Keys|Analysis-App-Keyboard-Shortcuts]] · [[Internals|Analysis-App-Internals]]

For the methods themselves (what each decides from, the descending rule, censoring), see [[Threshold methods|Analysis-App#threshold-methods]] on the overview page.

One level series at a time, such as "Tone 8 kHz" (see [What a series is](#what-a-series-is)). This is where a threshold is decided and the waves are picked.

![The Series tab, Threshold side](images/analysis-series.png)

**Left:** every series, with:

- its decision glyph: ✓ accepted, ✎ manual, ∅ no response, ≤ all respond, ✕ excluded, ⚑ flagged and not reviewed;
- its name, shortened for the column: ⧉ marks an interleaved series, and a stimulus word every series shares is left out ("8 kHz ⧉");
- the final threshold and the method's fit (the fit's interval is in the decision line on the Threshold side);
- short flags: NM non-monotone, W wide CI, X extrapolated, LS low sweeps, IS isolated detection, MA miss above, FC fit changed since review.

A series opens at the level you last used in it, else at the level next to its threshold.

**Centre:** the level stack. The selected level is black. Detected levels are dark grey, undetected ones light grey and dashed. The final and fit dividers are the Grid's, and the wave picks are drawn on the traces. The green divider has a small grip (◁) at its right end and can be dragged to set the threshold (see [Setting the threshold with the mouse](#setting-the-threshold-with-the-mouse)); the strip under the stack starts with that reminder. The wave search windows are shaded on the selected level: where the tracker looks for each wave at that level. A **scale bar** in the top-left corner gives the amplitude: a 1-2-5 number of µV, at most 0.8 of the row spacing. With **Normalise** on, the traces share no scale, and the corner says "each trace to its own peak".

**A series with one level** is shown like any other, with its list row, trace, peaks and cursor. It cannot have a threshold, so a banner above the stack and the evidence plot both say "Only one level was recorded — no threshold can be estimated", and only **Exclude** and **Note…** stay among the threshold buttons. Its peaks are curated as usual.

**Right:** two sub-tabs, Threshold and Peaks.

## What a series is

A **series** is the set of conditions that share everything but the level: one stimulus, one acquisition mode, and one value of each other parameter the bank varies. Each series gets one threshold, read along its levels.

- A Frequency × Level tone bank gives one series per frequency, such as `Stimulus=Tone|AcqMode=conventional|Frequency=8` (the condition key without the level).
- A click has no frequency, so a session that also holds clicks adds **one series per click stimulus**: `Stimulus=ClickTrain|AcqMode=conventional`.
- A session holding both acquisition modes has a conventional and an interleaved series per frequency. **Pool acquisition modes** (Settings ▸ Analysis Settings ▸ Signal) merges each pair into one *pooled* series.

**The level parameter** is the one a series runs along. Left *(automatic)*, it is found by name: Level (stimgen's SoundLevel is read as Level), then Intensity, dB or Attenuation. Failing those, it is the only numeric parameter that varies. A session where none can be told has no series, and its messages say so. A parameter named like Attenuation runs the other way, quieter as it grows, and is fitted descending.

**Thresholds along another parameter.** Three settings on **Settings ▸ Analysis Settings ▸ Thresholds** decide the series:

| Setting | What it does |
|---|---|
| Level parameter | the parameter a threshold is read along. The list offers the session's parameters; *(automatic)* is the rule above. |
| Group series by | the parameters that make one series, comma separated. Empty (the default) means Stimulus, AcqMode and every parameter but the level parameter. Stimulus and AcqMode are always added to a list you type (see below). |
| Level direction | *Automatic* (descending for an Attenuation axis), *Ascending (louder up)* or *Descending (attenuation)*. |

For example, to read a threshold along frequency at each level, set **Level parameter** to `Frequency` and **Group series by** to `Level`. Each level then becomes a series, such as `Stimulus=Tone|AcqMode=conventional|Level=60`, fitted across the frequencies.

- **A series never mixes stimuli or acquisition modes.** Stimulus and AcqMode are always part of a series, whatever you type: a list that leaves them out has them added, in key order. AcqMode is not added when **Pool acquisition modes** is on, since the pooled runs are then one mode. When an added column actually varies, the session's messages say so: "Series grouped by Stimulus, AcqMode, Level: Stimulus and AcqMode added to the GroupBy given, since a series never mixes stimuli or acquisition modes." The settings summary reads "series by Level (and Stimulus and AcqMode, always)". So `Group series by = Frequency` gives exactly the default series, and their decisions stay where they were.
- A stimulus without the level parameter cannot be fitted along it. A click, read along Frequency, gives series of one condition each, reported *insufficient*.
- **A dead or flat channel.** A condition whose clean sweeps do not vary (an all-zero input, a digital loop-back, data written without noise) is not tested, and is flagged "zero variance" (see [Zero variance](Analysis-App-Session-and-Grid#session-tab)). Its level is left out of the series with the reason ("level ignored at 60 dB: zero variance (the clean sweeps do not vary)"), in the fit and in **Compare methods** alike, so a series recorded on a dead channel is *insufficient*, never a threshold.
- A Level parameter that is not a sound level is labelled in its own unit wherever a level is shown: kHz for Frequency, no unit for any other parameter (never "Frequency (dB)").

These are *thresholds* settings, like the method: the open session is re-fitted at once, and other sessions become out of date. Changing them changes the series keys, so the decisions on the old series are **archived**, not lost. They come back, by key, when the old grouping is set again.

## Curation and review

The fit is a proposal. Each button records a **decision**, which is undoable. Your name (Settings ▸ Analyst Name…) and the time are stamped on it:

| Button | Key | Decision |
|---|---|---|
| Accept fit | `a` | the method's threshold, as fitted |
| At selected level | `t` | manual: the selected level is the lowest with a response (an interval below it) |
| Value field + Set | | manual: exactly this value (labelled in the level axis' unit; a value outside the levels tested is refused, and the message names No response or All respond) |
| No response | `i` | right-censored at the loudest level |
| All respond | Alt+↓ | left-censored at the quietest level |
| Exclude | `x` | out of every analysis; the note editor opens for the reason |
| Clear | `c` | back to no decision |
| Note… | Ctrl+N | a note on this series |

**d** cycles the selected level's detection between *auto*, *response* and *no response*. An override counts as a reviewed level, and the threshold is re-fitted at once.

### Setting the threshold with the mouse

The green divider is a handle as well as a mark. Drag it on the **Series** stack, or in any **Grid** column, to put the threshold where you see it:

| Drop the divider | Decision | The same as |
|---|---|---|
| between two levels | manual: the louder of the two is the lowest level with a response. The threshold is the interval between them, its point set by the **Interval convention** (the midpoint by default), so the divider **snaps** half way between the two traces | **t** on the louder level |
| between two levels, **Alt** held | manual: exactly the value at the pointer, to 0.1 dB | the value field + **Set** |
| above the loudest level | no response (right-censored) | **i** |
| below the quietest level | all respond (left-censored) | **Alt+↓** |

- **Finding it.** The divider has a small green grip (◁) at its right end, and the pointer turns into the up-down resize arrows within a few pixels of it. A series with no final threshold yet (excluded, or a method that could not fit) shows a **hollow** grip, on the fit's dashed red line or half way up the stack, to drag from. A series of one level, or one not analysed, has none.
- **While dragging,** the divider follows the pointer and shows where a release would put it, with a readout beside it ("Threshold 37.5 dB SPL", "No response (> 80 dB SPL)"). On an attenuation axis, where a larger number is quieter, the readout writes the bound in the axis' own numbers, as the series list does: "No response (≤ 0 dB)", "All respond (> 80 dB)". The method's own threshold stays in view as the dashed red line, the reference you are moving from. The status line gives the whole decision, and on the Series tab the readout also appears above the stack. Alt can be pressed or let go during the drag.
- **Esc** during the drag cancels it, and nothing changes. **Ctrl+Z** undoes a release like any other decision.
- **Nothing is asked.** A release makes the same Model call as the matching button. It is one undo step, saved at once, stamped with your name and the time, and written to the session's edit log as a `setDecision` with the decision and its value. Blind review hides nothing it needs. A release that changes nothing, because the series already has that decision, records nothing.
- **Clicks still work.** A press on the divider that is let go without moving is an ordinary click: it selects the level (or, on the Grid, the condition) under it. A press anywhere else behaves as before. On the Series stack a selected wave point within 8 px of the press keeps its own drag. On the Grid a double-click on the divider still opens the Series tab. Right-click still opens the context menu.
- **On the evidence plot** of the Threshold sub-tab, the same rules run along the level axis: drag its green line sideways, or click (or drag) in the band of sweep counts along its bottom to put the threshold where the click lands. Beyond the loudest level is no response, below the quietest all respond.
- On the Grid, the divider can be dragged only while the **Threshold** layer is shown.

**Decisions survive re-analysis.** They are stored by series key, not by row, so a re-analysis with other settings keeps them. There is one exception. An **accepted** fit that moves by more than half a level step loses its acceptance: the decision goes back to undecided and the series is flagged **FC** (*fit changed since review*), so you look again. Changing how series are grouped archives the decisions, and returns them when the grouping comes back.

**Review state.** "Reviewed 5/7" in the header counts series with a decision. **f** goes to the next series that needs review, in this session or the next. A series needs review when it has no decision yet or carries a flag. **Shift+F** goes back.

**Compare methods** lists every built-in method's answer for the series, under short method names (the full ones in its tooltip) with the status in words.

**Suthakar & Liberman…** opens a window showing the series as Suthakar & Liberman 2019 analysed it, their Figs. 2 and 3, beside the `suthakar-liberman` method's own answer. It needs the measures (the next-louder correlation) and more than one level. The window has three plots:

![The Suthakar & Liberman window](images/analysis-suthakar-liberman.png)

- **Correlograms:** each level's average against the next-louder level's, by lag (xcov 'coeff'). Lag 0, the paper's, is dotted; the method's lag allowance, 0 to **Next-louder correlation lag**, is shaded.
- **Sigmoid** and **Power law:** r at lag 0 against level, with the paper's two fits (`sigm_fit` with its curve's 95% confidence band, and `power2` with its 95% prediction band) and the 0.35 criterion. The fit the paper's decision tree chooses carries the threshold arrow with its interval. The method's own r, at the best lag, is drawn as grey rings, and its threshold as a grey line.

Beneath the plots, a sentence gives the path through the tree (A–D) and why, then the method's answer. The window follows the series selected on this tab and changes nothing. On a series whose waves shift by several samples between levels, lag-0 r can stay under 0.35 at every level, so the paper's tree says "no response" (path D) while the method, allowed a lag, finds a threshold. That disagreement is the reason the method allows a lag.

**Evidence** plots what the method decided from:

- for a p-method: detections, and −log10 p against its α line;
- for a graded method: the metric against its criterion, with the fitted curve.

The final value is green and the fit red. Arrows mark censoring. Each level's clean sweep count sits in a band of its own along the bottom, clear of the markers.

**Audiogram.** At the foot of the Threshold sub-tab, this session's final thresholds are plotted against frequency on a log axis, so a threshold decided in one series is seen beside its neighbours:

- one line per stimulus and acquisition mode, when the session has more than one, each named at its last point;
- ▲ for no response, drawn at the loudest level, and ▼ for all respond, at the quietest;
- the selected series ringed in black.

A series has a place on it only when its level axis is a sound level and all its conditions are at one frequency. Any other series is listed beneath the plot with its threshold:

- a series with no frequency, such as a click: "ClickTrain · conventional: 96.2 dB SPL";
- a series whose conditions span several frequencies (a **Group series by** that leaves Frequency out): "Tone (4 frequencies): 35 dB SPL".

When the **Level parameter** is not a sound level (set to Frequency, say), there is no audiogram at all. The note begins "No audiogram: these thresholds are along Frequency, not a sound level." and lists every series. A session in which no series has a frequency (clicks or noise only) shows no empty axes, only the note, in larger type. The Study tab's **Thresholds** sub-tab draws the same plot across subjects and timepoints.

## Peaks

Waves I–V are picked on the loudest level and tracked down the series. Each wave has a search window, written in ms **re the timing pulse** (the recording's own time, which a conduction delay never moves) for 16 kHz, and moved 0.15 ms later per octave below it. The defaults are rodent windows: I 1.0–2.0 ms, II 1.8–2.8, III 2.6–3.6, IV 3.4–4.6, V 4.2–5.6.

![The Series tab, Peaks side](images/analysis-series-peaks.png)

On the loudest level each wave is searched in its own window, where the most **prominent** peak leads and the window's centre only breaks near-ties. Going down in level, the tracker expects each wave a little later than at the level above, by the wave's own latency shift: 0.015, 0.018, 0.020, 0.025 and 0.030 ms/dB for I–V. It searches from 0.1 ms before the louder pick to 0.15 ms after the expected point, and here the track leads. A wave's window ends 0.3 ms (the minimum separation) before where the next wave is expected. The waves of a level are then **assigned together**: the candidates go to the waves in the order that scores best overall, and a wave may go without. So a wave missing at one level cannot take the next wave's peak.

A pick is *detectable* when its prominence is at least 4 × the residual noise RN (Settings ▸ Peaks ▸ **Detectable prominence (× RN)**). This is a size criterion, **not a detection test**: a pick is the best of several local maxima, so a pick on noise alone is routinely 2–3 RN prominent. Judge whether there is a response by the threshold. Picks below the final threshold are kept and marked *below threshold*. They are left out of the I/O and latency measures.

| Key | What it does |
|---|---|
| 1–5 / Shift+1–5 | select wave I–V's peak / trough |
| click in the selected level | move the selected point to the nearest extremum (snap) |
| press on a marker and drag | place it exactly where you let go |
| Alt+← / Alt+→ (or Shift) | nudge one sample |
| ← / → | next candidate extremum while a point is selected (else the series) |
| Delete / Shift+Delete | the wave is absent here / here and at every quieter level |
| Backspace | back to the automatic pick |
| p | auto-pick the series again |
| u / Shift+U | re-track from the selected level down, keeping / overwriting manual picks |

A manual pick at one level moves the picks below it only when you re-track (**u**). An absent mark survives re-analysis, like every peak edit.

The **Peaks** sub-tab shows a matrix of latency, P–N amplitude or baseline–peak amplitude per level and wave. Manual picks are bold, absent ones show "—", and picks below threshold are grey italic. Under the matrix is an I/O or latency–intensity plot. Its buttons:

- **Bootstrap CIs** loads the raw data and adds standard-error columns.
- **Use current picks as wave windows** writes this series' picks back as the project's wave windows, in the recording's time like every window (a conduction delay does not shift them). The windows belong to the whole project, so when other sessions are up to date the app first says how many will become out of date, and asks. It is one undo step: Ctrl+Z puts the old windows back, and the sessions made with them are up to date again.
- **Waves…** edits the windows, adds a wave, or switches one off.
