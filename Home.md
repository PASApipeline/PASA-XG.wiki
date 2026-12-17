# PASA-XG

PASA-XG ("cross-generation") updates a genome annotation from transcript evidence of any generation: ESTs and full-length cDNAs, short-read assemblies (Trinity, StringTie), and PacBio or Oxford Nanopore long reads. It is a rebuild of the [PASA pipeline](https://github.com/PASApipeline/PASApipeline/wiki):

- [minimap2](https://github.com/lh3/minimap2) aligns the reads or transcripts.
- [LRAA](https://github.com/MethodsDev/LongReadAlignmentAssembler) assembles and quantifies isoforms, guided by the annotation.
- [pytransdecoder](https://pypi.org/project/pytransdecoder/) (TransDecoder in Python) finds their coding regions.
- PASA's annotation comparison and update rules, ported to Python, compare the isoforms with the annotation and update it over several rounds.

It needs no database (PASA's MySQL or SQLite is gone), runs from reads, alignments or finished isoforms, resumes where it stopped, and records in every changed model which run, round and isoform changed it. Its output can be fed to the next run, so one annotation can be carried forward as new evidence arrives.

> PASA-XG is new and in active development (version 0.1.0.dev0). Options and outputs may still change. Please report problems on the [issue tracker](https://github.com/PASApipeline/PASA-XG/issues).

## What it does

| Use | How |
|---|---|
| Update a draft or older annotation with long reads | `--reads` or `--bam`, `--input_type pacbio_hifi` or `ont`, `--annotation` |
| Add isoforms to a curated reference (e.g. GENCODE) without disturbing it | the same, plus `--additive` |
| Update an annotation from ESTs, cDNAs or Trinity/StringTie transcripts | `--input_type transcripts` |
| Fold in a finished, merged isoform catalog | `--isoforms_gtf` |
| Carry an annotation through successive generations of evidence | feed `outputs/annotation.updated.gff3` to the next run as `--annotation` |
| Gene models straight from the evidence, without an annotation | leave out `--annotation` |

## Pages

- [Installation](Installation)
- [Quick start](Quick-Start)
- [Inputs and input types](Inputs)
- [Pipeline stages, run directory and resuming](Pipeline-Stages)
- [The annotation update](Annotation-Update)
- [TSS and polyA sites](TSS-and-PolyA-Sites)
- [Noncoding isoforms](Noncoding-Isoforms)
- [Coding regions](Coding-Regions)
- [Outputs](Outputs)
- [All options](Options)
- [Coming from PASA](Coming-from-PASA)

## Citation

A manuscript is in preparation. Until then, please cite the PASA-XG repository (https://github.com/PASApipeline/PASA-XG), together with [PASA](https://pubmed.ncbi.nlm.nih.gov/14500829/), [LRAA](https://github.com/MethodsDev/LongReadAlignmentAssembler) and [minimap2](https://doi.org/10.1093/bioinformatics/bty191).
