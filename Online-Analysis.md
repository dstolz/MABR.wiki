# 📈 Online Analysis

> **Track:** 🧑‍🔬 End user · Two windows that report on the experiment *while it runs*: the **online analysis** window plots one number across your conditions, and the **progress monitor** shows how much of the schedule is done.

The [[live plot|Viewing-Your-Data]] shows what the response *looks like* right now. These two windows answer the other questions you ask during a long session: **how is this number behaving across the conditions I am running?** and **how long until I am done?**

Neither window writes anything. Both are views over data the acquisition already owns, so you can open, close, and reconfigure them at any point, mid-run included.

## Online Analysis window 🔢

Open it with the **three-rising-points** toolbar button, or with **Analysis…** at the end of the live plot's control strip.

![The online analysis window: RMS against level, one line per frequency](images/online-analysis.png)

### One metric per window, as many windows as you like

**Every press opens another window.** Each window shows exactly one metric, with its own analysis window, plot type, and look. "RMS against level" and "sweep correlation against frequency" are two different questions, and a window that could show only one at a time would make you give up the first answer to ask the second. Open as many as your screen holds and arrange them.

The first window opens where you last left one. Each additional window opens a little offset from it, so they do not stack exactly on top of each other.

It is also a **Windows to open at Start** option (**Settings ▸ Windows to open at Start ▸ Online analysis**). When ticked, Start opens one if none is already up; it does not add another at every Start.

### What it computes

Pick the metric from **Metric** on the control strip. Every built-in is computed from the **artifact-clean** sweeps, filtered with the same display filter chain the live plot uses:

| Metric | Unit | What it is |
| --- | --- | --- |
| RMS amplitude | µV | Root-mean-square of the averaged response in the analysis window |
| Peak-to-peak | µV | Largest positive minus largest negative excursion of the average |
| Peak amplitude | µV | Largest absolute excursion of the average |
| Peak latency | ms | Time of the **most prominent** peak of the average: the same ranking the Trace Inspector's auto-detect uses, so the two agree |
| Sweep correlation | r (Fisher z) | Mean pairwise correlation across sweeps: how reliable the response is |
| Split-half correlation | r | The odd-sweep average correlated with the even-sweep average |
| SNR | dB | Signal-to-noise ratio by plus/minus averaging |
| Residual noise | µV | RMS of the odd-minus-even difference: what averaging has not removed yet |
| Rectified area | µV·ms | Area under the rectified average |
| Clean sweeps | count | Sweeps contributing to the average |
| Artifact rate | % | Percentage of acquired sweeps rejected as artifact |

A metric returns *NaN* when there is not yet enough data (for example, a correlation with one sweep). NaN is drawn as a gap, not a point.

### The control strip

The strip holds what is **measured**. Everything about how it *looks* is on the right-click menu (below).

| Control | What it does |
| --- | --- |
| **Metric** | One of the built-ins above, a custom function you loaded (`Custom: <name>`), or **Custom function…** to load one |
| **Window (ms)** | The part of each sweep the metric measures, relative to stimulus onset. Default **0 to 10**. Narrow it to one wave and the numbers follow |
| **Every (s)** | Refresh interval, **1 s** by default, clamped to **0.25–60 s**. There is no reason to go faster: an average changes slowly, and every open window recomputes its metric for every condition on each refresh |
| **X axis** | Which stimulus parameter runs along the x axis (*Auto*, or a parameter by name) |
| **Series** | Which parameter separates the lines, or forms the second axis of a map |
| **Refresh** | Recompute and redraw now |

The status text beside **Refresh** tells you when the window last updated.

### Where the numbers come from

Two sources, merged by stimulus ID:

- **Finished conditions**: each block as it is finalized, plus everything already finished when the window opens. So a window opened halfway through a session shows what has already been done. These are the authoritative numbers.
- **The condition being acquired right now**: taken from the live data on this window's own refresh clock, so a point appears and firms up as sweeps arrive. It is drawn as a **hollow ring**, and the subtitle counts them (`2 acquiring (hollow)`), because a number from 40 sweeps is not the number the finished block will report.

Repeats and make-up runs of the same stimulus **accumulate**: the point is computed from all of that condition's sweeps, not just the newest run's.

The subtitle also states the analysis window, the number of conditions and sweeps behind the plot, and any caveat, such as parameters being averaged together or a map falling back to lines.

### How the plot adapts to your design

The parameters are whatever your bank declares as identifying a condition (its `informativeParams`, usually `Frequency` and `Level`). The default plot depends on how many of them vary:

