This guide outlines the steps for running FALCON-Unzip for HiFi data. It assumes that FALCON-unzip was installed via pbBioConda and that Falcon has already been run on the input data. There have been substantive changes to FALCON-Unzip that warrant this wiki. For example, the polishing stage has been completely rewritten to use RACON, decreasing runtimes and increasing accuracy. 

Warning: This is an unofficial developer guide meant to cover the basics until a formal document is written. If you find bugs/problems/concerns please raise them via [GitHub issues](https://github.com/PacificBiosciences/pbbioconda/issues).


## TL;DR

Brackets `{}` denote variables. For example, `{movie}` means multiple movies.

1. Extract HiFi reads from PacBio BAMs:
```
samtools fasta {movie}.bam > {movie}.fasta
samtools fastq {movie}.bam > {movie}.fastq
``` 

2. Generate a single fastq file:
```
cat {movie}.fastq > {falcon_unzip_input}.fastq
```

3. Edit and run the FALCON config, be sure `input_type = preads` and include the FASTA fofn. For additional details see [FALCON/FALCON-Unzip documentation](https://github.com/PacificBiosciences/pb-assembly). 
```
 [General]
 input_type = preads
 input_fofn = CCS.fasta.fofn
```

3. Setup FALCON-unzip `fc_unzip.cfg`


## Common questions 

> Can I mix CLR and CCS/HiFi data? 

Not currently. It's difficult to mix CLR and HiFi data because they have different error profiles and read lengths.  

> Why are both FASTA and FASTQ required?

Falcon uses FASTA and Falcon-Unzip uses FASTQ for polishing. It's important that the FASTA and FASTQ files contain the same reads.