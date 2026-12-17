# Quick start

## PASA's sample data (about 2 minutes)

The sample data that comes with PASA works here too: a small genome, a mix of ESTs, full-length cDNAs and Trinity transcripts, and an older annotation to update.

```bash
B=https://raw.githubusercontent.com/PASApipeline/PASApipeline/master/sample_data
wget $B/genome_sample.fasta.gz $B/all_transcripts.fasta $B/orig_annotations_sample.gff3

pasa-xg run --genome genome_sample.fasta.gz \
    --reads all_transcripts.fasta --input_type transcripts \
    --annotation orig_annotations_sample.gff3 \
    --cpu 4 --out pasa_xg_sample
```

`--input_type transcripts` aligns the transcripts with PASA's minimap2 settings and runs LRAA in PASA mode, chaining transcripts that share introns into isoforms. When the run finishes:

```bash
pasa-xg status --out pasa_xg_sample
```

```
prep           done  (0.5 s)
align          done  (3.8 s)
assemble       done  (74.0 s)
isoforms       done  (0.4 s)
coding         done  (50.7 s)
annot_update   done  (3.0 s)
gene_models    done  (0.2 s)
report         done
```

The results are in `pasa_xg_sample/outputs/`. The updated annotation is `annotation.updated.gff3` (also as GTF, BED and protein FASTA), and `annot_update.decisions.tsv` says what happened to every isoform. `annot_update.rounds.tsv` summarizes each round. With LRAA v0.51.1 it looks like this (columns abridged):

| round | evaluated | incorporated | genes_changed | utr_update | protein_update | new_isoform |
|---|---|---|---|---|---|---|
| 1 | 990 | 503 | 307 | 140 | 63 | 136 |
| 2 | 146 | 5 | 3 | | | 3 |
| 3 | 3 | 0 | 0 | | | |
| 4 | 455 | 20 | 212 | | | |

Rounds 1 to 3 are the coding update, and round 4 is the [noncoding pass](Noncoding-Isoforms). See [Outputs](Outputs) for every file.

## Long reads

PacBio HiFi or Kinnex reads, updating an annotation:

```bash
pasa-xg run --genome genome.fa --reads reads.fastq.gz --input_type pacbio_hifi \
    --annotation annotation.gff3 --cpu 16 --out run1
```

Oxford Nanopore cDNA or direct RNA: `--input_type ont`. Reads that are already aligned with minimap2: `--bam aligned.bam` instead of `--reads` (the BAM must be coordinate-sorted; see [Inputs](Inputs)).

For a curated annotation that should only gain isoforms, never lose or change models the reads happen not to cover, add `--additive`:

```bash
pasa-xg run --genome GRCh38.fa --bam sample.bam --input_type pacbio_hifi \
    --annotation gencode.v50.gtf --additive --cpu 16 --out gencode_update
```

## Resuming

Run the same command again after an interruption, and finished stages are skipped. `--from <stage>` reruns a stage and everything after it, for example after changing an update option:

```bash
pasa-xg run ... --min_percent_coding 30 --from annot_update
```

(A changed option reruns the stages it affects without `--from`; see [Pipeline stages](Pipeline-Stages).)

## Next generation of evidence

The updated annotation can be updated again with newer data. Each changed model records its history:

```bash
pasa-xg run --genome genome.fa --reads ests_cdnas.fa --input_type transcripts \
    --annotation old.gff3 --out gen1
pasa-xg run --genome genome.fa --bam isoseq.bam --input_type pacbio_hifi \
    --annotation gen1/outputs/annotation.updated.gff3 --out gen2
```
