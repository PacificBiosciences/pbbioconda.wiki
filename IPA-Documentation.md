# Typical Workflows:
## A. Diploid run with polishing

`ipa -i {myreads.fasta}  local`

B. Diploid run with polishing and multiple fastq

ipa -i {myreads1.fastq} -i {myreads2.fastq}  local

C. "Dry run" to test environment and command, specify run directory name

ipa --dry-run --run-dir {myoutdir} -i {myreads.fastq}  local

D. Fast draft assembly  (no polishing or phasing)

ipa --no-polish --no-phase -i {myreads.fastq}  local

E. Haploid assembly with polishing

ipa --no-phase -i {myreads.fastq}  local

common solutions:
A. Specify run directory and tmp directory - in case of disk space issues.

ipa --run-dir {my_outdir} --tmp-dir ${PWD} -i {myreads.fastq}  local

B. Resume run - in case of crash (always on for dist-mode)

ipa --run-dir {myoutdir} {myreads.fastq}  local --resume
