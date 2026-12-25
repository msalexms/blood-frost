# blood-frost

**What shows through a translucent window on Windows 11, for [Blood](https://github.com/anomalyco/blood) programs:** the desktop blurred (acrylic), only the wallpaper (mica), or everything as it is. For a window made by a toolkit that draws with transparency but doesn't let you choose, such as Blood's own `ui`: all it needs is the window's `HWND`.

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

## Install

Requires Blood 0.0.19. Add to your `package.blood`:

```blood
deps: [
    Dep {
        name: "frost",
        source: .Git { url: "https://github.com/msalexms/blood-frost", tag: "v0.2.0" },
        allow_ffi: true,
    },
]
```

Then `blood pkg lock`. Provide `frost.FrostSys` in `main`.

## Use

| Function | Does |
| --- | --- |
| `put(window, behind, dark)` | Shows `.Acrylic`, `.Mica` or `.Clear` through `window`, in its dark or light version, and rounds its corners. False when Windows can't |
| `extend(window, inside)` | Makes the frame reach the whole inside. Only for windows without `WS_EX_NOREDIRECTIONBITMAP`, where the effect isn't seen inside otherwise |
| `of(window)` | What was chosen for it, or `None` |
| `windows()` | The main windows of this program that can be seen, for when the toolkit doesn't tell its `HWND`s |

The effect shows only where the window draws with an alpha below 1: how strong it looks is up to what you paint over it. For a window without the title bar of the system, see [blood-frameless](https://github.com/msalexms/blood-frameless). In Blood's `ui`, paint the root with a translucent colour, or with none.

## How it works

`put` sets three attributes of the Desktop Window Manager with `DwmSetWindowAttribute`: `DWMWA_SYSTEMBACKDROP_TYPE`, `DWMWA_USE_IMMERSIVE_DARK_MODE` and `DWMWA_WINDOW_CORNER_PREFERENCE`. `extend` is `DwmExtendFrameIntoClientArea`; with it the system also paints its title bar under the inside, which shows if the window draws its own. Windows does the blur, so it costs nothing while nothing moves.

## Limits

- `put` needs Windows 11 22H2. Before that, and outside Windows, it returns false and the window stays as it was.
- The window has to be transparent already: made with `WS_EX_NOREDIRECTIONBITMAP` and DirectComposition, for example. This doesn't make an opaque one see-through.
- Windows paints a flat colour instead when the user turned off transparency effects, when saving battery, and behind windows that are not in front.

## Develop

`blood test` makes windows out of the screen and reads back what was set.
