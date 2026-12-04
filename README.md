# TLR4 Peptide Discovery: Docking &amp; MD vs. SPR Validation

**Live page:** https://kuhfeldrf.github.io/tlr4-md-spr-validation/

This repository presents how computational screening (AutoDock Vina molecular
docking + 100 ns GROMACS molecular dynamics) of milk-digestion-derived peptides
against TLR4 corresponds to orthogonal wet-lab validation (TLR4 affinity
pull-down and Surface Plasmon Resonance).

## What's here

- [`docs/index.html`](docs/index.html) — the GitHub Pages site: pipeline overview,
  a full per-peptide data table, docking-vs-SPR and MD-vs-SPR comparison charts,
  and a written readout of where the computational predictions agree with (and
  where they can't discriminate against) the experimental affinity data.
- [`docs/data/findings.json`](docs/data/findings.json) — the consolidated
  per-peptide values backing the page (docking ΔG/K<sub>d</sub>, pull-down result,
  SPR K<sub>D</sub>/k<sub>a</sub>/k<sub>d</sub>/χ², and MD Avg Binding RMSD / H-bonds),
  with inline source notes.

## Data provenance

| Data | Source |
|---|---|
| AutoDock Vina docking (ΔG, predicted K<sub>d</sub>) | *TLR4-Binding Immunomodulatory Peptides from Human Milk* case study — docking vs. PDB 2Z63 |
| TLR4 affinity pull-down | Same case study — SDS-PAGE co-elution assay |
| SPR binding kinetics (K<sub>D</sub>, k<sub>a</sub>, k<sub>d</sub>, χ²) | Same case study — SPR sensorgrams, peptides at 10/25/50 µg/mL |
| 100 ns MD (Binding RMSD, RMSF, RoG, H-bonds) | This project's own GROMACS runs vs. PDB 3FXI (`100ns_logs_plots` dataset) |

Four of six synthesized candidates (**RA-11, LK-11, RP-9, GA-12**) currently have
full pull-down + SPR data. Two (**AL-12, LF-10**) have docking + MD data only;
their experimental results are pending and are shown on the page as such.

## Known data-quality caveats (carried through, not smoothed over)

- The source case study's narrative text and its summary table disagree on
  which SPR K<sub>D</sub> belongs to LK-11 vs. RP-9 (values transposed). This
  page follows the narrative text, which is internally consistent with each
  peptide's reported χ² fit quality — but it should be re-checked against the
  raw SPR export.
- **LF-10** was simulated twice; the original run and a "v2" rerun disagree
  substantially on average Binding RMSD (2.941 nm vs. 1.467 nm). The page uses
  v2; the cause of the discrepancy is not yet identified.
- **AL-12**, **RP-9**, and **LK-11** raw MD trajectories were flagged for
  periodic-boundary-condition jump artifacts and corrected by clustering before
  analysis.
- **AL-12**'s receptor/peptide radius-of-gyration values look transposed
  relative to every other run, suggesting a possible atom-group indexing issue.
- No MM-PBSA/MM-GBSA binding free energy was computed from the MD trajectories
  — RMSD/H-bond "stability" is a structural proxy, not a thermodynamic affinity
  estimate.

## Related repositories

- [Kuhfeldrf/peptide-md-docking](https://github.com/Kuhfeldrf/peptide-md-docking) — docking & MD workflow
- [kuhfeldrf.github.io/tlr4-pose-overlay](https://kuhfeldrf.github.io/tlr4-pose-overlay/docs/index.html) — TLR4–MD-2 pose overlay

## License

MIT — see [LICENSE](LICENSE).
