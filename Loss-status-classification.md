# Contents
1. [Loss statuses in TOGA2](#loss-statuses-in-toga2)
2. [Projection loss classification](#projection-loss-classification)
    1. [Loss status inference](#loss-status-inference)
        1. [Exon presence](#exon-presence)
        2. [Inactivating mutations](#inactivating-mutations)
        3. [Coding sequence integrity statistics](#coding-sequence-integrity-statistics)
        4. [Criteria for loss statuses](#criteria-for-loss-statuses)
    2. [Paralogous projections](#paralogous-projections)
    3. [Processed pseudogene projections](#processed-pseudogene-projections)
    4. [Loss status visualising in the genome browser](#loss-status-visualising-in-the-genome-browser)
3. [Transcript and gene loss classification](#transcript-and-gene-loss-classification)
    1. [Transcripts/genes with spanning chain projections](#transcriptsgenes-with-spanning-chain-projections)
    2. [Transcripts/genes with paralogous projections only](#transcriptsgenes-with-paralogous-projections-only)
    3. [Retrogenes do not rescue a gene loss](#retrogenes-do-not-rescue-a-gene-loss)

>[!TIP]
>If you’re looking for a color/RGB code reference for gene loss categories, go to [Loss status visualising in the genome browser](#loss-status-visualising-in-the-genome-browser)

The loss status provides information about the intactness of the reading frame and is inferred at the level of projections, transcripts and genes, as follows. 
1. Query projections are classified at the `alignment` step based on the profile of gene-inactivating mutations (frameshifting deletions and insertions, stop codon mutations, exon deletions, disruption of the splice site dinucleotides) and coding sequence similarity statistics. Exon presence is inferred by sequence identity to the reference, whether the exon sequence aligns in the genome alignment chain, and SpliceAI splice site scores. 
2. Reference transcripts are classified at the `loss_summary` step based on the loss statuses of all their orthologous projections in the query. The highest loss status of all orthologous projections is estimated based on the loss status precedence order (see below) and assigned to the reference transcript.
3. Reference genes are handled similar to reference transcripts; their loss status is the highest loss status of their transcripts. To enable gene-level loss analysis, you must provide reference gene-to-transcripts mapping file (`--isoform_file`)

>[!NOTE]
>If `--isoform_file` is not provided, gene-level loss classification does not appear in the final results at all. If your reference organism is known not to employ alternative splicing and has a perfect 1:1 gene-to-transcript correspondence, you can treat transcript level loss classification as that of gene level.

>[!NOTE]
>While listing loss statuses for reference genes, TOGA2 does not explicitly infer loss status for query genes. However, you can deduce query gene loss status either from their name prefixes (see [Query projection & gene notation](https://github.com/hillerlab/TOGA2/wiki/Query-projection-&-gene-notation)) or by checking the loss statuses of the respective projections.

# Loss statuses in TOGA2

TOGA2 uses six different loss statuses, reflecting reading frame intactness and assembly completeness, and the degree of confidence. 
1. *Fully Intact* (*FI*). This status is new in TOGA2 and indicates that the projection has a completely intact reading frame, without any inactivating mutations. 
2. *Intact* (*I*). This status refers to projections where the middle 80% of the CDS is present (not missing sequence) and lacks inactivating mutation. However, mutations can be present in the N- or C-terminal 10% of the reading frame, and potentially indicate alterations in the proteins termini. 
3. *Partially Intact* (*PI*). For such projections, at least 50% of the CDS is present and the middle 80% of the CDS lacks inactivating mutations. The difference to Intact is that some parts of the CDS are missing from the assembly (potentially due to assembly gaps). These projections often encode functional proteins, but the evidence is weaker.
4. *Uncertain Loss* (*UL*). This status indicates that presence of at least one mutation that is treated as an inactivating mutation; however, evidence is not strong enough to infer that projection can no longer encode a functional protein. The word “uncertain" reflects that such projections may represent (i) early stages of a transcript loss (where not enough inactivating mutations have accumulated), (ii) rare base errors in the assembly (false mutations), or (iii) conserved genes, where individual exons are no longer conserved or mis-predicted by TOGA2.
5. *Lost* (*L*). This status indicates that there is strong evidence that the projection can no longer encode a functional protein. Loss is typically inferred by the presence of several inactivating mutations affecting at least two exons or extensive sequence deletions. The exon lengths are taken into account in cases where a single exon covers a substantial part (≥40%) of the CDS. To infer the loss status, TOGA2 implements a similar but updated and improved logic as TOGA1. 
6. *Missing* (*M*). Projections for which less than 50% of the CDS is present and the middle 80% of the CDS lacks inactivating mutations. For such projections, there is currently no evidence for loss; however, the uncertainty is higher as more than half of the CDS is missing. Note that *Missing* transcripts can also arise if there is no genome alignment chain that spans the transcript. 

The following two statuses reflect orthology instead of reading frame intactness. These categories are specifically reserved for the projection level.

7. *ParaloGous* (*PG*). Special category for projections classified as paralogous by TOGA2’s machine learning classifier. Paralogous projections are only retained if the respective query locus does not have an orthologous projection. *PG* projections get their reading frame intactness status (1-6) just like orthologous projections.  
9. *Processed Pseudogene* (*PP*). A new status in TOGA2 that refers to projections classified as processed pseudogene copies. These projections tend to have deletions of introns (arising from reverse transcription of spliced mRNAs). In case, processed pseudogene projections overlap orthologous or PG projections at a query locus, they are ignored. If a *PP* projection encodes an intact reading frame (*FI* or *I*), it can be annotated as a retrogene candidate. 

The last status does not reflect either reading frame preservation nor orthology and serves as placeholder for discarded items.

9. *Undefined* (*N*). Items (projections, reference transcripts, reference genes) discarded for purely technical reasons, usually prior to orthology classification step. Examples for this category are: frameshifted reference transcripts in the input annotation (CESAR cannot deal with them); chimeric projections overlapping two non-overlapping projections of the same transcript; and reference genes which have all their transcripts/projections discarded for technical reasons.

>[!NOTE]
>Original TOGA had *Partially Missing* (*PM*) loss category for mutation-affected transcripts with more than 50% of the CDS missing in the query. This category was removed in TOGA2 due to ambiguity of interpretation; items previously classified as *PM* get either *UL* or *M* category in TOGA2, depending on sequence presence and intactness.

# Projection loss classification
## Loss status inference
The loss status of Projections is inferred right after the CESAR2 `alignment` step. Loss status assignment depends on the following:
* exon presence: how many exons are classified as Present, Missing, or Deleted, and how large the fraction of each exon presence class is compared to the exon number in the reference;
* coding sequence intactness: how many codons of the reference transcript are present in the query and lack inactivating mutations; see 
[Computing CDS integrity statistics](https://github.com/hillerlab/TOGA2/wiki/Computing-CDS-integrity-statistics)  for a more detailed explanation;
* inactivating mutations profile: which mutations the projection has, what they are and where in the coding sequence they are located.

Projection loss classification logic is summarized in the following flowchart. When interpreting loss status of individual projections, we suggest that you refer to this flowchart and the feature explanation below.
```
HERE BE FIGURE
```
***Abbreviations**: CDS - Coding sequence. See below for detailed explanation of classification features.*

### Exon presence
Each exon annotated by CESAR2 gets one of the following categories based on their alignment similarity to the reference counterpart, coincidence with the chain-predicted location, and SpliceAI support:
* Present (I*): Exons for which the CESAR2 annotation is considered trustworthy. To be considered Present, annotated exon must fulfill at least one of the following requirements:
    * Overlap its alignment chain-defined locus (if it exists) by at least one base;
    * Has nucleotide identity to the reference exon of at least 45% and a Blosum score of translated sequence of at least 20%    
    * Has both of its splice sites supported by a SpliceAI probability of threshold value or higher (0.02 by default); for terminal (first or last) exons,  only their single splice site is evaluated.
* Missing (M): Exons which do not meet any of the criteria above and either lie outside of the chain boundaries or have assembly gaps in their search space. Exons whose alignments have 90% percent or more comprised by ambiguous symbols (“N”, which is typically used to indicate assembly gaps) also fall in this category regardless of them meeting the requirements above.
* Deleted (D): Exons that do not meet any of the requirements for Present exons and do not qualify as Missing. 

>[!IMPORTANT]
>*for historical reasons, Present exons are sometimes referred to as Intact, hence the abbreviation. The name Intact is deprecated since Present exons can still harbour inactivating mutations or have low identity to reference.

Missing and Deleted exons are considered absent from the projection and are not reported in the final annotation files, such as `query_annotation.bed`, `query_annotation.with_utrs.bed`, and BigBed files. Missing and Deleted exon statuses are considered inactivating mutation events (see below); respective mutation entries appear in the `inactivating_mutations.tsv` file.
Individual exons comprising ≥40% of the CDS in the reference transcript are referred to as “large" exons. Large exons are given a higher weight as they make up a large fraction of the transcript. E.g. deletion of such an exon is sufficient for a projection to be considered *Lost* (see below).
For more information on how exons are annotated in TOGA2, how alignment similarity to reference transcript is estimated, and how exon presence is inferred, consult the [Exon annotation]() page.

### Inactivating mutations

### Coding sequence integrity statistics

### Criteria for loss statuses

## Paralogous projections

## Processed pseudogene projections

## Loss status visualising in the genome browser
Each loss status is represented by its own colour in the genome browser. Following the [BED](https://genome.ucsc.edu/FAQ/FAQformat.html#format1) file format, projection loss status colors are encoded as RGB values in column 9 of all projection-containing BED files (e.g., `query_annotation.bed`, `query_annotation.with_utrs.bed`, and UCSC browser track BigBed files).

| Loss status | Abbreviation | Color | Color RGB |
| ----------- | ------------ | ----- | --------- |
| *Fully Intact* | *FI* | Navy blue | 0,0,100 |
| *Intact* | *I* | Blue | 0,0,200 |
| *Partially Intact* | *PI* | Cyan blue | 0,200,255 |
| *Uncertain Loss* | *UL* | Salmon | 255,160,120 |
| *Lost* | *L* | Red | 255,50,50 |
| *Missing* | *M* | Grey | 130,130,130 |
| *Paralogous* | *PG* | Brown | 159,129,112 |
| *Processed Pseudogene* | *PP* | Pink | 250,50,200 |
| *Undefined* | *N* | NA* | NA* |

**Undefined* projections do not appear in the final results, including browser files.

# Transcript and gene loss classification
## Transcripts/genes with spanning chain projections
## Transcripts/genes with paralogous projections only
## Retrogenes do not rescue a gene loss