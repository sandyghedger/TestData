# Neutrino reference fixtures

The inherited NRPyLeakage sphere, luminosity and optically thin gas fixtures
retain their original paths for the SLy4 regressions. The panels below check
the standalone interactions and M1 material and source interfaces. See
[provenance and binary layouts](PROVENANCE.md) for reference providers,
comparison conventions and regeneration inputs.

## Standalone NRPyLeakage replay

| Fixture | Quantity checked |
| --- | --- |
| `alpha_scattering_independent.bin` | Absolute point-alpha transport opacity from a closed-form calculation. |
| `alpha_scattering_nulib_reference.bin` | Point-alpha spectral opacity from native and convention-matched NuLib (v3). |
| `heavy_nucleus_angular_reference.bin` | Point-nucleus transport opacity from angular integration. |
| `heavy_nucleus_weakrates_reference.bin` | Grey nucleus means from the exact Fermi–Dirac integral and native and convention-matched WeakRates (v3). |
| `nc_recoil_independent.bin` | Neutral-current transport correction factors from independent angular and spectral quadrature. |
| `nrpyleakage_default_interactions_reference.bin` | Opacities and source terms from historical GRHayL before the runtime switches. |
| `electron_pair_annihilation_reference.bin` | Forward pair number and energy rates with archived supplied coefficients, also used by M1. |
| `pair_annihilation_energy_reference.bin` | LS220 irradiation and independent microscopic pair bounds, also used by M1. |
| `grey_pair_cold_nurates.bin` | Cold irradiation and forward pair number scaling. |
| `nucleon_decay_moment_reference.bin` | Paired independent and matched NuRates moments for beta decay and inverse decay in both electron flavors. |
| `nucleon_decay_leakage_unperturbed.bin`, `nucleon_decay_leakage_perturbed.bin` | Roundoff-scale public leakage regression pairs with independently computed opacities, matter sources and luminosities, including threshold and subnormal diffusion cases. |

The WeakRates case map, `heavy_nucleus_weakrates_cases.csv`, maps the
original campaign labels to canonical pair indices. The v3 files retain
one copy of each identical baseline–perturbation pair. The v2 paired
files are available at the [historical v2 revision](https://github.com/GRHayL/TestData/tree/ae6164beb1c32ada23338bbf516348356608fef2/radiation).
The reader also accepts the v1 single-endpoint layout from local historical
archives. The public download bridge uses the paired v2 files.

## M1 replay

| Fixture | Quantity checked |
| --- | --- |
| `stimulated_cc_reference.bin` | Charged-current spectral ratios and reconstructed matter exchange. |
| `transported_r2_reference.bin` | Mean-energy response and selective scattering-opacity scaling. |
| `electron_pair_occupation_reference.bin` | Historical supplied occupation bounds and the M1 inferred-vacancy comparison. |
| `m1_thcm1_instantaneous_sources.bin.gz` | THC_M1 source projection at prescribed material coefficients and radiation moments. |

The [M1 transport fixtures](../radiation/README.md) have a separate replay.

## Supplemental verification

These panels extend the local replays when `NEUTRINO_FIXTURE_DIR` points
to this directory. Both branches replay the grey alpha means and the
cold recoil panel when recoil is enabled. The clean branch also replays
the grey pair panel with HDF5 enabled. Supply `NEUTRINO_LS220_TABLE` to
the clean runner to include the material scattering and capture panels.
The [provenance](PROVENANCE.md) describes the input data and comparison
conventions.

| Fixture | Quantity checked |
| --- | --- |
| `alpha_scattering_grey_reference.bin` | Absolute grey number and energy means at prescribed degeneracies. |
| `nc_recoil_cold_reference.bin` | Recoil interpolation at cold knots and on both sides of the warm-table boundary. |
| `material_scattering_reference.bin` | Assembled LS220 scattering with coherent and recoil contributions. |
| `material_capture_reference.bin` | Static blocking and shifted and zero-shift capture in matched LS220 states. |
| `electron_pair_grey_reference.bin` | Grey equilibrium moments, emission and reciprocal terms where supported. |

### Cross-code comparisons

| Fixture | Quantity checked |
| --- | --- |
| `heavy_nucleus_weakrates_clean_comparison.bin`, `heavy_nucleus_weakrates_feature_comparison.bin` | Matched WeakRates replay and independent quadrature for each coherent-scattering implementation. |
| `nc_recoil_nulib_bicubic_comparison.bin` | Matched NuLib comparison for the bicubic direct-recoil build. |
| `static_nucleon_blocking_comparison.bin` | Baseline scattering targets and ideal-gas susceptibility, compared with NuLib, NuRates and direct quadrature. |
| `scalar_beta_grey_comparison.bin`, `scalar_beta_spectral_comparison.bin`, `scalar_beta_equal_dispersion_comparison.bin` | Experimental EOS-scalar response compared with bns_nurates. |
| `electron_pair_tabulated_comparison.bin`, `electron_pair_tabulated_dilute_comparison.bin` | Current tabulated closure and the dilute stress subset compared with NuRates. |
| `electron_pair_inverse_65a87464_reference.bin`, `electron_pair_inverse_65a87464_comparison.bin` | Version-specific LS220 inverse-annihilation references and selected replay results. |
| `thermal_pair_weakrates_comparison.bin` | Standalone and M1 thermal-pair opacities against matched WeakRates at the prescribed matter and partner states. |
| `transported_alpha_nulib_comparison.bin` | M1 coherent-alpha transport opacity ratios against the matched NuLib reference. |
| `hr98_material_moments_comparison.bin`, `hr98_fd_collision_comparison.bin` | Experimental HR98 spontaneous moments and two-partner collision rates against bns_nurates. |

The [comparison provenance and binary layouts](PROVENANCE.md#cross-code-comparison-panels)
identify the source revision or build and the record format for each panel.

Run `sha256sum -c --strict SHA256SUMS` from this directory. From a
configured GRHayL build, set `NEUTRINO_FIXTURE_DIR` to this directory and
run `.github/run_nrpyleakage_tests.sh enabled enabled` on the clean
branch or `.github/run_neutrino_reference_replays.sh enabled enabled`
on M1. Set `LD_LIBRARY_PATH` as needed for the configured build. These
commands check required digests and exercise the clean heavy-nucleus
comparison and, with HDF5, the reciprocal thermal-pair comparison. The
local M1 path also replays the matched NuLib transported-alpha panel.
The other comparison binaries document separate models or baseline
measurements.

The default download paths continue to use their published immutable
pins. The M1 legacy pin reads its version 2 fixtures and the decay
moment reference from `radiation/`. The standalone local runner reads the
version 3 coherent fixtures and the decay moment reference from
`Neutrinos/`, and also requires both public decay leakage files with HDF5
enabled. It checks the independent values at both endpoints and applies
the standard GRHayL perturbation check to the public leakage outputs.
The older standalone download pin predates the decay fixtures.
