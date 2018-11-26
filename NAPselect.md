### Skip to:
[Introduction](#introduction)

[Selection algorithm](#selection-algorithm)

[Usage](#how-to-use-napselect)

[How it works](#how-it-works-external-functions-boldedout-of-date)

Output details (to do)

# Introduction

This script filters a set of sequences for a single sample that originally comprised a single individual in order to select a putative sequence representing that individual (a barcode).

The primary input to the script is one or several fasta files, supplied as a list at the end of the command.

The main function the script undertakes is grouping sequences in order to facilitate either sequence selection for NGS barcoding samples. The default mode, `--mode stat`, takes a single fasta input file, groups the sequences and outputs various statistics on the commandline and to a csv logfile. A fasta of group sequences is also written. The statistics printed to the commandline can be controlled using the `--display` option, as follows:
* `--display groups`: prints a single histogram showing the distribution of group sizes (i.e. number of member sequences per group) across the fasta
* `--display size-1`: prints two histograms for the group with the most members (i.e. the number 1 size). The first shows the distribution of sequence lengths within the group, the second shows the distribution of representation of the bases of the longest sequence in the group.
* `--display maxlength-1`: prints the same two histograms as above, but for the group with the longest sequence (i.e. the number 1 length).

Note that in the size-n or maxlength-n options, the group displayed can be varied by replacing n with the appropriate rank for the statistic requested. For example, size-10 will display histograms for the group with the 10th highest number of member sequences.

The csv logfile output contains a line for each group specifying its size, maxlength, and details of the distribution of sequence lengths in the group. The output fasta contains the longest sequence for each group.
    
The two other modes focus on processing many input files. The first, `--mode batch`, applies the supplied parameters to every file given, outputting a fasta with the selected sequence for each file supplied, as well as a logfile. The alternative `--mode eval` iterates through all combinations of the parameter ranges supplied to the appropriate arguments. 

Parameters accepted are listed in the table below the usage section.

Parameter ranges are specified in the form `<start>-<end>,<step>`, e.g. `0-6,2`, which would result in the range `0,2,4,6`. Note that where the step is not a factor of the range between the end value and the start value, the end value will not be included, instead the range will end at the highest step that is less than the end value. For example, `6-24,8` will evaluate to `6,14,22`. No checking is performed to ensure that all of the values given are meaningful for the function to which they are supplied, and strange results may arise.
Where a parameter is not numeric, the range can be specified as a comma-separated list.

# Selection algorithm

The barcode selection function works under the assumption that the most frequent sequence (i.e largest group) is likely to be the barcode, but computes two statistics to validate this assumption: a bootstrap p-value and a BLAST score. Below is a flow diagram of the selection filtering process.

![Flow diagram of barcode selection](https://docs.google.com/drawings/d/e/2PACX-1vRH233x_fNXE7vA7flT8kzxg0LckCsEPwZYBKT9leTPfhAku6cJR3fnoJSlpC60kUswUymi49_6wp6R/pub?w=982&h=608)

## Bootstrapping

Given the size of the largest group (x), number of sequences (n),number of groups (k) in a sample, the script simulates the random placement of sequences into groups, then checks if any groups are larger than the observed largest group (i.e select from 1 to k n times with replacement, place into array g, is (maximum frequency of values in g) ≥ x). This is repeated many times, with the proportion of trials where one or more groups are as large or larger than the observed largest group giving the p-value. By default, the number of trials (--bootstraps) is 10000, and the maximum p-value for acceptance of the largest group is 0 - i.e. the largest group size was never seen in 10000 random trials. To be stricter, increase the number of bootstraps - however be aware that this may substantially increase the running time of the script.

To provide a straightforward cut-off to discard poor samples, a maximum threshold p-value is also set, by default 0.5, where a sample with this value will be discarded entirely. This filters out both samples that have very low sequence numbers, numbers of groups and/or very even group sizes.

## BLASTing

The sequence of the largest group is BLASTed against the genbank nt database, and the taxonomic information of the top hits is retrieved from NCBI. The lineage of each hit is then searched for a given taxon name, and the proportion of hits matching this taxon is computed as the blast score.

The default number of top hits processed is 100, which is probably the maximum that should be used - more than this will slow down the script and may cause errors in data retrieval from NCBI. Indeed, it may be that substantially fewer hits should be processed, as the greater the number, the less similar the hits will be to the query sequence. It is for this reason the default threshold is as low as 0.2 - i.e. 20% of hits are the target taxon. If the number of hits processed is decreased, the threshold should be increased.

The threshold should also be varied depending on the target taxon and the sequence locus, as the number of matching hits may vary depending on the coverage of the genbank database. In the future I may attempt to weight the blast score by the scores or identities of the hits, but attempts so far have resulted in outcomes very similar to simply using the proportion of hits. The default threshold assumes that the target taxon given is the lowest shared taxon of all input samples. If a higher level is given, the threshold should be raised. The purpose of this filter is predominantly to remove co-amplified internal contamination, i.e. from bacterial, viral or fungal sources, rather than filter out any cross-contamination from closely related samples. As such, a high taxonomic grade (e.g. Insecta) may be more appropriate to use, rather than the shared order (e.g. Coleoptera). Some experimentation with this value is recommended. Mode --stat can be used on a single sample to get all unique sequences in that sample, this may be useful to carry out some test BLASTs on all sequences in a sample to see what level of hits to expect. I can provide a standalone version of the BLAST script on request.

# How to use NAPselect

Barcode selection, view statistics for a single file

`$ NAPselect -out <dir> -blasttarget <Taxon> -mode stat [-d <opt>] [-t <n>] [-v] <input.fa>`

Barcode selection, batch

`$ NAPselect -out <dir> -blasttarget <Taxon> -mode batch --seqlength <n> --length_var <n> [-nest -mins <n> ] [ -bootstraps <n> -pvalue <n> -threshold_pvalue <n> -blasthits <n> -blastthreshold <n> -id <n>] [-t <n>] [-v] <input1.fa> <input2.fa> [<inputn.fa>]`

Barcode selection, parameter exploration

`$ NAPselect -out <dir> -mode eval -nest --seqlength <n> --length_var <n-n,n> [-mins <n> ] [ -bootstraps <n-n,n> -pvalue <n-n,n> -threshold_pvalue <n-n,n> -blasthits <n-n,n> blastthreshold <n-n,n> blasttarget <Taxon> -id <n-n,n>] [-t <n>] [-v] <input1.fa> <input2.fa> [<inputn.fa>]`

|Argument|Requirement|Description|
|---|---|---|
|`--output`|Required|The path to a directory in which to place output files. Directories will be created if they do not exist.|
|`--mode`|Optional, default `stat`|One of `stat`, `batch` or `eval`. See description.|
|`--display`|Optional, default `groups`|Only necessary for mode stat. The statistics to compute and display to the commandline, see description|
|`--threads`|Optional, default `1`|The number of CPU threads to run on. For mode stat, this will only be applied to running blast, for the other two modes, each iteration or file will be run on a separate thread as available|
|`--verbose`|Switch|Prints progress reports to the terminal|
|`--help`|Switch|Prints help and exits|
|`--seqlength`|Required|Expected length of sequences|
|`--length_var`|Required,can be range|Allowable percentage length variation around seqlength to be allowed in grouping|
|`--nest`|Switch|If nesting is used, sequences will be included in a group if they are identical subsets of other group members. If nesting is not used, sequences must be exactly identical over their entire length to be included in the same group.|
|`--minsize`|Default `2`, can be range|The minimum group size (number of sequences) for a group to be kept for further processing|
|`--bootstraps`|Default `10000`, can be range|The number of times to carry out random reshuffling of sequences into groups to find the probability of the largest group size occurring by chance|
|`--pvalue`|Default `0`, can be range|The maximum bootstrap p-value at which to accept a group as the barcode. Increase this value to be more lenient. It should not be greater than `--threshold_pvalue`, and should probably be less than 0.15|
|`--threshold_pvalue`|`Default 0.5`, can be range|The bootstrap p-value at which the entire sample should be discarded|
|`--blasttarget`|Required|A NCBI taxon name (capitalised as appropriate) to search for in the lineage of BLAST hits, see description.|
|`--blasthits`|Default `100`, can be range|The number of BLAST hits to check for the BLAST target.|
|`--blastthreshold`|Default `0.2`, can be range|The proportion of BLAST hits that must be the selected taxon for the group to be selected as the barcode.|
|`--identitypc`|Default `0.99`, can be range|The percent identity (0-1) at which to pool groups|
|`--blastpath`|Default varies by machine|A path to a blast database, if you wish to use a different one to that hardcoded in the script. Note that the database must have genbank GI numbers|

# How it works (external functions **bolded**)(OUT OF DATE)
1. Parameters are read and checked against required parameters for chosen mode, defaults applied, ranges expanded to find all unique combinations of parameters
2. For each file given, fasta is read in:
   1. Each unique set of parameters is iterated through
      1. All sequences in fasta longer than minimum length grouped into identical groups (if nesting is on, identical subsets of larger sequences will be included, each group’s sequence is the longest sequence in the group)
      2. Groups smaller than the minimum size are discarded
      3. The groups are filtered as in the above flow diagram
      4. If a sequence is selected, this is saved
      5. If stat mode is on, histograms are displayed, each group is output as a single sequence in a fasta, and a detailed log is written
   2. If mode is batch, the selected sequences are written out
3. A detailed log is written out.

Perl modules required: Getopt::Long, File::Basename, File::Path, List::Util, List::MoreUtils, Algorithm::Loops, POSIX, LWP::Simple, Parallel::ForkManager
