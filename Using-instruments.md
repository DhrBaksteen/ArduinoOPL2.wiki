# Work in progress...

The OPL2 library contains a number of handy functions to load and create your own instruments.

## Preset Instrument Definitions
The library comes with four header files that contain raw instrument definitions:
1. instruments.h - Standard Adlib instruments (these are not ordered by MIDI instrument number!)
1. midi_instruments.h - Midi instrument definitions from The Fat Man that are used in many DOS games 
1. midi_drums.h - Midi drum instrument definitions from Tha Fat Man
1. midi_instruments_win31.h - Midi instrument definitions from the Windows 3.1 SoundBlaster driver (experimental)

When you import these instruments into your Arduino code they will be stored in program memory to leave more RAM for your sketch. This means however that they are read-only; you cannot alter them.

The instrument data is based on the [Adlib instrument bank format](http://www.shikadi.net/moddingwiki/AdLib_Instrument_Format) with a few exceptions. Instrument data is defined as follows, where each value is represented as a single byte in the array.
|Operator|Base register|Description|
|---|---|---|
|-|-|Instrument type (see below)|
|1|`0x20`|Tremolo(1) / Vibrato(1) / Sustain(1) / KSR(1) / Frequency multiplier (4)|
|1|`0x40`|Key scale level(2) / Output level(6)|
|1|`0x60`|Attack(4) / Decay(4)|
|1|`0x80`|Sustain(4) / Release(4)|
|1|`0xE0`|Undefined(5) / Waveform(3)|
|-|`0xC0`|Undefined(4) / Modulation feedback factor(3) / Synth type(1)|
|2|`0x20`|Tremolo(1) / Vibrato(1) / Sustain(1) / KSR(1) / Frequency multiplier (4)|
|2|`0x40`|Key scale level(2) / Output level(6)|
|2|`0x60`|Attack(4) / Decay(4)|
|2|`0x80`|Sustain(4) / Release(4)|
|2|`0xE0`|Undefined(5) / Waveform(3)|

In the descriptions above the number between braces shows the number of bits taken by the setting starting at bit 7 on the left to bit 0.

### Instrument Type
The instrument type is set to one of the following values:
* `0x00` - Normal melodic instrument
* `0x06` - Bass drum
* `0x07` - Snare drum
* `0x08` - Tom tom
* `0x09` - Cymbal
* `0x10` - Hi-hat

The non-zero ones can only be used when the OPL2 is set to percussive mode with `setPercussion(true)`. Since in percussive mode drum channels are fixed, it means that drum instruments will always be loaded to fixed operators. In the instrument definition only the first 7 bytes (operator 1) are set for drum instruments, the other values are ignored and set to `0x00`. Notice that also when a drum instrument will be loaded into the registers of operator 2 the instrument definition will put the data in operator 1!


### `Instrument loadInstrument(const unsigned char *instrument, bool fromProgmem = INSTRUMENT_DATA_PROGMEM)`
This function loads a 12-byte array containing instrument data in the format we've seen above. It returns an `Instrument` object that can then be assigned to one or more OPL2 channels.

Parameters:
* `instrument` - A pointer to the instrument data array as defined above. On Arduino / Teensy this can either be in progmem or SRAM
* `fromProgmem` - An optional boolean that tells the library whether to load the instrument from progmem (`true` or `INSTRUMENT_DATA_PROGMEM`) or from SRAM (`false` or `INSTRUMENT_SRAM`). When omitted the instrument will be loaded from progmem.

