# Radiation reference fixtures

The [radiation directory](../../radiation/) contains 29 uncompressed binary test fixtures for the GRHayL
`neutrino-interactions` branch. The M1 tests read 13 fixtures for closure,
sources, stress-energy and transport. The interaction tests read 16 fixtures
across the HDF5 and recoil configurations. Each row in the inventory counts
a pair of baseline and perturbed endpoints as one case. The byte sizes and
SHA-256 digests below refer to the files as stored. [Reference calculations and binary layouts](PROVENANCE.md)

## Running the replays

From the GRHayL source checkout on Linux, with TestData checked out beside it
and HDF5 available, run

```sh
export M1_FIXTURE_DIR="$(cd ../TestData/radiation && pwd)"
bash .github/run_tests.sh m1 --noomp --enable-nc-grey-recoil-form-factors
LD_LIBRARY_PATH="$PWD/build/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" \
  NEPS_GHL_LIB="$PWD/build/lib" NEUTRINO_FIXTURE_DIR="$M1_FIXTURE_DIR" \
  bash .github/run_neutrino_reference_replays.sh enabled enabled
```

The M1 runner builds the test executables. The interaction runner takes the
HDF5 and recoil build modes, in that order. Use `disabled` for a feature
disabled in the configured build. Both fixture-directory variables select the
raw files directly. Use the configured library directory if it differs from
`build/lib`.

## M1 transport and sources

| File | Comparison | Pairs | Bytes | SHA-256 |
| --- | --- | ---: | ---: | --- |
| `jthick_thcm1.bin` | M1 diffusion flux | 6 | 3758 | `3e8ebdebbc94ac5a335d25dd0065c1722b47b297db061d710d0ffe4c36ab0615` |
| `m1_thcm1_instantaneous_sources.bin` | M1 seeded invariants | 168 | 189648 | `b9af5ec09baca2dd30caed4c84d543b7ba4efe26e0f508a6ed6f8b49f1fab9c0` |
| `pointwise_closure_moments.bin` | M1 seeded invariants | 56 | 128237 | `dd96fad7e6e9e1a6ca540c8ebd988146febb36e529246f245f259b3632262eb1` |
| `rusanov_generic.bin` | Generic Rusanov flux | 1024 | 664662 | `57373f4d845ced0ca66914184ff401e5d4407d8f1697daa895cacc2a12bfb7e7` |
| `rusanov_neutrino.bin` | M1 neutrino Rusanov flux | 1024 | 1301943 | `e014eb07b458d452a4fed40e950410d295f51e1527220686d50b8d486077b42c` |
| `rusanov_neutrino_current.bin` | M1 neutrino and generic Rusanov regression | 1024 | 1321418 | `082ff615dd50f172d2d2ebce6e96dde618af5900848285c8551e2f183e937058` |
| `stress_energy.bin` | M1 seeded invariants | 1024 | 861273 | `ffbca306c3776a5f521cd80ed45b8073030781132b53416900d86f8cb4a66405` |
| `transport_four_point_d0.bin` | Four-point M1 flux, fixed volume | 19128 | 27157502 | `9ecf9dd7f1654c9903b91b09577fd72795ee908deadb02e6cc63553ccfd439f0` |
| `transport_four_point_d1.bin` | Four-point M1 flux, fixed volume | 19128 | 27157502 | `817102fbbce232a47ca019b44eb8822c1832a5979e261a687dbe722ac75b31e8` |
| `transport_four_point_d2.bin` | Four-point M1 flux, fixed volume | 19128 | 27157502 | `008124d5a188fc280573950c4a154e6d4e3eb056af4a021de54bdf4f626c0a8e` |
| `transport_four_point_varying_d0.bin` | Four-point M1 flux, varying volume | 12960 | 19135631 | `38d90af8712bbb5604ba6c1ab3268bea9ed0af4294f23baa8e8430683cfd0af5` |
| `transport_four_point_varying_d1.bin` | Four-point M1 flux, varying volume | 12960 | 19135631 | `584dc11db6f141da8d8a43c316f2c71293bfd500d9b27dcdbd18263913aa59b2` |
| `transport_four_point_varying_d2.bin` | Four-point M1 flux, varying volume | 12960 | 19135631 | `0114c1ffba59539d8e5f077c0528c108a57be1db74693aadd79915299a9f9067` |

