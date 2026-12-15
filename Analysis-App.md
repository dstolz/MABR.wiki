# 🔬 The Analysis App (MABRAnalysis)

> **Analysis App guide:** [[Overview|Analysis-App]] · [[Session & Grid|Analysis-App-Session-and-Grid]] · [[Series|Analysis-App-Series]] · [[Trials|Analysis-App-Trials]] · [[Study|Analysis-App-Study]] · [[Batch, review & export|Analysis-App-Batch-Review-and-Export]] · [[Settings|Analysis-App-Settings]] · [[Keys|Analysis-App-Keyboard-Shortcuts]] · [[Internals|Analysis-App-Internals]]

The analysis app is the window for everything that happens to saved `.abr` files after they are recorded. You open a data folder, label the sessions in it, analyse them, review each threshold and its peaks, compare a whole study, and export the tables R needs. It needs no audio device and no parallel pool.

It is a window over the [`mabr.analysis` classes](Offline-Analysis-Classes). Anything it does can also be done from a script, and **File ▸ Export Analysis Script…** writes that script for you.

![The analysis app: browser, header, Series tab](images/analysis-series.png)

```text
1 Open a data folder · 2 Label timepoints · 3 Analyse · 4 Review · 5 Compare in Study · 6 Export
```

That line is the hint on the Start panel, and it is the order this page follows.

## Starting it

```matlab
>> MABRAnalysis                                        % reopen where you left off
>> MABRAnalysis("C:\data\OFC_NoiseExposure")           % open this data folder
```

`MABRAnalysis` sets up the path the way `MABR` does, points the logger at this installation, and opens the window. Only one analysis window exists at a time. A second call brings the open window forward, and opens the folder in it if you name one.

From MABR itself, use **File ▸ Offline Analysis…** or the audiogram button on its toolbar. It opens the same window, or brings it forward. The two windows are neighbours, not parent and child:

- Closing MABR leaves the analysis window open.
- **Arrange windows** in MABR brings the analysis window forward but does not tile it.
- No MABR control locks it during a run.

**On an acquisition rig, run it in a second MATLAB.** MATLAB has one thread. Whatever the analysis window computes in the MATLAB that is acquiring holds up MABR's live view until it finishes. So while a schedule runs, the analysis window asks before it analyses, exports or rescans:

> MABR is acquiring in this MATLAB. Analysis here will freeze its live view until it finishes.

A batch is refused outright while MABR is acquiring. Browsing and reviewing stay available. A second MATLAB has none of these limits.

## Opening a study

**File ▸ Open Folder… (Ctrl+O)** opens a data folder. You can also use the Start panel's big button, or pick a recent folder. Whether a folder answers is found out inside the scan's progress window, so a share that is slow, asleep or behind a VPN that is down shows that window rather than a frozen one. A recent folder on a drive or share that does not answer stays in the list ("not reachable (drive/VPN?)"); only one that its reachable drive no longer holds is forgotten. Each folder of `.abr` files below it becomes one **session**, the way MABR writes them: by default a folder for each **Start**, `<Subject>\<Subject>_<yyMMdd>T<HHmmss>`.

![The Start panel, before a folder is opened](images/analysis-start.png)

**Open the study folder, not one animal's.** Results, timepoint labels and study plots are kept for the whole folder you open. If you open `SUBJ-ID-1254` inside a study that has no results yet, the app asks:

> "SUBJ-ID-1254" looks like one animal's folder. Open the study folder "OFC_NoiseExposure" instead? Results and labels for all animals are then kept together.

Once a study has a results folder, opening any folder inside it files into that study's results anyway.

### What is written where

**Opening a folder writes nothing into it.** A data folder is often a synced or shared drive, and listing it must not change it. All three of these stay out of the data tree:

