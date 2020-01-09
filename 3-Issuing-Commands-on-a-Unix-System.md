There's a standard format for sending an instruction to Unix. In this book, we'll refer to commands and to the command line. Each of Unix's many native commands has a tangible existence as anexecutable program, and to issue the command is to tell Unix to execute that program. In this section and those that follow, we move fairly quickly through concepts and commands. While we can give you a brief overview of the Unix features we find most useful, this book isn't designed t oreplace a comprehensive Unix reference book. If you're new to Unix, we strongly recommend that you review the basics of Unix with the help of books such as Inix Power Tools (a copy is available in Dr. Ray's office. Even better, you can almost always find help using Google as well as stackoverflow.com and similar sites.

### Unix Information Commands

Unix has its own built-in reference manual, which is quite comprehensive and informative, and which will give you the correct information about the commands and options available on the particular system you're using.

The _man _command is one of the most useful Unix commands; it allows you to view Unix manual pages. While some Unix systems have implemented a web browser-like interface to the Unix manpages, you can't always count on this option being available. The _man _command is available on all types of Unix systems.

Usage: `man name`

where _name _can be a Unix command, such as _grep_, or a system file, such as the password file _/etc/passwd_.

If you're not sure of the command you're looking for, you can sometimes find the right information using man's slightly smarter cousin, _apropos_. The apropos command locates commands by keyword lookup.

Usage: `apropos name`

For instance, if you're concerned about disk usage on your system, you can enter apropos usage. The output of this command on our PC running Red Hat Linux is:

`du (1) - summarize disk usage`
`getrlimit, getrusage, setrlimit (2) - get/set resource limits and usage`
`quota (1) - display disk usage and limits`
`quotacheck (8) - scan a file system for disk usages`

_apropos _doesn't always produce such brief and informative output. Entering a smart combination of keywords is (as always with such searches) the key to getting the output you want. If you want a predictable listing of Unix commands, it's probably best to pick up a comprehensive Unix book or use your colleagues on the interwebs.

### Standard Input and Output

By default, many Unix commands read from standard input and send their output to standard output. Standard input and output are file descriptors associated with your terminal. A program reading from standard input will simply hang out and wait for you to type something on your keyboard and press the Enter key. A program writing to standard output spews its output to your terminal, sometimes far faster than you can read it.

Some Unix commands read a hyphen (-) surrounded by whitespace on either side as "data from standard input." This construct can then be used in place of a filename in the command line. Absence of an output filename is sufficient to cause the program to write to standard output.

### Redirection of Command Input and Output

The standard input and output descriptors are useful because you can redirect both standard input and output, associating them with filenames, with no effects on the functioning of the program. Here are the most common redirection constructs used by the C shell:
_<_ This redirector preceding a filename associates that filename with standard input, i.e., the contents of the file are presented to the program as if they are standard input. 

_>_ This redirector associates a filename with standard output, so that the filename is created on execution of the command, or whatever is in an existing file of that name is overwritten by the output of the command.

_>>_ This redirector associates a filename with standard output. It differs from> in that the output of the command is appended to the end of the existing file.

The cat command reads the contents of a file and writes them to standard output. If you want to use the cat command to combine the contents of three files into one new file, you can use a redirector like this:

`cat file1 file2 file3 > file4`

This construct with cat would be useful if, for example, you'd just downloaded a bunch of individual sequence files from the NCBI web site and want to collect them into one large file that can be read by another program. (This is an example of something that seems like it should be simple, but is actually time-consuming and annoying to do with a standard PC word-processing program. Unix provides a neat solution that doesn't even require you to open any files).

You can also use redirectors to direct the contents of a file into a program at run-time, as standard input (useful if you are running a program that prompts you for input from the keyboard) or to capture output from a program that is normally written to standard output:

`program < inputfile`

`program> outputfile`

### Operators

Operators are similar to redirectors in that they are ways of directing standard input and output. However, they direct input and output to and from other commands rather than to filenames. 

The most commonly used operator is the pipe (|). The pipe directs standard output of one command into standard input for the next command. This allows you to chain together several different filtering commands or programs without creating input or output files each time.

