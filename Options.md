# All options

`pasa-xg run` runs (or resumes) a pipeline, and `pasa-xg status --out <dir>` shows its stages. Defaults are in the table; the full help text follows (`pasa-xg run --help`).

| Option | Default | Page |
|---|---|---|
| `--genome`, `--out` | required | [Inputs](Inputs) |
| `--reads` / `--bam` / `--isoforms_gtf` | one required | [Inputs](Inputs) |
| `--input_type` | required with `--reads` / `--bam` | [Inputs](Inputs#input-types) |
| `--annotation` | none | [Inputs](Inputs#the-annotation) |
| `--cpu` | 4 | |
| `--from`, `--stop_after` | | [Pipeline stages](Pipeline-Stages#resuming-and-caching) |
| `--chain_fragments` | off (on for `transcripts`) | [Inputs](Inputs#input-types) |
| `--minimap2_opts`, `--lraa_opts` | presets | [Inputs](Inputs#input-types) |
| `--max_intron_length` | 100000 | |
| `--lraa_cmd` | `$PASA_XG_LRAA` or `LRAA` | [Installation](Installation#lraa) |
| `--transdecoder_cmd`, `--diamond_cmd` | `pytransdecoder`, `diamond` | |
| `--genetic_code` | `Universal` | [Coding regions](Coding-Regions) |
| `--min_orf_aa` | 50 | [Coding regions](Coding-Regions) |
| `--homology_proteins`, `--pfam_hits`, `--blastp_hits` | none | [Coding regions](Coding-Regions) |
| `--max_rounds` | 3 | [Annotation update](Annotation-Update#rounds) |
| `--run_label` | the `--out` directory name | [Annotation update](Annotation-Update#identifiers-and-history) |
| `--additive` | off | [Annotation update](Annotation-Update#two-modes-drafts-and-curated-annotations) |
| `--reference_cds_updates` | `extend` | [Annotation update](Annotation-Update#defaults-that-differ-from-pasa) |
| `--replace_supported_models`, `--no_trust_fl_status`, `--allow_nmd_targets`, `--no_reference_frame_check` | off (PASA-XG behavior) | [Annotation update](Annotation-Update#defaults-that-differ-from-pasa) |
| `--nmd_stop_to_junction` | 50 | |
| `--min_percent_coding` | 40 | |
| `--min_fl_orf_aa` | 0 (off) | |
| `--min_tpm`, `--min_isoform_fraction` | 0 | [Annotation update](Annotation-Update#expression-filters) |
| `--coding_only` | off (noncoding pass on) | [Noncoding isoforms](Noncoding-Isoforms) |
| `--noncoding_ends` | `both` | [Noncoding isoforms](Noncoding-Isoforms#main-and-supplemental-tiers) |
| `--min_sample_fraction` | 0.01 | [Noncoding isoforms](Noncoding-Isoforms#multi-sample-catalogs) |
| `--tss_sites`, `--polya_sites` | none | [TSS and polyA sites](TSS-and-PolyA-Sites) |
| `--site_window` | 50 | [TSS and polyA sites](TSS-and-PolyA-Sites) |
| `--alt_end_isoforms` | `protein` | [TSS and polyA sites](TSS-and-PolyA-Sites#rules) |

Environment: `PASA_XG_LRAA` sets the LRAA command.

## `pasa-xg run --help`

```
options:
  -h, --help            show this help message and exit
  --cpu CPU
  --from {prep,align,assemble,isoforms,coding,annot_update,gene_models,report}
                        rerun this stage and everything after it
  --stop_after {prep,align,assemble,isoforms,coding,annot_update,gene_models,report}
                        stop after this stage

inputs:
  --genome GENOME       genome FASTA
  --reads READS [READS ...]
                        reads or transcripts, FASTA or FASTQ (gzip ok), aligned with minimap2
  --bam BAM             coordinate-sorted alignments instead of --reads (skips alignment)
  --isoforms_gtf ISOFORMS_GTF
                        finished genome-aligned isoforms (e.g. a merged catalog), used as they are: skips
                        alignment and assembly, so nothing is chained. TSS and PolyA attributes are kept
  --input_type {pacbio_hifi,ont,transcripts}
                        pacbio_hifi, ont, or transcripts (Trinity/StringTie assemblies, ESTs, cDNAs). Sets
                        minimap2's and LRAA's options together. Required with --reads or --bam.
  --annotation ANNOTATION
                        gene annotation (GTF or GFF3). Guides LRAA; with CDS features it is also compared
                        and updated.
  --out OUT_DIR         run directory

alignment and assembly:
  --chain_fragments     reads only: chain fragmented reads that share introns (LRAA --pasa_mode); always on
                        for --input_type transcripts
  --minimap2_opts MINIMAP2_OPTS
                        replace the preset minimap2 options (quoted string)
  --max_intron_length MAX_INTRON_LENGTH
  --lraa_cmd LRAA_CMD   LRAA command (default: $PASA_XG_LRAA or LRAA)
  --lraa_opts LRAA_OPTS
                        extra LRAA options (quoted string)

coding regions:
  --transdecoder_cmd TRANSDECODER_CMD
                        pytransdecoder command (PyPI pytransdecoder >= 0.2.1)
  --genetic_code GENETIC_CODE
  --min_orf_aa MIN_ORF_AA
                        shortest ORF (aa); pytransdecoder holds ORFs under 100 codons to a short-ORF frame-
                        contrast test unless homology supports them
  --homology_proteins HOMOLOGY_PROTEINS
                        protein FASTA (e.g. the reference proteome, or proteins of related species): the
                        long ORFs are searched against it with diamond blastp and the hits passed to
                        pytransdecoder (--retain_blastp_hits), so ORFs with homology are kept, short ones
                        included, and homology informs start codons
  --diamond_cmd DIAMOND_CMD
  --pfam_hits PFAM_HITS
                        hmmscan --domtblout of longest_orfs.pep against Pfam
  --blastp_hits BLASTP_HITS
                        blastp -outfmt 6 of longest_orfs.pep (added to the --homology_proteins hits)

annotation update:
  --max_rounds MAX_ROUNDS
  --run_label RUN_LABEL
                        name of this update, recorded in each changed model's pasa_xg_history (default: the
                        --out directory name). Feed this run's annotation.updated.gff3 to a later run as
                        --annotation to keep updating it; histories accumulate.
  --allow_nmd_targets   let updates produce models that look like NMD targets. By default a model whose stop
                        codon lies more than --nmd_stop_to_junction bases upstream of its last splice
                        junction is rejected.
  --nmd_stop_to_junction NMD_STOP_TO_JUNCTION
  --min_percent_coding MIN_PERCENT_CODING
                        full-length isoforms must be at least this % coding (PASA's MIN_PERCENT_PROT_CODING)
  --min_fl_orf_aa MIN_FL_ORF_AA
                        a full-length isoform whose protein is longer than this passes regardless of
                        --min_percent_coding (PASA's MIN_FL_ORF_SIZE; 0: off)
  --no_trust_fl_status  PASA's default: a compatible full-length isoform that the gene model extends past is
                        treated as an EST. By default (PASA's --TRUST_FL_STATUS) it stays full-length, since
                        LRAA trims isoform ends.
  --additive            for curated annotations: never replace, restitch or split an existing model, even
                        one the reads don't support (absence of evidence in these samples isn't evidence
                        against it). Conflicting structures are added as alternative isoforms or new genes,
                        and genes are not merged (spanning isoforms go to annot_update.gene_conflicts.tsv);
                        UTR extensions still apply; a reference CDS is never changed in place (another
                        coding region on its structure is added as a new isoform). Default: PASA's behavior,
                        which replaces unsupported models (suits drafts).
  --reference_cds_updates {extend,never,all}
                        when an update would change a reference transcript's CDS in place: 'extend'
                        (default) allows an extension (the reference protein stays, in frame, within the new
                        one, e.g. an upstream in-frame start codon) but never a shorter or reframed CDS;
                        'never' keeps every reference CDS; 'all' is PASA's behavior. A change not allowed is
                        added as a new isoform with that coding region. --additive implies 'never'.
  --replace_supported_models
                        PASA's behavior: let an incompatible isoform replace (or be stitched into) a model
                        even when other isoforms support that model's own structure. By default such a model
                        is kept and the new structure is added as an alternative isoform.
  --no_reference_frame_check
                        keep every isoform's ORF as called. By default, an isoform holding the gene's start
                        codon upstream of its ORF is read from that start (noncoding when that ORF is short
                        or an NMD target), and an isoform whose 5' or 3' end falls inside the reference CDS
                        without TSS / polyA support is read in the reference frame as a partial
                        (cds_start_NF / cds_end_NF) instead of from a downstream Met or a new stop
  --noncoding_ends {both,any}
                        noncoding pass: 'both' (default) puts an added transcript without a complete CDS
                        consistent with its gene (pasa_xg_coding none / partial) in the main annotation only
                        when its TSS and polyA ends are both supported (CAGE / PolyASite sites or LRAA
                        calls); the rest, and all added NMD candidates, go to
                        annotation.supplemental.gtf/gff3 (pasa_xg_tier supplemental). 'any': all in the main
                        annotation
  --min_sample_fraction MIN_SAMPLE_FRACTION
                        noncoding pass, for isoforms carrying n_samples and n_samples_total (multi-sample
                        merged catalogs): the evidence filter's minimum of 2 samples becomes max(2, fraction
                        x n_samples_total), and its other sample counts move up with it
  --coding_only         skip the noncoding pass and update only coding isoforms, as PASA does. By default,
                        after the coding rounds, isoforms the coding update turned away that have a new
                        structure are added: to their gene, labeled pasa_xg_coding low / nmd / none, or as
                        novel noncoding genes, and every gene is labeled pasa_xg_gene_class coding /
                        likely_noncoding. Isoforms carrying an n_samples GTF attribute (multi-sample merged
                        catalogs) must also pass an evidence filter (docs/NONCODING_DESIGN.md)
  --min_tpm MIN_TPM     isoforms below this TPM do not update the annotation
  --min_isoform_fraction MIN_ISOFORM_FRACTION
                        isoforms below this fraction of their gene do not update the annotation

TSS and polyA sites (docs/TSS_POLYA_DESIGN.md):
  --tss_sites TSS_SITES [TSS_SITES ...]
                        known TSS sites, BED with strand (e.g. FANTOM5 CAGE peaks, refTSS). With these, or
                        LRAA's own TSS/PolyA calls on the isoforms, an isoform end only moves a model end
                        that no site supports, and models are never shortened
  --polya_sites POLYA_SITES [POLYA_SITES ...]
                        known polyA sites, BED with strand (e.g. PolyASite clusters)
  --site_window SITE_WINDOW
                        an end within this many bases of a site is at that site (LRAA's
                        max_dist_between_alt_TSS_sites)
  --alt_end_isoforms {protein,all}
                        protein: an isoform that differs from a model only at its ends is added only when
                        its protein differs (and, with sites, only when those ends are supported); its
                        supported ends are recorded on the model as alt_tss_sites / alt_polya_sites. all:
                        PASA's behavior
```
