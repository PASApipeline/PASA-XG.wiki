# Inputs and input types

## Required

| Option | What |
|---|---|
| `--genome` | Genome FASTA (plain or gzipped). |
| one of `--reads`, `--bam`, `--isoforms_gtf` | The evidence (below). |
| `--input_type` | `pacbio_hifi`, `ont` or `transcripts`. Required with `--reads` or `--bam`. |
| `--out` | Run directory. |

## The evidence

**`--reads`**: one or more FASTA or FASTQ files (gzip is fine), aligned with minimap2 using the preset for `--input_type`. Several files are aligned together as one sample.

**`--bam`**: alignments you already have. The BAM must be coordinate-sorted, and PASA-XG indexes it if there is no index. It should come from minimap2 or another spliced aligner that writes the `ts` tag (see *Strand* below). Alignment is skipped.

**`--isoforms_gtf`**: finished, genome-aligned isoforms (a GTF with transcript and exon rows), for example a catalog merged across many samples. They are used as they are: alignment and assembly are skipped, so nothing is chained or quantified again. LRAA's `TSS` and `PolyA` attributes, and `TPM`, are kept when present. A catalog whose transcripts carry `n_samples` and `n_samples_total` attributes gets the multi-sample evidence filter in the [noncoding pass](Noncoding-Isoforms). `--input_type` does not apply.

## Input types

`--input_type` sets the minimap2 and LRAA options together:

| `--input_type` | For | minimap2 | LRAA |
|---|---|---|---|
| `pacbio_hifi` | PacBio HiFi, Kinnex, Iso-Seq | `-ax splice:hq -ub` | `--HiFi` |
| `ont` | Oxford Nanopore cDNA, direct RNA | `-ax splice -ub` | defaults |
| `transcripts` | ESTs, full-length cDNAs, Trinity or StringTie transcripts, other assemblies | `-ax splice --secondary=no -O6,24 -B4 -L -cs -ub` (PASA's settings) | `--pasa_mode --preassembled_input` |

- `--minimap2_opts "..."` replaces the minimap2 preset entirely.
- `--lraa_opts "..."` adds options to LRAA's preset.
- `--max_intron_length` (default 100,000) is minimap2's `-G`. For genomes with longer introns (e.g. mammals), raise it, for example to 500000.
- `--chain_fragments` adds LRAA's `--pasa_mode` to a long-read run: reads that share an intron are chained into longer isoforms, as PASA chains ESTs. Use it for fragmented or degraded reads. It is always on for `transcripts`.

**PASA mode.** In PASA mode LRAA chains spliced alignments that share an intron and are compatible, the way PASA assembles ESTs, while keeping its own end trimming, filters and quantification. `--preassembled_input` lets a single transcript support an isoform (long-read runs need at least two reads).

**Strand.** There is no strand option. minimap2 always runs with `-ub`: it takes each spliced read's transcribed strand from its splice motifs and writes it to the `ts` tag, and LRAA assigns strands from `ts`. Stranded and unstranded libraries are handled the same way. Unspliced reads stay on the strand they aligned to.

**One input type per run.** To combine evidence types, for example ESTs and long reads, either run them one after the other (each run updating the previous run's annotation; see [Quick start](Quick-Start#next-generation-of-evidence)), or align each with its own preset, merge the BAMs with `samtools merge`, and run once with the input type of the most fragmented evidence (`transcripts`, or a long-read type with `--chain_fragments`).

## The annotation

`--annotation` takes GTF or GFF3 (GENCODE, Ensembl, RefSeq, Araport and PASA's own output all work).

- It guides LRAA's assembly (reference-guided mode).
- If it has CDS features, it is compared with the isoforms and updated. Without CDS features, it still guides LRAA, and the update is skipped.
- Every transcript's CDS is checked in `prep` (it translates, has its start and stop codons, keeps its frame). The results are in `00_prep/annotation_check.tsv`. Problems are reported, not fixed.
- The CDS phase column is honored, so 5′-incomplete models (`cds_start_NF`) are read in the right frame.
- Contig names must match the genome.

Without `--annotation`, PASA-XG assembles the isoforms, calls their coding regions and writes gene models straight from them (`outputs/gene_models.gff3`). That is useful for a new genome or as a training set for gene finders.

## Optional evidence

| Option | What | Page |
|---|---|---|
| `--tss_sites`, `--polya_sites` | Known TSS and polyA sites, BED with strand (e.g. FANTOM5 CAGE peaks, PolyASite clusters) | [TSS and polyA sites](TSS-and-PolyA-Sites) |
| `--homology_proteins` | Protein FASTA (the reference proteome, or related species) for homology-supported ORFs | [Coding regions](Coding-Regions) |
| `--pfam_hits`, `--blastp_hits` | Precomputed hmmscan or BLASTP results on the long ORFs | [Coding regions](Coding-Regions) |
