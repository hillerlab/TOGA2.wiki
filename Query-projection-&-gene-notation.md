The elementary unit of TOGA annotation is a transcript isoform, internally referred to as ’transcript’ in the case of reference annotation and ‘projection’ in case of items annotated in the query.

While the gene-to-isoform correspondence should ideally be known for the reference and provided as input to TOGA2, query genes are inferred by TOGA2 based on ‘same strand, coding exon overlap’, meaning all coding exons of all projections that overlap by at least 1 base will be considered to belong to 1 gene. 

# Projection names

Each projection is annotated based on a reference transcript and a chain containing its alignment to a locus in the query. As such, each projection gets a name which contains both its reference progenitor transcript and the projecting chain identifier, separated by a sharp symbol: transcriptId#chainId.

By default, a single projection corresponds to a single orthologous reference transcript and a single genome alignment chain. Violations from these prerequisites, however, do exist and are reflected in the respective projections’ names.
* **Paralogous projections**. Reference transcripts that do not have a single orthologous prediction in the reference are annotated using paralogous transcript-chain pairs, if any available. Projections annotated this way, if the reach the final steps of the pipeline, are given the `paralog` postfix: `transcriptId#chainId#paralog`
   ```
   chr2	176795719	176811274	NM_001165881.3#ZNF268#22652#paralog	0	+	176795719	176811274	255,160,120	4	31,127,61,2213,	0,11642,11975,13342,
   ```
* **Retrogenes**. Retrogenes are a subclass of processed pseudogene projections with potential for encoding functional proteins. By default, TOGA2 returns processed pseudogene predictions as genomic intervals, with no thorough annotation. If `--annotate_processed_pseudogenes` flag is set, however, these projections are subjected to CESAR alignment, loss status classification, and gene inference. The bulk of these projections are stored in the `processed_pseudogenes.bed` file; candidates with *Fully Intact* or *Intact* loss status are further added to final annotation files (`query_annotation.bed`, `query_annotation.with_utrs.bed`, `query_genes.tsv/bed`, and UCSC BigBed files) with the `#retro` suffix added to their names: `transcriptId#chainId#retro`
   ```
   chr17	6131853	6132405	ENST00000331825.11#FTL#129374#retro	0	-	6131853	6132405	0,0,100	1	552,	0,
   ```
* **Fragmented projections**. If a reference transcript has multiple incomplete orthologous predictions, TOGA2 annotates exons projected through each chain to produce a final, transcript-level annotation. Projections resulting from this procedure are referred to as fragmented projections and have multiple chain identifiers in their name separated by comma. Since fragments can be potentially annotated on different contigs (scaffolds, chromosomes, etc.) and different DNA strands, each fragment gets its own entry in the final BED and BigBed files. To tell the fragments apart, a numeric identifier is added to each fragment according to the order of exons annotated in these fragments, prepended by a dollar sign: `transcriptId#chainId1,chainId2$fragmentId`
   ```
    chr1	64691390	64691400	XM_011530210.3#DRICH1#239649,25163$1	0	+	64691390	64691400	130,130,130	1	10,	0, ## contains the first projection’s exon
    chr16	16864784	16912108	XM_011530210.3#DRICH1#239649,25163$2	0	-	16864784	16912108	130,130,130	3	188,33,28,	0,17450,47296, ## contains the last projection’s exon
   ```
>[!TIP]
>Among other things, projection postfixes facilitate quick results analysis. For example, to get the total number of annotated orthologous transcript, you can use the following or similar command:
>```
>grep -Fv “#retro” query_annotation.bed | grp -Fv “#paralog” | cut -f4 | cut -d’$’ -f1 | sort -u | wc -l
>```
>Note that you have to split projection names by the dollar sign (‘$’) to account for potential fragmented projections. Conversely, paralogous and retrogene projections are guaranteed not to be fragmented. To get the number of predicted paralogs or retrogenes, do the following:
>```
> grep -Fc “#paralog” query_annotation.bed ## or replace “#paralog” with “#retro"
>```

>[!NOTE]
>Projection names are assigned at the `alignment`, meaning that a single `transcriptId#chainId` projection identifier corresponds to the same projection in all the `alignment` step output files (`query_annotation.bed`, `query_genes.tsv`, `nucleotide.fa(.gz)`, etc.). Note, however, that `#paralog` and `#retro` suffixes are double-checked and fixed at the `finalize` step. Certain files outside from the top output level (e.g., `meta/` directory contents) are not revised at the this step and therefore do not contain these suffixes. To check their data in the `meta/` files, strip the additional suffixes first:
>```
>echo “transcriptId#chainId#retro” | sed ’s/#retro//g’ | zgrep -f- -Fw meta/exon_meta.tsv.gz
>echo “transcriptId#chainId1,chainId2$1” | cut -d’$’ -f1 | zgrep -f- -Fw meta/exon_meta.tsv.gz 
>```

