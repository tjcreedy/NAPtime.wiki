# Introduction
This wiki provides the documentation for the NAPtime set of perl scripts. You might want to follow one of these links, or continue reading for some general information

[[NAPdemux|NAPdemux]]

[[NAPtrim|NAPtrim]]

[[NAPmerge|NAPmerge]]

[[NAPconvert|NAPconvert]]

[[NAPselect|NAPselect]]

[[NAPcluster|NAPcluster]]

[[Something not working?|Something's not working!]]

### Skip to:

[Background](#background)

[Accessing the NAPtime scripts](#accessing-the-scripts-on-the-nhm-servers)

[Which script should I use?](#pipelines)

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

`$ perl /dd/vls/NAPtime/NAPdemux <opts> <files>...`

However, if you want to save some time and typing, the three NAP* scripts have been set to executable. You can add the /dd/vls/ directory to your linux PATH, which is a list of directories that linux searches for the program you give on the command line. To do this, carry out the following two commands

`$ cd /dd/vls/NAPtime/`

`$ ./AddWDtoPATH`

`$ source ~/.bashrc`

This runs a simple bash script that adds the directory you are currently in to your PATH variable. It should work straight away, you can test this by returning to your home directory and running one of the scripts:

`$ cd ~`

`$ NAPdemux`

If this gives you an error about not having any files, then it’s worked and you’re successfully calling the script. If it gives you a “command not found” error, try restarting your session