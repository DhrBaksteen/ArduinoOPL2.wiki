This section describes all API functions that the OPL2 library has to offer and their effects on the YM3812 if applicable.

## playNote
Plays a note on a particular channel. This function combines the [[setKeyOn]], [[setBlock]] and [[setFNumber]] functions into a single convenient function to play a note. It disables output on the given channel, sets the block number (octave) and frequency of the note and enables channel output to trigger playing the note. 

##### Prototype
`void playNote(byte channel, byte octave, byte note)`

##### Arguments
* `channel` - The channel to play the note on [`0`, `8`]
* `octave` - The octave of the note [`0`, `7`]
* `note` - The note number [`0`, `11`] or `NOTE_C`, `NOTE_CS` throught `NOTE_B`


## setEnvelopeScaling
When enabled scale the duration of the envelope as the frequency rises.

##### Prototype
`byte setEnvelopeScaling(byte channel, byte operatorNum, bool enable)`

##### Arguments
* `channel` - Index of the channel to set envelope scaling [`0`, `8`]
* `operatorNum` - The operator for which to set envelope scaline `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`
* `enable` - Boolean value that enables envelope scaling

##### Returns
`byte` - The OPL2 register that was changed with base [`0x20`]

##### OPL2 Reference
This function alters bit 4 of registers at base address `0x20`.

