<!-- Buildflow (rebrand/apply.py) -->
# Buildflow

This repository is **Buildflow**, a fork of Craft Anything. Read `docs/UPSTREAM.md` first. In short:

- Never hand-edit a file that came from upstream to change branding, ids, colours or links: add the
  change to `rebrand/apply.py` and run it, so it survives the next upstream merge.
- Buildflow's own files are `rebrand/`, `brand/`, `docs/UPSTREAM.md`, `crates/ui-egui/src/flow_theme.rs`,
  `README.md` and `.github/workflows/`.
- Upstream's roadmap, claiming and branch rules below describe how *they* work; they don't bind work
  on this fork. Their engineering rules (never crash, layers, tools, tests) still apply.
- Crate, binary and environment-variable names stay `craft-anything*` / `CRAFT_ANYTHING_*`.

@AGENTS.md
