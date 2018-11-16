### Skip to:

[Introduction](#introduction)

[Recent changes](#recent-changes)

[Usage](#how-to-use-napmerge)

[How it works](#how-it-works-external-functions-bolded)

Output details (to do)

# Introduction

This script wraps the basic paired-end amplicon processing programs to efficiently trim, merge and filter batches of amplicons, outputting fastas that include the sample name in the read headers for downstream processing (e.g. clustering).

Currently, the programs it wraps are as follows:
* cutadapt, for primer trimming and removal of 0-length sequences
* PEAR, for read merging
* usearch110 fastq_filter, for quality control
* ITSx (optional), for fungal read identification

See below for the parameters that are required as inputs to pass to these methods.

The primary input to the script is a set of pairs of fastq files. The files can be given in any order at the end of the command, and the script will automatically detect pairs based on file names. The names must contain _R1 or _R2 for forward and reverse reads, and note that anything after this will be lost, so it is suggested this part of the name is last before the file extension (standard for Illumina files).

## Primer trimming

Primer trimming can be performed by either specifying a number of bases to trim from the start of the forward and reverse reads (i.e. the forward and reverse primer lengths) or by specifying a primer sequence to search for and remove if matched. Trimming by number of bases is near-guaranteed to remove all primer sequences unless indices have been improperly removed, but runs the risk of over-trimming and losing target sequence. Trimming by primer sequence is guaranteed to retain all of the target sequence, but is liable to miss primers where reads are low-quality and have multiple insertions, ambiguities or deletions. For this reason it's recommended to discard any reads where one or both of the pair have not successfully had primers removed. I suspect that these reads would probably get discarded by PEAR or fastq_filter anyway. Primer sequences can be trimmed by either supplying the primer sequences to the commandline or by passing the path to a file with the forward primer on the first line and the reverse primer on the second. An example file for the 418bp CO1 region Ill_B_F -> Fol_degen_rev can be found in `db/primers/`.

NAPmerge cannot currently handle multiple primer pairs in a single run, unless they happen to have exactly the same lengths. To demultiplex based on primer, use NAPdemux supplying the primer as the index (or the index+primer if not already demultiplexed), then run NAPmerge with primer lengths of 0.

Note that primer trimming settings apply to the entire dataset and will be applied to all files before any parameter iteration.

As part of primer trimming, any read pairs where one or both reads have a length of 0 will be removed. This is not optional, as PEAR will fail if there are any missing sequences. 

## Run modes and iteration

The script has two modes of running. The default, `--mode run`, applies the parameters supplied to the arguments to every file pair supplied, writing a single fasta per file pair and a log table with one line per file pair. The reads in each fasta also contain the file/sample name, so they can be immediately piped into NAPfinal.
    
The alternative mode, `--mode eval`, iterates through all combinations of the parameter ranges supplied to the appropriate arguments. No fastas are output, but a log table with a line per iteration per file pair is written. Currently, the parameters that can be iterated over are:
* pearquality for PEAR
* eemax for USEARCH110 fastq_filter

Parameter ranges are specified in the form `<start>-<end>,<step>`, e.g. `0-6,2`, which would result in the range `0,2,4,6`. Note that where the step is not a factor of the range between the end value and the start value, the end value will not be included, instead the range will end at the highest step that is less than the end value. For example, `6-24,8` will evaluate to `6,14,22`. No checking is performed to ensure that all of the values given are meaningful for the function to which they are supplied, and strange results may arise.

## ITSx filtering

If a path to HMMs is supplied, ITSx filtering will take place after all other steps. By default, ITSx filters for the ITS2 region for all taxa, but these options can be changed. While ITSx can in theory separate multiple regions, currently this implementation in NAPmerge can only extract one at a time. Taxon specification is passed directly through to ITSx without being checked, and must follow the specifications in the [ITSx documentation](http://microbiology.se/publ/itsx_users_guide.pdf).

Note that ITSx is run at the end of read merging and conversion to fasta for each read pair. The ITSx parameters are not currently able to be iterated over, but it will be applied to every iteration. For large datasets and/or large parameter ranges, be aware that this may take a considerable amount of time.

## Notes

Note that the output directory supplied will have several temporary directories created within it to hold intermediate files. In large `--mode eval` runs these may get quite large, as the intermediate files are currently not deleted until the end of the script.

# Recent changes

* Fully implemented ITSx
* Removed fastx_trimmer and implemented cutadapt for more flexible primer trimming

# How to use NAPmerge

Default mode

`$ NAPmerge -o <dir> -forwardprimerl <n> -reverseprimerl <n> -pearquality <n> -eemax <n> [-itsx <path/to/HMMs> -taxon_itsx <str> -region_itsx <str>] [-v] [-t <n>] <inputfqs>`

`$ NAPmerge -o <dir> -Fprimersequence <ATCG> -Rprimersequence <AATCG> [-stricttrim] -pearquality <n> -eemax <n> [-itsx <path/to/HMMs> -taxon_itsx <str> -region_itsx <str>] [-v] [-t <n>] <inputfqs>`

`$ NAPmerge -o <dir> -primersfile </path/file> [-stricttrim] -pearquality <n> -eemax <n> [-itsx <path/to/HMMs> -taxon_itsx <str> -region_itsx <str>] [-v] [-t <n>] <inputfqs>`
    
Evaluation mode

`$ NAPmerge -o <dir> -forwardprimerl <n> -reverseprimerl <n> -pearquality <n-n,n> -eemax <n-n,n> --mode eval [-itsx <path/to/HMMs>] [-v] [-t <n>] <inputfqs>`

|Argument|Requirement|Description|
|---|---|---|
|`--forwardprimerl`|Required*|The number of bases to trim from the forward reads|
|`--reverseprimerl`|Required*|The number of bases to trim from the reverse reads|
|`--Fprimersequence`|Required*|The sequence of the forward primer|
|`--Rprimersequence`|Required*|The sequence of the revere primer|
|`--primersfile`|Required*|Path to a file with the forward primer on the first line and the reverse primer on the second|
|`--stricttrim`|Switch|If trimming primers based on sequences, whether or not to discard read pairs to which the primers do not match|
|`--output`|Required|The path to a directory in which place output files. Directories will be created if they do not exist.|
|`--pairquality`|Required, can be range|A value or range to pass to PEAR as the -q option|
|`--eemax`|Required, can be range|A value or range to pass to USEARCH70 fastq_filter as the fastq_maxee option|
|`--mode`|Default `run`|One of `run` or `eval`, see above|
|`--noconvert`|Switch|Whether to stop output after read merging or continue on to filtering|
|`--itsx`|Optional|If ITSx is required, the path to HMMs to pass to the function.|
|`--taxon_itsx`|Default `.`|One or several (comma-separated) ITSx taxon specifications, see the ITSx documentation|
|`--region_itsx`|Default `ITS2`| One (and only one) ITSx region specifications, see the ITSx documentation|
|`--threads`|Optional|The number of CPU threads to run on|
|`--verbose`|Switch|Prints progress reports to the terminal|
|`--help`|Switch|Prints the help and exits|

*Note: for trimming, one of the following is required:
1. `--forwardprimerl` and `--reverseprimerl`
2. `--Fprimersequence` and `--Rprimersequence`
3. `--Primersfile`

The option `--stricttrim` is only relevant to options 2 and 3.

# How it works (external functions **bolded**)

1. Parameters are read in, checked, defaults applied and any ranges are found. All unique combinations of parameter ranges are computed, to form n iterations
2. Input files are compared by file name to figure out the read pairs 
3. The script iterates through each read pair
    1. Sequences are trimmed by sending a command to fastx_trimmer
    2. Each unique combination of parameters is iterated through
       1. Read pairs are merged by sending a command to PEAR with the current iteration’s parameter
       2. The standard output from PEAR is parsed and statistics recorded
       3. Merged outputs are filtered using USEARCH110 fastq_filter with the current iteration’s parameter
       4. The standard output from fastq_filter is parsed and statistics recorded.
   3. If fungal filtering is requested, the filtered output is run in ITSx.
   4. If mode is run, headers of files are renamed with the file name and saved to the output folder
4. Temporary intermediate files are deleted and a log is written.

Perl modules required: Getopt::Long, File::Basename, File::Path, List::Util, Algorithm::Loops, Parallel::ForkManager