| Varying | Default plot |
| --- | --- |
| None | One bar per stimulus ID |
| One | The metric against that parameter, a line with symbols |
| Two | One line with symbols per level of the second parameter, with a legend |
| Three or more | You choose the two axes with **X axis** and **Series**; the rest are averaged into each point, and the subtitle says so |

*Auto* always picks lines, because lines can be read at a glance during acquisition. A **heat map**, **contour**, or **surface** is one right-click away. If you ask for one without two parameters, or before there are enough conditions to form a grid, the window draws lines and says why in the subtitle, rather than drawing something that looks like a map and is not. A heat map labels its axes with the real parameter values, so an octave-spaced frequency series is not redrawn as if it were evenly spaced.

### Aesthetics: right-click the plot

Everything visual is on the right-click menu and applies immediately:

| Menu | Choices |
| --- | --- |
| **Plot type** | Auto · Line + symbols · Symbols only · Bar · Heat map · Contour · Surface |
| **Series palette** | lines · parula · turbo · cool · copper · winter · gray, plus **Set series colour…** and **Clear custom series colours** |
| **Colormap (maps)** | parula · turbo · jet · hot · cool · bone · gray, and **Reverse** |
| **Marker** | The symbol, and **Size…** |
| **Line** | The style, and **Width…** |
| **Grid** | none · x · y · both |
| **Legend** | Its placement, or off |
| **Axes** | **Log X**, **Log Y**, **Y limits: auto**, **Y limits…**, **Label each point** (write the value beside every point) |
| **Font size** | 8 to 16 |
| **Theme** | Light · Dark |

The same menu exports the numbers: **Copy data to clipboard** (tab-separated, ready to paste into a spreadsheet), **Export data (CSV)…**, **Save image…**, and **Copy plot to a new figure**, a static copy you can annotate and keep while the live window carries on updating. **Reset aesthetics** returns this window to the shipped look.

Your look, metric, window, plot type and refresh interval are **remembered**, so the *next* window you open starts looking like the last one you tuned. A window that is already open keeps its own look. A custom metric is the exception: its file is not remembered, so a new window starts on a built-in metric rather than on a different number shown under the same name.

### Your own metric

Pick **Custom function…** from **Metric** and choose an `.m` file. Its folder is added to the MATLAB path. The function is checked against the contract **the moment you pick it**, so a broken one is refused with a dialog then, rather than failing on every refresh.

**The contract:** the function takes one struct and returns **one number**, in whatever unit you want the axis to show. Return `NaN` for "not enough data yet".

```matlab
function v = early_rms(ctx)
% RMS of the average over the first 5 ms of the analysis window, in µV.
v = NaN;
if isempty(ctx.Mean), return; end
early = ctx.Time <= ctx.Time(1) + 5;          % ctx.Time is in MILLISECONDS
v = sqrt(mean(ctx.Mean(early).^2)) * 1e6;     % volts -> µV
end
```

What `ctx` holds:

| Field | Contents |
| --- | --- |
| `Sweeps` | `[nSamples x nSweeps]` clean sweeps inside the analysis window, in volts, filtered as the live plot shows them |
| `Mean` | `[nSamples x 1]` their average, in volts |
| `Time` | `[nSamples x 1]` **milliseconds** relative to stimulus onset |
| `SampleRate` | Hz |
| `AllSweeps`, `AllTime` | The same, without the analysis window applied |
| `Baseline` | The pre-onset samples. Empty once a condition is finalized, because a saved sweep starts at onset |
| `NumSweeps`, `NumTotal`, `NumArtifacts`, `ArtifactRate` | Clean sweeps, all sweeps, rejected sweeps, and percent rejected |
| `Label`, `ID` | What the condition is called |
| `Params` | Its parameters, e.g. `ctx.Params.Frequency`, `ctx.Params.Level` |
| `Live` | `true` while the run producing it is still streaming |
| `Window` | The `[t0 t1]` ms window that was applied |

Start from the template, `+mabr/+metrics/+online/custom_template.m`: copy it, rename it, and replace the body. Try it at the command line with no acquisition running:

```matlab
ctx = mabr.metrics.online.sampleContext;   % a realistic 64-sweep condition
v   = early_rms(ctx)
```

Keep it **pure**: no figures, no files, no state kept between calls. It is called once per condition on every refresh. The built-in metrics in `+mabr/+metrics/+online/catalog.m` are worked examples. More on writing one in [[Extending MABR]].

### Where the arithmetic runs

With **Settings ▸ Background compute workers** on (the default), each analysis window takes a **slot** on a separate background MATLAB process, the *metrics worker*, and its metric is evaluated there. That keeps a slow or hung custom metric from freezing the main window or the live plot. There are **eight** slots. A window opened when none is free, or with the workers off, computes in the main MATLAB process instead. Both routes use the same code on the same data and give the same numbers.

