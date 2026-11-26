# Igniting Galaxy Formation in the Postreionization Universe, II: Nature versus Nurture

Data and student guide for Moreno et al., accepted for publication in *The Astrophysical Journal*.

**Web page:** https://jorgemorenosoto.github.io/igniting-galaxy-formation-II/

**Paper:** [arXiv:2609.30267](https://arxiv.org/abs/2609.30267) &middot; [SciX record](https://scixplorer.org/abs/2026arXiv260930267M/abstract)

This is the second paper in a series. The first is [Moreno et al. 2026, ApJ, 997, 181](https://doi.org/10.3847/1538-4357/ae29ae), "Igniting Galaxy Formation in the Postreionization Universe" ([arXiv:2511.03785](https://arxiv.org/abs/2511.03785) &middot; [SciX record](https://scixplorer.org/abs/2026ApJ...997..181M/abstract)).

We ask which properties, environmental or intrinsic, best discriminate 192 recently ignited halos from 18,284 gas-resolved starless halos at z = 2-6 in the FIREbox simulation. The neutral-gas reservoir discriminates them better than either kind of environment does. This is a statement about discriminating power; it does not by itself establish causation.

## Student guide

[`student_guide.pdf`](student_guide.pdf): a plain-language guide to the machine-learning methods in the paper.

## `data/figures/`

One CSV per published data panel. Lines starting with `#` give the producing script, the code version at the time of writing, and summary values. Read with, for example, `pandas.read_csv(path, comment="#")`. Where a file has one row per halo, it covers the recently ignited halos as plotted, without halo identifiers.

| file | figure |
|---|---|
| `fig_rotation.csv` | 4: Three families compared |
| `fig_enh_flow.csv` | 5: Enhancement relative to matched controls |
| `fig_plane.csv`, `fig_r50plane.csv`, `fig_plane_enhanced.csv`, `fig_r50plane_enhanced.csv` | 6: HI mass, central density and size |
| `fig_regression.csv` | 7: Nested regression |
| `fig_evolution.csv` | 9: Evolution with redshift |
| `fig_envnull_rho5.csv`, `fig_envnull_PI.csv`, `fig_envnull_Mshell.csv`, `fig_envnull_Mdot.csv`, `fig_envnull_hi.csv`, `fig_envnull_r5.csv` | B1: Ignited halos and their own matched controls |
| `fig_age_window.csv` | C1: Stellar-age limit |
| `fig_ngas_window.csv` | C2: Gas-particle floor |
| `fig_resolution.csv` | C3: Resolution of individual quantities |
| `fig_age_extent.csv` | C4: HI profiles by stellar age |

### Column names

- `fig_enh_flow.csv`: `PI` = perturbation index; `rho5` = local galaxy density rho_5; `inflow` = shell gas inflow rate; `Mshell` = shell gas mass; `rhoHI0` = central HI density rho_HI,0; `comp` = HI half-mass radius, r_HI,50/Rvir; `hi` = HI mass; `vr` = mean radial velocity of the shell gas (halo minus mean of controls, km/s). Except for vr, each value is the halo divided by the mean of its matched controls.
- `fig_rotation.csv`: `geo` = local galaxy density rho_5; `hyd` = shell gas mass; `int` = HI mass; `col` = central HI density relative to the typical starless value at the same HI mass. Each value is the halo divided by the mean of its matched controls.
- `fig_envnull_r5.csv`: `r5 (file name)` = HI half-mass radius, r_HI,50/Rvir; this is a different quantity from rho_5

Figures 1-3 are images of the simulation and Figure 8 is a diagram, so they have no tables.

## `data/tables/`

Results quoted in the text.

| file | contents |
|---|---|
| `canonical_aucs.json` | AUC of every nested model |
| `imbalance_check.json` | Average precision, precision at 50% recall, and bootstrap intervals |
| `class_imbalance_check.csv` | The same results as a table |
| `reservoir_vs_env_ci.json` | HI reservoir minus environment, with paired bootstrap intervals, by age limit and gas-particle floor |
| `shell_inflow_regression.csv` | Shell inflow regression; the last column marks the values quoted in the paper |
| `shell_inflow_r2.json` | All values from the shell inflow script, including a linear fit not quoted in the paper |
| `starless_reach_fraction.json` | Share of starless halos reaching the HI mass typical of ignited ones, by redshift |
| `hi_size_age_split.json` | HI half-mass radius relative to controls, for the younger and older halves |
| `fewstar_age_cuts_inner_auc.json` | Halos with 2-10 star particles, all within 0.15 Rvir |
| `particle_count_floor_auc.json` | Per-quantity particle-number criteria |
| `size_vs_spin_concentration.json` | HI half-mass radius versus spin and concentration |
| `appendix_text_numbers.json` | Values quoted in the text of Appendix C |

## Simulation

FIREbox is described in Feldmann, R., et al. 2023, MNRAS, 522, 3831. These files are derived measurements; they do not include simulation particle data.

## Citation

Moreno, J., et al., "Igniting Galaxy Formation in the Postreionization Universe, II: Nature versus Nurture", ApJ, accepted; arXiv:2609.30267. The journal reference will be added when available.

## License

The data files and the student guide are shared under the [Creative Commons Attribution 4.0 International license](https://creativecommons.org/licenses/by/4.0/) (see `LICENSE`).
