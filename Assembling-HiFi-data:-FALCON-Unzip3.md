This guide outlines the steps for running FALCON and FALCON-Unzip with HiFi data. There have been substantive changes to the code base that warrant this wiki. For example, new parameters have been exposed in FALCON and the polishing stage in FALCON-Unzip has been completely rewritten to use RACON, decreasing runtimes and increasing base accuracy.

For reference, here are two papers that discuss the advantages of HiFi assembly for human:

* [Highly-accurate long-read sequencing improves variant detection and assembly of a human genome](https://www.biorxiv.org/content/10.1101/519025v2)
* [Improved assembly and variant detection of a haploid human genome using single-molecule, high-fidelity long reads](https://www.biorxiv.org/content/10.1101/635037v3)

If you find bugs/problems/concerns please raise them via [GitHub issues](https://github.com/PacificBiosciences/pbbioconda/issues).


***

## Install FALCON and FALCON-Unzip from pbbioconda

Please follow instructions on our readthedocs [page](https://github.com/PacificBiosciences/pb-assembly#availability).

More details about [configuration](https://github.com/PacificBiosciences/pb-assembly#configuration).


## Run FALCON with HiFi Data

**1.** Obtain Q20 HiFi reads from CCS Analysis and create fofn (only FASTA is needed for FALCON):
```
$ cat CCS.fasta.fofn
/path/to/my/{movie1}.Q20.fasta
/path/to/my/{movie2}.Q20.fasta
```

**2.** Edit the FALCON config; here is an example for HiFi data: [fc_run_HiFi.cfg](https://github.com/PacificBiosciences/pb-assembly/blob/master/cfgs/fc_run_HiFi.cfg)

Be sure `input_type = preads` and include the FASTA fofn.
```
 [General]
 input_type = preads
 input_fofn = CCS.fasta.fofn
```

The newly exposed parameters for HiFi assembly are `--ignore-indels` and `--min-idt` that allow higher stringency in read overlap:
```
# Parameters relevant to HiFi/CCS assembly.
length_cutoff_pr = 10000
ovlp_daligner_option = -k24 -h1024 -e.99 -l1000 -s100
ovlp_HPCdaligner_option = -v -B128 -M24    
ovlp_DBsplit_option = -s200
overlap_filtering_setting = --max-diff 400 --max-cov 400 --min-cov 2 --n-core 24 --min-idt 99.9 --ignore-indels
```
With HiFi data you should always include `--ignore-indels`. There is some tuning of `--min-idt` and `-e` in the `ovlp_daligner_option` section. In general, with an inbred genome where you don't plan to unzip, we suggest `-e.99` and `--min-idt 99.9` up to `--min-idt 99.99`. For a highly heterozygous genome that you plan to unzip, try `-e.96` and `--min-idt 96`. For human we use `-e.98` and `--min-idt 98`.


**3.** Run FALCON
```
fc_run.py fc_run.cfg
```

**4.** If you do not plan to unzip, we recommend mapping fastq of HiFi reads with [pbmm2](https://github.com/PacificBiosciences/pbmm2/) and polishing with [racon](https://github.com/isovic/racon).
```
pbmm2 align --preset CCS --sort -j {N} -J {N} {ref.fasta} {reads.fastq} {aln.bam}
samtools view -F 1796 -Q 20 {aln.bam} > {aln.sam}
racon -u -t {N} {reads.fastq} {aln.sam} {ref.fasta} > {polished.ref.fasta}
```

## Run FALCON-Unzip3

Brackets `{}` denote variables. For example, `{movie}` means multiple movies.

**1.** Obtain Q20 HiFi reads from CCS Analysis (both fasta and fastq are needed for FALCON-Unzip):
```
{movie1}.Q20.fasta
{movie2}.Q20.fasta
...
{movie1}.Q20.fastq
{movie2}.Q20.fasta
...
``` 

**2.** Generate and index a single fastq file:
```
cat {movie1}.fastq {movie2}.fastq ... > {falcon_unzip_input}.fastq
samtools fqidx {falcon_unzip_input}.fastq
```

**3.** Edit the FALCON-Unzip config, here is an example for HiFi: [fc_unzip_HiFi.cfg](https://github.com/PacificBiosciences/pb-assembly/blob/master/cfgs/fc_unzip_HiFi.cfg)

**New sections in FALCON-Unzip config for HiFi data:** 

A. In the `[Unzip]` section of the config file specify the path to your single fastq file made in the previous step.
```
[Unzip]
fastq=/path/to/my/{falcon_unzip_input}.fastq
```

B. We are in the process of deprecating/simplifying some of the job sections for FALCON-Unzip with HiFi data. All of the FALCON-Unzip job steps will remain for backward compatibility. However, if you're working with HiFi data pay attention to `[job.defaults]` and `[job.high]` these two sections configure the majority of resource requests.

* Setup job defaults (for polishing and other jobs ):
```
[job.defaults]
NPROC={cpu}
MB={mb}
njobs={njobs}
```

We recommend 2-4 CPUs for `[job.defaults]`


* Setup the high compute sections (for mapping/sorting). This section controls a few stages, like read mapping, and assembly that require a lot of processors:

```
[job.high]
njobs={njobs}
NPROC={cpu}
MB={mb}
```

* Setup the high memory sections (for single CPU jobs that require a lot of ram). This section controls the haplotig assembly stage:
```
[job.highmem]
njobs={njobs}
NPROC={cpu}
MB={mb}
```

**4.** run FALCON-Unzip.

```
fc_unzip.py --target="ccs" fc_unzip.cfg
``` 

***

## Common questions 

> Can I mix Long Read and HiFi data? 

Not currently. It's difficult to mix Long Read and HiFi data because they have different error profiles and read lengths.  

> Why are both FASTA and FASTQ required?

FALCON uses FASTA and FALCON-Unzip3 uses FASTQ for polishing. It's important that the FASTA and FASTQ files contain the same reads.

> How long does FALCON-Unzip3 take to run with HiFi data?

FALCON assembly with HiFi data takes about half as many CPU hours as Long Reads for a human genome. P-read generation in FALCON is skipped, which is the most expensive step. We re-worked read tracking stages in FALCON-Unzip3 which also reduces runtimes.

> What type of accuracy can I expect?

On human datasets (HG002) we've compared basepair accuracy for Long Read and HiFi assemblies and estimate about 3.5-fold fewer errors in HiFi assemblies. When we measure basepair accuracy in 100 kb windows by mapping contigs to a curated reference, we find that HiFi primary contigs and haplotigs have a median accuracy of 49-51 (Phred-scaled Q) where Q50 is 1 error per 100 kb. The phasing accuracy of unzipped HiFi haplotigs for human is > 99.9%.

DISCLAIMER
THIS WEBSITE AND CONTENT AND ALL SITE-RELATED SERVICES, INCLUDING ANY DATA, ARE PROVIDED "AS IS," WITH ALL FAULTS, WITH NO REPRESENTATIONS OR WARRANTIES OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING, BUT NOT LIMITED TO, ANY WARRANTIES OF MERCHANTABILITY, SATISFACTORY QUALITY, NON-INFRINGEMENT OR FITNESS FOR A PARTICULAR PURPOSE. YOU ASSUME TOTAL RESPONSIBILITY AND RISK FOR YOUR USE OF THIS SITE, ALL SITE-RELATED SERVICES, AND ANY THIRD PARTY WEBSITES OR APPLICATIONS. NO ORAL OR WRITTEN INFORMATION OR ADVICE SHALL CREATE A WARRANTY OF ANY KIND. ANY REFERENCES TO SPECIFIC PRODUCTS OR SERVICES ON THE WEBSITES DO NOT CONSTITUTE OR IMPLY A RECOMMENDATION OR ENDORSEMENT BY PACIFIC BIOSCIENCES.