# Query gene names
## Query gene inference

TOGA2 borrows the basic rules for gene inference from its predecessor. That means:

1. To be collapsed into a single gene, two projections must overlap by at least one coding base and be located on the same strand.

2. Missing and deleted exons, as well as exons not aligned in the initial genome alignment chain, are ignored for the purpose of gene inference.

3. Orthologous, paralogous, and candidate retrogene projection cannot be mixed within a single query gene. If a paralogous projection overlaps a same-strand orthologous projection by at least one coding base, it is discarded from the final results and does not participate in query gene inference. 

>[!TIP]
> Thus, gene inference precedence order is: `ortholog > paralog > processed_pseudogene`; orthologous predictions ‘evict’ paralogs annotated in the same locus, and both orthologs and paralogs cancel the overlapping processed pseudogene predictions.

As a consequence of point 3, the only paralogous and processed pseudogene projections that remain in the final annotation refer to potential new gene loci. This is a safeguard mechanism against rare cases when TOGA may misclassify an orthologous projection as a paralog or a processed pseudogene: since for these cases overlap with an orthologous projection is unlikely, TOGA2 will not miss the locus but annotate it, albeit mislabeling it as a paralog/retrogene.

## Query gene naming
Query gene names are named in two steps:
* at the `gene_inference` step, identified query genes are assigned a technical name in the reg_${num} notation. If you halt execution at this step or anywhere else prior to the `finalize` step, genes will preserve these names
* at the `finalize` step, the refined query gene predictions get their names after their orthologous genes in the reference. Orthology relationship between reference and query genes is based on the orthology_classification.tsv contents. Inactivated and non-orthologous query genes get specific prefixes to their names.

>[!NOTE]
>Before version 2.0.5, TOGA2 retained reg_${num} for lost and missing orthologs, paralogs, and processed pseudogenes in the final output files.

## Orthologous gene names
Genes inferred from functional (non-lost/missing) orthologous projections get their names based on the results presented in `orthology_classification.tsv` according to their orthology relationship status.

### 1:1 orthologs

In the easiest case of single-copy orthologs, the query locus gets its name after its sole ortholog in the reference: 
`orthology_classification.tsv`:
```
ENSG00000000003	ENST00000373020.9#TSPAN6	ENSG00000000003	ENST00000373020.9#TSPAN6#11	one2one
```
`query_genes.tsv`:
```
ENSG00000000003	ENST00000373020.9#TSPAN6#11
```
`query_genes.bed`:
```
chrX	133892697	133898294	ENSG00000000003	0	-
```
### many:1 orthologs

Names for many:1 loci reflect their multiple orthologs in the reference:
*For genes with two or three orthologs, the query name is a comma-separated list of reference gene names
* For genes with more than three orthologs, a random ortholog’s name followed by ‘plus’ symbol (‘+’) is used as a query gene’s name

`orthology_classification.tsv`:
```
## 2-3:one
ENSG00000005075	NM_001371100.1#POLR2J	ENSG00000005075,ENSG00000285437	NM_001371100.1#POLR2J#180	many2one
ENSG00000005075	NM_001393919.1#POLR2J	ENSG00000005075,ENSG00000285437	NM_001393919.1#POLR2J#180	many2one
ENSG00000285437	ENST00000608621.5#POLR2J3	ENSG00000005075,ENSG00000285437	ENST00000608621.5#POLR2J3#1106777	many2one
ENSG00000285437	ENST00000621093.5#POLR2J3	ENSG00000005075,ENSG00000285437	ENST00000621093.5#POLR2J3#1106777	many2one
ENSG00000248333	ENST00000341832.11#CDK11B	ENSG00000248333,ENSG00000008128	ENST00000341832.11#CDK11B#5	many2one
## >3:one
ENSG00000144218	ENST00000672756.2#AFF3	ENSG00000144218+	ENST00000672756.2#AFF3#3	many2one
ENSG00000153107	ENST00000341068.8#ANAPC1	ENSG00000144218+	ENST00000341068.8#ANAPC1#170	many2one
ENSG00000135968	ENST00000309863.11#GCC2	ENSG00000144218+	ENST00000309863.11#GCC2#225	many2one
ENSG00000153201	ENST00000283195.11#RANBP2	ENSG00000144218+	ENST00000283195.11#RANBP2#225	many2one
```
`query_genes.tsv`:
```
## 2-3:one
ENSG00000005075,ENSG00000285437	ENST00000621093.5#POLR2J3#1106777
ENSG00000005075,ENSG00000285437	NM_001371100.1#POLR2J#180
ENSG00000005075,ENSG00000285437	ENST00000608621.5#POLR2J3#1106777
ENSG00000005075,ENSG00000285437	ENST00000292614.10#POLR2J#180
ENSG00000005075,ENSG00000285437	NM_001393919.1#POLR2J#180
## >3:one
ENSG00000144218+	XM_017004841.2#RGPD6#772,918
ENSG00000144218+	XM_017004739.3#RGPD3#13101,750
ENSG00000144218+	XM_047446447.1#GCC2#225
...
```
`query_genes.bed`:
```
## 2-3:one
chr5	136116752	136122777	ENSG00000005075,ENSG00000285437	0	+
## >3:one
chr10	58255565	58493968	ENSG00000144218+	0	+
```
### 1:many orthologs

