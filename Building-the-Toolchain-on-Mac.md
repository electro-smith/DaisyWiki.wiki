## Mac

#### Make
If you have Xcode installed, there is a chance that Make already exists on your system. You can test this by opening Terminal and typing `make`.

On some versions of OSX, when you type `make` into Terminal, it will prompt you to install it if it is not already installed.

Alternatively, you can download the Command Line Tools package [here](https://developer.apple.com/download/more/) when you install Xcode, or use [Homebrew](https://brew.sh/) to install it.

#### ARM Toolchain

Download and install the [GNU Embedded Toolchain for Arm.](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads)

Once downloaded, extract the folder from the .tar file, and move it to a destination of your choice for example, `~/Documents/`

Once the file is moved, open up your bash_profile file (located at `~/.bash_profile`).

To find your bash_profile, go to your home profile folder in finder (/Users/yourname/) and then press `cmd+shift+.`(command+shift+period) this will reveal hidden files. You can use the same key command to hide hidden files. If `.bash_profile` doesn't exist you can create a new text file with that name using TextEdit.

If you're creating the new file on Mac using TextEdit, make sure of the following:
- Add the text in the code box below to the file, replacing the path with the location where you put the gcc-arm-none-eabi folder:
```
ARMGCCPATH=~/Documents/gcc-arm-none-eabi-9-2019-q4-major/bin
export PATH=$ARMGCCPATH:$PATH
```
- Format the file as plain text (Format->Change To Plain text) or `Cmd+Shift+T`
- Save the file to your home directory (/Users/yourname/.bash_profile)
- In order to view the "Save As" option in TextEdit you will need to hold down the alt key after selecting File
- When saving, uncheck the box that says "if no extension is provided, use ".txt"
- If there is a .txt extension on the file you will need to remove it. You can see/edit all file extensions by going to Finder->Preferences->Advanced and checking 'Show all filename extensions'

Restart your terminal, or run `source ~/.bash_profile` before trying to compile the libraries or the examples.

#### dfu-util
Download [dfu-util.](https://sourceforge.net/projects/dfu-util/)

Once downloaded, extract the folder from the .tar file, and move it to a destination of your choice for example, `~/Documents/`

You will need to add the path to your .bash_profile. You can use the same instructions as above for the ARM Toolchain, but adding the following text to the .bash_profile file:
```
DFUUTILPATH=~/Documents/DFU-UTIL-0.9/bin
export PATH=$DFUUTILPATH:$PATH
```
