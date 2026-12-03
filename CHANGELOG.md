# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project has not yet made a tagged/versioned release — everything below
lives under `[Unreleased]` against the `0.1.0` version in `pyproject.toml`.

## [Unreleased]

### Added

- A `Development Status :: 3 - Alpha` classifier in `pyproject.toml`, plus a
  matching "status: alpha" README badge.
- CodeQL code scanning, via GitHub's default setup (a repo setting, not a
  workflow file), covering the Python code and the Actions workflows, plus
  a README badge. `ci.yml` now limits its token to `contents: read`.
- Ruff and mypy CI jobs, with README badges. Ruff runs its default rule set
  plus import sorting. mypy checks `pylair/` with default settings. A new
  `lint` extra (`pip install -e ".[lint,mcp]"`) installs pinned `ruff`/`mypy`
  and the pandas/scipy stubs. The existing code was cleaned up to pass both:
  sorted imports, removed unused imports and stray semicolons, `is None` in
  `cli.py`, and explicit type annotations in `api.build_dome`. Geometry is
  unchanged.
- Truncation from an axis's maximum end, and bands: `--truncation-z-max`/
  `--truncation-x-max`/`--truncation-y-max` (MCP/API: `truncation_z_max`/
  `truncation_x_max`/`truncation_y_max`) trim a fraction off that axis's top
  end, keeping the portion below. Combined with the existing min-end cut on
  the same axis (`-t`/`-x`/`-y`), the dome keeps only the band between the
  two planes. Both fractions of a band are measured against that axis's
  extent before either cut, and a band whose two cuts meet or cross is
  rejected. Existing min-end flags and defaults are unchanged.
- `Tetrahedron` as a third base-polyhedron option (`-p tetrahedron` /
  `polyhedron="tetrahedron"`), alongside the existing `icosahedron` and
  `octahedron`. Verified against Euler's formula and derived golden-value
  vertex/edge/face-count formulas for Class I/II/III subdivision, and
  against the textbook regular-tetrahedron dihedral angle (`arccos(1/3)`,
  ~70.53°).
- `pylair/assembly.py`: a per-instance assembly manifest (`H#`/`S#`/`P#`
  labels, real hub/strut/panel adjacency) and a per-instance pyFit job spec
  built from real cutting templates, so a nesting result can be traced back
  to a specific dome hub/panel rather than just "some copy of shape type X".
  Exposed via three new MCP tools (`get_assembly_manifest`,
  `export_assembly_job_spec`, `render_assembly_schematic`) and matching CLI
  flags (`--assembly-manifest`, `--pyfit-job-spec`, `--sheet-width`/
  `--sheet-height`, `--assembly-schematic`,
  `--schematic-strut-labels`/`--schematic-panel-labels`).
