# TLR4-Binding Milk Peptides — Validated by Pull-Down and SPR

**Live page:** https://kuhfeldrf.github.io/tlr4-md-spr-validation/

Four human-milk digestion peptides were prioritized by AutoDock Vina docking and simulated
for 100 ns against Toll-Like Receptor 4. **All four were confirmed as TLR4 binders** by two
independent wet-lab assays — affinity pull-down and Surface Plasmon Resonance.

| | |
|---|---|
| **4 / 4** | candidates confirmed as TLR4 binders in both assays |
| **99.6 nM** | SPR K<sub>D</sub> for RA-11 — tighter than published TLR4 binders Papiliocin (3.7 µM) and TIP1 (40 µM) |
| **400 ns** | all-atom MD sampling across the four validated complexes |

## Validated peptides

| Peptide | Sequence | Vina ΔG (kcal/mol) | Pull-down | SPR K<sub>D</sub> | MD H-bonds (mean) |
|---|---|---|---|---|---|
| **RA-11** | RVVRDPQGIRA | −12.0 | ✓ co-eluted | **99.6 nM** | 13.0 |
| **LK-11** | LKKISQRYQKF | −11.0 | ✓ co-eluted | 2.86 µM | 6.6 |
| **RP-9** | RPKLPLRYP | −11.9 | ✓ co-eluted | 16.0 µM | 4.0 |
| **GA-12** | GLAPYKLRPVAA | −12.0 | ✓ co-eluted | 72.5 µM | 8.5 |

RA-11 combines fast association (k<sub>a</sub> = 6.31 × 10⁵ M⁻¹s⁻¹) with slow dissociation
(k<sub>d</sub> = 1.0 × 10⁻² s⁻¹) and is in functional testing for cytokine modulation in human
intestinal epithelial cells.

Hydrogen-bond persistence from MD aligns with the measured affinity ranking at both ends of
the scale: RA-11 holds the densest hydrogen-bond network and binds tightest; RP-9 holds the
fewest with the most mobile binding pose.

## Repository contents

| Path | Contents |
|---|---|
| [`docs/index.html`](docs/index.html) | The site — results table, affinity and docking charts, per-peptide simulation explorer with full MD figures, hydrogen-bond correlation plot, dark-mode toggle |
| [`docs/img/`](docs/img/) | Nine-panel MD summary figures for each peptide, web-optimized (`.webp`) and full-resolution (`.png`) |
| [`docs/data/findings.json`](docs/data/findings.json) | Consolidated per-peptide values backing the page |

Dependency-free: one HTML file with inline CSS and JavaScript, SVG charts drawn at runtime.
No build step, no CDN.

## Methods

- **Docking** — AutoDock Vina via PyRx, fragmented blind docking against TLR4 (PDB 2Z63);
  ligand conformers generated with MODPEP; candidates prioritized by binding free energy and
  by contacts with the leucine-rich repeat domains and the TLR4/MD-2 interface.
- **Molecular dynamics** — 100 ns all-atom GROMACS simulations against TLR4 (PDB 3FXI).
  Readouts: receptor backbone RMSD, peptide binding RMSD, peptide internal RMSD, receptor and
  peptide RMSF, radius of gyration, and receptor–peptide hydrogen-bond counts.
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
