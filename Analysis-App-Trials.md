# 🧫 Analysis App: the Trials tab

> **Analysis App guide:** [[Overview|Analysis-App]] · [[Session & Grid|Analysis-App-Session-and-Grid]] · [[Series|Analysis-App-Series]] · [[Trials|Analysis-App-Trials]] · [[Study|Analysis-App-Study]] · [[Batch, review & export|Analysis-App-Batch-Review-and-Export]] · [[Settings|Analysis-App-Settings]] · [[Keys|Analysis-App-Keyboard-Shortcuts]] · [[Internals|Analysis-App-Internals]]

One condition's single sweeps, looked at one by one. Single sweeps exist only in raw data. A session opened from its results offers **Load raw data** first.

![A session opened from its results offers Load raw data](images/analysis-trials-results-only.png)

The top of the tab names what you are looking at: the **Series** dropdown lists every stimulus series of the session, and beside it the series and level on show are written in large type. Picking another series keeps the level nearest the current one. The level still follows the selection made anywhere else in the app (the arrow keys, the Grid, the Series stack).

![The Trials tab on one condition](images/analysis-trials.png)

- **(a) Image**: time across, one row per sweep, in acquisition order or sorted by a feature. An artifact shows as a stripe. Red ticks mark rejected sweeps, grey lines mark file boundaries, and a mark shows where a rig note was written.
- **(b) Mean**: the balanced mean with an SEM or 95% bootstrap band, and the **± reference** in grey. The ± reference is the same sweeps with balanced signs, so the response cancels and what is left is the noise the mean still holds.
- **(c) Feature**: one quality number per sweep against sweep order, time or block. The feature is RMS, peak-to-peak, max |x|, or template amplitude/r. Rejected sweeps are red, with a running median, the *Reject above* line and the selection. The template amplitude (each sweep's projection on the average of the others, scaled to a mean of 1) is empty for every sweep of a condition whose average holds no clear response, since scaling by noise gives meaningless numbers; use the template r there.
- **(d)** One of three panels:
  - convergence: RN against N, log-log, against the 1/√N an average that works follows, with the SNR (dB) against N on the right axis;
  - the split-half r over random partitions, with its *partition 2.5–97.5%* range (a statement about this dataset's halves, never a confidence interval);
  - the permutation test's t map and null distribution, while the null is in memory.

Click a sweep to select it. Shift+click extends the selection in the order shown, Ctrl+click toggles one sweep, and a drag on the feature plot selects a range. **r** rejects the selection and **Shift+R** restores it. The condition is re-tested, and the status line says what changed (p, threshold, peaks). **Reject above** rejects every sweep over a value, in this condition or in every level of the series. **Clear manual rejections** drops your decisions.

Rejections are *flags*: no sweep is ever deleted, and every one is undoable.
