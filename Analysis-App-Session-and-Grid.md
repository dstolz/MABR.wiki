# 🗂️ Analysis App: Session and Grid tabs

> **Analysis App guide:** [[Overview|Analysis-App]] · [[Session & Grid|Analysis-App-Session-and-Grid]] · [[Series|Analysis-App-Series]] · [[Trials|Analysis-App-Trials]] · [[Study|Analysis-App-Study]] · [[Batch, review & export|Analysis-App-Batch-Review-and-Export]] · [[Settings|Analysis-App-Settings]] · [[Keys|Analysis-App-Keyboard-Shortcuts]] · [[Internals|Analysis-App-Internals]]

## Session tab

The first thing to look at when a session opens, and where its inputs are decided.

![The Session tab](images/analysis-session.png)

**Condition matrix** (top left): one row per level, loudest at the top, and one column per series. Each cell is coloured by a measure you pick: clean sweeps, % rejected, −log10 p, split-half r or SNR. The cell shows its value, with ● (detected) or ○ (not) in the corner, or ■ □ when you overrode the detection. The final threshold is a green step line between the rows. Click a cell to select that condition in every tab. Double-click to open it on the Series tab.

**Files** (bottom left): every `.abr`, grouped by run, showing:

- whether it is used;
- its start time, stimulus and parameters;
- its sweeps and the rig's own rejections;
- its layout and ISI;
- its units, and Test Mode;
- why it is left out, if it is.

Unticking **Use** is *staged*. Nothing changes until **Apply** ("3 changes — Apply re-segments the affected conditions (≈5 s)"), and **Discard** forgets the changes. The buttons stage whole selections: *Use all*, *Only conventional*, *Only interleaved*, and *Skip short* (files with under half the median sweep count). The two *Only* buttons are live only when the session holds both kinds of run, and a refusal names the cause. The context menu does the same for one run group.

Some files are left out by themselves, each with its reason:

- a file at another sample rate than the session's majority;
- a Test Mode file beside real data;
- a copy of a file that is already in another folder of a pool.

**Acquisition modes.** A file holding one condition's continuous run is *conventional*. A file cut out of an intermixed run is *interleaved*: its 10 ms windows are stored back to back, with no pre-stimulus samples (see [Data Files](Data-Model-and-File-Formats)). A session holding both is analysed as **two series per frequency** by default, and the blue bar says so.

![A session holding tones and clicks, conventional and interleaved, on the Grid: one column per series](images/analysis-grid-mixed.png)

Pooling the modes changes the sweep count and the stimulus history. On real data it lowered thresholds by up to 31 dB, so pooling is a deliberate choice: **Settings ▸ Analysis Settings ▸ Signal ▸ Pool acquisition modes**.

Interleaved conditions are **windowed**. Each sweep's own window is filtered on its own, and their time axis covers only what the files hold, 0 to 9.917 ms at 12 kHz.

**Notes** (top right): the rig notes taken while the session was recorded, each shown once. Switch to *All notes* to see the whole notebook.

**Messages and summary** (bottom right): the warnings the analysis left, warnings first. The summary describes how the session was processed: the filters and their −6 dB corners, the acquisition modes, units, the settings profile and hash, the data fingerprint, and where the results file is. Two warnings name what the analysis had to leave out:

- **Non-finite samples.** A file holding NaN or Inf samples costs only the sweeps those samples reach. On a continuous trace that is every sweep whose window, widened by the filter's reach, holds one; in an interleaved file it is the one window that holds it. The condition's flags count the dropped sweeps, the warning names the files, and every other sweep is exactly what it would have been.
- **Zero variance.** A condition whose clean sweeps do not vary at all (a dead, all-zero channel, a digital loop-back, data written without noise) has nothing to test a response against. It is not tested: its p is empty, its measures that are ratios over the noise (F, SNR, Fsp, split-half r) are empty, and it is flagged "zero variance: the clean sweeps do not vary (a dead channel, or noiseless data)". The warning names the conditions, and the threshold methods ignore those levels, so a dead channel gives *insufficient* series, never a threshold.

**Overrides** (bottom right) apply to this session only. Leave a field empty for none:

- **Full scale** (V) and **Gain** correct files whose units were recorded wrongly or not at all. Applying either makes the session out of date from segmentation.
- **Time offset** (ms) and **Conduction delay** (ms) change only the latencies *reported*. The peaks are re-picked at once to record the new offset, and no pick moves: "Overrides saved — latencies now reported less a 0.3 ms latency offset (peaks re-picked, no pick moved; undo history cleared)." See [Sound conduction delay](Analysis-App-Settings#sound-conduction-delay).

## Grid

Every series of the session side by side, with levels stacked loudest at the top. It is the whole session at a glance, and the place most thresholds are judged.

![The Grid tab](images/analysis-grid.png)

- The **final threshold** is a green divider between the rows:
  - an interval sits halfway between its two levels;
  - **NR** above the top row means no response;
  - a divider under the bottom row means every level responded.
- The method's own threshold is a dashed red divider wherever your decision differs from it.
- Traces below the threshold are dashed grey. The selected condition is thick and amber.
- A level a series lacks says **not recorded**. It is never drawn as a flat trace.
- The right margin carries a note per trace: ● ○ detection, p, split-half r, SNR or n. It turns amber when a condition has fewer clean sweeps than **MinSweeps**.
- Each column says its vertical scale in words: "rows 3.2 µV apart" (a trace one row tall is that big), or "↕ 3.2 µV" in a narrow column.
- **Peaks** draws the wave picks: ▲ peaks and ▼ troughs, in the wave colours, never below threshold.
- **Significance** shades the samples the permutation test found significant.
- **Compare with** overlays another analysed session of the same animal in grey dash-dots.

The strip sets the time window, the scale (*per column*, *global*, *fixed µV*), the polarity (balanced, +, −, difference), an SEM band and the annotation. Click a trace to select it, and double-click to open the Series tab on it. The threshold keys work here too (`a t i x c d`, Alt+↓), and each column's green divider can be **dragged** to set that series' threshold, exactly as on the Series stack (see [Setting the threshold with the mouse](Analysis-App-Series#setting-the-threshold-with-the-mouse)).
