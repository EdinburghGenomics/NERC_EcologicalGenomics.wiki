# Introduction to Linux

Genomic studies like the one we are engaged in produce vast amounts of data, usually in the form of very large text* files. Commands available on the Linux command line are particularly suited for working with such files and it is therefore arguably one of the most important tools in a bioinformatician’s toolkit. The command-line enables one to search, manipulate and distil large text files that are difficult or impossible to handle with applications like Word or Excel. By chaining simple commands you can write pipelines to perform certain tasks, and run bioinformatics software for which no web or GUI interface is available.


_* We'll explore the distinction between "text files" and "binary files" later_

**In this section of the course you will learn to:**

* Navigate the file system using the Linux command shell (chapters 1-6)
* Use basic shell commands to view and filter data (chapters 7-9)
* Install new tools and use these to assess the quality of raw ONT reads (chapters 10-11)

**You will use the following tools:**

* Ubuntu Linux with XFCE4 desktop: https://www.xubuntu.org
* Bash: https://en.wikipedia.org/wiki/Bash_(Unix_shell) 
* GNU coreutils: https://www.gnu.org/software/coreutils
* Miniconda3: https://docs.conda.io/miniconda.html
* NanoPack toolkit: https://github.com/wdecoster/nanopack 

## 1. The shell and commands

The command-line interface in Linux is provided by a program called the **shell**. The most common shell program found in Linux distributions is **Bash** (the name is a pun on the original developer Stephen Bourne - **B**ourne **A**gain **Sh**ell). Bash is a command processor, i.e. a program that takes commands and passes them to the Linux kernel, which executes them.

The **shell** runs in a text window, where the user types **commands** and views outputs. This text window is called a **terminal emulator**, or simply a **terminal**. Bash can also read commands from a text file, called a **shell script**, in which case it doesn't necessarily need a terminal. (And you can also run other commands than a shell, like a text editor, in the terminal.)

```
➔	Open a terminal window now, by clicking the Terminal Emulator icon on the left on your Linux desktop
```

You can move and resize the terminal window using the mouse, or maximise it using the maximise icon, and increase and decrease the text size by selecting ‘View > Zoom In’ and ‘View > Zoom Out’ from the menu bar. You can open as many terminal windows as you like.

What you will see in your terminal window is the **command prompt**, which consists of a user name (in this case, training), the name of the machine this user is working on (eg. vm-01), and the name of the current directory (~), followed by a **$** sign that marks the end of the prompt:

```
training@vm-01:~$
```

For the sake of simplicity, and because the prompt can change, in our examples we will just use the $ sign to represent the entire command prompt.
The basic structure of a Linux command line is:

**command [option(s)][argument(s)]**

* _command_: the operation or program you want Linux to execute
* _options_: (also called _flags_ or _switches_): modify the way the command works
* _arguments_: filenames or other targets that direct the action of the command

The options and arguments are not always needed, when a command has some default behaviour.
Commands are executed by typing the command line at the command prompt, followed by pressing the [_Enter_] key (aka. the [_Return_] key, aka. ⏎).

Let’s try two examples:

The date command simply displays the current date and time in the terminal. If run with no options it shows the local time, but if run with the “_-u_” **option** it shows UTC. By convention, options to Linux commands are always preceded by hyphens like this, while arguments are not.

```
$ date
Fri 19 Jun 15:35:03 BST 2020
$ date -u
Fri 19 Jun 14:35:20 UTC 2020
```

**Note:** 	You must put a space between the command name (“date”) and the option (“-u”), but you must **not** put a space between the hyphen and the letter “u”. Also, you must use all lower case.

```
➔	In your terminal, run the two “date” commands as shown.
➔	Break the rules in the note above - what happens?
```

The ls (list) command lists the contents of the current directory:
```
$ ls
Desktop    Public    Videos
Documents  Music     R       Templates       bin
Downloads  Pictures  RNAseq  Variants        igv
```

