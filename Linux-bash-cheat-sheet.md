* You should be familiar with the bash syntax discussed in Andy's Brain Book (see [[Linux-and-bash-scripting]]).
* One more important thing to add to that content is the use of wildcards. We suggest [this tutorial](https://ryanstutorials.net/linuxtutorial/wildcards.php).
* A nice cheat-sheet with reminders of simple commands can be found [here](https://github.com/RehanSaeed/Bash-Cheat-Sheet)
* For some more complex scripting commands, see reminders [here](https://devhints.io/bash).


## Using `export` to define variables
Many pipelines (e.g. AFNI) require you to manually set up some information (e.g. where subject data is located or where files are installed) before they can be run. This is done by defining variables which can be easily accessed by sub-processes. Have a look at [this tutorial](https://www.tutorialspoint.com/bash-export-variable) for how `export` works. 


## `source` vs `./`
Whilst using bash, you will commonly see two alternatives for running commands: `> source myscript` and `> ./myscript`. The difference is:
> * When you execute the script you are opening a new shell, type the commands in the new shell, copy the output back to your current shell, then close the new shell. Any changes to environment will take effect only in the new shell and will be lost once the new shell is closed. 
> * When you source the script you are typing the commands in your current shell. Any changes to the environment will take effect and stay in your current shell. 
>
> -- [Lesmana at superuser.com](https://superuser.com/questions/176783/what-is-the-difference-between-executing-a-bash-script-vs-sourcing-it/176788#176788:~:text=The%20differences%20are%3A,stay%20in%20your%20current%20shell.)






## Assorted tips and tricks
* Highlighting text will copy it automatically
* Middle button of mouse will paste
    * Otherwise use Edit – COPY/PASTE if you don’t have a middle button
    * Or Ctrl + Shift + C to copy and Ctrl + Shift + V to paste
* Ctrl + C will cancel any code you’re currently running
* Ctrl + A will move to the start of the line, Ctrl + E to the end
* Tab key = Auto-complete (e.g., if I want to open a directory titled ‘FreeSurfer’, typing cd Free then pressing tab will fill in cd FreeSurfer - VERY useful)
    * If there are multiple possible options, press the Tab key twice to see all the options
* Arrow up/down key to check previous commands (also very useful)
* Including an ampersand (&) at the end of your command will cause that command to run in the background. Otherwise, your terminal will display the entire process as it runs and wait until the command is finished before letting you run another command. However, not including an & doesn't mean you can't open a second terminal while your command runs tethered in the first terminal. 


## Tips and tricks for MASSIVE
* For loops run everything SERIALLY
	* This means you need to wait for the first value in the loop to finish running before the next value will run.
	* Basically, everything runs one at a time, which can be slow in some bigger datasets. 
	* To run everything in PARALLEL, consider using a job array in SLURM.
* Useful management command that will return the file storage quotas on kg98 or the disk usage amounts of your current directory
	* $user_info
	* $du –csh


## Advanced

### Variables
#### Defining variables
export ${variable}=${some-value}
or 
${variable}=${some-value}
* Define a variable called "${variable}" for a given string, file, or any value of interest
* e.g., export i=sub-005 or export FS_LICENCE=~/kg98/my_fs_license.txt

echo ${variable}
* Display and return a given variable
* e.g., echo $i will return the value of your variable titled $i and print this output in your terminal

#### Applications of variables in subsequent commands

export DirName=test

mkdir $DirName

mkdir ${DirName}2

* Will create two directories, one titled "test" and another titled "test2"
* Curly brackets or quotes can be used when calling variable names to help separate the variable name from the rest of the string
* This is why mkdir ${DirName}2 would create a directory titled test2, while mkdir $DirName2 would not (as the second instance would unsuccessfully try to find a variable called "DirName2" that does not exist)

### For Loops
#### General Use
for ${variable} in ${list of values}; do <some particular commands>; done
* This is the general structure of a for loop in bash
* e.g., for i in 1 2 3; do echo $i; done
* This will print each value of $i in a new line in your terminal:

1

2

3

#### Applied Use
* Suppose you have a list of subject IDs saved to a text file "subject_list.txt"

for subjectID in `cat subject_list.txt`; do echo $subjectID; done

* will concatenate this text file and return every subject ID listed within.


* This can then be used in more complex commands, for example:

for subjectID in `cat subject_list.txt`; do recon-all $subjectID -all; done

* will run each subject through FreeSurfer's recon-all processing pipeline. 



# Some other useful keys and shortcuts you’ll use often (in a terminal):
