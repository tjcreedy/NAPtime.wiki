### Skip to:

[Introduction](#Introduction)

[Usage](#How-to-use-NAPmerge)

[How it works](#How-it-works-(external-functions-**bolded**))

Output details (to do)

# Introduction

This script wraps the basic paired-end amplicon processing programs to efficiently trim, merge and filter batches of amplicons, outputting fastas that include the sample name in the read headers for downstream processing (e.g. clustering).

Currently, the programs it wraps are as follows:
* fastx_trimmer, for primer trimming
* PEAR, for read merging
* usearch70 fastq_filter, for quality control
* ITSx (optional), for fungal read identification
See below for the parameters that are required as inputs to pass to these methods.

The primary input to the script is a set of pairs of fastq files. The files can be given in any order at the end of the command, and the script will automatically detect pairs based on file names. The names must contain _R1 or _R2 for forward and reverse reads, and note that anything after this will be lost, so it is suggested this part of the name is last before the file extension (standard for Illumina files).
  
The script has two modes of running. The default, `--mode run`, applies the parameters supplied to the arguments to every file pair supplied, writing a single fasta per file pair and a log table with one line per file pair. The reads in each fasta also contain the file/sample name, so they can be immediately piped into NAPfinal.
    
The alternative mode, `--mode eval`, iterates through all combinations of the parameter ranges supplied to the appropriate arguments. No fastas are output, but a log table with a line per iteration per file pair is written. Currently, the parameters that can be iterated over are:
* pearquality for PEAR
* eemax for USEARCH70 fastq_filter

Parameter ranges are specified in the form `<start>-<end>,<step>`, e.g. `0-6,2`, which would result in the range `0,2,4,6`. Note that where the step is not a factor of the range between the end value and the start value, the end value will not be included, instead the range will end at the highest step that is less than the end value. For example, `6-24,8` will evaluate to `6,14,22`. No checking is performed to ensure that all of the values given are meaningful for the function to which they are supplied, and strange results may arise.
    
Note that the output directory supplied will have several temporary directories created within it to hold intermediate files. In large `--mode eval` runs these may get quite large, as the intermediate files are currently not deleted until the end of the script.

# How to use NAPmerge

Default mode

`$ NAPmerge -o <dir> -f <n> -r <n> -p <n> -e <n> [-itsx <path/to/HMMs>] [-v] [-t <n>] <inputfqs>`
    
Evaluation mode

`$ NAPmerge -o <dir> -f <n> -r <n> -p <n-n,n> -e <n-n,n> --mode eval [-itsx <path/to/HMMs>] [-v] [-t <n>] <inputfqs>`

|Argument|Requirement|Description|
|---|---|---|
|`--forwardprimerl`|Required|The number of bases to trim from the forward reads|
|`--reverseprimerl`|Required|The number of bases to trim from the reverse reads|
|`--output`|Required|The path to a directory in which place output files. Directories will be created if they do not exist.|
|`--pairquality`|Required, can be range|A value or range to pass to PEAR as the -q option|
|`--eemax`|Required, can be range|A value or range to pass to USEARCH70 fastq_filter as the fastq_maxee option|
|`--mode`|Default `run`|One of `run` or `eval`, see above.|
|`--itsx`|Optional|If ITSx is required, the path to HMMs to pass to the function.|
|`--threads`|Optional|The number of CPU threads to run on.|
|`--verbose`|Switch|Prints progress reports to the terminal|
|`--help`|Switch|Prints the help and exits|

# How it works (external functions **bolded**)

1. Parameters are read in, checked, defaults applied and any ranges are found. All unique combinations of parameter ranges are computed, to form n iterations
2. Input files are compared by file name to figure out the read pairs 
3. The script iterates through each read pair
    1. Sequences are trimmed by sending a command to fastx_trimmer
    2. Each unique combination of parameters is iterated through
       1. Read pairs are merged by sending a command to PEAR with the current iteration’s parameter
       2. The standard output from PEAR is parsed and statistics recorded
       3. Merged outputs are filtered using USEARCH fastq_filter with the current iteration’s parameter
       4. The standard output from fastq_filter is parsed and statistics recorded.
   3. If fungal filtering is requested, the filtered output is run in ITSx.
   4. If mode is run, headers of files are renamed with the file name and saved to the output folder
4. Temporary intermediate files are deleted and a log is written.

Perl modules required: Getopt::Long, File::Basename, File::Path, List::Util, Algorithm::Loops, Parallel::ForkManager
