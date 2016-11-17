BED format was developed to help display genomic data for the UC Santa Cruz Genome Browser. A detailed description of BED format can be found at the [UCSC Genome Browser website](https://genome.ucsc.edu/FAQ/FAQformat#format1), but here is a brief description.

Comments can be added into the file by starting the line with "#".

Each line of a bed file should look like this:

    chr start stop name score strand 

**chr** - name of the chromosome or scaffold.  !! This should match the names in the corresponding fasta file

**start** - starting position of the feature.  

**end** - ending position of the feature

**name** - name of the feature

**score** - A score between 0 and 1000.  This was used to color features in the genome browser different shades.  As a default we use 1000.

**strand** - strand of the feature, either "+" or "-".

