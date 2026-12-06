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

These independent panels are used in offline scientific comparisons. The
[provenance](PROVENANCE.md) describes the data and comparison conventions.

| Fixture | Quantity checked |
| --- | --- |
| `alpha_scattering_grey_reference.bin` | Absolute grey number and energy means at prescribed degeneracies. |
| `nc_recoil_cold_reference.bin` | Recoil interpolation at cold knots and on both sides of the warm-table boundary. |
| `material_scattering_reference.bin` | Assembled LS220 scattering with coherent and recoil contributions. |
| `material_capture_reference.bin` | Static blocking and shifted and zero-shift capture in matched LS220 states. |
| `electron_pair_grey_reference.bin` | Grey equilibrium moments, emission and reciprocal terms where supported. |

Run `sha256sum -c --strict SHA256SUMS` from this directory. To use a local
fixture set, set `NEUTRINO_FIXTURE_DIR` to this directory when running
GRHayL's `.github/run_nrpyleakage_tests.sh` from a configured build. The runner
checks the digests of its required files and passes the appropriate panels
to the compiled readers. Its download path uses an immutable TestData pin.
