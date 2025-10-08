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

### Chain file sanity checklist
For chain file general description, consult with the [UCSC documentation](https://genome.ucsc.edu/goldenpath/help/chain.html). This is a non-exhaustive list of common chain file format violations . 
1. Chain entries must be separated by a blank line (see example in the [UCSC documentation](https://genome.ucsc.edu/goldenpath/help/chain.html)). This heuristic is used by [chaintools](https://github.com/alejandrogzi/chaintools) for fast chain file parsing, with its violation not being anyhow mitigated by TOGA2. If your chain file does not contain blank line separators, insert them with this or similar command:
```sed -i ’1p; /chain/s/^/\n/g’ in.chains```

## Reference annotation Bed file

### Bed file sanity checklist

### Converting GTF/GFF files into Bed12 format

# Additional input

## Isoform table

## U12 & non-canonical U2 introns file

## CESAR2 profiles

## Transcript URL table