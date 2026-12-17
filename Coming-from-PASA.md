# Coming from PASA

PASA-XG keeps what PASA is used for, updating an annotation from transcript evidence, and replaces the engine. Results are not expected to be identical to PASA's: the isoforms come from LRAA rather than PASA's assembler, and some defaults differ (see [The annotation update](Annotation-Update#defaults-that-differ-from-pasa)). The [Perl PASA pipeline](https://github.com/PASApipeline/PASApipeline/wiki) remains available and supported.

## Commands

| PASA | PASA-XG |
|---|---|
| `seqclean` on the transcripts | not needed: minimap2 soft-clips unaligned ends such as polyA tails and adapters |
| `Launch_PASA_pipeline.pl -c alignAssembly.config -C -R -g genome.fa -t transcripts.fa --ALIGNERS gmap,blat,minimap2` | `pasa-xg run --genome genome.fa --reads transcripts.fa --input_type transcripts --out run` |
| `-f FL_accs.txt` (full-length cDNA accessions) | no list: an isoform is full-length when its ORF is complete |
| `--TRANSDECODER` | always on (pytransdecoder) |
| `Launch_PASA_pipeline.pl -c annotCompare.config -A -L --annots orig.gff3 ...`, run two or three times, loading each result back into the database | `--annotation orig.gff3` in the same run; the rounds run automatically (`--max_rounds`) |
| `annotCompare.config` settings | command-line options (below) |
| MySQL or SQLite database, `pasa.CONFIG` | none: the run directory holds everything |
| Comprehensive transcriptome database (Trinity de novo + genome-guided) | not provided; give the combined transcripts as `--reads` with `--input_type transcripts` |
| `pasa_asmbls_to_training_set.dbi` (ab initio training sets) | `outputs/gene_models.gff3` |
| Alternative splicing analysis | not yet available |
| PasaWeb | not available; the outputs are GFF3, GTF and TSV files |
| Long reads given to PASA as transcripts | `--input_type pacbio_hifi` or `ont`: LRAA assembles them as long reads |

## Settings

| `annotCompare.config` | PASA-XG |
|---|---|
| `MIN_PERCENT_PROT_CODING` (40) | `--min_percent_coding` (40) |
| `MIN_FL_ORF_SIZE` | `--min_fl_orf_aa` (0, off) |
| `--TRUST_FL_STATUS` (off) | on by default; `--no_trust_fl_status` |
| `MIN_PERCENT_OVERLAP`, `MIN_PERID_PROT_COMPARE`, `MIN_PERCENT_LENGTH_*`, `MAX_UTR_EXONS`, ... | fixed at PASA's defaults |
| `GENETIC_CODE` | `--genetic_code` |
| `--CPU` | `--cpu` |

## Why switch

- **Long reads.** PASA's assembler was built for ESTs. Given long reads, it chains them into very long assemblies that fail its coding checks. On a 3 Mb region of human chromosome 22 with 84,000 PacBio reads, Perl PASA took 77 minutes and restored none of the deleted genes or trimmed UTRs that the reads support; PASA-XG took 6 minutes and restored 2 of 3 deleted genes and all 4 trimmed UTRs.
- **Curated annotations.** `--additive` adds isoforms without replacing, splitting or merging existing models.
- **Ends and noncoding isoforms.** TSS and polyA sites, and noncoding transcripts, are part of the update.
- **No database, resumable, traceable.** Every changed model records which run, round and isoform changed it, across successive runs.
