# Contents
>[!TIP]
>For minimal setup command, go to [Minimal setup](#minimal-setup) section

1. [Overview](#overview)
2. [Minimal setup](#minimal-setup)
    1. [With BED input](#with-bed-input)
    2. [With GTF/GFF3 input](#with-gtfgff3-input)
3. [Annotation filtering](#annotation-filtering)
    1. [Transcript-level artefacts](#transcriptlevel-artefacts)
        1. [“Hard” filters](#hard-filters)
        2. [Short exon filter](#short-exon-filter)
        3. [Short intron filter](#short-intron-filter)
        4. [Nonsense-mediated decay (NMD) filter](#nonsensemediated-decay-nmd-filter)
        5. ["Soft-filtered” transcript rescue](#soft-filtered-transcript-rescue)
    2. [Gene-level artefacts](#genelevel-artefacts)
        1. [Gene model fragmentation (fission)](#gene-model-fragmentation-fission)
        2. [Gene fusion](#gene-fusion)
4. [Transcript/gene naming](#transcriptgene-naming)
5. [Intron classification with intronIC]()
6. [CESAR2 profile generation]()
7. [Output](#output)
    1. [`${prefix}.toga.transcripts.bed`](#prefixtogatranscriptsbed)
    2. [`${prefix}.toga.isoforms.tsv`](#prefixtogaisoformstsv)
    3. [`${prefix}.toga.U12introns.bed`](#prefixtogau12intronsbed)
    4. [`${prefix}.toga.genes.bed`](#prefixtogagenesbed)
    5. [`${prefix}.sleasy.exons.2bit`](#prefixsleasyexons2bit)
    6. [`rejected_items.tsv`](#rejecteditemstsv)
    7. [`rename_map.tsv`](#renamemaptsv)
    8. [`fission_map.tsv`](#fissionmaptsv)
    9. [`fusion_map.tsv`](#fusionmaptsv)
    10. [Immunoglobulin annotation files](#immunoglobulinannotationfiles)
8. [Additional features]()

# 1. Overview
Given a reference genome sequence and a minimal file with coding transcripts’ coordinates, all the remaining [input files](https://github.com/hillerlab/TOGA2/wiki/Input-files) can be generate with the TOGA2 `prepare-input` mode. In brief, the command does the following:

1. Filters the transcript input from transcript-level artefacts (shifted reading frames, bogus short exons/introns)
2. If gene-level annotation is available, resolves gene-level artefacts (gene model fragmentation, gene fusion);
3. Classifies all input annotation introns with [intronIC](https://github.com/glarue/intronIC)
4. Extract splicing donor and acceptor patterns and prepares [CESAR2](https://github.com/hillerlab/CESAR2.0) profiles for each intron class.

The detailed pipeline looks as follows:
<table align="center">
  <tr><td align="center"><img src="https://github.com/hillerlab/TOGA2/blob/main/wiki/prepare-input_diagram.png" width="450" alt="prepare-input flowchart"></td></tr>
  <tr><td align="center"><b>Figure 1.</b> TOGA2 <code>prepare-input</code> mode flowchart. Figure is prepared with Claude Sonnet 5.5.</td></tr>
</table>

>[!TIP]
>The command can be invoked directly from `toga2.py`: `toga2.py prepare-input`. If launched with no arguments or with either of `-h/-help/--help` flags, the command will provide detailed help message.

# 2. Minimal setup
By default, `prepare-input` requires two named arguments to proceed:
* `--ref_2bit` is a path to the reference genome sequence, in 2bit format
* `--ref_annot` is a path to the source reference annotation file, either in BED or in GTF/GFF3 format

The exact minimal settings differ depending on the `--ref_annot` file format. In addition, running `prepare-input` with NCBI-style GTF/GFF3 input yields additional input files (see [Output](#output) section for more details).

## With BED input
```
toga2.py prepare-input --ref_2bit my_ref.2bit --ref_annot my_ref.bed
```

## With GTF/GFF3 input
```
toga2.py prepare-input --ref_2bit my_ref.2bit --ref_annot my_ref.gtf --annot_format gtf
```
, or, if a GFF3 file is provided:
```
toga2.py prepare-input --ref_2bit my_ref.2bit --ref_annot my_ref.gff3 --annot_format gff
```

# 3. Annotation filtering
## 3.1. Transcript-level artefacts
### 3.1.1. “Hard” filters
### 3.1.2. Short exon filter
### 3.1.3. Short intron filter
### 3.1.4. Nonsense-mediated decay (NMD) filter
### 3.1.5. "Soft-filtered” item rescue
## 3.2. Gene-level artefacts
### 3.2.1. Gene model fragmentation (fission)
### 3.2.2. Gene fusion

# 4. Transcript/gene naming

# 5. Intron classification with intronIC

# 6. CESAR2 profile generation

# 7. Output
By default, the results are saved to `` directory. A custom output path can be set with `--output` option.  
All file names are prepended with a reference prefix set with `--prefix` option. By default, the prefix is kept empty; nonetheless, it is 
highly recommended to set `--prefix` to keep track of input files across different references. The breakdown below assumes that the `--prefix` is set to a non-empty value.

## `${prefix}.toga.transcripts.bed`
## `${prefix}.toga.isoforms.tsv`
## `${prefix}.toga.U12introns.bed`
## `${prefix}.toga.genes.bed`
## `${prefix}.sleasy.exons.2bit`
## `rejected_items.tsv`
## `rename_map.tsv`
## `fission_map.tsv`
## `fusion_map.tsv`
## Immunoglobulin annotation files

# 8. Additional features