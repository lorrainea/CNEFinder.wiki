The CNEs output will be in BED format as follows:

```
chr2		144156363	144156644	chr7		32353421	32353702
chr2		144256770	144257007	chr7		32401718	32401957
chr2		144281790	144281951	chr7		32409171	32409332
chr2		144281974	144282160	chr7		32409355	32409540
chr2		144331110	144331341	chr7		32431841	32432072
chr2		144351805	144352133	chr7		32451959	32452288
chr2		144366401	144366561	chr7		32459304	32459464

```
The first column shows the chromosome name in the reference genome.

The second and third columns show the start and end of the CNE in the specified chromosome of the reference genome.

The fourth column shows the chromosome name in the query genome.

The fifth and sixth columns show the start and end of the CNE in the specified chromosome of the query genome.

The above example is the truncated output of the following command
```
./cnef  -r hg38.fa  -q galGal4.fa  -e hg38_exons  -f galGal4_exons -y 2 -z 7  -a 144121063 -b 146282147 -c 31812269 -d 33916777 -t 0.95 -l 150 -o output
```
