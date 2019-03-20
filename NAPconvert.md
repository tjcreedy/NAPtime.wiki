### Skip to:

[Introduction](#introduction)

[Recent changes](#recent-changes)

[Usage](#how-to-use-napconvert)

[The log file](#the-log-file)

# Introduction

This script wraps USEARCH110 fastq_filter to efficiently convert multiple fastq files to fasta files. In addition, the headers of all fasta files are renamed with their file name, and all fastas are concatenated. 

The primary input to the script is one or more fastq files passed with the -input option. Each file is converted to fasta using USEARCH110 fastq_filter, with the maxee parameter passed through using the -eemax option. 

The script can iterate through multiple -eemax options in a single run by specifying a parameter range in the form `<start>-<end>/<step>`, e.g. `0-6/2`, which would result in the range `0,2,4,6`. Note that where the step is not a factor of the range between the end value and the start value, the end value will not be included, instead the range will end at the highest step that is less than the end value. For example, `6-24/8` will evaluate to `6,14,22`. No checking is performed to ensure that all of the values given are meaningful for the function to which they are supplied, and strange results may arise. Alternatively, a comma-separated list of values can be given, e.g. `1,5,10`

Converted and renamed fastas are output to the _renamed directory within the output directory specified by -outpath. A separate directory will be created for each value of eemax. A single, concatenated fasta file will be written to the output directory for each value of eemax.

# Recent changes

# How to use NAPconvert

`$ NAPconvert -input file.fq [file2.fq file3.fq] -output <dir> -eemax <n> [-threads <n>] [-verbose]`

`$ NAPmerge -input file.fq [file2.fq file3.fq] -output <dir> -eemax <n-n/n> [-threads <n>] [-v]`

|Argument|Requirement|Description|
|---|---|---|
|`-input`|Required|The path to one or more fastq files|
|`-outpath`|Required|The path to a directory in which to write outputs, will be created if needed|
|`-eemax`|Required, can be range|A single or range of values to pass to the -maxee parameter of fastq_filter|
|`-threads`|Optional|The number of CPU threads to run on|
|`-verbose`|Switch|Prints progress reports to the terminal|
|`-help`|Switch|Prints the help and exits|

# The log file

NAPconvert outputs a csv file called convert.log.csv containing statistics for each input file and iteration. The columns are as follows:
* readname: the name of the input file pair
* iteration: a number assigned to each unique combination of parameter values.
* Max_expected_E-value: the eemax value for the given iteration
* Filter_total_reads: the number of reads input to fastx_filter (should equal PEAR_merged_reads)
* Filter_discarded: the number of reads that did not pass the quality filter
* Filter_converted: the number of reads converted to fasta
