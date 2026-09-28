# `mabr.ui.FilterDialog` Function Reference

Reference for the modal editor over the display filter chain, a `mabr.FilterPolicy`:
[+mabr/+ui/FilterDialog.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bui/FilterDialog.m).

It is a **function**, not a class: it builds a modal `uifigure`, blocks in `uiwait`, and
returns the edited policy. For what the filters do and when to change them, read
[[Running an Experiment]] first.

## Table of contents

- [Diagram](#diagram)
- [Signature](#signature)
- [Three independent switches](#three-independent-switches)
- [The plot is the chain as applied](#the-plot-is-the-chain-as-applied)
- [Returned undesigned](#returned-undesigned)
- [Controls](#controls)
- [Usage](#usage)
- [See also](#see-also)

## Diagram

The dialog's local state and nested callbacks, and what it talks to. `#` marks a nested
(private) function.

```mermaid
classDiagram
    class FilterDialog {
        <<function>>
        +policy = FilterDialog(policy0, Fs)
        #readControls()
        #onChange()
        #onDefaults()
        #onOK()
        #onCancel()
    }

    FilterDialog --> FilterPolicy : validate(Fs), response(Fs), describe()
    FilterDialog ..> WindowPos : restore / remember 'FilterDialog'
    FilterDialog ..> hideAxesToolbar : the response axes
    App --> FilterDialog : onFilters, Fs = Config.ADCSampleRate
```

```mermaid
flowchart LR
    O["open over policy0"] --> E["edit: onChange re-validates<br/>and redraws the response"]
    E --> E
    E -->|OK| R["return readControls()<br/>(undesigned)"]
    E -->|Cancel or close| C["return []"]
```

## Signature

```matlab
policy = mabr.ui.FilterDialog(policy0)
policy = mabr.ui.FilterDialog(policy0, Fs)
```

| Argument | Default | Meaning |
|---|---|---|
| `policy0` | `mabr.FilterPolicy` | The chain to start from |
| `Fs` | `mabr.Config().ADCSampleRate` | The rate the response is computed and drawn at. It also sets the upper limit (`Fs/2`) of every frequency field |

| Returns | Meaning |
|---|---|
| `policy` | The edited `mabr.FilterPolicy`, **undesigned**, or `[]` if the user cancelled or closed the window |

The default `Fs` is constructed rather than read from a constant. The analysis rate is
derived from the rig's DAC rate (see `mabr.Config`), so there is no constant to read.
`mabr.ui.App` always passes `app.Config.ADCSampleRate`.

## Three independent switches

High pass, low pass and notch are three checkboxes, not one bandpass. That matches how they
are used at the bench: the high pass fights electrode drift, the low pass fights hiss, and
the notch fights whatever the mains is doing today. A rig rarely wants all three handled the
same way.

A switched-off section's fields are **greyed, not hidden**. Its numbers are not wrong, just
not in play. The roll-off dropdown greys only when both the high and low pass are off,
because the notch has a fixed order.

## The plot is the chain as applied

The lower half is a log-frequency magnitude plot (1 Hz to `Fs/2`, −60 to +6 dB) with a
dotted line at −6 dB. It draws `FilterPolicy.response(Fs)`, which is the response **as
applied**. `filtfilt` runs the chain in both directions, so the drawn magnitude is |H|²
and the corners read −6 dB, not −3 dB. The dialog draws what actually happens to the
signal rather than the textbook design. The title carries `describe()` and the rate.

With every section off, the plot draws the flat 0 dB line that choice really is, rather than
an empty axes.

`onChange` calls `validate(Fs)` on every edit. An unrealizable chain (high pass above low
pass, or a corner past Nyquist) shows the reason below the plot and **greys OK** instead of
throwing at a user mid-edit. The response line is blanked until the chain is valid again.

> 🔑 **Nothing here can damage data.** The dialog says so on its face: *Applies to the live
> plot, the trace organizer, and the sweep metrics only. Saved .abr files always hold the
> raw trace.* A filter dialog is exactly where a user would worry otherwise.

## Returned undesigned

`readControls` builds the result from a **fresh** `mabr.FilterPolicy` rather than from
`policy0`, so a chain that arrived already designed cannot carry a stale design out past an
edit. The caller designs at whatever rate it needs: `AcqController` at the live rate,
`Recording` at the trace's own. A design travelling with the object would break on a rate
change.

## Controls

| Row | Control | Notes |
|---|---|---|
| 1 | High pass checkbox + corner (Hz) | Removes DC offset, electrode drift and slow movement artifact |
| 2 | Low pass checkbox + corner (Hz) | Removes hiss and everything above the response band |
| 3 | Notch checkbox + centre (Hz) + width (Hz) | Width is −3 dB. Too wide and it eats the response |
| 4 | Roll-off | `order N (6N dB/oct)` over `FilterPolicy.Orders` (`[2 4 6 8]`). An incoming odd order is rounded to the nearest even one and clamped |
| 5 | Response plot | See above |
| 6 | What it does not touch | Fixed note |
| 7 | Validation message | From `validate(Fs)` |
| 8 | **Defaults** · **OK** · **Cancel** | Defaults resets to a fresh `FilterPolicy` (10 Hz – 3 kHz with a 60 Hz notch, order 4) |

The window is modal, fixed-size (460 × 540), and its position is remembered under
`mabr.ui.WindowPos` name `'FilterDialog'`, both on OK and on Cancel.

## Usage

```matlab
p = mabr.ui.FilterDialog(filters, cfg.ADCSampleRate);
if ~isempty(p)                       % [] = cancelled
    mabr.FilterPolicy.savePrefs(p);
    controller.Filters = p;          % the controller designs it at the live rate
end
```

Standalone, at the default rate:

```matlab
p = mabr.ui.FilterDialog();          % starts from a default FilterPolicy
```

The policy side (`validate`, `response`, `describe`) is covered by `tests/verify_filters.m`.
The dialog itself is interactive and has no script of its own.

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.FilterPolicy|mabr.FilterPolicy-Class-Reference]] — the object this edits
- [[mabr.ui.App|mabr.ui.App-Class-Reference]] — the Filters row that opens it
- [[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] — where the chain is designed for the live view
- [[mabr.Config|mabr.Config-Class-Reference]] — where the analysis rate comes from
- [[Running an Experiment]]
