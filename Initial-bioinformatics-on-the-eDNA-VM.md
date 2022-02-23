28 January 2022

Copy files over from the z-drive to the virtual machine

```ssh diana.baetscher@161.55.97.134```

Make some directories to put the files...

```
[diana.baetscher@akc0ss-vu-134 ~]$ cd /genetics/edna/rawdata/
[diana.baetscher@akc0ss-vu-134 rawdata]$ mkdir 20220128_LiaUAFMiFish
```

And then copy the files from Diana's laptop (where I moved them off the z-drive)

```C:\Users\diana.baetscher\Work\eDNA\LiaUAF\20220126_LiaMiFisheDNA>scp *.gz diana.baetscher@161.55.97.134:/genetics/edna/rawdata/20220128_LiaUAFMiFish```


## Cutadapt

Make a directory for Lia's analyses in the ```edna/workdir/```

```
[diana.baetscher@akc0ss-vu-134 workdir]$ mkdir liaUAF
[diana.baetscher@akc0ss-vu-134 workdir]$ cd liaUAF/
[diana.baetscher@akc0ss-vu-134 liaUAF]$ mkdir trimmed

# activate the cutadapt conda environment
[diana.baetscher@akc0ss-vu-134 liaUAF]$ conda activate cutadaptenv
(cutadaptenv) [diana.baetscher@akc0ss-vu-134 liaUAF]$

```

MiFish primer sequences:
```
FWD 5'-GTCGGTAAAACTCGTGCCAGC
REV 5'-CATAGTGGGGTATCTAATCCCAGTTTG
```

Test it out on one file:

```
cutadapt -g GTCGGTAAAACTCGTGCCAGC -G CATAGTGGGGTATCTAATCCCAGTTTG -o ../e00370-A_S84_R1_trimmed.fastq.gz -p ../e00370-A_S84_R2_trimmed.fastq.gz e00370-A_S84_L001_R1_001.fastq.gz e00370-A_S84_L001_R2_001.fastq.gz

# this is the output from a single set of paired-end files
# we're looking to make sure 1) the primer sequence is found and 2) the primer sequences are trimmed at ~the same rate from the FWD and REV reads

(cutadaptenv) [diana.baetscher@akc0ss-vu-134 20220128_LiaUAFMiFish]$ cutadapt -g GTCGGTAAAACTCGTGCCAGC -G CATAGTGGGGTATCTAATCCCAGTTTG -o ../e00370-A_S84_R1_trimmed.fastq.gz -p ../e00370-A_S84_R2_trimmed.fastq.gz e00370-A_S84_L001_R1_001.fastq.gz e00370-A_S84_L001_R2_001.fastq.gz
This is cutadapt 3.5 with Python 3.9.7
Command line parameters: -g GTCGGTAAAACTCGTGCCAGC -G CATAGTGGGGTATCTAATCCCAGTTTG -o ../e00370-A_S84_R1_trimmed.fastq.gz -p ../e00370-A_S84_R2_trimmed.fastq.gz e00370-A_S84_L001_R1_001.fastq.gz e00370-A_S84_L001_R2_001.fastq.gz
Processing reads on 1 core in paired-end mode ...
Done           00:00:00        24,791 reads @  27.8 µs/read;   2.16 M reads/minute
Finished in 0.71 s (29 µs/read; 2.08 M reads/minute).

=== Summary ===

Total read pairs processed:             24,791
  Read 1 with adapter:                  24,752 (99.8%)
  Read 2 with adapter:                  24,745 (99.8%)
Pairs written (passing filters):        24,791 (100.0%)

Total basepairs processed:     7,461,706 bp
  Read 1:     3,725,134 bp
  Read 2:     3,736,572 bp
Total written (filtered):      6,273,783 bp (84.1%)
  Read 1:     3,205,319 bp
  Read 2:     3,068,464 bp

=== First read: Adapter 1 ===

Sequence: GTCGGTAAAACTCGTGCCAGC; Type: regular 5'; Length: 21; Trimmed: 24752 times

Minimum overlap: 3
No. of allowed errors:
1-9 bp: 0; 10-19 bp: 1; 20-21 bp: 2

Overview of removed sequences
length  count   expect  max.err error counts
18      2       0.0     1       0 2
19      1       0.0     1       0 0 1
20      102     0.0     2       6 86 10
21      24520   0.0     2       21903 2360 257
22      121     0.0     2       7 99 15
23      6       0.0     2       0 0 6


=== Second read: Adapter 2 ===

Sequence: CATAGTGGGGTATCTAATCCCAGTTTG; Type: regular 5'; Length: 27; Trimmed: 24745 times

Minimum overlap: 3
No. of allowed errors:
1-9 bp: 0; 10-19 bp: 1; 20-27 bp: 2

Overview of removed sequences
length  count   expect  max.err error counts
21      1       0.0     2       0 1
22      1       0.0     2       0 1
24      2       0.0     2       0 0 2
25      9       0.0     2       0 1 8
26      133     0.0     2       2 129 2
27      24499   0.0     2       23672 807 20
28      82      0.0     2       1 73 8
29      14      0.0     2       0 0 14
39      3       0.0     2       3
42      1       0.0     2       1
```

