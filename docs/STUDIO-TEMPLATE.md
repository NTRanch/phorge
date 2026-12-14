# The studio template — Phorge from decision to production (D-1261)

**Status: DRAFT for the Owner's gate. Nothing here is built.**
Written 2026-11-10. Gate numbers are proposals. A plan may propose
gates; it never declares a keeper. Any new server named here is a
design note only.

**In one line.** Phorge today tells you *what* a game is (its path
through the axes). The studio template is the other half: the
*same production line for every title*, where a neural model may
sketch, only frozen and hashed data is ever the record, and every
"this looks good" claim has a measurement and an Owner verdict
behind it.

**Sibling plans (cited, not repeated).**
fathom `docs/CAPABILITY-PLAN.md` — extraction, §5 viability, §6
the motion-study instrument. lumen `docs/CROSS-MEDIUM-PLAN.md` —
§2.4 freeze points per medium, §2.5 ardor. torogao
`docs/render3d/m2/M2-GATE-PLAN.md` and
`docs/render3d/NTRANCH-STYLE-EFFECTS-PLAN.md` — renderer gates and
the adult-lane style and effects plan.

---

## 1. Phorge as it stands

Read: this repository at `a12e4b0` (4 commits; `README.md`,
`docs/PIPELINE.md`, `docs/DECISION-TREES.md`,
`docs/SLATE-SCORING.md`, `LICENSE`; 51,382 bytes in all).

| What exists | What does not |
|---|---|
| Eleven axes: four that describe a project (language stack, engine, animation, genre), seven that decide (scope, reuse, load, dual-target cost, determinism class, time-to-playable, synergy) | Any code, schema, or machine-readable form of a path. A "path" is prose |
| A selection method and a worked slate (14 titles scored) | A check that a scored row is true: the word *assumed* appears twelve times in the slate table in the document itself |
| The doctrine in one sentence (Axis 3): neural proposes, motion freezes to rig / curve data, video is reference only | The stages, freeze points, artifacts and gates that make the sentence operational |
| The rule that every combination names its Torogao layer or records a TOROGAO-MODEL-GAP | A register of those gaps, and a link from a path to a Torogao template |
| Production kits named by genre (node / story, card, grid, tick sim, rhythm) | The kits' contents, and any asset or UI/UX kit |
| The quality bar by reference (D-196) | A gate that measures against it |

So Phorge is a sound decision document and no pipeline yet. The
template below is additive: it changes none of the eleven axes.

---

## 2. The template — ten stages, the same for every title

A **freeze point** (marked ❄) is where a proposal becomes a data
file with a SHA-256, produced twice and compared. After it,
nothing neural touches that artifact.

| # | Stage | What happens | Neural? | Artifact of record | Gate | Owner of the stage |
|---|---|---|---|---|---|---|
| T0 | **Path** | walk the eleven axes | no | ❄ `phorge-path` record: the eleven values, each with its evidence or the word *assumed* | every axis filled; gates-before-scores applied; a Torogao layer named or a gap recorded | Phorge |
| T1 | **Request** | say what is to be made and what "done" means | no | request record | a request that cannot be checked stops for clarification | fathom (its C1) |
| T2 | **Study** | measure references and originals into specs and lesson records | measurement models may assist; output is quarantined until cross-checked | motion records, system specs, lesson records with `origin_lane` + `content_label` + `evidence` | cross-checked or labelled measured-once; nothing copied | fathom |
| T3 | **Canon and safety** | create the project, characters, rules, safety surfaces | no | ardor project state | canon check and safety audit pass; safety surfaces are never progression-gated | ardor |
| T4 | **Propose** | draft images, motion, textures, lines, effects parameters | **yes — this is where it earns quality** | proposals, never shipped, kept with provenance receipts | identity lock (canon gate) on every character image | lumen, torori |
| T5 | **Freeze** | fit, retarget, quantize, accept | no | ❄ rig, curves, channel tracks, atlases, palettes, cue tables, parameter files | hash-stable twice; schema fail-closed; contract validators accept | lumen |
| T6 | **Assemble** | instantiate the genre kit and the UI/UX kit; bind assets | no | ❄ project tree + pack | builds on the pinned toolchain; pack validates | torogao |
| T7 | **Evaluate** | replay, render, measure | no | replay hashes; rendered frames; motion records *of the output* | determinism class of the path (Axis 9) met; bar gate shape (§5) | torogao, fathom |
| T8 | **Verdict** | prepare expected-vs-seen for the Owner's eye and ear | no | verdict pack | prepared, never self-passed | the Owner |
| T9 | **Release-ready** | dual-target builds, artifact verification, channel preflight | no | signed-off artifact list + the Owner-gated remainder | every artifact verified at artifact level; nothing published without the Owner | slipway, ardor |

