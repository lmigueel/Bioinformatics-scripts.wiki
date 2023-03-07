Welcome to the Bioinformatics-scripts wiki! Let's explain all the repositories.

**1. Repository:  [/ySGD_converter](https://github.com/lmigueel/Bioinformatics-scripts/tree/main/ySGDconverter)**

  A converter from Saccharomyces Genome Database (SGD) ID to Gene name and vice versa.
- Option 1: Convert SGDID to Gene name
- Option 2: Convert Gene name to SGDID
- Examples in [usage.py](https://github.com/lmigueel/Bioinformatics-scripts/blob/main/ySGDconverter/usage.py)

**2. Script: [topGO.R](https://github.com/lmigueel/Bioinformatics-scripts/blob/main/topGO.R)**
  
  R script to execute a gene set enrichment analysis

**3. Script: [Manipulação de vias KEGG em python](https://github.com/lmigueel/Bioinformatics-scripts/tree/main/Manipulating_KEGG_maps)**

  Manipulating KEGG pathways using Python. Including search for genes in any pathway, reactions, maps and more. I leave you a script.
  Manipulation performed by two packages: Biopython and Bioservices.

**4. Script: [DESeq2.R](https://github.com/lmigueel/Bioinformatics-scripts/blob/main/DESeq2_script.R)**

  R script for differential expression analysis using DESeq2

**5. Script: [NetworkX analysis](https://github.com/lmigueel/Bioinformatics-scripts/blob/main/STRING_PPI_analysis_networkx.py)**

  Python script for networkX analysis using STRING database

**6. Script: [WGCNA analysis](https://github.com/lmigueel/Bioinformatics-scripts/blob/main/wgcna.R)**

  R script for WGCNA analysis, including module detection, network construction and traits association

  Python script for networkX analysis using STRING database

**7. Script: [Finding gaps and indels of best HSP (lowest e-value) in blast XML file](https://github.com/lmigueel/Bioinformatics-scripts/blob/main/filter_best_hsp_blastp.py)**

A script that takes the .XML files generated when someone performs a BlastP against our dataset and prints as output a text file containing the position of the gaps and indels that were found in the alignment, with the position of these mutations and what was the replacement of amino acids preferably in the A123B format, where "A" is the amino acid in the reference sequence, "123" is the position in the alignment, and "B" is the amino acid in the query sequence.

Another script reports all gaps and indels in all HSP, not only in the best. It's found [here](https://github.com/lmigueel/Bioinformatics-scripts/blob/main/filter_all_hsp_blastp.py).