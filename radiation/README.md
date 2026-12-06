# M1 radiation reference fixtures

These THC_M1 reference streams support GRHayL M1 closure, source and transport
tests. See [provenance and binary layout](PROVENANCE.md) for the format and
comparison policies. The [neutrino interaction fixtures](../Neutrinos/README.md)
have a separate replay.

| Fixture | GRHayL test | Record pairs |
| --- | --- | ---: |
| `jthick_thcm1.bin` | `unit_test_m1_diffusion_flux` | 6 |
| `pointwise_closure_moments.bin` | `unit_test_m1_neutrino_seeded_invariants` | 56 |
| `m1_thcm1_instantaneous_sources.bin` | `unit_test_m1_neutrino_seeded_invariants` | 168 |
| `stress_energy.bin` | `unit_test_m1_neutrino_seeded_invariants` | 1,024 |
| `rusanov_generic.bin` | `unit_test_rusanov_flux` | 1,024 |
| `rusanov_neutrino.bin` | `unit_test_m1_neutrino_rusanov_flux` | 1,024 |
| `rusanov_neutrino_current.bin` | `unit_test_m1_neutrino_rusanov_flux` | 1,024 |
| `transport_four_point_d0.bin`, `transport_four_point_d1.bin`, `transport_four_point_d2.bin` | `unit_test_m1_thcm1_blended_rusanov` | 19,128 each |
| `transport_four_point_varying_d0.bin`, `transport_four_point_varying_d1.bin`, `transport_four_point_varying_d2.bin` | `unit_test_m1_thcm1_blended_rusanov` | 12,960 each |
| `transport_four_point_varying_controls.bin` | `unit_test_m1_thcm1_blended_rusanov` | 23,112 |

Run `sha256sum -c --strict SHA256SUMS` from this directory. GRHayL's M1 test
runner accepts this raw package through `M1_FIXTURE_DIR`. Its download path
uses the complete gzip package at the
[pinned TestData revision](https://github.com/GRHayL/TestData/tree/45ce2f760762654b9deacc1507d7a2af9e1ecc41/radiation).

The raw instantaneous-source member completes the local M1 package.
Its decoded contents match
[`Neutrinos/m1_thcm1_instantaneous_sources.bin.gz`](../Neutrinos/m1_thcm1_instantaneous_sources.bin.gz),
which is also used for source-projection replay.