You can use the cat command to direct the contents of a file into a program that reads information from standard input:

`cat inputfile | program`

This command construct does the same thing as the example we showed earlier (_program < inputfile_). Both cause the output of the _cat _command to act as input for _program_. If you want to do a lot of runs of the same program using slightly different input, you can create multiple input files and then write a script that cat s each of those input files in turn and pipes their contents to _program_.

Pipes can carry out a complete set of file-processing options without writing to disk. For instance, imagine that you have a datafile consisting of multiple tables concatenated together. The first table in the file takes up the first 67 lines, the second table takes up the next 100 lines, and the rest of the file is taken up by a third table. You want the information that's contained in the second column of the middle table, which stretches from characters 30 -39 in the row. Using filters and pipes, you can construct the following command to crop out the data you need:

`head -167 proteinl.pka | tail -100 | cut -c30-39 > proteinl.pka. data`

In this example, _head _sends the top 167 lines of a specified file or files (in this case _protein1.pka_) to standard output; _tail _takes the last 100 lines of the output of _head_; and _cut _takes the correct column of characters out of the results of _head _and _tail _and then stores it in _protein1.pka.data_.

### Wildcard Characters
A useful construct Unix shells recognize is the presence of wildcard characters in filenames. The shell locates matches for any wildcards before passing filenames on to the program. The two most commonly used wildcards are the asterisk(*) and the question mark(?).* means "any sequence of zero or more characters, except for the/ character." ? means "any single character." Thus, "every file in this directory" can be denoted by a lone *, which is a useful shortcut.

The shell recognizes other wildcards as well. The construct [cset ] refers to any characters in the specified set. If you want to move all files beginning with letters _a _through _m _to a new directory, you can structure the command as _mv [a-m}' ../newdir_. If you want to move all files beginning with a number to a new directory, enter _mv [0-9]* ../newdir_.

### Viewing and Editing Files
You're probably accustomed to the idea of using a program to open a file. If your first introduction to computers has been sometime in the last 15 years, you're probably used to simply clicking on a file icon, which is automatically recognized by the right piece of software, which opens the file. 

In Unix, commands are designed to operate on files that are sensibly readable and printable as text whenever possible. Thus text files can be opened by a wide variety of commands that allow a great deal of flexibility in file manipulation. The file reading and processing commands have such functions as sorting data based on the value of a particular substring in each line of the file, cutting a particular column out of a file, pasting columns of data together side by side,  checking to see what the differences between two files are, and searching for instances of a pattern in a file or group
of files. Often, these simple commands are all you need to extract a desired subset of the data in a file and prepare it for analysis.

Unix has many ways to view and edit the contents of files. There are viewers for text and programs that allow you to examine the contents of binary files, as well as full-featured editors for modifying plain-text files.

### Viewing and Combining Files with cat

Usage: `cat -[options] files`

_cat _dumps the contents of a file onto the screen. If your file is short, or if you've successfully completed a speed-reading course, this utility works well. If you need to see what's on each page of a file, though, _cat _is less useful, since the contents of the file scroll by without pausing. 

Instead of viewing text, cat is most useful for combining (or concatenating) files. For instance, if you have a series of files of program output named _meercatl.txt_, _meercat2.txt_, and _meercat3.txt_, and you want to combine them into a single file, you can type:

`cat meercatl.txt meercat2.txt meercat3.txt > big-meercat.txt`

This command appends the contents of _meercat3.txt_ to the end of _meercat2.txt_, the contents of _meercat2.txt_ to the end of _meercatl.txt_, and so on, combining them into one big file named _big-meercat.txt_. If you've thought to number the outputs sequentially (as we have with the meercats), and want them in that order in the file, you can just type:

`cat meercat*.txt > big-meercat.txt`

and it will have the same effect. Wildcard characters such as * use a strict alphabetical order: if they
exist, files _meercatlO.txt_ and _meercat1.txt_ come before _meercat2.txt_.

_cat _can also append files to the end of an existing file. For example, if your program generates another output file you need to attach to the end of the collection, the command:

`cat meercat10.txt >> big-meercat.txt`

