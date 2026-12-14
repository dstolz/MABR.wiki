# 📊 Analysis App: the Study tab

> **Analysis App guide:** [[Overview|Analysis-App]] · [[Session & Grid|Analysis-App-Session-and-Grid]] · [[Series|Analysis-App-Series]] · [[Trials|Analysis-App-Trials]] · [[Study|Analysis-App-Study]] · [[Batch, review & export|Analysis-App-Batch-Review-and-Export]] · [[Settings|Analysis-App-Settings]] · [[Keys|Analysis-App-Keyboard-Shortcuts]] · [[Internals|Analysis-App-Internals]]

The other tabs look at one session; the Study tab compares them. It is built from the results files alone, so a study of forty sessions opens in a moment. It is off during blind review.

**Sessions** sub-tab: every session, with *In study*, *Timepoint*, *Group* and your own columns editable in place. Values are coerced to an existing level: "baseline " becomes "Baseline", and the status line says so. The table also shows each session's stimuli, the number of stimuli presented, the duration of the recording (first start to last end; a pool's is the sum of its sessions'), status, review count, processing, noise, rejection, fewest clean sweeps, units and settings hash. A hash that differs from the rest is highlighted. Six dropdowns above the table filter the rows — *In study*, *Subject*, *Day*, *Group*, *Stimuli* and *Status*, each offering the values the study holds, narrowing together, with *Clear filters* to undo them. *Sort by* and *then by* order the rows by any column, ascending or descending, and are remembered; clicking a column header does not sort (the table is ordered by the window so every edit and selection stays with its own session).

![Study ▸ Sessions](images/analysis-study-sessions.png)

Below it is the subjects table. Edit a subject's comment from its right-click **Edit comment…**: no note is typed into a table cell. The buttons above the table do the rest:

![Timepoint order…](images/analysis-levels.png)

- **Add column…** / **Remove column…**;
- **Timepoint order…** sets the order timepoints are plotted and exported in;
- **Analyse n selected…**, **Analyse n out-of-date…**, **Review queue…**, **Export…**.

**Thresholds** sub-tab: one point per subject × timepoint × series. The x axis is frequency (log), or the timepoints for a stimulus with no frequency. Summaries are across **subjects**, with n in every legend entry.

![Study ▸ Thresholds](images/analysis-study-thresholds.png)

- **Duplicates.** Sometimes two in-study sessions measured the same series of one animal at one visit. **Duplicates** then decides which the study uses: *most sweeps* (the default), *latest*, or *mean of sessions*. A banner names the duplicates and what is used, and **Choose…** changes the policy. The choice is stored in the project and is undoable.
- **No response.** A series with no response is drawn as ▲ on a dashed ceiling, and all-respond as ▼, above the summary so the summary never hides them. The **No response** rule says what value a summary uses for it: *max level + step*, *max level + 5 dB*, or *exclude*. The rule is written in the plot's subtitle, so a mean that contains invented numbers says so. A summary point made of censored values alone is drawn with their symbol, hollow (▲, ▼, or a hollow circle for a mix): it is a substituted number, not a measured one.
- **Reference.** Choose a timepoint, or *First session*, to plot each subject's **shift** from it instead. *First session* means the first in timepoint order, then by start time. A point involving a censored value is hollow.
- **Layout.** *One panel per subject* draws one panel per animal, with one legend for all of them. Sessions with no timepoint are plotted as "(no timepoint)".

Click a point to read it ("SUBJ-ID-1254 · Baseline · 8 kHz · 35 dB, manual, reviewed"). Double-click to open that session on that series.

**Growth & latency** sub-tab: a wave's amplitude, latency or interpeak interval against level, or against level re the animal's threshold. Amplitudes are in µV or as % of the animal's reference timepoint. Latencies are the reported ones, re sound arrival when a conduction delay is set.

![Study ▸ Growth & latency](images/analysis-study-growth.png)

**Waveforms** sub-tab: the grand average of one condition, the mean of per-subject means ± SEM across subjects. **Series** and **Level** each have an *All* item, which shows the whole family at once:

![Study ▸ Waveforms](images/analysis-study-waveforms.png)

- **All levels** stacks every level, loudest at the top, as the Grid tab does for one session. Each row holds every subject's curve and each colour group's summary. Choose *All series* as well for one column per series, a frequency × level grid. A click family has one series, so *All levels* draws every click level in one column.
- **All series** at one level draws a panel per series, each in µV, with one legend.

**Colour by** *Subject* or *Group* tells animals or groups apart; **Show** and **Layout** work as on the other plots, and *One panel per subject* gives the grid a column per subject and series. In the grid, **Scale** sets how far apart the rows are: the largest curve of each column, of the whole grid, or a fixed number of µV. Each column's corner says the spacing ("rows 2 µV apart"). The grid's **Copy data** copies the curves in µV, one column per series, level and group, not their stacked positions.

**Banners** (one at a time). Each names what it counts and what it leaves out:

- *level units differ* (dB SPL against dB re max: those sessions are left out of the threshold plot);
- *analysed with different settings* (**Re-analyse them**). This compares against the project's own settings when any session uses them;
- *processing or amplitude units differ* (left out of the growth plot);
- *median clean sweeps differ by more than 20%* between the plotted groups;
- duplicated series.
