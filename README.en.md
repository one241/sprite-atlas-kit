# Sprite Atlas Kit

Generate a **game-ready sprite atlas** with an image model: one character reference in, nine animations — 57 frames on an 8×9 grid — out.

A reusable prompt kit: atlas specification, canonical base-character prompt, one prompt per animation row, alignment guides, and a generation job manifest.

[中文](README.md) · [MIT](LICENSE)

![license](https://img.shields.io/badge/license-MIT-2ea44f)
![atlas](https://img.shields.io/badge/atlas-8%C3%979%20%C2%B7%20192%C3%97208-1f6feb)
![type](https://img.shields.io/badge/type-prompt%20kit-8957e5)

---

## What it solves

Character animation via an image model usually fails in three ways at once: **frames stop looking like the same character**, **nobody can specify the frame count**, and **the output cannot be sliced directly**.

This kit treats them separately:

- **Same character** — produce a canonical base first; every later row uses it as the identity anchor, and the prompt carries an explicit identity lock that forbids redesigning the character.
- **Explicit frame counts** — the atlas is data (`spec/atlas.json`). Frame counts, grid slots and safe margins are fixed there; the prompt only recites the spec.
- **Slices directly** — every run is accompanied by a layout guide that fixes frame count, slot spacing, centering and padding, so the output is a strip of equal cells and the slicer does not have to guess.

## Atlas specification

| Item | Value |
| --- | --- |
| Grid | 8 columns × 9 rows |
| Cell | 192 × 208 px |
| Sheet | 1536 × 1872 px |
| Animations | 9 states, 57 frames total |
| Chroma key | `#00FFFF` (cyan, for background removal) |

| Row | State | Frames | Purpose |
| --- | --- | --- | --- |
| 0 | `idle` | 6 | breathing / blinking loop |
| 1 | `running-right` | 8 | rightward locomotion loop |
| 2 | `running-left` | 8 | leftward locomotion loop |
| 3 | `waving` | 4 | greeting gesture with return |
| 4 | `jumping` | 5 | anticipation, lift, peak, descent, settle |
| 5 | `failed` | 8 | sad / failed / deflated reaction |
| 6 | `waiting` | 6 | patient waiting loop with small motion |
| 7 | `running` | 6 | working / in-progress loop |
| 8 | `review` | 6 | focused inspecting or review loop |

[`spec/atlas.json`](spec/atlas.json) is the single definition. Resize the atlas there and regenerate as needed.

## Workflow

```text
① base character    one clean canonical sprite — the identity anchor for every row
     │
② row strips        one horizontal sprite strip per state, constrained by its layout guide
     │
③ compose / key     assemble on the 8×9 grid, key out cyan, export transparent PNG + metadata
```

`spec/jobs.json` expresses this as 10 jobs (1 base + 9 rows) with `depends_on` and parallelisation hints, ready to feed to a host that batches image generation.

## Prompt structure

Every row prompt follows the same four parts — this is what keeps quality stable:

1. **Identity lock** — change pose only, never the character: head shape, ears, face, markings, palette, outline weight, body proportions and props must match the base. Prefer a subtler animation over any mutation of identity.
2. **Style contract** — pixel-art-adjacent, low-resolution mascot: thick 1–2 px stepped dark outline, limited palette, flat cel shading with at most one highlight and one shadow step; with an explicit list of things to avoid (polished illustration, painterly rendering, anime key art, 3D render, vector-icon polish, soft gradients, realistic fur).
3. **Frame count and layout** — exact frame count, single row left to right, equal cells, centered, safe padding.
4. **Output constraints** — sprite strip only; no text, rulers, guides or annotation boxes.

## Layout

```text
spec/
├── atlas.json          grid, frame counts, state table, palette, reference list
└── jobs.json           generation DAG: base → 9 rows
prompts/
├── base-pet.md         canonical base-character prompt
└── rows/
    ├── idle.md  running-right.md  running-left.md  waving.md  jumping.md
    └── failed.md  waiting.md  running.md  review.md
references/
├── reference-01.png    character reference (source of identity)
└── layout-guides/      9 alignment guides: frames / slots / centering / safe padding
```

## Usage

1. **Read the spec** — confirm grid, frame counts and palette in `spec/atlas.json`.
2. **Generate the base** — `prompts/base-pet.md` with `references/reference-01.png`. If the base is wrong, all nine rows are wasted.
3. **One row at a time** — each run carries the base, the character reference, that row's layout guide and `prompts/rows/<state>.md`. Never ask for nine rows in one go.
4. **Compose and key** — assemble on the 192×208 grid, key out cyan, export transparent PNGs.

To swap characters, edit `prompts/base-pet.md` plus `pet_notes` / `style_notes` in `spec/atlas.json`; the row prompts stay as they are.

## Lessons learned

- **The base sets the ceiling.** Anything vague in the base (ear shape, eye highlight, tail) gets amplified nine times.
- **One row per run.** Asking for several states at once blurs row count, frame count and character detail together.
- **Show the guide, never copy it.** The guide fixes frame count and spacing; the prompt must state that guide lines must not appear in the output.
- **Smaller motion wins.** Large motion is the most common trigger for the model redesigning the character.

## Known limitations

- The example character is a pet / mascot (Codex desktop pet format). Humanoid or prop sprites need a new `pet_notes` and style contract; the flow is unchanged.
- Prompts are in English because image models hold English style contracts more consistently; the Chinese README only explains them.
- Image models only approximate exact counts like "8 frames"; frame count and alignment still need a human or script pass.
- Composition and background removal need your own tooling — this repository ships the spec and prompts, not a runtime.

## Contributing

New character templates, spec variants for other grid sizes, and compose/key scripts are welcome. Before submitting, make sure there are no personal paths, account identifiers or client assets.

## License

[MIT](LICENSE)
