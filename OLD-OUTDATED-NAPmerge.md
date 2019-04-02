# THIS PAGE IS OUT OF DATE AND KEPT FOR REFERENCE ONLY.
Please instead see
* [[NAPtrim|NAPtrim]]
* [[NAPmerge|NAPmerge]]
* [[NAPconvert|NAPconvert]]

# ALL OF THE BELOW DOES NOT APPLY TO THE CURRENT VERSION OF NAPMERGE
### Skip to:

[Introduction](#introduction)

[Recent changes](#recent-changes)

[Usage](#how-to-use-napmerge)

[The log file](#the-log-file)

[How it works](#how-it-works-external-functions-bolded)

# Introduction

This script wraps the basic paired-end amplicon processing programs to efficiently trim, merge and filter batches of amplicons, outputting fastas that include the sample name in the read headers for downstream processing (e.g. clustering).

Currently, the programs it wraps are as follows:
* cutadapt, for primer trimming and removal of 0-length sequences
* PEAR, for read merging
* usearch110 fastq_filter, for quality control (optional)
* ITSx, for ITS read identification (optional)

See below for the parameters that are required as inputs to pass to these methods.

The primary input to the script is a set of pairs of fastq files. The files can be given in any order at the end of the command, and the script will automatically detect pairs based on file names. The names must contain _R1 or _R2 for forward and reverse reads, and note that anything after this will be lost, so it is suggested this part of the name is last before the file extension (standard for Illumina files).

## Primer trimming

Primer trimming can be performed by either specifying a number of bases to trim from the start of the forward and reverse reads (i.e. the forward and reverse primer lengths) or by specifying a primer sequence to search for and remove if matched. Trimming by number of bases is near-guaranteed to remove all primer sequences unless indices have been improperly removed, but runs the risk of over-trimming and losing target sequence. Trimming by primer sequence is guaranteed to retain all of the target sequence, but is liable to miss primers where reads are low-quality and have multiple insertions, ambiguities or deletions. For this reason it's recommended to discard any reads where one or both of the pair have not successfully had primers removed, using the -stricttrim option (RECOMMENDED!). I suspect that these reads would probably get discarded by PEAR or fastq_filter anyway. Primer sequences can be trimmed by either supplying the primer sequences to the commandline or by passing the path to a file with the forward primer on the first line and the reverse primer on the second. An example file for the 418bp CO1 region Ill_B_F -> Fol_degen_rev can be found in `db/primers/`.

NAPmerge cannot currently handle multiple primer pairs in a single run, unless they happen to have exactly the same lengths. To demultiplex based on primer, use NAPdemux supplying the primer as the index (or the index+primer if not already demultiplexed), then run NAPmerge with primer lengths of 0.

Note that primer trimming settings apply to the entire dataset and will be applied to all files before any parameter iteration.

As part of primer trimming, any read pairs where one or both reads have a length of 0 will be removed. This is not optional, as PEAR will fail if there are any missing sequences.

## Parameter iteration

The parameters supplied to some arguments can be ranges, and if these are given then NAPmerge will generate multiple iterations, each comprising a unique combination of parameter values. See the arguments table below to see what parameters can be iterated over.

Parameter ranges are specified in the form `<start>-<end>,<step>`, e.g. `0-6,2`, which would result in the range `0,2,4,6`. Note that where the step is not a factor of the range between the end value and the start value, the end value will not be included, instead the range will end at the highest step that is less than the end value. For example, `6-24,8` will evaluate to `6,14,22`. No checking is performed to ensure that all of the values given are meaningful for the function to which they are supplied, and strange results may arise.

## Quality filtering

It is possible to skip quality filtering and output the trimmed and merged fastq file(s) for each input, using the -noconvert option. This is not compatible with ITSx, as this requires fastas.

## ITSx filtering

Optionally, ITSx can be run on the merged and quality filtered files. For speed, ITSx is not run on each individual reads file, instead all output reads from all trimmed, merged and filtered fastas (including all iterations, if parameter ranges are used) are dereplicated and ITSx is run only on the unique sequences. The sequences output by ITSx are then used to filter the fastas.

ITSx requires several parameters, and understanding exactly what these parameters do is absolutely crucial as it is easy to get them confused. When run independently, ITSx can output a separate file for each complete part of the ITS region (ITS1, ITS2, etc), as well as a file containing any complete ITS regions, and optionally a file containing any partial ITS regions. 
* Within NAPmerge, you can select only one ITS region, using the -region_itsx option. The presence of this region, according to ITSx, within a sequence will determine if this sequence is retained.
* Using -output_itsx, you can specify what part and type of sequences matching your chosen region you want to keep:
** "full" keeps the full-length input sequence, with no base removal, for any read that has the target region
** "complete" keeps only the part of each input sequence that completely matches the target region
** "partial" keeps any part of each input sequence that partially or completely matches the target region.
* You must specify a path to HMMs using the -itsx option. What taxon's HMMs are used to filter your sequences is controlled by the -taxon_itsx option. Note this is not a taxonomy filter! This only specifies which set(s) of HMMs are used - the fewer HMMs used, the faster ITSx will be, but the less likely it is to find ITS regions from taxa not included in this list. I suggest you specify only the HMM for the taxon you're interested in - but remember, this does not mean the output sequences are only from that taxon.

Note that ITSx is run at the end of read merging and conversion to fasta for each read pair. The ITSx parameters are not currently able to be iterated over, but it will be applied to every iteration. 

The reads in each output fasta also contain the file/sample name, so they can be immediately piped into NAPselect or NAPcluster.

## Notes

Note that the output directory supplied will have several temporary directories created within it to hold intermediate files. These may get quite large, especially during parameter iterating and during ITSx filtering.

# Recent changes

* Completely re-implemented ITSx to work much faster and have more flexible output
* Removed the mode option as it's redundant

# How to use NAPmerge

`$ NAPmerge -output <dir> -forwardprimerl <n> -reverseprimerl <n> -pearquality <n> -eemax <n> [-itsx <path/to/HMMs> -taxon_itsx <str> -region_itsx <str> -output_itsx <str>] [-v] [-threads <n>] <inputfqs>`

`$ NAPmerge -output <dir> -fprimersequence <ATCG> -rprimersequence <AATCG> [-stricttrim] -pearquality <n> -eemax <n> [-itsx <path/to/HMMs> -taxon_itsx <str> -region_itsx <str> -output_itsx <str>] [-v] [-threads <n>] <inputfqs>`

`$ NAPmerge -output <dir> -primersfile </path/file> [-stricttrim] -pearquality <n> -eemax <n> [-itsx <path/to/HMMs> -taxon_itsx <str> -region_itsx <str> -output_itsx <str>] [-v] [-threads <n>] <inputfqs>`

With parameter iteration:
`$ NAPmerge -output <dir> -forwardprimerl <n> -reverseprimerl <n> -pearquality <n-n,n> -eemax <n-n,n> [-itsx <path/to/HMMs> -taxon_itsx <str> -region_itsx <str> -output_itsx <str>] [-v] [-threads <n>] <inputfqs>`

|Argument|Requirement|Description|
|---|---|---|
|`-forwardprimerl`|Required*|The number of bases to trim from the forward reads|
|`-reverseprimerl`|Required*|The number of bases to trim from the reverse reads|
|`-fprimersequence`|Required*|The sequence of the forward primer|
|`-rprimersequence`|Required*|The sequence of the revere primer|
|`-primersfile`|Required*|Path to a file with the forward primer on the first line and the reverse primer on the second|
|`-stricttrim`|Switch|If trimming primers based on sequences, whether or not to discard read pairs to which the primers do not match|
|`-outpath`|Required|The path to a directory in which place output files. Directories will be created if they do not exist.|
|`-pairquality`|Required, can be range|A value or range to pass to PEAR as the -q option|
|`-eemax`|Required, can be range|A value or range to pass to USEARCH70 fastq_filter as the fastq_maxee option|
|`-noconvert`|Switch|Whether to stop output after read merging or continue on to filtering|
|`-itsx`|Optional|If ITSx is required, the path to HMMs to pass to the function.|
|`-taxon_itsx`|Default `.`|One or several (comma-separated) ITSx taxon specifications, see the ITSx documentation|
|`-region_itsx`|Req'd for ITSx|One (and only one) ITSx region specifications, not including 'all' or 'none', see the ITSx documentation|
|`-output_itsx`|Req'd for ITSx|One of "full", "partial" or "complete", see above|
|`-threads`|Optional|The number of CPU threads to run on|
|`-verbose`|Switch|Prints progress reports to the terminal|
|`-help`|Switch|Prints the help and exits|

*Note: for trimming, one of the following is required:
1. `--forwardprimerl` and `--reverseprimerl`
2. `--Fprimersequence` and `--Rprimersequence`
3. `--Primersfile`

The option `--stricttrim` is only relevant to options 2 and 3.

# The log file

NAPmerge outputs a csv file called merge.log.csv containing statistics for each input file and iteration. The columns are as follows:
* readname: the name of the input file pair
* iteration: a number assigned to each unique combination of parameter values.
* Input_reads: the number of read pairs in the input files
* Pairs_untrimmed_removed: the number of read pairs that were removed during primer trimming for not matching the primer sequence (only relevant if -stricttrim is on)
* pearquality: the value for PEAR quality filtering for the given iteration
* pcA, pcC, pcG, pcT: the mean percentages of each base in the given read files, as measured by PEAR
* uncalled_bases: the number of uncalled bases across the entire file pair, as measured by PEAR
* PEAR_total_reads: the number of read pairs input to PEAR
* PEAR_merged_reads: the number of read pairs successfully merged by PEAR
* PEAR_discarded_reads: the number of read pairs discarded due to poor quality by PEAR
* PEAR_not_merged_reads: the number of read pairs that could not be merged by PEAR
* Max_expected_E-value: the eemax value for the given iteration
* Filter_total_reads: the number of reads input to fastx_filter (should equal PEAR_merged_reads)
* Filter_discarded: the number of reads that did not pass the quality filter
* Filter_converted: the number of reads converted to fasta
* ITSx_detected: the number of reads for which the given ITS region was found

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

Perl modules required: Getopt::Long, File::Basename, File::Path, File::Which, List::Util, Algorithm::Loops, Parallel::ForkManager
