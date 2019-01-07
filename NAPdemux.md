### Skip to:
[Introduction](#introduction)

[Structuring tables](#demultiplexing-and-conversion-tables)

[Usage](#how-to-use-napdemux)

[How it works](#how-it-works-external-functions-bolded)

Output details (to do)

# Introduction
NAPdemux demultiplexes many illumina sequencing paired-end read files in batch by acting as a wrapper for the excellent cutadapt program. This is designed to work as the second step in a dual-indexing pipeline, where the sequencing provider has already demultiplexed the original sequence output file and has provided up to 96x2 files identifiable by well number.

The primary input to the script is a set of pairs of fastq files. The files can be given in any order at the end of the command, and the script will automatically detect pairs based on file names. The names must contain _R1 or _R2 for forward and reverse reads, and note that anything after this will be lost, so it is suggested this part of the name is last before the file extension (standard for Illumina files).

The script also requires one or more tab or comma delimited tables that specify the tag sequence(s) used in multiplexing each well. If the sequences have returned from the sequencing provider without well numbers, a further table is required to convert the file names into well numbers to match with the demux tables described above. This must be comma or tab delimited, with the first column containing the name of the file up to but not including _R1 or _R2, and the second column giving well number.

Untagged reads, for example gDNA libraries, will usually be output as unidentified reads for the given input file. This file can be automatically renamed by including the sample in the the barcodes table with blank sequence fields.

The script can optionally perform further processing on reads after demultiplexing using the --pairs option. By default, output read files will be returned without any checking for mate pairs, so there are likely to be singleton reads and uneven files that will not be accepted by read mergers. The "strict" parameter checks file pairs for mate pairs and moves any singletons to a separate file, leaving matched pairs files suitable for read merging. The "scrounge" parameter does the same, but then searches the untagged sequences for the mate pairs of the singletons to try and find more mate pairs. Be warned that this may recover poor quality or even mismatched reads. Because of this, the scrounge parameter must be specified as either “scrounge-merge”, where paired scrounged reads are included with all other paired reads, or “scrounge-separate”, where paired scrounged reads will be output as a separate pair of files.

# Demultiplexing and conversion tables

### Demultiplexing table (always required)

The dumultiplexing table(s) must contain at least three columns: the sample names that will be used for output files, and the corresponding forward and reverse barcode sequences. If the sample name does not contain a well identifier, then a further column should specify this. The script assumes that the first column contains sample names, the second column the forward tag sequence and the third column the reverse tag sequence. Alternative layouts can be specified. Multiple tables (e.g. from different projects) can be read in, these will be read independently but the formatting must be consistent.

For example, you may have sequenced two amplicon libraries, each of which contained two different samples multiplexed together. Your demux table might look like this:

`Myproject_library1_A01_Sample1    CTACAG    GATATC`

`Myproject_library1_A01_Sample2    AACACC    CCACAA`

`Myproject_library2_A02_Sample3    CTACAG    GATATC`

`Myproject_library2_A02_Sample4    AACACC    CCACAA`

In this case, your sample name is column 1, forward tag column 2, reverse tag column 3. This is the default layout so you would not need to specify the columns option when running NAPdemux. However, if the tags were the other way around (second column reverse, third column forward, you would need to specify --columns 1,3,2 in the options

Your sample names can be in any format as long as they include the well number somewhere, this is not at the beginning or end, and is separated from other parts of the name by something that isn’t a letter or digit. The well number can be in single or double digit format. For example:

`myproject_A1_sample3`           OK

`C10_speciesgenus`              Fail, the well is at the beginning or end

`myproject_C10_speciesgenus`    OK

`tree4tray57B04_beetles`        Fail, the well is not separated by a non-letter or non-digit.

`tree4tray57_B04_beetles`       OK

Alternatively, the well could be completely separate, as in the following example:

`Sample1    A01    CTACAG    GATATC`

`Sample2    A01    AACACC    CCACAA`

`Sample3    A02    CTACAG    GATATC`

`Sample4    A02    AACACC    CCACAA`

Here, you would use `--columns 1,3,4,2` to show that the wells were separate and they are in column 2. 

If you wish to specify the name given to untagged reads in a certain well (for example if sequences without tags were included in demultiplexing) this can easily be done by including the sample in the demux table but leaving the tag columns for that sample blank.

### Conversion table (sometimes required) 

If your files come back without well numbers in the file names, you will *also* need a conversion table. For example, if your files look like this:

`PRO1569_S34_L002_R1.fastq`

`PRO1569_S34_L002_R2.fastq`

`PRO1569_S35_L002_R1.fastq`

`PRO1569_S35_L002_R2.fastq`

And your sequencing facility have let you know that S34 was well A1 and S35 A2, your conversion table would look like this:

`PRO1569_S34_L002        A1`

`PRO1569_S35_L002        A2`

Note that you only need one line per file pair.

# How to use NAPdemux
`$ NAPdemux --table <table> [--columns 1,2,4] --output <dir> [--wipe] [--pairs <option>] [-e <n>] [--table <table2>] [--convert <ctable> ] <for_a1.fq> <rev_a1.fq> <for_a2.fq> <rev_a2.fq>`

|Argument|Required|Description|
|---|---|---|
|`--table`|Required, can be repeated|The file path of a tab delimited table detailing barcode sequences and sample names, see above. Each table requires a separate `--table argument.|
|`--columns`|Default `1,2,3`|The column numbers, separated by commas, of the sample names, forward barcode sequence, reverse barcode sequence, and well ID, respectively. The numbers must be in this order, but the well ID is optional.|
|`--output`|Required|The path to a directory in which place output files. Directories will be created if they do not exist.|
|`--wipe`|Switch|Remove all files in the output directory if it already exists. Will not do anything if the output directory doesn't exist.This is important if you’re running the script repeatedly to get it working right, as the script repeatedly reads and writes to the same files and so bugs may occur if files are left over from a previous run.|
|`--errortolerance`|Default `1`|The maximum error rate for cutadapt to allow tag matching, see cutadapt documentation.|
|`--pairs`|Default `none`|The method to use to re-pair reads. Only "none", "strict", "scrounge-separate" or “scrounge-merge” are allowed.|
|`--convert`|Optional|File path of conversion table where file names don’t contain well numbers.|
|`--verbose`|Switch|Prints progress reports to the terminal|
|`--help`|Switch|Prints the help and exits|

For example, say you have a set of files that contain the well numbers. Your demultiplexing table is as our first example and saved as mydemux.txt. You have four files all ending in .fq, and you want to set the cutadapt error tolerance to 0.2. You want to scrounge all mate pairs you can, but have the scrounged ones separate. You want the terminal to report on progress and you want to save the output in the folder `~/demuxedfiles/`, which you haven’t created. You would run:

`$NAPdemux --table mydemux.txt --output demuxedfiles/ -e 0.2 --pairs scrounge-separate --verbose *.fq`

Note how we shortened `--errortolerance` to just `-e`. Any perl options can be shortened to the shortest unequivocal equivalent to save on typing, and the usual `--` used for long form options can be shortened to `-`. For this script, most options can be shortened to their first letter,. For example, however, `--columns` can never be shorter than `--col`, since `--co` could be either `--columns` or `--convert`.

# How it works (external functions **bolded**)


1. Input files are compared by file name to figure out the read pairs and well numbers
   1. If a conversion table is passed this is used
2. Tables are read in according to the columns given and concatenated together
3. The script iterates through each pair of files:
   1. Each line of the demux table for that pair of files is read and used to formulate the appropriate part of the **cutadapt** command
   2. The **cutadapt** commands are concatenated together and cutadapt is run twice, on each read file
   3. If scrounge is on, the untagged files are read in and deleted
   4. For each sample in the demux 
      1. The demultiplexed files are read in and deleted
      2. The read headers of each are checked to find shared names (i.e. pairs)
      3. Files that are paired are written out to two files
      4. If scrounge is not on remaining singletons are written out to two files
      5. If scrounge is on, the names of singletons are searched in the untagged file, any matches both are written out, any remaining singletons are written out to files.
   5. If scrounge is on, any remaining singletons are written out to files.
4. The log is written out.

Perl modules required: Getopt::Long, File::Basename, File::Path, Data::Dumper