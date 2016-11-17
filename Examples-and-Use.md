Example files are in the "Examples" folder.  The Examples folder contains the fasta and [BED files](https://github.com/lmlui/findAntisense/wiki/Bed-files) of the mature ribosomal RNAs from _Pyrobaculum calidifontis_.

**IMPORTANT** The ids in the fasta files should match the corresponding names in the BED file

Basic use:    

    python findAntisense.py <sequence query> <fasta file of targets> <bed file containing genomic positions of targets>

Examples

This will out put a file called "GGTGTTTCTAAG.results.txt" with the targets: 

    python findAntisense.py "GGTGTTTCTAAG" Examples/pca.rRNA.mature.fasta Examples/pca.rRNA.mature.bed

To name the output file, output to standard out and pipe to the desired file name:

    python findAntisense.py "GGTGTTTCTAAG" Examples/pca.rRNA.mature.fasta Examples/pca.rRNA.mature.bed -i > example.out
