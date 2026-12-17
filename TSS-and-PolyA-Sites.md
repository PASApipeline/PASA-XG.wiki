# TSS and polyA sites

PASA treats transcript ends as unreliable, which made sense for ESTs: an isoform whose ends differ from a model's always extends the model to the outermost end. Long reads, CAGE and polyA-site data make ends worth trusting, so PASA-XG uses them.

## Sites

- **LRAA's calls.** LRAA infers TSS and polyA sites from read ends and flags isoform ends `TSS "True"` / `PolyA "True"`. These flags are also read from `--isoforms_gtf`.
- **Known sites.** `--tss_sites` and `--polya_sites` take BED files with strand, for example FANTOM5 CAGE peaks or refTSS for TSSs, and PolyASite or PolyA_DB clusters for polyA sites. Several files can be given. Contig names must match the genome.
- **Window.** An end within `--site_window` bases (default 50, as in LRAA) of a site on the same strand is at that site.

An isoform end is **supported** if LRAA called it or if it is at a known site. A model end is **anchored** if a supported isoform end or a known site is at it. Under `--additive`, every reference model end is anchored.

## Rules

When at least one source of sites is available:

- An anchored model end does not move.
- A supported isoform end extends an unanchored model end. When several isoforms support different ends, the most-expressed one sets the new end.
- Models are never shortened.
- **Alternative ends.** An isoform that differs from a model only at its ends is added as a separate isoform only when its protein differs (for example, an alternative TSS downstream of the start codon, so translation starts at a later ATG), and only if those ends are supported. Otherwise its supported ends are recorded on the model, as positions in `alt_tss_sites` and `alt_polya_sites` (with the source of each), and the decision is `alt_site_recorded`. `--alt_end_isoforms all` restores PASA's behavior of adding every end variant.

Every transcript in the output gets `tss_support` and `polya_support` (`none`; `lraa` when LRAA called the end; `known:<BED name>` when it is at a known site), so ends can be filtered downstream.

Without any sites (no BED files, and an `--isoforms_gtf` without TSS/PolyA flags), end handling follows PASA's rules.

## Example

GENCODE v50 updated with Isopedia long-read isoforms, `--additive`, FANTOM5 CAGE peaks and PolyASite 2.0 clusters:

```bash
pasa-xg run --genome GRCh38.fa --isoforms_gtf merged_isoforms.gtf \
    --annotation gencode.v50.annotation.gtf --additive \
    --tss_sites fantom5_cage_peaks.bed --polya_sites polyasite2_clusters.bed \
    --out gencode_v50_update
```