- The scan of the folder is cached in `%LOCALAPPDATA%\MABR\AnalysisCache`, never next to the recordings. A rescan reopens only the files that changed.
- The first edit or results save creates the **results folder**, `<study>\MABR_Analysis`. Everything the app writes goes there (see [Files written](#files-written)).
- **Settings ▸ Results Folder…** puts the results somewhere else for this study. Use it for a read-only data drive. The choice is remembered for this folder on this computer.

The browser's **Results:** line shows where results go. Click it to open that folder; before the first save, clicking it tells you the folder is created then.

**Read-only data.** If the results folder cannot be written, the app goes **read-only**. Your edits stay in memory, and a yellow bar offers **Choose results folder…**. Edits are not lost: choosing a writable folder saves them there.

The same happens when the study's `project.mat` cannot be read, or was written by a newer MABR. The app never writes such a file back. It opens the store read-only, without its labels, pools and exclusions, and the header and the bar give the reason ("project.mat could not be used (…)"). A save is refused once, with that reason, and is not retried.

**Results already inside an animal's folder.** Someone may once have opened one animal's folder on its own, which left a `SUBJ-ID-1254\MABR_Analysis`. The browser then shows a blue banner: "Results found in SUBJ-ID-1254/MABR_Analysis (6 sessions)."

- **Import into this project** copies those results and labels into the study's store. It never modifies or deletes the nested store.
- **Ignore** dismisses the banner for good.

## The window

- **Browser** (left; Ctrl+B hides it): every session of the folder.
- **Header**: what is open, whether it is up to date, the settings profile, how many series are reviewed, and the save state. Its **Analyse** button names its cost: "Analyse (≈25 s)", "Re-fit thresholds", "Re-run from detect (≈20 s)", or a greyed "Up to date".
- **Notification bar**: one message at a time, the most important first:
  - TEST MODE (the samples are the stimulus, not a subject);
  - read-only;
  - save conflict;
  - out of date, listing what changed;
  - a session holding both acquisition modes;
  - nested results or study duplicates.
- **Five tabs**: Session, Grid, Series, Trials, Study.
- **Status line** along the bottom. Every curation echoes there with its undo hint: "Accepted fit 34.9 dB for Tone 8 kHz (was manual 40) — Ctrl+Z to undo".

![A session open on the Session tab](images/analysis-session.png)

**Toolbar**, left to right, in its groups. Each button's tooltip names its shortcut.

| Pictogram | Does |
|---|---|
| open folder · circling arrow · floppy disk | Open data folder… (Ctrl+O) · Rescan the folder (F5) · Save now (Ctrl+S) |
| green ▶ · stack of sessions | Analyse the open session (Ctrl+Enter) · Analyse several sessions in a batch… |
| table with an arrow · page of code `</>` · chart with an arrow | Export tables… (Ctrl+E) · Export an analysis script… · Export the plot on this tab as a figure… |
| arrow curling back · its mirror | Undo (Ctrl+Z) · Redo (Ctrl+Y) |
| stacked traces · marked peaks · sweep raster · audiogram | the Grid, Series, Trials and Study tabs (Ctrl+2 to Ctrl+5) |
| notepad and pencil · cog | Note… (Ctrl+N) · Analysis Settings… |
| keyboard with F1 lit · ? in a blue disc | Keyboard shortcuts (F1) · this guide |

**Every change is undoable and saved.** Edits go through one model object. **Ctrl+Z** undoes and **Ctrl+Y** redoes, with 100 steps per session for as long as the window is open. Each session keeps its own history when you switch to another. Edits to the *project* (labels, Hide, pools, columns, the duplicate policy, wave windows made from picks) belong to no session, so they have a history of their own, and Ctrl+Z takes back whichever of the two was made last: label the timepoints, open a session, press Ctrl+Z, and the labels come back off.

About 2 s after an edit the session's results file is rewritten. The header shows Saved / Saving… / Save pending. Results are also saved when you switch session, close, start a batch or export.

**Save conflicts.** If a results file was changed somewhere else, for example by a batch in another MATLAB, the app does not overwrite it. A red bar offers **Keep mine** or **Load theirs**.

Re-analysing a session clears its undo history, and the status line says so. So does a change of settings that re-fits the open session in place (thresholds or peaks), and so does a batch for every session it re-analysed: their picks were rewritten, and an old entry would put picks of the old analysis back under the new settings.

## Browser

```text
SUBJ-ID-1254 (6)
  2026-10-01 · Baseline (6)
    ● 14:08  Tone 6×9 · 54 files  ✓5/7
    ◐ 14:00  Tone 6×9 ×2 · ClickTrain ×9 ×2 · 126 files ⧉
    ⊕ Pool: 14:00 + 14:08  ○
```

Subjects come first, in natural order (SUBJ-ID-959 before SUBJ-ID-1254). Under each subject is one **visit** per day, then the sessions recorded that day. The status glyph comes first:

| Glyph | Meaning |
|---|---|
| ○ | not analysed |
| ● | up to date |
| ◐ | out of date (settings, files or overrides changed since it was analysed) |
| ✓ | up to date and every series reviewed |
| ✕ | the last analysis failed |

Badges appear only when they apply:

- ⧉ an interleaved (intermixed) run;
- ⚠ a run stopped early;
- TEST Test Mode files;
- ✓k/n series reviewed.

**Search** (Ctrl+F) matches subject, folder, stimuli, summary, timepoint and group. **Show** narrows the list to *Needs review*, *Not analysed*, *Out of date*, *Failed*, *Not in study*, *Test Mode* or *Hidden*.

**Exclude and hide** (context menu, **Session ▸ Exclude and Hide Selected**, or **Delete** after clicking the tree) is for sessions that are not part of the study: a pilot run, an abandoned recording, a calibration. They leave the study and the tree. A subject with nothing else listed disappears. A hidden session is left out of the Study tab and of every *In study* and *All* scope of a batch, an export or a review queue. The details below the tree say how many sessions are hidden. **Show ▸ Hidden** lists them, and only them; there the same menu item reads **Unhide** (also **Session ▸ Unhide Selected**). Hiding does not change the session's *In study* tick, so unhiding puts it back as it was. Ctrl+Z undoes either.

**Opening a session.** Double-click it, press **Enter** after clicking the tree, or press **Open**. A session with a results file opens from its results in a moment, without reading any `.abr`. The last three sessions you left are kept in memory (at most one with its raw data loaded), so going back to one is instant — provided its results file is the one that was saved when you left it; if anything wrote to it meanwhile, it is read again. The Trials tab and a re-analysis load the raw files when they need them.

**Open from raw files** (context menu) reads the `.abr` files instead of the results: the edits stored in the results file are kept, and the session can be analysed afresh. It is also what happens by itself when a results file cannot be read, for example after a partial sync or a damaged disk. The status line says so, and the unreadable file is first copied to `.history\<session>_unreadable_<yyMMddTHHmmss>.mat`, so the next save cannot destroy it. Its edits cannot be carried over; press **Analyse**.

**Details.** Below the tree, the selected session's details come first with what its badges warn about (TEST MODE, ⚠ a run stopped early). Then its files, conditions and sweeps, units, status and labels, and the **rig notes** written while it was recorded: how many, and the first two. The Session tab lists them all.

**Labels** go in the details below the tree:

- **Timepoint**: set on a visit, it labels every session of that day. A new session takes the timepoint its animal already has that day, so a visit's sessions share one and the earliest names it. Failing that, the timepoint comes from the folder name (`_Baseline`, `_2weeks`), and failing that, the animal's visits are numbered in date order (`Session 1`, `Session 2`, …). A project made before this keeps the date labels it already has; edit them in the Sessions table if you prefer.
- **Group** belongs to the animal.
- **In study** says whether the session counts in the Study tab. It is greyed for a hidden session, which is out of the study whatever the tick says.
- **Comment…** adds a note to the session.

The context menu does the same for several nodes at once. Labels are stored in the study's `project.mat` and are undoable.

**Pool sweeps of selected sessions…** reads several folders of one animal as one session. Its confirmation lists what is pooled per condition. The pool appears as ⊕ under its visit, its members leave the study, and **Unpool** puts them back. Pooling animals is refused.

**Analyse selected (batch)…** (it reads *Analyse n sessions…* once something is selected) opens the batch dialog on the selection. Four controls say "Analyse", and they differ in scope: the header's **Analyse** is the open session; this is the sessions selected in the browser; **Batch ▸ Analyse Sessions…** chooses the sessions by scope; the Study tab's **Analyse n selected…** is the rows selected there. See the [Glossary](#glossary).

## The guide, page by page

| Page | What it covers |
|---|---|
| [[Session & Grid\|Analysis-App-Session-and-Grid]] | the Session tab (condition matrix, files, notes, messages, overrides) and the Grid of every series |
| [[Series\|Analysis-App-Series]] | what a series is, deciding a threshold (buttons, keys, dragging the divider), review, evidence, audiogram, peaks |
| [[Trials\|Analysis-App-Trials]] | one condition's single sweeps: image, mean, features, convergence, rejection |
| [[Study\|Analysis-App-Study]] | the whole study: sessions table, thresholds, growth & latency, grand-average waveforms |
| [[Batch, review & export\|Analysis-App-Batch-Review-and-Export]] | overnight batches, the review queue and blind review, tidy tables for R, the replication script |
| [[Settings\|Analysis-App-Settings]] | the settings window, profiles, staleness per step, the sound conduction delay |
| [[Keyboard shortcuts\|Analysis-App-Keyboard-Shortcuts]] | every key and mouse gesture, by tab |
| [[Internals\|Analysis-App-Internals]] | for developers: Model/View/events, key routing, prefs, tests |

Threshold methods, the glossary and the files the app writes are on this page, below.

## Threshold methods

A threshold is a statement about a whole series, made from one statistic per level. The **method** says which statistic, which rule turns it into a threshold, and at what criterion. It is a setting of the *project*, so every session of the study is judged the same way.

The **Threshold** sub-tab's method dropdown changes it. The open session is re-fitted at once. Other sessions become out of date and are never re-run behind your back. The sentence under the dropdown says exactly what "threshold" means under the settings in force.

![Settings ▸ Thresholds: the method and how series are formed](images/analysis-settings-thresholds.png)

| Method | What it decides from | The rule |
|---|---|---|
| `perm-glm` (default) | Permutation test detections | Threshold = level where the probability of a detected response (TFCE permutation test, α 0.05, 1000 permutations) reaches 0.50 (Firth logistic fit; profile CI; advisory). |
| `perm-descending` | Permutation test detections | Threshold = the midpoint between the highest level without and the lowest level with 2 consecutive detected responses, descending from the loudest level to the first 2 consecutive misses (permutation test TFCE, α 0.05, 1000 permutations). |
| `power-descending` | Response power against the ± reference (sign-flip test) | Threshold = the midpoint between the highest level without and the lowest level with 2 consecutive detected responses, descending from the loudest level to the first 2 consecutive misses (response power vs ± reference, sign-flip test, α 0.05, 1000 permutations). |
| `fsp-descending` | Fsp with estimated degrees of freedom | Threshold = the midpoint between the highest level without and the lowest level with 2 consecutive detected responses, descending from the loudest level to the first 2 consecutive misses (Fsp with estimated degrees of freedom, α 0.05). |
| `presto` | Split-half correlation | Threshold = level where the split-half correlation (median sub-averages, 500 resamples, 0.5–8 ms) reaches 0.30 (sigmoid or power-law fit). |
| `suthakar-liberman` | Correlation with the next-louder level (the statistic and 0.35 criterion of Suthakar & Liberman 2019) | Threshold = level where the correlation with the next-louder level's average (lag ≤ 0.3 ms) reaches 0.35, interpolated between the bracketing levels of the lowest run of 2 consecutive levels at or above it, descending from the loudest level to the first 2 consecutive misses. |
| `xcorr-dtw` | Correlation with the next-louder level after time warping (DTW) | Threshold = level where the correlation with the next-louder level's average after time warping (dtw, lag 0–0.3 ms changing along the response, smoothed over 2 ms) reaches 0.40, interpolated between the bracketing levels of the lowest run of 2 consecutive levels at or above it, descending from the loudest level to the first 2 consecutive misses. |
| `template-descending` | Matched filter: the sweeps projected onto the next-louder level's average (sign-flip test) | Threshold = the midpoint between the highest level without and the lowest level with 2 consecutive detected responses, descending from the loudest level to the first 2 consecutive misses (matched filter on the next-louder level's average, lag ≤ 0.3 ms, sign-flip test, α 0.05, 1000 permutations). |
| `custom` | Any metric, model and criterion | Read from the settings (Settings ▸ Thresholds). |

The numbers in those sentences are the defaults. The app always shows the ones in force.

**Suthakar & Liberman.** `suthakar-liberman` is named for the paper its statistic comes from: Suthakar & Liberman 2019, *Hear Res* 381:107782 ([doi:10.1016/j.heares.2019.107782](https://doi.org/10.1016/j.heares.2019.107782)). Each level's average is correlated with the next-louder level's, the value belongs to the quieter level, and 0.35 counts as a response. The rule that turns those values into a threshold is not the paper's. The paper fits a sigmoid and a power law to r against level and takes the crossing from the better fit. Here the descending rule decides, as in the other *-descending* methods. The correlation is also not quite the paper's: the paper uses lag 0, this method the best lag up to the **Next-louder correlation lag** setting (set it to 0 for the paper's). The method used to be called `xcorr`, the name of its statistic. Settings and results that say `xcorr` still open as this method.

**Time-warped correlation.** `suthakar-liberman` shifts the quieter level's average by one lag to meet the louder one's. A quieter response's later waves are delayed more than its early ones, so one lag can line up wave I or wave V but not both. `xcorr-dtw` lets the lag change along the response. Each sample's lag comes from MATLAB's `dtw`, between 0 and the **Next-louder correlation lag** setting (the quieter response is never earlier). That lag is smoothed over 2 ms, because a warp free to move at every sample lines up noise as well as responses. Its criterion is 0.40 rather than 0.35 for the same reason: at 0.40, two averages of pure noise pass as often as they pass 0.35 under `suthakar-liberman`. A session analysed before this method existed has no warped correlation stored. Picking `xcorr-dtw` marks it out of date from the measures, and Analyse re-runs from there.

**Matched filter.** The permutation, power and Fsp tests look for *any* response in the window; they do not know what one looks like. Near threshold a response is the louder level's response, a little smaller and a little later, and a test that knows the shape finds it with fewer sweeps. `template-descending` projects each level's sweeps onto the next-louder level's average, delayed by 0 to the **Next-louder correlation lag** setting, and tests that projection with the same balanced sign flips as the power test (so a cochlear microphonic cancels as it does there). The template comes from other sweeps, so nothing about the level being tested went into it. The loudest level has no louder one: its sweeps are split in two, and the test asks whether the two halves' averages agree more than they would if the sweeps held noise alone. The same test is run on the end of the baseline with the template moved there. A level where the shape is also found *before* the stimulus is flagged "template matches the baseline too (interference?)", since a response cannot start before its stimulus. The Trials tab's header shows the level's *template p*. On the reference study (17 sessions, 505 conditions) the test passed 4.3% of baselines and 5.2% of sweep sets whose response had been cancelled, at α 0.05. It detected 46% of conditions where the permutation test detected 39%. Its thresholds were a median 0 dB from `perm-descending`'s and lower in 17 of 41 series, and it found a threshold in 8 series the permutation test called no response. A session analysed before this method existed has no matched-filter p stored. Picking `template-descending` marks it out of date from the measures, and Analyse re-runs from there.

**Sorting the Trials image by a template feature.** *Template r* and *Template amplitude* compare each sweep with its own condition's average of the other sweeps. Below threshold that average is mostly noise, so sorting the sweeps by it lines the noise up into slanted bands that look like a repeatable response, across the whole trace. The image's subtitle says so when it is sorted by either feature. A response cannot start before 0 ms, so bands there are noise. The matched filter's template comes from the louder level instead, and is not fooled this way.

**P-based detection decides; graded metrics interpolate.** A p-value says *whether* there is a response at a level, not how much. The p-methods (`perm-*`, `power-*`, `fsp-*`, `template-*`) therefore reduce each level to yes or no (p < α). The *descending* rule then reports the **interval** between the highest level without and the lowest level with 2 consecutive detections. That is interval-censored data. The point reported inside it is set by **Convention**: the midpoint by default, or the louder level (*lowest_level*).

A graded metric (r, SNR) crosses its criterion somewhere between two levels, and the straight-line crossing is a point estimate. `perm-glm` fits a Firth-penalised logistic curve to the detections. That gives a finite threshold and an honest profile CI even when every level above a point detects and every level below does not. Its value is marked *advisory* because a curve through yes/no data is a model, not an observation. `perm-descending` is the robust alternative, one dropdown away.

**The descending rule walks down, as it is done by eye.** It starts at the loudest level and goes down while the response continues, and it stops at the first 2 consecutive misses (**Consecutive detected levels**, *MinConsecutive*). The threshold run is the lowest run of 2 detections above that stop. A detection below the stop is cut off from the response at the top: it only raises the flag *isolated detection below threshold* (IS), and never becomes the threshold. Scanning up from the quietest level instead would take the first run met there, which for a series with no response can be a run of noise.

**Borderline detections.** The p of a permutation or sign-flip test (`perm-*`, `power-*`; not Fsp) is a Monte-Carlo estimate, so a level whose p lies within twice its standard error of α, 2·√(α(1−α)/B) for B permutations, is a detection the next seed may not make. Such levels are flagged ("borderline detection at 30, 40 dB (p 0.060, 0.043 within Monte-Carlo error of 0.05)"). Nothing changes; the flag tells you which detections to look at.

**One quantity, three names.** For random equal halves, the split-half correlation, the power test's F and the SNR measure the same signal-to-noise ratio:

> r ≈ (F − 1) / (F + 1), and SNR = 10·log10 F

So r 0.30 is F ≈ 1.9, and r 0.35 is F ≈ 2.1. This holds for *mean* halves; the default *median* halves give a somewhat lower r. It is why the power and Fsp methods decide by p rather than by a criterion on any of these numbers.

**Usable levels.** A level counts only when it has at least **MinSweeps** clean sweeps (100 by default) and at least **MinPerPolarity** of each polarity (40) for alternating data, and a defined value of the metric. Any other level is dropped with a flag that says why, not entered as a confident miss: "level ignored at 60 dB: 37 clean sweeps, fewer than the minimum of 100", "… clean sweeps of one polarity, fewer than the minimum of 40", "… zero variance (the clean sweeps do not vary)", or "… the metric is undefined".

**Censoring is an answer.**

| Status | Meaning | Reported as |
|---|---|---|
| ok | a threshold inside the levels | `34.9` or `35 (30–40]` |
| no-response | no usable level detected: the threshold is above the loudest level | `>80`, right-censored |
| all-respond | every usable level detected: the threshold is at or below the quietest | `≤0`, left-censored |
| insufficient | fewer than two usable levels: one level cannot say where a response starts | `n/a` |
| failed | the fit could not be made | `n/a` |

**Insufficient is never "no response".** A series with only one usable level is *insufficient* when that level does not respond. When it does respond, the series is *all-respond*, left-censored at that level. Both carry the flag "insufficient levels". A model estimate more than one level step outside the levels tested is censored the same way, and the raw estimate is kept.

On an **attenuation** axis, where a bigger number is quieter, set **Level direction** to *descending*, or let *auto* recognise a parameter named like Attenuation. The series is then fitted the other way up.


## Glossary

Help ▸ **Glossary…** shows this list without a network. Words that look alike:

![Help ▸ Glossary](images/analysis-glossary.png)

| Term | What it does |
|---|---|
| **Exclude series** (`x`, Series tab) | A decision on one *series*: it leaves the study tables and the export; the session stays. Undone with Ctrl+Z; `x` again brings it back. |
| **Remove session from study** (*Exclude and hide*; `Delete` in the browser; Session ▸ Exclude and Hide Selected) | The project's *Hidden* label. The session leaves the study and every *In study* / *All* scope, and is listed only under Show ▸ Hidden, where *Unhide* brings it back as it was. |
| **In study** | A tick on a session or an animal: the study tables, plots and export use it. Unlike Hide, the session stays listed. |
| **Leave out run group** (Session tab, Files) | Drops the files of one run group from *this session's* analysis (then Analyse). A choice of data, not of study. |
| **Detection verdict** (`d`) | The detection test's call on one condition (response / none). `d` cycles your override: automatic, response, none. It moves thresholds only when they are fitted again. |
| **Unit overrides** (Session tab) | The input full scale and amplifier gain to use when a file's recorded units are wrong. Stored per session in the project; the analysis is then out of date. |
| **Analyse** (header) | The *open* session, from the first step whose settings or data changed; the button names its cost. |
| **Analyse selected (batch)…** (browser) | The sessions selected in the browser, as a batch (Cancel stops after the current one). |
| **Batch ▸ Analyse Sessions…** | The same batch, choosing the sessions by scope (all, in study, out of date, …) and the settings profile. |
| **Analyse n selected** (Study tab) | The rows selected in the Study tab's Sessions table (or the out-of-date ones), through the same batch. |
| **Out of date** | Results made with other settings, files or overrides than those in force. Nothing re-runs behind your back. |
| **Re-fit** | Thresholds and peaks computed again from the stored statistics: instant, works without the raw files. It ends the session's undo history. |
| **No response / All respond** | A threshold above the loudest level tested (right-censored), or at or below the quietest. A value typed beside *Set* must lie within the levels tested; outside them it is refused, and the message names the button to use. |
| **Reviewed** | A series with a decision (accept, value, no response, all respond, exclude). *Reviewed k/n* counts them. |


## Files written

Everything the app writes goes into the results folder, `<study>\MABR_Analysis\`, or the folder you chose in Settings ▸ Results Folder…. Nothing is ever written next to the recordings.

| Path | What it is |
|---|---|
| `project.mat` | the study: labels (timepoints, groups, your own columns), pools, in-study flags, per-session overrides, the duplicate policy, the review queue, and the project's settings. One variable, `MABRAnalysisProject`. Saved atomically. When two windows save at once it reloads and merges row by row, the later edit of a row winning. |
| `<subject>\<session>.mat` | one session's **results v2**, named by the session's path under the study. Holds the settings and per-step state, the files, the conditions and measures, the condition means (in double precision, so a session opened from its results re-picks exactly the peaks its raw files give), per-sweep info, the detections, the thresholds with their curation, the peaks, every edit table and the messages. No raw sweeps, so a 54-condition session is well under 2 MB. Separate variables, so the small parts load alone. |
| `<subject>\pooled\<first>+<n>_<hash>.mat` | the results of a pool |
| `.history\<session>_<yyMMddTHHmmss>.mat` | the previous results file, kept before a re-analysis replaced it (newest 3) |
| `.history\<session>_unreadable_<yyMMddTHHmmss>.mat` | a results file the app could not read, copied aside before the session was opened from its raw files; never pruned |
| `logs\batch_<yyMMddTHHmmss>.csv` | one line per session per batch: key, status, seconds, message, settings hash, results file |
| `figures\<session>.png` | batch summary figures, when asked for |
| `exports\<yyMMddTHHmmss>\` | an export: `mabr_<table>.csv` / `.parquet` / `mabr_tables.xlsx` / `mabr_export.mat`, `mabr_columns.csv`, `mabr_import.R`, `mabr_export.json`, `mabr_settings.json`, `replicate_analysis.m` |
| `scripts\<name>_replicate.m` | File ▸ Export Analysis Script… |

Elsewhere:

- The **catalog cache** goes in `%LOCALAPPDATA%\MABR\AnalysisCache\catalog_<hash>.mat`. It is only a cache: delete it and the next scan rebuilds it.
- **Settings files** (`.mabraset`) go wherever you save them.
- **Messages** go to MABR's daily log in `.error_logs\` (Help ▸ Open Log Folder).
- **Window positions and looks** are kept in MATLAB prefs (group `MABR`):
  - `OfflineAnalysisSettings` (the default for new projects);
  - the five tabs' looks;
  - the export and figure-export choices;
  - recent folders and results-folder choices;
  - the last state, the analyst name, and `WindowPos_OfflineAnalysis*`.
- A MABR **configuration** (`.mabrcfg`) carries the analysis defaults: the new-project settings, the tabs' looks and the export choices. Loading one in MABR applies them to an open analysis window's tabs. It never changes an open project's settings. Recent folders and other history are in no configuration.

Results files are what Study, Export and Batch read. A results file written by a newer MABR is read for what this version knows, with a warning in the session's messages. A results file that cannot be read at all is never overwritten unseen: the app opens the session from its raw files and keeps the file as `_unreadable_` in `.history`, and a batch analyses the session afresh and keeps the old file in `.history` as usual. A `project.mat` that cannot be read, or was written by a newer MABR, opens the store read-only (see [What is written where](#what-is-written-where)).

---
