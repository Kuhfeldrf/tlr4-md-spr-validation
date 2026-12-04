# TLR4 Peptide Validation — Computation Meets the Bench

**Live page:** https://kuhfeldrf.github.io/tlr4-md-spr-validation/

An interactive write-up of how computational screening of human-milk digestion peptides
against Toll-Like Receptor 4 — AutoDock Vina docking plus 100 ns of all-atom molecular
dynamics — corresponded to experimental confirmation by TLR4 affinity pull-down and
Surface Plasmon Resonance.

## Headline results

| | |
|---|---|
| **4 / 4** | computationally prioritized peptides confirmed as TLR4 binders by pull-down and SPR |
| **99.6 nM** | SPR K<sub>D</sub> for RA-11 (RVVRDPQGIRA) — tighter than published TLR4 binders Papiliocin (3.7 µM) and TIP1 (40 µM) |
| **600 ns** | total all-atom MD sampling across the six candidate complexes |

Docking separated binders from non-binders reliably (every tested candidate bound), but
scored all four within a narrow 1.6–8.65 nM band while measured affinity spanned three
orders of magnitude. Mean hydrogen-bond count from MD tracks the measured SPR ranking
more closely: RA-11 holds the most hydrogen bonds (13.0 mean, 21 max) and binds tightest;
RP-9 holds the fewest (4.0 mean) with the loosest binding pose and weakest measured affinity.

## What's in this repository

| Path | Contents |
|---|---|
| [`docs/index.html`](docs/index.html) | The site — interactive sortable data table, docking-vs-SPR and MD-vs-SPR charts with hover detail, a per-peptide explorer with full simulation figures, and a dark-mode toggle |
| [`docs/img/`](docs/img/) | Nine-panel MD summary figures for all six peptides, web-optimized (`.webp`) and full-resolution (`.png`) |
| [`docs/data/findings.json`](docs/data/findings.json) | Consolidated per-peptide values backing the page |

The site is dependency-free: one HTML file, inline CSS and JavaScript, SVG charts drawn
at runtime. No build step, no CDN.

## Peptide panel

| Peptide | Sequence | Vina ΔG | Predicted K<sub>d</sub> | Pull-down | SPR K<sub>D</sub> | MD binding RMSD | MD H-bonds |
|---|---|---|---|---|---|---|---|
| **RA-11** | RVVRDPQGIRA | −12.0 | 1.60 nM | ✓ | **99.6 nM** | 1.724 nm | 13.0 |
| **LK-11** | LKKISQRYQKF | −11.0 | 8.65 nM | ✓ | 2.86 µM | 1.511 nm | 6.6 |
| **RP-9** | RPKLPLRYP | −11.9 | 1.89 nM | ✓ | 16.0 µM | 3.797 nm | 4.0 |
| **GA-12** | GLAPYKLRPVAA | −12.0 | 1.60 nM | ✓ | 72.5 µM | 2.744 nm | 8.5 |
| **AL-12** | AVAVVKKGGSFQL | — | — | pending | pending | 2.183 nm | 9.1 |
| **LF-10** | LLFKDSAIGF | — | — | pending | pending | 1.467 nm | 8.7 |

AL-12 and LF-10 have completed simulations with wet-lab results still to come — a live
forward test of whether the MD signal predicts the bench outcome. LF-10 figures are from
the v2 production run.

## Methods in brief

- **Docking** — AutoDock Vina via PyRx, fragmented blind docking against TLR4 (PDB 2Z63);
  ligand conformers generated with MODPEP; ranked by binding free energy, prioritizing
  LRR-domain and TLR4/MD-2 interface contacts.
- **MD** — 100 ns all-atom GROMACS simulations against TLR4 (PDB 3FXI). Readouts: receptor
  backbone RMSD, peptide binding RMSD (pose stability), peptide internal RMSD, receptor and
  peptide RMSF, radius of gyration, and receptor–peptide hydrogen-bond counts.
- **Pull-down** — His-tagged recombinant TLR4 immobilized on Ni-NTA magnetic beads;
  co-elution assessed by SDS-PAGE.
- **SPR** — TLR4 immobilized on sensor chip, peptides at 10/25/50 µg/mL; k<sub>a</sub>,
  k<sub>d</sub>, K<sub>D</sub> and χ² from fitted sensorgrams.

MD readouts are structural (RMSD, RMSF, RoG, H-bonds); no MM-PBSA/MM-GBSA free energies
were computed.

## Related repositories

- [Kuhfeldrf/peptide-md-docking](https://github.com/Kuhfeldrf/peptide-md-docking) — docking & MD workflow
- [kuhfeldrf.github.io/tlr4-pose-overlay](https://kuhfeldrf.github.io/tlr4-pose-overlay/docs/index.html) — TLR4–MD-2 pose overlay

Built in support of the Dallas Lab functional milk peptide discovery pipeline at Oregon State University.

## License

MIT — see [LICENSE](LICENSE).
