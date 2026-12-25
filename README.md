# RNA-seq HPC Pipeline Benchmark

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Nextflow](https://img.shields.io/badge/Nextflow-24.04.2-23aa62.svg)](https://www.nextflow.io/)
[![Python](https://img.shields.io/badge/Python-3-3776AB.svg)](results/plot_benchmark.py)
[![Scheduler](https://img.shields.io/badge/Scheduler-PBS-blue.svg)](scripts/)

Nextflow on NUS HPC reduced mean wall-clock time for this 6-sample bulk RNA-seq pipeline from **20796 s** (1-thread serial) to **843 s** (48 cores), a **24.7×** speedup.

## Wall-clock comparison

All times below are the 3-run means recorded in [`results/summary.txt`](results/summary.txt). Speedup is mean L1 serial time divided by the method mean.

| Method | Cores / threads | Mean wall time | Std. dev. | Speedup vs L1 |
|--------|-----------------|----------------|-----------|---------------|
| L1 serial | 1 thread | 20796 s (5.8 h) | 542 s | 1.0× |
| L2 multicore serial | 8 threads | 4571 s | 347 s | 4.6× |
| Nextflow | 24 cores | 1339 s | 36 s | 15.5× |
| Bash sample-parallel | 24 cores | 1261 s | 52 s | 16.5× |
| Nextflow + `scratch` | 24 cores | 1134 s | 60 s | 18.3× |
| **Nextflow** | **48 cores** | **843 s (14.1 min)** | **32 s** | **24.7×** |
| GenomeLoad (Atlas9) | 24 cores | 8875 s | 3267 s | 2.3× |

![Benchmark runtime and speedup](results/benchmark_plot.png)

![Optimization roadmap](results/optimization_roadmap.png)

## Workflow and HPC execution

Serial L1/L2 jobs run FastQC, then the same core stages used by Nextflow. The Nextflow pipeline in [`nextflow/main.nf`](nextflow/main.nf) starts at fastp.

```mermaid
flowchart TD
    subgraph input [Inputs on NFS]
        FASTQ["Paired FASTQ<br/>6 SRR samples"]
        REF["GRCh38 primary assembly FASTA<br/>Ensembl 109 GTF"]
        IDX["STAR genome index"]
    end

    subgraph pbs [NUS HPC PBS job]
        QSUB["qsub: 1 node<br/>8 / 24 / 48 ncpus"]
    end

    subgraph serial [L1 / L2 serial scripts]
        FQC["FastQC"]
        FP1["fastp"]
        ST1["STAR align + sort"]
        IX1["samtools index"]
        FC1["featureCounts"]
        FQC --> FP1 --> ST1 --> IX1 --> FC1
    end

    subgraph nf [Nextflow DSL2 local executor]
        CFG["nextflow.config<br/>executor=local, cpus=24<br/>queueSize=6, scratch=true<br/>STAR_ALIGN maxForks=3"]
        FP2["FASTP"]
        ST2["STAR_ALIGN"]
        IX2["SAMTOOLS_INDEX"]
        FC2["FEATURECOUNTS"]
        CFG --> FP2
        FP2 --> ST2 --> IX2 --> FC2
    end

    FASTQ --> QSUB
    REF --> IDX
    IDX --> ST1
    IDX --> ST2
    QSUB --> serial
    QSUB --> nf
```

`STAR --sjdbOverhang 149` is set in [`scripts/00_build_star_index.pbs`](scripts/00_build_star_index.pbs). Reads are stored as split `_1.fastq` / `_2.fastq` pairs.

## Dataset and software

| Item | Value in this repository |
|------|--------------------------|
| Samples | `SRR24949775`, `SRR24949778`, `SRR24949781`, `SRR24949786`, `SRR24949787`, `SRR24949788` |
| Download | SRA Toolkit `fasterq-dump --split-files` |
| Reference FASTA | `Homo_sapiens.GRCh38.dna.primary_assembly.fa` |
| Annotation | `Homo_sapiens.GRCh38.109.gtf` |
| Working paths | `/scratch/e1546946/phm5004/` |

| Tool | Module loaded by the scripts |
|------|------------------------------|
| FastQC | `FastQC/0.12.1-Java-11` |
| fastp | `fastp/0.23.2-GCC-11.3.0` |
| STAR | `STAR/2.7.11b-GCC-11.3.0` (index build: `STAR/2.7.11b-GCC-12.3.0`) |
| SAMtools | `SAMtools/1.16.1-GCC-11.3.0` |
| featureCounts | `Subread/2.0.4-GCC-11.3.0` |
| Nextflow | `Nextflow/24.04.2` |
| SRA Toolkit | `SRA-Toolkit/3.0.10-gompi-2023a` |

PBS project in the job scripts: `personal-e1546946`.

## Benchmark design

| Level | Script | What changes |
|-------|--------|--------------|
| L1 serial | [`scripts/04_serial_level1.pbs`](scripts/04_serial_level1.pbs) | One sample at a time; 1 thread per step; includes FastQC |
| L2 multicore serial | [`scripts/05_serial_level2.pbs`](scripts/05_serial_level2.pbs) | One sample at a time; 8 threads per step; includes FastQC |
| Nextflow 24-core | [`scripts/06_nextflow_level3.pbs`](scripts/06_nextflow_level3.pbs) | Sample-level parallelism via [`nextflow/main.nf`](nextflow/main.nf) |
| Nextflow scratch | [`scripts/08_nf_scratch.pbs`](scripts/08_nf_scratch.pbs) | Same pipeline; [`nextflow/nextflow.config`](nextflow/nextflow.config) sets `scratch = true` |
| Bash parallel | [`scripts/08_bash_parallel.pbs`](scripts/08_bash_parallel.pbs) | 6-way fastp; STAR in two batches of 3 × 8 threads |
| Nextflow 48-core | [`scripts/run_nf.pbs`](scripts/run_nf.pbs) | Same `main.nf`; PBS request `ncpus=48:mem=200gb` |
| GenomeLoad | [`scripts/07_genomeload.pbs`](scripts/07_genomeload.pbs) | STAR `--genomeLoad LoadAndExit` / `LoadAndKeep`; summary labels these runs Atlas9 |

Nextflow process settings in `main.nf`: fastp `-w 8`, STAR `--runThreadN 8`, `samtools index -@ 8`, featureCounts `-T 8`. `nextflow/main_L3b.nf` is identical to `main.nf`. [`nextflow/main_genomeload.nf`](nextflow/main_genomeload.nf) is a separate GenomeLoad variant (4 threads; STAR `maxForks 6`).

### PBS resource requests

| Job script | `ncpus` | `mem` | `walltime` |
|------------|---------|-------|------------|
| `04_serial_level1.pbs` | 8 | 45gb | 16:00:00 |
| `05_serial_level2.pbs` | 8 | 40gb | 08:00:00 |
| `06_nextflow_level3.pbs` | 24 | 200gb | 04:00:00 |
| `08_nf_scratch.pbs` | 24 | 200gb | 04:00:00 |
| `08_bash_parallel.pbs` | 24 | 166gb | 04:00:00 |
| `run_nf.pbs` | 48 | 200gb | 24:00:00 |
| `07_genomeload.pbs` | 24 | 100gb | 04:00:00 |

## Recorded 3-run times

Source: [`results/summary.txt`](results/summary.txt).

| Method | Run 1 | Run 2 | Run 3 | Mean | SD |
|--------|-------|-------|-------|------|----|
| L1 serial (1T) | 20239 s | 20830 s | 21320 s | 20796 s | 542 s |
| L2 multicore (8T) | 4171 s | 4840 s | 4702 s | 4571 s | 347 s |
| Nextflow 24-core | 1308 s | 1380 s | 1328 s | 1339 s | 36 s |
| Nextflow 48-core | 861 s | 864 s | 803 s | 843 s | 32 s |
| Nextflow scratch 24-core | 1203 s | 1092 s | 1108 s | 1134 s | 60 s |
| Bash parallel 24-core | 1321 s | 1241 s | 1222 s | 1261 s | 52 s |
| GenomeLoad Atlas9 | 5692 s | 12200 s | 8734 s | 8875 s | 3267 s |

## Per-step timings from complete logs

### L1 serial run 1 — [`results/timing_level1.txt`](results/timing_level1.txt)

Wall time **20239 s** on node `CN-006`. Step times below are sums across the 6 samples.

| Step | Sum across samples |
|------|--------------------|
| FastQC | 1689 s |
| fastp | 1650 s |
| STAR | 16289 s |
| samtools index | 264 s |
| featureCounts | 347 s |

### L2 serial run 1 — [`results/timing_level2.txt`](results/timing_level2.txt)

Wall time **4171 s**. STAR sum across samples: **2747 s** (16289 / 2747 ≈ 5.9× versus L1 run 1 STAR).

| Step | Sum across samples |
|------|--------------------|
| FastQC | 891 s |
| fastp | 398 s |
| STAR | 2747 s |
| samtools index | 52 s |
| featureCounts | 82 s |

### Bash parallel run 3 — [`results/timing_parallel.txt`](results/timing_parallel.txt)

Wall time **1222 s** on node `GN-A40-027`.

| Step | Time |
|------|------|
| fastp (6 parallel) | 124 s |
| STAR batch 1 | 578 s |
| STAR batch 2 | 480 s |
| samtools index | 15 s |
| featureCounts | 22 s |

### Nextflow scratch trace — [`results/trace_nf_scratch.txt`](results/trace_nf_scratch.txt)

This trace is one completed 6-sample run. Process wall spans are first submit to last completion. STAR ran as two waves of 3 because `maxForks = 3`.

| Process | Tasks | Wall span | Longest task |
|---------|-------|-----------|--------------|
| FASTP | 6 | 211 s | 3 min 31 s |
| STAR_ALIGN | 6 | 992 s | 9 min 7 s (547 s) |
| SAMTOOLS_INDEX | 6 | 473 s | 37.5 s |
| FEATURECOUNTS | 6 | 457 s | 29.8 s |

The 547 s STAR figure is the longest single STAR task, not the full alignment stage.

## Result-file notes

These notes describe the files as committed; they do not replace [`results/summary.txt`](results/summary.txt).

- Complete wall-clock logs in the tree: L1 run 1 (`20239 s`), L2 run 1 (`4171 s`), L2 run 3 (`4702 s`), bash parallel (`1222 s`).
- [`results/timing_level1_run2.txt`](results/timing_level1_run2.txt), [`results/timing_level1_run3.txt`](results/timing_level1_run3.txt), and [`results/timing_level2_run2.txt`](results/timing_level2_run2.txt) contain interrupted jobs that were resumed (`Run2b` / `Run3b`). Their final `ALL DONE` lines are resume-segment times, not full 6-sample walls.
- [`results/timing_level3.txt`](results/timing_level3.txt) records `228 s` and [`results/timing_level3_24core.txt`](results/timing_level3_24core.txt) records `384 s`. [`results/trace_level3.txt`](results/trace_level3.txt) shows FASTP tasks of about `1.3 s` and STAR tasks of about `3 min 17 s`, which is consistent with reused intermediates rather than a cold 6-sample run. The 3-run Nextflow means used above come from `summary.txt`.
- [`results/timing_genomeload.txt`](results/timing_genomeload.txt) is a failed GenomeLoad attempt on node `CN-017` (`FATAL: GenomeLoad failed, aborting`) after a `161 s` fastp step.
- Serial L1/L2 pipelines include FastQC. Nextflow `main.nf` does not. Compare methods with that stage difference in mind.
- `nextflow.config` sets `executor.cpus = 24` even when `run_nf.pbs` requests 48 CPUs.

## Repository structure

```
.
├── LICENSE
├── README.md
├── .gitignore
├── scripts/
│   ├── 00_build_star_index.pbs
│   ├── 01_download_one_sample.pbs
│   ├── 02_test_one_sample.pbs
│   ├── 03_download_all_samples.pbs
│   ├── 04_serial_level1.pbs
│   ├── 04_serial_level1_run2.pbs
│   ├── 04_serial_level1_run2b.pbs
│   ├── 04_serial_level1_run3.pbs
│   ├── 04_serial_level1_run3b.pbs
│   ├── 05_serial_level2.pbs
│   ├── 05_serial_level2_run2.pbs
│   ├── 05_serial_level2_run2b.pbs
│   ├── 05_serial_level2_run3.pbs
│   ├── 06_nextflow_level3.pbs
│   ├── 07_genomeload.pbs
│   ├── 08_bash_parallel.pbs
│   ├── 08_nf_scratch.pbs
│   ├── redownload_775.pbs
│   ├── redownload_all.pbs
│   ├── run_nf.pbs
│   └── test_gpu.pbs
├── nextflow/
│   ├── main.nf
│   ├── main_L3b.nf
│   ├── main_genomeload.nf
│   └── nextflow.config
└── results/
    ├── summary.txt
    ├── timing_*.txt
    ├── trace_level3.txt
    ├── trace_nf_scratch.txt
    ├── plot_benchmark.py
    ├── benchmark_plot.png
    └── optimization_roadmap.png
```

## Quick Start

These jobs were written for NUS HPC PBS. Every script hard-codes `/scratch/e1546946/phm5004`. Change `BASE`, Nextflow `params`, and the trace path before running on another account or filesystem.

```bash
git clone https://github.com/TLDDODO/rnaseq-hpc-benchmark.git
cd rnaseq-hpc-benchmark

# 1. Download the six paired-end runs
qsub scripts/redownload_all.pbs

# 2. Place the GRCh38 FASTA and Ensembl 109 GTF at the paths in
#    scripts/00_build_star_index.pbs, then build the STAR index
qsub scripts/00_build_star_index.pbs

# 3. Optional: one-sample smoke test
qsub scripts/02_test_one_sample.pbs

# 4. Benchmark jobs
qsub scripts/04_serial_level1.pbs      # L1 serial baseline
qsub scripts/05_serial_level2.pbs      # L2 8-thread serial
qsub scripts/06_nextflow_level3.pbs    # Nextflow 24-core
qsub scripts/08_nf_scratch.pbs         # Nextflow scratch 24-core
qsub scripts/08_bash_parallel.pbs      # Bash sample-parallel 24-core
qsub scripts/run_nf.pbs                # Nextflow 48-core
qsub scripts/07_genomeload.pbs         # STAR GenomeLoad
```

Regenerate the runtime figure after installing matplotlib and numpy. [`results/plot_benchmark.py`](results/plot_benchmark.py) currently writes to `/scratch/e1546946/phm5004/results/benchmark_plot.png`.

```bash
python3 results/plot_benchmark.py
```

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Yu Chen.
