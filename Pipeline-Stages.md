# Pipeline stages, run directory and resuming

## Stages

```
genome ─┬─ prep ── align ── assemble ── isoforms ── coding ─┬─ annot_update ─┐
annot ──┘          (minimap2)  (LRAA)               (pyTD)   └─ gene_models ──┴─ report
```

| Stage | Directory | What it does | Main files |
|---|---|---|---|
| `prep` | `00_prep/` | Indexes the genome (faidx; minimap2 index when aligning). Reads the annotation and checks every CDS. | `genome.fa`, `genome.mmi`, `annotation.gtf`, `annotation_check.tsv` |
| `align` | `01_align/` | minimap2 with the `--input_type` preset, sorted and indexed. With `--bam`, links the given BAM. | `aligned.bam` |
| `assemble` | `02_assemble/` | LRAA, reference-guided when there is an annotation. Assembles and quantifies isoforms and calls TSS and polyA sites. | `lraa.LRAA.*.gtf`, `.quant.expr`, `.quant.tracking.gz`, `lraa.log` |
| `isoforms` | `03_isoforms/` | Gathers each isoform's structure, expression (reads, TPM, isoform fraction) and TSS/polyA calls into one table, plus isoform sequences. | `isoforms.parquet`, `isoforms.fa` |
| `coding` | `04_coding/` | pytransdecoder on the isoform sequences (optionally with homology), ORFs mapped to the genome. | `isoforms.coding.parquet`, `transdecoder/` |
| `annot_update` | `05_annot_update/` | Compares the isoforms with the annotation and updates it in rounds, then the noncoding pass. Needs an annotation with CDS. | `rounds/round_NN/`, `annotation.updated.*`, `annot_update.decisions.tsv` |
| `gene_models` | `06_gene_models/` | Coding gene models straight from the isoforms. | `gene_models.gff3`, `gene_models.pep` |
| `report` | `outputs/` | Copies the deliverables into `outputs/` and writes `summary.tsv`. | see [Outputs](Outputs) |

With `--isoforms_gtf`, `align` and `assemble` are skipped and the given isoforms enter at `isoforms`.

## Run directory

```
run/
  manifest.json      PASA-XG version, settings, tool versions, and each stage's status and time
  00_prep/ ... 06_gene_models/
  outputs/           the deliverables
```

Each stage writes a log (`prep.log`, `align.log`, `lraa.log`, ...) with every command it ran.

```bash
pasa-xg status --out run/
```

prints each stage's state and run time.

## Resuming and caching

Each finished stage writes `stage.done.json` with a digest of what its result depends on: the content of its input files, the settings it uses, the versions of the tools it calls (LRAA's `--version`), and PASA-XG's own code for that stage. On every run, a stage whose digest still matches is skipped, and one whose digest changed is rerun from an empty directory, along with any stage downstream whose inputs then change.

So:

- **After an interruption**, run the same command again. It continues from the first unfinished stage.
- **After changing an option**, run again with the new option. Only the stages that use it rerun (for example, a new `--min_percent_coding` reruns only `annot_update` and `report`).
- **After upgrading LRAA**, the assembly and everything after it rerun.
- `--from <stage>` forces a stage and all later ones to rerun.
- `--stop_after <stage>` stops after a stage, for example `--stop_after assemble` to inspect LRAA's isoforms first.

A cached stage is never reused with stale inputs, so it is safe to experiment in the same run directory. To keep the results of different settings side by side, use different `--out` directories. A finished run can be copied with hard links (`cp -al run1 run2`) and rerun with new settings, saving the alignment and assembly; PASA-XG replaces files rather than writing through them, so `run1` is not changed.

## Resources

On 8 CPUs: human chromosome 22 with 1.3 million PacBio reads, about 30 minutes and 1.4 GB of memory; *Arabidopsis* with 1.6 million ESTs and cDNAs, about 40 minutes. LRAA takes most of the time. `--cpu` is passed to minimap2, samtools, LRAA and DIAMOND.