And, like the **date** command earlier, the **ls** command accepts options which modify the behaviour of the program. Here, we’ll use the **-l** option to get a long listing, and the **-h** option to show file sizes in a human-readable style.
```
$ ls -l -h Pictures
total 532K
-rw-r--r-- 1 training users  24K Apr 10  2018 edgen_logo_lores_white.png
-rw-r--r-- 1 training users 505K Apr 10  2018 edgen_wallpaper.png
```

The meaning of the first few columns will be explained later, but you can see that the size of the files in kilobytes, and the date they were created, is displayed before the file name.

The shell remembers the commands you have run, and previous command lines can be recalled using the [_Up arrow_] key. This is particularly useful to run a similar command without writing the whole command out again.

You can move the cursor using the [_Right arrow_] and [_Left arrow_] keys. To jump directly to the beginning or end of a command, use the [_Home_] and [_End_] keys, respectively. Note that after editing the command you don't have to move the cursor back to the end before you press [_Enter_].

```
➔	Run the ls command line above
➔	Compare the result with what you see in the graphical file explorer
➔	Use the up arrow to recall the command, and combine the two options, so instead of “-l -h” you have “-lh”. Do you see the same output?
➔	Type the command: history. What do you see?
```

***
**The Mouse**

In the terminal, the mouse does not move the input cursor - you must use the arrow keys for that.
Having said this, the mouse can still be handy. Besides using the mouse to resize and scroll the terminal window, you can use it to **select and copy text**.

***

In this section we have learnt the following commands:

|Command |Description|
|-- | --|
|date |show the date and time|
|ls |list contents of a directory|
|history |show a listing of previous command lines|
|prompt |a small piece of text printed by the shell indicating that it is ready to receive a command line. Conventionally ends with a $ sign|
|command |a program or operation you tell the shell to run|
|options |settings that modify the behaviour of the command. By convention they are single letters preceded by a hyphen|
|arguments |items such as a file or directory yo want the command to operate on|
|command line history |Use the up arrow to recall previous commands, and the left and right arrows to edit the command|


## 2. Getting help within the shell

There are several ways to find out what a command does and what options are available for that command.

Most commands can be run with the **--help** or **-h** option to get a brief description of the command, e.g.:
```
$ ls --help
```

Some commands don't have a _--help_ or _-h_ option. For these commands you can try the **help** function instead:
```
$ help cd
$ help help
```

If you run the second of those you will see that **help** “Display[s] information about builtin commands.” So it only tells you what Bash knows about the command, and Bash itself only knows about basic commands.
```
$ man ls
```

