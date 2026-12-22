# Cat198x — org container

> Read [`PRINCIPLES.md`](.github/PRINCIPLES.md) first. [`MANIFESTO.md`](.github/MANIFESTO.md) is why the project exists.

This folder is the org container for the **`cat198x` GitHub organisation**. It is not a Git repo; each child folder is an independent repo with its own remote. Commit inside the repo that owns the file.

Cat198x is the binary-asset cataloguing sibling in the 198x family: inventory,
DAT verification, deduplication, and safe reorganisation for software/media asset
collections. See the 198x family's shared project context (private; not part of this repository) and the
binding decision, the 198x family's decision *Cat198x is an active fifth sibling — the asset-cataloguing tool, rescued from Romshelf* (private; not part of this repository).

## Repos in this org

| Folder | GitHub repo | Role |
|--------|-------------|------|
| `cat198x/` | `cat198x/cat198x` | **Flagship** Rust cataloguing tool. |
| [`.github/`](.github/) | `cat198x/.github` | Org profile (`profile/README.md`) and shared community-health files. |
| [`docs/`](docs/) | `cat198x/docs` | Documentation — verification model, DAT handling, library-layout conventions. |
| [`cat198x.github.io/`](cat198x.github.io/) | `cat198x/cat198x.github.io` | Public site (Astro, GitHub Pages via Actions). House style mirrors the family sites. |

## Working here

- **Commit in the right subfolder.** Each repo is independent; `git status` from
  the container shows nothing (it isn't a repo).
- **Parked since 9 December 2026.** No new feature work is planned, and new family work must not depend on Cat198x until an evaluation settles whether it stays in the family. It is still the tool for the asset library.
- **The flagship exists.** Evolve `cat198x/`; do not green-field a second cataloguer. Historical rescue/rebrand context lives in the decision record.
- **Cross-project decisions** live in the 198x family's decisions (private; not part of this repository);
  Cat198x-only decisions live in `cat198x/decisions/`.
- **It manages the binary side** — the 198x family's asset library
  (private); the prose reference layer (the project's private reference library, which is never cited by path; cite the published source by name (title, publisher or author, year, page or section)) is a separate concern.
