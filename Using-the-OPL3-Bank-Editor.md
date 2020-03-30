The OPL3 Bank Editor by Wohlstand is a great tool to experiment with the register settings of the OPL2 chip. You can define your own instruments, import instrument banks from games, export your own instruments and use them in your synth code with the Arduino OPL2 library. The OPL3 Bank Editor has support for the OPL2 Audio Board that allows you to use a real OPL2 as a playback device instead of an emulated one. Also the OPL3 Bank Editor comes with a lot of example instruments banks that allow you to start playing with the synthesizer within minutes!

The OPL3 Bank Editor can be downloaded from [Wohlstand's Github page](https://github.com/Wohlstand/OPL3BankEditor#download). You will need one of the 'Fresh dev builds' for OPL2 Audio Board support.

## Setup
To configure the OPL3 Bank Editor for use with the OPL2 Audio Board:
1. Load the _SerialPassthrough_ example sketch on your Arduino or dev board of choice. The sketch can be found under the _File_ 🡒 _Examples_ 🡒 _Arduino OPL2_ menu.
2. Start the OPL3 Bank Editor (use administrator rights).
3. Click the _Settings_ menu and select _Choose chip emulator_ 🡒 _Serial port OPL interface_.
4. Again open the _Settings_ menu and select _Hardware OPL..._
5. In the dialog that opens select the serial port of your Arduino that has the OPL2 Audio Board connected.
6. The baud rate should be set to 115200.
7. Set the protocol to 'Arduino OPL2'.

## Usage
After setting up the editor you can load one of the instrument banks that comes with the editor and try the instruments out by selecting an instrument from the list on the left hand side and clicking on the piano keys, or plessing keys on your keyboard.

The OPL3 Bank Editor is built to support both OPL2 and OPL3 chips. Since the OPL2 Audio Board is using an OPL2 chip you can only use the top operators: Carrier 1 and Modulator 1. You can disable the two additional operators of the OPL3 by unchecking the _Enable 4-operator_ checkbox.