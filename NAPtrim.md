### Skip to:

[Introduction](#introduction)

[Recent changes](#recent-changes)

[Usage](#how-to-use-naptrim)

[The log file](#the-log-file)

[How it works](#how-it-works-external-functions-bolded)

# Introduction

This script wraps the excellent [cutadapt](https://cutadapt.readthedocs.io/en/stable/index.html) to trim primers from a pair or set of paired files. 

See below for the parameters that are required as inputs to pass to these methods.

The primary input to the script is a set of pairs of fastq files. The files can be given in any order at the end of the command, and the script will automatically detect pairs based on file names. The names must contain _R1 or _R2 for forward and reverse reads, and note that anything after this will be lost, so it is suggested this part of the name is last before the file extension (standard for Illumina files).

Primer trimming can be performed by either specifying a number of bases to trim from the start of the forward and reverse reads (i.e. the forward and reverse primer lengths) or by specifying a primer sequence to search for and remove if matched. Trimming by number of bases is near-guaranteed to remove all primer sequences unless indices have been improperly removed, but runs the risk of over-trimming and losing target sequence. Trimming by primer sequence is guaranteed to retain all of the target sequence, but is liable to miss primers where reads are low-quality and have multiple insertions, ambiguities or deletions. For this reason it's recommended to discard any reads where one or both of the pair have not successfully had primers removed, using the -stricttrim option (RECOMMENDED!). I suspect that these reads would probably get discarded by PEAR or fastq_filter anyway. Primer sequences can be trimmed by either supplying the primer sequences to the commandline or by passing the path to a file with the forward primer on the first line and the reverse primer on the second. 

NAPtrim cannot currently handle multiple primer pairs in a single run, unless they happen to have exactly the same lengths. To demultiplex based on primer, use NAPdemux supplying the primer as the index (or the index+primer if not already demultiplexed), then run NAPmerge with primer lengths of 0.

As part of primer trimming, any read pairs where one or both reads have a length of 0 will be removed. This is not optional

# Recent changes

* Split this function out from NAPmerge

# How to use NAPtrim

`$ NAPtrim -in <file_R1.fq> <file_R2.fq> [<file2_R1.fq> <file2_R2.fq>] -out <trim/> -forwardprimerl 8 -rprimerlength 10 [-threads <n> -verbose]`

`$ NAPtrim -in <file_R1.fq> <file_R2.fq> [<file2_R1.fq> <file2_R2.fq>] -out <trim/> -fprimersequence <ATCG> -rprimersequence <CTGA> [-stricttrim] [-threads <n> -verbose]`

`$ NAPtrim -in <file_R1.fq> <file_R2.fq> [<file2_R1.fq> <file2_R2.fq>] -out <trim/> -primersfile <file.txt> [-stricttrim] [-threads <n> -verbose]`

|Argument|Requirement|Description|
|---|---|---|
|`-input`|Required|A list of file pairs to trim|
|`-outpath`|Required|Path to a directory in which output files and the log will be written|
|`-forwardprimerl`|Required*|The number of bases to trim from the forward reads|
|`-reverseprimerl`|Required*|The number of bases to trim from the reverse reads|
|`-fprimersequence`|Required*|The sequence of the forward primer|
|`-rprimersequence`|Required*|The sequence of the revere primer|
|`-primersfile`|Required*|Path to a file with the forward primer on the first line and the reverse primer on the second|
|`-stricttrim`|Switch|If trimming primers based on sequences, whether or not to discard read pairs to which the primers do not match|
|`-threads`|Optional|The number of CPU threads to run on|
|`-verbose`|Switch|Prints progress reports to the terminal|
|`-help`|Switch|Prints the help and exits|

*Note: for trimming, one of the following is required:
1. `--forwardprimerl` and `--reverseprimerl`
2. `--Fprimersequence` and `--Rprimersequence`
3. `--Primersfile`

The option `--stricttrim` is only relevant to options 2 and 3.

# The log file

NAPmerge outputs a csv file called trim.log.csv containing statistics for each input file pair. The columns are as follows:
* readname: the name of the input file pair
* Input_reads: the number of read pairs in the input files
* Pairs_untrimmed_removed: the number of read pairs that were removed during primer trimming for not matching the primer sequence (only relevant if -stricttrim is on)

# How it works (external functions **bolded**)

Coming soon