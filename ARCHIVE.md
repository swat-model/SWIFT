# Archive of the earlier swat-model/SWIFT history

This branch keeps the history of this repository as it was before it was
cleaned up on 2026-12-03. Do not merge it into `main`.

## Why main was rewritten

- From March 2024 to March 2025 this repository held the **SWAT+** source.
  Most commits from that period are SWAT+ development by Olaf David, Frank
  Geter, Mike Fuchs, Jeff Arnold and others. The `61.x` tags were SWAT+
  versions.
- On 2025-03-14 (commit `0751437`) the SWAT+ source was replaced with the
  SWIFT source.
- The `swift-history` branch, merged here in `86d484c`, recorded Jeff
  Arnold's SWIFT source snapshots from 2022-03-03 to 2025-03-14.

For the SWIFT 1.0.0 release, which goes with the paper "The Soil and Water
Integrated Flow Tool (SWIFT): Model Development", `main` was rewritten. It
now holds only SWIFT's own history:

- Jeff Arnold's 26 source snapshots (2022-03-03 to 2024-07-17)
- the build, CI and documentation setup
- the citation file
- Mohamed Fawzy Mahmoud's paper code (tag `1.0.0`)
- the later reader for the one-line `hru_exco.swf` layout

The following are on this branch only:

- the SWAT+ commits
- the `61.x` tags
- the `Ames_sub1` test data
- the old `CITATION.cff`, which carried the DOI of SWAT+ 61.0.2

## Where the removed tags pointed

The `61.x` tags were removed from the repository. All of their commits are on
this branch:

| Tag | Commit | Date |
|---|---|---|
| `61.0` | `df07e3f572adc21834f05c6711df3566e0231c2f` | 2024-03-05 |
| `61.0.1` | `5108ef15230e214a1a10aefabf317e2e1731e41d` | 2024-07-08 |
| `61.0.2` | `5f932baf276792c28db0e0d8faa6e8ed30003522` | 2024-08-28 |
| `61.0.2.1` | `7a222b89b14115cc2e317d6c9cfa556ca2d2051d` | 2024-11-06 |
| `61.0.2.2` | `f9b12009b3e8d93bd5fbe2a57d8ff1bc5f0d2eb3` | 2024-11-08 |
| `61.0.2.3` | `370c1a4702f405364936cdd082667dcaad90fda4` | 2024-11-13 |
| `61.0.2.4` | `1c25953fdd5f8d591a9bb963d69d33220e835d8a` | 2024-11-14 |
| `61.0.2.5` | `344efc6c0251c10df62fef18d3bb878869a3cf10` | 2024-11-18 |
| `61.0.2.6` | `d5b086e88129498fd2470794b1ff944bdb438c68` | 2024-12-05 |
| `61.0.2.7` | `7d0c6398af90dfbab55a01f8ede87660b8b38705` | 2024-12-11 |
| `61.0.2.8` | `6dfe431190240958e6f62323d9852aa921964d46` | 2024-12-19 |
| `61.0.2.9` | `b5c414ea0117751a4d3e23fd34471808c0954486` | 2024-12-30 |
| `61.0.2.10` | `0937104378ab7f392a3ee0de9a3cb4f27ccfbe32` | 2025-01-02 |
