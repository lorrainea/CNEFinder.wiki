## CNEFinder - CNE Identifier
This example demonstrates how to identify Conserved Non-coding Elements (CNEs) between the **Human (hg38)** genome and **Chicken (galGal4)** genome. For a description of what CNEs are, see [Harmston et al. 2013](http://rstb.royalsocietypublishing.org/content/368/1632/20130021.long), [Polychronopoulos et al. 2014](http://journals.plos.org/plosone/article/metrics?id=10.1371/journal.pone.0095437) 

```
 Usage: CNEFinder <options>
 Standard (Mandatory):
  -r, --ref-genome-file		<str>		FASTA reference genome filename.
  -q, --query-genome-file	<str>		FASTA query genome filename.
  -e, --exons-ref-file		<str>		GTF/GFF exon coordinates for reference genome filename.
  -f, --exons-query-file	<str>		GTF/GFF exon coordinates for query genome filename.
  -l, --min-seq-length		<int>		Minimum length of CNE.
  -t, --sim-threshold		<dbl>		Threshold of similarity between sequences.
  -o, --output-file		<str>		Output filename with CNEs identified in BED format.

  Either 1. or 2.
    1.Search using gene name:
    -g, --ref-gene-file		<str>		GTF/GFF filename containing gene data for reference genome.
    -n, --ref-gene-name		<str>		Name of gene in reference genome in which CNEs will be identified.
    -j, --query-gene-file	<str>		GTF/GFF filename containing gene data for query genome.
    -m, --query-gene-name	<str>		Name of gene in query genome in which CNEs will be identified.

    2.Search using coordinates:
    -y, --ref-chrom		<str>		Chromosome of reference genome.
    -z, --query-chrom		<str>		Chromosome of query genome.
    -a, --ref-start		<int>		Start CNE search from this position of reference sequence.
    -b, --ref-end		<int>		End CNE search at this position of reference sequence.
    -c, --query-start		<int>		Start CNE search from this position of query sequence.
    -d, --query-end		<int>		End CNE search at this position of query sequence.

 Optional:
  -s, --ext-threshold		<dbl>		Threshold to further extend similarity threshold by. Default:0.05.
  -u, --max-seq-length		<int>		Set a maximum length for the CNE. Default:2000.
  -p, --repeat-regions		<int>		Choose 1 to filter repetitive regions of genomes or 0 otherwise. Default:1.	
  -v, --rev-complement		<int>		Choose 1 to compute CNEs for reverse complement or 0 otherwise. Default:0.
  -x, --remove-overlaps		<int>		Choose 1 to remove overlapping CNEs or 0 otherwise. Default:1.

 Number of threads:
  -T, --threads			<int>		Number of threads to use. Default:1. 
```

### Obtain Data Files
1. [Click here](http://hgdownload.cse.ucsc.edu/goldenPath/hg38/bigZips/hg38.fa.gz) to download **hg38 chromosomes**.
2. [Click here](http://hgdownload.cse.ucsc.edu/goldenPath/galGal4/bigZips/galGal4.fa.gz) to download **galGal4 chromosomes**.
3. Create exon file **hg38_exons** for hg38. Exonic coordinates for hg38 can be retrieved using R/bioconductor:

```
require(TxDb.Hsapiens.UCSC.hg38.knownGene)
exonsRanges <- exons(TxDb.Hsapiens.UCSC.hg38.knownGene)
```
 
4. Create exon file **galGal4_exons** for galGal4. Exonic coordinates for galGal4 can be retrieved using biomaRt, Bioconductor R package:

```
require(biomaRt)
ensembl <- useMart(biomart="ENSEMBL_MART_ENSEMBL", host="dec2015.archive.ensembl.org")
ensembl <-  useDataset("ggallus_gene_ensembl",mart=ensembl)
attributes <- listAttributes(ensembl)
exons <- getBM(attributes=c("chromosome_name", "exon_chrom_start",
"exon_chrom_end", "strand"),
mart=ensembl)
exonsRanges <- GRanges(seqnames=exons$chromosome_name,
ranges=IRanges(start=exons$exon_chrom_start,
end=exons$exon_chrom_end),
strand=ifelse(exons$strand==1L, "+", "-")
)
seqlevelsStyle(exonsRanges) <- "UCSC"
```

5. Create gene file **hg38_genes** for hg38. Follow [instructions](http://www.ensembl.org/info/data/biomart/biomart_r_package.html) in biomaRt, Bioconductor R package to retrieve genic coordinates for **GRCh38(hg38)**. Column names should comply with the following format:

    ```
    gene_name	chromosome_name	start_position	end_position	status
    WI2-2998D17.2	1	223741977	223742862	KNOWN
    AC020910.2	19	35166998	35168486	KNOWN
    SNRPEP10	1	223831811	223832085	KNOWN
    CTC-523E23.1	19	35302738	35305249	NOVEL
    PHBP11	1	224044281	224045089	KNOWN

    ```

6. Create gene file **galGal4_genes** for galGal4. Same as above but select **ggallus_gene_ensembl** as an ensembl dataset.

### Install and Compile CNEFinder
7. **Install** CNEFinder using command _./pre-install.sh_
8. **Compile** CNEfinder using command _make -f Makefile_ for **Linux OS**. The standard gcc available on OS X through XCode and Clang doesn't support OpenMP. To install the Homebrew version of gcc with OpenMP support you need to install it with
```
brew install gcc --without-multilib
```
Then run _make -f Makefile_M_ for **Mac OS**.

### Run CNEFinder
9. Identify CNEs of **length 150** and **95% similarity threshold** within the **ZEB2 cluster** using the command:

```
./cnef -r hg38.fa  -q galGal.fa -e hg38_exons -f galGal4_exons -g hg38_genes -n zeb2 -j galGal4_genes -m zeb2 -t 0.95 -l 150 -o output
```

**OR**

10. Identify CNEs of **length 150** and **95% similarity threshold** between positions **144121063 – 146282147** of **chromosome 2** for hg38 and **31812269 – 33916777** of **chromosome 7** for galGal4 , using the command:

```
./cnef  -r hg38.fa  -q galGal4.fa  -e hg38_exons  -f galGal4_exons -y 2 -z 7  -a 144121063 -b 146282147 -c 31812269 -d 33916777 -t 0.95 -l 150 -o output
```