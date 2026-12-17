# Outputs

The deliverables are collected in `<out>/outputs/`. Files that a run does not produce (for example the annotation update without `--annotation`) are absent.

| File | What |
|---|---|
| `annotation.updated.gff3` | The updated annotation (main tier). Also as `.gtf`, `.bed` (BED12) and `.pep` (proteins). |
| `annotation.supplemental.gff3` / `.gtf` | Supplemental tier from the [noncoding pass](Noncoding-Isoforms): NMD candidates and noncoding transcripts without both ends supported. |
| `annot_update.decisions.tsv` | Every isoform, what happened to it, and why. |
| `annot_update.rounds.tsv` | Counts per round (evaluated, incorporated, per action); the last round is the noncoding pass. |
| `annot_update.gene_conflicts.tsv` | Isoforms that would join two or more genes but were not merged (`--additive`, or genes without shared introns). |
| `gene_models.gff3`, `gene_models.pep` | Coding gene models straight from the isoforms, independent of the annotation. |
| `isoforms.fa` | Isoform sequences. |
| `isoforms.parquet` | The isoform table (below). |
| `lraa.LRAA.*.gtf`, `.quant.expr`, `.quant.tracking.gz` | LRAA's isoforms, their quantification, and read-to-isoform assignments (`ref-guided` with an annotation, `ref-free` without). |
| `summary.tsv` | Summary numbers from every stage. |

The per-round annotations are in `05_annot_update/rounds/round_NN/`.

## Attributes in the updated annotation

Reference genes and transcripts keep their IDs and attributes. Transcripts that PASA-XG added or changed carry:

| Attribute | Meaning |
|---|---|
| `pasa_xg_update` | The action that produced it (`utr_update`, `protein_update`, `new_isoform`, `novel_gene`, `merge_genes`, `split_gene`, `replace_unsupported_model`, `noncoding_isoform`, `noncoding_gene`; see [decisions](Annotation-Update#decisions)) |
| `pasa_xg_isoform` | The LRAA isoform it came from |
| `pasa_xg_round`, `pasa_xg_run` | The round (`round_01`, ..., or `noncoding`) and the run label |
| `pasa_xg_history` | Every change across runs, `<run_label>/<round>:<action>:<isoform>`, comma-separated |
| `TPM` | The isoform's expression |
| `pasa_xg_coding`, `transcript_type`, `pasa_xg_tier` | From the [noncoding pass](Noncoding-Isoforms) |
| `pasa_xg_orf` | When the ORF was set by the reference frame check: `reference_start` or `reference_frame_partial` |
| `cds_start_NF`, `cds_end_NF` | Partial CDS (as in GENCODE) |

All transcripts get:

| Attribute | Meaning |
|---|---|
| `tss_support`, `polya_support` | `none`, `lraa`, or `known:<BED>` (see [TSS and polyA sites](TSS-and-PolyA-Sites)) |
| `alt_tss_sites`, `alt_polya_sites` | Supported alternative ends recorded on the model instead of added as isoforms, `<position>:<source>` |

Genes may carry `pasa_xg_gene_class` (`coding` / `likely_noncoding`), `pasa_xg_novel`, `merged_from`, `split_from` and `antisense_to`.

To pull out what a run changed:

```bash
grep pasa_xg_update outputs/annotation.updated.gtf                          # everything added or changed
grep 'pasa_xg_update "new_isoform"' outputs/annotation.updated.gtf          # new isoforms only
```

## annot_update.decisions.tsv

One row per isoform, with its final state and the round it was decided in. Every round's decisions are in `05_annot_update/annot_update.all_rounds.tsv`.

| Column | Meaning |
|---|---|
| `isoform_id`, `lraa_gene` | The isoform and LRAA's gene |
| `round` | Round of the final decision |
| `action` | See [decisions](Annotation-Update#decisions) |
| `valid` | Whether the proposed model passed validation |
| `pasa_status`, `pasa_status_descr` | The equivalent PASA status code and description |
| `genes` | Annotation genes involved |
| `model`, `annotation_id` | The proposed model and the transcript it became or matched |
| `full_length` | Complete ORF |
| `num_exons`, `TPM`, `isoform_fraction` | Isoform structure and expression |
| `comment` | The reason for a rejection, or other detail |
| `incorporated` | Whether the isoform ended up in the annotation |

## isoforms.parquet

One row per isoform: `transcript_id`, `gene_id`, `contig`, `strand`, `start`, `end`, `num_exons`, `length`, `exons` (`start-end,...`), `uniq_reads`, `all_reads`, `isoform_fraction`, `TPM`, `TSS`, `PolyA` (LRAA's calls), `orf_type` and `orf_aa_len`. Read it with pandas (`pd.read_parquet`) or any Parquet reader.
