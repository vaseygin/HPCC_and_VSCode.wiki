There are a number of terminal commands that are core to using the HPCC and later writing bash scripts.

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
|`chmod filename` | Change the permissions of a file according to given flags. | `-x` gives executible permission to everyone, while `700` give read, write, and executible permission to only you. Many other options are also available. |

## Bash Scripts

The below section serves as an introduction to Bash Scripts and why they might be useful, but is by no means a complete tutorial for all their capabilities.

Sometimes a workflow may start out simple and get more complicated. For example, while at first you may just have a single file to analyze, later on you may have many. Bash scripts can be helpful in these scenarios as they (1) automate repetative commands and (2) later allow you to submit jobs. If you have a code to run that takes a long time, you can't always just leave you computer on and wait. The HPCC lets you submit a job, a file like a bash script that has all the commands for running your long complicated program, that runs remotely.

### Moving from Terminal to a Script

Bash scripts always start with `#!/bin/bash` as the first line, which tells the terminal to treat the file as a bash script. Any sequence of commands you can run in a terminal you can turn into a script.

Let's start with a basic example. `echo` is the equivalent of a print statement, displaying whatever is to the right of it in the terminal. Try typing `echo "Hello World!"` in the terminal.

This can be written equivalently as a bash script as in the file `basic.sh`, shown below.

```
#!/bin/bash

echo "Hello World!"

```

Let's try running this bash script and confirm the output is the same as the `echo` command we ran in the terminal. To run the script, simply write `./basic.sh` in a terminal and hit enter. The output should be the same!

### A More Complex Example

Let's show a more complex example of how this can be useful. `cd` into the folder `more_complex` in the terminal. If you run `ls` you will see there are two bash scripts in this folder. Run the file `make_folders.sh`. What does it look like this bash script did?
 * You might get a `Permission denied` warning when you try to run the file. What terminal command could fix this?
 * What terminal command lets you look at the contents of folders? How do you move into those folders?
 * Some of the folders created will have files in them. How can you display the content of each of these files in the terminal?

You should see some new folders were created, each containing a few text files and sub-directories.

Consider if all these text files are actually data you need to analyze using your code. You could manually type the terminal command to run using each input file, or you could use a bash script to loop through each folder and its files and process the data.

This is shown in the file `process_files.sh`. Let's walk through some of the key components of this bash script.

* The first line is the `#!/bin/bash` that is needed as the first line of any bash script
* The next line begins a for loop. The loop variable is `d` and is look through `*/`. `*` is a wildcard character, meaning the for loop will loop through items in the current directory that end with `/` (the `*` means anything can precede the slash), which means this loop only looks for directories. This for loop spans from `do` (line 4) to `done` (line 14)
* The next line prints what folder the outermost loop is currently on. Note inside the string the `$d`, where `d` is the outer loop variable. This tells the bash script to evaluate the variable `d` and not just print the letter.
* Next is another for loop, but notice now it is looping through `$d*`. Recall `d` is the directory from the outer for loop, which we know ends in a slash, and `*` is a wildcard. This means the inner for loop will iterate through all items in the folder `d`.
* Next is an if statement, where the code between `then` and `fi` will only execute if the condition inside the square brackets is met. In this case, `-f` is being used to check if the type of `file`, the variable from the inner for loop, is a file. Thus the print statement inside the if statement will only execute if `file` is a file, so directories will not be printed.

Now try running this file. You should see it prints out the first directory name, followed by processing all the files in that directory, then continues on to the next directory.

Couple exercises to try for modifying this bash script yourself:
* Make the inner for loop only loop over files that begin with the letter `fi` and remove the inner if statement.
* Make the content of each file be printed to the terminal instead of just printing the processing message with the filename.

More thorough introductions to Bash Scripts are available online. [Here](https://www.freecodecamp.org/news/bash-scripting-tutorial-linux-shell-script-and-command-line-for-beginners/#heading-pre-requisites) is one example that could be good to start with if you'd like to learn more.

## Extra: Moving to Jobs on the HPCC

Sometimes you can't leave your computer open with a terminal to wait for a long code to run, or maybe you need more resources than just opening a terminal. This is where moving from a bash script to a job is helpful.

Submitting a job on the HPCC involves first creating a bash script with all the commands you would run in a terminal, adding a special header to specify what resources you need on the HPCC and for how long, then running a command to actually submit the job to the queue. Once in the queue, your job waits its turn until the requested resources are available and runs there.

So for example, lets say we wanted a job script in the `Bash_Intro` folder that runs the `process_files` program from the `more_complex` folder. The commands in this script will have to be the same such that if you typed commands sequentially in the terminal, the program would run succesfully. The main steps would be to (1) move into the `more_complex` folder, (2) make sure the file structure we want to look at is there then (3) process the files.

This is completed for us in the file `hpcc_job.sh` as below.

```
#!/bin/bash --login

#SBATCH --time=00:03:00              # 3 minute run time
#SBATCH --nodes=1                    # 1 node
#SBATCH --ntasks-per-node=1          # 1 task (thing to run) per node
#SBATCH --cpus-per-task=1            # 1 cpu per task
#SBATCH --job-name loop              # descriptive job name

# move into the directory with the program we want to run
cd more_complex

# create the needed file structure
echo "Create the file structure..."
./make_folders.sh

# run the program
./process_files.sh

# extra command to wait for 2 minutes so we can practice terminal commands for managing this job
#sleep 2m
```

Notice a few things compared to before:
 * The first line of this file has `--login` added compared to the previous bash script.
 * The extra lines starting with `#SBATCH` provide instructions for the HPCC for what resources you are requesting and for how long. This MUST precede any lines in the script that actually run.

Now you can still run this file like the previous bash script from a terminal. Try it and you will see the same output as before with an extra print statement at the beginning.

Equivalently, since those extra header lines are provided, this file can be submitted to the HPCC as a job. Before we actually submit it, open the `hpcc_job.sh` file and uncomment the last line by removing the `#`. This will make the job wait 2 minutes so we can run some extra terminal commands to monitor it.

The HPCC lists some useful terminal commands for submitting/monitoring jobs [here](https://docs.icer.msu.edu/SLURM_commands/). Let's try a few.

To submit to the HPCC as a job, type `sbatch hpcc_job.sh`. You will get a response that says `Submitted batch job` and then a number. This number is the unique identifier to the job you just submitted.

To check on any jobs you previously submitted that haven't run to completion yet, type `squeue --me`. You should see our job we named `loop` (from the header lines in `hpcc_job.sh`) with its unique job id number. A status of `R` means the job is running now, while a statue of `P` means the job is waiting its turn in the queue. `CG` means the job is complete and the HPCC is wrapping things up.

You will also notice a file named `slurm-JOBID.out` was created. Try displaying the contents of this file in the terminal. You should see the same output as when you ran the script in your terminal now stored in this file.

If you ever submit a job and realize there's an error, you should cancel the job to free up those resources for others waiting in line. To do that, grab the job id from `squeue`, then type `scancel JOBID` where `JOBID` is the number of the job you want to end. Typing `squeue --me` again after this will show no jobs are running.

There are many more helpful things you can specify in the header of a job. For example, if you have two jobs and one needs the other to complete first, you can list in the header of the second job that the first must be completed before it can run. The HPCC will then run them in order.

[Next: Compiling in VSCode](03_Compiling_in_VSCode)