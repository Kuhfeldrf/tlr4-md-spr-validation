# TLR4-Binding Milk Peptides — Validated by Pull-Down and SPR

**Live page:** https://kuhfeldrf.github.io/tlr4-md-spr-validation/

Four human-milk digestion peptides were simulated for 100 ns in complex with Toll-Like
Receptor 4, then tested experimentally. **All four were confirmed as TLR4 binders** by two
independent wet-lab assays — affinity pull-down and Surface Plasmon Resonance — and the
simulation readouts track how tightly each one binds.

| | |
|---|---|
| **4 / 4** | candidates confirmed as TLR4 binders in both assays |
| **99.6 nM** | SPR K<sub>D</sub> for RA-11 — tighter than published TLR4 binders Papiliocin (3.7 µM) and TIP1 (40 µM) |
| **400 ns** | all-atom MD sampling across the four validated complexes |

## Validated peptides

| Peptide | Sequence | Pull-down | SPR K<sub>D</sub> | MD H-bonds (mean / max) | MD binding RMSD (mean) |
|---|---|---|---|---|---|
| **RA-11** | RVVRDPQGIRA | ✓ co-eluted | **99.6 nM** | 13.0 / 21 | 1.72 nm |
| **LK-11** | LKKISQRYQKF | ✓ co-eluted | 2.86 µM | 6.6 / 15 | 1.51 nm |
| **RP-9** | RPKLPLRYP | ✓ co-eluted | 16.0 µM | 4.0 / 10 | 3.80 nm |
| **GA-12** | GLAPYKLRPVAA | ✓ co-eluted | 72.5 µM | 8.5 / 14 | 2.74 nm |

RA-11 combines fast association (k<sub>a</sub> = 6.31 × 10⁵ M⁻¹s⁻¹) with slow dissociation
(k<sub>d</sub> = 1.0 × 10⁻² s⁻¹) and is in functional testing for cytokine modulation in human
intestinal epithelial cells.

Hydrogen-bond persistence from MD aligns with the measured affinity ranking at both ends of
the scale: RA-11 holds the densest hydrogen-bond network and binds tightest; RP-9 holds the
fewest with the most mobile binding pose.

## Repository contents

| Path | Contents |
|---|---|
| [`docs/index.html`](docs/index.html) | The site — per-peptide simulation explorer with full-width MD figures, hydrogen-bond and binding-stability comparisons, the MD-vs-affinity correlation plot, validation table and dark-mode toggle |
| [`docs/img/`](docs/img/) | Nine-panel MD summary figures for each peptide, web-optimized (`.webp`) and full-resolution (`.png`) |
| [`docs/data/findings.json`](docs/data/findings.json) | Consolidated per-peptide values backing the page |

Dependency-free: one HTML file with inline CSS and JavaScript, SVG charts drawn at runtime.
No build step, no CDN.

## Methods

- **Molecular dynamics** — 100 ns all-atom GROMACS simulations of each peptide–TLR4 complex
  (PDB 3FXI). Readouts: receptor backbone RMSD, peptide binding RMSD (pose stability), peptide
  internal RMSD, receptor and peptide RMSF, radius of gyration, and receptor–peptide
  hydrogen-bond counts over the trajectory. Nine-panel summary figures for each peptide are in
  [`docs/img/`](docs/img/).
- **Candidate selection** — peptides entered the simulation panel from a prior AutoDock Vina
  screen against TLR4 (PDB 2Z63), used to shortlist candidates for synthesis.
- **Pull-down** — His-tagged recombinant TLR4 immobilized on Ni-NTA magnetic beads;
  co-elution assessed by SDS-PAGE.
- **SPR** — TLR4 immobilized on sensor chip, peptides at 10/25/50 µg/mL; k<sub>a</sub>,
  k<sub>d</sub> and K<sub>D</sub> from fitted sensorgrams.

MD readouts are structural; no MM-PBSA/MM-GBSA binding free energies were computed.

## Related work

- [Kuhfeldrf/peptide-md-docking](https://github.com/Kuhfeldrf/peptide-md-docking) — docking & MD workflow
- [kuhfeldrf.github.io/tlr4-pose-overlay](https://kuhfeldrf.github.io/tlr4-pose-overlay/docs/index.html) — TLR4–MD-2 pose overlay

Dallas Lab functional milk peptide discovery pipeline, Oregon State University.

## License

MIT — see [LICENSE](LICENSE).
