This guide outlines the steps for running FALCON-Unzip for HiFi data. It assumes that FALCON-unzip was installed via pbBioConda and that Falcon has already been run on the input data. There have been substantive changes to FALCON-Unzip that warrant this wiki. For example, the polishing stage has been completely rewritten to use RACON, decreasing runtimes and increasing accuracy. 

Warning: This is an unofficial developer guide meant to cover the basics until a formal document is written. If you find bugs/problems/concerns please raise them via [GitHub issues.](https://github.com/PacificBiosciences/pbbioconda/issues) 


## TL;DR

## Common questions 

> Can I mix CLR and CCS/HiFi data. 

Not currently. It's difficult to mix CLR and HiFi data because they have different error profiles and read lengths.  

> 