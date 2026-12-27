# diskvein

`diskvein` is a native disk-usage explorer written in [Blood](https://github.com/anomalyco/blood). It scans a directory (your home directory by default) and renders it as a squarified treemap: larger rectangles are larger files and folders, colored by kind, with reclaimable build/cache output marked by diagonal hatching.

![diskvein showing a generated demo directory](assets/screenshot.png)

## Features

- **Interactive treemap** — click a directory to zoom in, click breadcrumbs to jump, arrow keys walk tiles, and wheel zoom / middle-button drag pan the view. Selection and hover details show path, size, file count, and share of the root.
- **Live scanning** — scans run incrementally with a bounded, non-actionable preview, progress lanes, elapsed time, and cancellation. The previous tree remains usable until the completed scan swaps in.
- **Disk space and volumes** — reads volume capacity/free space with `statvfs`, attributes marks to the scanned volume, and lets you open another folder or mount from the location picker.
- **Scan options** — toggle apparent vs. allocated size, hidden entries, hardlink deduplication, and byte/file ranking. Topology-independent options re-project the existing tree without rescanning.
- **Categories and age view** — classify code, toolchains, media, documents, caches, git stores, and other folders; hatch reclaimable folders; switch to age-based coloring with the color mode.
- **Marks and review** — mark files or folders without touching disk, then review totals and projected free space before removing. Trash and permanent modes are explicit; permanent removal requires confirmation and guards refuse roots, home/ancestors, mount points, symlink targets, and paths outside the scan root.
- **Insights and filtering** — surface reclaimable folders and largest directories, and filter by name with live dimming while preserving ancestor context.

## Running

Prerequisites: the Blood toolchain and its package dependencies (`pkg/ui`). From the repository root:

```sh
blood build
./diskvein [--apparent] [DIR]
```

Or run directly:

```sh
blood run diskvein.main -- [--apparent] [DIR]
```

`DIR` defaults to `$HOME`. `--apparent` uses apparent file sizes instead of allocated blocks.

## Controls

| Input | Action |
| --- | --- |
| Click / `Enter` | Select tile; click/Enter on a directory zooms into it |
| `Esc` / `Backspace` | Go up a directory / close overlays |
| `Home` | Return to the scan root |
| Arrows | Move selection between visible tiles |
| `Space` / `Ctrl`/`Cmd`+click | Mark or unmark the selected tile |
| `c` | Open the marked-items review panel |
| `r` | Rescan the current folder |
| `v` or `l` | Open the location picker |
| `/` | Focus the name filter |
| `w` | Toggle “Worth a look” insights |
| `d` / `i` / `h` / `m` / `a` | Toggle apparent size, hidden files, hardlink dedup, metric, age colors |
| `+` / `-` / `0` | Zoom in / out / reset view |
| Middle-button drag | Pan the view |
| `?` | Toggle help |
| `q` | Quit |

## Code layout

| File | Responsibility |
| --- | --- |
| `main.blood` | CLI argument parsing and entry point |
| `app.blood` | UI state machine, drawing, input handling, scan/review/location flows |
| `tree.blood` | Filesystem scanning, compact node arena, live scan jobs, projection |
| `treemap.blood` | Squarified layout, hit testing, zoom/pan view transform |
| `classify.blood` | Category and reclaimable-content rules |
| `marks.blood`, `removal.blood`, `space.blood` | Mark handling, safe removal planning/execution, volume and free-space measurement |
| `filter.blood`, `insights.blood` | Name matching and reclaimable/largest-folder findings |
| `palette.blood`, `size.blood` | Colors and human-readable sizes |
| `*_tests.blood` | Unit, UI-scene, and filesystem fixture tests |

## Checks

```sh
blood check
blood test
blood lint diskvein
```
