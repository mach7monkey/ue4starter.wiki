**Description**

The UE4 Starter Script was designed to assist game developers and hobbyists speed up the process of setting up a new Unreal Engine 4 project with additional features and content to help them get started on a large open world with a local virtual machine running CentOS Linux to be used as a multiplayer server.

The idea is to give you a head start to work with during development and beta testing that can easily be scaled and migrated to a more powerful server when your ready for production, or to just have something to help you learn how all of these techniques are accomplished.

***

**Getting Started**

This will create a Linux virtual machine with 2 CPUs and 4GB of memory and you'll need roughly 10GB of free disk space for the server and the project files so make sure you have a system that can handle it.

You should already have Unreal Engine 4 installed and Visual Studio 2015 configured with the Clang Cross Tool Chain  for compiling a Linux Game Server (link to instructions below). 

***

**Prerequisites**
* Windows 7/8/10
* Visual Studio 2015
* Clang 3.5.0 (https://wiki.unrealengine.com/Compiling_For_Linux)
* VirtualBox 5.0.20 (https://www.virtualbox.org/wiki/Downloads)
* Unreal Engine 4.12
* Git Bash (included with the Git client https://git-scm.com/downloads)

_NOTE: Specific versions provided at time of writing. I'll try to keep this updated but your mileage may vary._

***

**General Instructions**

1. Create a new Unreal Engine C++ project on a disk with at least ~10GB free space.

2. Using Windows File Explorer, locate the directory of your newly created project, right-click on it and choose "Git Bash Here".

3. Copy and paste the following into the Git Bash prompt and hit [Enter]:

`git clone https://github.com/mach7monkey/ue4starter.git && ./ue4starter/generate.sh`

***

**Advanced Instructions**

Do steps 1 and 2 from the general instructions above but just clone the repository and then modify the generate.sh file to your liking before you execute it.

*** 

**Post-Installation**

To start your UE4 game server, navigate to your project folder with Windows File Explorer, right-click and choose "Git Bash Here".  Then type, `ue4server start` and hit [Enter] on the command line. 

Once your server is up and running, you can start your game client by typing `ue4client start` and hitting [Enter]. 

To stop your UE4 game server, type `ue4server stop` on the command line and hit [Enter].

After making changes and saving and building your project, you can use the command `ue4server cook` and your game server will be cooked and deployed to your virtual machine automatically.

***

**Virtual Machine Management**

_IMPORTANT! Change your password!_

Be sure to change your password as soon as your server has completed installation. To do so you'll need to ssh to it by typing `ssh ue4server` from the Git Bash command line.  Once your logged in, type `passwd` and hit [Enter] and follow the instructions to change your password.  As long as you're able to connect with Git Bash using your ssh keys, you should never have to use your password or log into your virtual machine directly, but it's good to be able to just in case something goes wrong.

_IMPORTANT! Keep your virtual machine updated!_

You should periodically keep your CentOS operating system updated.  To do so, navigate to your UE4 project folder in Windows File Explorer, right-click and select `Git Bash Here` from the menu, then type `ue4server update` and hit [Enter].  

More advanced users may simply ssh to the server via Git Bash using `ssh ue4server` and `sudo yum update -y`. 

Your ssh server has been configured to only allow ssh private/public key authentication (no passwords) and you're the only one with a key. If you lose your ssh keys and are unable to log into your virtual machine from Git Bash, you'll need to create new keys using the `ssh-keygen -t rsa` command, and then copy the newly generated id_rsa file into the ~/.ssh folder of your Windows host machine and append the id_rsa.pub file to the ~/.ssh/authorized_keys file on your virtual machine. Make sure the permissions are read-only on both files by typing `chmod 600 ~/.ssh/id_rsa*`.

***

**Credits**

The Ocean plugin and Third Person blueprint were provided by the great people of the Ocean Project:

https://github.com/UE4-OceanProject/OceanProject


The solarized color scheme was designed by Ethan Schoonover. More info here:

http://ethanschoonover.com/solarized


dir_colors was found here:

https://github.com/seebi/dircolors-solarized/blob/master/dircolors.ansi-dark


The vim solarized color scheme was found here:

https://github.com/altercation/vim-colors-solarized/blob/master/colors/solarized.vim


I learned various other tricks and techniques from all over the web and I apologize if I'm leaving anyone out but it's hard to remember everything at my age. Please hit me if you feel left out and I'll remedy it as swiftly as possible.
