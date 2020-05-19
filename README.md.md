<p align="center">Improved Phased Assembler (IPA)</p>
<p align="center">HiFi assembler from PacBio</p>
***

## Quick Start:

`install from biconda`
`ipa local -i {myreads.fasta}`



## Typical Workflows:


A. Diploid run with polishing

`ipa local -i {myreads.fasta}`


B. Diploid run with polishing and multiple fastq

`ipa local -i {myreads1.fastq} -i {myreads2.fastq}`


C. "Dry run" to test environment and command, specify run directory name

`ipa local --dry-run --run-dir {myoutdir} -i {myreads.fastq}`


D. Fast draft assembly  (no polishing or phasing)

`ipa local --no-polish --no-phase -i {myreads.fastq}`


E. Haploid assembly with polishing

`ipa local --no-phase -i {myreads.fastq}`


### common solutions:

A. Specify run directory and tmp directory - in case of disk space issues.

`ipa local --run-dir {my_outdir} --tmp-dir ${PWD} -i {myreads.fastq}`


B. Resume run - in case of crash (always on for dist-mode)

`ipa local --run-dir {myoutdir} {myreads.fastq} --resume`
