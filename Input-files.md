# Mandatory input

## 2bit genome files
TOGA2 accepts reference and query genome sequences in [.2bit](https://genome.ucsc.edu/FAQ/FAQformat.html#format7) format. FASTA format sequences can be converted into .2bit with UCSC `faToTwoBit` utility:
```bash
faToTwoBit in.fasta out.2bit
```
`faToTwoBit`, among other UCSC utilities, is downloaded to `bin/` folder during TOGA2 installation. Compiled binary can be also downloaded from [UCSC Download portal](http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64.v479/faToTwoBit) or installed via [Conda](https://anaconda.org/bioconda/ucsc-fatotwobit).

## Alignment chain files

### Aligning genomes with recommended pipeline

### Aligning genomes with custom pipeline

### Extracting alignment chains from HAL multiple genome alignment format

## Reference annotation Bed file

### Converting GTF/GFF files into Bed12 format

# Additional input

## Isoform table

## U12 & non-canonical U2 introns file

## CESAR2 profiles

## Transcript URL table