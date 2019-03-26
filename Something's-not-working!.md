These scripts are still in development and problems are not at all unlikely. You might think that something has not worked right if any of the following happens. See the headings below for more information

* Any sort of Error or Warning message appears
* The script seems to hang or stop without any sort of message (if `-verbose` is on)
* The output log or statistics files seem to be weirdly-formatted
* The output data is not how you expect it to be

It is important to note that the scripts still aren't perfect and I do not guarantee that they don't make a mistake. It is your responsibility to independently check that the data you get matches up with your expectations.

You are free to get in touch if something seems not to be working and we can figure it out, but I'll be grateful if you've gone through at least some of the troubleshooting steps below. The best way to let me know that there's an issue is fill in [this form](https://forms.gle/wHFPgWQNohK8nXsw8). 
If you contact me, I will expect the following information:

* The exact command you ran
* The location/data you ran it on and/or an example of the data you're running it on
* Any log or statistics files that have been output (not sequence data)
* A copy of all messages printed to the terminal during the run, including the error messages. If you did not get any messages, run again using `-verbose`. If you can't or don't want to copy-and-paste, run again with `2>&1 | tee <file.txt>` at the end of the command, replacing `<file.txt>` with any name. Anything printed to the terminal will also be saved to that file.

If I don't think you've sent me sufficient information, I reserve the right to reply solely with a link to this page.

# Error or Warning messages

The scripts are written to catch many types of issues with your data. If you receive a `Warning:` message, something might be wrong, but generally the script will keep going. It is up to you to decide if the warning is relevant, although I'm happy to provide advice.

If you receive an `Error:` message, generally this is fatal issue and the script will halt. If you can't figure it out from the text of the message, let me know.

If you receive any other messages that don't quite seem like either of the above two, they could come from two sources:

## Perl errors
These will usually be longer and more technical than the above problems. If the error refers to a line number, it is almost certainly a perl error. They may often mention that something is uninitialised. If you see anything like this, even if the script seems to output OK, please let me know. It's generally the script meeting some data that I didn't properly predict for.

## External program call errors
These happen when an external program called by one of the NAP scripts doesn't like the command it's been sent. These will often be longer errors and mention a different program apart from Perl or one of the NAPtime scripts. Always let me know if you see something like this. Again, the scripts generally aren't able to cope with this but might run anyway, producing nonsense data.

## Script hanging or stopping without any messages
If a NAPtime script hangs or stops seemingly randomly, without outputting data or log files, first double check that you didn't accidentally press Ctrl+C, and then check that
* You are running the script with `-verbose` or just `-v` so that you see all messages
* The hard drive(s) containing your input and output files is not full (use the command `df -h`)
* The home directory hard drive isn't full
* There is available working memory (check `htop`)

If none of these is the issue, feel free to get in touch 

## Strangely-formatted log files and/or output data issues
Get in touch, making sure to send me the log files. If data seems wrong, please send me a reasonably-sized example of your output data. You can take the first 100 lines of a file by using the command `head -100 file > newfile`