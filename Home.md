# TOGA2
<img src="https://github.com/hillerlab/TOGA2/blob/main/wiki/LOGO_TOGA2.png" width=“350">

TOGA2 is a revised version of Tool to infer Orthologs from Genome Alignments, which doubles down on the strong points of the original tool while reducing memory and runtime requirements and adding multiple new features.

# How to use this Wiki
This documentation is aimed to provide you with all the necessary information on how to install, run, and analyse the results of TOGA2. The contents are loosely organised into the following major blocks:
* TOGA2 installation
* Input file preparation
* Description of TOGA2 pipeline, with documented algorithms for different pipeline steps and procedures
* Output file description
* Suggestions on TOGA2 results analysis

A detailed table of contents follows below. You can also look up the contents in the sidebar on the right side of each page.

To facilitate user experience, most of the pages have short introduction sections or information boxes containing the required minimum of knowledge necessary to process the page’s contents. If a certain aspect of the TOGA2 pipeline is better explained elsewhere in this Wiki, the page provides cross-links to respective Wiki sections. If you struggle with the specific terms or their use in the context of TOGA2, consider visiting the [Glossary](https://github.com/hillerlab/TOGA2/wiki/Glossary) page.

>[!WARNING]
> TOGA2 documentation is currently in progress. Pipeline description and code documentation (e.g., `cookbook` contents, README, and this Wiki) will be expanded with time.

# Contents

* [Start page](https://github.com/hillerlab/TOGA2/wiki)
* [Installation](https://github.com/hillerlab/TOGA2/wiki/Installation)
* [Input files](https://github.com/hillerlab/TOGA2/wiki/Input-files)
    * [Automated input generation with "prepare‐input" mode](https://github.com/hillerlab/TOGA2/wiki/Automated-input-generation-with-%22prepare%E2%80%90input%22-mode)
    * [SpliceAI prediction generation with “spliceai" mode](https://github.com/hillerlab/TOGA2/wiki/SpliceAI-prediction-generation-with-“spliceai%22-mode)
* [Pipeline description]()
    * [feature_extraction](https://github.com/hillerlab/TOGA2/wiki/feature_extraction)
    * [classification](https://github.com/hillerlab/TOGA2/wiki/classification)
    * [preprocessing](https://github.com/hillerlab/TOGA2/wiki/preprocessing)
    * [alignment](https://github.com/hillerlab/TOGA2/wiki/alignment)
        * [Exon annotation](https://github.com/hillerlab/TOGA2/wiki/Exon-annotation)
        * [Inactivating mutations](https://github.com/hillerlab/TOGA2/wiki/Inactivating-mutations)
    * [gene_inference](https://github.com/hillerlab/TOGA2/wiki/gene_inference)
    * [Loss status classification](https://github.com/hillerlab/TOGA2/wiki/Loss-status-classification)
        * [Computing CDS integrity statistics](https://github.com/hillerlab/TOGA2/wiki/Computing-CDS-integrity-statistics)
    * [Ortholog classification]()
* [Using SpliceAI predictions with TOGA2]()
* [Output description](https://github.com/hillerlab/TOGA2/wiki/Output-structure)
    * [Top level files](https://github.com/hillerlab/TOGA2/wiki/Top-level-files)
    * [meta](https://github.com/hillerlab/TOGA2/wiki/meta)
    * [logs](https://github.com/hillerlab/TOGA2/wiki/logs)
    * [tmp](https://github.com/hillerlab/TOGA2/wiki/tmp-)
    * [nextflow](https://github.com/hillerlab/TOGA2/wiki/nextflow)
    * [ucsc_browser_files](https://github.com/hillerlab/TOGA2/wiki/ucsc_browser_files)
* [Interpreting TOGA2 results]()
    * [Query projection & gene notation](https://github.com/hillerlab/TOGA2/wiki/Query-projection-&-gene-notation)
    * [Rejection reasons](https://github.com/hillerlab/TOGA2/wiki/Rejection-reasons)
* [Logging & troubleshooting](https://github.com/hillerlab/TOGA2/wiki/Logging-&-troubleshooting)
* [Glossary](https://github.com/hillerlab/TOGA2/wiki/Glossary)