<p align="center"><img src=".github/header.svg" alt="blood-frost: Acrylic or mica behind a translucent window" width="100%"></p>

# blood-frost

[![CI](https://github.com/msalexms/blood-frost/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-frost/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-frost?color=d3202f)](https://github.com/msalexms/blood-frost/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms](https://img.shields.io/badge/platform-Windows%2011-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)

**What shows through a translucent window on Windows 11, for [Blood](https://github.com/anomalyco/blood) programs.**

The desktop blurred (acrylic), only the wallpaper (mica), or everything as it is. For a window made by a toolkit that draws with transparency but doesn't let you choose among them: all it needs is the window's `HWND`. Blood's own `ui` has acrylic, with `Window.set_glass`, and mica without it.

## Features

- Acrylic, mica or clear behind a window, in its dark or light version.
- Rounded corners.
- Reads back what was chosen for a window.
- Finds the main windows of the program, for when the toolkit doesn't tell their `HWND`s.
- Windows does the blur, so it costs nothing while nothing moves.

## Install

Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.2.1`](https://github.com/msalexms/blood-frost/tree/v0.2.1); with Blood 0.0.19, [`v0.2.0`](https://github.com/msalexms/blood-frost/tree/v0.2.0). Blood is pre-alpha, so expect this library to change with it.

In your `package.blood`:

```blood
deps: [
    Dep {
        name: "frost",
        source: .Git { url: "https://github.com/msalexms/blood-frost", tag: "v0.2.2" },
        allow_ffi: true,
    },
]
```

Then `blood pkg lock`. Provide `frost.FrostSys` in `main`.

## Quick start

```blood
namespace viewer

/// Blurs what is behind every window of this program. False if some can't.
fn frost_all(dark: bool) -> bool needs { frost.FrostSys } {
    let all = true
    for window in frost.windows() {
        if !frost.put(window, .Acrylic, dark) { all = false }
    }
    all
}
```

## Guide

The effect shows only where the window draws with an alpha below 1: how strong it looks is up to what you paint over it. In Blood's `ui`, paint the root with a translucent colour, or with none. `ui` also puts its own choice back when the colours of Windows change, so call `put` again after that.

`extend` is only for windows without `WS_EX_NOREDIRECTIONBITMAP`, where the effect isn't seen inside without it.

### How it works

`put` sets three attributes of the Desktop Window Manager with `DwmSetWindowAttribute`: `DWMWA_SYSTEMBACKDROP_TYPE`, `DWMWA_USE_IMMERSIVE_DARK_MODE` and `DWMWA_WINDOW_CORNER_PREFERENCE`. `extend` is `DwmExtendFrameIntoClientArea`; with it the system also paints its title bar under the inside, which shows if the window draws its own. Windows does the blur, so it costs nothing while nothing moves.

## API

| API | What it does |
| --- | --- |
| `put(window, behind, dark)` | Shows `.Acrylic`, `.Mica` or `.Clear` through `window` and rounds its corners. False when Windows can't |
| `extend(window, inside)` | Makes the frame reach the whole inside, or only the edges as usual |
| `of(window)` | What was chosen for it, or `None` |
| `windows()` | The main windows of this program that can be seen |
| `Behind` | `Acrylic`, `Mica`, `Clear` |

## Platforms

Windows 11 22H2 or later. Before that `put` returns false, and outside Windows every function does nothing.

## Limits

- On a Windows 11 older than 22H2, `put` returns false but has already applied the dark or light version and the rounded corners.
- The window has to be transparent already: made with `WS_EX_NOREDIRECTIONBITMAP` and DirectComposition, for example. This doesn't make an opaque one see-through.
- Windows paints a flat colour instead when the user turned off transparency effects, when saving battery, and behind windows that are not in front.

## Development

```sh
blood test
```

On Windows the tests make windows out of the screen and read back what was set. CI runs on Linux, where only the test that needs no window does anything.

## Related

- [blood-frameless](https://github.com/msalexms/blood-frameless): windows without the title bar of the system.
- [blood-backdrop](https://github.com/msalexms/blood-backdrop): soft coloured glows, when you paint the background yourself.
- [blood-clicks](https://github.com/msalexms/blood-clicks): right, middle and side clicks on the same kind of window.

## Licence

MIT, see [LICENSE](LICENSE).
