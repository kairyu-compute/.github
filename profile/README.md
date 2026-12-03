# Kairyu Compute (<span lang="ja">海流</span>)

**Resource-efficient, upstream-compatible flavors of established bioinformatics software.**

Kairyu Compute is a non-commercial research initiative focused on reducing the computational and memory requirements of established scientific software.

We develop, validate, and maintain compatible downstream flavors of existing bioinformatics applications, with particular attention to resource-constrained execution and modern processor architectures.

The original upstream projects remain the authoritative sources for their respective scientific methods. Kairyu preserves their attribution, licensing requirements, and scientific behavior within explicitly tested compatibility contracts.

Where appropriate, we contribute independently validated improvements to upstream maintainers. Downstream distributions are maintained according to demonstrated research needs, available resources, and community participation.

Kairyu does not seek to replace the original software projects or establish a competing scientific software standard.

## Three technical layers and Kairyu Bio molecular suites

- **Kairyu Bio**: Application-specific compatible flavors organized into three molecular suites with explicit CLI and repository prefixes, while retaining animal-group breed names as internal `codename` metadata (`37` active CI-verified release candidates across `Kairyu-DNA` and `Kairyu-Prot`, plus planned `Kairyu-RNA` and `Kairyu-Prot` roadmaps):
  - **`Kairyu-DNA` (`kd-*`, internal taxonomy `Canidae`, `36` active CI-verified packages + `1` held reference)**: Covers core genomics (`10`), genome annotation (`10`), long-read assembly and Hi-C scaffolding (`3`), polishing, reference scaffolding, and completeness (`3`), comparative genomics and synteny (`3`), short-read QC, mapping, and variant calling/benchmarking (`4`), and metagenomics and short-read assembly (`3`), paired with a verified 3-patch upstream series for `Dfam-consortium/RMBlast 3.1.0` (`CC0-1.0` Rust port). `kd-Red` (codename `SamoyedMask`) remains strictly held as a research reference pending explicit upstream repository license confirmation.
  - **`Kairyu-RNA` (`kr-*`, internal taxonomy `Felidae`, `8` planned packages)**: Resolving complex transcriptional patterns (provisional flagship `kr-Trinity` / `CalicoRNA`, plus `kr-STAR` / `SiameseMap`, `kr-Salmon` / `LynxQuant`, `kr-StringTie` / `BengalTie`, `kr-IsoQuant` / `BobtailLR`, `kr-featureCounts` / `TabbyCount`, `kr-TransDecoder` / `MaineORF`, and research-only `kr-rMATS-turbo` / `JaguarSplice`).
  - **`Kairyu-Prot` (`kp-*`, internal taxonomy `Aves`, `1` active + `7` planned packages)**: Anchored by first active CI-verified release candidate `kp-MMseqs2` (codename `HarrierCluster`, shared across protein and translated/nucleotide DNA search) alongside provisional flagships `kp-HMMER` / `OwlHMM` and `kp-InterProScan` / `KestrelDomain`, provisional `kp-DIAMOND` / `ApusAlign`, `kp-Foldseek` / `HeronFold`, `kp-eggNOG-mapper` / `RavenGO`, and research-only `kp-SignalP` / `KitePeptide` and `kp-DeepTMHMM` / `CraneTopo`.
- **Kairyu Core** *(no animal branding)*: Standalone dual-licensed (`MIT OR Apache-2.0`) 3-crate workspace `kairyu-core 0.1.0rc1` (`kairyu-mem-budget` with C-ABI staticlib, `kairyu-bam-io`, `kairyu-faidx-io`) with zero `libhts` linkage, extracted under the Two-Consumer Rule and CI-verified across macOS ARM64, Linux ARM64, and Linux x86-64.
- **Kairyu Lab** *(no animal branding)*: Validation contracts, five-evidence qualification (`Correctness`, `Time`, `Memory`, `I/O`, `Portability`), `8 / 16 / 32 / 64 GiB` resource-frontier benchmarks, and upstream patch tracking.

Unstarted package names remain provisional; inclusion in research surveys does not imply redistribution rights for academically restricted or unlicensed upstream tools.

## Active release candidates (`36` `Kairyu-DNA` + `1` `Kairyu-Prot` + `Kairyu Core 0.1.0rc1`)

