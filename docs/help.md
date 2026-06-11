taf-purge-dups 1.2.6-r1

Purge_Dups command-line runtime for detecting haplotigs and contig overlaps
in de novo genome assemblies from read-depth and self-alignment evidence.

Usage:
  taf-purge-dups [TAF-APP-OPTION]
  taf-purge-dups -- [OPTION-LEADING-PURGE_DUPS-ARGS...]
  taf-purge-dups purge_dups [PURGE_DUPS-ARGS...]
  taf-purge-dups pbcstat [PBCSTAT-ARGS...]
  taf-purge-dups calcuts [CALCUTS-ARGS...]
  taf-purge-dups get_seqs [GET_SEQS-ARGS...]

Wrapper options:
  --help, --version, --compile, and -- are handled by TAFFISH.

Default upstream command:
  purge_dups

Upstream help:
  taf-purge-dups -- -h
  taf-purge-dups purge_dups -h
  taf-purge-dups split_fa -h
  taf-purge-dups pbcstat -h
  taf-purge-dups calcuts -h
  taf-purge-dups get_seqs -h
  taf-purge-dups ngscstat -h

Core manual pipeline:
  1. Align long reads to the primary assembly with minimap2 and write PAF.
     minimap2 -x map-pb asm.fa reads.fq.gz > reads.paf

  2. Build coverage statistics and choose cutoffs.
     taf-purge-dups pbcstat reads.paf
     taf-purge-dups calcuts PB.stat > cutoffs 2> calcuts.log

  3. Split the assembly and make a self-alignment PAF outside this app.
     taf-purge-dups split_fa asm.fa > asm.split.fa
     minimap2 -x asm5 -DP asm.split.fa asm.split.fa > asm.split.self.paf

  4. Detect duplicated intervals and extract primary/haplotig sequences.
     taf-purge-dups purge_dups -2 -T cutoffs -c PB.base.cov asm.split.self.paf > dups.bed
     taf-purge-dups get_seqs -e -p purged dups.bed asm.fa

Packaged commands:
  purge_dups     detect haplotigs and overlaps from PAF plus optional coverage
  split_fa       split or coordinate-label FASTA sequences
  pbcstat        compute PacBio/long-read depth files from PAF
  calcuts        infer or set depth cutoffs from PB.stat-like histograms
  get_seqs       write purged primary contigs and haplotig sequences
  ngscstat       experimental upstream short-read BAM depth helper
  pd_config.py   generate upstream JSON config files

Inputs and outputs:
  pbcstat writes PB.stat, PB.base.cov, and PB.cov.wig in the working
  directory or in the directory selected with -O.
  calcuts reads a coverage histogram such as PB.stat and writes cutoff values.
  purge_dups reads self-alignment PAF and writes duplicate intervals to stdout.
  get_seqs reads the duplicate BED-like output plus FASTA and writes
  <prefix>.purged.fa and <prefix>.hap.fa.

Boundaries:
  This app packages the core Purge_Dups C command-line tools and pd_config.py.
  It does not bundle minimap2, bwa, samtools, BUSCO, KMC, KAT, matplotlib, or
  the optional upstream runner package. Use separate TAFFISH apps or explicit
  host paths for those tools when building a full assembly-curation workflow.
  Upstream scripts run_purge_dups.py, run_busco, run_busco2, run_kcm, and
  hist_plot.py are preserved under /opt/purge-dups/share/scripts for reference,
  but are not advertised as stable commands because they require site-specific
  HPC, validation, plotting, or external-tool setup.
  ngscstat is included because upstream builds it, but upstream documents the
  short-read path as not fully tested.
  Smoke tests use tiny synthetic fixtures and do not validate biological
  purging quality or assembly curation decisions.

Version note:
  The TAFFISH package tracks upstream tag v1.2.6. The upstream source file
  src/version.h in that tag still reports 1.2.5, so purge_dups -h prints
  "Version: 1.2.5". This app records and tests that real runtime behavior.

Container:
  image: ghcr.io/taffish/purge-dups:1.2.6-r1
  platforms: linux/amd64, linux/arm64
  build: source tag v1.2.6, commit e2a94b67a5f363088486d31686fbed8ac602530a

Upstream:
  source:  https://github.com/dfguan/purge_dups
  docs:    https://github.com/dfguan/purge_dups#readme
  release: https://github.com/dfguan/purge_dups/releases/tag/v1.2.6
  license: MIT
