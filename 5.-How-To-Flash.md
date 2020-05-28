You can upload firmware to the Daisy Seed over USB, or JTAG using an appropriate programmer. 

Flashing over USB requires pressing the boot and reset buttons on the Daisy, while JTAG requires some additional hardware such as an ST Link programmer. 

If you are flashing very frequently, JTAG is the most convenient option. If you are just flashing new firmware periodically, USB should suffice. 

## Programming Over USB

### Hardware Requirements

- Micro USB cable

### Software Requirements

- [dfu-util](http://dfu-util.sourceforge.net/index.html) - Device Firmware Upgrade Utilities. Install via a package manager, or follow links to binaries for Windows, etc.

- [7-zip -- Archiver](https://www.7-zip.org/) you may need this to extract files from archives.

- [Zadig](https://zadig.akeo.ie/) (optional) This will allow you to easily edit the driver used for the Daisy Seed without having to dive through your Operating System's device manager. 

### Instructions

- Enter DFU mode by holding both the RESET, and BOOT buttons on the Daisy Seed (Make sure the Daisy is powered during this process). 

- Now, let go of <em>just</em> the RESET button. This will cause the chip to reset into the system bootloader. 

- Release the BOOT button.

- Now you can run `make program-dfu` from any example folder. You will see a short Download Progress bar appear in your terminal.

- Once it says "File downloaded successfully" press the reset button to reboot the device, and your new firmware should be running on the Daisy. 

### Errata

- "Error sending dfu abort request" will always output, even if the flash was successful. You can disregard this. 
- The second press of reset should not be necessary, and we're working on adding some code that generates a proper reset over USB since dfu-util seems to do it improperly (I believe this has been fixed in the stm32-duino project).

## Programming Over JTAG / ST-Link

### Hardware Requirements

- [ST-Link](https://www.mouser.com/ProductDetail/STMicroelectronics/ST-LINK-V2?qs=sGAEpiMZZMu3sxpa5v1qrqPIYHPyeOmOUBuCAg6HF1c%3D), or comparable programmer and a [2x10 mini adapter](https://www.mouser.com/ProductDetail/Olimex-Ltd/ARM-JTAG-20-10?qs=%2Fha2pyFaduimZ3uNdhcul1TKdFseYHCwn8utVVzKdZk85XwbGkysHA%3D%3D). If you're using the ST-Link, connect the IDC cable with the redstripe facing up toward the white stripe on the 2x10 male connector on the top of the Daisy Seed.

### Software Requirements

- [openocd](http://openocd.org/) - "Open On-Chip Debugger" for connecting to, programming, and debugging embedded hardware via JTAG, and other protocols. You can install via your favorite package manager, or follow links for Windows.

### Instructions

- Run `make program` from any of the examples' folders and it will program the Daisy via JTAG through openocd.