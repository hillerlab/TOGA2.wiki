### Assembly gap

### Chain

### Compensation

### Exon

### Gene

### Inactivating mutation

### Isoform
Same as Transcript [2]; a distinct type of transcripts encoded by a given gene.

### Isoform file
A two-column file containing gene-to-transcripts mapping. Each line corresponds to a single gene-transcript pair (the so-called ‘long data’ format). Generally, the term refers to gene-transcript mapping for the reference genome assembly, provided to TOGA2 with `--isoform_file` argument. A counterpart for the resulting query annotation is `query_genes.tsv` file. 

### Loss status

### Masked mutation

### Ortholog

### Orthologous chain

### Orthologous projection

### Paralog

### Paralogous chain

### Paralogous projection

### Processed pseudogene

### Projection
A single query transcript isoform annotated based on a single reference transcript isoform and (generally) a single genome alignment chain aligning this isoform to query genome. Projections are core units of TOGA2 annotation, with multiple overlapping projections forming a single query gene. 

### Retrogene

### Second-best projection

### TOGA
A Tool to infer Orthologs from Genome Alignments. Depending on the context, the name may refer specifically to the original [TOGA](https://github.com/hillerlab/TOGA) tool, but generally is used for both TOGA and TOGA2.

### TOGA1
The original version of [TOGA](https://github.com/hillerlab/TOGA) published in 2023 ([DOI: 10.1126/science.abn31](https://doi.org/10.1126/science.abn3107))

### TOGA2
The direct successor of TOGA(1), hosted in this repository.

### Transcript
1. (Generally) A single RNA molecule produced during the transcription process, or
2. (TOGA2 terminology) Same as transcript isoform: a distinct type of transcripts encoded by a given gene, or
3. (TOGA2 terminology) reference transcript isoform; query transcripts are usually referred to as projections