## Neutrino interactions

The 16 files contain 4,426 pairs. Both endpoints of each pair are stored
together. Each endpoint supplies its own reference values. Ten files run in
every configuration, five more require HDF5, and the recoil file requires
the grey form-factor build option. The table counts each file once.
[Physical perturbations, reference models and layouts](PROVENANCE.md#neutrino-interactions)

| File | Comparison | Pairs | Bytes | SHA-256 |
| --- | --- | ---: | ---: | --- |
| `alpha_scattering_independent.bin` | NRPyLeakage point-alpha scattering | 1 | 48 | `0705e42cf38f8d0ab0fc927abd8364fe7db99435f36e066ff1f4bf7c8ef46e7e` |
| `alpha_scattering_nulib_reference.bin` | Point-alpha scattering against NuLib | 90 | 7216 | `81839b497a791f41dd24292f6caff13950f08412662e74d618a96e6ddc8d53f3` |
| `electron_pair_annihilation_reference.bin` | Energy-weighted inverse number rate and forward emission | 22 | 8112 | `84b7cfc1506620982f6f04e03bce384b5bd0932b742176d06a18702f33866b9d` |
| `electron_pair_occupation_reference.bin` | Electron-flavor number source for equal-moment spectra | 2 | 176 | `db3c16b95331ef67ecab0e3d4ba55c73d7c8a4320a092fcec35eecada4baceee` |
| `grey_pair_cold_nurates.bin` | Cold irradiation, number-source response and zero inverse extinction | 1 | 96 | `9e4d97a84126947525c1835a9d25848ee60ddeb425568c053c79184a9074f5cd` |
| `heavy_nucleus_angular_reference.bin` | Point-nucleus angular transport integral | 315 | 30256 | `c5653034bc4a0cd4ee31e9439145205a9c93bc57ae0462dc6fc23d8f08e73014` |
| `heavy_nucleus_weakrates_reference.bin` | Coherent grey opacity against WeakRates and Fermi–Dirac integration | 1512 | 266128 | `fbef3d9cd167eb248ffc5cf07b06998c06a719340e70cd318c28f8664cfba81d` |
| `nc_recoil_independent.bin` | Neutral-current recoil and weak-magnetism factors | 5 | 1216 | `7c73d65eee10f4e26b807af7bf1c758b6d7718a83caf61e1b8e853bb3511b32c` |
| `neps_anue_independent.bin` | Inelastic electron/positron scattering, electron antineutrino | 520 | 158104 | `621787423e3e934b45ddea6634b6885f4f7ecd0e612c7929edd1d6b673209cea` |
| `neps_nue_independent.bin` | Inelastic electron/positron scattering, electron neutrino | 520 | 158104 | `487e0fe4e69c1c99dbc25c662a01b27ac71257882fc97bd007ece43b8dae8e7d` |
| `neps_nux_independent.bin` | Inelastic electron/positron scattering, heavy group | 520 | 158104 | `0ac62e2a5c02ae4f9b344e822bead73ab2e8c3d103984deae2e4df7711b2e806` |
| `nrpyleakage_default_interactions_reference.bin` | Legacy leakage opacities, luminosities and sources | 1 | 304 | `c40215541ffedf4bd48e7705a2a3002fe06b1a4b0dead6fd169aa5fc61f0da3e` |
| `nucleon_decay_moment_reference.bin` | Decay and inverse-decay number and energy moments | 900 | 129616 | `18b210b53db69bb853a39c1d7927738c1ce9bd1bdb12fa59b133bdc668c392a2` |
| `pair_annihilation_energy_reference.bin` | Degenerate pair number, forward energy and zero annihilation extinction | 2 | 528 | `e072c507895cc2e0ddb4f14a5550c63f92fa36130624ba6f1d6058b5cd1b1848` |
| `stimulated_cc_reference.bin` | Stimulated charged-current opacity | 6 | 1456 | `b65ac351ee99e5c6113761f67080c718a496027e8db9f0185ae2be1a765784d1` |
| `transported_r2_reference.bin` | Transported mean-energy-squared opacity | 9 | 1744 | `8e818438470adcf1a8c2c8b077c22a6f671e6d115d6fe9f8f07661722df92809` |
