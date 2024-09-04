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


