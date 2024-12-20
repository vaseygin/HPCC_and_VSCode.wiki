The information presented here assumes you are following along on MSU's [High Performance Computing Center (HPCC)](https://icer.msu.edu/for-hpcc-users). There are a few ways to access the HPCC system, many of which are documented [here](https://docs.icer.msu.edu/accessHPCC_overview/). Below are two possible methods. Accessing through [OnDemand](https://ondemand.hpcc.msu.edu/pun/sys/dashboard/) is a nice quick way to get started, but using [Visual Studio Code (VS Code)](https://code.visualstudio.com/) can also be incredibly useful. This section will walk through how to access a terminal environment using each method.

## Using OnDemand
OnDemand is a browser based service through MSU that lets you access the HPCC and many of its available software. To access OnDemand, use this link: [https://ondemand.hpcc.msu.edu/pun/sys/dashboard/](https://ondemand.hpcc.msu.edu/pun/sys/dashboard/). You will need to login using your MSU credentials, but it will take you to the below page

<img src="https://github.com/vaseygin/HPCC_and_VSCode/blob/main/Screenshots/OnDemand_home.png" alt="OnDemand_home" width="50%">

Clicking on the `>_ Development Nodes` tab at the top of the screen will provide a list of available resources you can access. The names correspond to the hardware available, but for the sake of this tutorial let's go ahead and access the `dev-intel18` nodes. Clicking on this name will open a terminal in a new tab.

<img src="https://github.com/vaseygin/HPCC_and_VSCode/blob/main/Screenshots/dev-intel18.png" alt="dev-intel18" width="50%">

This terminal is running on the HPCC and has access to your HPCC filesystem, not your local files on your computer.

## Using VSCode
An alternative to using OnDemand is to install VSCode on your local computer. VSCode can be installed from the official website [here](https://code.visualstudio.com/). Download and follow the installation instructions.

Open VSCode and it should look something like this. You may have slightly fewer icons than in the screenshot below, but that's ok.

<img src="https://github.com/vaseygin/HPCC_and_VSCode/blob/main/Screenshots/VSCode_home.png" alt="VSCode" width="50%">

On the left side of the screen is the extension icon <img src="https://github.com/vaseygin/HPCC_and_VSCode/blob/main/Screenshots/extensions_icon.png" alt="extensions" width="20px">. Click this icon, search for the `Remote - SSH` extension, and click install.

<img src="https://github.com/vaseygin/HPCC_and_VSCode/blob/main/Screenshots/ssh_extension.png" alt="ssh_extension" width="50%">

