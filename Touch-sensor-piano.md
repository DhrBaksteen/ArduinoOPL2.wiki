
In this project example we'll be using two 12-key touch sensor breakout boards to build a little piano for the OPL2 Audio Board or the OPL3 Duo. You can use the [Adafruit MPR121 12-key capacitive touch sensor breakout board](https://learn.adafruit.com/adafruit-mpr121-12-key-capacitive-touch-sensor-breakout-tutorial/overview) or a knockoff MPR121 breakout board. 

Besides the two MPR121 breakout boards you need the following:
* OPL2 Audio Board or OPL3 Duo
* An Arduino Nano or Uno
* Some hook up wires
* A long breadboard to stick everything in

### !!! Caution !!!
Some of the Chinese touch sensor breakout boards have unpopulated resistor pads on the back to select the address. Often these are marked as 'ADD'. The two pads are connected together and connected to GND to have a default configuration for address 0x5A. So in order to be able to select a different address for the sensor you must cut the trace between the two pads, otherwise you would be creating a short when you configure the board for address 0x5B by connecting the address pin to 3.3v. Optionally you can install a 10k SMD resistor which will allow you to use the default address if you leave the address pin unconnected. If you don't install this resistor then you should always connect the address pin to either 3.3v or GND to select the sensor's address.

## Wiring
Connecting all the components of your piano is pretty straight forward, just follow these three steps:

1. Start by connecting the OPL2 Audio Board as follows
<table>
<tr><th>OPL2</th><td>VCC</td><td>GND</td><td>A0</td><td>DATA</td><td>LATCH</td><td>SHIFT</td><td>RESET</td></tr>
<tr><th>Arduino</th><td>5v</td><td>GND</td><td>9</td><td>11</td><td>10</td><td>13</td><td>8</td></tr>
</table>

2. First MPR121 breakout (left side of the keyboard)
<table>
<tr><th>MPR121</th><td>GND</td><td>ADDR</td><td>SDA</td><td>SCL</td><td>IRQ</td><td>3.3V</td><td>VIN</td></tr>
<tr><th>Arduino</th><td>GND</td><td>GND</td><td>A4</td><td>A5</td><td>Not connected</td><td>3.3v</td><td>Not connected</td></tr>
</table>

3. Second MPR121 breakout (right side of the keyboard)
<table>
<tr><th>MPR121</th><td>GND</td><td>ADDR</td><td>SDA</td><td>SCL</td><td>IRQ</td><td>3.3V</td><td>VIN</td></tr>
<tr><th>Arduino</th><td>GND</td><th>3.3v</th><td>A4</td><td>A5</td><td>Not connected</td><td>3.3v</td><td>Not connected</td></tr>
</table>


## Code
For this project you need to install the [Adafruit_MRP121 library](https://learn.adafruit.com/adafruit-mpr121-12-key-capacitive-touch-sensor-breakout-tutorial/wiring#download-adafruit-mpr121-805445-4). Click the link to follow the installation instructions. After installing Copy the folowing code to and upload it to your Arduino.

```c++
#include <Wire.h>
#include <Adafruit_MPR121.h>
#include <OPL2.h>
#include <midi_instruments.h>

OPL2 opl2;
Instrument instrument;
Adafruit_MPR121 keys1;
Adafruit_MPR121 keys2;

byte usedChannels[9] = { 255, 255, 255, 255, 255, 255, 255, 255, 255 };
unsigned long keyStates = 0;
unsigned long prevKeyStates = 0;
unsigned long bitMask = 0;

void setup() {
  opl2.begin();
  keys1.begin(0x5A);
  keys2.begin(0x5B);

  // Set piano instrument for all OPL2 channels.
  instrument = opl2.loadInstrument(INSTRUMENT_PIANO1);
  for (byte i = 0; i < opl2.getNumChannels(); i ++) {
    opl2.setInstrument(i, instrument);
  }
}


void loop() {
  keyStates = keys2.touched();
  keyStates = (keyStates << 12) + keys1.touched();

  bitMask = 1;
  for (byte i = 0; i < 24; i ++) {
    // Key pressed?
    if ((keyStates & bitMask) && !(prevKeyStates & bitMask)) {
      playNote(i);
    }

    // Key released?
    if (!(keyStates & bitMask) && (prevKeyStates & bitMask)) {
      stopNote(i);
    }

    bitMask <<= 1;
  }

  prevKeyStates = keyStates;
  delay(20);
}


void playNote(byte key) {
  byte note = NOTE_F + key;
  byte octave = 3 + (note / 12);
  note = note % 12;
  
  for (byte i = 0; i < opl2.getNumChannels(); i ++) {
    if (usedChannels[i] == 255) {
      usedChannels[i] = key;
      opl2.playNote(i, octave, note);
      break;
    }
  }
}


void stopNote(byte key) {
  for (byte i = 0; i < opl2.getNumChannels(); i ++) {
    if (usedChannels[i] == key) {
      usedChannels[i] = 255;
      opl2.setKeyOn(i, false);
      break;  
    }
  }
}

```


## Finishing the project
After uploading the code touch some of the pins of the MPR121 breakout boards.

When you tried the example it probably sounded like you were pressing with your whole hand on a piano keyboard. Your fingers are much too thick to reliably press the tiny keys on your piano. To finish off this project you can build your own keyboard from a piece of cardboard and some paperclips or metal thumbtacks. Attach wires from the headers of the touch sensor boards to the thumbtacks and push them into the cardboard to create the piano keys.

You can take your piano to the next level by adding some buttons and modifying the code. For example you can change between different instruments when you press a button, change octave or maybe play some special effects. Use your imagination!