does just that. If you use _>_ instead of _>>_ in this situation, instead of being added at the end of the file, the new file _meercat10.txt_ overwrites the entire contents of _big-meercat.txt_.

Incidentally, if you want a command that's the reverse of _cat _to print the lines of a file in backward order, you're in luck: the command is called _tac_.

### more: A Step in the Right Direction

Usage: `more -[options] [ +linenumber] [ +/pattern] filename`

_more _is a pager, which in Unix means a program that lets you view a file one page at a time. Suppose you have a file containing BLAST output named _blast-first.txt_. Typing:

`more blast-first.txt`

shows you the first page of the file _blast-first.txt_, and steps forward one page every time you press the space bar. To leave _more_, hit the _q_ key; to view other more commands while within more, enter _h_.

_more _is smart about moving around files. If you know where you want to go in the file, you can specify the line number (using the _+linenumber_ option). If, on the other hand, you want to start at the first occurrence of a certain word or pattern, use the _+/pattern_ option. When viewing a file in more, if you press the _/_ key and then type a pattern to search for, more jumps to the next occurrence of that pattern in the file and repeats searches for each subsequent occurrence of that pattern every time you press _/_ followed by the Enter key.

Here are some other useful options for more :

_-r_ Shows normally unprintable control characters as well as normal text

_-s_ Squeezes multiple empty lines into a single one

You can redirect the output of a program that generates more than a screen's worth of text to _more_, allowing you to page through the output one screen at a time. Let's say you want to know who is logged into your Unix system. If enough users are logged in, the output scrolls off the screen. By piping _who _to _more_:

`who | more`

you can scroll through the output line-by-line using the Return key or screen-by-screen using the space bar.

_more_'s most significant shortcoming is that some versions can't move backward through a file. _less _is a utility that remedies this simple problem.

### less: The Gold Standard

There is a superior pager command, _less_. Most importantly, _less _rectifies _more_'s biggest flaw: it lets you page backward as well as forward in a file. _less _also doesn't load a file into memory all at once, which makes it less likely that your computer will grind to a halt if you view a huge file with it. Finally, it also handles binary files more gracefully, displaying readable text as characters and representing unreadable control characters in the form ^X. _less _uses the same options as _more_, but it also takes additional options. Be sure to check _info less_ to see which ones your local version takes. And finally, while it hardly bears mentioning, why is it called _less_? Because _less _is _more_.

### Editing Files with vi and vim

Usage: `vim filename`

Because it's a text-based operating system that has historically been used for software development and computation, Unix did not traditionally provide the kind of full-featured, "what you see is what you get" (WYSIWYG) text editing that exists on personal computers, although now such editors are available. In fact, WYSIWYG text editors are of limited utility for programmers because they often introduce invisible markup characters into documents.

It's worth learning to use the plain-text editors that are provided for Unix. They have a fairly steep learning curve, but they are the right tools for the job if you're writing programs or looking at plaintext data. If you download sequence data from a web server and open and work with it in a plaintext editor, the file you write out should be readable by a sequence-analysis program. If you opened the same file and worked with it in a WYSIWYG editor, then wrote it out in the file format used by that editor, it would be unreadable by other programs.

The _vi _editor is a standard feature of most Unix systems. It's a full-screen editor; it allows you to see as many lines of the file that you are editing as will fit into the terminal screen or window in which you run it. The cursor can be moved through the file using keyed instructions, but it can't be moved with the mouse. The bottom line on the screen is called the status line. Error messages from _vi _appear in the status line.

A few nice features have been added to _vi_ in _vim _(vi improved). 

_vim _has three modes; in each, input from the keyboard is interpreted differently:

_Command_ This is the main mode; you are automatically in command mode when you start working. Keystrokes are interpreted as vim's short commands, most of which consist of one or two letters. You can always return to the command mode by hitting the Escape key once (or sometimes twice).

_Input_ This mode is reached by issuing any command that requires input.

_Status line_ This mode is for issuing longer, more complex commands. To reach status line mode, simply type a semicolon (;) in command mode. A semicolon appears at the left side of the status line, and anything you type appears in the status line. When you finish typing your command and hit the Enter key, the command is executed, and you return to command mode.

Here are some of the most useful vim command-mode commands:

_h,j, k, l_ Moves the cursor around in your file character-by-character or line-by-line. It's sort of like a pre-joystick video game: "h" moves you to the left, "l" to the right, "j" moves you down a line, and "k" up a line. On most systems, the arrow keys on your keyboard will also work to move you around within _vim_.

_w,b_ Moves the cursor forward ("w") or back ("b") by one word in the text. Words are delimited by whitespace.

_), (_ Moves the cursor forward")" or back"(" by one sentence in the text. Sentences are recognized as sequences of words terminated by an end-of-sentence character(. ? !).

_a, A, i, I, o, O_ Initiates the insertion of text. "a" and "A" insert text after the cursor and at the end of the current
line, respectively. "i" and "I" insert text before the cursor and at the beginning of the current line. "o" and "O" open a blank line below or above the current line, respectively, and begin inserting text on the new line.

_x,X_ Deletes the text under the cursor or before the cursor, respectively. Preceded by an integer number, they delete that number of characters after or preceding the cursor.

_s, s_ Substitutes for the character under the cursor or for the current line, respectively, by deleting the character either under the cursor or the line and initiating insertion of text in place of the deleted character. Preceded by an integer number, "s" replaces that number of characters with the new text, and "S" replaces the specified number of lines.

Here are some of the most useful vim status line mode commands:

_:wq_ Saves changes to the file and quits the editing session. ":w" can be used by itself or with the name of the file to write to. ":q!" exits the session without saving changes.

_r]_ Followed by a filename, inserts the entire text of the named file. 

_:g/pattern/s//replacement/g_ Searches for and replaces pattern with replacement throughout the buffer. If the trailing "g" is left off, only the first occurrence of the pattern in any line is replaced.

## Transformations and Filters

Filters are programs that take input data and transform it to produce output. They can accomplish tasks - such as extracting parts of files - that word processing and spreadsheet applications can't. A transformation involves a simple manipulation of the data format, or selection of specified lines or fields from the data. In this section, we discuss some of the more commonly used filters that are part of Unix. These filters can read from standard input and writing to standard output, allowing you to combine them and produce fairly complex transformations.

### Extracting the Beginning of a File with head

Usage: `head -number files`

Say you have a program that spits out a lengthy datafile that has several different tables of information concatenated together. Leaving aside the question of why anyone would write a program that creates such difficult output, there are commands that allow you to work with such data, and you need to know them. _head _is one such command.

By default, _head _sends the top 10 lines of the specified file or files to standard output. Checking the head of a file this way is an easy way to see if there's something in the file without opening it using an editor or doing a full cat of the file.

With the _-number_ flag, _head _becomes a tool for selecting a specified number of records from the top of a file. Combinations of _head _and _tail _commands can extract any set of lines from a file provided that you know their location in the file.

### Extracting the End of a File with tail

Usage: _tail [ -f] -number files_

The _tail _command outputs the last 10 lines of a file by default, or the last _number _lines of the file if specified. With the _-f_ option, tail gives constantly updated output of the last few lines in the file. This provides a way to monitor what is being added to a text output file as it's written by another program.

### Splitting Files with split and csplit

Usage: `split -[options] filename`

Usage: `csplit -[options ] file criteria`

The _split _command allows you to break up an existing file into smaller files of a specified size. Each file produced is uniquely named with a suffix (aa, ab ... az, ha, etc.). The options to split are:

_-l lines_ Splits the file into subfiles of length lines

_-a length_ Uses length letters to form suffixes

If you have a file called _big-meereat.txt_ and you want to split it into subfiles of length 100 lines using single-letter suffixes and writing the files out to subfiles named _meercat.*_, the command form of the split command is:

`split -l 100 -a 1 big-meercat.txt meercat.`

_csplit _also splits files into subfiles, but is somewhat more flexible than _split_, because it allows the use of criteria other than number of lines or bytes for splitting. Here are csplit's options:

_-f prefix_ Uses the specified file prefix to form subfile names

_-n length_ Uses suffixes of a specified length to form subfile names; subfile suffixes are made up of numbers rather than letters

Split criteria are formed in two ways: either a regular expression is supplied as the criterion, possibly modified by an offset, or a number of lines can be specified. 