Video is reference only at every stage: it enters at T2 as
measurements and goes no further.

### 2.1 The same line, per animation type (Axis 3)

| Phorge animation type | T4 proposes | T5 freezes to | T7 measures with | State today |
|---|---|---|---|---|
| 2D stills / CG | image drafts | accepted image + identity receipt; plate manifest | identity gate; expected-vs-seen | generation broker exists (engine stopped at last probe); no bar gate — **unverified** |
| Frame sprites / pixel art | palette and frame drafts | palette, sheet, tag timing table | twin-run byte-identical sheets | sprite tools exist in lumen; 3D → sprite emitter not built |
| 2D puppet rig | pose and in-between candidates | rig model + parameter curves | lumen evaluator conformance; instrument timing chart vs bar | evaluator gated; bar comparison **unverified** |
| 3D skeletal + morph | motion proposals; texture drafts | clip + channels + atlases on the cast contract | renderer cast gates; replay hash; bar instruments | six-character cast gates exist renderer-side; bar comparison **unverified** |
| Cel loops | line and fill drafts | shading parameters on a 3D pose of record | twin-run identical frames | **no gate shape yet** |
| GIF / composite / parallax | plate drafts | layer manifest with per-layer hashes | bit-exact recomposition | not built |
| Kinetic text / UI motion | none | motion tokens (durations, curves) in the UI kit | token conformance; reduced-motion parity | kinetic-ui lane exists as a skill; no kit in a repo |
| Video-derived | — | nothing ships; the video becomes a motion record at T2 | — | instrument designed, not built (fathom §6) |
| Audio (all types) | line reads, effects drafts | audio files + cue table + metrics | file metrics; event-to-frame error; silent QC | voice engine route unruled; SFX lane available |

---

## 3. What the template carries

### 3.1 Asset kit

| Item | Source of record | State |
|---|---|---|
| Character contract (skeleton names and order, morph target names, attribute set) | the cast GLBs the renderer gates today: 54 joints, 59 nodes | exists as practice; not written as a contract (lumen X2) |
| Identity and parameter records | lumen canon and factory records | exist |
| Atlas spec | torogao `docs/PLATE-SPEC.md` | exists |
| Clip, skeleton-def and channel formats | `torogao-motion-clip` | exists |
| Collision proxy sets | to be measured from the GLBs | not built |
| Sound catalogue and cue tables | torori (catalogue empty at last probe) | lane exists; content does not |
| Bar reference index | `~/.local/share/pax/animation-bar-20261110/` | on disk; analysis material only, never in a kit |

### 3.2 UI/UX kit

One kit every title starts from, so no project re-decides these:

