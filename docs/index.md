# Ycrystal

![Ycrystal logo: a Y-shaped molecule next to the word crystal](assets/logo_horizontal.png){ width="480" }

[![Three views of the same SrTiO₃ unit cell. The original is on the left, a metallic render with a TiO₆ outline is in the middle, and a render with metallic Sr, glass Ti, and translucent blue TiO₆ faces is on the right.](assets/perovskite-comparison.webp)](assets/perovskite-comparison.webp)

All three Ycrystal renders share the same camera and show equivalent atoms on the
cell boundary. The left panel shows the default view. The middle panel uses
metallic finishes and side lighting, hides Sr–O bonds, and outlines the TiO₆ octahedron.
The right panel uses glass for Ti and fills the octahedron with translucent blue
faces. [Regenerate the default view](development/documentation.md#visual-assets).

Ycrystal prepares reproducible crystal-structure figures and renders them with
[POV-Ray](https://www.povray.org/), on Linux, macOS, and Windows. There are two ways in,
sharing one scene model and one renderer:

- **One figure, designed by eye: the desktop application.** Frame a structure and
  design its look in a live view (PySide6 and VTK); the rendered scene keeps the same
  orthographic camera and displayed atoms. *First steps:*
  [install](guide/install.md), then follow
  [Your first crystal figure](guide/first-figure.md).
- **Many figures, from a script: the command line.** Render without a window: apply a
  saved style to other structures, fix the view and scale, and render whole series
  from one JSON manifest. *First steps:* [install](guide/install.md), then
  [render without a window](guide/examples.md#render-without-a-window) and
  [render a series from a manifest](guide/examples.md#render-a-series-from-a-manifest).

**Why Ycrystal, if you already use VESTA?** For figures you must reproduce or make in
bulk: a [style](guide/examples.md#apply-a-style-from-the-command-line) saved once is
applied unchanged to other structures, whole
[series render from a script](guide/examples.md#render-a-series-from-a-manifest)
without a display, and each figure can be saved as a
[snapshot](guide/reproducibility.md) that renders it again later.

**Early development.** You can open POSCAR/CONTCAR, CIF, and Quantum ESPRESSO
inputs ([any `ibrav`](guide/qe-lattices.md)), save self-contained `.ycrystal` projects,
navigate, select and hide
individual displayed atoms, export scenes, and render PNG, PDF, or JPEG figures. Supercell repetitions,
periodic bonds, cell-edge modes, and view-direction controls
are available, as are an output frame, a POV-Ray preview, cancellable renders, and
galleries of 30 materials and 12 environments with POV-Ray thumbnails, per-element and
per-atom materials, floors, skies, and lighting controls, and an
[element legend](guide/rendering.md#element-legend) for the figure. Drag the a/b/c handles to add
cells, rotate freely or about a lattice/Cartesian axis, and reuse a figure's style with
another structure, in the window or [from the command line](guide/examples.md#apply-a-style-from-the-command-line);
every figure change is undoable.

[Ycrystal 0.5.0](https://github.com/ymatterlab/ycrystal/releases/tag/v0.5.0) includes
the element legend and support for Quantum ESPRESSO `ibrav` other than 0 in both
the Windows installer and tagged source. These pages follow `main`. See the
[release and feature status](HANDOFF.md#current-project-status) for details.

- [Install and launch](guide/install.md) on Linux Mint, macOS, or Windows (with the
  [installer](guide/install.md#windows-the-installer-recommended)).
- Follow [Your first crystal figure](guide/first-figure.md) using the built-in SrTiO3 sample.
- Find [controls](guide/controls.md), [supported formats](FORMATS.md), and
  [rendering instructions](guide/rendering.md); save a figure with a self-contained
  snapshot and a provenance record for [reproducible figures](guide/reproducibility.md).
- Read the [architecture](development/architecture.md), try the
  [Python examples](development/examples.md), or consult the [API reference](reference/index.md).
- See [troubleshooting and limitations](guide/troubleshooting.md) and the
  [progress record and roadmap](PROGRESS.md) for the current scope and evidence.

The Python interfaces are evolving developer functionality. They do not currently
carry a stable public API guarantee. This site is built from the repository and
published at [ymatterlab.github.io/ycrystal](https://ymatterlab.github.io/ycrystal/).