The subtitle tells you if the worker is behind (`analysis worker 4 s behind`) or still starting (`waiting for the analysis worker`). If a custom metric hangs the worker, MABR restarts the worker once, drops every custom metric (it cannot tell which one hung), and marks the affected windows with **this metric hung the analysis worker — choose another**. Such a window computes nothing until you pick a different metric.

The metrics worker starts the first time you open an analysis window, not at Start.

> 🧭 In **stimulation-only** mode the analysis button is greyed out, because nothing is recorded that a metric could be computed from. See [[Special Modes]].

Developer details: [[mabr.ui.MetricPlot|mabr.ui.MetricPlot-Class-Reference]].

## Progress Monitor ⏱️

How far the **schedule** has got, as opposed to what the data looks like. Open it with the **three part-filled bars** toolbar button, or tick it under **Settings ▸ Windows to open at Start**. It opens by itself for a **stimulation-only** run, where it is the only window with anything to show.

![The progress monitor, simple view](images/progress-monitor.png)

### The header

Across the top:

- a **lamp** showing the rig's state,
- **how far along the whole session is**, as a large number (a count or a percentage, see **Show** below),
- **what is happening**: the state and `run 3 of 20`, plus `stimulation only` when that is the mode,
- **elapsed time** and `~12:30 left`.

The time left is measured from the rate the session is actually going once there is enough of a run to measure it, and from the plan's own timing before that. Either way it is an estimate: a randomized ISI makes a duration an average, and an advance criterion can end any run early.

### Views

**View** chooses what, if anything, is drawn under the header:

| View | Shows | Use it when |
| --- | --- | --- |
| **Simple** (default) | Nothing but the header and the controls. The window shrinks to just those two strips | The question is "how long until I can go home". Leave it in a corner or on a second monitor |
| **Bars** | One bar per stimulus, or with **Group** set to a parameter, one bar per value of it | A 4-frequency × 5-level bank is 20 bars by stimulus, 4 by Frequency, 5 by Level: the same progress asked three ways |
| **Heat map** | One parameter across (**X**), one up (**Y**), each cell shaded by how complete that condition is | The classic Frequency × Level grid. It is the one view that shows a **hole**: a condition the bank does not contain is drawn empty rather than as a small number, so a design mistake is visible before the session ends |

![The progress monitor, heat map view](images/progress-monitor-heatmap.png)

Bar colours: **grey** is not started, **blue** is under way, **amber** is being presented right now, **green** is finished.

The window changes height to suit the view. Switching to *Bars* or *Heat map* grows it downwards to the height you last used for a plot; switching back to *Simple* shrinks it again. Its top edge stays where it is, and its width is yours.

### The controls

| Control | What it does |
| --- | --- |
| **View** | Simple · Bars · Heat map |
| **Show** | What the numbers read as: **Counts** (`1536/6144`), **Percent** (`25%`), or **None**, where the shading speaks for itself. *None* suits a window read from across the room. The header keeps a percentage even under *None* |
| **Always on top** | Keeps this window above all others, remembered per rig |
| **Group** | For *Bars*: *Stimulus*, or one bar per value of a parameter |
| **X** / **Y** | For *Heat map*: the parameter across and the parameter up |

The second row is greyed out, not hidden, when the view does not use it, so the strip does not rearrange itself under the pointer.

### What is being counted

A condition's progress is **presentations**, not files: a condition is complete when every sweep the plan asked for has been presented. The tally is recomputed from the plan each time rather than added up event by event, so it cannot drift out of step with the schedule:

- **Planned** is every presentation the plan currently holds, per stimulus.
- **Done** is what finished runs actually recovered, plus the sweeps of the run streaming now, counted as they arrive. So a bar moves continuously during a run rather than jumping once per condition, and the count it moves to is the count the finished block keeps.

**Make-up runs make progress step back.** When artifact **Repeat** appends make-up runs, or you press **Repeat** for another block, the plan gets *larger*, so overall progress drops slightly at that moment. That is correct: the work grew.

In a **stimulation-only** run nothing is recorded, so the counts are presentations *played* (the header says so) and the bars step once per run instead of continuously.

The window has no timer of its own. It updates about twice a second while a schedule runs, and immediately when the state changes or a block finishes, so it costs almost nothing to leave open.

Developer details: [[mabr.ui.ProgressMonitor|mabr.ui.ProgressMonitor-Class-Reference]].

---

⬅️ [[Viewing Your Data]] · ➡️ **Next:** [[Analyzing Your Data]]
