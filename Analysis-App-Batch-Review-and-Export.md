# 📦 Analysis App: batch, review and export

> **Analysis App guide:** [[Overview|Analysis-App]] · [[Session & Grid|Analysis-App-Session-and-Grid]] · [[Series|Analysis-App-Series]] · [[Trials|Analysis-App-Trials]] · [[Study|Analysis-App-Study]] · [[Batch, review & export|Analysis-App-Batch-Review-and-Export]] · [[Settings|Analysis-App-Settings]] · [[Keys|Analysis-App-Keyboard-Shortcuts]] · [[Internals|Analysis-App-Internals]]

## Batch

**Batch ▸ Analyse Sessions…** analyses many sessions with one set of settings. It is the overnight run. Its options:

![The batch dialog](images/analysis-batch.png)

- **Scope**: selected, out of date, or all.
- **Profile**: the project's settings, a built-in profile, or a `.mabraset` file.
- **Skip up-to-date sessions**: on by default.
- **Include Test Mode** sessions: off by default.
- **Summary figures**: a PNG per session.
- **Stop on error**.

The dialog estimates the time ("40 sessions · ≈ 51 min").

Per session the batch reads the files and takes over any curation, overrides and manual rejections from an existing results file. It then analyses the session and writes new results. A failure is recorded and the batch goes on.

An existing results file that cannot be read does not fail the session at every batch from then on. The session is analysed afresh, its log line says the edits could not be carried over, and the unreadable file is kept in `.history` like any replaced file.