- **Safety surfaces, always reachable**: stop / safeword,
  accessibility, aftercare, purge of local data. Never behind
  progression (ardor's own rule). Seizure-risk holds on any
  flashing or strobing presentation.
- **Shell screens**: title, settings, save / load, gallery or
  log, credits with provenance, content notice.
- **Dialogue and choice surfaces** with kinetic text as tokens,
  and a reduced-motion mode that is a first-class path, not a
  fallback.
- **Input model**: touch-first and pointer / keyboard parity,
  because every title ships on Linux and Android (Axis 8).
- **Session and replay surface**: seed display, replay export —
  the visible face of the determinism class.
- **Audio surface**: per-bus volume, mute-all, captions for
  voiced lines.
- **Text**: estate-original English only.

State: none of this exists as a reusable kit in a repository that
was read tonight. Whether `game_templates` and `page-templates`
on the account already hold parts of it is established in the
per-repo plans, not assumed here.

### 3.3 Genre kits

Phorge names five (node / story, card, grid, tick sim, rhythm).
The template's requirement on each: a D0 systems crate with
replay hash, RON data tables with refusing loaders, and bindings
to the UI/UX kit. Which exist is a per-repo finding.

---

## 4. Tooling to build, and additions to the servers the estate has

### 4.1 New tooling (all library-or-command first; no new server)

| Tool | Does | Home | Sessions (estimate) |
|---|---|---|---|
| `phorge-path` schema + validator | makes T0 a checked record; refuses an unfilled axis; lists *assumed* cells | this repo | 1–2 |
| TOROGAO-MODEL-GAP register | one file, one row per gap, linked from paths | this repo | 1 |
| Path → template binding | a path names the Torogao template it instantiates | torogao (its `list-templates` / `instantiate-template` tools exist) | 1–2 |
| Freeze library | hash-stable-twice or refused | lumen (its G1) | 1 |
| Hand-off harness | checks every stage boundary by hash and schema | lumen (its X5) | 1–2 |
| Motion-study instrument | measures bar and output alike | fathom (its family S, 14 modules) | 14+ |
| Lesson-record store | where T2 output lands, labelled from birth | NTRanch lane for NSFW records; fathom ledger for SFW | 1–2 |
| Verdict-pack assembler | expected-vs-seen, crops, FAIL exemplar, measurements | torogao | 1–2 |
| UI/UX kit | §3.2 | torogao layer or `game_templates` (per-repo finding) | 4–6 |

### 4.2 Additions per server

| Server | Has (tool names seen this session) | The template needs added |
|---|---|---|
| fathom | 185 tools live; census and extract for Unity, Ren'Py, RPG Maker, Unreal, GameMaker, Godot (inspect), KiriKiri, Cubism | request record, cross-check runner, the instrument, and the missing rungs priced in its §5.2 (Unity Mono logic first: 128 of 487 original entries) |
| lumen | canon gates, generation broker, sprite and VRM tools | character and action contracts, freeze library, hand-off harness, the emitters, ardor hand-offs (its X1–X8, G1, M3–M6) |
| torogao | 57 tools: templates, rig, expression, viseme, video, effects, session, rating check | path → template binding; gap register hook; motion-record reader for T7; verdict-pack assembler |
| torori | `dsp_sfx` and `route_c_comp` lanes available; `qwen_tts` unconfigured; catalogue empty | a ruled voice route; cue-table output; intake of the instrument's audio-timing track |
| ardor | project, canon, safety, playtest, hand-off, asset registration | a `phorge-path` on the project record; hash and lane label on registered assets (to be confirmed by a probe) |
| slipway | build, sign, verify, release-check, device tools | nothing new named; it is T9's runner. Signing and release stay Owner-gated |
| bloch | lessons, memory, roadmap | lesson records as labelled cards (SFW side only) |
| theodolite, periscope, rustgraph | diagnostics and navigation | nothing new |
| phlow | workspace untrusted, no checks at last probe | named checks for T5 and T7, or it holds no seat |
| eigenstyle | writing-style profile | script register checks for T4 text; it is not an audio tool |
| neemu | 2 tools (list, export) | not evaluated here — per-repo plan |

### 4.3 A new server? Design note only

**Recommendation: no new server now.** Start with a `phorge`
skill that walks an agent through T0–T9 and names the tool at
each stage. A server is justified only on evidence, and the
evidence would be: three or more titles taken through T0–T6 by
the skill, with the same hand-written glue appearing each time.

If that evidence arrives, the smallest useful shape is three
read-mostly tools — `path_validate` (T0), `stage_status` (which
stages of a project have artifacts and passing gates, by hash),
`gap_list` (the TOROGAO-MODEL-GAP register). It would hold no
assets, run no generation, and write nothing but the path record.
This is a proposal for the Owner, not a build.

---

## 5. Quality claims

The target is the bar library — all seven families — for style,
aesthetic and effects, with the flagship two-body set as the
universal stress test. A claim that a title "meets the bar" has
one shape: the bar family named by directory; measurements from
one instrument on the reference and on the output; expected-vs-
seen at viewing size beside an honest FAIL exemplar; the Owner's
verdict.

Today that shape cannot be run for any animation type: the
instrument is designed and not built, and the interim sketch
measures a loop period and a camera class only (fathom §5.1).
**No estate title is claimed to be at the bar by this document.
Average is reported as not reached; a stage with no gate shape
(cel; finish — shading, line, post) is unverified, not assumed.**

---

## 6. Modules

One agent session each unless marked.

- **P1 — `phorge-path` schema and validator.** Gates: the 14
  slate rows encode; every *assumed* cell is listed by the tool;
  a row with a missing axis is refused.
- **P2 — Gap register.** Gates: every slate row names a layer or
  a gap; a combination with neither is refused.
- **P3 — Template skill.** The T0–T9 walk as a skill. Gates: one
  dry run on a shipped title (Hands-On) reproduces its known
  artifacts at each stage or lists what is missing.
- **P4 — Slate re-score with evidence.** Replace each *assumed*
  with a citation or leave it and say so. Needs the per-repo
  plans.
- **P5 — UI/UX kit specification** (§3.2) as a checklist with a
  conformance test per item. Builds nothing.
- **P6 — UI/UX kit build** (4–6 sessions). Needs P5 and a ruling
  on its home.
- **P7 — Asset kit contracts.** Points at lumen X2 / X4; this
  module is the Phorge-side statement and its validator hook.
- **P8 — Genre kit census.** Which of the five kits exist as
  crates, with replay hashes. Needs the per-repo plans.
- **P9 — One title end to end.** The smallest slate title through
  T0–T9 with every artifact hashed. Needs P1–P3.
- **P10 — Server evidence review.** After three P9-class runs:
  does §4.3's evidence exist? Ends in a note for the Owner.

**Pick-up order.** Unblocked: P1, P2, P5. Then P3. P4 and P8 wait
on the per-repo plans; P6 on a ruling; P9 on P1–P3; P10 last.
**First three:** P1 (everything else hangs off a checkable path),
P2 (it turns the README's central rule into something a tool can
enforce), P5 (the UI/UX friction the template exists to remove is
unowned until it is written down).

## 7. Decisions taken, and questions

Taken under the standing rulings (itemized for review):

1. No new server proposed; skill first.
2. The template adds stages and changes no axis.
3. The motion-study instrument lives in fathom (placement gate
   passed); Phorge depends on its records only.
4. Lane stays a label on every record, as Phorge already rules.

For the Owner:

- **Home of the UI/UX kit** — answered by §8: `game_templates`.
- **Voice route** — the same open question as in the lumen plan.
- **Finish** (shading, line, post) has no instrument. By eye
  only, or is a measured comparison wanted?

## 8. Findings from the per-repo plans (added the same night)

Each of the 39 public repositories on the account now has a plan
on a local `pax/` branch (`docs/PHORGE-PLAN.md`; this repository's
is this document; torogao's is a pointer to its existing plans).
Four findings change this template:

1. **The UI/UX kit has a home already.** `game_templates` holds
   the shell (menu, pause, settings, save / load, age gate) in six
   engine flavours on one shared contract. §3.2 becomes a diff
   against that contract (its plan, G1–G3), not a greenfield build,
   and the first question in §7 is answered: `game_templates`.
2. **Engine axis — ruled (D-1263).** See §9.
3. **The jam programme's quality-bar numbers have a source
   (D-1264):** `~/.local/share/ntranch/assets/animation-laplace-parity-20261027/PARITY.md` (sha256 `a37645bd…e532e7`).
   The fifteen jam plans now cite it; what remains is checking each
   chapter's numbers against it and widening the chapter to the
   whole library.
4. **Fourteen of fifteen jam entries are at 1.0.0 as single web
   files** — outside the dual-target law as written. Whether
   demonstrators are exempt is not stated anywhere read.

## 9. Engine axis: target profiles (Owner ruling D-1263)

*In one line:* the estate authors and builds in one place and can
emit a project shaped for any engine.

- **Authoring and build home:** Torogao + Lumen. Torogao stays the
  singular build engine of record.
- **Target profiles:** Unity, Unreal, Ren'Py, RPG Maker and Godot.
  The estate builds *as if for* any of them, emitted from inside
  Torogao / Lumen. They are not second build engines.
- **Export contract**, three parts per profile: the **project
  shell** (`game_templates` holds one per profile), the **asset
  formats** the profile ingests, and the **runtime shims** that
  carry estate systems (settings, saves, safety surfaces,
  deterministic core) into it.
- The four jam entries naming Unity or Unreal are correct as target
  intent.

Effect on this template: stage T6 (assemble) gains a second output
beside the Torogao build — an *emit to profile* step, gated by the
export contract. New modules:

- **P11 — Export contract, written.** Per profile: shell, asset
  formats, shims; what is proven and what is not. Gate: every cell
  cites a file or says unproven.
- **P12 — One profile end to end.** Emit one small title to the
  Godot profile (its shell is the only one graded runnable) and
  open it headless. Needs P11.
- **P13 — Phorge's own Axis 2 text.** `README.md`, `docs/PIPELINE.md`
  and `docs/DECISION-TREES.md` still say "study targets, never build
  targets". They need rewording to the ruling; not done in this
  document's commits — a named follow-on for the Phorge gate.

Module count is now 13. P11 is unblocked today.