Multiple copies of an individual gene are marked with a lowercase Latin letter preceded by underscore (_a, _b, _c etc). Numeration corresponds to sorted chain identifier order.

`orthology_classification.tsv`:
```
ENSG00000002726	ENST00000360937.9#AOC1	ENSG00000002726_a	ENST00000360937.9#AOC1#14	one2many
ENSG00000002726	ENST00000493429.5#AOC1	ENSG00000002726_a	ENST00000493429.5#AOC1#14	one2many
ENSG00000002726	ENST00000360937.9#AOC1	ENSG00000002726_b	ENST00000360937.9#AOC1#12271	one2many
```
`query_genes.tsv`:
```
ENSG00000002726_a	ENST00000493429.5#AOC1#14
ENSG00000002726_a	ENST00000360937.9#AOC1#14
ENSG00000002726_b	ENST00000360937.9#AOC1#12271
```
`query_genes.bed`:
```
chr6	48905191	48908833	ENSG00000002726_a	0	+
chr6	48975142	48977773	ENSG00000002726_b	0	+
```
### many:many orthologs

In the most confounded cases, each query gene gets names after all genes which projections were annotated in this locus. Since reference genes in the many:many orthology cliques might correspond to more than one query locus by definition, occurrence of each reference gene in the query gene names bears copy number preceded by underscore. Other than that, the naming logic is similar to that for many:1 loci:

* For genes with two or three orthologs, the query name is a comma-separated list of reference gene names

* For genes with more than three orthologs, a random ortholog’s name followed by ‘plus’ symbol (‘+’) is used as a query gene’s name

`orthology_classification.tsv`:
```
ENSG00000241149	ENST00000330020.5#ZNF722	ENSG00000241149_1,ENSG00000197472_1,ENSG00000197008_1	ENST00000330020.5#ZNF722#3716	many2many
ENSG00000197472	ENST00000339986.8#ZNF695	ENSG00000241149_1,ENSG00000197472_1,ENSG00000197008_1	ENST00000339986.8#ZNF695#17609	many2many
ENSG00000197008	NM_006524.4#ZNF138	ENSG00000241149_1,ENSG00000197472_1,ENSG00000197008_1	NM_006524.4#ZNF138#104978	many2many
ENSG00000196705	ENST00000311048.11#ZNF431	ENSG00000196705_1+	ENST00000311048.11#ZNF431#17271	many2many
ENSG00000196705	NM_001319124.2#ZNF431	ENSG00000196705_1+	NM_001319124.2#ZNF431#17271	many2many
ENSG00000197008	NM_006524.4#ZNF138	ENSG00000152926_2+	NM_006524.4#ZNF138#37436	many2many
ENSG00000197008	ENST00000307355.12#ZNF138	ENSG00000197008_3	ENST00000307355.12#ZNF138#80958	many2many
ENSG00000197008	NM_006524.4#ZNF138	ENSG00000197008_3	NM_006524.4#ZNF138#80958	many2many
ENSG00000197008	ENST00000307355.12#ZNF138	ENSG00000197008_4	ENST00000307355.12#ZNF138#278677	many2many
ENSG00000197008	ENST00000307355.12#ZNF138	ENSG00000197008_5	ENST00000307355.12#ZNF138#85927	many2many
```
`query_genes.tsv`:
```
ENSG00000241149_3	ENST00000330020.5#ZNF722#18792
ENSG00000241149_3	ENST00000421025.3#ZNF679#65572
ENSG00000241149_3	ENST00000343769.6#ZNF93#6075
ENSG00000184635_1,ENSG00000241149_6	ENST00000330020.5#ZNF722#172738
ENSG00000184635_1,ENSG00000241149_6	ENST00000343769.6#ZNF93#2432
ENSG00000241149_2,XM_047416470_2,ENSG00000197124_1	XM_047439655.1#ZNF682#953984
ENSG00000241149_2,XM_047416470_2,ENSG00000197124_1	ENST00000397165.7#ZNF682#953984
ENSG00000241149_2,XM_047416470_2,ENSG00000197124_1	XM_047439805.1#LOC124904792#12602
ENSG00000241149_2,XM_047416470_2,ENSG00000197124_1	ENST00000330020.5#ZNF722#9367
ENSG00000241149_2,XM_047416470_2,ENSG00000197124_1	XM_047416470.1#LOC124900642#332773
...
```
`query_genes.bed`:
```
chr6	131083603	131104342	ENSG00000241149_3,ENSG00000197472_1,ENSG00000197008_5	0	-
chr1	117741369	117802425	ENSG00000184635_1,ENSG00000241149_6	0	+
chr13	67442304	67449476	ENSG00000241149_2,XM_047416470_2,ENSG00000197124_1	0	-
...
```
## Non-functional and non-orthologous genes