A biological sequence database in FASTA format may contain many records of the form:

* >identifying header information
* PROTEINORNUCLEICACIDSEQUENCEDATA

The _csplit _command can split such a database into individual sequence files using the command:

`csplit -f dbrecord. -n 6 fastadbfile /^>/`

The file is split into numbered subfiles, each containing a single sequence.

### Separating File Components with cut

Usage: _cut -c list filenames_

or _cut -f list -d delim -s file_

The _cut _command outputs selected parts of each line of an input file. A line in a file is simply any stretch of characters that ends with a specific delimiter; a delimiter is a special nontext character an operating system or program recognizes. Lines in files are terminated with an EOL (end-of-line) character; files themselves are terminated with an EOF (end-of-file) character. These characters are usually invisible to you when you're working with the file, but they are important in how a file is treated by programs that read it.

For example, say you have a file called _sequence_data.txt_ that contains the following:

`ATC TAC`

`ATG CCC`

`GAT TCC`

Here's how to use cut to output the first character of each line in the file:

`cut -c 1 sequence_data.txt`

`A`

`A`

`G`

And here's how to output only the second column (field 2) of the file:

`cut -f 2 sequence_dat.txt`

`TAC`

`CCC`

`TCC`

Portions of each defined line can be selected by character number in the line with the _-c_ option, or by field with the _-f_ option. Fields are stretches of characters within a line that are defined by delimiters. The most obvious delimiter for use within the text of a file is simply the space character, but other characters can be used as well. Fields are different from columns, which are strictly defined by numbering each character in the input line.

The list argument specifies the range of each line, whether in characters or in fields, to be selected.

The list is in the form of single numbers or of two numbers separated by a _-_ character. Multiple single columns or ranges can be selected by separating them with commas. Either the first or the last number can be omitted, indicating that the cut starts at the beginning of the line or that it ends at the end of the line. Characters and fields in each line are numbered starting at 1. 

When the _-f_ option is used, indicating that cut is to count fields rather than characters, a delimiter other than the default tab character can be specified with the -d option. The _-s_ option causes _cut_ to ignore lines that don't contain the specified delimiter. This option can be useful, for example, for ignoring header lines in a table.

### Combining Files with paste

Usage: `paste -[options] files`

The _paste _command allows you to combine fields from several files into one larger file. Unlike the join command, which does a database-style merging of two files, _paste _is a purely mechanical combination of files. Lines are combined based solely on their line number in each file: i.e., the first line of file] is pasted next to the first line of file2, regardless of the content of the lines. Pasted data is separated by a tab character unless another delimiter is specified with the _-d_ option. With the _-s_ option and only one input filename, paste joins all the lines in the input file into one long line.

_paste _can prepare datafiles to be read by data-analysis applications. If you have a group of files in the same format and you have used other filter commands to remove corresponding information from each of them, you can prepare one input file that allows you to plot the corresponding information from each of the files without reading them independently. In a previous example, we used piped commands to extract a column from a table in a complicated output file:

`head -167 protein1.pka | tail -100 | cut -c30-39 > protein1.pka.data`

If you have eight similar output files for proteins 1-8, you can process them all in the same way and
then paste the results that you're interested in comparing into one big datafile:

`paste protein*.pka.data > allproteins.pka.data`

Each individual file in this example might look something like this:

`3.8`

`12.0`

`10.8`

`4.4`

`4.0`

`6.3`

`7.9`

Each number represents the computed pKa value of one amino acid in a protein. If you have several sets of results that can be meaningfully combined into a table, paste creates a simple tab-delimited table that looks like this:

`3.8 3 .2 3.6`

`12.0 12.9 12. 5`

`10.8 10.9 11.0`

`4.4 4.2 4 .5`

`4.0 3.9 4 .2`

`6.3 6.5 6.2`

`7.9 7.5 8.0`

It's up to you, however, to understand how your data can be meaningfully combined into a table and to use the paste command correctly to get the result you want.

### Merging Datafiles with join

Usage: `join -[options] file1, file2`

