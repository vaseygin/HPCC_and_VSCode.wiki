## Installation and Prerequisites
Sometimes it's nice to have a more informative workflow for debugging your code, and VSCode has a mechanism to help you with this!

Once you've remoted into the HPCC using VS Code you will need to install the C/C++ extension. To do this, go to the extensions icon on the left and search for the the C/C++ extension and install it (shown below). You may need to reload vscode before continuing.

<img src="https://github.com/vaseygin/HPCC_and_VSCode/blob/main/Screenshots/debugger_extension.png" alt="alt text" width="50%">

## Example Program
Let's consider the provided program `main.cpp` in the `VSCode_Debugger` folder. The standard way to run this would be to go to the terminal in VS Code, type out the compile command, then run the executable. This can be done with the below commands

```
g++ main.cpp -o executable      # build the executable
./executable                    # run the executable
```

The output of these commands should look something like below

<img src="https://github.com/vaseygin/HPCC_and_VSCode/blob/main/Screenshots/debugging_wrong_output.png" alt="alt text" width="75%">

This code didn't throw an error, but notice the output says the program should've gotten 10.3, but it calculated 5. So there's an error somewhere. Now this is a very short program and all contained in a single file, so you may just be able to open the file and find what's wrong. However, for more complicated codes it may not be so obvious where to start. Let's setup a debugger for this simple example.

## Configure the Debugger

Open the `VSCode_Debugger` folder in VS Code so all its contained files/subdirectories are displayed in the VS Code side bar as shown below.

<img src="https://github.com/vaseygin/HPCC_and_VSCode/blob/main/Screenshots/debugger_folder.png" alt="alt text" width="50%">

Notice there is a folder here named `.vscode` containing two file: `tasks.json` and `launch.json`.

### Compile the Code

The `tasks.json` files specifies instructions for how the debugger should compile your code.

```
{
    "version": "2.0.0",
    "tasks": [
        {
            "type": "shell",
            "label": "conf and make",
            "command": "g++",
            "args": [
                "-std=c++11",
                "-O0",
                "-Wall",
                "-g",
                "main.cpp",
                "-o",
                "executable"
            ],
        }
    ],
}
```
This command builds the executable in the same way you do in a terminal, but now with some extra debugging flags added. This would be equivalent to running `g++ -std=c++11 -O0 -Wall -g main.cpp -o executable` in a terminal. Go ahead and try runnning that yourself. You should see a little more helpful output compared to how we compiled the program previously.

### Running with the Debugger

The second file in the `.vscode` folder is `launch.json`, which specifies how to actually run your code.

<pre><code>
{
    "name": "C++ Launch",
    "type": "cppvsdbg",
    "request": "launch",
    "externalConsole": true,
    "logging": {
      "moduleLoad": true,
      "trace": false
    },
    "configurations": [
        {
            "name": "(gdb) Launch",
            "type": "cppdbg",
            "request": "launch",
            <b><mark>"program": "${workspaceFolder}/executable"</mark></b>,
            <b><mark>"args": ["-i", "${workspaceFolder}/input.txt"]</mark></b>,
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "externalConsole": false,
            "MIMode": "gdb",
            <b><mark>"preLaunchTask": "conf and make"</mark></b>,
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                },
                {
                    "description": "Set Disassembly Flavor to Intel",
                    "text": "-gdb-set disassembly-flavor intel",
                    "ignoreFailures": true
                }
            ]
        }
    ]
  }
</code></pre>

Note `${workspaceFolder}` is used in multiple places and is the path of the folder opened in VS Code (assumed here to be the `VSCode_Debugger` folder). The bolded parts highlight some of the key components of the command, namely

* `program`: defines what file is to be run. In this case, it links to the `executable` file. 
* `args`: the command line arguments passed to the executable.
* `preLaunchTask`: the name of the task that must be run before the executable. This name must match the `label` argument in `tasks.json`.

Now if you click the debug icon in the left column (looks like a play button with a bug on it just above the extensions icon), a panel should open with a green play button labeled `(gdb) Launch`. Clicking this button will compile and execute our program in `main.cpp`.

Two terminals will open during this process. This first will be titled `conf and make`, which was the label of the task in `tasks.json`. This will contain the output from processes in the `tasks.json` file. The second is where the code actually runs and where the output goes.

## Common Errors
There are some common errors encountered when following along this process.

### I get an message/error when I hit the play button
Is only the `VSCode_Debugger` folder displayed in the file browser window in VS Code?
* Check only the `VSCode_Debugger` folder is displayed in the folder browser at left. If you see other directories listed, the debugger will not work. VS Code looks for the `.vscode` folder in the currently open directory. If you have another folder open that doesn't have this folder and its files in it, VS Code doesn't know how to run the debugger.