Query genes that do not appear in orthology_classification.tsv get their names by a scheme similar to that of functional orthologs. To discriminate these genes from the functional ortholog items, their names are prepended a prefix designating their status. 

>[!IMPORTANT]
>Prefixes designate the status of <u>query gene</u>, not the individual reference genes whose projection contributed to this gene inference. For example, a name lost_ENSG00000135314,ENSG00000256980 describes a lost query gene annotated based on projections from reference genes ENSG00000135314 and ENSG00000256980, not a lost orthologous copy ENSG00000135314 + intact ortholog of ENSG00000256980.

### Lost and missing orthologs

Genes annotated as *Lost* or *Missing* annotations (those without an orthologous projection at the query locus) get the their names similar to 1:1 and many:1 projections:

* single reference gene name;
* up to three reference gene names separated by comma;
* a single reference gene name followed by ‘plus’ (‘+’) for four or more reference genes,

To separate them from the intact query genes, genes inferred from the inactivated projections are marked with a prefix, which might differ depending on the highest projection loss status in this locus:

* if the highest loss status among the projections from which the gene was inferred is M (Missing), the gene name is preceded by `missing_` prefix. Thorough annotation of such genes is usually hampered by assembly gaps, contig fragmentation, or other technical artefacts, which prevents definitive conclusion on their functionality.
* if at leas one projection annotated in the locus has loss status other than Missing, the gene gets the `lost_` prefix. 

>[!NOTE]
>By default, TOGA2 considers the following loss categories as functionally intact: *Fully Intact* (*FI*), *Intact* (*I*), *Partially Intact* (*PI*), and *Uncertain Loss* (*UL*). This means that the only other non-functional loss category apart from *Missing* is *Lost* (*L(). This list expands appropriately if more stringent loss prerequisites for functional intactness are set with the `--accepted_loss_symbols` flag.

To prevent duplicate names for lost copies of the same ortholog, each occurrence of each query gene is followed by a numeric ID separated by underscore (e.g., `lost_ENSG00000115756_5`).  

`query_genes.tsv`:
```
lost_ENSG00000115756_5	XM_047444095.1#HPCAL1#27238
```
`query_genes.bed`:
```
chr12	23568523	23573957	lost_ENSG00000115756_5	0	-
```

### Paralogs
Genes inferred from the paralogous projections exclusively get the `paralog_` prefix:

`query_genes.tsv`:
```
paralog_XM_011546186	XM_011546186.2#LOC124900597#183625#paralog
```
`query_genes.tsv`:
```
chr1	12120804	12120959	paralog_XM_011546186	0	-
```

### Retrogenes

Retrogene candidates get the retro_ prefix. Note that retrogenes here imply processed pseudogene projections with loss status of *Fully Intact* (*FI*) or *Intact* (*I*); processed pseudogenes with other loss statuses are not considered in the gene inference and are annotated in the `processed_pseudogenes.bed` file instead.
`query_genes.tsv`:
```
retro_ENSG00000029993	ENST00000325307.12#HMGB3#13785#retro
```
`query_genes.bed`:
```
chr1	4880048	4880651	retro_ENSG00000029993	0	-
```
>[!TIP]
>Just like with projections, you can use gene prefixes for quick results analysis. For example, the following one-liner gets the number of functional orthologous genes:
>```
>grep -Ev "(retro)|(paralog)|(lost)|(missing)_” query_genes.tsv | cut -f1 | sort -u | wc -l 