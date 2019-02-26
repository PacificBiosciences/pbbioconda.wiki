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