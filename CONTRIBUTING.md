# Contributing to Kairyu Compute

Thank you for helping improve scientific software efficiency and portability. Because Kairyu Compute prioritizes scientific correctness and upstream integration, contributions follow strict verification and data-safety rules.

## Before you open an issue or pull request

1. **Never share restricted data**: Do not attach unpublished BAM, CRAM, FASTQ, VCF, SNF, or human-subject datasets, credentials, or internal host paths. Use public benchmarks or small synthetic test cases.
2. **Verify upstream first**: Check whether the issue exists in the pinned upstream release and whether an upstream fix already exists.
3. **Preserve upstream licenses**: Keep original copyright headers and license files intact. Do not introduce incompatible third-party code.

## Pull request requirements

Every technical pull request must include:

- A clear problem definition and target bottleneck measurement.
- Differential correctness evidence proving scientific equivalence (or an explicit scope explanation for bug fixes).
- Reproducible performance or memory measurements with hardware, OS, and dataset details.
- A summary of regression risks, platform limits, and license provenance.
- A `Signed-off-by` trailer on every commit certifying the Developer Certificate of Origin (`git commit -s`; see `DCO.md`).

## Best-effort review

Maintenance and reviews are provided on a best-effort basis without guaranteed turnaround times.
