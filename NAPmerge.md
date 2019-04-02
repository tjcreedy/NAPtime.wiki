### Skip to:

[Introduction](#introduction)

[Recent changes](#recent-changes)

[Usage](#how-to-use-naptrim)

[The log file](#the-log-file)

[How it works](#how-it-works-external-functions-bolded)

# Introduction

This script wraps the excellent [PEAR](https://cme.h-its.org/exelixis/web/software/pear/doc.html) to merge overlapping read pairs from a pair or set of paired files. 

See below for the parameters that are required as inputs to pass to this tool.

The primary input to the script is a set of pairs of fastq files. The files can be given in any order to the `-input` option, and the script will automatically detect pairs based on file names. The names must contain _R1 or _R2 for forward and reverse reads, and note that anything after this will be lost, so it is suggested this part of the name is last before the file extension (standard for Illumina files).

Note that each pair of files must contain exactly the same number of sequences, with the same sets of read headers - i.e. all mates must be properly paired. If you are using the output from [[NAPtrim|NAPtrim]] this should be the case.

NAPmerge only implements one of PEAR's many quality-control options, `-q`, implemented as `-pearquality`, which determins the threshold for trimming low quality parts of reads before merging (see more [here](https://cme.h-its.org/exelixis/web/software/pear/doc.html#cl-optional-threshold)). More options are on the horizon, if you want anything specific implemented sooner let me know.

## Parameter iteration

The parameters supplied to some arguments (i.e. `-pearquality`) can be ranges, and if these are given then NAPmerge will generate multiple iterations, each comprising a unique combination of parameter values. See the arguments table below to see what parameters can be iterated over.

Parameter ranges are specified in the form `<start>-<end>/<step>`, e.g. `0-6/2`, which would result in the range `0,2,4,6`. Note that where the step is not a factor of the range between the end value and the start value, the end value will not be included, instead the range will end at the highest step that is less than the end value. For example, `6-24/8` will evaluate to `6,14,22`. No checking is performed to ensure that all of the values given are meaningful for the function to which they are supplied, and strange results may arise.

# Recent changes

* Split this function out from NAPmerge

# How to use NAPtrim

`$ NAPmerge -in <file_R1.fq> <file_R2.fq> [<file2_R1.fq> <file2_R2.fq>] -out <merge/> -pearquality <n> [-threads <n> -verbose]`

`$ NAPtrim -in <file_R1.fq> <file_R2.fq> [<file2_R1.fq> <file2_R2.fq>] -out <trim/> -pearquality <n-n/n> [-threads <n> -verbose]`

|Argument|Requirement|Description|
|---|---|---|
|`-input`|Required|A list of file pairs to merge|
|`-outpath`|Required|Path to a directory in which output files and the log will be written|
|`-pearquality`|Default 0|[PEAR's `-q`](https://cme.h-its.org/exelixis/web/software/pear/doc.html#cl-optional-threshold); quality score threshold for trimming the low quality part of a read|
|`-threads`|Optional|The number of CPU threads to run on|
|`-verbose`|Switch|Prints progress reports to the terminal|
|`-help`|Switch|Prints the help and exits|

# The log file

NAPmerge outputs a csv file called merge.log.csv containing statistics for each input file pair. The columns are as follows:
* readname: the name of the input file pair
* iteration: the iteration number, each iteration being a unique set of values of the input parameter range(s)
* pearquality: the value of `-pearquality` for the given iteration
* pcA, pcC, pcG, pcT: the percentage of each base, on average, in the input file pair
* uncalled_bases: the total number of uncalled bases over all sequences in the input file pair
* PEAR_input_reads: the number of read pairs in the input file pair
* PEAR_merged_reads: the number of read pairs successfully merged; the number of output reads for this file pair/samples
* PEAR_discarded_reads: the number of read pairs discarded due to failing pre-merging quality thresholds
* PEAR_not_merged_reads: the number of read pairs unable to be merged

# How it works (external functions **bolded**)

Coming soon