The CNEs output will be in BED format as follows:

```
chr2	144156363	144156644	chr7	32353421	32353702	281	281	95.73	0.50
chr2	144256770	144257007	chr7	32401718	32401957	237	239	95.78	0.50
chr2	144281790	144281951	chr7	32409171	32409332	161	161	95.65	0.50
chr2	144281974	144282160	chr7	32409355	32409540	186	185	95.14	0.50
chr2	144331110	144331341	chr7	32431841	32432072	231	231	95.24	0.50
chr2	144351805	144352133	chr7	32451959	32452288	328	329	95.12	0.50
chr2	144366401	144366561	chr7	32459304	32459464	160	160	95.00	0.50

```
Column 1: Chromosome name in the reference genome.

Column 2: The start coordinate of the CNE in the specified chromosome of the reference genome.

Column 3: The end coordinate of the CNE in the specified chromosome of the reference genome.

Column 4: Chromosome name in the query genome.

Column 5: The start coordinate of the CNE in the specified chromosome of the query genome.

Column 6: The end coordinate of the CNE in the specified chromosome of the query genome.

Column 7: Length of CNE in reference sequence.

Column 8: Length of CNE in query sequence.

Column 9: Similarity threshold of CNE.

Column 10: Statistical significance of CNE.


The above example is the truncated output of the following command
```
./cnef  -r hg38.fa  -q galGal4.fa  -e hg38_exons  -f galGal4_exons -y 2 -z 7  -a 144121063 -b 146282147 -c 31812269 -d 33916777 -t 0.95 -l 150 -o output
```
