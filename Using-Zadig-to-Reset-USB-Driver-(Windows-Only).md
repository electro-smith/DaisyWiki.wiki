When flashing programs over USB on Windows, it may occasionally be necessary to reset your USB driver to the correct setting.

You can use the free program Zadig to accomplish this process.

- To begin, [download Zadig here.](https://zadig.akeo.ie/) Use the most recent version.

- Launch Zadig and put the Daisy into bootloader mode by holding the BOOT button down, and then pressing the RESET button.

- Click the Options menu in Zadig and select "List All Devices."

![](https://github.com/electro-smith/DaisyWiki/blob/master/resources/Zadig_Screenshot_1.png)

- In the drop down menu inside the main window, select "DFU in FS mode," followed by selecting "WinUSB" in the target driver box.

Note: Do not worry if the box on the left displays "(NONE)" instead of "libusb0" like in the following screenshot.

![](https://github.com/electro-smith/DaisyWiki/blob/master/resources/Zadig_Screenshot_2.png)

- Click "Replace Driver." Zadig will update to the appropriate driver to flash Daisy.