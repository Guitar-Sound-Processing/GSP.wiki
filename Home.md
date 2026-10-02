# Welcome to the GSP wiki!

## Multi-Effect Guitar Sound Processing

### 1. Overview

<p align="center"><img src="https://raw.githubusercontent.com/Guitar-Sound-Processing/GSP/master/resources/gsp_periph.jpg" alt="GSP Peripherals"></p>

The Guitar Sound Processing (GSP) is a multi-effect platform suited to stage performance, based on [Electrosmith Daisy Seed](https://electro-smith.com/products/daisy-seed). Its main highlights are:

  -	Easy using and easy effect setup changing
  -	Configurable effect sequence
  -	Chain sequences and setup stored in non-volatile memory
  -	Minimum lag time (latency)
  -	CD audio quality
  -	Wireless support for effect switchings, volume and configuration 

GSP can be configured by commands in ASCII format through serial lines or USB. To accomplish for the minimum lag time, all the effects process audio signal in real time. CD audio quality means that the adopted sampling rate is equal or greater than 44.1 kHz, which restricts the lag time to less than 0.03 ms. Wireless communication can be established by interfacing the Daisy Seed (DS) with any external device by serial line (UART), like [ESP32 WROVER or WROOM](https://www.espressif.com/en/products/socs/esp32) modules, or any [Arduino](https://www.arduino.cc/). These devices may also incorporate Blue Tooth, Wireless (IOT), and Flash SSD support for effect preset storage. Additional peripherals can also be attached, like [nRF24L01](https://howtomechatronics.com/tutorials/arduino/arduino-wireless-communication-nrf24l01-tutorial/) modules, for example, to provide wireless interfaces with expression pedals.

### 2. GSP Driver

GSP comprises hardware and software. The GSP Driver is composed by an [ElectroSmith Daisy Seed](https://electro-smith.com/products/daisy-seed) board, and a customized electronics. The software is based on [libDaisy](https://electro-smith.github.io/libDaisy/index.html) library. Figure above shows the expected GSP connections available for peripheral interfaces. The GSP Driver shall receive configuration commands coming from a PC computer through USB line, WiFi or Blue Tooth (BT), as well as from smartphones with BT, or a customized GSP console (yet to be developed) connected by USB line or BT. Action pedals (potentiometer or any variable voltage source) shall be directly attached to GSP Driver, or by Blue Tooth interfaces. 

Next figure shows the GSP internal block. The input signal from guitar is conditioned by an analog electronics that amplifies the signal and applies an analogue compressor before being sent to ADC converter of Daisy Seed. After being processed the signal is delivered back to the electronics for amplification and analog expander. DS communicates with an External Device by two serial lines: one to send and to receive commands and other to receive expression pedal data. The external device can be a ESP32, for instance, which provides direct access to BT drivers or any microcomputer such as Arduino. They can interface with nRF24L01 module to receive wireless data from expression pedals. They must have a microprocessor with nRF24L01 incorporated to process and send potentiometer data to GSP. The multi-effect GSP can also be commanded by USB either through DS (except for stored configurations) or a customized peripheral, yet to be developed. The effects setup and chain configuration are stored in SSD in the External Device. Here the name “chain” will be used to indicate the effect sequence order, sometimes also named as signal path, pedal board, or guitar rig. 

<p align="center"><img src="https://raw.githubusercontent.com/Guitar-Sound-Processing/GSP/master/resources/ds_interfaces.jpg" alt="DS Interfaces" width="500"></p>

### 3. Software Modules

Not all the configuration or setup commands are rendered on Daisy Seed. In fact, due to flash memory savings, DS does not store any kind of configuration; it only interprets the Effects and Chain Commands, as can be seen in next figure. Some external device, like Arduino or ESP32, with support to SSD memory, are required to store and retrieve the effects and chain configurations from previously data written on flash, besides stored effect setups. The external device shall provide also wireless communication with the application software running on a PC or Smart Phone, and serial link to DS to send Chain Profiles and Effect Commands. Also, as the figure shows, another device with proper software application is needed to handle high level setups and to provide easy human interface. The application will handle several Playlists, which are collection of Songs, which, in turn, are collections of Chains (normally just one, but sometimes two or more). Chains are collections of Effects (like Chorus, Phaser, etc.) and effect setups (Presets), which store any effect configuration. The number of members in each level is limited only by the memory available on the application software. Once programmed, it is just a matter of selecting the desired Playlist, and, following that, just a click to change the Song. All the Chain and Effect configurations will be automatically uploaded seamless on Daisy Seed, including Volume and Expression pedal.

<p align="center"><img src="https://raw.githubusercontent.com/Guitar-Sound-Processing/GSP/master/resources/gsp_arquit.png" alt="GSP Architecture"></p>

GSP has several software modules. These modules can be selected to achieve a desired solution or configuration. For instance, there are modules to provide interpreted commands for chain configuration, or to print and to read console commands. The modules are grouped in

  -	[GSP Command Decoder](https://github.com/Guitar-Sound-Processing/GSP/blob/main/gsp_daisy/Commands.md)
  -	[GSP Main Loop](https://github.com/Guitar-Sound-Processing/GSP/blob/main/gsp_daisy/MainLoop.md)
  -	[Action Potentiometer modules](https://github.com/Guitar-Sound-Processing/GSP/blob/main/gsp_daisy/ExprPedal.md)
  -	[Chain Configuration](https://github.com/Guitar-Sound-Processing/GSP/blob/main/gsp_daisy/Chain.md)

The Command Decoder read and interpret user commands to setup the effects and chains. Main Loop comprises coding to each effect in the chain. It has the main loop that provides ADC readings and DAC writings (from Daisy Seed libraries), as well as initialization of software modules and hardware. Action Potentiometer modules provide Expression Pedal linkage to some effects, while Chain Configuration consists in modules to include, exclude and change position of any effect on current Chain. All these modules run on Daisy Seed only.

### 3. Hardware Modules

GSP provides PCB layout for anyone who aims to build his own multi-effect platform. Current version of GSP is based in four small footprint boards:

- [Daisy Seed Shield](https://github.com/Guitar-Sound-Processing/GSP/blob/main/hardware/GSP_boards.md)
- [Driver Board](https://github.com/Guitar-Sound-Processing/GSP/blob/main/hardware/GSP_boards.md)
- [ESP32 Shield](https://github.com/Guitar-Sound-Processing/GSP/blob/main/hardware/GSP_boards.md)
- [Input and Output Board](https://github.com/Guitar-Sound-Processing/GSP/blob/main/hardware/GSP_boards.md)

### 4. Application Software

GPS can be easily configured by commands sent to Daisy Seed through Bluetooth by any smartphone with the Android GSP app. You can find additional information and a user's guide in [this page](https://github.com/Guitar-Sound-Processing/GSP/blob/main/gsp_application/app.md). Source code is also available. If you need the apk file, send an email to guitar.sound.processing@gmail.com. 
