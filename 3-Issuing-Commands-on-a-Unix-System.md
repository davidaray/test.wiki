There's a standard format for sending an instruction to Unix. In this book, we'll refer to commands and to the command line. Each of Unix's many native commands has a tangible existence as anexecutable program, and to issue the command is to tell Unix to execute that program. In this section and those that follow, we move fairly quickly through concepts and commands. While we can give you a brief overview of the Unix features we find most useful, this book isn't designed t oreplace a comprehensive Unix reference book. If you're new to Unix, we strongly recommend that you review the basics of Unix with the help of books such as Inix Power Tools (a copy is available in Dr. Ray's office. Even better, you can almost always find help using Google as well as stackoverflow.com and similar sites.

### Unix Information Commands

Unix has its own built-in reference manual, which is quite comprehensive and informative, and which will give you the correct information about the commands and options available on the particular system you're using.

The _man _command is one of the most useful Unix commands; it allows you to view Unix manual pages. While some Unix systems have implemented a web browser-like interface to the Unix manpages, you can't always count on this option being available. The _man _command is available on all types of Unix systems.

Usage: `man name`

where _name _can be a Unix command, such as _grep_, or a system file, such as the password file _/etc/passwd_.

If you're not sure of the command you're looking for, you can sometimes find the right information using man's slightly smarter cousin, _apropos_. The apropos command locates commands by keyword lookup.

Usage: `apropos name`

For instance, if you're concerned about disk usage on your system, you can enter apropos usage. The output of this command on our PC running Red Hat Linux is:

* du (1) - summarize disk usage
* getrlimit, getrusage, setrlimit (2) - get/set resource limits and usage
* quota (1) - display disk usage and limits
* quotacheck (8) - scan a file system for disk usages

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

