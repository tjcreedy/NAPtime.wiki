# Introduction
This wiki provides the documentation for the NAPtime set of perl scripts. You might want to follow one of these links, or continue reading for some general information

[[NAPdemux|NAPdemux]]

[[NAPmerge|NAPmerge]]

[[NAPselect|NAPselect]]

[[NAPcluster|NAPcluster]]

[[Something not working?|Something's not working!]]

### Skip to:

[Background](#Background)

[Accessing the NAPtime scripts](#Accessing-the-scripts-on-the-NHM-servers)

[Which script should I use?](#Pipelines)

# Background
The NGS Amplicon Pipeline (NAP) is a set of four perl scripts that aim to be all you need to go from raw NGS bulk amplicon sequencing data to clean sequences for genetic, phylogenetic or ecological analysis. It works for both NGS barcoding and metabarcoding. The three fundamental aims of this pipeline are as follows:
* Time saving: no more running program after program, or running a program over and over again for different files
* Detailed reporting: provides you with plenty of information about your data and how programs have worked
* Parameter exploration: find out the effect of varying parameters on the outcome of your data processing, with a level of detail that would be impossible without automation.

Rather than reinventing the wheel, the scripts generally work by wrapping various existing bioinformatics programs for certain tasks, although all of the scripts involve varying amounts of further custom processing of files.

While the pipeline saves time and facilitates excellent statistic collection, it comes with two main downsides:
* Loss of flexibility: while there are lots of options in the scripts, generally these simply modify a process. Currently the actual programs used for different bioinformatics tasks are fixed, and you can’t simply swap in a different program, for example a different method of primer trimming (that said, you can always ask me nicely to write an alternative program in, or learn perl and do it yourself!)
* Methodological disconnect: a lazy user might simply run these scripts without taking the time to understand what they are doing. This is strongly discouraged, and the purpose of this documentation is to provide no excuse for not knowing the internal workings of the pipeline

This documentation assumes a working knowledge of the linux command line, and some prior understanding of DNA sequencing and bioinformatics. Nonetheless, it aims to try to explain things more than the average documentation, under the assumption that you may be relatively new to using these tools.

# Accessing the scripts on the NHM servers

The four NAP scripts can be found in the directory /dd/vls/ (Volger Lab Scripts) on all three of the NHM servers. This is a repository of the scripts I have written for the lab. Currently only I have write permissions in this folder but if you have a script you want to add let me know. The default way of accessing a custom script like this would be to type on the commandline:

`$ perl /dd/vls/NAPdemux <opts> <files>...`

However, if you want to save some time and typing, the three NAP* scripts have been set to executable. You can add the /dd/vls/ directory to your linux PATH, which is a list of directories that linux searches for the program you give on the command line. To do this, carry out the following two commands

`$ cd /dd/vls/`

`$ ./AddWDtoPATH`

`$ source ~/.bashrc`

This runs a simple bash script that adds the directory you are currently in to your PATH variable. It should work straight away, you can test this by returning to your home directory and running one of the scripts:

`$ cd ~`

`$ NAPdemux`

If this gives you an error about not having any files, then it’s worked and you’re successfully calling the script. If it gives you a “command not found” error, try restarting your session

# Pipelines

Each of the four scripts is for a specific purpose. If you're unsure which scripts to use, or in which order, follow these steps:

1. Are your sequence files direct from the sequencing facility?
   * **Yes** Go to 3.
   * **No** Go to 2.
   * **Not sure** Ask whoever gave you the files and come back.
2. Have the files been demultiplexed by someone else?
   * **Yes** Go to 5. 
   * **No** Go to 3.
   * **Not sure** Ask whoever gave you the files and come back.
3. Were the samples amplified using indexed primers, and/or was anyone else also sequencing amplicons on the run?
   * **Yes** Go to 4.
   * **No** Go to 5.
   * **Not sure** Ask whoever gave you the files/primers and come back.
4. Do the sequence files have well numbers in the file names?
   * **Yes** You need to use [NAPdemux], then go to 5.
   * **No** You need to use [NAPdemux] with a conversion table, then go to 5.
   * **Not sure** Wells start with a letter A-H and are followed by a number 1-12 or 01-12, e.g. A4, B07, H11
5. You now have sequencing reads for samples alone. You should trim primers, merge read pairs, and filter using [NAPmerge], then go to 6.
6. Did your original samples contain one individual for which you need to recover a single ('barcode') sequence?
   * **Yes** You need to use [NAPselect] if you haven't already, then go to 7.
   * **No** Go to 7.
   * **Not sure** You should probably know what your project aims are. Go do some reading and come back.
7. Did your original samples contain mixtures of multiple individuals, for which you want to recover OTUs? OR do you want to recover secondary OTUs from single individuals?
   * **Yes** You need to use [NAPcluster].
   * **No** Well, I'm not sure I can help. If you're certain what your aims are but the scripts don't seem to help, feel free to get in touch to see if I can help
   * **Not sure** You should probably know what your project aims are. Go do some reading and come back.