##### See also
[getEnvelopeScaling](#getenvelopescaling)


## setKeyOn
Enable or disable audio output on a given channel. When a channel is enabled the attack portion of the channel envelope is triggered and the channel starts to output a tone at the set frequency that rises in volume according to the set attack rate. When disabled the release portion of the envelope is triggered that makes the note fade out at the set release rate until the channel is silent.

##### Prototype
`byte OPL2::setKeyOn(byte channel, bool keyOn)`

##### Arguments
* `channel` - Index of the channel to enable or disable [`0`, `8`]
* `keyOn` - Boolean value that enables audio output on the given channel when `true`

##### Returns
`byte` - The OPL2 register that was changed [`0xB0`, `0xB8`]

##### OPL2 Reference
This function sets or clears bit 5 of register at base `0xB0`. Note that when [[rhythm mode]] is enabled keyOn of channels 6, 7 and 8 must remain `false` as drum sounds are triggered differently.


## setMaintainSustain
Alters whether the operator's envelope should maintain sustain level. When enabled the operator will hold the output at sustain level until the release phase of the envelope is triggered by disabling [keyOn](#setkeyon) with `opl2.setKeyOn(ch, false);`. If disabled the release phase of the envelope will trigger immediately after the decay phase. Note that [keyOn](#setkeyon) must still be disabled before triggering the next note.

##### Prototype
`byte setMaintainSustain(byte channel, byte operatorNum, bool enable)`

##### Arguments
* `channel` - The channel for which to set vibrato [`0`, `8`]
* `operatorNum` - The operator for which to set vibrato `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`
* `enable` - Enables vibrato for the given operator when `true`

##### Returns
`byte` - The OPL2 register that was changed with base `0x20`.

##### Default value
After `opl2.init()` maintainSustain is `false`.

##### OPL2 reference
This function alters bit 5 of registers at base address `0x20`.


## setMultiplier
Set the harmonic for the given operator in which it will product sound or modulation in relation to the channel's frequency.

##### Prototype
`byte setMultiplier(byte channel, byte operatorNum, byte multiplier)`

##### Arguments
* `channel` - Index of the channel to set the multiplier [`0`, `8`]
* `operatorNum` - The operator for which to set the multiplier `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`
* `multiplier` - The multiplier to set for the operator:<br/>
   `0x00` - one octave below<br/>
   `0x01` - at the voice's specified frequency<br/>
   `0x02` - one octave above<br/>
   `0x03` - an octave and a fifth above<br/>
   `0x04` - two octaves above<br/>
   `0x05` - two octaves and a major third above<br/>
   `0x06` - two octaves and a fifth above<br/>
   `0x07` - two octaves and a minor seventh above<br/>
   `0x08` - three octaves above<br/>
   `0x09` - three octaves and a major second above<br/>
   `0x0A` - three octaves and a major third above<br/>
   `0x0B` - three octaves and a major third above<br/>
   `0x0C` - three octaves and a fifth above<br/>
   `0x0D` - three octaves and a fifth above<br/>
   `0x0E` - three octaves and a major seventh above<br/>
   `0x0F` - three octaves and a major seventh above<br/>


##### Returns
`byte` - The OPL2 register that was changed [`0xB0`, `0xB8`]

##### OPL2 Reference

##### See also

## setTremolo
Apply amplitude modulation to a certain channel operator, causing a tremolo effect. The depth of the tremolo can either be 1 dB, or 4.8 dB. This is controlled by [[setDeepTremolo]] which is common to all operators.

##### Prototype
`byte setTremolo(byte channel, byte operatorNum, bool enable)`

##### Arguments
* `channel` - The channel for which to set tremolo [0, 8]
* `operatorNum` - The operator for which to set tremolo `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`
* `enable` - Enables tremolo for the given operator when `true`

##### Returns
`byte` - The OPL2 register that was changed withc base `0x20`.

##### OPL2 reference
This function alters bit 7 of registers at base address `0x20`. When enabled it applies amplitude modulation to the channel operator. Depth of the amplitude modulation is controlled by bit 7 of register `0xBD`.


## setVibrato
Apply a frequency modukation to a certain operator, causing a vibrato effect. The depth of the vibrato can either be 7 cent, or 14 cent. This is controlled by [[setDeepVibrato]] which is common to all operators.

##### Prototype
`byte setVibrato(byte channel, byte operatorNum, bool enable)`

##### Arguments
* `channel` - The channel for which to set vibrato [0, 8]
* `operatorNum` - The operator for which to set vibrato `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`
* `enable` - Enables vibrato for the given operator when `true`

##### Returns
`byte` - The OPL2 register that was changed withc base `0x20`.

##### OPL2 reference
This function alters bit 6 of registers at base address `0x20`. When enabled it will apply a frequency modulation to the channel operator. The amount of the frequency modulation is controlled by bit 6 of register `0xBD`.


## setVolume
Set the output level of a channel's operator.

##### Prototype
`byte setVolume(byte channel, byte operatorNum, byte volume)`

##### Arguments
* `channel` - Index of the channel to change volume [0, 8]
* `operatorNum` - Operator to change volume `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`
* `volume` - Volume to set [0, 63] where 0 is loudest, 63 is silent

##### Returns
`byte` - The OPL2 register that was changed [`0x40`, `0x55`]

##### OPL2 Reference
Sets the output level of an operator in bits 0 - 5 of register at base `0x40`. For some reason a value of 0 is loadest and 63 is silent.


## setWaveForm
Select the waveform to use for a certain channel operator. To take effect waveform selection must be enabled with `setWaveFormSelect` as well.

##### Prototype
`byte setWaveForm(byte channel, byte operatorNum, byte waveForm)`

##### Arguments
* `channel` - Index of the channel to change waveform [`0`, `8`]
* `operatorNum` - The operator for which to change the waveform `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`
* `waveForm` - The wavefor to set for the operator [`0`, `3`]

##### Returns
`byte` - The OPL2 register that was changed [`0xE0`, `0xF5`]

##### OPL2 Reference
If waveform selection is enabled by bit 5 of register `0x01` then the waveform set in the registers at base address `0xE0` will be used as output waveform of the operator. When waveform selection is disabled then all operators will use a sine wave as if setting the operator wave form to `0x00`.

##### See also
`setWaveFormSelect`






## Template

##### Prototype
``

##### Arguments
* `channel` - Index of the channel to enable or disable [`0`, `8`]
* `operatorNum` - The operator for which to set vibrato `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`
* `keyOn` - Boolean value that enables audio output on the given channel when `true`

##### Returns
`byte` - The OPL2 register that was changed [`0xB0`, `0xB8`]

##### OPL2 Reference

##### See also