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

### Converting GTF/GFF files into Bed12 format
> [!NOTE] 
> To be expanded

# Semi-mandatory input
The following files are not required for TOGA2 execution but provide the best annotation experience. Starting from version 2.0.7, the respective command line arguments are mandatory in TOGA2; if you do not have or do not want to provide any of these files, you have to set the respective placeholder flag.

## Isoform table
> [!NOTE] 
> To be expanded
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

### Isoform file sanity checklist
* **Do not** include any header in this file. Since TOGA2 does not expect any header item when parsing this file, your column titles will appear in the orthology and loss summary files as *Lost*/*Missing*/*Undefined* items, distorting the overall gene loss and orthology statistics.
* Genes must have unique names; obviously, two or more genes sharing the same name in your isoform file will be treated as a single gene for the purpose of orthology classification and gene loss assessment.

## U12 & non-canonical U2 introns file
> [!NOTE] 
> To be expanded

## SpliceAI output directory
> [!NOTE]
> To be expanded
The directory is expected to store four BigWig files, one for each DNA strand and splice site combination:
* `spliceAiAcceptorMinus.bw`
* `spliceAiAcceptorPlus.bw`
* `spliceAiDonorMinus.bw`
* `spliceAiDonorPlus.bw`

# Additional input
These files are not necessary for TOGA2 execution or have stable defaults provided with TOGA2.
## CESAR2 profiles
> [!NOTE] 
> To be expanded

## Transcript URL table
> [!NOTE] 
> To be expanded

# TOGA2 `prepare-input` mode