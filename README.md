# Purge_Dups

Purge_Dups identifies and removes redundant haplotigs and contig overlaps from de novo genome assemblies.

Purge\_Dups is developed by the [Purge\_Dups project](https://github.com/dfguan/purge_dups). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `purge-dups` · `1.2.6-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/purge-dups/1.2.6-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/purge-dups) and [GHCR](https://github.com/taffish/purge-dups/pkgs/container/purge-dups).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**Purge_Dups 1.2.6** retains the upstream `1.2.5` help banner. Select a program after the TAFFISH launcher.

- **Assembly and sequence tools** include `purge_dups`, `split_fa` and `get_seqs`.
- **Depth and cutoffs** use `pbcstat` and `calcuts`. The short-read helper `ngscstat` is experimental.
- **Configuration** uses `pd_config.py` to generate JSON.

The reference copies of `run_purge_dups.py`, `run_busco`, `run_busco2`, `run_kcm` and `hist_plot.py` require additional software or site configuration. The image excludes the optional runner, read aligners, SAMtools and Matplotlib.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install purge-dups 1.2.6-r1
```

## Quick Start

Start with the assembly FASTA `asm.fa` and an unused `asm.split.fa` path.

```sh
taf-purge-dups-v1.2.6-r1 split_fa asm.fa > asm.split.fa
```

Inspect the split FASTA records in `asm.split.fa`.

## Usage

Show the TAFFISH help:

```bash
taf-purge-dups --help
```

Run the default upstream command, `purge_dups`:

```bash
taf-purge-dups -- -h
taf-purge-dups purge_dups -h
taf-purge-dups purge_dups -2 -T cutoffs -c PB.base.cov asm.split.self.paf > dups.bed
```

Run other packaged upstream commands:

```bash
taf-purge-dups split_fa asm.fa > asm.split.fa
taf-purge-dups pbcstat reads.paf
taf-purge-dups calcuts PB.stat > cutoffs 2> calcuts.log
taf-purge-dups get_seqs -e -p purged dups.bed asm.fa
taf-purge-dups ngscstat -h
taf-purge-dups pd_config.py --help
```

### Typical Manual Pipeline

Purge_Dups expects PAF alignments and coverage files prepared by an aligner.
This app intentionally keeps those tools explicit instead of hiding them inside
the wrapper.

```bash
# 1. Align long reads to the assembly with minimap2.
minimap2 -x map-pb asm.fa reads.fq.gz > reads.paf

# 2. Compute depth statistics and cutoffs.
taf-purge-dups pbcstat reads.paf
taf-purge-dups calcuts PB.stat > cutoffs 2> calcuts.log

# 3. Prepare a split assembly and self-alignment PAF.
taf-purge-dups split_fa asm.fa > asm.split.fa
minimap2 -x asm5 -DP asm.split.fa asm.split.fa > asm.split.self.paf

# 4. Call duplicated intervals and write purged primary/haplotig FASTA files.
taf-purge-dups purge_dups -2 -T cutoffs -c PB.base.cov asm.split.self.paf > dups.bed
taf-purge-dups get_seqs -e -p purged dups.bed asm.fa
```

Expected files include `PB.stat`, `PB.base.cov`, `cutoffs`, `dups.bed`,
`purged.purged.fa`, and `purged.hap.fa`.

### TAFFISH help

```sh
taf-purge-dups-v1.2.6-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/purge-dups/1.2.6-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

Inputs include an assembly FASTA, PAF alignments and coverage data. Duplicate intervals are reported as BED-like text on standard output. The two sequence outputs share a prefix and end in `.purged.fa` and `.hap.fa`.

## Technical Details

Release: [v1.2.6-r1](https://github.com/taffish/purge-dups/tree/v1.2.6-r1) · [Package manifest](https://github.com/taffish/purge-dups/blob/a51ceb0ed6373e46c0e4054894611c96106f7cc7/taffish.toml) · Image: `ghcr.io/taffish/purge-dups:1.2.6-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [Purge_Dups](https://github.com/dfguan/purge_dups), a
genome assembly curation toolkit for identifying haplotigs and contig overlaps
from read-depth and self-alignment evidence.

This package tracks upstream tag `v1.2.6` and publishes the TAFFISH command
`taf-purge-dups`.

</details>

<details>
<summary>Packaged Commands</summary>

| Command | Purpose |
| --- | --- |
| `purge_dups` | detect haplotigs and contig overlaps from PAF plus optional coverage |
| `split_fa` | split or coordinate-label FASTA records |
| `pbcstat` | compute long-read coverage histogram and base coverage from PAF |
| `calcuts` | infer or set coverage cutoffs from `PB.stat`-like histograms |
| `get_seqs` | extract purged primary and haplotig FASTA records |
| `ngscstat` | upstream experimental short-read BAM coverage helper |
| `pd_config.py` | generate upstream JSON config files |

</details>

<details>
<summary>Boundaries</summary>

Packaged:

- Core Purge_Dups C executables built from upstream `v1.2.6`.
- `pd_config.py`, which only needs Python 3 and standard library modules.
- Upstream README, license, pipeline image, and script copies for reference.

Not packaged:

- `minimap2`, `bwa`, `samtools`, BUSCO, KMC, KAT, matplotlib, or the optional
  `dfguan/runner` Python package.
- A complete `run_purge_dups.py` farm/HPC execution environment.
- Validation databases or project-specific assembly/read data.

The upstream scripts `run_purge_dups.py`, `run_busco`, `run_busco2`,
`run_kcm`, and `hist_plot.py` are preserved inside
`/opt/purge-dups/share/scripts` for users who want to adapt them manually, but
they are not put on the stable command path because they depend on
site-specific HPC, plotting, validation, or external-tool setup.

`ngscstat` is included because upstream builds it, but upstream documents the
short-read workflow as not fully tested. Treat it as an advanced helper rather
than the primary recommended path.

</details>

<details>
<summary>Version Note</summary>

The package version and upstream tag are `1.2.6`. The `src/version.h` file in
upstream tag `v1.2.6` still defines the runtime macro as `1.2.5`, so
`purge_dups -h` prints `Version: 1.2.5`. The Dockerfile and smoke tests record
this exact behavior so the mismatch is visible and reproducible.

</details>

<details>
<summary>Metadata</summary>

- Upstream: <https://github.com/dfguan/purge_dups>
- Release: <https://github.com/dfguan/purge_dups/releases/tag/v1.2.6>
- Upstream license: MIT
- TAFFISH app license: Apache-2.0
- Image: `ghcr.io/taffish/purge-dups:1.2.6-r1`
- Platforms: `linux/amd64`, `linux/arm64`

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

### Citation

Guan et al. 2020, Identifying and removing haplotypic duplication in primary
genome assemblies.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
