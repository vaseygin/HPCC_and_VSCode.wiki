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

## Bash Scripts

Little intro to bash scripts and how they're helpful here

[Next: Compiling in VSCode](03 Compiling_in_VSCOde)