# MappAzzone — essential video mapping

*[Leggi in italiano](README.md)*

MappAzzone is a free, open-source projection-mapping tool: it lets you project
video and images onto real surfaces (walls, objects, stage sets) and line them
up by dragging corners.

It is a single file (`index.html` + the `fonts/` folder). No installation,
**100% offline**: fonts are bundled locally, with no server, no CDN and no
external browser needed. A native macOS app is built from `src-macos/`
(`src-macos/build.sh`), and Windows users can start it with
`MappAzzone-Windows.bat`.

Inspired by Resolume Arena (Advanced Output) and by the open-source tools
GLMixer and Veejay.

## Getting started in 4 steps
1. **Load** — drag videos/images into the Media panel, click one to assign it to the selected slice.
2. **Map** — one slice per real surface. Drag the 4 corners onto the real edges,
   drag the centre to move, use the arrow keys for precision, `Alt`+drag to snap.
3. **Time** — on the timeline, drag the blocks to set when each slice appears;
   set start/duration/fades in the slice panel, press `Space` to preview.
4. **Project** — PROJECT → fullscreen on the projector. `ESC` exits, `B` blackout.

## Features
- Media library with drag-and-drop
- Quad slices with corner-pinning, presets (full screen, 2×2, side by side)
- Test pattern for focus and alignment
- Timeline with Premiere-style shortcuts (`J`/`K`/`L`, blade, trim, markers, snapping)
- Multiple layered clips per slice, with opacity and blend modes (screen, multiply, overlay…)
- X/Y/Z/rotation transforms, fill/fit/stretch, SVG support
- Keyframes for position, scale, rotation and opacity
- Control grid that follows each slice's perspective, with snapping
- Undo/redo, save/load mappings as `.json` (videos re-link by file name)
- Blackout and keys 1–9 to select slices

Press `?` in the app for the full list of shortcuts.

## Scope
No mixer, no effects, no BPM/MIDI: MappAzzone does mapping, and keeps it simple.

## License
[MIT](LICENSE)
