* What sort of data is it? What sort of information does it offer us?
  * [GO](http://geneontology.org/) is standardized curated ontology that annotates genes across many species. GO is divided into three main section, biological process, molecular function and cellular component. Each branch describes a different set of annotations. Biological process contains pathways and processes, molecular function outlines functional characteristics like enzymatic activity or RNA binding, and cellular component details the location with in the cell that the gene is found.
  * NCBI Gene is a database that provides information on genes from various organisms, including humans. The data in NCBI Gene includes:

Gene IDs: NCBI Gene assigns unique identifiers to genes that are recognized by the scientific community. These identifiers are used in other NCBI databases, such as PubMed, to link gene-related publications to a particular gene.

Gene Names and Symbols: NCBI Gene provides standardized names and symbols for genes, which are used to identify and annotate genes. These names and symbols are assigned by the HUGO Gene Nomenclature Committee (HGNC) for human genes.

Gene Function and Description: NCBI Gene provides a brief summary of the function and description of each gene. This information is obtained from various sources, such as GeneRIFs (Gene References into Function), GeneReviews, and the literature.

Gene Location: NCBI Gene provides information on the location of each gene, including its chromosomal location and genomic coordinates.

Gene Expression: NCBI Gene provides information on gene expression, including data from various sources such as GEO (Gene Expression Omnibus) and SRA (Sequence Read Archive).

Sequence Information: NCBI Gene provides sequence information for genes, including genomic and protein sequences, as well as transcripts and exons.

Genetic Variation: NCBI Gene provides information on genetic variations associated with genes, such as single nucleotide polymorphisms (SNPs), copy number variations (CNVs), and structural variations (SVs).

NCBI Gene offers a wide range of information related to genes from various organisms, including humans. Here are some examples of the types of information available through NCBI Gene:

Gene ID and Names: Each gene in the NCBI Gene database has a unique identifier, as well as a standardized name and symbol, which helps researchers to quickly identify and refer to specific genes.

Gene Function and Description: NCBI Gene provides a brief summary of the function and description of each gene. This information is obtained from various sources, such as GeneRIFs (Gene References into Function), GeneReviews, and the scientific literature.

Gene Location: NCBI Gene provides information on the location of each gene, including its chromosomal location and genomic coordinates. This information is useful for studying the organization and regulation of genes within the genome.

Genetic Variation: NCBI Gene provides information on genetic variations associated with genes, such as single nucleotide polymorphisms (SNPs), copy number variations (CNVs), and structural variations (SVs). This information is useful for studying the genetic basis of disease and for identifying potential drug targets.

Gene Expression: NCBI Gene provides information on gene expression, including data from various sources such as GEO (Gene Expression Omnibus) and SRA (Sequence Read Archive). This information is useful for studying the regulation of gene expression

* When and where was is published?
  * Originally published in 2000 [Gene ontology: tool for the unification of biology. The Gene Ontology Consortium.](https://www.ncbi.nlm.nih.gov/pubmed/10802651) with countless updates over the years. The latest, [The Gene Ontology Resource: 20 years and still GOing strong.](https://www.ncbi.nlm.nih.gov/pubmed/30395331), published last year.
* Is this annotation set updated regularly or is it a static source?
  * Yes. GO is updated regularly. They release monthly updates to their ontology and annotation files.
* Where can I find this data?
  * The data (both the ontology definition and the annotations) can be downloaded directly from their [website](http://geneontology.org/docs/downloads/) but are also available through zenodo as DOIs.
* How is the data formatted and released? Does it exist in some sort of standard file format?
  * Ontology files are available in OBO or OWL format. OBO is human readable file where as OWL is xml representation of the ontology graph.
Annotation files are available in GAF (Go annotation file) which is a flat file defined by GO or in a GPAD which is also flat file defined by GO but is designed to be more normalized.
GO annotations are also available through many of the popular gene/protein search engines like ensembl, ncbi or uniprot. All annotations come from GO. The annotations found for each species in GO are often supplied by the primary data source for the given species (For example MGI for mouse, and HGNC for human...)
What identifiers are associated with these annotations?
Depends on the annotation source. The Primary database choose the primary GO identifier but often recognized official symbol and ids are used. (For example HGNC symbol and ID for human)
If you get your GO annotations from a different source (for ensembl for example) they will be mapped to the primary identifier of that data source (ensembl gene ids for example.)

references:

NCBI Gene: https://www.ncbi.nlm.nih.gov/gene

NCBI Gene Help Manual: https://www.ncbi.nlm.nih.gov/books/NBK537382/

NCBI GeneRIFs: https://www.ncbi.nlm.nih.gov/gene/about-generifs/

NCBI GeneReviews: https://www.ncbi.nlm.nih.gov/books/NBK1116/

NCBI GEO: https://www.ncbi.nlm.nih.gov/geo/

NCBI SRA: https://www.ncbi.nlm.nih.gov/sra/

NCBI Variation Viewer: https://www.ncbi.nlm.nih.gov/variation/view/