Okay, so that looks good. Time to run the whole thing...

Working in the ```/genetics/edna/workdir/liaUAF``` directory, make a list of the files that I want to trim using cutadapt and cycle over them using the above PE linked trimming.

*note: I removed the Undetermined reads files (R1 and R2) because the quality is poor enough that the barcode isn't read correctly and the rest of the read is also generally garbage.

```
# set DATA= to the directory with the rawdata files
DATA=/genetics/edna/rawdata/20220128_LiaUAFMiFish

# below, the first set of () creates an array, containing n elements of the desired trimmed and unique names
NAMELIST=$(ls ${DATA} | sed 's/e*_L001.*//' | uniq)
echo "${NAMELIST}"

# this provides the "basename" for the files, each of which has a read 1 and read 2

# Iterate over all elements in the above array
for i in ${NAMELIST}; do
   cutadapt --discard-untrimmed -g GTCGGTAAAACTCGTGCCAGC -G CATAGTGGGGTATCTAATCCCAGTTTG -o trimmed/${i}_R1.fastq.gz -p trimmed/${i}_R2.fastq.gz "$DATA/${i}_L001_R1_001.fastq.gz" "$DATA/${i}_L001_R2_001.fastq.gz";
done
```

Unzip those trimmed files for analysis in DADA2 (accessed through R). (DADA2 expects unzipped files)
```
# unzip files using pigz (much faster than gunzip)
(cutadaptenv) [diana.baetscher@akc0ss-vu-134 liaUAF]$ pigz -d trimmed/*.gz
```

## DADA2 analysis in R

Start up the RStudio VM interface by typing ```http://161.55.97.134:8787/``` into the browser.


## BLAST

```
(base) [diana.baetscher@akc0ss-vu-134 csv_outputs]$ nohup blastn -db nt -query MiFish_ASV_seqtab_nochim.csv -perc_identity 96 -qcov_hsp_perc 100 -num_threads 10 -out MiFish_ASV_blast.out -outfmt "6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore sscinames staxids"
```

And taxonkit for getting the taxonomic lineage for the BLAST search results:

```
[diana.baetscher@akc0ss-vu-134 csv_outputs]$ conda activate cutadaptenv
cat MiFish_ASV_blast.out | taxonkit lineage -c -i 14 > MiFish_96perc_taxlineage.txt

(cutadaptenv) [diana.baetscher@akc0ss-vu-134 csv_outputs]$ taxonkit reformat MiFish_96perc_taxlineage.txt -i 16 > MiFish_96perc_shorttaxlineage.txt


```

Somehow the final ASV (# 575) dropped out in the blastn search. I'm wondering if it has something to do with the file format? So I output that file again, which looks identical to the prior one, but named it `LiaUniqueSeqs.fasta` and will try running that through blast. I confirmed by manually checking NCBI that the ASV sequence for #575 is for three-spine stickleback. For what that's worth. ASV_574 matches up with the blast output (Homo sapiens).

```
nohup blastn -db nt -query LiaUniqueSeqs.fasta -perc_identity 96 -qcov_hsp_perc 100 -num_threads 10 -out LiaUniquesBlast.out -outfmt "6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore sscinames staxids"

```
Okay, confirmed by manually blasting that sequence on NCBI: it is only a 93% identity match to three-spined stickleback... so it's below our blast filtering criterion, and therefore, is dropped at this stage.