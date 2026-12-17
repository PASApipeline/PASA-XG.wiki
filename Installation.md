# Installation

PASA-XG is a Python package (Python 3.10 or later) that calls a few external tools.

| Requirement | Version (tested) | Used for |
|---|---|---|
| PASA-XG | this repository | the pipeline |
| [pytransdecoder](https://pypi.org/project/pytransdecoder/) | 0.2.1 or later | coding regions (installed with PASA-XG) |
| [LRAA](https://github.com/MethodsDev/LongReadAlignmentAssembler) | **v0.51.1 or later** (needs `--pasa_mode` and `--preassembled_input`) | isoform assembly and quantification |
| [minimap2](https://github.com/lh3/minimap2) | 2.28 | alignment (not needed with `--bam` or `--isoforms_gtf`) |
| [samtools](https://www.htslib.org/) | 1.24 | genome index, BAM handling |
| [DIAMOND](https://github.com/bbuchfink/diamond) | optional | homology evidence (`--homology_proteins`) |

A Docker image with everything included, and bioconda packages, are in preparation.

## PASA-XG

```bash
git clone https://github.com/PASApipeline/PASA-XG.git
cd PASA-XG
pip install .          # or: pip install -e .  (editable, for development)
pasa-xg --version
```

This installs the `pasa-xg` command and its Python dependencies (pysam, pandas, pyarrow, biopython, pytransdecoder).

minimap2, samtools and DIAMOND can come from conda:

```bash
conda install -c conda-forge -c bioconda minimap2 samtools diamond
```

## LRAA

PASA-XG runs the command `LRAA` (from `PATH`). To use another command, set `$PASA_XG_LRAA` or pass `--lraa_cmd`. LRAA can be installed from its repository (see the [LRAA wiki](https://github.com/MethodsDev/LongReadAlignmentAssembler/wiki)), or run from its public Docker image, `us-central1-docker.pkg.dev/methods-dev-lab/lraa/lraa:0.51.1` (`:latest` is the current release).

To run LRAA from the image, put a small wrapper on your `PATH` and point PASA-XG at it. With Docker:

```bash
#!/bin/bash
# LRAA from its Docker image. The run directory must be under a mounted path.
exec docker run --rm -u $(id -u):$(id -g) -v /data:/data -w "$PWD" \
  us-central1-docker.pkg.dev/methods-dev-lab/lraa/lraa:0.51.1 LRAA "$@"
```

With Apptainer or Singularity (pull once with `apptainer pull lraa_0.51.1.sif docker://us-central1-docker.pkg.dev/methods-dev-lab/lraa/lraa:0.51.1`):

```bash
#!/bin/bash
exec apptainer exec -B /data --pwd "$PWD" /path/to/lraa_0.51.1.sif LRAA "$@"
```

Then:

```bash
export PASA_XG_LRAA=/path/to/lraa_wrapper.sh
```

PASA-XG calls `LRAA --version` and records the answer: a change of LRAA version reruns the assembly on the next run (see [resuming](Pipeline-Stages#resuming-and-caching)).

## Check the installation

```bash
pip install -e ".[dev]"
pytest tests            # unit tests; no external tools needed
```

Then run the [quick start](Quick-Start), which uses every tool.
