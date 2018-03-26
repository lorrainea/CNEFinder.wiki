### Parameters
```
 Usage: CNEFinder <options>
 Standard (Mandatory):
  -r, --ref-genome-file		<str>		FASTA reference genome filename.
  -q, --query-genome-file	<str>		FASTA query genome filename.
  -e, --exons-ref-file		<str>		GTF/GFF exon coordinates for reference genome filename.
  -f, --exons-query-file	<str>		GTF/GFF exon coordinates for query genome filename.
  -l, --min-seq-length		<int>		Minimum length of CNE.
  -t, --sim-threshold		<dbl>		Threshold of similarity between sequences (0-1].
  -o, --output-file		<str>		Output filename with CNEs identified in BED format.

  Either 1. or 2.
    1.Search using gene name:
    -g, --ref-gene-file		<str>		GTF/GFF filename containing gene data for reference genome.
    -n, --ref-gene-name		<str>		Name of gene in reference genome in which CNEs will be identified.
    -j, --query-gene-file	<str>		GTF/GFF filename containing gene data for query genome.
    -m, --query-gene-name	<str>		Name of gene in query genome in which CNEs will be identified.

    2.Search using index position:
    -y, --ref-chrom		<str>		Chromosome of reference genome.
    -z, --query-chrom		<str>		Chromosome of query genome.
    -a, --ref-start		<int>		Start CNE search from this position of reference sequence.
    -b, --ref-end		<int>		End CNE search at this position of reference sequence.
    -c, --query-start		<int>		Start CNE search from this position of query sequence.
    -d, --query-end		<int>		End CNE search at this position of query sequence.

 Optional:
  -Q, --mem-length		<int>		Minimum length of maximal exact matches. Default:18.
  -M, --merged-length		<dbl>		Minimum length (in terms of CNE length) of merged matches to be extended. Default:0.5.
  -s, --ext-threshold		<dbl>		Threshold to further extend similarity threshold by. Default:0.05.
  -u, --max-seq-length		<int>		Set a maximum length for the CNE. Default:2000.
  -p, --repeat-regions		<int>		Choose 1 to filter repetitive regions of genomes or 0 otherwise. Default:1.	
  -v, --rev-complement		<int>		Choose 1 to compute CNEs for reverse complement or 0 otherwise. Default:0.
  -x, --remove-overlaps		<int>		Choose 1 to remove overlapping CNEs or 0 otherwise. Default:1.

 Number of threads:
  -T, --threads			<int>		Number of threads to use. Default:1. 
```

CNEFinder will identify CNEs within the specified chromosomes of both genomes, between a pair of index positions input by the user or identified through the gene files. The tool works by identifying CNEs of length at least l, with a minimum similarity threshold of size t (which can be extended further depending on the extension threshold s). A maximum CNE length u can be specified.

**Optional Parameters**

Step 1 of the algorithm identifies maximal exact matches between the reference and query sequences.

Step 2 of the algorithm merges the maximal exact matches into a chain of matches.

Step 3 of the algorithm extends the merged matches to identify CNEs of minimum length -l, maximum length -u and similarity threshold -t.

```
-Q, --mem-length: The user can set the desired value for the minimum value of the maximal exact matches to be identified for step 1.

-M --merged-length: The user can set the minimum required length (in terms of -l) of the merged matches to then be further extended. If the merged matches are > -M then they are extended.

-s --ext-threshold: The user can set a value for further extending the CNEs (step 3) to identify if longer CNEs with threshold -t can be identified.
```

**Running CNEFinder using Gene name**

Identify CNEs of length 150 and 95% similarity threshold within the ZEB2 cluster (identified from the hg38_genes and galGal4_genes files) using the command:

```
./cnef -r hg38.fa  -q galGal4.fa -e hg38_exons -f galGal4_exons -g hg38_genes -n zeb2 -j galGal4_genes -m zeb2 -t 0.95 -l 150 -o output
```
When searching for CNEs using the gene name, CNEFinder searches around the gene, specifically 0.5% of the chromosome length to the left and right of the gene coordinates.

**Running CNEFinder using index positions**

Identify CNEs of length 150 and 95% similarity threshold between positions 144121063 – 146282147 of chromosome 2 for hg38 and 31812269 – 33916777 of chromosome 7 for galGal4 , using the command:

```
./cnef  -r hg38.fa  -q galGal4.fa  -e hg38_exons  -f galGal4_exons -y 2 -z 7  -a 144121063 -b 146282147 -c 31812269 -d 33916777 -t 0.95 -l 150 -o output
```

**Running CNEFinder for entire chromosomes**

Set parameters -a and -b to 0 to search the entire specified chromosome of the reference genome. 
Set parameters -c and -d to 0 to search the entire specified chromosome of the query genome.

To identify CNEs of length 150 and 95% similarity threshold within chromosome 2 for hg38 and chromosome 7 for galGal4, use the command:
```
./cnef  -r hg38.fa  -q galGal4.fa  -e hg38_exons  -f galGal4_exons -y 2 -z 7  -a 0 -b 0 -c 0 -d 0 -t 0.95 -l 150 -o output
```

To identify CNEs of length _150_ and _95%_ similarity threshold within chromosome 2 for hg38 and 31812269 – 33916777 of chromosome 7 for galGal4, use the command:
```
./cnef  -r hg38.fa  -q galGal4.fa  -e hg38_exons  -f galGal4_exons -y 2 -z 7  -a 0 -b 0 -c 31812269 -d 33916777 -t 0.95 -l 150 -o output
```


