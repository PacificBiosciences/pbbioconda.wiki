# Bioconda problems and solutions
If you encounter problems using Bioconda, you might find a solution on this page.

----
### libcrypto -- openssl compatibility
If you have an error in `libcrypto.so` (e.g. running `samtools`), it might be caused by the incompatibility of openssl-1.0.2 and -1.1.1 and inconsistent versions for the tools in your environment.

The solution is fairly simple. In your `~/.condarc`, add this:
```
channel_priority: strict
```
That setting is only available with a recent version of **conda** itself (at least 4.6), so you might need to search the web to learn how to update conda.
----
### "That didn't help. I still have samtools-1.7 and the openssl compatibility problem."

Yeah, it's a problem for a lot of people. (https://github.com/bioconda/bioconda-recipes/issues/12100)

But try this:

    conda install samtools=1.9
    # or
    conda install samtools=1.10 # might work

For me, `1.9` worked. But I also had to _remove_ `channel_priority: strict`. ~cdunn

Another option:

    conda create -n pbipa0 pbipa samtools=1.9

(At the moment, that only works with py3.6, due to another recent regression in Bioconda. We are about to update to htslib-1.10, which should finally solve a lot of problems.)