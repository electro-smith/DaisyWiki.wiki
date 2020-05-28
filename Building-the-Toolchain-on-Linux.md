## Linux

#### Make
On most Linux systems make is installed by default. However, if it is not already on your machine, here are instructions for installing on Debian/Ubuntu.

In a terminal application paste the following into your command prompt:

```
sudo apt-get install build-essential
```

#### ARM Toolchain
Download and install the [GNU Embedded Toolchain for Arm.](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads)

Once downloaded, extract the folder from the .tar file, and move it to a destination of your choice for example, `~/Developer/`

Once the file is moved, open up your bashrc file (located at `~/.bashrc`), and add the following lines:

```
ARMGCCPATH=~/Developer/gcc-arm-none-eabi-9-2019-q4-major/bin
export PATH=$ARMGCCPATH:$PATH
```

restart your terminal, or run `source ~/.bashrc` before trying to compile the libraries or the examples.