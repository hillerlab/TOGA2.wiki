# Contents
The detailed information on each file is given below.

## Gene annotation

Data on transcripts and genes annotated in the query assembly
* [query_annotation.bed](#query_annotationsbed)
* [query_annotation.with_utrs.bed](#query_annotationwith_utrsbed)
* [query_annotation.gtf(.gz)](#query_annotationgtfgz)
* [query_genes.tsv](#query_genestsv)
* [query_genes.bed](#query_genesbed)
* [processed_pseudogenes.bed](#processed_pseudogenesbed)

## Orthology inference
Files describing homology relationships between reference and query items, 

* [orthology_scores.tsv](#orthology_scorestsv)
* [orthology_classification.tsv](#orthology_classificationtsv)

## Gene classification
Data on functional conservation of annotated homologs, gene loss, and inactivating mutations in the query

* [loss_summary.tsv](#loss_summarytsv)
* [inactivating_mutations.tsv](#inactivating_mutationstsv)

## Alignments
Alignments between reference transcripts and their annotated homologs in the query

* [codon_aln.fa(.gz)](#codon_alnfagz)
* [exon_aln.fa(.gz)](#exon_alnfagz)
* [protein_aln.fa(.gz)](#protein_alnfagz)

## Annotated sequences
Full sequences for annotated transcripts

* [nucleotide.fa(.gz)](#nucleotidefagz)
* [protein.fa(.gz)](#proteinfagz)
* [exon_seqs.2bit](#exon_seqs2bit)

## Information about the TOGA2 run
Overview of TOGA2 results, including items discarded from the final output

* [rejected_items.tsv](#rejected_itemstsv)
* [toga.table(.gz)](#togatablegz)
* [summary.txt](#summarytxt)


# Definitions
A **projection** refers to a transcript of a reference gene that corresponds to a locus in the query genome. If you attached the gene symbol or identifiers to the transcript identifiers (`transcriptID#geneID`, which is recommended), a projection is given as `transcriptID#geneID#chainID`, where chain ID refers to the identifier (a number) of the chain, which uniquely connects the reference locus to the specific query locus. If transcript identifiers do not contain the gene identifier (no #geneID in its name), the projection is given as `transcriptID#chainID`.

Based on how TOGA2 classifies the transcript in the query locus, a projection can be **orthologous**, **paralogous** or a **processed pseudogene**, a reverse transcribed splice mRNA that was inserted in the query genome. 

By default, each projection corresponds to a pair of a single reference transcript and a single alignment chain. In case of fragmented genome assemblies, where a gene is split across several scaffolds, a single transcript can have multiple orthologous projections through multiple chains, each of which aligns different reference exons to different query loci (the different scaffolds containing parts of the orthologous gene). Such cases can also arise due to alignment chain artifacts. In both cases, TOGA2 can restore the full query transcript by joining the orthologous fragments. In transcript-wise BED files (query_annotation.bed, query_annotation.with_utrs.bed), each fragment has its own BED entry and is named as  `transcriptID#geneID#chainID1,chainID2$fragmentID`.

Query genes are inferred from the annotated projections as connected components of projection overlap graph. Simply put, two projections overlapping by at leas one coding sequence base on the same strand are attributed to the same query gene. Additional constraints ensure that orthologous, paralogous, and processed pseudogene projections do not merge into single genes.

For more information on projection and gene naming, see [Query projection & gene notation](https://github.com/hillerlab/TOGA2/wiki/Query-projection-&-gene-notation) section.

# Gene annotation

## query_annotations.bed

The ultimate TOGA2 annotation output, containing all projections annotated by TOGA2 in [BED12](https://genome.ucsc.edu/FAQ/FAQformat.html#format1) format. This file contains:

It includes three types of projections.

* Orthologous projections. Note that those include not functionally intact projections, but also those classified as lost or missing. 
* Paralogous projections (PGs). If TOGA2 does not classify any projections for a given transcript as orthologous, it uses paralogous projections chains for annotation. These projections are discarded if they overlap orthologous predictions from different transcript; if such projection survives to the end of the pipeline, TOGA2 assumes that the query locus contains a coding gene that it fails to assign orthology relation to, and includes it into the final annotation. Paralogous projections are labeled as `transcriptID#geneID#chainID#paralog` (grep for “#paralog” can be used to extract or exclude these projections).
* Retrogene candidates, or processed pseudogenes with an intact open reading frame. Retrogene candidates are labeled as `transcriptID#geneID#chainID#retro` (grep for “#retro” can be used to extract or exclude these projections).  
>[!NOTE]
>Retrogene projections appear in the top level annotation files <u>only</u> if `--annotate_processed_pseudogenes` flag was set
In addition, multiple fragments of fragmented orthologous projections (see above) are listed as separate BED entries, with each fragment bearing a number ID prepended with dollar sign (‘$’): transcriptIDl#chainID1,chainID2$fragmentID.

A sample line from `query_annotation.bed` looks like:
```
chr4	120267916	120287252	NM_001291281.3#FOXO6#5	0	-	120267916	120287252	0,0,100	3	475,593,414,	0,673,18922,
```
[BED12](https://genome.ucsc.edu/FAQ/FAQformat.html#format1) fields are:
* `chrom`: name of the chromosome (contig, scaffold, etc.) the projection was annotated in (`chr4`);
* `chromStart`: start of the annotated item in the query (`120267916`);
* `chromEnd`: end of the annotated item in the query (`120287252`);
* `name`: projection name in TOGA2 notation (input_transcript#chain_number(s)) (`NM_001291281.3#FOXO6#5`)
    * Intact processed pseudogenes/retrogenes are designated with “#retro” postfix, e.g. NM_001354845.2#CCNB1#26913#retro
* `score`: set to `0` in the output BED files;
* `thickStart`: start of the annotated coding sequence in the projection (`120267916`);
    * in `query_annotation.bed`, equals `chromStart`
* `thickEnd`: end of the annotated coding sequence in the projection (`120287252`); 
    * in `query_annotation.bed`, equals `chromEnd`:
* `itemRgb`: colour in RGB format corresponding to the projection loss status (`0,0,100`);
* `blockCount`: number of exons in this projection (`3`);
* `blockSizes`: exon sizes, listed from 5’ to 3’ (`475,593,414`);
* `blockStarts`: relative start positions of exons, listed from 5’ to 3’ (`0,673,18922,`). Position 0 corresponds to `chromStart`

For each bed record, we list all exons that are passed the annotation quality filters. Exon candidates that did not pass these filters and are then classified as missing or deleted and are not included in these bed records. For original transcript BED file, including discarded exons and projections, see `meta/query_annotation.with_discarded_exons.bed`. 

## query_annotation.with_utrs.bed

Counterpart of query_annotation.bed with added untranslated regions (UTR) annotation, in [BED12](https://genome.ucsc.edu/FAQ/FAQformat.html#format1) format. Does not appear if TOGA2 `--no_utr_annotation` flag was set.
```
chr4	120267078	120287743	NM_001291281.3#FOXO6#5	0	-	120267916	120287252	0,0,100	3	1313,593,905,	0,1511,19760,
```
Field specification is the same as in `query_annotation.bed`. Important differences are:
* If `chromStart` != `thickStart`, the projection has annotated UTR sequence upstream (from the 5’-side). Likewise, if `chromEnd` != `thickEnd`, projection has an annotated UTR from the downstream (3’) side;
* `blockCount` contains the total number of exons, including both protein-coding and untranslated ones. Exon containing both coding and untranslated sequence are counted once;
* `blockSizes` and `blockStarts` contain sizes and relative start positions for both coding and untranslated exons. xon containing both coding and untranslated sequence are counted once.

## query_annotation.gtf(.gz)
Same as query_annotation.with_utrs.bed, but in [gtf format](https://github.com/The-Sequence-Ontology/Specifications/blob/master/gvf.md). Compressed into gzip format by default. By default, corresponds to `query_anottation.with_utrs.bed` file contents; if the `--no_utr_annotation` flag was set, corresponds to `query_annotation.bed` instead.

```
#provider: bed2gtf
#version: 1.9.3
#contact: https://github.com/alejandrogzi/bed2gtf
#date: 2025-11-14
chr1	bed2gtf	gene	3199821	3671794	.	-	.	gene_id "ENSG00000206579";
chr1	bed2gtf	transcript	3199821	3671794	.	-	.	gene_id "ENSG00000206579"; transcript_id "ENST00000327381.7#XKR4#143";
chr1	bed2gtf	exon	3199821	3216968	.	-	.	gene_id "ENSG00000206579"; transcript_id "ENST00000327381.7#XKR4#143"; exon_number "3"; exon_id "ENST00000327381.7#XKR4#143.3";
chr1	bed2gtf	stop_codon	3216022	3216024	.	-	0	gene_id "ENSG00000206579"; transcript_id "ENST00000327381.7#XKR4#143"; exon_number "3"; exon_id "ENST00000327381.7#XKR4#143.3";
chr1	bed2gtf	CDS	3216025	3216968	.	-	2	gene_id "ENSG00000206579"; transcript_id "ENST00000327381.7#XKR4#143"; exon_number "3"; exon_id "ENST00000327381.7#XKR4#143.3";
chr1	bed2gtf	exon	3421702	3421901	.	-	.	gene_id "ENSG00000206579"; transcript_id "ENST00000327381.7#XKR4#143"; exon_number "2"; exon_id "ENST00000327381.7#XKR4#143.2";
```

## query_genes.tsv

List of genes inferred from orthologs, paralogs, and retrogene candidates that TOGA2 annotated. The file is a tab-separated list of all orthologous projections that are assigned to a query gene or retrogene candidate. The list is always given as pairs of: 

* `query_gene`: name of query gene/locus
* `projection`: projection identifier for a transcript annotated by TOGA2 in this locus

Each gene is named after the gene(s) isoforms of which were used for projection annotation in this locus. For intact orthologous genes, only the intact projections are accounted for when naming the gene.

Inactivated orthologous genes get either `missing_` or `lost_` prefix depending on the highest projection loss status in this locus.

Paralogous projection that reached the final steps of TOGA2 pipeline are guaranteed not to overlap orthologous predictions, being the only source of coding gene presence in the query locus. Each paralogous projection or a group of overlapping paralogous projections form a a gene marked by the `paralog_` prefix.

Retrogenes originate via reverse transcription of a mature messenger RNA and still contain an intact reading frame. If expressed, retrogenes are candidates for novel coding genes, which is why TOGA2 includes them in this file (and in the `query_annotation*` above). Retrogenes are marked by the gene name prefix `retro_`. 

```
query_gene	projection
ENSG00000206579	ENST00000327381.7#XKR4#143
ENSG00000104237	ENST00000636932.1#RP1#143
ENSG00000104237	ENST00000220676.2#RP1#143
lost_XM_041680557	XM_041680557.1#LOC100129098#143
missing_ENSG00000168116	ENST00000545356.5#KIAA1586#82294
paralog_XM_011546186	XM_011546186.2#LOC124900597#183625#paralog
retro_ENSG00000029993	ENST00000325307.12#HMGB3#13785#retro
```
Note that this file represents gene-projection in ‘long data’ format: if multiple projections correspond to a single query gene, each of these gets a separate line in the file.

## query_genes.bed

[BED6](https://genome.ucsc.edu/FAQ/FAQformat.html#format1) file containing coordinates for genes listed in `query_genes.tsv`:
```
chr1	3216021	3671348	ENSG00000206579	0	-
chr1	4120003	4352825	ENSG00000104237	0	-
chr1	4479065	4479462	lost_XM_041680557	0	+
chr1	33805338	33814358	missing_ENSG00000168116	0	-
chr1	12120804	12120959	paralog_XM_011546186	0	-
chr1	4880048	4880651	retro_ENSG00000029993	0	-
```

## processed_pseudogenes.bed

Processed pseudogene annotation in [BED](https://genome.ucsc.edu/FAQ/FAQformat.html#format1)9/BED12 format. The number of columns depends on TOGA2 starting settings:

* if `--annotate_processed_pseudogenes` is set, the file contains annotated pseudogene projections in BED12 format; RGB colour in column 9 represents the loss status of the projection: 
```
chr14	103370464	103371423	ENST00000222286.9#GAPDHS#294601	0	-	103370464	103371423	255,160,120	1	959,	0,
```
* otherwise, overlapping query spans are merged into processed pseudogene regions and presented in BED9 format; RGB colour in column 9 is set to pink:
```
chr14	103370464	103371423	ENST00000222286.9#GAPDHS#294601	0	-	103370464	103371423	250,50,200
```

# Orthology inference

## orthology_scores.tsv

Table of orthology probabilities predicted by the XGBoost classifier for all projections. Direct successor of TOGA1’s `temp/orthology_scores.tsv` file. 


```
transcript	chain	pred
ENST00000249284.3#TAS2R16	510467	0.003924538381397724
```
Contains the following three columns:

* `transcript`: reference transcript name (ENST00000249284.3#TAS2R16);
* `chain`: chain identifier (510467);
* `pred`: orthology probability according to the classifier (`0.003924538381397724`). Special values are reserved for programmatically defined projection classes, where the classifier results cannot be applied:
    * -1.0 - for spanning chains
    * -2.0 - for processed pseudogenes

## orthology_classification.tsv

A five-column tab-separated file describing orthology relationship of genes/transcripts between reference and query. Direct successor of TOGA1’s `orthology_classification.tsv`.

```
t_gene	t_transcript	q_gene	q_transcript	orthology_class
ENSG00000000003	ENST00000373020.9#TSPAN6	ENSG00000000003	ENST00000373020.9#TSPAN6#11	one2one
```
Columns are:
* `r_gene`: reference gene symbol (ENSG00000000003); if --isoforms file is not provided, reference transcript name is used instead; 
* `r_transcript`: reference transcript name (ENST00000373020.9#TSPAN6);
* `q_gene`: query gene name (ENSG00000000003);
* `q_transcript`: query transcript name (ENSG00000000003);
* `orthology_class`: orthology relationship class (one2one)

Orthology relationship classes correspond to TOGA1 categories:
* one2zero: reference gene has no annotated orthologs in the query, or all of its projections were classified as lost/missing; 
* one2one: reference gene has precisely one ortholog in the query; 
* one2many: reference gene has more than one ortholog in the query, indicating gene duplication in the query or gene loss in the reference;
* many2one: multiple reference genes are orthologous to a single query locus; indicates gene loss in the query or gene duplication in the reference;
* many2many: confounded orthology relationship, with multiple reference genes being classified as orthologous to multiple shared query loci.

# Gene conservation

## inactivating_mutations.tsv

Tab-separated table containing data on all identified mutations. This file is similar to  inact_mut_check.tsv from TOGA1; however, its format was restructured and features referring to projections are now listed in `meta/transcript_meta.tsv`

>[!NOTE]
>For the sake of consistency with TOGA1, this file contains data on all tracked mutations, including those not treated as inactivating (start/stop codon losses, U12/non-canonical U2 splice sites, compensated frameshifts, and intron gains). Consult 
[Inactivating mutations]() for more information on mutation types and their impact on loss status classification.

```
projection	exon	triplet	ref_codon	chrom	start	end	type	description	is_masked	masking_reason	mut_id
ENST00000315273.4#ASAP2#4707	2	43_67	43_67	chr12	23313321	23313334	Missing exon	-	NOT_MASKED	-	MIS_1
```
The table contains 12 columns:
* `projection`: projection name in TOGA2 notation (input_transcript#chain_number(s)) (`ENST00000315273.4#ASAP2#4707`)
* `exon`: exon number; numeration is 1-based, corresponds to reference exon structure, and accounts for coding exons only (`2`);
* `triplet`: number of affected codon (triplet) in the codon alignment produced by TOGA2 (`43_67`);
    * Triplet numeration is 1-based;
    * If mutation spans over m multiple triplets, first and last triplet numbers are provided separated with underscore;
* `ref_codon`: number of affected codon in the reference sequence (the first codon is codon 1) (`43_67`)
    * Reference codon numeration is 1-based;
    * If mutation spans over m multiple codons, first and last codon numbers are provided separated with underscore;
* `chrom`: query contig/scaffold/chromosome name (`chr12`);
* `start`: start position of the mutation or the affected codon in the query (`23313321`);
* `end`: end position of the mutation or the affected codon in the query (`23313334`);
* `type`: mutation type (`Missing exon`);
* `description`: extended mutation description, if available (`-`);
* `is_masked`: specifies whether the mutation is treated as inactivating (NOT_MASKED) or not (MASKED); Only NOT_MASKED mutations are considered when determining the gene classification (intact, lost etc)
* `masking_reason`: if a mutation is MASKED, this field explains the reason for masking (`-`);
* `mut_id`: internal mutation identifier; numeration is projection-specific (`MIS_1`)
For the list of mutation types and masking reasons, as well as their impact on loss classification, consult the 
[Inactivating mutations]()  page.

## loss_summary.tsv

Three-column tab-separated table listing the classification of projections, transcripts and genes in the query. Successor of TOGA1’s loss_summ_data.tsv. 
```
level	entry	status
PROJECTION	ENST00000641156.1#OR56A4#1995	FI
TRANSCRIPT	ENST00000641156.1#OR56A4	FI
GENE	ENSG00000183389	FI
```
Columns in the file are:
* `level`: `PROJECTION` for query projections, `TRANSCRIPT` for reference transcripts, and `GENE` for reference genes;
* `entry`: entity’s ID;
* `status`: entity’s loss status

Loss statuses for projections in the query are imported from meta/transcript_meta.tsv. At the transcript level, the classification is inferred by considering all orthologous projections of the respective transcript in the query and the ranking below. Similarly, if `--isoform_file` argument is provided (recommended), the classification of the gene is inferred by considering all its transcripts (isoforms), otherwise  `GENE`-level entries do not appear in the file.

>[!IMPORTANT]
>At the level of projections, `loss_summary.tsv` lists the reading frame intactness classification (*FI*, *I*, *PI*, *UL*, *L*, *M*) of all projections, as this informs about the projection's reading frame status at the query locus and also determines their color code in the genome browser visualisation. This also holds for ParaloGous projections and processed pseudogene projections with one exception: if a PG or processed pseudogene projection is classified as *Lost* or *Missing*, its status will be *PG* or *PP*, respectively. 
At the level of transcripts or genes, transcripts/genes inferred from ParaloGous or  projections (in both cases no ortholog is found in the query locus), get the *PG* status. Processed pseudogenes/retrogenes are ignored towards transcript/gene loss status inference.

For gene loss classification procedure and available loss classes, consult the 
[Loss status classification]()  page

# Alignments

## codon_aln.fa(.gz)

Multi-FASTA file listing the pairwise codon alignments between reference and query nucleotide sequences for all projections. Compressed into gzip format by default.
Individual codons are separated by space. 
```
>ENST00000393432.9#HNRNPH1#13270| 13270 | CODON | REFERENCE
ATG ATG TTG GGC ACG GAA GGT GGA GAG GGA TTC GTG GTG AAG GTC CGG GGC TTG CCC TGG TCT TGC TCG GCC GAT GAA GTG CAG AGG TTT TTT TCT GAC TGC AAA ATT CAA AAT GGG GCT CAA GGT ATT CGT TTC ATC TAC ACC AGA GAA GGC AGA CCA AGT GGC GAG GCT TTT GTT GAA CTT GAA TCA GAA GAT GAA GTC AAA TTG GCC CTG AAA AAA GAC AGA GAA ACT ATG GGA CAC AGA TAT GTT GAA GTA TTC AAG TCA AAC AAC GTT GAA ATG GAT TGG GTG TTG AAG CAT ACT GGT CCA AAT AGT CCT GAC ACG GCC AAT GAT GGC TTT GTA CGG CTT AGA GGA CTT CCC TTT GGA TGT AGC AAG GAA GAA ATT GTT CAG TTC TTC TCA GGG TTG GAA ATC GTG CCA AAT GGG ATA ACA TTG CCG GTG GAC TTC CAG GGG AGG AGT ACG GGG GAG GCC TTC GTG CAG TTT GCT TCA CAG GAA ATA GCT GAA AAG GCT CTA AAG AAA CAC AAG GAA AGA ATA GGG CAC AGG TAT ATT GAA ATC TTT AAG AGC AGT AGA GCT GAA GTT AGA ACT CAT TAT GAT CCA CCA CGA AAG CTT ATG GCC ATG CAG CGG CCA GGT CCT TAT GAC AGA CCT GGG GCT GGT AGA GGG TAT AAC AGC ATT GGC AGA GGA GCT GGC TTT GAG AGG ATG AGG CGT GGT GCT TAT GGT GGA GGC TAT GGA GGC TAT GAT GAT TAC AAT GGC TAT AAT GAT GGC TAT GGA TTT GGG TCA GAT AGA TTT GGA AGA GAC CTC AAT TAC TGT TTT TCA GGA ATG TCT GAT CAC AGA TAC GGG GAT GGT GGC TCT ACT TTC CAG AGC ACA ACA GGA CAC TGT GTA CAC ATG CGG GGA TTA CCT TAC AGA GCT ACT GAG AAT GAC ATT TAT AAT TTT TTT TCA CCG CTC AAC CCT GTG AGA GTA CAC ATT GAA ATT GGT CCT GAT GGC AGA GTA ACT GGT GAA GCA GAT GTC GAG TTC GCA ACT CAT GAA GAT GCT GTG GCA GCT ATG TCA AAA GAC AAA GCA AAT ATG CAA CAC AGA TAT GTA GAA CTC TTC TTG AAT TCT ACA GCA GGA GCA AGC GGT GGT GCT TAC GAA CAC AGA TAT GTA GAA CTC TTC TTG AAT TCT ACA GCA GGA GCA AGC GGT GGT GCT TAT GGT AGC CAA ATG ATG GGA GGC ATG GGC TTG TCA AAC CAG TCC AGC TAC GGG GGC CCA GCC AGC CAG CAG CTG AGT GGG GGT TAC GGA GGC GGC TAC GGT GGC CAG AGC AGC ATG AGT GGA TAC GAC CAA GTT TTA CAG GAA AAC TCC AGT GAT TTT CAA TCA AAC ATT GCA XXX
>ENST00000393432.9#HNRNPH1#13270| 13270 | CODON | QUERY
ATG ATG CTG GGC ACA GAA GGC AGG GAG GGT TTC GTG GTG AAG GTC AGG GGC CTA CCC TGG TCC TGC TCT GCC GAT GAA GTG ATG CGC TTC TTT TCT GAT TGC AAA ATC CAA AAT GGC ACA TCA GGT ATC CGT TTC ATC TAT ACC AGA GAA GGC AGA CCA AGT GGT GAA GCA TTT GTT GAA CTT GAA TCA GAA GAT GAA GTG AAA TTG GCT TTG AAG AAG GAC AGA GAA ACC ATG GGA CAC AGA TAT GTT GAA GTA TTC AAG TCC AAT AGT GTT GAA ATG GAT TGG GTA TTG AAG CAT ACA GGT CCG AAT AGT CCC GAT ACT GCC AAT GAT GGC TTC GTC CGT CTT CGA GGA CTC CCG TTT GGC TGT AGC AAG GAG GAG ATT GTT CAG TTT TTT TCA GGG CTG GAA ATT GTG CCA AAT GGG ATG ACA CTG CCG GTG GAC TTT CAG GGG CGG AGC ACA GGG GAG GCC TTT GTG CAG TTT GCT TCA CAG GAG ATA GCT GAA AAG GCC TTA AAG AAA CAC AAG GAA AGA ATA GGG CAC AGG TAC ATT GAA ATC TTT AAG AGT AGC CGA GCT GAA GTC CGA ACC CAC TAT GAC CCC CCT CGA AAG CTC ATG GCT ATG CAA CGA CCA GGT CCC TAT GAT AGG CCA GGG GCC GGC AGA GGG TAT AAT AGT ATT GGA AGA GGG ACT GGG TTT GAA AGG ATG AGG CGG GGT GCC TAT GGT GGA GGG TAT GGA GGC TAT GAT GAT TAT GGT GGC TAT AAT GAT GGC TAT GGC TTT GGG TCT GAT AGA TTT GGA AGA GAT CTC AAT TAC TGT TTT TCA GGA ATG TCT GAT CAT AGA TAC GGA GAT GGT GGG TCC AGT TTC CAA AGC ACC ACA GGG CAC TGT GTA CAC ATG AGG GGA TTA CCT TAC AGA GCT ACT GAA AAT GAC ATT TAC AAT TTT TTC TCA CCT CTT AAC CCC ATG AGA GTA CAC ATT GAA ATT GGA CCT GAT GGC AGA GTT ACT GGT GAG GCA GAT GTT GAA TTT GCT ACT CAT GAA GAT GCC GTG GCA GCT ATG GCA AAA GAT AAG GCT AAT ATG CAA CAC AGA TAT GTG GAG CTC TTC TTA AAT TCT ACT GCA GGA ACA AGT GGT GGG GCT TAT GAT CAC AGC TAT GTA GAA CTC TTT TTG AAT TCT ACA GCA GGG GCA AGT GGT GGT GCT TAT GGT AGC CAA ATG ATG GGA GGG ATG GGC TTA TCC AAC CAG TCT AGT TAT GGG GGT CCT GCT AGC CAG CAG CTG AGT GGT GGT TAC GGG GGT GGT TAT GGT GGT CAG AGC AGT ATG AGT GGA TAT GAC CAA GTT CTG CAG GAA AAT TCC AGT GAC TAT CAG TCA AAC CTT GCG XXX
```
Fasta headers contain the following fields separated with pipe-with-whitespaces (‘ | ‘): 
* `projection`: projection name in TOGA2 notation (input_transcript#chain_number(s))  (`ENST00000393432.9#HNRNPH1#13270`)
* `chain_id`: number of the chain the projection was annotated through (`13270`); 
* `CODON`: keyword indicating that the sequence comes from the codon alignment file;
* `source`: indicates whether the sequence corresponds to reference transcript (REFERENCE) or query projection (QUERY)

## exon_aln.fa(.gz)

Multi-FASTA file listing the nucleotide sequence alignments per exon between reference and query exons. Compressed into gzip format by default.
Reference-query exon pairs are presented projection-wise in the ascending exon number order. Exon numeration starts with 1 and follows exon order in the reference transcript. This means, exons merged in the query due to precise intron deletion are still presented as separate entries; likewise, exons split in the query due to intron gain are presented as single entities, with query intron sequence given in lowercase. 
Note that only coding sequence exons are considered, even if untranslated region annotation was not disabled.
```
>ENST00000270112.7#HUNK#58 | 9 | 58 | reference_exon
GCCTCTCTGGACACCTGGACACGAGATCTTGAATTCCATGCCGTGCAG
>ENST00000270112.7#HUNK#58 | 9 | 58 | scaffold_3:1435950-1435998 | 81.25 | 74.42 | scaffold_3:1435950-1435998 | INC | ORTHOLOG | query_exon
GCCTCCCTGGACGCCTGGACGCGGGACCTGGACTTCCCTGCCGTGCGG
```
Fasta headers contain the following fields, separated with a pipe-with-whitespaces (‘ | ’) delimiter:
* For reference exons:
    * `projection`: projection name in TOGA2 notation (input_transcript#chain_number(s)) (`ENST00000270112.7#HUNK#58`)
    * `exon`: exon number (`9`)
    * `chain_id`: number of the chain the projection was annotated through (`58`)
    * `reference_exon`: keyword to indicate that the following sequence is the reference exon
* For query exons:
    * `projection`: projection name in TOGA2 notation (input_transcript#chain_number(s)) (`ENST00000270112.7#HUNK#58`)
    * `exon`: exon number (`9`)
    * `chain_id`: number of the chain the projection was annotated through (`58`)
    * `coordinates`: query coordinates given as scaffold:start-end (`scaffold_3:1435950-1435998`)
    * `%id`: %nucleotide identity between the reference and query exon (`81.25`)
    * `%blosum`: %BLOSUM score between the reference and query exon (`74.42`)
    * `expected_coordinates`: expected query coordinates, given as scaffold:start-end, based on the chain alignment (`scaffold_3:1435950-1435998`). **Note**: this can differ between the final annotated exon coordinates, as TOGA2 may shift splice sites or use additional flanking space for exon alignment.  This field is mostly relevant for debugging purposes.
    * `expected_locus`: correspondence to the expected locus (INC). This indicates whether the final exon coordinates overlap the expected locus with INC indicates that the locus intersects the expected coordinates by at least one base and EXCL indicates otherwise.
    * `orthology_status`: orthology status (`ORTHOLOG`). The keywords that are possible are `ORTHOLOG` for orthologous projections, `PARALOG` for paralogous projection, and `PROCESSED_PSEUDOGENE` for processed pseudogenes/retrogenes. 
    * `query_exon`: keyword to indicate that the following sequence is the query exon   

## protein_aln.fa(.gz)
Aggregated pairwise amino acid sequence alignments for annotated projections in FASTA format. Compressed into gzip format by default.
```
>NM_001252010.2#LUZP2#436 | PROT | REFERENCE
MKFSPAHYLLPLLPALVLSTR-QDYEELEKQLKEVFKERSTILRQLTKTSRELDGIKVNLQSLKNDEQSAKTDVQKLLELGQKQREEMKSLQEALQNQLKETSEKAEKHQATINFLKTEVERK-SKMIRDLQNE---AQQLTDLEQKLAVAKNELEKAA-LD-R-ESQMKAMKETV-QLCLTSVFRDQPPPPLSLITSNPTRMLLPPRNIASKLPDAAAKSK---PQQSASGNNESSQV-EST---KEGNPSTTACDSQD--EGR-PCSMKHKESPPSNATAETEPIPQ-KLQMPPCSECEVKKAPEKPLTSFEGMAAREEKIL*
>NM_001252010.2#LUZP2#436 | PROT | QUERY
MTCCPXLLILPLLQALVLSTSC----------K-CFPEKS--LKKLSNT---------NLK---------KQDNEKLV-LISRKC---------LKNE--EVKEK--KTQSGMILMATGLLRKVGRAV-DLTVEKKK-------EEELV------QKAAFLDNRG-----ATREMISQ---------ENNPPLNLIIEA---------GLIPKLVDFL---KEPREQQSS--QTKASQLTEQTLLRKE-NPGT-------NLERRILCXQMHFESCKAY----------SRSQ-----------APEHP------AEAKEDA--*
```
Fasta headers contain the following fields, separated with a pipe-with-whitespaces (‘ | ’) delimiter:
* `projection`: projection name in TOGA2 notation (input_transcript#chain_number(s))  (NM_001252010.2#LUZP2#436);
* `PROT`: keyword indicating that the sequence comes from the protein alignment file;
* `source`: indicates whether the sequence corresponds to reference transcript (REFERENCE) or query projection (QUERY)

# Annotated sequences

## nucleotide.fa(.gz)

A multi-FASTA file containing annotated query transcripts (coding sequences only). Compressed into gzip format by default.
```
>ENST00000315273.4#ASAP2#4707
ATGCCAGAACAGATCTCCGTGTCGGAATTCATAGCCGAGACCCTTGAGGACTACAAGGCGCCCACGGCCTATAGCTTCACCACGCGCACGGCCCAGTGCCGGGACACCATGTCGGCCATCGAGGAGGCCTTGGAGAAAATACTTAGTCTTACAACTCTCACGGGCGACGGCTTCAAGTTCCAATTTTTTGATGCCATTGTAAGTATGGGTGATCTACACAATAAATTGATTGACAAGAATTATAATGACTATAAAGAGACTTGCCAAGATTGAAGAATTCGAATCAATCCACACTTATCTCCTTGTACTAAGGTCAAATCTAAGTGGATCAAGGAACTTCATATAAAACCAGAGACACTGAAACTTATAGAGGAGAAAGTGGGGAAAAGCCTTGAAGATATGGGCACAGGGGAAAAATTCCTGAACAGAACAGCAATGGCTTGTGCTGTCTATGAAGTGCAGTGTGGGTATCCTGTACTTATGGTTATTATTCACTTTTTAGCACCACTCCAGCCATCTTTTAACAGAGCTACACTTGGGAAAACCATCATATTAAAAGACATTGTCAAAGTTCAAGAAGAAATGAAAGGTAATTTTCACGAGGGCCAAGATGCTCAGATTAAAAAATATTTTATGTTTGAGTCAATGCAGGGTTCTGGGCAGCCCCAGAGCAGCTTAGGACAGGTCAGGAAATTGAGGCTGAGAGGTAAGAAGAACCCTATCTCACTGGTTAGCTGTGTGTTGTCCCACTCAGAAGAGGTGGCTGAGCCATGTGAGACAGCTTACCACTCACTGGAGGCTTTCTGTAGGGCTCCTACCCTGCCCACAGAGGGCCTGGAGGCCCTTAAGGACACCAGACAGAACATTTCAGACCAGATGATTTATTCTATGATCCCAGCTGACTTTGTGAGGATGAAGAAGATGGACAACTGGCCAGCAAGTAACAGTGGGAGAATCAGTCCCAAGAGTTTCTCAAGACACACTGAGATAGGTGCTCAGTGCTCTCACCTTCTGTCTGTCTGTCTGTCTACCAGGCTGGCCTTGATCTCAGAAATCTGCCTGCCTCTGCCTCCCAAAGGCATTTCTTTTAAGTATATCGACGTTATTTTTTATTTATCTATTTTTAACTTGTCTGCAAAACATAAGGAAGCTGTTCAAGCCAGGGAATCAAGCCAGCAAAACAAAGATACATTAAGCAGGGAGAGGAGACTCAACCTCAGAGTTCTGGTGTGACAGCCATGAGAAGCAGCAGTACATGTTATCCAGCTCAATCAGAAAAAATCCTTTATGTGAAGGAAATGATATCCACATGGAGGAGGGGTTTCTTCCCCACCCCACCTCATCCAATCAGAATTCACACATGCTCCAGGCACAAGCTTAGGTCATTCACAGATAGGCTGACAGGTCTGGATCACGAGGAACTGTCCAGCCTGGCAGGCAGCCCACACATGCAGCCTCACTATGTGAAAAGTCACACTCTAGAAGGTTCTAGGTCCCTGTGTAGAAAGTGCCTGCCAATGTCTGCAGCACTGGCTTTTGTCAGAGACCATCCCTTGAGAAAGCAAGCCCTTCACAATCTCCCTAGGCAGGACTCTAACCCATTCTCCAAGACGATGTCCCTCCCTGCTGCCCCCATGCACCAAGATCTTAGTGCTGTCAAATCTAAGTGGATCAAGGAACTTCACATAAAACCAGAGACACTGAAACTTATAGAGGAGAAAGTGATTTGGCACCCTCACACAGACATACATACAAGAAAAACACCAATGCCTGTGAAATAA
```
Headers contain projection names in TOGA2 format: `transcriptId#chainId(s)`. “#paralog”/“#retro” prefixes are added where necessary. Fragmented projections are represented by a single sequence and do not have fragment identifier (`$fragmentID`) in their names.

## protein.fa(.gz)
Aggregated pairwise amino acid sequence alignments for annotated projections. Compressed into gzip format by default. Stop codons, including nonsense mutations, are represented by asterisk symbols (‘*’). Amino acids affected by frameshift-containing codons are represented with an ‘X’ amino acid. 
```
>ENST00000392552.7#GPR155#6
MDSYFSAKNSTLAGDMNATWPASHGFNATGDPPSMSITRLFPALLECFGIVLCGYIAGRANIITSTQAKGLGNFVSRFALPALLFKNMVVLNFSNVDWAFLYSVLIGKASVFFIVCVLTLLVASPESRFSKAGLFPIFATQSNDFALGYPIVEALYQSTYPEYLQYIYLVAPISLMMLNPIGFIFCEIQKSKDTQNASQNKAKIVGLGFLRVLQNPIVFMVFVGIAFNFILDKKIPVYMENFLDGLANSFSGSALFYLGLTMVGKIRRLKKSAFVVLTLLITAKLLVLPLLCREMVELLDKGDSVVNHTSLSNYAFLYGVFPVAPGVAIFATQFNMEVEIITSGMVISTFVSAPIMYVSAWLLTFPTMDAKPLAYAIQNVSFDISIISLVSLIWSLSILLLSKKYKQLPHMLTANLLIAQTIVCAGMMIWNFVKEKNFVGQILVFVLLYSSLYSTYLWTGLLAVSLFLLKKRESVQLPVGIIIISGWGIPALLVGVLLITGKHNGDSIDSAFFYGKEQMITTAVTLFCSILIAGVSLMCMNRTTQAGHYEGFGQSQNHKPVEPGSTAFEENPAPTNEPELFPSSIPETSCCSCSLGNGELRCPSIEPVTNSSASGPMPSSFEKTDHCVSRCDSQSCILAQEEEQYLQSGDPQLTRHVLLCLLLIIGLFANLSSCLWWLFNHETGRLYVELQFFCAVFNFGQGFISFGIFGLDKHLIILPFKRRLEFLWNNKEAAADRESPVSEEIKMTCQQFVHYHRDLCIRNIVRERRCGAKTSAGTFCGCDLVNWLIEVGLASDRGEAVIYGDRLVQGGVIQHITNEYEFRDEYLFYRFLQKSPEQSPPARTLRDHQEESYKEIGHSSPPSVSPKT*
```
Headers contain projection names in TOGA2 format: `transcriptID#geneID#chainID(s)`. “#paralog”/“#retro” prefixes are added where necessary. Fragmented projections are represented by a single sequence and do not have fragment identifiers (`$fragmentID`) in their names.

## exon_seqs.2bit
Compressed and indexed file in UCSC 2bit format that contains all query transcript sequences. Used as input for multiple sequence alignment (`sequence-alignment`) mode.

Fasta headers are query projection identifiers. In the sequence line, all coding nucleotides are  uppercase, with lowercase `n` symbols being used to delimit individual exon sequences. If two or more `n` symbols follow each other, the respective exon(s) were not aligned or were classified as missing/deleted by TOGA2.

Note that this is not aligned sequence; hence, there are no deletion symbols in this file. 
```
>ENST00000313735.11#NOS2#2666
ATGTATGCTGCATGCTTTTTCTCCCTTTTATTGGAGGTTAACAGTTCTTT
CTCCTTCCAGTTnCAGGCTCAGTACTTCACGGGGTGTGGAAATGnACATC
ATGGCACAATCTTACCGTGAATACCATGTTCATTAAAAAGAAAGCAAAAT
...
```
>[!IMPORTANT]
> This file is heavily optimised for downstream analysis. Do not use it for exon nucleotide sequence extraction unless you have reasons to do so and you know what you’re doing.

# Information about the TOGA2 run

## rejected_items.tsv

An extensive table of all transcripts/projections rejected at any point of TOGA2 pipeline. Columns are:
* `level`: entity level; TRANSCRIPT for reference transcripts/isoforms, PROJECTION for individual projections in the query;
* `item`: transcript/projection identifier;
* `segment`: technical field implemented for debugging purposes; will likely be removed in the future releases
* `rejection_reason`: a verbose explanation for the reasons behind rejecting the entity;
* `rej_id`: a concise rejection reason identifier;
* `loss_status`: loss status inferred for the entity at the moment of rejection

For breakdown on rejection reasons, see  [Rejection reasons](https://github.com/hillerlab/TOGA2/wiki/Rejection-reasons) section.

## toga.table(.gz)

A summary table of TOGA2 results organised by reference genes. Produced by [Postoga](https://github.com/alejandrogzi/postoga) at the end of the TOGA2 pipeline.
```
reference_gene	reference_transcript	query_gene	query_transcript	orthology_class	orthology_status	orthology_score
ENSG00000004059	ENST00000000233.10#ARF5	ENSG00000004059	ENST00000000233.10#ARF5#105			-1.0
ENSG00000004059	ENST00000000233.10#ARF5	ENSG00000004059	ENST00000000233.10#ARF5#14	one2one	FI	0.9964783787727356
ENSG00000004059	ENST00000000233.10#ARF5	ENSG00000004059	ENST00000000233.10#ARF5#377721			0.006400051061064
ENSG00000004059	ENST00000000233.10#ARF5	ENSG00000004059	ENST00000000233.10#ARF5#570427			0.004794746171683
ENSG00000004059	ENST00000000233.10#ARF5	ENSG00000004059	ENST00000000233.10#ARF5#634695			-2.0
ENSG00000004059	ENST00000000233.10#ARF5	ENSG00000004059	ENST00000000233.10#ARF5#667714			-2.0
ENSG00000004059	ENST00000000233.10#ARF5	ENSG00000004059	ENST00000000233.10#ARF5#725504			-2.0
ENSG00000004059	ENST00000000233.10#ARF5	ENSG00000004059	ENST00000000233.10#ARF5#835			0.0457435399293899
ENSG00000004059	ENST00000000233.10#ARF5	ENSG00000004059	ENST00000000233.10#ARF5#898315			-2.0
```

Columns are:
* `reference_gene`: name of the reference gene (`ENSG00000004059`);
* `reference_transcript`: name of the reference transcript corresponding to the gene from column 1 (`ENST00000000233.10#ARF5`);
* `query_gene`: name of the query gene (`ENSG00000004059`);
* `query_transcript`: name of the query transcript (projection) corresponding to the gene form column 3 (`ENST00000000233.10#ARF5#14`);
* `orthology_class`: orthology status of the reference gene from column 1 (`one2one`);
* `loss_status`: loss status of the projection from column 4 (`FI`);
* `orthology_score`: orthology probability for the projection from column 4 (`0.9964783787727356`);

## summary.txt

A short summary of orthology score prediction, gene loss analysis, query gene inference, and orthology classification steps. The same summary is printed to TOGA2 run log at the end of the pipeline. Consult it if you need a short reference on TOGA2 results.
```
####################################################################################################
#### TOGA2 run summary
####################################################################################################
Reference genome: test_input/hg38.micro_sample.2bit
Query genome: test_input/q2bit_micro_sample.2bit
Genome alignment chain file: test_input/align_micro_sample.chain
Reference annotation file: test_input/annot_micro_sample.bed
Output directory: micro_test_results
NOTE: Reference isoform file was not provided. All gene level statistics are presented assuming that each reference transcript represents a separate gene
####################################################################################################
Orthology prediction statistics:
	Reference transcripts level::
		#reference transcripts subjected to classification: 3
		#reference transcripts with >=1 predicted ortholog: 3 (100.0%)
		#reference transcripts with 1 predicted ortholog: 3 (100.0%)
		#reference transcripts with no predicted orthologs: 0 (0.0%)
		#reference transcripts with no classifiable projections: 0 (0.0%)
		#predicted processed pseudogene/retrogene projections 0:
	Reference genes level:
		#reference genes with >=1 predicted ortholog: 3 (100.0%)
		#reference genes with 1 predicted ortholog: 3 (100.0%)
		#reference genes with no predicted orthologs: 0 (0.0%)
####################################################################################################
Gene loss summary statistics:
	loss classes considered for assessing gene presence: FI,I,PI,UL
	Query projections level:
		#Fully Intact (FI) - 1 (33.333%)
		#Intact (I) - 1 (33.333%)
		#Partially Intact (PI) - 1 (33.333%)
		#Uncertain Losses (UL) - 0 (0.0%)
		#Lost (L) - 0 (0.0%)
		#Missing (M) - 0 (0.0%)
		#projections considered present: 3 (100.0%)
		#projections considered lost/missing: 0 (0.0%)
	Reference transcripts level:
		#Fully Intact (FI) - 1 (33.333%)
		#Intact (I) - 1 (33.333%)
		#Partially Intact (PI) - 1 (33.333%)
		#Uncertain Losses (UL) - 0 (0.0%)
		#Lost (L) - 0 (0.0%)
		#Missing (M) - 0 (0.0%)
		#trancripts considered present: 3 (100.0%)
		#transcripts considered lost/missing: 0 (0.0%)
	Reference genes level:
		#Fully Intact (FI) - 0 (33.333%)
		#Intact (I) - 0 (33.333%)
		#Partially Intact (PI) - 0 (33.333%)
		#Uncertain Losses (UL) - 0 (0.0%)
		#Lost (L) - 0 (0.0%)
		#Missing (M) - 0 (0.0%)
		#reference genes considered present: 3 (100.0%)
		#reference genes considered lost/missing: 0 (0.0%)
####################################################################################################
Orthology resolution:
	#reference genes: 3
	#query genes: 3
		#with defined orthology: 3 (100.0%)
		#lost, missing, or lacking defined orthology: 0 (0.0%) 
	Reference gene orthology class composition:
		one2one: 3 (100.0%)
		one2many: 0 (0.0%)
		many2one: 0 (0.0%)
		many2many: 0 (0.0%)
		one2zero: 0 (0.0%)
```