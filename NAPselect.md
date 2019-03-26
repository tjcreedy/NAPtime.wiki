### Skip to:
[Introduction](#introduction)

[Selection algorithm](#selection-algorithm)

[Usage](#how-to-use-napselect)

[How it works](#how-it-works-external-functions-boldedout-of-date)

Output details (to do)

# Introduction

This script filters a set of sequences for a single sample that originally comprised a single individual in order to select a putative sequence representing that individual (a barcode).

The primary input to the script is one or several fasta files, supplied as a list at the end of the command.

The main function the script undertakes is to select putative specimen sequences (barcodes) from high-throughput NGS barcoding samples. This can be performed for one or many files. NAPselect is able to accept as input one or more ranges for values for the various selection parameters involved. It will perform barcode selection for each file for each combination of parameter values given.

Parameters accepted are listed in the table below the usage section.

Parameter ranges are specified in the form `<start>-<end>/<step>`, e.g. `0-6/2`, which would result in the range `0,2,4,6`, or simply as a comma-separated list, e.g. `0,4,9`. Note that in the former case, where the step is not a factor of the range between the end value and the start value, the end value will not be included, instead the range will end at the highest step that is less than the end value. For example, `6-24/8` will evaluate to `6,14,22`. No checking is performed to ensure that all of the values given are meaningful for the function to which they are supplied, and strange results may arise.
Where a parameter is not numeric, the range can be specified as a comma-separated list.

Before selection, NAPselect dereplicates sequences and filters out any unique sequences that fall below a copy number specified by the `-minsize` parameter (default `2`). It can then optionally filter unique sequences by length, provided the user specifies one of the following:
1. Minimum length (`-minlength`) and/or Maximum length (`-maxlength`)
2. Percentage variation (`-pc_var`) or base pair variation (`-base_var`) or number of codons variation (`-codon_var`) around a specified length (`-seqlength`)
The user may further filter out any sequences that do not vary by complete codon lengths (3 bases) from the specified length using the flag `-var_by_codon`

For example, for `-seqlength` 418

|Specification|Allowed lengths|
|---|---|
|(none)|(any length)|
|`-minlength 417`|(any length equal to or greater than 417bp)|
|`-maxlength 420`|(any length equal to or less than 420)|
|`-minlength 416 -maxlength 420`|416 - 420bp inclusive|
|`-pc_var 1`|416bp - 422bp inclusive|
|`-base_var 5`|413bp - 423bp inclusive|
|`-codon_var 2`|412bp - 424bp inclusive|
|`-pc_var 2 -var_by_codon`|412bp, 414bp, 418bp, 421bp, 424bp|

You do not have to select any of these, but remember that if you don't, by **default NAPselect will not do any length filtering**.

# Selection algorithm

The barcode selection function works under the assumption that the most frequent sequence (i.e largest group) is likely to be the barcode, but computes two statistics to validate this assumption: a bootstrap p-value and a BLAST score. Below is a flow diagram of the selection filtering process.

![Flow diagram of barcode selection](https://docs.google.com/drawings/d/e/2PACX-1vRH233x_fNXE7vA7flT8kzxg0LckCsEPwZYBKT9leTPfhAku6cJR3fnoJSlpC60kUswUymi49_6wp6R/pub?w=982&h=608)

## Bootstrapping

Given the size of the largest group (x), number of sequences (n),number of groups (k) in a sample, the script simulates the random placement of sequences into groups, then checks if any groups are larger than the observed largest group (i.e select from 1 to k n times with replacement, place into array g, is (maximum frequency of values in g) ≥ x). This is repeated many times, with the proportion of trials where one or more groups are as large or larger than the observed largest group giving the p-value. By default, the number of trials (--bootstraps) is 10000, and the maximum p-value for acceptance of the largest group is 0 - i.e. the largest group size was never seen in 10000 random trials. To be stricter, increase the number of bootstraps - however be aware that this may substantially increase the running time of the script.

To provide a straightforward cut-off to discard poor samples, a maximum threshold p-value is also set, by default 0.5, where a sample with this value will be discarded entirely. This filters out both samples that have very low sequence numbers, numbers of groups and/or very even group sizes.

## BLASTing

There are two options for BLASTing the putative barcode sequence. This option cannot be iterated over, a single run of NAPselect can either BLAST sequences against the GenBank nt database to assess taxonomy, or filter based on hits in a BLAST against a custom database.

### Taxonomy check
To specify that you wish to filter by putative taxonomy, you must specify a `-blasttarget` value. It is recommended you do not specify a `-blastid` value, this will be set to the default of 0.

In this step, the sequence of the largest group is BLASTed against the genbank nt database, and the taxonomic information of the top hits is retrieved from NCBI. The lineage of each hit is then searched for a given taxon name, and the proportion of hits matching this taxon is computed as the blast score.

The default number of top hits processed is 100, which is probably the maximum that should be used - more than this will slow down the script and may cause errors in data retrieval from NCBI. Indeed, it may be that substantially fewer hits should be processed, as the greater the number, the less similar the hits will be to the query sequence. It is for this reason the default threshold is as low as 0.2 - i.e. 20% of hits are the target taxon. If the number of hits processed is decreased, the threshold should be increased.

The threshold should also be varied depending on the target taxon and the sequence locus, as the number of matching hits may vary depending on the coverage of the genbank database. In the future I may attempt to weight the blast score by the scores or identities of the hits, but attempts so far have resulted in outcomes very similar to simply using the proportion of hits. The default threshold assumes that the target taxon given is the lowest shared taxon of all input samples. If a higher level is given, the threshold should be raised. The purpose of this filter is predominantly to remove co-amplified internal contamination, i.e. from bacterial, viral or fungal sources, rather than filter out any cross-contamination from closely related samples. As such, a high taxonomic grade (e.g. Insecta) may be more appropriate to use, rather than the shared order (e.g. Coleoptera). Some experimentation with this value is recommended.

For this step, if not using the script on an NHM server, the user must give the path to a local copy of the GenBank nt database to the `-blastpath` option.

### Database check
Alternatively, putative sequences can be BLASTed against a custom blast database supplied by the user to the `-blastpath` option. In this case, this step is successful if the BLAST finds any hits in the database, and this can be controlled using the `-blastid` parameter, which will pass its value to the `-perc_identity` parameter in blast. The default value of `-blastid` in this case is 97.

# How to use NAPselect

Basic use with taxonomy filtering

`NAPselect -outpath <directory> -blasttarget <Taxon> -seqlength <n> <file.fa>`

Basic use filtering by blast database

`NAPselect -outpath <directory> -blastpath <blastdb> -seqlength <n> <file.fa>`

Iterating over parameters

`NAPselect -outpath <directory> -blasttarget <Taxon> -seqlength <n> -minlength <a>-<b>/<x> <file.fa>`

Running with verbosity, codon varying and multithreading

`NAPselect -outpath <directory> -blasttarget <Taxon> -seqlength <n> -base_var <v> -var_by_codon -verbose -threads 10 <file.fa>`


|Argument|Requirement|Description|
|---|---|---|
|`-output`|Required|The path to a directory in which to place output files. Directories will be created if they do not exist.|
|`-threads`|Optional, default `1`|The number of CPU threads to run on. For mode stat, this will only be applied to running blast, for the other two modes, each iteration or file will be run on a separate thread as available|
|`-verbose`|Switch|Prints progress reports to the terminal|
|`-help`|Switch|Prints help and exits|
|`-seqlength`|Required|Expected length of sequences|
|`-minlength`|Optional,can be range|Minimum length of sequence to pass to selection| 
|`-maxlength`|Optional,can be range|Maximum length of sequence to pass to selection|
|`-pc_var`|Optional,can be range|Percentage variation around -seqlength to pass to selection|
|`-base_var`|Optional,can be range|Number of bases of variation around -seqlength to pass to selection|
|`-codon_var`|Optional,can be range|Number of codons of variation around -seqlength to pass to selection|
|`-var_by_codon`|Flag,can be range|Whether to only allow sequences a multiple of 3 bases different from -seqlength to pass. Default: off|
|`-minsize`|Default `2`, can be range|The minimum group size (number of sequences) for a group to be kept for further processing|
|`-bootstraps`|Default `10000`, can be range|The number of times to carry out random reshuffling of sequences into groups to find the probability of the largest group size occurring by chance|
|`-pvalue`|Default `0`, can be range|The maximum bootstrap p-value at which to accept a group as the barcode. Increase this value to be more lenient. It should not be greater than `--threshold_pvalue`, and should probably be less than 0.15|
|`-threshold_pvalue`|`Default 0.5`, can be range|The bootstrap p-value at which the entire sample should be discarded|
|`-blasttarget`|Required|A NCBI taxon name (capitalised as appropriate) to search for in the lineage of BLAST hits, see description.|
|`-blasthits`|Default `100`, can be range|The number of BLAST hits to check for the BLAST target.|
|`-blastthreshold`|Default `0.2`, can be range|The proportion of BLAST hits that must be the selected taxon for the group to be selected as the barcode.|
|`-blastid`|Default see text, can be range| The percent identity of BLAST hits to retain|
|`-blastpath`|Default varies by machine|A path to a blast database if you wish to filter by database or if you wish to use a different one to that hardcoded in the script. Note that the database must have genbank GI numbers if used for taxonomy filtering|
|`-identitypc`|Default `0.99`, can be range|The percent identity (0-1) at which to pool groups|

Perl modules required: Getopt::Long, File::Basename, File::Path, File::Which, List::Util, List::MoreUtils, Algorithm::Loops, POSIX, LWP::Simple, LWP::Protocols::https, Parallel::ForkManager
