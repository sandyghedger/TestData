# Radiation M1 reference fixtures

THC_M1 supplied the closure and comoving moments, instantaneous source,
covariant stress-energy, Rusanov flux, four-point transport and optically
thick scalar comparisons. THC_M1 is by David Radice and is distributed
under GPL-3.0-or-later. This repository carries numerical reference data
under the [TestData license](../LICENSE).

All 14 raw streams match the decoded members of TestData commit
`45ce2f760762654b9deacc1507d7a2af9e1ecc41`. See the
[fixture inventory](README.md) for the GRHayL readers. The recorded fixture revision identifies the
reference bytes. The [GRHayL production record](https://github.com/GRHayL/GRHayL/blob/963ed9e182f4d7d236e4affaed82cc4552d40e72/docs/raw/Radiation_fresh_fixture_production.md)
describes the captured THC_M1 source snapshots, inputs, and exporter. It
records byte-for-byte regeneration of all 14 payloads from those snapshots
and identifies the producer-evidence package as unpublished.

## Binary layout

The decompressed stream begins with the eight bytes `M1THCMB1`, followed by
length-prefixed `operation` and `policy` strings and the record count. Integers
are unsigned 64-bit little-endian values. Strings contain a byte length followed
by that many bytes, without a terminator. Vectors contain an element count
followed by IEEE 754 binary64 values in little-endian order.

Each record contains, in order:

1. Strings: `case_id`, `pair_id`, `origin`, `seed_id`, `family`, `perturbation`.
2. Integers: `sensitivity_start`, `sensitivity_count`.
3. Vectors: `baseline_input`, `perturbed_input`, `baseline_output`,
   `perturbed_output`, `normalization`.
4. Integers: `baseline_available`, `perturbed_available`, `baseline_status`,
   `perturbed_status`, `baseline_reference_status`, `perturbed_reference_status`.

There is no padding or trailing data. The layout is implemented by GRHayL's
`Unit_Tests/m1_helpers/m1_thcm1_fixture_utils.c`.

## Comparison policies

The readers evaluate the baseline and perturbed endpoints. Strict flux and
stress-energy records use a relative tolerance of 2e-12 with a propagated
response allowance. A zero sensitivity count identifies an identical-input
control. The pointwise closure and source fixtures also carry controls for
admissibility, fallback, or covariance. In the instantaneous-source fixture,
prescribed coefficients isolate the source projection from the evaluation
of microphysics rates.
