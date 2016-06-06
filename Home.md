_NOTE: Specific versions provided at time of writing. I'll try to keep this updated but your mileage may vary._

**Requirements**
***
* Windows 7/8/10
* Visual Studio 2015
* Clang 3.5.0 (https://wiki.unrealengine.com/Compiling_For_Linux)
* [VirtualBox 5.0.20](http://download.virtualbox.org/virtualbox/5.0.20/VirtualBox-5.0.20-106931-Win.exe)
* Unreal Engine 4 (4.12 at the time of this writing)
* Git Bash (included with the Git client https://git-scm.com/downloads)


**Instructions**
***
1. Create a new Unreal Engine C++ project on a disk with at least ~10GB free space.

2. Using Windows File Explorer, locate the directory of your project, right-click on it and choose "Git Bash Here"

3. Copy and paste the following into the Git Bash prompt and hit Enter:

`git clone https://github.com/mach7monkey/ue4starter.git && ./ue4starter/generate.sh`
