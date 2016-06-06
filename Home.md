**Description**

The UE4 Starter Script was designed to assist game developers and hobbyists speed up the process of setting up a new Unreal Engine 4 project with additional features and content to help them get started on a large open world with a local virtual machine running CentOS Linux to be used as a multiplayer server.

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

3. Copy and paste the following into the Git Bash prompt and hit Enter:

`git clone https://github.com/mach7monkey/ue4starter.git && ./ue4starter/generate.sh`

***

**Advanced Instructions**

Do steps 1 and 2 from the general instructions above but just clone the repository and then modify the generate.sh file to your liking before you execute it.

