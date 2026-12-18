# bobprint

**bobprint — the printing category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/cups | OpenPrinting/cups | 3005f7a9871f671be5f7918672238d49dac35b69 |
| libs/ghostscript | ArtifexSoftware/ghostpdl | 78c140296f2674d3b1c43d9e3dbd3ffa9ac40434 |
| libs/gutenprint | https://git.code.sf.net/p/gimp-print/source | 63d1118fc2d95010a29bc42c21dc4ebe121d49f7 |

Boundary (registry §8.7): Gutenprint is printer DRIVERS, which would otherwise touch bobdriver — print-specific driver work lives here with the print stack (CUPS spooling, Ghostscript rendering), general device access stays in bobdriver. Gutenprint has no GitHub home; pinned at its canonical SourceForge git (the gimp-print project).
