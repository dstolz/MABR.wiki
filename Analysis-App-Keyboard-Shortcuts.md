# ⌨️ Analysis App: keyboard shortcuts

> **Analysis App guide:** [[Overview|Analysis-App]] · [[Session & Grid|Analysis-App-Session-and-Grid]] · [[Series|Analysis-App-Series]] · [[Trials|Analysis-App-Trials]] · [[Study|Analysis-App-Study]] · [[Batch, review & export|Analysis-App-Batch-Review-and-Export]] · [[Settings|Analysis-App-Settings]] · [[Keys|Analysis-App-Keyboard-Shortcuts]] · [[Internals|Analysis-App-Internals]]

Letters run commands only while a **plot** has the keyboard. After a click in a text field, a table or a dropdown, letters are text again; click a plot to give the keyboard back. While the note editor is open, every key except **Esc** (cancel) and **Ctrl+Enter** (save) is text. After a click in the browser, the arrow keys move the tree and **Enter** opens the session. **F1** shows the keys of the tab you are on.

![F1: the keys of the tab you are on](images/analysis-keys.png)

This list is generated from the app's one keymap, `mabr.ui.analysis.Commands.sheet`. What the mouse does that no key does is listed after the keys of the Grid and Series tabs, as F1 lists it (`mabr.ui.analysis.Commands.gestures`).

## Everywhere

| Keys | Command |
|---|---|
| Ctrl+O | Open data folder… |
| F5 | Rescan folder |
| Ctrl+S | Save now |
| Ctrl+E | Export… |
| Ctrl+Shift+E | Export again |
| Ctrl+Z | Undo |
| Ctrl+Y or Ctrl+Shift+Z | Redo |
| Ctrl+N | Note… |
| Ctrl+Enter | Analyse |
| Ctrl+PgUp | Previous session |
| Ctrl+PgDn | Next session |
| f | Next needing review |
| Shift+F | Previous needing review |
| Ctrl+1 | Session tab |
| Ctrl+2 | Grid tab |
| Ctrl+3 | Series tab |
| Ctrl+4 | Trials tab |
| Ctrl+5 | Study tab |
| Ctrl+B | Show/hide browser |
| Ctrl+F | Find session |
| F1 | Keyboard shortcuts |
| Esc | Clear point / cancel drag / close editor |

## In the browser

| Keys | Command |
|---|---|
| Enter | Open the selected session |
| Delete | Remove the selected sessions from the study (exclude and hide; Show ▸ Hidden lists them) |

## Session tab

| Keys | Command |
|---|---|
| ↑ | Louder level |
| ↓ | Quieter level |
| ← | Previous series |
| → | Next series |
| Enter | Open series |

## Grid tab

| Keys | Command |
|---|---|
| ↑ | Louder level |
| ↓ | Quieter level |
| ← | Previous series |
| → | Next series |
| PgUp | Previous series |
| PgDn | Next series |
| Enter | Open series |
| Shift+Enter | Open condition in Trials |
| a | Accept fit |
| t | Threshold at selected level |
| i | No response |
| Alt+↓ | All levels respond |
| x | Exclude series (then note) |
| c | Clear decision |
| d | Detection verdict: cycle the override (auto → response → none) |
| n | Normalise traces |
| = or Shift+= or Num + or + | Scale up |
| − or Num − or - | Scale down |
| Shift+↑ | More stack spacing |
| Shift+↓ | Less stack spacing |
| Ctrl+0 | Reset zoom |

Mouse on the Grid tab:

| Mouse | Command |
|---|---|
| Drag the green line | Set the threshold: snaps half way between the two levels (the decision t makes on the louder); Alt held, the exact value (0.1 dB); above the loudest level, no response; below the quietest, all respond; Esc cancels, Ctrl+Z undoes |
| Click a trace | Select that condition |
| Double-click a trace | Open the Series tab on it |

## Series tab

| Keys | Command |
|---|---|
| ↑ | Louder level |
| ↓ | Quieter level |
| PgUp | Previous series |
| PgDn | Next series |
| ← | Previous candidate when a wave point is selected, else previous series |
| → | Next candidate when a wave point is selected, else next series |
| Shift+Enter | Open condition in Trials |
| a | Accept fit |
| t | Threshold at selected level |
| i | No response |
| Alt+↓ | All levels respond |
| x | Exclude series (then note) |
| c | Clear decision |
| d | Detection verdict: cycle the override (auto → response → none) |
| p | Auto-pick series |
| u | Re-track down |
| Shift+U | Re-track down, overwriting manual picks |
| 1 | Select wave I peak |
| 2 | Select wave II peak |
| 3 | Select wave III peak |
| 4 | Select wave IV peak |
| 5 | Select wave V peak |
| Shift+1 | Select wave I trough |
| Shift+2 | Select wave II trough |
| Shift+3 | Select wave III trough |
| Shift+4 | Select wave IV trough |
| Shift+5 | Select wave V trough |
| Alt+← or Shift+← | Nudge one sample earlier |
| Alt+→ or Shift+→ | Nudge one sample later |
| Delete | Wave absent here |
| Shift+Delete | Wave absent here and below |
| Backspace | Back to automatic pick |
| n | Normalise traces |
| = or Shift+= or Num + or + | Scale up |
| − or Num − or - | Scale down |
| Shift+↑ | More stack spacing |
| Shift+↓ | Less stack spacing |
| Ctrl+0 | Reset zoom |

Mouse on the Series tab:

| Mouse | Command |
|---|---|
| Drag the green line | Set the threshold: snaps half way between the two levels (the decision t makes on the louder); Alt held, the exact value (0.1 dB); above the loudest level, no response; below the quietest, all respond; Esc cancels, Ctrl+Z undoes |
| Click or drag on the evidence plot's level axis | Set the threshold there, by the same rules (drag its green line, or click the band of sweep counts along the bottom) |
| Click a trace | Select that level; on the selected level, with a wave point selected, move the point to the nearest extremum |
| Drag the selected wave point | Place it exactly where it is let go |

## Trials tab

| Keys | Command |
|---|---|
| ↑ | Louder level |
| ↓ | Quieter level |
| ← | Previous series |
| → | Next series |
| PgUp | Previous series |
| PgDn | Next series |
| = or Shift+= or Num + or + | Scale up |
| − or Num − or - | Scale down |
| Ctrl+0 | Reset zoom |
| r | Reject selected sweeps |
| Shift+R | Restore selected sweeps |

The **i** key means *no response* on every tab, and **n** means *normalise*. No unmodified letter does one thing on one tab and another thing elsewhere.