The man command opens up a **manual page** (or "manpage”) for a particular command. Manpages generally contain more detailed information than you’ll get with the _--help_ or _-h_ flags, plus you can get information on just about any command on the system.

You can scroll through the man page one line at a time using the [_Down arrow_] and [_Up arrow_] keys, or one screen at a time using the [_Page Down_] key or space bar, and the [_Page Up_] or [_B_] key.

You can search in the manpage by typing a / followed by your search term and pressing [_Enter_]. This will highlight all occurrences of your search term in the manpage. You can use [_N_] and [_Shift_]+[_N_] to jump forwards and backwards between the highlighted occurrences.

Some manpages are more informative than others, but one tip when encountering a new command is to skip down to the bottom, as there are often examples of how to use the command near the end.

**To quit the manpage, use the [Q] key.** ([_Ctrl_]+[_C_] doesn't work in this case)

***
**Stopping a command with [Ctrl]+[C]**

When you want to kill (ie. quit immediately from) a job you’re running in the terminal, use the [Ctrl]+[C] key combination.

Often this key combination fixes the problem when your terminal stops responding or when for some reason you’ve lost the command prompt. It can also be used to quickly abandon the current command you are typing and bring up a fresh prompt.

Note that in many applications like word processors this key combination is used to copy text, but in the shell it is used to stop programs.
***

In this section we have learned the following commands:

|Command |Description|
|-- | --|
|_command_ --help |show help for _command_|
|help _command_ |show help for _command_|
|man _command_ |show manual page for _command_|
|[Ctrl]+[C] |kill the current job|

## 3. Files and directories

➔	Before continuing, we need to ensure some sample files are in place. 

➔	Run the following command:

```
$ tar -xvaf /mnt/s3fs/tar/linux_course.tar.xz

Linux/
Linux/Downloads/
Linux/Downloads/Mus_musculus.GRCm38.dna.chromosome.Y.fa.gz
Linux/Downloads/Homo_sapiens.GRCh38.dna.primary_assembly.fa.gz
Linux/Downloads/SRR026762.fastq.gz
…
```

You should see a list of files being unpacked and copied, as above. If you get an error, check that you typed the command exactly as shown, including the spaces. Remember you can recall the command using the up arrow to edit it. It’s not a problem if you run this command more than once.

Files on the Linux system are grouped into **directories** (also known as folders, just as in a Windows or Mac environment). The directories are arranged in a hierarchical tree structure. At the top is the **root directory** “/” that holds everything else. The root directory contains **files** and **subdirectories**. The subdirectories in turn can contain files and subdirectories, and so on.

Below is a small part of the directory structure on our system.


# ADD FILE SYSTEM IMAGE

To identify any file or directory we can give an **absolute path** to that file by starting from the root and working down. These paths are written as a list of directory names separated by forward-slash characters.

In the command above, for example, _/mnt/s3fs/tar/linux_course.tar.xz_ refers to a file named **linux_course.tar.xz** within a **tar** subdirectory within a **s3fs** subdirectory within a **mnt** subdirectory which lives in the “**/**” directory. (As it happens, the **s3fs** subdirectory is on a shared network drive. In Linux, all files are accessed within the same hierarchical structure, no matter what physical disk they are stored on.)

To avoid having to type out the full path to every file you work with, the shell maintains a current **working directory** and any commands, like ls, will run in that context.

```
$ pwd
/home/training
```

“pwd” means “print working directory”. When you first start a shell, your **working directory** will be your **home directory**. In our case this is _/home/training_. That is, the **training directory** within the **home directory** within the **root directory**.

Note that, although there is a directory named simply **home**, this is **not** your home directory, but **/home/training** is!

If you refer to the name of a file or directory and don’t start the path with a “**/**” then Linux will resolve the path **relative to** the working directory. So the following commands do the same thing.

```
$ ls /home/training/Linux
Downloads		mouse_exons.bed	Mus_musculus_snps_19_1_20000000.vcf	sequence_alignment	drosophila_species.txt	toy.sam	drosophila_species_cleaned.txt
$ ls Linux
Downloads	mouse_exons.bed	Mus_musculus_snps_19_1_20000000.vcf  sequence_alignment	drosophila_species.txt	toy.sam	drosophila_species_cleaned.txt
```

***
**Best practices for choosing good file and directory names**

1. Everything in Linux is **case sensitive**. If in doubt, stick to **lower case**.
The filename _myfile_ is not the same as _Myfile_, _MyFile_, or _myFile_. Similarly, typing the command pwd is different to typing PWD.

2. File and directory names should **only contain letters, numbers, hyphens, underscores**, and **full stops**.

3. File and directory names should **not contain any spaces**.

In contrast to graphical environments, the command-line interface can become cumbersome when your file names contain spaces or special characters. For example, the shell will split the filename my file.txt to be two arguments, i.e. "my" and "file.txt". To use this filename, you will need to enclose the entire filename in quotation marks or escape the space with a backslash, so that the shell understands that the space is part of the name:

```
"my file" or my\file
```

So, it’s best to try to avoid spaces and unusual characters altogether, even though Linux will not prevent you from putting them into file names.
***

In this section we have learned the following command:

|Command |Description|
|-- | --|
|pwd |print working directory|

And the following concepts:

|Concept |Description|
|-- | --|
|Home directory |The place in the filesystem heirarchy where a given user on a Linux system keeps their own files|
|The root directory - "/" |The top of the unified file system hierarchy|
|Absolute path - e.g. "/home/training" |The location of a file, fully specified by starting at the root directory|
|Relative path - e.g. "Linux/toy.sam" |A file location not beginning with "/" is interpreted relative to the current working directory|
