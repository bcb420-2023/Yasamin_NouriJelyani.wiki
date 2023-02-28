* When was your annotation source published?
 * Gene names have changed
 * If data was updated, the date will be the updated date

* What identifier does your annotation use?
 * Gene names -> associate with genes
 * HGNC symbols, your data might not have
 * Need to align

* How can I access the annotation source?
 * browse data on their website
 * screen grab: bad

* Is your data an ontology (categories that show properties and relationships): 
 * Gene Ontology: structure s.t. different terms are related with parent child relation. We will use Biological process GO heirarchy.  

* How would you classify your annotation type?
 * pathway? or process annotation
 * All patients with certain genes expressed -> signature: associated with disease
 * 
* How often is annotation source annotated?
 * identifiers might not exist in db anymore
 * we updated them in A1 before using the annotation resource
* what format is the data released?
 * text-delimited
 * gmt giles to rep genes is ideal
 * biopax format to describe pathway
* Name of datasource for annotation:
 * Pathway database: 
  * Patway Commons
  * MsigDB: yearly data update -> curated data: pathways, molec signatures: associate sig with genes, Hallmarks
  * iRefIndex: protein interaction database
  * GeneCards

 * Putting these together to use

* What to know about annotation source:
 * Where did it come from?
  * is it from a primary publication?
  * Is it curated by a consortium? - someone got rid of noise
  * Is it computationally defined? - GO - grab annotation from human genes and use it 
* IEA: electronic annotation - not want this, unless there isn't enough to look at
 * How is it released and how often is it
   released?
  *Is it a custom format? gmt
   format? - gmt is good
  * available for download from a
  website or ftp site? - bioconducter is older that the actual data
 * queriable and accessibly through
   a REST interface? - REST is easy to use to access the data
 * Is it versioned? 

* Article: Enrichment analysis in site - site might not update regularly
you lose alot of info if older annotation source not updated
* genes outputting pathways
* if you don;t update, you miss a lot of info
* becuase annotations change constantly 
* GMT file format used in enrichment analysis:
 * Row: path/gene set
* path name, desc, list of genes associated with path

* cleaned data, found list of differentially expressed genes - > list of genes translate to something that we can use -> process of what is happening with data
* loaded data from GEO, filtered to get rid of low counts, defined groups from column header, created edgeR object,
patient and cell type
* edgeR object, defined model, patient: confounding variable and cell type:CA125+/-
* data is negative binomial
* test diff exp using cell type differences
* scored genes: how many are significantly differentially expressed
* SLIDE 12 WAS NEVER COVERED BEFORE! ASK
* How many genes are up/down regulated
* positive log FC: up regulated, sig with pValue
* pathway might have all genes going up, so look at up and down seperately to get a diff list of genes
