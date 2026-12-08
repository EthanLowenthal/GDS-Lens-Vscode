# GDS Lens

[![Visual Studio Marketplace](https://vsmarketplacebadges.dev/version-short/ethml.GDS-Lens.svg?style=flat-square&label=Marketplace&color=0f1720)](https://marketplace.visualstudio.com/items?itemName=ethml.GDS-Lens)
[![Installs](https://vsmarketplacebadges.dev/installs-short/ethml.GDS-Lens.svg?style=flat-square&label=installs&color=0f1720)](https://marketplace.visualstudio.com/items?itemName=ethml.GDS-Lens)
[![Open VSX downloads](https://img.shields.io/open-vsx/dt/ethml/GDS-Lens?style=flat-square&label=Open%20VSX%20downloads&color=0f1720)](https://open-vsx.org/extension/ethml/GDS-Lens)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENCE.md)

GPU-accelerated GDSII and OASIS viewer for VS Code, built in C++ and compiled
to WebAssembly. It renders layouts of over 100 million polygons.

Everything it needs ships inside the extension: no separate runtime, no native
binaries, nothing else to install. It runs in desktop VS Code, over Remote SSH,
WSL and dev containers, and in the browser on vscode.dev and github.dev.

![GDS Lens rendering a GDSII layout](images/example.png)

[Try it in the browser](https://lowenth.al/GDS-Lens/) by dropping a layout on
the page. The extension is the same viewer inside VS Code.

## Features

- **Large layouts**: GPU instancing draws repeated cells once. Up to 820M polygons once flattened, a 37 MB file on screen in 0.25 s, and smooth panning and zooming on a 127M polygon layout.
- **Ports**: photonic and electrical ports stored in the layout's metadata are drawn with orientation arrows, colored by type, and listed for the top cell.
- **Connections**: see which placed components connect through their ports, as a list or a schematic.
- **Layer panel**: automatic colors, per-layer toggles, filter, solo, shape counts, bulk show/hide. Load a `.lyp` layer properties file to match your PDK colors.
- **Inspect**: click a shape, text label or placed cell to see its layer, cell path, instance name, bounding box, area, perimeter and GDSII or OASIS properties.
- **Hierarchy**: browse the cell tree, frame any cell, outline every placement of it, or show any cell as the new top.
- **Live preview**: a Python layout script's `show()` call opens or reloads the layout in VS Code.
- **Find**: search cells and text labels by name.
- **Ruler**: measure with snapping to vertices and edges.
- **Saved views**: name a camera position and layer set and return to it later.
- **DRC/LVS markers**: browse `.lyrdb` or ASCII marker databases as an overlay.
- **Compare layouts**: open two files overlaid in one viewer, crossfade between them, and highlight where they differ.
- **Auto reload**: when a generator script rewrites the file, the view updates and keeps your camera and layer visibility.
- **Theme**: follows your VS Code light or dark theme.

![Two layout revisions compared with differences highlighted, and a DRC marker selected in the marker browser](images/compare-markers.png)

## Install

Search for *GDS Lens* in the Extensions view, or install it from the
[Marketplace](https://marketplace.visualstudio.com/items?itemName=ethml.GDS-Lens)
or [Open VSX](https://open-vsx.org/extension/ethml/GDS-Lens). Then open any
`.gds`, `.oas`, or `.oasis` file. Gzipped files open too. The format is read
from the file's contents, not its extension.

Drag to pan. Scroll to zoom.

If another extension that opens layout files is installed, VS Code may open
them there instead. Right-click the file's tab, choose **Reopen Editor
With...**, and pick **GDS Lens**. To make it the default, run **Reopen Editor
With...** again and choose **Configure default editor for '*.gds'...**, and do
the same for `.oas` files.

## Use the viewer

### Inspect a shape or label

In Pan mode, click a shape to select it. Of the shapes under the pointer, the
one whose outline is nearest is chosen, so clicking inside a small shape picks
it rather than a large box around it, and clicking on the large box's edge
picks the box. The selected shape is outlined on the canvas and a
card shows its layer, the cell it belongs to (click it to see the path from
the top, including which copy of an array you clicked), its bounding box, width
and height, area, perimeter, vertex count and GDSII or OASIS properties. Click
the same spot again to step to the shape underneath. Hidden layers are skipped.
The card's buttons show the cell as the new top, center the view on the shape,
open **Details**, or copy the details as text. **Details** lists every property
in full, along with the properties of each cell and reference on the path to
the shape. In the hierarchy panel, **ⓘ** shows a cell's or the library's
properties. Click empty space or press `Esc` to clear the selection.

With **Display > Text** on, labels can be selected too: click a label's text.
Its card shows the text, layer, cell path and anchor position, and **Center**
centers on the anchor. A label and a shape under the same point are stepped
through together, the label first when you click on its text.

The **Select** row, under Mode, sets what a click selects:

| Select | A click selects |
| --- | --- |
| **Shape** | The shape, as above (the default) |
| **Cell** | The placement in the top cell that holds the shape |
| **Auto** | The outermost placement the layout gives an instance name, else the same as Cell |

A selected placement is outlined, and its card shows its instance name, cell,
path, bounding box and size. Instance names are read from property 0 of each
reference. With Select on Cell or Auto, the placement a click would select is
outlined as the pointer moves. `Alt`+click selects one level up: the placement
that holds the current selection. In the card's path, click any step to
select that placement.

`Shift`+click adds a shape or placement to the selection, or removes one that
is already in it. Every selected item is outlined and the card says how many
are selected. With the hierarchy panel open, selecting a placement opens the
tree to its row.

Far out, a placed copy of a repeated cell smaller than 3 pixels across is drawn
as one filled box in its main layer's color.

The first click in a layout reads the file's hierarchy once, which takes about
as long as opening it; clicks after that are immediate.

### Hierarchy

Press `H` or click **Hierarchy** to open the cell tree. Click a row to frame
that cell and outline every placement of it on the canvas. Press `Esc` to clear
the outlines. A cell placed more than once by its parent is one row marked `×N`.

To look at one cell on its own, click **⤒** on its row (**Show as new top**).
The view then shows only that cell and what it places, at the cell's own
origin, and the layer counts, search, ports and hierarchy follow it. The
**Back to** button above the tree, or `Esc`, returns to the full layout. A file with several
top cells lists each as a root row, so this is also how to view one of them
alone. Each switch re-reads the layout, so on a very large file it takes about
as long as opening it.

### Find

Press `/` to open the search box. **Cells** matches cell names and opens the
tree down to the result. **Labels** matches the layout's `TEXT` labels,
including labels on hidden layers, and pans to the match. Use `↑` `↓` and
`Enter` to pick a result. The tree returns when you clear the box.

### Layers

Every layer gets a color and a row with a toggle and its shape count in this
file, with no setup. Filter by layer number, datatype, name, or group.
**Show: All | None | Invert** applies to the filtered rows. Click **S** to solo
a layer; click it again to restore the previous selection. To use your PDK's
colors and groups, click **Load .lyp File** in Display. The `.lyp` applies to
every layout you open after that, until you click ✕ on its row to unload it.

### Display

| Control | Effect |
| --- | --- |
| **Fill** | **None**, **Hatch** (each layer's fill pattern) or **Solid** (flat, translucent) |
| **Text** | Draw the layout's `TEXT` labels in their layer's color. Off by default. |
| **Ports** | Draw ports stored in the layout's metadata. Off by default. |
| **Merge Overlaps** | Draw each layer as the union of its polygons, without internal edges |
| **Spotlight** | Dim everything outside the selection |
| **Grid** | Reference grid at a round nm, µm, or mm step that follows the zoom |
| **Load .lyp File** | Custom layer colors |
| **Load Marker File** | DRC/LVS marker database |
| **Reset View** | Refit the layout to the window |
| **Keyboard Shortcuts** | List the viewer's keyboard shortcuts |

Fill, Text, Ports, Merge Overlaps, Spotlight and Grid are remembered: the next layout
you open starts with them set the way you left them.

### Saved views

Click **Save Current View** to store the camera and layer visibility under a
name. Click a saved view to restore both. Views are kept per layout and survive
closing the file.

### Measure

Press `M` to switch to Distance mode. Click two points to read the distance,
Δx, Δy, and angle. Points snap to the nearest vertex or edge. Hold `Alt` to
place a point freely, or `Shift` to constrain to horizontal or vertical.
Finished rulers stay on the canvas until you clear them with `Esc`.

To measure the angle between two edges, choose **Angle** in the Mode row and
click two edges of the layout's shapes. The edge under the pointer is
highlighted before you click. The label shows the angle between the edges,
with an arc where their lines meet, and the closest distance between them.
The edges are read from the file's own coordinates, so the angle is exact.
Dragging still pans in Angle mode.

### Coordinates

The pointer coordinate is shown below the scale bar in microns. To copy it,
right-click the layout and choose **Copy coordinate**. To jump to a coordinate,
run **GDS Lens: Go to Coordinate** and paste it. Units `nm`, `um`, `µm`, and
`mm` are accepted, as are the formats DRC reports use, such as `(x, y)` or
`x=…, y=…`. A crosshair marks where you landed.

### DRC/LVS markers

Click **Load Marker File** and choose a `.lyrdb` report database or an ASCII
DRC results file. The **Markers** folder lists each rulecheck with its marker
count. Rulechecks start hidden, so nothing is drawn until you click a marker's
row, which zooms to it and draws it, or turn on **◼ visible** in a rulecheck to
draw all of its markers as a red overlay above all layers.

Press `[` and `]` to step through markers. With a marker selected in a hidden
rulecheck, stepping stays within that rulecheck; otherwise it goes through
every rulecheck you have turned on. **Opacity** fades the whole overlay. The
marker file is remembered per layout; click ✕ on its row to unload it.

### Ports

Each port is drawn as a bar across its width with an arrow in the direction it
faces: orange for optical, green for electrical, blue for other types. The
**Ports** folder lists the top cell's ports; click one to center on it. The
overlay is off until you turn on **Display > Ports**. The top cell's ports are
drawn at every zoom, and ports inside placed cells are drawn once you zoom in
far enough that 3,000 or fewer are in view. Ports are read from the port
metadata that Python layout tools store in GDSII and OASIS files. Files without
it look unchanged.

### Connections

The **Connections** folder lists how the top cell's placements connect, read
from their ports: two ports connect when they sit at the same point, face each
other and have the same width. A chain of straights, bends and tapers between
two components is one row, with the routing it runs through in the row's
tooltip. Click a row to outline and frame every placement the connection runs
through. Ports that meet nothing are listed too. Only ports are compared, not
the layout's geometry.

**Show schematic**, in the same folder, draws the connections as a diagram: a
box per component, placed where it sits in the layout, each port on the side it
faces, and a line per connection, with routing left out. A hollow port meets
nothing. Hover a box to outline its placement on the canvas, click it to frame
it, and double-click it to show its cell as the new top. Click a line to
outline the routing it stands for. Scroll to zoom, drag to pan, and click
**Expand** for a larger panel.

### Reload

When the open file changes on disk, a header offers **Reload**. Reloading keeps
the camera and layer visibility. Click **Always** to reload without asking.

### Compare layouts

Two ways in:

- With a layout open, use the compare button in the editor's title bar, or run
  **GDS Lens: Compare Current Layout With...**, and pick the file to compare
  against. The open layout is A, the one you pick is B. The picker opens in
  the open layout's folder.
- Or select two layout files in the Explorer, right-click, and choose **Compare
  Layouts**. Running that command with nothing selected asks for both files.

Both open in one viewer, overlaid through one camera, and the panel gains a
**Compare** folder:

- **A ↔ B** crossfades between them. Either end shows one layout on its own,
  the middle overlays both. Flicking between the ends shows what moved.
- **Tint sources**, off by default, shifts each layout toward its own hue, so
  two revisions with the same colors can be told apart in the overlay.
- **Highlight differences** marks, layer by layer, where the two disagree: red
  where only A has geometry, green where only B does. It works at the
  resolution you are viewing, so zoom in to resolve smaller differences. It
  shows where to look; it is not a geometric XOR and does not report an area.

The layer list shows both layouts' layers, marked **A** or **B** where only
one of them has it, so a layer added or removed between revisions shows up as
a row. The hierarchy browser roots both cell trees, and cell and label search
covers both, with the same marks on the results.

Everything else is single: one camera, one set of rulers, one `.lyp`, one
marker database. The reload banner names whichever file changed on disk, and
reloading clears rulers, as it does for a single layout.

### Live preview from Python

In desktop VS Code, GDS Lens listens for the layouts that Python layout
libraries send with `c.show()`. Run a script that calls `c.show()` and the
layout opens in GDS Lens beside the editor you are working in. If that layout
is already open, GDS Lens reloads it and keeps the camera and layer
visibility; `c.show(keep_position=False)` frames the whole design instead.
A `lyrdb` passed to `show()` loads as the layout's marker database. Your
Python code does not change.

`show()` sends the layout to port 8082 on your own machine. Only one program
can listen on that port at a time, and other layout viewers use it for the same
purpose. If another program has the port when VS Code starts, it keeps it and
`show()` goes there; the status bar shows the port with a disconnected icon,
and clicking it tries again. If GDS Lens has the port, the other program cannot
listen on it until you close VS Code or turn the server off. With several VS Code windows open,
the window you switch to takes the port when no other program holds it.

To turn the server off, set `GDS-Lens.liveServer.enabled` to `false`. The
server is not available on vscode.dev or github.dev, because a browser cannot
open a network port. GDS Lens ignores the `libraries`, `l2n`, `technology` and
`markers` that `show()` can send; they are named in the log `show()` prints.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `H` | Show or hide the hierarchy panel |
| `/` | Open the find box and type in it |
| `↑` `↓` `Enter` | Walk the find results and pick one |
| `M` | Switch between Pan and Distance |
| `Esc` | Clear the find query, abandon a measurement, clear finished rulers, or clear cell outlines |
| `Alt`+click | Select the placement one level up |
| `Shift`+click | Add to or remove from the selection |
| `Alt` | Place a measure point without snapping |
| `Shift` | Constrain a measure point to horizontal or vertical |
| `[` `]` | Step through marker violations |
| `Ctrl+G` | Go to a coordinate |
| `Ctrl+K D` (`Cmd+K D` on macOS) | Compare the open layout with another |

`H`, `/`, `M`, `[`, `]`, `Ctrl+G` and `Ctrl+K D` are VS Code keybindings, so
you can change them in **Keyboard Shortcuts**: search for `GDS Lens`. The
single-key ones apply only while the viewer has focus and you are not typing in
one of its text boxes. `Ctrl+K D` applies to a single layout, not to Compare.

To see the list in the viewer, run **GDS Lens: Show Keyboard Shortcuts** or use
**Display > Keyboard Shortcuts** in the viewer's panel. The list shows the default keys,
and its **Customize...** button opens Keyboard Shortcuts filtered to GDS Lens.

## Commands

| Command | Action |
| --- | --- |
| **GDS Lens: Go to Coordinate** | Center the view on a pasted coordinate |
| **GDS Lens: Compare Layouts** | Open two layouts overlaid in one viewer, with a crossfade and a difference highlight |
| **GDS Lens: Compare Current Layout With...** | Compare the layout you have open against another you pick |
| **GDS Lens: Toggle Hierarchy** | Show or hide the hierarchy panel |
| **GDS Lens: Find Cell or Label** | Open the find box |
| **GDS Lens: Toggle Distance Mode** | Switch between Pan and Distance |
| **GDS Lens: Previous Marker** / **Next Marker** | Step through marker violations |
| **GDS Lens: Show Keyboard Shortcuts** | List the viewer's keyboard shortcuts |
| **GDS Lens: Get Started** | Open the getting-started walkthrough |
| **GDS Lens: Toggle Auto-Reload on Change** | Turn automatic reloading on or off (the `GDS-Lens.autoReload` setting) |
| **GDS Lens: Toggle Debug Tools** | Show or hide the render stats readout and debug log |

## Settings

| Setting | Default | Effect |
| --- | --- | --- |
| `GDS-Lens.autoReload` | `false` | Reload a layout when its file changes on disk, without asking |
| `GDS-Lens.liveServer.enabled` | `true` | Listen for `show()` from Python layout scripts (desktop only) |
| `GDS-Lens.liveServer.port` | `8082` | Port for that server. `show()` always uses 8082 |

## Performance

Parsing, flattening, and triangulation run in a WebAssembly worker, off the
main thread, so the editor stays responsive while a file loads. Drawing is
WebGL2 on the GPU, with one vertex buffer per layer.

A cell is GPU-instanced based on what instancing saves, not on how often it is
placed. Instancing avoids storing a flattened copy of every placement, but
costs a draw call per cell per layer in every frame. A cell is instanced when
its flattened copies would take a lot of memory, so a cell placed 100,000
times still instances, while a small cell placed a dozen times is flattened
into its layer's buffer.

Panning and zooming a very large layout reprojects the last render instead of
redrawing the geometry, then does one real render when the camera stops. The
frame it settles on is the same as one drawn without reprojection. Merge
Overlaps and the compare difference highlight are not covered and redraw
every frame.

Measured on generated stress layouts and a 37 MB test layout:

- The 37 MB GDSII file is on screen in about 0.25 s.
- Dragging a 127M polygon layout takes 8.4 ms a frame, down from 606 ms.
- A test chip of 2.5M polygons in 8,000 distinct cells draws a frame in under
  1 ms, down from 108 ms, and loads in 1.27 s, down from 4.35 s.

Everything is held in the 4 GB address space of 32-bit wasm, which sets these
limits on what loads. The limit depends on how much of the layout is distinct
geometry:

| Layout | Limit |
| --- | --- |
| Repeated cells (100 cells of 40 rectangles, placed 20M times) | 820M polygons once flattened |
| Flat rectangles | 10M polygons |
| Flat 40-vertex curves, like waveguide routing | 2.3M polygons |

To measure your own files, run `npm run bench -- <file>...`. See
[Benchmarking](DEVELOPING.md#benchmarking).

## Release notes

See [`CHANGELOG.md`](CHANGELOG.md). Build instructions are in
[`DEVELOPING.md`](DEVELOPING.md).

The viewer itself is the [gds-lens](https://github.com/EthanLowenthal/GDS-Lens)
package, which you can also embed in a web page.
