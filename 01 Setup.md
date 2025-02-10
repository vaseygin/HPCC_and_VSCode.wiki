The information presented here assumes you are following along on MSU's [High Performance Computing Center (HPCC)](https://icer.msu.edu/for-hpcc-users). There are a few ways to access the HPCC system, many of which are documented [here](https://docs.icer.msu.edu/accessHPCC_overview/). Below are two possible methods. Accessing through [OnDemand](https://ondemand.hpcc.msu.edu/pun/sys/dashboard/) is a nice quick way to get started, but using [Visual Studio Code (VS Code)](https://code.visualstudio.com/) can also be incredibly useful. This section will walk through how to access a terminal on the HPCC using each method.

## Using OnDemand
OnDemand is a browser based service through MSU that lets you access the HPCC and many of its available software. To access OnDemand, use this link: [https://ondemand.hpcc.msu.edu/pun/sys/dashboard/](https://ondemand.hpcc.msu.edu/pun/sys/dashboard/). You will need to login using your MSU credentials, but it will take you to the below page

<img src="https://github.com/vaseygin/HPCC_and_VSCode/blob/main/Screenshots/OnDemand_home.png" alt="OnDemand_home" width="100%">

Clicking on the `>_ Development Nodes` tab at the top of the screen will provide a list of available resources you can access. The names correspond to the hardware available, but for the sake of this tutorial let's go ahead and access the `dev-intel18` nodes. Clicking on this name will open a terminal in a new tab.

<img src="https://github.com/vaseygin/HPCC_and_VSCode/blob/main/Screenshots/dev_intel18.png" alt="dev-intel18" width="100%">

This terminal is running on the HPCC and has access to your HPCC filesystem, not your local files on your computer.

## Using VSCode
An alternative to using OnDemand is to install VSCode on your local computer. VSCode can be installed from the official website [here](https://code.visualstudio.com/). Download and follow the installation instructions.

While the setup for VSCode is more in depth than OnDemand, you will only need to go through this process once.

### First Time VSCode Setup

Open VSCode and it should look something like this. You may have slightly fewer icons than in the screenshot below, but that's ok.

<img src="https://github.com/vaseygin/HPCC_and_VSCode/blob/main/Screenshots/VSCode_home.png" alt="VSCode" width="100%">

On the left side of the screen is the extension icon <img src="https://github.com/vaseygin/HPCC_and_VSCode/blob/main/Screenshots/extensions_icon.png" alt="extensions" width="20px">. Click this icon, search for the `Remote - SSH` extension, and click install.

<img src="https://github.com/vaseygin/HPCC_and_VSCode/blob/main/Screenshots/remote_ssh.png" alt="ssh_extension" width="100%">

Now go up to the top bar in VSCode, click `Terminal`, and then `New Terminal`. This will open a terminal at the bottom of the screen. This terminal currently has access to your local computer, and not the HPCC.

<img src="https://github.com/vaseygin/HPCC_and_VSCode/blob/main/Screenshots/local_terminal.png" alt="local_terminal" width="100%">

### Setting up to Access the HPCC

In the terminal, type the below commands. This tutorial will not be covering the details of these commands, but they are important for making access to the HPCC easy.

```
cd ~
mkdir -p .ssh
cd .ssh
ssh-keygen -t rsa -b 4096
```
You will be prompted for a file name and password, but just press enter at both of these prompts. This will result in a file named `id_rsa.pub`. Type `cat id_rsa.pub` into the terminal. The output should be `ssh-rsa` followed by a bunch of characters and ending with something like `username@computer_name`.

Now using the OnDemand terminal you opened previously, enter the following commands.

```
cd ~/.ssh
vim authorized_keys
```

Now type `i`. Then go back to the VSCode terminal, and drag your mouse and right click to copy the output of the `cat id_rsa.pub` command. Now go back to the OnDemand terminal and right click to paste that string of characters. Then type `esc`, then `:wq` and hit enter. You should now be back in the VSCode terminal where you started.

In the bottom left of the VSCode window should be a small blue square that when you hover over it it says `Open a Remote Window`. Click this and a menu bar will open at the top of the screen. In this menu, click `Connect to Host`, then `Configure SHH Hosts...`. If you are asked to select a file after this, click the first one called `config`. This will open a file in the VSCode editor.

In this file, place the following text, and be sure to insert your username in the correct place!

```
Host hpcc.msu.edu
    HostName hpcc.msu.edu
    ForwardAgent yes
    ForwardX11 yes
    ForwardX11Trusted yes
    User USERNAME
    IdentityFile ~/.ssh/id_rsa
  
Host dev-intel18
    ProxyJump hpcc.msu.edu
    PubkeyAuthentication yes
    User USERNAME
    IdentityFile ~/.ssh/id_rsa
```

You can now save this file and close it.

The following links to various components of the HPCC documentation provide more detail on this proces:
 * [Connecting using VS Code](https://docs.icer.msu.edu/Connect_over_SSH_with_VS_Code/)
 * 
 * [Proxy Jumps](https://docs.icer.msu.edu/An_SSH_tunneling_via_multiple_hops/#using-proxyjump)
 * [Using ssh keys](https://docs.icer.msu.edu/SSH_Key-Based_Authentication/)

### Access the HPCC

Everything above this section on VSCode is single time setup and does not need to be repeated. Now to actually access the HPCC, click the blue icon at the bottom of the screen again and select `Connect to Host`. Now you should see two hosts listed as options: `hpcc.msu.edu` and `dev-intel18`.

Select `dev-intel18` and a new window will open. This new window may take a moment to load, but this window is accessing the HPCC just like through OnDemand! Below is a side by side of an example of how various components look for a local VSCode window versus a remote one. Note yours may look slightly different depending on whether you are using a Mac or a Windows computer.

|     | Local Window  | Remote (HPCC) Window|
| --- | ------------- | ------------- |
| Lower Left Corner | <img src="https://github.com/vaseygin/HPCC_and_VSCode/blob/main/Screenshots/local_corner.png" alt="local_corner">  |  <img src="https://github.com/vaseygin/HPCC_and_VSCode/blob/main/Screenshots/remote_corner.png" alt="remote_corner">  |
| Terminal | <img src="https://github.com/vaseygin/HPCC_and_VSCode/blob/main/Screenshots/local_terminal_zoom.png" alt="local_terminal">  |  <img src="https://github.com/vaseygin/HPCC_and_VSCode/blob/main/Screenshots/remote_terminal.png" alt="remote_terminal">  |

Opening a terminal in the remote HPCC window will be equivalent to the terminal you opened through OnDemand!

The nice thing about VSCode is you can have a file browser, editor, and terminal for the HPCC all in once place. If you go to the top icon in the left bar of your remote HPCC VSCode window (labeled `Explorer` if you hover your mouse over it), you can click it, click `Open Folder` then select a folder you would like to look at. You can then click on files in the file browser on the left to open them in the VSCode editor.

[Next: Terminal and Bash](02_Terminal_and_Bash)