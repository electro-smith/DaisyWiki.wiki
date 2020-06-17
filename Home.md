# Welcome to the Daisy Wiki!

# First Steps

If you want to jump straight into flashing examples and making some sound, you can use [our web programmer](https://electro-smith.github.io/Programmer/) to upload compiled programs straight to your Daisy without any additional software. 

**Note**: You must be using Google Chrome as your browser. Instructions are on the page. 

Otherwise, if you're interested in writing some code, follow our [Getting Started Wiki page.](https://github.com/electro-smith/DaisyWiki/wiki/1.-Getting-Started) If you plan on using Arduino, follow the [Getting Started Arduino edition.](https://github.com/electro-smith/DaisyWiki/wiki/1a.-Getting-Started-(Arduino-Edition))

Our Getting Started guides will walk you through the process of installing the toolchain and flashing your first Daisy program!

# Firmware Development

Our Daisy code libraries are live on GitHub and ready to help you build projects quickly. The libraries consist of the following:

- [DaisySP](https://github.com/electro-smith/DaisySP) is a DSP library specifically tailored for the Daisy environment. Browse the [reference documentation](https://electro-smith.github.io/DaisySP/index.html) and check out the [examples folder](https://github.com/electro-smith/DaisySP/tree/master/examples)

- [libDaisy ](https://github.com/electro-smith/libDaisy) is a hardware abstraction library which provides easy access to things such as ADC reads, GPIO, MIDI drivers, and more. Browse the [reference documentation](https://github.com/electro-smith/libDaisy/blob/master/doc/libdaisy_reference.pdf)

- [DaisyExamples](https://github.com/electro-smith/DaisyExamples) is home to all of our example programs and circuits for the Daisy platform and associated hardware

- [ArduinoAudio](https://github.com/electro-smith/ArduinoAudio) is an Arduino library for the Daisy platform and provides access to the audio callback, codec configuration, and more

- [ArduinoDaisySP](https://github.com/electro-smith/ArduinoDaisySP) is a wrapper for our DaisySP DSP library

- [Web Programmer](https://electro-smith.github.io/Programmer/) is an online tool capable of flashing precompiled binaries to your Daisy device using a graphical interface. You can browse our available programs, or upload your own

# Circuit Design

The pinout diagram for the Daisy Seed is located on our [pinout wiki page.](https://github.com/electro-smith/DaisyWiki/wiki/2.-Daisy-Seed-Pinout)

To start adding your own circuits to the Daisy, you can browse our [Seed example programs](https://github.com/electro-smith/DaisyExamples/tree/master/seed) which are each accompanied by a schematic, breadboard diagram, and Fritzing file. This is a great way to get started with basic circuit design such as audio IO, ADC inputs, using potentiometers, etc.

If you are interested in designing your own Guitar Pedals, Eurorack modules, etc., check out our [Hardware GitHub repo](https://github.com/electro-smith/Hardware) for the Daisy Seed schematic, as well as reference designs for our evaluation platforms. For each evaluation platform (Pod, Patch, Petal, Field) you will find a schematic PDF and EAGLE file located within the GitHub repo.

If you plan on designing your own PCB with the Daisy, you can find an EAGLE part in our [Electrosmith EAGLE Library.](https://www.electro-smith.com/eagle-library)

# Connect with the Community

- Learn, share, and discuss in the [Daisy forum](https://forum.electro-smith.com/)
- Join the Slack workspace - shoot us an email at hello(at)electro-smith(dot)com to receive an invitation
- Help improve the forum by [submitting feedback here](https://forum.electro-smith.com/c/site-feedback/2)

# Support

Please bear in mind we are actively working on the entire Daisy ecosystem. Check back often as things are being added all the time. And if you experience any documentation that is tough to understand, or functionality that is missing or working incorrectly, please let us know!

Here are ways to get support and provide feedback:

- Check to see if there is an existing topic in our [Daisy Forum](https://forum.electro-smith.com/) which addresses your issue. If there isn't one already, feel free to make one! 

- Make an issue on one [our GitHub repos](https://github.com/electro-smith) which best corresponds to your question