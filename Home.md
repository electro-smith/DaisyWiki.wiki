## Welcome to the Daisy Ecosystem! 

This will walk you through the process of getting started with the Daisy.

If you plan on using Arduino, check out [Getting Started in Arduino.](https://github.com/electro-smith/DaisyWiki/wiki/1a.-Getting-Started-(Arduino-Edition)) 

### Steps

[1. Upload an Example Program](#1-upload-an-example-program)

[2. Make Some Sound](#2-make-some-sound)

[3. Next Steps](#3-next-steps)

## 1. Upload an Example Program
First we're going to upload an example program to your Daisy hardware using our [Web Programmer](https://electro-smith.github.io/Programmer/) tool. 

In order to use this tool you will need the following:
- [Google Chrome](https://www.google.com/chrome/?brand=CHBD&gclid=EAIaIQobChMIg8r2_d6W6gIVZRh9Ch1QQwC0EAAYASAAEgLw_vD_BwE&gclsrc=aw.ds) web browser (version 61 or newer)
- [Daisy Hardware](https://www.electro-smith.com/daisy/)
- [Micro USB Cable](https://www.electro-smith.com/daisy/micro-usb-cable)

**Here are the steps for uploading a program to the Daisy:**

- In a Chrome browser window, navigate to the [Electrosmith Web Programmer](https://electro-smith.github.io/Programmer/)

- Once there, connect the [Daisy Seed](https://www.electro-smith.com/daisy/daisy) development board to your computer using a micro USB cable. (If you are using Windows you may have to reset your USB driver before proceeding. See our [Zadig wiki page](https://github.com/electro-smith/DaisyWiki/wiki/Using-Zadig-to-Reset-USB-Driver-(Windows-Only)) for full instructions.)

- Put your Daisy into flashable mode by holding down the BOOT button, and pressing the RESET button. Once you release the RESET button you can let go of the BOOT button (You'll know you performed the button combo correctly if the USER LED on your Daisy stops flashing)

- Connect Daisy as a DFU device by clicking the "Connect" button at the top of the Web Programmer page

- In the dialog box that opens, select "DFU in FS Mode" and then click "Connect"

- Use the "Platform" dropdown to choose the Daisy hardware that you will be using. For the bare Daisy development board, select "seed"

- You can now browse the available examples for your chosen device using the "Example" dropdown

- Once an example program is selected, click "Program" on the right hand side of the screen to upload the program to your Daisy

Upon a successful flash you should see the following output:
```` 
Erasing DFU device memory
Copying data from browser to DFU device
Wrote 34016 bytes
Manifesting new firmware
Done!
````

The uploaded program will now be running on your Daisy!

## 2. Make Some Sound
The function of your example program will vary based on your chosen hardware platform but the description in the web programmer will document its basic usage.
 
To dive further with the example program, navigate to the example's folder in the [DaisyExamples GitHub repo.](https://github.com/electro-smith/DaisyExamples)

There you will find the complete usage, a code snippet, and in the case of Seed examples, a breadboard diagram and schematic for the accompanying circuit. 

## 3. Next Steps

### Firmware Development

- Follow [this Wiki page](https://github.com/electro-smith/DaisyWiki/wiki/1.-Setting-Up-Your-Development-Environment) to set up your development environment. If you plan on using Arduino, check out the [Getting Started Arduino edition](https://github.com/electro-smith/DaisyWiki/wiki/1a.-Getting-Started-(Arduino-Edition)). 

- [DaisySP](https://github.com/electro-smith/DaisySP) is a DSP library specifically tailored for the Daisy environment. Browse the [reference documentation](https://electro-smith.github.io/DaisySP/index.html).

- [libDaisy](https://github.com/electro-smith/libDaisy) is a hardware abstraction library which provides easy access to things such as ADC reads, GPIO, MIDI drivers, and more. Browse the [reference documentation here](https://github.com/electro-smith/libDaisy/blob/master/doc/libdaisy_reference.pdf)

- [DaisyExamples](https://github.com/electro-smith/DaisyExamples) is home to all of our example programs and circuits for the Daisy platform and associated hardware

- [DaisyDuino](https://github.com/electro-smith/DaisyDuino) is an Arduino library for the Daisy platform and provides a configurable audio callback, DSP library, and board support for Daisy hardware

- [pd2dsy](https://github.com/electro-smith/pd2dsy) is a utility for converting Vanilla Pure Data patches to firmware that can run on the Daisy.

- [Oopsy](https://github.com/electro-smith/DaisyWiki/wiki/1e.-Getting-Started-With-Oopsy-(Gen~-Integration)) is a Max package that allows for exporting and running gen~ patches on the Daisy.

- [Web Programmer](https://electro-smith.github.io/Programmer/) is an online tool capable of flashing precompiled binaries to your Daisy device using a graphical interface. You can browse our available programs, or upload your own

### Circuit Design

- The [Daisy Seed pinout diagram](https://github.com/electro-smith/DaisyWiki/wiki/2.-Daisy-Seed-Pinout) is located on our Wiki

- To start adding your own circuits to the Daisy, you can browse our [Seed example programs](https://github.com/electro-smith/DaisyExamples/tree/master/seed) which are each accompanied by a schematic, breadboard diagram, and Fritzing file. This is a great way to get started with basic circuit design such as audio IO, ADC inputs, using potentiometers, etc.

- Check out our [Hardware GitHub repo](https://github.com/electro-smith/Hardware) for the Daisy Seed schematic, as well as reference designs for Eurorack modules, Guitar pedals, and our evaluation platforms. For each evaluation platform (Pod, Patch, Petal, Field) you will find a schematic PDF and EAGLE file located within the GitHub repo.

- If you plan on designing your own PCB for the Daisy, you can find the EAGLE part in our [Electrosmith EAGLE Library](https://www.electro-smith.com/eagle-library)

### Community and Support

Here are some ways to get support and connect with other users and developers:

- Join the [Daisy Forum](https://forum.electro-smith.com/)

- Make a [GitHub Issue](https://github.com/electro-smith) on the repo that best matches your topic

- Join the [Daisy Slack Workspace](https://join.slack.com/t/es-daisy/shared_invite/zt-f9cfm1g4-DgdCok1h1Rj4fpX90~IOww)