_join _merges two files based on the contents of a specified join field, where lines from the two files having the same value in the join field are assumed to correspond. Files are assumed to have a tabular format consisting of fields and a consistent field separator, and are assumed to be sorted in increasing order of their join fields.

Command-line options for join include:
_-1 fieldnum_ Uses the specified field number as the join field in file 1

_-2 fieldnum_ Uses the specified field as the join field in file 2

_-t character_ Uses the specified character as the delimiter throughout the join operation

_-e string_ Replaces empty output fields with the specified string

_-afilenum_ Produces output for each unpairable line in the specified file; can be specified for both input files; fields belonging to the other output file are empty

_-v filenum_ Produces output only for unpairable lines in the specified file

_-o list_ Constructs the output lines from the list of specified fields, where the format of the field list is
filenum.fieldnum; multiple items in the list can be separated by commas or whitespace

_join _is quite useful for constructing data tables from multiple files, and a sequence of join operations can construct a complicated file. In a simple example, there are three files:

FILE 1: _mustelidae.color_

`mustelidae.color:`

`badger black`

`ermine white`

`long-tailed tan`

`otter brown`

`stoat tan`

FILE 2: _mustelidae.prey_

`mustelidae.prey:`

`ermine mouse`

`badger mole`

`stoat vole`

`otter fish`

`long-tailed mouse`

FILE 3: _mustelidae.habitat_

`mustelidae.habitat:`

`river otter`

`snowfield ermine`

`prairie long-tailed`

`forest badger`

`plains stoat`

First, combine _mustelidae.color _and _mustelidae.prey_. The field both have in common is the name of the animal, which is the first field in each file. _mustelidae.prey_ isn't yet sorted. The form of the join command needed is:

`sort mustelidae.prey | join mustelidae.color - > outfile`

which produces the following output:

`badger bl ack mole`

`ermine white mouse`

`long-tailed tan mouse`

`otter brown fish`

`stoat tan vole`

Now combine the resulting file with _mustelidae.habitat_. If you want the resulting output to be in the form _habitat __animal __prey_ _color_, use the command construct:

`sort -k2 must eli dae . habitat I join -1 2 -2 1 -o 1.1,2.1,2.3,2.2 - outfile`

This operates on the standard input and the output file from the previous step to produce the output:

`forest badger mole black`

`snowfield ermine mouse white`

`prairie long-tailed mouse tan`

`river ot t er fish brown`

`plains stoat vole tan`

### Sorting Files with sort

Usage: `sort - [general options ] -o[outfile] -[key interpretation options ] -t [char] -k [keydef]...[filenames]`

The _sort _command can sort a single file, sort a group of files and simultaneously merge them into a single file, or check a file for sortedness. This function has many applications in data processing. Each line in the file is treated as a single field by default, but keys can also be defined by the user on the command line.

The main options for sort are:
_-c_ Tests a file for sortedness based on the user-selected options
_-m_ Merges several input fi les
_-u_ Displays only one instance of lines that compare as equal
_-o outfile_ Sends the output to a file instead of sending it to standard output
_-t char_ Uses the specified character to delimit fields 

Options that determine how keys are interpreted can be used as global options, but they can also be used as flags on a particular key. The key interpretation options for sort are:

_-b_ Ignores leading or trailing whitespace in a sort key.

_-r_ Reverses the sort order for a particular key.

_-d_ Uses "dictionary order" in making comparisons; i.e., characters other than letters, digits, and whitespace are ignored.

_-f_ Reclassifies lowercase letters as uppercase for the purpose of making comparisons. Normally, L and l would be separated from each other due to being in uppercase and lowercase character sets; with the _-f_ flag, all L's end up together, whether capitalized or not.

### Specifying sort keys

Key definitions are arguments of the _-k_ option. The form of a key definition is p_ositionl_, _position2_. Each is a numerical value that specifies where within the line the key starts and ends. Positions can have the form _field.character_, where _field _specifies the field position in the input line, and _character _specifies the position of the starting character of the key within its individual field. If the key is flagged with one of the key interpretation options, the form of the key is _field.character[flags]_. If the key interpretation option isn't applied to the whole sort, but merely to one key, then it's appended to the key definition without a preceding hyphen.



