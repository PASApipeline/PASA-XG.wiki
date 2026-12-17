# The annotation update

The update is a port of PASA's annotation comparison (`cDNA_annotation_comparer.dbi` and its helpers) to Python, applied to LRAA's isoforms instead of PASA assemblies. The validation rules and their thresholds are PASA's. The defaults differ from PASA's in a few places, chosen for long reads and for curated annotations; each has an option that restores PASA's behavior (table below).

## One round

1. **Loci.** Reference genes and isoforms are grouped by overlap on each strand.
2. **Classify.** Each isoform is compared with the genes it overlaps:
   - *compatible* with a model (same or consistent intron chain): it matches the model, extends its UTRs, or changes its protein;
   - *incompatible*: it becomes a new alternative isoform, updates the gene's structure, merges genes or splits one;
   - *no gene*: a novel gene, or antisense or intergenic transcription (reported).
3. **Build and validate.** The CDS of the proposed model comes from the reference model when the isoform keeps it, and otherwise from the isoform's ORF (see [Coding regions](Coding-Regions)). PASA's checks then apply: overlap with and identity to the original protein, its length relative to the original, minimum ORF size, percent of the transcript that is coding, number of UTR exons, splice sites.
4. **Apply** the accepted changes.

**Full-length isoforms.** As in PASA, a full-length isoform may replace a model or add an isoform, while a partial one (an EST in PASA's terms) can only be stitched into an existing model to extend it. An isoform is full-length when its ORF is complete (start and stop codons).

## Rounds

LRAA's isoforms stay fixed while the annotation changes. Each round compares every isoform not yet incorporated with the annotation produced by the previous round, so an isoform that did not fit at first can fit after a neighboring change (an extended gene, a merge, a split). Round 1 evaluates every locus; later rounds revisit only loci that changed. The update stops after `--max_rounds` (default 3) or when a round adds nothing.

PASA-XG remembers across rounds which isoforms built or confirmed each model. A model built from a full-length isoform is not replaced by an incompatible isoform in a later round; that isoform is tried as an alternative isoform instead.

After the coding rounds, the [noncoding pass](Noncoding-Isoforms) adds well-supported isoforms that the coding update turned away. In `annot_update.rounds.tsv` it is the last round.

## Decisions

Every isoform gets an action in `annot_update.decisions.tsv`, with the PASA status code it corresponds to (`pasa_status`, `pasa_status_descr`) and the reason when it was rejected.

| Action | Changes the annotation | PASA statuses |
|---|---|---|
| `matches_existing` | no | 3, 12 |
| `utr_update` | yes | 4, 13 |
| `protein_update` | yes | 6, 8, 14, 16 |
| `new_isoform` | yes | 9, 24, 25, 27, 33, 44 |
| `merge_genes` | yes | 29, 36 |
| `split_gene` | yes | 40 |
| `replace_unsupported_model` | yes | 26, 31, 32 |
| `novel_gene` | yes | 10 |
| `alt_site_recorded` | the model gains `alt_tss_sites` / `alt_polya_sites` | (see [TSS and polyA sites](TSS-and-PolyA-Sites)) |
| `antisense` | no (reported) | 42, 43 |
| `intergenic_noncoding` | no (reported) | 19 |
| `rejected` | no; retried in later rounds | the failed check |
| `noncoding_isoform`, `noncoding_gene` (and `_supplemental`) | yes | noncoding pass, 101–108 |

## Two modes: drafts and curated annotations

**Default (drafts).** PASA's behavior with protections: an existing model that no isoform supports can be replaced by a better-supported structure, genes can be merged and split, and UTRs extended.

**`--additive` (curated annotations such as GENCODE, Araport or RefSeq).** Absence of evidence in your samples is not evidence against a curated model, so existing models are never replaced, restitched or split. Conflicting structures are added as alternative isoforms or new genes. Genes are not merged: isoforms that would join two genes are listed in `annot_update.gene_conflicts.tsv` instead. UTR extensions still apply, and a reference CDS is never changed in place (`--reference_cds_updates never`).

## Defaults that differ from PASA

| PASA-XG default | Why | PASA's behavior |
|---|---|---|
| A model whose own structure other isoforms support is kept; the incompatible isoform is added as an alternative isoform | protects correct models from replacement by a minor isoform | `--replace_supported_models` |
| A compatible full-length isoform that the model extends past stays full-length (PASA's `--TRUST_FL_STATUS`) | LRAA trims isoform ends, so a slightly shorter full-length isoform is still full-length support | `--no_trust_fl_status` |
| No update may produce a likely NMD target: stop codon more than `--nmd_stop_to_junction` (50) nt upstream of the last exon junction | keeps NMD isoforms from replacing coding models | `--allow_nmd_targets` |
| A reference CDS changes in place only when extended in frame (e.g. an upstream in-frame start); other CDS changes are added as a new isoform | keeps reference proteins | `--reference_cds_updates all` (or `never` to keep every reference CDS) |
| An isoform holding the gene's start codon upstream of its ORF is read from that start; an isoform ending inside the reference CDS without TSS/polyA support is read in the reference frame as a partial (`cds_start_NF` / `cds_end_NF`) | avoids N-terminal truncations from downstream Met and new stops from truncated reads | `--no_reference_frame_check` |
| Isoform ends only move model ends that no TSS/polyA site supports, and models are never shortened (when sites are available) | see [TSS and polyA sites](TSS-and-PolyA-Sites) | no sites given and no LRAA site calls |
| An isoform that differs from a model only at its ends is added only when its protein differs | avoids many same-protein end variants | `--alt_end_isoforms all` |
| Noncoding pass on | adds supported noncoding and low-coding isoforms | `--coding_only` |

Thresholds kept from PASA: `--min_percent_coding 40` (PASA's `MIN_PERCENT_PROT_CODING`) and `--min_fl_orf_aa 0` (PASA's `MIN_FL_ORF_SIZE`, off). A full-length isoform whose protein is longer than `--min_fl_orf_aa` passes regardless of percent coding; `--min_fl_orf_aa 100` recovers more genes with long UTRs.

## Expression filters

`--min_tpm` and `--min_isoform_fraction` (both 0 by default) keep low-expression isoforms out of the update. By default LRAA's own filters decide which isoforms exist. Every decision carries the isoform's TPM and isoform fraction.

## Identifiers and history

- Reference genes and transcripts keep their IDs.
- New isoforms are named `<gene_id>.pxg<N>`. Novel genes are `PXG_gene_<N>`, with transcripts `PXG_gene_<N>.t<M>` (or `.pxg<M>` from the noncoding pass).
- A merge keeps the leftmost gene's ID and lists the others in `merged_from`. A split keeps the original ID for the first product and names the others `PXG_gene_<N>` (`split_from`).
- Each changed transcript carries `pasa_xg_update` (the action), `pasa_xg_isoform` (the LRAA isoform), `pasa_xg_round` and `pasa_xg_run`, and appends an entry `<run_label>/<round>:<action>:<isoform>` to `pasa_xg_history`.

`--run_label` names the run in the history (default: the `--out` directory name). When a later run updates this run's `annotation.updated.gff3`, histories accumulate, so each model shows every generation of evidence that changed it.
