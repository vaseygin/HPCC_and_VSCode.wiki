## Installation and Prerequisites
Sometimes it's nice to have a more informative workflow for debugging your code, and VSCode has a mechanism to help you with this!

Once you've remoted into the HPCC using VS Code you will need to install the C/C++ extension. To do this, go to the extensions icon on the left and search for the the C/C++ extension and install it (shown below). You may need to reload vscode before continuing.

<img src="https://github.com/vaseygin/HPCC_and_VSCode/blob/main/Screenshots/debugger_extension.png" alt="alt text" width="50%">

## Example Program
Let's consider the provided program `main.cpp` in the `VSCode_Debugger` folder. The standard way to run this would be to go to the terminal in VS Code, type out the compile command, then run the executible. This can be done with the below commands

```
g++ main.cpp -o executible      # build the executible
./executible                    # run the executible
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
                "executible"
            ],
        }
    ],
}
```
This command builds the executible in the same way you do in a terminal, but now with some extra debugging flags added. This would be equivalent to running `g++ -std=c++11 -O0 -Wall -g main.cpp -o executible` in a terminal. Go ahead and try runnning that yourself. You should see a little more helpful output compared to how we compiled the program previously.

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
            <b><mark>"program": "${workspaceFolder}/executible"</mark></b>,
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

* `program`: defines what file is to be run. In this case, it links to the `executible` file. 
* `args`: the command line arguments passed to the executible.
* `preLaunchTask`: the name of the task that must be run before the executible. This name must match the `label` argument in `tasks.json`.

Now if you click the debug icon in the left column (looks like a play button with a bug on it just above the extensions icon), a panel should open with a green play button labeled `(gdb) Launch`. Clicking this button will compile and execute our program in `main.cpp`.

Two terminals will open during this process. This first will be titled `conf and make`, which was the label of the task in `tasks.json`. This will contain the output from processes in the `tasks.json` file. The second is where the code actually runs and where the output goes.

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
