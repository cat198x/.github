## What & why

<!-- What does this change, and why? Link any issue it closes (e.g. "Closes #12"). -->

## Type

- [ ] Bug fix (wrong verification / data loss / crash / incorrect behaviour)
- [ ] New DAT format, hash, or archive type
- [ ] Cataloguing / dedup / reorganisation feature
- [ ] Docs / tooling
- [ ] Other

## Checklist

- [ ] `cargo fmt --check` clean
- [ ] `cargo clippy --workspace --all-targets -- -D warnings` clean
- [ ] `cargo test` passes
- [ ] Tests added/updated — verification/matching pinned with a known DAT + bytes
- [ ] Destructive operations have a dry-run path and report changes before applying
- [ ] Docs updated (if behaviour changed)