| Package (`kd-*` / `kp-*`) | Internal codename | Upstream origin | License | macOS ARM64 | Linux ARM64 & x86-64 CI | Public release |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `kd-Sniffles2 0.2.0rc1` | `LagottoSV` | Sniffles2 `v2.8.1` | `MIT` | GIAB real-data & RC verified | Build & parity verified | Open-source RC |
| `kd-WhatsHap 0.2.0rc1` | `ShibaHap` | WhatsHap `v2.8` | `MIT` | GIAB real-data & CI verified | Build & parity verified | Open-source RC |
| `kd-mosdepth 0.1.0rc1` | `CorgiCov` | mosdepth `v0.3.15` | `MIT` | GIAB real-data & CI verified | Build & `mosdepth` parity verified | Open-source RC |
| `kd-pyfaidx 0.1.0rc3` | `KaiIndex` | pyfaidx `v0.9.3` | `BSD-3-Clause` | GRCh38 `chr1` & CI verified | Build & parity verified | Open-source RC |
| `kd-BEDTools 0.1.0rc1` | `SheltieBed` | BEDTools `v2.31.1` | `MIT` | Local RC & CI verified | Build & parity verified | Open-source RC |
| `kd-SeqKit 0.1.0rc1` | `KishuSeq` | SeqKit `v2.14.0` | `MIT` | Local RC & CI verified | Build & parity verified | Open-source RC |
| `kd-SAMtools 0.1.0rc1` | `CollieBAM` | SAMtools `1.25` | `MIT` | GIAB real-data & CI verified | Build & parity verified | Open-source RC |
| `kd-BCFtools 0.1.0rc1` | `AkitaVCF` | BCFtools `1.25` (non-GSL) | `MIT` | GIAB real-data & CI verified | Build & parity verified | Open-source RC |
| `kd-minimap2 0.1.0rc1` | `WhippetMap` | minimap2 `v2.31` | `MIT` | GIAB real-data & CI verified | Build & parity verified | Open-source RC |
| `kd-Flye 0.1.0rc1` | `HuskyAsm` | Flye `2.9.7` | `BSD-3-Clause` | Local RC & CI verified | Build & parity verified | Open-source RC |
| `kd-GffRead 0.1.0rc1` | `SpitzGFF` | GffRead `v0.12.9` | `MIT` (`gclib` `Artistic-2.0`) | GRCm39 real-data & CI verified | Build & parity verified | Open-source RC |
| `kd-miniprot 0.1.0rc1` | `VizslaProt` | miniprot `v0.18` | `MIT` | GRCm39/CAST real-data & CI verified | Build & parity verified | Open-source RC |
| `kd-Liftoff 0.1.0rc1` | `DingoLift` | Liftoff `1.6.3` | `GPL-3.0-only` | GRCm39/CAST/DBA & CI verified | Build & parity verified | Open-source RC |
| `kd-Prodigal 0.1.0rc1` | `TervurenCDS` | Prodigal `v2.6.3` | `GPL-3.0-or-later` | Local RC & CI verified | Build & parity verified | Open-source RC |
| `kd-TRF 0.1.0rc1` | `TollerTR` | TRF `v4.09.1` | `AGPL-3.0-or-later` | Local RC & CI verified | Build & parity verified | Open-source RC |
| `kd-AUGUSTUS 0.1.0rc1` | `BriardGene` | AUGUSTUS `v3.6.0` | `Artistic-1.0` | Local RC & CI verified | Build & parity verified | Open-source RC |
| `kd-RepeatMasker 0.1.0rc2` | `PumiMask` | RepeatMasker `v4.2.6` | `OSL-2.1` | Local RC & CI verified | Build & parity verified | Open-source RC |
| `kd-RepeatModeler 0.1.0rc2` | `MudiRepeat` | RepeatModeler `2.0.9` | `OSL-2.1` | Local RC & CI verified | Build & parity verified | Open-source RC |
| `kd-BRAKER4 0.1.0rc2` | `KelpieGene` | BRAKER4 `0.8.1-beta` | `MIT` (GeneMark external) | CI & Snakemake DAG verified | Build & DAG verified | Open-source RC |
| `kd-EDTA 0.1.0rc2` | `KleeKaiTE` | EDTA `v2.3.5` | `GPL-3.0-only` | CI & utility parity verified | Build & utility parity verified | Open-source RC |
| `kd-hifiasm 0.1.0rc1` | `MalamuteAsm` | hifiasm `0.25.0` | `MIT` | GIAB HG002 N=3 & CI verified | Build & GFA parity verified | Open-source RC |
| `kd-YaHS 0.1.0rc1` | `SalukiHiC` | YaHS `v1.2.2` | `MIT` | Quiet-host N=3 & CI verified | Build & AGP/FASTA parity verified | Open-source RC |
| `kd-purge_dups 0.1.0rc1` | `BasenjiPurge` | purge_dups `v1.2.6` | `MIT` | Quiet-host N=3 & CI verified | Build & 8-file parity verified | Open-source RC |
| `kd-Racon 0.1.0rc1` | `PointerPol` | Racon `1.5.0` | `MIT` | Quiet-host N=3 NEON & CI verified | Build & consensus parity verified | Open-source RC |
| `kd-RagTag 0.1.0rc2` | `SetterScaf` | RagTag `v2.1.1` | `MIT` | Full mouse chr19 N=3 & CI verified | Build & AGP/FASTA parity verified | Open-source RC |
| `kd-compleasm 0.1.0rc2` | `SpanielQC` | compleasm `v0.2.10` | `Apache-2.0` | Full mouse chr19 HMMER3 N=3 & CI verified | Build & 29/29 parity verified | Open-source RC |
| `kd-minigraph 0.1.0rc1` | `GreyhoundPG` | minigraph `v0.21` | `MIT` | 3-strain mouse chr19 N=3 & CI verified | Build & GFA/GAF parity verified | Open-source RC |
| `kd-MUMmer4 0.1.0rc1` | `BeagleMUM` | MUMmer4 `v4.0.1` | `Artistic-2.0` | Full mouse chr19 N=3 & CI verified | Build & 19/19 parity verified | Open-source RC |
| `kd-SyRI 0.1.0rc1` | `AiredaleSyn` | SyRI `v1.8.2` | `MIT` | Full mouse chr19 + TAIR10 N=3 & CI verified | Build & 9/9 parity verified | Open-source RC |
| `kd-fastp 0.1.0rc1` | `BorzoiQC` | fastp `v1.4.0` | `MIT` | Quiet-host N=3 & CI verified | Build & 15/15 parity verified | Open-source RC |
| `kd-Truvari 0.1.0rc1` | `WeimaranerSV` | Truvari `v5.5.0` | `MIT` | 10 GIAB v5.0q + mouse N=3 & CI verified | Build & bench/collapse parity verified | Open-source RC |
| `kd-bwa-mem2 0.1.0rc1` | `DobermanMap` | bwa-mem2 `v2.3` | `MIT` | Quiet-host N=3 ARM64 & CI verified | ARM64 + 5-ISA x86-64 parity verified | Open-source RC |
| `kd-Clair3 0.1.0rc1` | `BorderCall` | Clair3 `v2.0.6` | `BSD-3-Clause` | GIAB HG002 C helper N=3 & CI verified | Build & 20/20 parity verified | Open-source RC |
| `kd-Kraken2 0.1.0rc1` | `HeelerTax` | Kraken2 `2.17.2` | `MIT` | Quiet-host N=3 & CI verified | Build & classify/report parity verified | Open-source RC |
| `kd-MEGAHIT 0.1.0rc1` | `KuvaszMeta` | MEGAHIT `1.2.9` | `GPL-3.0-only` | Quiet-host N=3 & CI verified | Build & contig parity verified | Open-source RC |
| `kd-SPAdes 0.1.0rc1` | `ShikokuAsm` | SPAdes `v4.3.0` | `GPL-2.0-only` | Quiet-host N=3 OpenMP & CI verified | Build & contig/scaffold parity verified | Open-source RC |
| `kp-MMseqs2 0.1.0rc1` | `HarrierCluster` | MMseqs2 `20-ae60e` | `MIT` | Quiet-host N=3 & CI verified | Build & 4-workflow parity verified | Open-source RC |
| `kairyu-core 0.1.0rc1` | *(none)* | Kairyu Core (3 crates) | `MIT OR Apache-2.0` | CI & `28/28` tests + C-ABI | CI & C-ABI verified | Open-source RC |

Linux CI (`ubuntu-24.04-arm` and `ubuntu-24.04`) verifies compilation, wheel or binary packaging, coexistence, and differential parity across all `38` public software repositories (`37` RCs + `kairyu-core`). Dedicated bare-metal Linux `x86-64` qualification (`Intel Xeon E5-1630 v3`, `Ubuntu 26.04.1 LTS`, `Linux 7.0`, `linux_proc_pss_rss`) verified quiet-host `N = 3` performance and `0`-diff parity for all `37` tools, `35/35` chained E2E stages, and live enforced `cgroup v2` (`MemorySwapMax=0`) `8 GiB` and `16 GiB` survival across all `17` real-data mammalian tools (`32 GiB` verified across all `37` tools). Bare-metal Linux `arm64` server throughput and `64 GiB` tiers remain planned milestones.

## Contribute and governance

- Review [CONTRIBUTING.md](../CONTRIBUTING.md), [DCO.md](../DCO.md), and [MAINTENANCE.md](../MAINTENANCE.md) before opening an issue or pull request, and never upload unpublished genomic data or credentials.
- Each repository preserves its upstream license and full author attribution. Operating as an open-source research initiative carries no endorsement by original upstream authors.

Project website: `https://kairyu-compute.github.io/`