Are you remoted into `hpcc.msu.edu` instead of a development node?
* The debugger will not work unless you are on a development node (like `dev-intel18`). Double check this by seeing what is displayed in the blue box in the lower left corner of the window. If it shows `<>` you are on your local computer and not the HPCC. Click the blue button and connect to a development node like `dev-intel18`. Look through the [Setup](01_Setup) section on how to do this if unsure. If it says `hpcc.msu.edu`, click the blue button at bottom left and select a development node. If you do not see any listed, check out the [Setup](01_Setup) section for how to set this up.

### When I run the debugger the code doesn't pause
Do you have a breakpoint set?
* Double check you have a breakpoint set (the red dot next to a line number or check the `BREAKPOINTS` section in the left panel of the debugger tab)

Are you remoted into `hpcc.msu.edu` instead of a development node?
* The debugger will not work unless you are on a development node (like `dev-intel18`). Double check this by seeing what is displayed in the blue box in the lower left corner of the window. If it shows `<>` you are on your local computer and not the HPCC. Click the blue button and connect to a development node like `dev-intel18`. Look through the [Setup](01_Setup) section on how to do this if unsure. If it says `hpcc.msu.edu`, click the blue button at bottom left and select a development node. If you do not see any listed, check out the [Setup](01_Setup) section for how to set this up.

### I get a host key has changed error when I try to connect.
On your local computer, navigate to `.ssh` where you will find a file named `known_hosts`. Delete this file then try connecting again. You will get a message asking if you're sure you want to connect, but just answer yes.

## Using the Debugger

Now the debugger is setup so you can nicely step through your code. If you open a file in the VS Code editor, you can now place break points where execution will pause.

For example, let's look at main.cpp file being run. Open the file `main.cpp` in the editor. You can now click to the left of the line numbers to place a breakpoint at that line, as shown below (note the red circle is the break point). All breakpoints set are listed at the bottom left `BREAKPOINTS` panel in the debugger view.

<img src="https://github.com/MSU-computational-structure/group-materials/blob/main/images/vscode_debugger_tutorial/breakpoint.png" alt="alt text" width="50%">

Now if you run the debugger again, VS Code will pause on the line where you set the breakpoint. Some useful info is displayed in the left panels in the debugger view, including local variables and their values as well as the call stack showing where the current function was called from all the way back up to `main`. 

<img src="https://github.com/MSU-computational-structure/group-materials/blob/main/images/vscode_debugger_tutorial/active_debugger.png" alt="alt text" width="50%">

There are also controls at the top of the window for easily controlling the debugger. From left to right these buttons are 

* `continue`: resume running the code from where it is paused
* `step over`: runs the current line until either another breakpoint is encountered (say from a called function from another file) or the current line is completed and execution pauses on the following line
* `step into`: step into the function called on the current line (takes you to where the called function is defined)
* `step out`: continue execution to back out to the function that called the current function you're in
* `restart`: restart the debugger
* `stop`: stop the debugger

If you step through the code line by line, notice you can see what variables are updated as each line execute, which can be really helpful for complicated or poorly documented code!

## Adapting to Your Code

You'll need to make changes to the key parameters described above to adapt this to your own code. Couple suggestions for things you might run into:

* You may sometimes have multiple commands you need to run before actually running your code. This can be accomplished in a number of ways:
    * Put multiple terminal commands as a single line with the `command` parameter in `tasks.json`.
    * Create multiple tasks in `tasks.json` with unique names, then create an extra task with the content `"dependsOn": ['Name1', 'Name2']` where these are the names of the other tasks you created. Make this new extra task the one referenced with the `preLaunchTask` parameter in `launch.json`.
* You must ensure whatever you are compiling is in debug mode. The provided example flags generally work if you're calling `g++` yourself, but some other alternatives
    * If you are using `cmake`, add `-DCMAKE_BUILD_TYPE=Debug` to your command
    * If you are using `make`, check if your makefile contains a debugging option with extra flags. If it doesn't you may need to create this option yourself.
* The debugger tends not to like code that runs in parallel. Use the debugger for your code compiled without any parallel libraries.
* If you need to load specific modules before compiling your code
    * You will need to load your specific modules as the first task in `tasks.json`. All tasks executed use the same terminal, so this should only need to be done once for your tasks.
    * As your final task/command in `tasks.json`, do `printenv > .env`. This stores all your environment variables in a file to use when your code actually executes.
    * In the `configurations` section of `launch.json`, add `"envFile":"${workspaceFolder}/.env"`. This will make sure the same environment used for building your code is used for running the code.
