Having some basic knowledge of how to navigate the terminal and write bash scripts is very helpful.

First, some important definitions
| Term | Meaning |
|---------|---------|
|`~` or `$HOME`  | Short representation of your home directory (`/mnt/home/USERNAME`) | 
|`.` | Used in paths to specify to start in your current directory (relative path) | 
|`..` | Used in paths to specify to move up a directory (parent directory) |

## Terminal Commands

The below table has some useful terminal commands, their functions, and occasionally some extra options that come in handy.

| Command | Meaning | Extra |
|---------|---------|-------|
|`ls foldername`      | List the contents of `foldername`. If `foldername` is not given, it assumes the current directory | `-a` show hidden folders/files |
|`cd foldername`      | Navigate to the specified `foldername`. If `foldername` is not specified, you are taken to your home directory |
|`pwd` | Print working directory (print the full path to your current terminal folder) | |
| `cp original_file_name new_file_name` | Make a copy of `original_file_name` called `new_file_name`. The file names can include paths to other folders. | |
| `mv original_file_name new_file_name` | Move `original_file_name` to a new file called `new_file_name`. The file names can include paths to other folders. | |
| `rm name` | Delete `name` item. | If `name` is a folder, inlude `-rf` to remove the folder and its contents. |
|`vim filename` | Open `filename` in a terminal editor. | Once editor is open press `i` for insert, navigate with arrow keys, `esc` to exit insert mode, then `:wq` to save (write) changes and go back to the terminal (quit). |
|`cat filename` | Print the content of filename | |

## Bash Scripts

The below section serves as an introduction to Bash Scripts and why they might be useful, but is by no means a complete tutorial for all their capabilities.

Sometimes a workflow may start out simple and get more complicated. For example, while at first you may just have a single file to analyze, later on you may have many. Bash scripts can be helpful in these scenarios as they (1) automate repetative commands and (2) are helpful to understand for running on the HPCC. If you have a code to run that takes a long time, you can't always just leave you computer on and wait. The HPCC lets you submit a job, a file like a bash script that has all the commands for running your long complicated program, that runs remotely.

### Moving from Terminal to a Script

Bash scripts always start with `#!/bin/bash` as the first line, which tell the terminal to treat the file as a bash script. They consist of commands that you could run in the terminal, but may be too long or repetative to do manually.

Let's start with a basic example. `echo` is the equivalent of a print statement, displaying whatever is to the right of it in the terminal. Try typing `echo "Hello World!` in the terminal. This should print `Hello World!` in the terminal.

This can be written equivalently as a bash script as in the file `basic.sh`, shown below.

```
#!/bin/bash

echo "Hello World!"

```

Let's try running this bash script and confirm the output is the same as the `echo` command we ran in the terminal. To run the script, simply write `./basic.sh` in a terminal and hit enter. The output should be the same!

### A More Complex Example

Let's show a more complex example of how this can be useful. `cd` into the folder `more_complex` in the terminal. If you run `ls` you will see there are two bash scripts in this folder. Run the file `make_folders.sh`. What does it look like this bash script did? Hint: try using the terminal command `ls` to look at the file structure in the folder.

You should see some new folders were created, each containing a few text files and sub-directories.

Consider if all these text files are actually data you need to analyze using your code. You could manually type the terminal command to run using each input file, or you could use a bash script to loop through each folder and its files and process the data.

This is shown in the file `process_files.sh`. Let's walk through some of the key components of this bash script.

* The first line is the `#!/bin/bash` that is needed as the first line of any bash script
* The next line begins a for loop. The loop variable is `d` and is look through `*/`. `*` is a wildcard character, meaning the for loop will loop through items in the current directory that end with `/` (the `*` means anything can precede the slash), which means this loop only looks for directories. This for loop spans from `do` (line 4) to `done` (line 14)
* The next line prints what folder the outermost loop is currently on. Note inside the string the `$d`, where `d` is the outer loop variable. This tells the bash script to evaluate the variable `d` and not just print the letter.
* Next is another for loop, but notice now it is looping through `$d*`. Recall `d` is the directory from the outer for loop, which we know ends in a slash, and `*` is a wildcard. This means the inner for loop will iterate through all items in the folder `d`.
* Next is an if statement, where the code between `then` and `fi` will only execute if the condition inside the square brackets is met. In this case, `-f` is being used to check if the type of `file` is a file. Thus the print statement inside the if statement will only execute if `file` is a file, so directories will not be printed.

Now try running this file. You should see it prints out the first directory name, followed by processing all the files in that directory, then continues on to the next directory.

Couple exercises to try for modifying this bash script yourself:
* Make the inner for loop only loop over files that begin with the letter `fi` and remove the inner if statement.
* Make the content of each file be printed to the terminal instead of just printing the processing message with the filename.

More thorough introductions to Bash Scripts are available online. [Here](https://www.freecodecamp.org/news/bash-scripting-tutorial-linux-shell-script-and-command-line-for-beginners/#heading-pre-requisites) is one example that could be good to start with if you'd like to learn more.

[Next: Compiling in VSCode](03_Compiling_in_VSCode)