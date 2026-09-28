# `mabr.ui.Icon` Class Reference

Member-by-member reference for the toolbar-glyph renderer:
[+mabr/+ui/Icon.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bui/Icon.m).

For the toolbars it draws, read [[The Main Window]] and [[Viewing Your Data]] first.

## Table of contents

- [Class diagram](#class-diagram)
- [Why ASCII art](#why-ascii-art)
- [Static methods](#static-methods)
- [The art format](#the-art-format)
- [The glyph set](#the-glyph-set)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member.

```mermaid
classDiagram
    class Icon {
        <<static only>>
        +fromArt(rows, rgb)$
    }

    App ..> Icon : toolbar glyphs
    TraceOrganizer ..> Icon : toolbar glyphs
    Notes ..> Icon : notepad glyph

    note for Icon "value class, never instantiated"
```

What it produces:

```mermaid
flowchart LR
    A["16 char strings,<br/>one per row"] --> B["fromArt(rows, rgb)"]
    B --> C["16x16x3 CData<br/>'X' inked, '.' NaN"]
    C --> D["uipushtool / uitoggletool CData"]
```

## Why ASCII art

Toolbar buttons take `CData`, not text. Every glyph in the app is therefore drawn as one
16-character string per row: **`'X'` is inked in the given colour and `'.'` is transparent
(`NaN`)**, leaving the system button background showing through — so the icon looks right
in any MATLAB theme without a second asset.

> 💡 **It is kept as art rather than index math** because the shapes have to be legible at
> 16 px, and that is only checkable by looking at them.

Every toolbar in MABR uses it, which is what makes their buttons read as one set:
`mabr.ui.App`, `mabr.ui.TraceOrganizer`, and the notepad button `mabr.ui.Notes` adds to
either of them. Each glyph draws what its window shows, so a toolbar reads without its
tooltips.

## Static methods

| Method | What it does |
|---|---|
| `fromArt(rows,rgb)` | Render a 16×16×3 `CData` from a cellstr of 16-character rows and an RGB triple |

Each owner keeps its own `glyph(name)` static that returns the art, so the shapes live
beside the toolbar that draws them: `App.glyph` and `TraceOrganizer.glyph` are private;
`mabr.ui.Notes.glyph()` is public, because both of the other toolbars borrow it.

## The art format

| Character | Meaning |
|---|---|
| `X` | Inked in `rgb` |
| `.` | Transparent (`NaN`) |

16 rows of 16 characters. Anything else is not part of the convention.

## The glyph set

**`mabr.ui.App`** (main window toolbar, in order):

| Glyph | Draws | Button |
|---|---|---|
| `live` | one evoked trace on a pair of axes | Live plot |
| `metrics` | three rising points on axes | Online analysis (a new window each press) |
| `traces` | three stacked traces | Trace organizer |
| `stim` | a loudspeaker radiating | Stimulus viewer |
| `progress` | three part-filled bars | Acquisition progress |
| *(Notes glyph)* | a ruled notepad | Session notes |
| `front` | three cascaded windows, the front one solid | Bring all MABR windows to the front |
| `pin` | a pushpin (toggle) | Keep the MABR window on top |
| `help` | a question mark | Help (MABR wiki) |

**`mabr.ui.TraceOrganizer`**: `grow` / `shrink` (amplitude), `spread` / `squeeze`
(spacing), `peaks`, `inspect` (a magnifying glass — opens the
[[mabr.ui.TraceInspector|mabr.ui.TraceInspector-Class-Reference]]), `save`, `load`,
`trash`, `help`, plus the same notepad glyph from `mabr.ui.Notes`.

## Usage

```matlab
rows = { ...
    '................'
    '................'
    '.....XXXXXX.....'
    '....X......X....'
    '....X......X....'
    '.....XXXXXX.....'
    '................'
    '................'
    '................'
    '................'
    '................'
    '................'
    '................'
    '................'
    '................'
    '................'};

cdata = mabr.ui.Icon.fromArt(rows, [0.16 0.26 0.42]);

tb = uitoolbar(fig);
uipushtool(tb, 'CData', cdata, 'Tooltip', 'Do the thing', ...
    'ClickedCallback', @(~,~) doTheThing());
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.ui.App|mabr.ui.App-Class-Reference]] — the main toolbar
- [[mabr.ui.TraceOrganizer|mabr.ui.TraceOrganizer-Class-Reference]] — the organizer's toolbar
- [[mabr.ui.Notes|mabr.ui.Notes-Class-Reference]] — the notepad button and its public glyph
- [[The Main Window]]