- **Log.** One line per session is appended to `MABR_Analysis\logs\batch_<yyMMddTHHmmss>.csv` the moment the session finishes, so a run stopped by a power cut says exactly how far it got.
- **History.** The results file a re-analysis replaces is first copied to `MABR_Analysis\.history\`. The newest three per session are kept.
- **Report.** **Batch ▸ Last Batch Report** lists what happened. **Retry failed** re-runs the failures with the settings the batch used. Cancel stops after the session in progress.

From a script the same thing is one line:

```matlab
T = mabr.analysis.Batch.runFolder("D:\data\OFC_NoiseExposure", mabr.analysis.Settings());
```

## Review queue and blind review

**Session ▸ Review Queue…** steps you through sessions that need review. The scope is selected, in study, or all analysed. You can limit it to sessions not yet reviewed, and order it as in the browser or at random (seeded, so the order can be repeated).

![The review queue dialog](images/analysis-review.png)

**Blind review** hides who and when, so thresholds are judged on the traces alone:

- the title becomes "Review item 14 / 236";
- the browser tree is covered;
- subject, folder, date, timepoint and group disappear from every title, readout and status line;
- *Compare with* is hidden and the Study tab is off.

**f** / **Shift+F** and **Ctrl+PgDn** / **Ctrl+PgUp** move through the queue. Outside a queue, **f** goes to the next series with no decision, then to the next session that has one; at the end of the list it asks "Reached the end — restart from the first unreviewed?" and wraps once, and a session that will not open is skipped rather than tried again and again. **Session ▸ End Review** stops it.

## Export and R

**File ▸ Export… (Ctrl+E)** writes tidy tables: one row per observation, one column per variable, snake_case names. The scope is the current session, the selected sessions, the study, or every session with results.

![The export dialog](images/analysis-export.png)

| Table | One row per |
|---|---|
| `sessions`, `subjects` | session / animal, with labels and your own columns |
| `conditions` | condition: counts, p, detection, every single-trial measure |
| `thresholds` | series (with *All methods*, also one row per built-in method; `is_primary` marks the one in force) |
| `peaks` | condition × wave: latencies, amplitudes, prominence, state |
| `peak_measures`, `io_slopes` | derived measures and I/O slopes per series and wave |
| `waveforms` | condition × polarity × time sample of the stored means |
| `trials` | sweep: its features, rejection and reason |
| `notes` | rig note |
| `trial_waves`, `blocks`, `block_waves`, `sweeps` | raw tables; these reopen each session's `.abr` files |

**Formats:**

- **CSV** is UTF-8, with TRUE/FALSE logicals, ISO times, and an empty field for a missing value.
- **XLSX** takes only the small tables (≤ 1,048,575 rows).
- **Parquet** suits the large tables, written one file per session under a folder that `arrow::open_dataset` reads as one.
- **MAT** holds one struct, `MABRExport`.

The dialog estimates each table's rows and size. It warns about sessions out of date, series not reviewed, and Test Mode sessions left out. **Export Again** (Ctrl+Shift+E) repeats the last export into a new folder. An export goes to a stamped folder under `MABR_Analysis\exports\` unless you name one. From a read-only store it asks for a folder instead, and exports nothing, naming the store, if you choose none.

**Thresholds are censored, and Inf is never written.** A series with no response is not missing: its threshold lies above the loudest level tested. Dropping it, or writing Inf (which R reads as a number), biases exactly the group × timepoint comparison a noise-exposure study makes. Every threshold row says how it is censored, in the coding `brms` and `survival` read directly:

| `cens` | `threshold_db` | `thr_lo_db` | `thr_hi_db` | `thr_upper_db` |
|---|---|---|---|---|
| `none` | the estimate | = threshold | = threshold | = threshold |
| `left` (all respond) | quietest level | NA | quietest level | = threshold |
| `right` (no response) | loudest level | loudest level | NA | = threshold |
| `interval` | convention point | level below | level above | = `thr_hi_db` |
| empty (excluded / insufficient) | NA | NA | NA | NA |

The curated value is `threshold_db`. The method's own estimate is `threshold_fit_db`. `threshold_imputed_db` (right: loudest + step; left: quietest − step) exists for plots and sensitivity analyses only, and `imputation_rule` says so on every row.

Amplitudes are in **µV** (`_uv` columns). Latencies are in ms re sound arrival when a conduction delay is set. `lat_peak_raw_ms` keeps the value re the electrical onset.

**What R gets.** With **R script** ticked (the default), the folder also holds:

- `mabr_columns.csv`: every column written, with its type, unit and meaning;
- `mabr_export.json` and `mabr_settings.json`: the manifest, the MABR commit, and the settings by hash;
- `mabr_import.R`, which reads the tables with the right types, makes `timepoint` a factor in your timepoint order, and contains these models:
  - the censored threshold model `brm(y | cens(cens, thr_upper_db) ~ group*timepoint*freq_f + (1 + timepoint | subject))`;
  - the `survival::survreg(Surv(thr_lo_db, thr_hi_db, type = "interval2") ~ …)` alternative;
  - an `lmer` on `threshold_imputed_db`, commented out, as a sensitivity analysis only;
  - `lmer(log(amp_pt_uv) ~ group*timepoint*level_c + …)`, restricted to detectable waves at least 10 dB above threshold, with a latency model and a `glmmTMB` Gamma alternative;
  - `emmeans` pairwise comparisons with Holm adjustment;
  - a block-level drift model when blocks were exported.

## The replication script

**File ▸ Export Analysis Script…** writes a plain MATLAB script that reproduces the analysis of the open session, or of the selected or in-study sessions as a study script. It needs no GUI, no prefs and no project file. It goes to `MABR_Analysis\scripts\<name>_replicate.m` by default, and the status line names what was written. The **Export** dialog's *Also write a MATLAB script that reproduces this export* (on by default) puts `replicate_analysis.m` beside the exported files, built with the same options.

Which sessions it covers:

- with no session open, the sessions selected in the browser, else the in-study sessions, as a study script;
- with a session open, that session;
- with a session open *and* several sessions selected in the browser, it asks: **This session**, **The n selected sessions**, or **The study**.

The Export dialog's **Write script…** button writes only the script, for the sessions of the scope chosen in the dialog (*In study*, *Selected sessions* or *All with results*), without exporting anything. It asks where to save it.

The script, in order:

1. A header: what it reproduces, the MABR commit and the MATLAB version.
2. The path, set up as `MABR.m` does.
3. Every setting written out as a literal, followed by an `assert` on the settings hash, so a changed class default cannot silently change the analysis.
4. Per session:
   - the files and exclusions, with the data folders relative to a `DATAROOT` variable you can edit;
   - the unit, time-offset and conduction-delay overrides;
   - every hand edit as a table: decisions, manual rejections, detection overrides, peak picks and absences;
   - the analysis;
   - a **check** against the results recorded when the script was written. It prints "replicated exactly (n recorded values compared)", or lists each difference. A number within 10⁻⁶ of its own size of the recorded one is floating-point rounding, not a different analysis: it is counted rather than listed, "replicated (n recorded values compared; m of them within floating-point rounding of the recorded value, …)". The check never throws.
5. The export, into an `OUTFOLDER` you can edit.

A study script ends with one line, "N of M sessions replicated."

**Run it** with `run(file)` or F5 in the editor. Results files store the condition means in double precision, so a session opened from its results re-picks exactly the peaks its raw files give. (A results file written before that held single-precision means; its peaks can differ from the script's by about 10⁻⁸ ms, which the check counts as rounding.) One caveat: a peak placed by hand at one level, with no re-track below it, comes back re-tracked below in a fresh analysis. The check then lists those levels.
