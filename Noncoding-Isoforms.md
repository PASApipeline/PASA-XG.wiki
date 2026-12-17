# Noncoding isoforms

PASA updates coding genes only: an isoform without a good ORF is rejected. Long reads find many real transcripts that don't encode the gene's protein, such as retained introns, NMD isoforms and lncRNAs. After the coding rounds, PASA-XG's noncoding pass adds the well-supported ones. `--coding_only` turns it off.

## What gets added

The pass takes the isoforms the coding rounds did not incorporate and that have a new structure (not a match, fragment or end variant of an existing transcript):

- An isoform that belongs to exactly one gene on its strand (shares an intron with it, or else overlaps its exons) becomes a transcript of that gene.
- A spliced isoform overlapping no gene on its strand joins a novel noncoding gene (overlapping isoforms share one gene).
- An isoform overlapping two or more genes (readthrough) is left out.
- A mono-exonic isoform outside a known gene is left out.

## Labels

Each added transcript has `pasa_xg_coding`:

| Value | Meaning | `transcript_type` |
|---|---|---|
| `low` | its ORF is the gene's protein or a contiguous part of it, and not an NMD target; the CDS is kept | `pasa_low_coding` |
| `nmd` | complete ORF with the stop codon upstream of the last exon junction; the CDS is kept when the ORF starts in the frame of one of the gene's coding transcripts | `nonsense_mediated_decay` |
| `none` | no ORF consistent with the gene | `pasa_noncoding` |

Every gene gets `pasa_xg_gene_class` (`coding` or `likely_noncoding`), and novel genes get `pasa_xg_novel`.

## Main and supplemental tiers

With `--noncoding_ends both` (the default), a transcript added by this pass goes into the main annotation only when its TSS and polyA ends are both supported (LRAA calls or known sites; see [TSS and polyA sites](TSS-and-PolyA-Sites)), or when it is `low` coding. The others, and all NMD candidates, go to `annotation.supplemental.gff3` / `.gtf`. Each transcript records its tier in `pasa_xg_tier` (`main` or `supplemental`). `--noncoding_ends any` puts all of them in the main annotation.

## Multi-sample catalogs

When the isoforms carry `n_samples` and `n_samples_total` attributes (an `--isoforms_gtf` merged across samples), they must also pass an evidence filter, based on how often isoforms recurring in N samples match a reference intron chain:

| Isoform | Kept when |
|---|---|
| `low` coding | n_samples ≥ 2, or at least one supported end |
| other spliced | n_samples ≥ 2 and at least one supported end, or n_samples ≥ 3 |
| mono-exonic | n_samples ≥ 3, both ends supported, and not inside a reference intron |

`--min_sample_fraction` (default 0.01) scales these counts with cohort size: the minimum of 2 samples becomes max(2, fraction × n_samples_total), and the other counts move up with it. Without `n_samples`, as in an ordinary single-sample run, every isoform is evaluated as it is.

The design and the evidence behind these rules are in [docs/NONCODING_DESIGN.md](https://github.com/PASApipeline/PASA-XG/blob/main/docs/NONCODING_DESIGN.md).
