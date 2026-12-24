# Heating Widens the Two-Phase Region of the Lightly Doped Hubbard Model at Every Fixed Strong Repulsion

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v1` (2026-12-24)  
**Permanent record:** https://mathpreprints.org/KPJKG.TQHWK  
**Preprint (Zenodo, v1):** https://doi.org/10.5281/zenodo.25608620  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25608619

## Abstract

We consider the Hubbard model with hopping between nearest neighbors on the square and on the simple cubic lattice, close to half filling, with a large finite repulsion U and at low positive temperature T. In a companion paper it was proved that it separates into a phase with few holes, that is, missing electrons, and a phase that is rich in holes, for every ratio of T and the exchange energy J = 4/U. The doping of the second phase is to leading order proportional to a^(d/(d+2)), where d is the dimension and -a is the free energy per site of the antiferromagnet of Heisenberg. It was open how many holes there are in the first phase. Here we show that its doping is exp(-(D_d + o(1)) a^(2/(d+2))/T) for large U and small T, with a constant D_d that is given by a variational problem for a few free fermions. We prove this for all temperatures above U^(-1-2/(d+2)) (log U)^3, up to a constant factor. For U → ∞ this is far below J. For still lower temperatures we show that this doping is at most exp(-cU/(log U)^3). We also describe the system at dopings that are larger than the upper end of the two-phase region by a fixed factor: there the holes are homogeneous and the spins are nearly parallel, in windows of a fixed size in units of the distance of the holes. So at a fixed large U heating widens the two-phase region to leading order: its upper end is proportional to a^(d/(d+2)) up to a factor 1 + o(1), and a increases with the temperature. If the doping is a bit larger than the one of the phase rich in holes at zero temperature, the system is homogeneous at the lowest temperatures, in such windows, it separates into two phases when it is heated, and at a much higher temperature the phase that is rich in holes disappears. For the t-J model and for infinite repulsion this was shown before. For finite U there is a new problem: every region without doping contains virtual pairs of an empty and a doubly occupied site. Their density is of the order U^(-2), and this is much larger than the density that we want to know, unless U is exponentially large in T^(-d/(d+2)). We use a known unitary transformation, but stop it so late that the terms that create such pairs are smaller than the density of the holes.

## Contents

- `paper/hubbard_model_strong_repulsion_heating_widens_two_phase_region_v1.pdf`: the paper (v1, 15 pages).
- `paper/hubbard_model_strong_repulsion_heating_widens_two_phase_region_v1.tex`: its LaTeX source.
- `SHA256SUMS`: checksums of the files.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-24 18:55:11 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981467** (`2026-12-24 20:08:08 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
