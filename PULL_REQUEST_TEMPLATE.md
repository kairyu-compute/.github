## Problem definition

- Target repository and upstream version/commit:
- Summary of bug, bottleneck, or compatibility gap:

## Implementation rationale

- Root cause and mechanism:
- Why this is the lowest-complexity intervention:

## Correctness evidence

- [ ] Unit and edge-case tests pass (`pytest`)
- [ ] Differential scientific equivalence verified against pinned upstream baseline (describe datasets and comparator output)
- [ ] Native sanitizers (ASan/UBSan) pass if C/C++/Cython code changed

## Benchmark evidence

- Hardware, OS, CPU architecture, storage tier, and thread/memory settings:
- Repeated-run (`N >= 3`) wall time, CPU time, and OS-labeled memory metric (`phys_footprint`, `PSS`, or `RSS`):

## Regression risks and limits

- Known edge cases, platform limits, or pure-Python/scalar fallbacks:

## License, provenance, and data safety

- [ ] Upstream license and third-party notices preserved intact
- [ ] Every commit includes a DCO `Signed-off-by` line (`git commit -s`)
- [ ] Contains zero unpublished genomic data, PII, credentials, or internal host paths
