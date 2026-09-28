# `mabr.ui` Package Functions Reference

Reference for the three small package functions in `+mabr/+ui` that are neither windows nor
dialogs: `hideAxesToolbar`, `wikiURL` and `wikiLink`. Each exists so that a choice every
window has to make is made in one place.

- [+mabr/+ui/hideAxesToolbar.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bui/hideAxesToolbar.m)
- [+mabr/+ui/wikiURL.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bui/wikiURL.m)
- [+mabr/+ui/wikiLink.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bui/wikiLink.m)

For where they sit in the GUI as a whole, read [[Developer Guide]] first.

## Table of contents

- [Diagram](#diagram)
- [`hideAxesToolbar`](#hideaxestoolbar)
- [`wikiURL`](#wikiurl)
- [`wikiLink`](#wikilink)
- [Usage](#usage)
- [See also](#see-also)

## Diagram

Each function with its signature, and who calls it.

```mermaid
classDiagram
    class hideAxesToolbar {
        <<function>>
        +hideAxesToolbar(ax)
    }
    class wikiURL {
        <<function>>
        +url = wikiURL(page)
    }
    class wikiLink {
        <<function>>
        +h = wikiLink(parent, page, text, tip)
    }

    wikiLink --> wikiURL : builds the address
    App ..> wikiURL : openHelp (Help menu, toolbar, About Test Mode)
    AudioSettingsDialog ..> wikiLink : "What Test Mode proves"
    LivePlot ..> hideAxesToolbar
    MetricPlot ..> hideAxesToolbar
    ProgressMonitor ..> hideAxesToolbar
    StimulusViewer ..> hideAxesToolbar
    FilterDialog ..> hideAxesToolbar
    TraceOrganizer ..> hideAxesToolbar
    TraceInspector ..> hideAxesToolbar
```

## `hideAxesToolbar`

```matlab
mabr.ui.hideAxesToolbar(ax)
```

| Argument | Meaning |
|---|---|
| `ax` | One axes or an array of them. Classic `axes` and `uiaxes` alike |

Switches off the interactive axes toolbar (the zoom / pan / rotate / export glyphs that
appear when the pointer enters an axes) by setting `ax.Toolbar.Visible = 'off'` on each.
Returns nothing.

**Why.** MABR's plots are live views that redraw on a timer, and the toolbar's zoom state
fights the autoscaling those views do every tick. The windows that do need interaction (the
trace organizer, the inspector) carry their own. **Every axes MABR creates goes through
this function**: the live plot, the analysis window and its static pop-out copy, the
progress monitor, the stimulus viewer, the filter dialog, the trace organizer and the
inspector. A new plot needs one call after its `axes`/`uiaxes`, so every plot in the
toolbox makes the same choice.

**Never throws.** An entry that is not a live graphics object, or has no `Toolbar` property
(an older release, a deleted handle), is skipped. A toolbar that cannot be reached is
silently left alone. A missing toolbar is the outcome asked for anyway.

## `wikiURL`

```matlab
url = mabr.ui.wikiURL()        % the wiki's front page
url = mabr.ui.wikiURL(page)    % a named page, e.g. wikiURL('Test-Mode')
```

| Argument | Meaning |
|---|---|
| `page` | The wiki's own page name, hyphens and all (`'Test-Mode'`, not `'Test Mode'`). Passed through unaltered, since only the wiki knows how its pages are named. Omitted or empty means the front page |

| Returns | Meaning |
|---|---|
| `url` | `'https://github.com/dstolz/MABR/wiki'`, or that plus `'/' page` |

**Why.** It is the one place the wiki's address lives, so a menu item, a toolbar button and a
hyperlink inside a dialog cannot end up pointing at three different spellings of it. The
wiki is a **separate repository** with no copy in the code tree to link to instead, which is
exactly why the URL is worth centralizing. `mabr.ui.App.openHelp` opens it with
`web(url,'-browser')` for **Help ▸ MABR Wiki**, the toolbar's help button, and **Help ▸
About Test Mode…** (`'Test-Mode'`).

## `wikiLink`

```matlab
h = mabr.ui.wikiLink(parent, page)             % 'Documentation' -> that page
h = mabr.ui.wikiLink(parent, page, text)       % your own link text
h = mabr.ui.wikiLink(parent, page, text, tip)  % and your own tooltip
```

| Argument | Default | Meaning |
|---|---|---|
| `parent` | required | Any uifigure container, typically a `uigridlayout` |
| `page` | required | Passed to `wikiURL` |
| `text` | `'Documentation'` | Link text |
| `tip` | `'Opens the MABR wiki in your browser.'` | Tooltip |

| Returns | Meaning |
|---|---|
| `h` | A `uihyperlink`, or, if that could not be built, a `uibutton` whose press calls `web(url,'-browser')` |

The caller places it: set `h.Layout.Row` / `h.Layout.Column` like any other component.

**Why a component, not a menu item.** A mode the operator can switch on needs somewhere to
read about what it does *before* they trust the data that comes out of it. The honest place
for that is beside the control, not three menus away. Its one current use is the *What Test
Mode proves* link under the Test Mode checkbox in `mabr.ui.AudioSettingsDialog`. A Test Mode
run writes files that look exactly like real data, so the explanation belongs next to the
switch.

**Why the fallback.** `uihyperlink` arrived in R2021b, which is also `mabr.Config`'s floor,
so it is available by definition. The fallback is not defensiveness about the release: a link
that silently failed to build would take the explanation of the mode with it, and a plain
button that opens the same page is better than a blank row.

## Usage

```matlab
fig = uifigure;
g   = uigridlayout(fig,[2 1]);

ax = uiaxes(g);
mabr.ui.hideAxesToolbar(ax);              % one call per new plot

lnk = mabr.ui.wikiLink(g,'Test-Mode','What Test Mode proves');
lnk.Layout.Row = 2;

web(mabr.ui.wikiURL('Verification-Suite'),'-browser');
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.ui.App|mabr.ui.App-Class-Reference]] — the Help menu and toolbar that use `wikiURL`
- [[mabr.ui.AudioSettingsDialog|mabr.ui.AudioSettingsDialog-Class-Reference]] — the one `wikiLink`
- [[mabr.ui.LivePlot|mabr.ui.LivePlot-Class-Reference]] — a timer-driven view that needs the toolbar off
- [[mabr.ui.Icon|mabr.ui.Icon-Class-Reference]] — the other small shared GUI helper
- [[Test Mode]] · [[Developer Guide]]
