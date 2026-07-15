# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A documentation repository ("Mechanical Keyboard Mods") of keyboard builds, mods, and techniques — notes and photos, not a software project. There is no build system, test suite, or CI. Almost all work here is editing Markdown, adding photos, and keeping the root `README.md` table of contents in sync.

## Structure

Each project lives in its own directory under a category folder, containing a `README.md` and an `images/` folder of `.jpg` photos (older projects use `photos/`; use `images/` for new ones):

- `homemade/` — self-designed and hand-built boards (Underset, LaserRaven, etc.)
- `premade/` — notes and reviews of commercial boards; VIA keymap `.json` files are kept alongside the README
- `3dprint/` — 3D-print projects, with `.stl`/`.step` models and Cura profiles committed
- `techniques/` — building techniques (wire glue, acrylic paint insulation, Hama-bead plates)
- `mods/` — modifications to existing boards
- `misc/` — everything else (typewriter keycaps, retro-brighting)
- `ergogen/` — Ergogen helper script and PCB-ordering notes

Some projects (e.g., Underset) have their full sources in a separate Codeberg repository; the directory here is a summary that links out.

## Root README is the table of contents

The root `README.md` indexes the whole repo. Every project needs an entry under the matching category heading, following the existing format:

- a relative link to the project's `README.md` with a one-line description
- one or two inline thumbnails: `<img src="path/images/foo.jpg" width="300"/>` (cropped variants for thumbnails are named `*_crop.jpg`)

When adding or renaming a project, update this TOC in the same change — keeping it consistent is an explicit maintenance concern in this repo's history.

## Ergogen workflow (PCB designs)

Boards designed with [Ergogen](https://ergogen.xyz/) keep their `config.yaml` and the generated `output/` tree (DXF outlines, `.kicad_pcb`, JSCAD cases) committed:

- Install with `sudo npm -g i ergogen`; compile with `ergogen config.yaml`, or `ergogen .` from the config's directory when external footprints must be pulled in
- `ergogen/ergogendot_on_any_filename` is a helper script that temporarily symlinks any `name.yaml` to `config.yaml` so `ergogen .` works with non-default filenames
- Ergogen output is a starting point: traces are drawn manually in KiCad, and the hand-finished boards live in `output/pcbs_produced/` (KiCad project plus gerber zips)

## Conventions

- License is GPL-3.0
- `.gitignore` excludes `*.wip` — work-in-progress files carry that suffix until they are ready to commit
