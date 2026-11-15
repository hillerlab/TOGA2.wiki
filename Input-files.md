# Contents
> [!TIP]
> * For minimal required input, consult the [Mandatory input](#mandatoryinput) section.  
> * For programmatic preparation of reference input BED file and "semi-mandatory” files, see the [`prepare-input` mode](https://github.com/hillerlab/TOGA2/wiki/Automated-input-generation-with-%22prepare%E2%80%90input%22-mode) page.
1. [Mandatory input](#mandatoryinput)
    1. [2bit genome files](#2bitgenomefiles)
    2. [Alignment chain files](#alignmentchainfiles)
        1. [Aligning genomes with recommended pipeline](#aligninggenomesiwithrecommendedpipeline)
        2. [Aligning genomes with custom pipelines](#aligninggenomeswithcustompipelines)
        3. [Extracting alignment chains from HAL multiple genome alignment format](#extractingalignmentchainsfromhalmultiplegenomealignment)
        4. [Chain file sanity checklist](#chainfilesanitychecklist)
    3. [Reference annotation BED file](#referenceannotationbedfile)
        1. [BED file sanity checklist](#bedfilesanitychecklist)
        2. [Converting GTF/GFF files into BED12 format](#convertinggtfgfffilesintobed12format)
2. [Semi-mandatory input](#semimandatoryinput)
    1. [Isoform table](#isoformtable)
        1. [Isoform file sanity checklist](#isoformfilesanitychecklist)
    2. [U12 & non-canonical U2 introns file](#u12&noncanonicalu2introns)
    3. [SpliceAI output directory](#spliceaioutputdirectory)
3. [Additional input](#additionalinput)
    1. [CESAR2 profiles](#cesar2profiles)
    2. [Transcript URL table](#transcripturltable)

# Mandatory input
The following file are required for TOGA2 to run.
## 2bit genome files
TOGA2 accepts reference and query genome sequences in [.2bit](https://genome.ucsc.edu/FAQ/FAQformat.html#format7) format. FASTA format sequences can be converted into .2bit with UCSC `faToTwoBit` utility:
```bash
faToTwoBit in.fasta out.2bit
```
`faToTwoBit`, among other UCSC utilities, is downloaded to `bin/` folder during TOGA2 installation. Compiled binary can be also downloaded from [UCSC Download portal](http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64.v479/faToTwoBit) or installed via [Conda](https://anaconda.org/bioconda/ucsc-fatotwobit).

## Alignment chain files

### Aligning genomes with recommended pipeline
TOGA was developed and tested with pairwise genome alignment data produced by [the Hiller Lab LASTZ pipeline](https://github.com/hillerlab/make_lastz_chains/tree/main). The pipeline produces high-scoring, highly contiguous alignment chains ideal for TOGA annotation, and the list of software requirements (Python, Nextflow, UCSC utilities) overlaps significantly with that of TOGA, facilitating their joint installation and use.

### Aligning genomes with custom pipelines
> [!NOTE] 
> To be expanded

### Extracting alignment chains from HAL multiple genome alignment format
> [!NOTE] 
> To be expanded

### Chain file sanity checklist
Below is a non-exhaustive list of potential quirks to check your chain files for. For general chain file format description, consult with the [UCSC documentation](https://genome.ucsc.edu/goldenpath/help/chain.html).
1. Chain entries must be separated by a blank line (see example in the [UCSC documentation](https://genome.ucsc.edu/goldenpath/help/chain.html)). This heuristic is used by [chaintools](https://github.com/alejandrogzi/chaintools) for fast chain file parsing, with its violation not being anyhow mitigated in TOGA2. If your chain file does not contain blank line separators, insert them with the following or similar command: 

    ```
    sed -i ’1p; /chain/s/^/\n/g’ in.chains
    ```
    While this requirement might be alleviated in future `chaintools` releases, we encourage the user to stick to the UCSC format to avoid potential problems.
2. In the same vein, [chaintools](https://github.com/alejandrogzi/chaintools) struggles with parsing metadata lines. This restriction might be alleviated in future `chaintools` releases as well, otherwise consider removing those lines from your chain file:
   ```
   sed -i ’/^#/d’ in.chains
   ```
3. The minimal chain score considered by TOGA2 is regulated by parameters `-mcs/--min_chain_score` and `-minscore/--min_orthologous_chain_score`; chains with with score x < `min_chain_score` are filtered out at the initial TOGA step, and those with score  x < `min_orthologous_chain_score` are not used for annotation of loci other than processed pseudogenes/retrogenes. By default, both parameters are set to 15.000, which filters out most of the spurious low-quality chain for vertebrate genome alignments. If your chains are inherently fragmented and low-scored, however, default filters might lead to important orthology data being lost. To check how chain alignment scores are distributed, extract them from the chain files: 

    ```
    awk ‘($1 == “chain”){print $2}’ in.chain > scores.txt
    ``` 

    There is currently no best recipe for optimal cutoff estimation, but generally lowering the threshold below 1000 is not recommended.

## Reference annotation BED file
> [!NOTE] 
> To be expanded

### BED file sanity checklist
1. TOGA2 uses certain special characters as delimiters in the output data, limiting the number of symbols valid for use in input transcripts’ names. The accepted symbols include Latin alphabet letters (upper- and lowercase), digits, dots (‘.’), hyphens (‘-‘), and sharps (‘#’). Transcripts containing any other symbols are discarded at the initial step of TOGA pipeline. 
    * Despite being the primary field delimiter in query transcripts’ names, the sharp (‘#’) symbol is accepted in reference transcripts. Annotation files provided with TOGA2 release version contain reference gene names separated from transcript identifiers by sharp (`${transcript_id}#${gene_id}`) to facilitate results analysis and interpretation, and we highly recommend the users to format transcript names in the similar manner. <u>Note</u> that additional data contained in transcript names are not anyhow used by TOGA2, and gene names added to transcripts <u>do not</u> serve as a substitute for input isoform file.
2. All transcripts are expected to have a coding sequence of at least one base and a complete reading frame (i.e., coding sequence length divisible by three).
3. The `prepare-input` mode automatically tests the input annotation for the points listed above. If you use TOGA2 with a custom BED file input, running preparation pipeline on your input data beforehand is highly recommended.
4. Alternatively, transcripts that do not comply with the requirements above are discarded at the `setup` step of the TOGA2 pipeline. For the purpose of gene loss analysis, these transcripts are assigned an *N* loss status. Reference genes which have all their isoforms discarded due to technical issues are also classified as *N*.

### Converting GTF/GFF files into BED12 format
TOGA2 `run` mode does not support GTF/GFF3 format input. You can, however, use these file formats to prepare TOGA2-compatible annotation files with [`prepare-input` mode](https://github.com/hillerlab/TOGA2/wiki/Automated-input-generation-with-%22prepare%E2%80%90input%22-mode). Alternatively, you can manually convert your GTF/GFF3 file into BED format directly, for example, with [gxf2bed](https://github.com/alejandrogzi/gxf2bed).

# Semi-mandatory input
The following files are not required for TOGA2 execution but provide the best annotation experience. Starting from version 2.0.7, the respective command line arguments are mandatory in TOGA2; if you do not have or do not want to provide any of these files, you have to set the respective placeholder flag.

## Isoform table
A two-column, tab-separated file mapping reference transcripts to the respective reference genes. The file is expected to have no header and contain the following information:
* the first column contains reference gene names;
* the second column contains the reference transcripts’ names corresponding to the genes in the first column. One line contains information on one transcript’s mapping, making this file a [narrow data](https://en.wikipedia.org/wiki/Wide_and_narrow_data) format.  

Below is an excerpt from the human hg38 assembly isoform file provided with TOGA2 (`hg38.toga.isoforms.tsv`, v2.0.0 onwards). Gene `ENSG00000157388` has seven distinct isoforms, therefore appearing seven times in the isoform file, once for each isoform:
```
ENSG00000157388	ENST00000288139.11#CACNA1D
ENSG00000157388	ENST00000350061.11#CACNA1D
ENSG00000157388	ENST00000481478.2#CACNA1D
ENSG00000157388	ENST00000636938.1#CACNA1D
ENSG00000157388	ENST00000637424.1#CACNA1D
ENSG00000157388	NM_001128839.3#CACNA1D
ENSG00000157388	XM_005265448.4#CACNA1D
```
The isoform file is provided to TOGA2 `run` mode with the `--isoform_file` option. This option is considered semi-mandatory and is expected by default unless the `--no_isoform_file` flag is set.
>[!WARNING]
> If the isoform file is not provided, TOGA2 does not report the gene level loss statistics in the `loss_summary.tsv` file. For other applications where the reference gene composition is relevant, TOGA2 treats <u>each</u> reference transcript <u>as a separate gene</u>. In case of alternative splicing events, the independent isoform treatment might distort the orthology relationship statistics. For example, an otherwise 1:1 gene correspondence is classified as many:one if multiple isoforms of the reference gene map to the same locus in the query.  
>
> That being said, the only safe scenario for omitting the isoform file input is if your reference is known to have little to know alternative splicing. For all statistics involving reference genes that are not explicitly reported, use the transcript level statistics instead.


### Isoform file sanity checklist
* **Do not** include any header in this file. Since TOGA2 does not expect any header item when parsing this file, your column titles will appear in the orthology and loss summary files as *Lost*/*Missing*/*Undefined* items, distorting the overall gene loss and orthology statistics.
* Genes must have unique names; obviously, two or more genes sharing the same name in your isoform file will be treated as a single gene for the purpose of orthology classification and gene loss assessment.
* If you reuse the TOGA1 input files, **do not** use the legacy `reg_{number}` notation for query gene naming. The `reg_` notation is used by TOGA2 for provisional gene naming in the intermediate output files; using the same notation for reference names may result in name collision and lead to compromised orthology classification results.

## U12 & non-canonical U2 introns file
TOGA2 classifies reference introns by two axes:

* **Spliceosome type**: introns divide inton U2 or U12 depending on the spliceosome type used for their splicing;
* **Canonicity**: introns are considered canonical if they have GT dinucleotide in the donor position and AG dinucleotide in the acceptor position.

TOGA2 adopts the assumption that intron class changes are relatively rare events, and that therefore orthologous query introns likely retain the same spliceosome and canonicity class as their reference counterpart. Following this assumption, reference intron classification information is used by TOGA2 to:
* select the appropriate class-specific CESAR2 profiles for exon alignment;
* separate potential U12/non-canonical introns from splice site mutations in the query.

Any given intron can be either U2 or U12, but not both; however, it can have a canonical donor and a non-canonical acceptor site, or vice versa, for example, U2 intron `GT-CC` has a canonical donor site dinucleotide (`GT`) and a non-canonical acceptor dinucleotide (`CC`). In early TOGA2 releases, an intron was considered non-canonical if at least one of its splice sites had a non-canonical dinucleotide. Starting from version `v2.0.7`, TOGA2 `run` mode treats donor and acceptor sites separately in terms of canonicity by default. You can restore the legacy behaviour by providing `--joint_splice_site_treatment` to `toga2.py run`.

Canonical U2 introns comprise the majority of vertebrate introns and are considered to be a default intron class. Data on other intron classes in the reference genome are passed to TOGA2 in the BED6 format:
```
chr1	244970252	244970254	intron14168_U2_CG-CG	0	-
```
, where columns 1 to 3 contain intron coordinates, and column 4 contains the intron identifier **in the following format**: `<custom_identifier>_<spliceosome_class>_<donor_dinucleotide>-<acceptor dinucleotide>`.

The U12/non-canonical intron file is provided to `toga2.py run` with `-u12/--u12_file` option and is considered semi-mandatory input. If you do not have intron classification input or consider the impact of U12/non-canonical U2 introns to be negligible in your reference/query pair, TOGA2 still expects you to provide the `--no_u12_file` flag explicitly.

TOGA2 `prepare-input` mode generates reference intron classification file `toga2.U12intorns.bed`, using [intronIC](https://github.com/glarue/intronIC) for intron classification and canonicity class inference . Alternatively, you can run IntronIC manually or fetch the information on U12 introns from a third-party database (e.g., [U12DB](https://genome.crg.eu//cgi-bin/u12db/u12db.cgi)). Note, however, that in the latter two cases the burden of intron class formatting lies solely on the user.

## SpliceAI output directory

A directory with SpliceAI splice site predictions for the query genome. These predictions are used at the alignment step for improved exon boundary annotation; if `--intron_gain_check` flag is set, they are also used for query-specific intron annotation. See [Using SpliceAI predictions with TOGA2](https://github.com/hillerlab/TOGA2/wiki/Using-SpliceAI-predictions-with-TOGA2) for more details.  

SpliceAI predictions are provided with the `--spliceai_dir` option. This is argument is semi-mandatory; if you do not want to use the SpliceAI-related features in your TOGA2 run, the `--no_spliceai` flag is expected. Starting from version `v2.0.7`, if `--input_directory` argument is used for “bundled” input specification, the SpliceAI directory is sought for in the `query` directory.

The directory is expected to store four [BigWig](https://genome.ucsc.edu/goldenPath/help/bigWig.html) files, one for each DNA strand and splice site combination:
* `spliceAiAcceptorMinus.bw`
* `spliceAiAcceptorPlus.bw`
* `spliceAiDonorMinus.bw`
* `spliceAiDonorPlus.bw`

All BigWig files are expected to have headers to count the start positions from. Each Wiggle block has both fixed step and span equal to 1. Each line between the headers corresponds to the respective genomic position and contains the corresponding splice site dinucleotide start probability.

```
fixedStep chrom=chr1 start=1 step=1 span=1
0
0
0
0
0.0017
--
```

The SpliceAI directory with the necessary files can be generated with the TOGA2 `spliceai` mode. See [SpliceAI prediction generation with “spliceai" mode](https://github.com/hillerlab/TOGA2/wiki/SpliceAI-prediction-generation-with-“spliceai%22-mode) for annotation generation and file specification.


# Additional input
These files are not necessary for TOGA2 execution or have stable defaults provided with TOGA2.
## CESAR2 profiles
TOGA2 uses [CESAR2](https://github.com/hillerlab/CESAR2.0) for exon alignment. Apart from the reference and query sequences, CESAR2 needs nucleotide frequency profiles for intronic sequences bordering the exon, including the splice sites. These profiles are presented as four-column tab-separated tables, with each column standing for each of the four major nucleotides, and each row corresponding to nucleotide position relative to the exon-intron boundary:
 * acceptor splice site profiles have 22 rows, containing frequencies for positions -22 to -1, where -1 is the last base of the upstream intron;
* for donor splice sites, profile files contain six rows, bearing frequencies at positions 1 to 6, where 1 is the first base of the downstream intron.  

In addition to separate acceptor and donor profiles, TOGA2 discriminates splice sites with regard to their intron class (U2 or U12) and canonicity (canonical for GT-AG splice site dinucleotide composition, non-canonical for the rest). Together, that gives 8 separate splice site profile files. In addition, special codon profiles are provided for the first exon’s 22 upstream intergenic bases (“acceptor”, 10 positions) and the last exon’s six downstream intergenic bases (“donor”, 6 positions).  

Starting from version `v2.0.8`, all CESAR profiles except for first exon acceptor and last exon donor can be provided as a single directory with the `--cesar_profile_dir` option. The files are expected to be named according to their splice site, intron class, and “canonicity”, as follows:
* `canon_U2_acceptor.tsv`
* `canon_U2_donor.tsv`
* `canon_U12_acceptor.tsv`
* `canon_U12_donor.tsv` 	
* `nonCanon_U2_acceptor.tsv`
* `nonCanon_U2_donor.tsv`
* `nonCanon_U12_acceptor.tsv`
* `nonCanon_U12_donor.tsv` 

All these profiles are generated in a single directory with `prepare-input` command (see [here](https://github.com/hillerlab/TOGA2/wiki/Automated-input-generation-with-%22prepare%E2%80%90input%22-mode) for more details). It also generates profiles with uniform nucleotide probabilities in all positions (`equiprobable_acceptor.tsv` and `equiprobable_donor.tsv`, respectively). These profiles can be used if certain intron classes are underrepresented in your reference data, resulting in suboptimal profile inference; for example, CESAR2 profiles supplied with TOGA2 use the equiprobable acceptor profile instead of `nonCanon_U12_acceptor.tsv` due to scarcity of respective splice sites in the human annotation used.

## Transcript URL table
A two-column mapping between reference transcript names and XML-formatted hyperlinks to external database entries. TOGA2 adds the links to the UCSC report, allowing quick access from the individual projection pages. 

Example entries for URL table look as follows:
```
ENST00000000233.10#ARF5	<A HREF="https://www.ensembl.org/Homo_sapiens/Transcript/Summary?db=core;t=ENST00000000233.10" target=_blank>ENST00000000233.10</A>
ENST00000000412.8#M6PR	<A HREF="https://www.ensembl.org/Homo_sapiens/Transcript/Summary?db=core;t=ENST00000000412.8" target=_blank>ENST00000000412.8</A>
ENST00000000442.11#ESRRA	<A HREF="https://www.ensembl.org/Homo_sapiens/Transcript/Summary?db=core;t=ENST00000000442.11" target=_blank>ENST00000000442.11</A>
ENST00000001008.6#FKBP4	<A HREF="https://www.ensembl.org/Homo_sapiens/Transcript/Summary?db=core;t=ENST00000001008.6" target=_blank>ENST00000001008.6</A>
ENST00000001146.7#CYP26B1	<A HREF="https://www.ensembl.org/Homo_sapiens/Transcript/Summary?db=core;t=ENST00000001146.7" target=_blank>ENST00000001146.7</A>
```

> [!NOTE] 
> This file is currently not produced by TOGA2 `prepare-input` mode.