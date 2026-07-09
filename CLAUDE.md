# Cat198x — org container

This folder is the local mirror of the **`cat198x` GitHub org**. It is a
*container*, not a git repo: each subfolder is its own independent repo with its
own history and remote (the same pattern as `Code198x/` and `Asm198x/`). The
umbrella `198x/` repo gitignores this folder; commit inside the specific
subfolder, never here.

Cat198x is the fifth sibling of the 198x family — the binary-asset cataloguing
tool (inventory, DAT verification, deduplication, reorganisation) — peer to
Code198x, Emu198x, Asm198x, and Forge198x. A rescue and rebrand of Romshelf. See
the umbrella context at [`../CLAUDE.md`](../CLAUDE.md) and the binding decision at
[`../decisions/cat198x-asset-tooling.md`](../decisions/cat198x-asset-tooling.md).

## Repos in this org

| Folder | GitHub repo | Role |
|--------|-------------|------|
| `cat198x/` | `cat198x/cat198x` | **Flagship** (Rust). The cataloguing tool. Romshelf migrated in and rebranded 2026-06-01 — ~15.5k LoC, builds clean. |
| [`.github/`](.github/) | `cat198x/.github` | Org profile (`profile/README.md`) and shared community-health files. |
| [`docs/`](docs/) | `cat198x/docs` | Documentation — verification model, DAT handling, library-layout conventions. |

## Working here

- **Commit in the right subfolder.** Each repo is independent; `git status` from
  the container shows nothing (it isn't a repo).
- **The flagship is a rescue, not a rewrite** — see the decision record. It
  landed as rebrand-and-evolve (~15.5k LoC Rust): Romshelf renamed, deps
  refreshed, 198x skeleton + CI adopted. Don't green-field a new cataloguer.
- **Cross-project decisions** live in the umbrella [`../decisions/`](../decisions/);
  Cat198x-only decisions live in `cat198x/decisions/`.
- **It manages the binary side** — the umbrella [`../assets/`](../assets/)
  library; `../reference/` (prose) is a separate concern.
