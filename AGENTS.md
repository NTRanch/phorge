# AGENTS.md — phorge

## What this repo is

Phorge is the Nice Thoughts Ranch game creation pipeline: one
deterministic decision pipeline that takes a game from a blank page
to a buildable project by walking four axes in order — **language
stack → engine → animation type → genre**. A project is not a pile
of preferences; it is the path it took through these trees. Every
combination the pipeline emits must either name the Torogao layer
that implements it or record a TOROGAO-MODEL-GAP — a named, tracked
hole — so nothing is ever silently unbuildable.

A Nice Thoughts Ranch project. License: see `LICENSE`.

## Layout

- `README.md` — the pipeline overview, the four axes compactly, the
  master pipeline, and the axis decision trees.
- `docs/PIPELINE.md` — the full axis catalogue.
- `docs/DECISION-TREES.md` — the trees in full, with reading notes.
- `docs/SLATE-SCORING.md`, `docs/STUDIO-TEMPLATE.md` — further
  pipeline documents in `docs/`.
- `flake.nix` / `flake.lock` — reproducible dev environment (fleet
  pin; devShell provides `git`).

## The four axes, compactly

1. **Language** — a project declares a *stack*, not a language: one
   primary plus any of embedded scripting, shader, tooling, and a
   language-agnostic data layer (RON tables with refusing loaders).
   Rust is the default primary; Lua is the designated mix-in;
   GDScript is the fast-iteration primary.
2. **Engine** — Torogao is the singular build engine of record. Bevy,
   Godot 4, and a custom Rust host are the build routes. Unity,
   Unreal, Ren'Py, RPG Maker, and GameMaker are study targets:
   clean-room spec sources, never build targets.
3. **Animation** — 2D stills/CG, frame-by-frame sprites and pixel
   art, 2D puppet rigs (Inochi2D), 3D skeletal rigs with morph
   targets, cel loops, composites, parallax plates, kinetic UI.
   Live2D Cubism is studied and read; production builds in Inochi2D.
   Video is reference only, never shipped.
4. **Genre** — each genre resolves to a production kit (node/story,
   card, grid, tick sim, rhythm) or to a named exception: a
   locked-timestep craft title, or pipeline-excluded.

## Build / test / run

No build, test, or run entry point is present in the evidence — this
is a documentation/pipeline repo, not a code package. Do not invent
commands for it.

## Conventions

- Walk the axes in order; a project is the path it took through the
  trees.
- The determinism gate comes before buildability: is a full
  playthrough replay-hashable? If not, the project is a
  locked-timestep craft title (exception, not a kit).
- A combination with no implementing Torogao layer records a
  TOROGAO-MODEL-GAP — named, tracked, blocking — never a silent pass.
- Study-target engines are spec sources only, never build targets
  and never linked (production is rewritten in Rust).

## Agent memory and skills

- Durable agent notes belong under `.agents/memory/` if that
  directory is introduced; check there before re-deriving facts.
- Repo-local skills, if added, live in the conventional skills slots
  (`.agents/skills/` for generic agents, `.claude/skills/` for
  Claude Code); none are present in the current tree.