- OpenClaw skill (`SKILL.md` + `openclaw.config.snippet.jsonc`) so an
  [OpenClaw](https://openclaw.ai/) agent can drive the `pylair` CLI directly,
  since OpenClaw has no MCP client of its own.
- GitHub Actions CI pipeline (`cli-smoke` job plus a Python 3.10-3.13 test
  matrix).
- `AGENTS.md`, an agent-facing guide to the repo layout, test conventions,
  and geometry-pipeline caveats.
- `graphify-out/` knowledge-graph outputs (`GRAPH_REPORT.md`, `graph.json`,
  `graph.html`) generated via `/graphify`.
- CLI/Python/license badges on the README.
- MCP server interface (`pylair-mcp`): `design_dome`, `preview_dome`,
  `get_bill_of_materials`, and `export_dome` tools, all built on the same
  `pylair/api.py` engine as the CLI.
- Face-level bill of materials and panel cutting templates.
- `trimesh`/`ezdxf`-based oracle tests (the `verify` extra) that cross-check
  geometry independent of pyLair's own math.
- Class III (Skew/chiral) subdivision via `-c 3`/`-n`.
- Class II (Triacon) subdivision via `-c`/`--class`.
- `-P`/`--preview`: a quick 3D wireframe preview image.
- `-s`/`--stl` and `-O`/`--obj` mesh export.
- `-e`/`--elongation` for independent per-axis stretch/squash.
- `-H`/`--hub-templates`: DXF cutting templates per unique hub shape.
- Total strut length/cost rollup in the bill of materials.
- Full `pytest` test suite.
- A blog post series (`blog-posts/introducing-pylair.md`) walking through the
  project and each major feature as it shipped.

### Changed

- Dropped Python 3.9 support: `requires-python` is now `>=3.10`, and 3.9 is
  removed from the CI test matrix. Python 3.9 reached end-of-life in October
  2025, GitHub's current `ubuntu-latest` runner image (Ubuntu 26.04) no longer
  provides it, and the `mcp` extra never supported it.
- Renamed the project from pyDome to pyLair.
- Relicensed from GPL-3.0-or-later to MIT.
- Restructured the codebase into a proper `pydome/`-then-`pylair/` package.
- Split the original README into `README.md` (usage/caveats) and
  `METHOD.md` (the geometric method itself).
- Moved `METHOD.md` into `blog-posts/METHOD.md` alongside the blog post, and
  fixed the image links inside it that broke from the move.
- Generalized elongation and truncation from the Z axis to all three axes,
  including face-aware truncation on X/Y/Z.
- Made vertex/chord/face indexing consistently 0-indexed throughout.
- Replaced an O(n^2) duplicate-vertex scan with a KD-tree.
- Replaced deprecated `np.matrix` usage with plain `ndarray`.
- Reworked chord-length clustering for the BOM instead of naive per-value
  rounding, and restored `--bom-rounding` as a tunable merge granularity.
- Pinned `mcp<2.0` after `mcp` 2.0.0 removed `mcp.server.fastmcp`, which
  broke CI.

### Fixed

- Fail loudly on a degenerate horizontal chord at the truncation cutoff
  instead of producing silently wrong geometry.
- Validate frequency/radius CLI arguments and narrow bare `except` clauses.
- Strut the diagonal seam left over from corner-clipped quad panels.
- Strut a truncated dome's own base ring: a clipped boundary triangle's
  cut-plane edge was never reported back as a chord, so every truncated
  dome's base ring was missing its closing struts entirely (invisible in
  the vertex/edge/face counts, since no new vertices were involved --
  only a real, previously-uncounted strut per boundary triangle).
- Normalized the assembly manifest to native `float`/`list` values
  throughout (angles, panel area, strut-group/panel-group lengths, and
  `edge_lengths`) instead of raw `numpy.float64`/`tuple` -- `json.dumps()`
  happened to accept the old values too, but only because `numpy.float64`
  is coincidentally a `float` subclass.
- Stale MCP tool docstrings for panel data and truncation-artifact flags.
- Two stale README claims about panel data and the flat-chord error.
- Stale `METHOD.md` links in `AGENTS.md` and `README.md` still pointing at
  the pre-move root path instead of `blog-posts/METHOD.md`.
- Removed a stale, self-contradictory "Next Steps" bullet in
  `blog-posts/introducing-pylair.md` about the diagonal-seam strut (it was
  marked "Done." inline via strikethrough rather than being taken out once
  the feature shipped, which `/graphify` flagged as an AMBIGUOUS edge).
- Removed the top-level `images/` directory: all 10 files were
  byte-identical duplicates of files already in `blog-posts/` (which needs
  its own local copies for `blog-posts/METHOD.md`'s relative image links).
  README's hero image now points at `blog-posts/edited_truncated.png`
  instead of the removed `images/edited_truncated.png`.
- Ported the original Python 2-era code to Python 3 and fixed a broken `-h`
  flag.

[Unreleased]: https://github.com/badass-data-science/pyLair-agentic-geodesics
