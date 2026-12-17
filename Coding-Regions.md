# Coding regions

The `coding` stage runs [pytransdecoder](https://pypi.org/project/pytransdecoder/), the Python version of TransDecoder, on the isoform sequences:

1. `pytransdecoder longorfs` finds ORFs of at least `--min_orf_aa` amino acids (default 50) on the transcribed strand (`-S`; isoforms are already oriented), with `--genetic_code` (default `Universal`).
2. `pytransdecoder predict` scores them and keeps the single best ORF per isoform, optionally retaining ORFs with homology or Pfam hits.
3. The ORFs are mapped to genome coordinates.

ORFs shorter than 100 codons must pass pytransdecoder's short-ORF frame test unless homology supports them. Each ORF's type (complete, 5′ partial, 3′ partial, internal) decides whether its isoform is [full-length](Annotation-Update#one-round) in the update. On runs with fewer than 1,000 isoforms, start-codon refinement is skipped, because it trains on the input.

## Homology

```bash
pasa-xg run ... --homology_proteins reference_proteins.fa
```

The long ORFs are searched against the given proteins with DIAMOND blastp (`--diamond_cmd`, default `diamond`), and the hits are passed to `predict`. ORFs with a hit are kept, short ones included, and the hits inform start codons. Good choices are the annotation's own proteome, or proteins of related species for a new genome.

`--blastp_hits` adds precomputed BLASTP results (`-outfmt 6`) on the long ORFs.

## Pfam

`--pfam_hits` takes `hmmscan --domtblout` output on the long ORFs. The long ORFs are written during the run, so:

```bash
pasa-xg run ... --stop_after coding --out run1
hmmscan --cpu 8 --domtblout pfam.domtblout Pfam-A.hmm \
    run1/04_coding/transdecoder/isoforms.fa.transdecoder_dir/longest_orfs.pep
pasa-xg run ... --pfam_hits pfam.domtblout --out run1     # reruns coding and what follows
```

## In the update

Where an isoform keeps a reference model's coding structure, the update keeps the reference CDS rather than the called ORF. With the reference frame check (on by default; `--no_reference_frame_check` turns it off), an isoform holding the gene's start codon upstream of its ORF is read from that start, and an isoform whose end falls inside the reference CDS without TSS or polyA support is read in the reference frame as a partial (`cds_start_NF` / `cds_end_NF`). That avoids proteins truncated at a downstream methionine or ended at a new stop when the read itself is truncated. See [The annotation update](Annotation-Update#defaults-that-differ-from-pasa).
