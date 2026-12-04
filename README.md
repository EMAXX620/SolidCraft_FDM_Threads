# FDM Threads for SolidCraft

<img width="1141" height="525" alt="image" src="https://github.com/user-attachments/assets/f0070607-03c7-4f99-b78b-7ce9988485f7" />

A SolidCraft plugin that makes **3D-printable threads**: cut a thread into any
shaft or hole in your design, or make a new threaded rod.

The threads are the **FDM 90° metric trapezoidal** family. A 90° included angle gives 45° flanks,
which print without support whichever way up the part is, and the shallow depth (a quarter of the
pitch) leaves wide, strong crests and roots. Sizes and clearances match the Fusion 360 thread
definition `FDM90MetricTrapezoidalThreads.xml`, so parts made in either program screw together.

> Formerly **FDM 90° Threads** (versions before 2.0.0). Current version: **2.7.0**.

## Features

- **Thread a face**: select the outside of a shaft or the wall of a hole and run. The plugin
  - works out whether it's a shaft or a hole (`auto` type) and picks the nearest standard size
    and usual pitch from the face;
  - resizes the face to the exact diameter the thread needs (as Fusion's modelled threads do);
  - handles ends that are square, angled, rounded or across a ridge, running the thread fully
    out at open ends and stopping it cleanly at a base, a shoulder or a blind hole's floor;
  - adds a 45° lead-in chamfer (or countersink in a hole) at open ends;
  - can leave a **plain shank**: a smooth length at the head side, with the thread running to the
    tip.
- **Threaded rod**: a new threaded body of any length, on the X, Y or Z axis, from any base point.
  Handy for bolts and for clearance test prints.
- **Sizes**: FDM90-3x1 up to 320 mm diameter, each with its standard pitches.
- **21 clearance classes**, 0.000 to 0.500 mm in 0.025 mm steps, to suit your printer.
- **Live hints** in the window show what each `auto` setting will use (for example "auto uses
  internal: the face is a hole", "auto uses 20 mm", "auto uses 3 mm"), updating as you click
  faces.
- **Remember Settings**: optionally reuse the last settings saved in the design.
- **Tidy timeline**: each run is one undo step, grouped in one named timeline folder, built from
  ordinary SolidCraft features you can edit, suppress or delete.
- **Thread diagnostics** (Plugins menu): a read-only report on the selected face, for bug reports.

## Requirements

- SolidCraft desktop **0.46 or newer** (icons and choice pictures need 0.44+, the live hints need
  the `dialog@0.1` hook). On SolidCraft 0.45, use version 1.9.13.

## Install

1. Download `fdm90-threads.zip` from the [Releases](../../releases) page.
2. In SolidCraft, open **Preferences > Plugins** and choose **Install plugin…**.
3. Pick the zip and click **Install**.

**FDM Threads** appears in the ribbon's Plugins group and in the Plugins menu, next to **Thread
diagnostics**.

**Updating:** remove the old version in **Preferences > Plugins** first, then install the new zip.
If you're coming from a version before 2.0.0, remove **FDM 90° Threads**. Threads made with an
older version stay as they were.

## Usage

### Thread a shaft or hole

1. Select the cylindrical face: the outside of a shaft or the wall of a hole.
2. Click **FDM Threads**. Leave **Make** on *Thread a face*.
3. Adjust the settings if needed, then click **Run**.

| Setting | What it does |
|---|---|
| **Face** | The face to thread. Starts with your selection; click another face to change it. |
| **Thread type** | `auto` (default) detects shaft or hole. `external` = shaft/bolt, `internal` = hole/nut. |
| **Diameter** | `auto` takes the size from the face, or choose one (for example `20 mm`). |
| **Pitch** | `auto` takes the usual pitch for the diameter; the list shows only that size's pitches. |
| **Clearance class** | Gap for printing, 0.000 to 0.500 mm. Use the **same class** on mating parts. 0.100 to 0.200 is a good start. |
| **Hand** | Right (normal) or left. |
| **Chamfer** | 45° lead-in at open ends: `auto` (thread depth), `custom` (set **Chamfer size**), or `none`. Ends joined to the part are never chamfered. |
| **Plain shank length** | Empty = thread the whole face. Otherwise this many mm stay smooth at the head side and the thread runs to the tip. |
| **Remember Settings/Use Last Settings** | Reuse the settings saved in this design by the last run. |

**Which end is the head side?** The end joined to the part, such as a shaft's base or a blind
hole's floor. If both ends are open (a through hole) or both are joined, the smooth part goes at
the end farther from where you clicked the face, so the thread starts at the end you clicked
near.

**Resizing:** the face is first brought to the thread's diameter: the major diameter for a shaft,
the minor diameter for a hole. For example, a 20 mm shaft at clearance 0.100 is turned down to
19.8 mm. You can model shafts and holes at the nominal size and let the plugin do the rest.

### Make a threaded rod

Set **Make** to *Threaded rod*, then choose the diameter, pitch, clearance, hand, **Length**,
**Axis** (X/Y/Z), **Base X/Y/Z**, an optional **Body name** and the chamfer. The rod is threaded
along its whole length.

### Tips for printing

- Print a short rod and a threaded hole of the same size at a few clearances to find what fits
  your printer, then use that class everywhere.
- The smallest sizes (3 to 5 mm) are at the limit of FDM: use a 0.4 mm nozzle or finer, 0.12 mm
  layers or finer, and print them upright.

## Scripting and agents

The plugin's `thread` entry can be run from SolidCraft's agent connection or CLI. Pass the face as
a selection reference, and use `shank` for the plain shank length:

```json
{
  "make": "thread",
  "face": [{ "type": "face", "body": "Body1", "index": 3, "point": [6, 0, 15] }],
  "type": "auto",
  "diameter": "auto",
  "pitch": "auto",
  "clearance": "0.100",
  "chamfer": "auto",
  "hand": "right",
  "shank": 8
}
```

For a rod, use `"make": "rod"` with `rod_length`, `axis` and `base_x` / `base_y` / `base_z`.

## What it builds

Everything is made with ordinary SolidCraft features, grouped in one timeline folder per run (for
example *FDM90-20x4 0.100e thread*):

- an **Offset Face** to resize the face, only when it isn't already the right diameter. It follows
  later edits: shorten the extrude a hole is in and the resized wall follows. (With a plain shank,
  or at an angled or rounded opening, Cylinder features are used instead.)
- a **Chamfer** at square open ends, or a revolved 45° countersink at angled or rounded ones;
- one **sketch** of the thread's groove profile (hidden once the thread is made);
- a **Coil** that sweeps the profile into a groove body, trimmed to the threaded length;
- a **Combine** that cuts the groove from your part.

Names end in the run's number in the design (for example *… profile (2)*), because SolidCraft
needs unique names. The plugin doesn't re-run when the design changes. Making the part shorter
afterwards is fine; if you make it longer or change the hole's diameter, delete the thread's
folder and run it again.

## Limitations

- The face must be one complete cylinder, not a partial or split one.
- Beside an angled or rounded opening, a thread turn can occasionally break the surface as a tiny
  notch.
- The finest pitches stop below the 0.500 mm clearance class, as in the original table. The plugin
  tells you the largest class available.

## Building from source

The plugin is a WebAssembly component for SolidCraft's `craft:plugin@0.1.0` interface, written in
C.

**Tools:** [wasi-sdk](https://github.com/WebAssembly/wasi-sdk) 25,
[wasm-tools](https://github.com/bytecodealliance/wasm-tools) 1.219.1, and (only to regenerate
the bindings) [wit-bindgen](https://github.com/bytecodealliance/wit-bindgen) 0.36.0.

```sh
WASI_SDK=/path/to/wasi-sdk-25.0 WASM_TOOLS=/path/to/wasm-tools ./build.sh
```

This writes `build/fdm90-threads.wasm`. To package the plugin, put `plugin.json`,
`fdm90-threads.wasm`, `README.md` and the `icons/` folder in a folder named `fdm90-threads`, and
zip that folder.

### Repository layout

| Path | Contents |
|---|---|
| `src/plugin.c` | The plugin |
| `src/json.c` | A small JSON reader and writer |
| `threads_table.h` | The thread table, generated from the Fusion 360 XML by `parse.py` and `gentable.py` |
| `gen_manifest.py` | Generates `plugin.json` (the window's settings) from the thread table |
| `tools_draw_icons.py` | Draws the icons in `icons/` and checks them against SolidCraft's icon rules |
| `wit/` | The plugin interface (`craft:plugin@0.1.0`, plus the dialog provider) |
| `gen/` | C bindings generated by wit-bindgen from `wit/` |
| `test/` | Mock host and tests |

### Tests

`test/` holds a mock SolidCraft host (`host.c`) and a driver (`driver.c`), composed with the
plugin by [wac](https://github.com/bytecodealliance/wac) using `compose.wac`, and run with
[wasmtime](https://wasmtime.dev). The host logs every command the plugin sends. The Python tests
check those commands against real face and edge data exported from SolidCraft (`test/real/`):

- `check_manifest.py`: `plugin.json` against SolidCraft's dialog, icon and pick-field rules
- `check_fit.py`: every bolt/nut pair in the table mates without interference
- `slanted_ends.py`, `real_block1.py`, `real_block1_edges.py`, `real_block4.py`, `real_drawer.py`:
  angled, rounded and ridged openings
- `auto_type.py`, `hook_hints.py`: shaft/hole detection and the window's hints
- `make_modes.py`: thread and rod output against earlier versions
- `shank.py`: the plain shank
- `offset_face.py`: resizing with Offset Face

## Changelog

See [CHANGELOG.txt](CHANGELOG.txt).

## Related

- **FDM Bolt & Nut Designer**: bolts and nuts in the same thread family.

## License

[MIT](LICENSE)
