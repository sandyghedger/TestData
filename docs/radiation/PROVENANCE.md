# Radiation fixture provenance

## M1 transport and sources

The thirteen M1 files contain the complete streams used by the GRHayL M1
replay. Each matches the decompressed bytes of its counterpart at TestData
revision `45ce2f760762654b9deacc1507d7a2af9e1ecc41`. The earlier publication
also carried a separate variable-volume control file. The current four-point
runner takes the fixed-volume and varying-volume shards for each direction.
[Original M1 publication](https://github.com/GRHayL/TestData/tree/45ce2f760762654b9deacc1507d7a2af9e1ecc41/radiation)

THC_M1 supplied the reference calculations for closure and comoving moments,
instantaneous sources, covariant stress-energy, Rusanov fluxes, four-point
transport and the optically thick scalar. The stream begins with
`M1THCMB1`, length-prefixed operation and comparison-policy strings, and an
unsigned record count. Each record contains the following fields in order.

1. Strings for the case, pair, origin, seed, family and imposed perturbation.
2. The first perturbed input index and the number of inputs in that range.
3. Five vectors holding the baseline input, perturbed input, baseline
   reference output, perturbed reference output and normalization.
4. Availability, calculation status and reference status, each given first
   for the baseline and then for the perturbed state.

Integers are unsigned 64-bit little-endian. Strings start with a byte count.
Vectors start with an element count and contain little-endian IEEE-754 binary64
values. The tests evaluate both endpoints. A zero sensitivity count identifies
an identical-input control. Certain closure-policy cases use separate local
admissibility or fallback checks. GRHayL documents the per-operation comparisons
in `docs/raw/m1_thcm1/` and the THC_M1 captures in
`docs/raw/Radiation_fresh_fixture_production.md`.

## Neutrino interactions

Each file begins with an eight-byte ASCII identifier and a little-endian
unsigned 64-bit **pair count**. The NEPS files then store an unsigned species
index. A complete baseline row is immediately followed by its perturbed row.
Integers and binary64 fields are packed little-endian. Each baseline retains
the reference values from the branch's single-endpoint TestData revision
`43eebb63dbdc87a84fc22643baae7abb73e598e6`. The paired format also records
quantities that older readers supplied as constants, including the density
of the point-alpha test and the temperature of the default leakage test.

The scale factor below is 65/64. It gives a reproducible finite change at
binary64 precision. The stimulated capture test adds 1/8 to the electron
degeneracy so it also exercises the zero-degeneracy baseline.

| Files | Perturbed physical input and expected response |
| --- | --- |
| `heavy_nucleus_angular_reference.bin`, `heavy_nucleus_weakrates_reference.bin`, `alpha_scattering_independent.bin`, `alpha_scattering_nulib_reference.bin` | Scale the target density at fixed composition and incident spectrum. Point-target opacity is linear in density. Apply this identity separately to the original angular integral, analytic opacity and native and convention-matched code references. A zero nuclear mass fraction still gives zero opacity. |
| `nucleon_decay_moment_reference.bin` | Scale the signed reaction gap. Integrate the shifted finite-mass phase space and the NuRates crossed beta kernel separately. Both use the original Fermi–Dirac normalization for inverse absorption. |
| `stimulated_cc_reference.bin` | Shift the electron chemical potential divided by temperature. Recompute the analytic Fermi–Dirac integrals and the spectral NuRates emission-plus-absorption averages for both electron flavors. |
| `nc_recoil_independent.bin` | Scale the material temperature. Independently integrate the invariant differential cross section with Sachs form factors and split the energy quadrature at the Fermi surface. The record contains separate number and energy factors for both nucleons and all three species. |
| `neps_nue_independent.bin`, `neps_anue_independent.bin`, `neps_nux_independent.bin` | Scale the material temperature at fixed degeneracies and neutrino-to-matter temperature ratio. The dimensionless NuRates integral is common to both endpoints. Number density scales as temperature cubed, energy density as its fourth power and the relaxation and drag rates as its fifth. Expected rejection cases keep their original domain classification. |
| `transported_r2_reference.bin` | Scale the incident energy density at fixed number density and equilibrium energy. Exact rational arithmetic gives the mean-energy ratio and the absorption, scattering and transport opacities. |
| `electron_pair_occupation_reference.bin`, `pair_annihilation_energy_reference.bin` | Scale both incident occupation amplitudes at fixed shape and material state. Recompute blocking, forward and inverse number references with independent quadrature. The degenerate LS220 cases also recompute the signed microscopic NuRates sources. |
| `electron_pair_annihilation_reference.bin`, `grey_pair_cold_nurates.bin` | Scale the material and spectral energy scales together at fixed dimensionless occupations. The massless pair kernel gives number rates proportional to the eighth power of temperature and energy rates proportional to the ninth. Scale the archived reference rates using these powers. The cold irradiation replay also checks the temperature scaling of forward number emission. |
| `nrpyleakage_default_interactions_reference.bin` | Scale the material temperature in the synthetic EOS state. The NRPyLeakage library from before the runtime switches provides all seventeen opacities, luminosities and source values for the perturbed state. This fixture tests regression against the historical implementation. |

The heavy-nucleus fixtures compare two different physical opacities on the same states. Native nuX WeakRates uses the neutron-only weak charge `N = A−Z` and the total cross section. GRHayL includes the proton weak amplitude in `Q_w = N − (1−4 sin²θ_W) Z` and weights scattering through angle θ by the momentum transferred, `1−cos θ`. For a point nucleus the ratio of transport to total cross section is 2/3. At common constants and spectrum, multiplying the native coefficient by `(2/3)(Q_w/N)²` converts the nuclear convention for N > 0.

On the original and perturbed states, the GRHayL grey opacity falls up to 43.47% below native WeakRates. The archived grey coefficients agree to 2.7 × 10⁻¹⁵ relative after matching the constants, weak charge, angular weight and Fermi–Dirac fit. The angular fixture checks the current energy-dependent cross section to 7.8 × 10⁻¹⁶ relative before spectral averaging. The current grey implementation uses tabulated Fermi–Dirac ratios and agrees with independent integration to 1.81 × 10⁻⁶ relative on this panel. The validation applies to coherent point nuclei and omits finite-size and ion-correlation effects. [Angular and WeakRates comparisons](https://github.com/sandyghedger/GRHayL-m1-interactions/blob/b97f1c01757574b25181fbaa9dada8bd52659e91/coherent_nuclear_scattering_validation/ADDITIONAL_ANALYTICAL_RESULTS.md)

The electron-flavor pair files retain microscopic inverse number and energy losses as historical references. GRHayL emits pairs in the forward direction and assigns zero to their inverse number, energy and momentum sources. The archived grey inverse number closure differed from microscopic NuRates by up to 23.2% on the fixed-coefficient states. The replays use the paired states to check forward emission and the absence of the retired sinks.

The GRHayL checkout contains the generation commands, field layouts and
independent-reference revisions in `Unit_Tests/README.neutrino_replay.md`
and `Unit_Tests/neps_reference/README.md`. It carries the offline drivers
in `Unit_Tests/data_gen/`. External calculations use nuX WeakRates, NuLib,
nuX_NuRates and the named analytic integrals.
[nuX](https://github.com/jaykalinani/nuX) · [NuLib](https://github.com/evanoconnor/NuLib) · [NuRates reference revision](https://github.com/jaykalinani/nuX/tree/80dbfa9a819a21bd217c6c1ab250346947e921d6/nuX_NuRates/src)

TestData carries the numerical fixtures under its repository license.
THC_M1 is by David Radice and is distributed under GPL-3.0-or-later.
GRHayL and the external rate libraries retain their own source notices.
[File inventory and SHA-256 checksums](README.md) · [TestData license](../../LICENSE)
