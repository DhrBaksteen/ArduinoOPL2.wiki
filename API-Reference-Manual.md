This section describes all API functions that the OPL2 library has to offer and their effects on the YM3812 if applicable.

## playNote
Plays a note on a particular channel. This function combines the [`setKeyOn`](#setkeyon), [`setBlock`](#setblock) and [`setFNumber`](#setfnumber) functions into a single convenient function to play a note. It disables output on the given channel, sets the block number (octave) and frequency of the note and enables channel output to trigger playing the note. 

##### Prototype
`void playNote(byte channel, byte octave, byte note)`

##### Arguments
* `channel` - The channel to play the note on [`0`, `8`]
* `octave` - The octave of the note [`0`, `7`]
* `note` - The note number [`0`, `11`] or `NOTE_C`, `NOTE_CS` throught `NOTE_B`




## setAttack
Set the attack rate of a channel operator. This defines the time it takes for the operator's output level to rise from 0 to maximum. The attack portion of the envelope is triggered when [keyOn](#setkeyon) of a channel is set to `true`.

##### Prototype
`byte setAttack(byte channel, byte operatorNum, byte attack)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]
* `operatorNum` - The operator for which to set attack rate `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`
* `attack` - Attack rate [`0`, `15`] where 0 is slowest and 15 is quickest.

##### Returns
`byte` - The OPL2 register that was changed [`0x60`, `0x75`]

##### OPL2 Reference
This function alters bit 7-4 of registers at base address `0x60`.

##### See also
[`getAttack`](#getAttack), [`setDecay`](#setdecay), [`setSustain`](#setsustain), [`setRelease`](#setrelease), [`setKeyOn`](#setkeyon)




## setDecay
Set the decay rate of the channel operator. This defines the time it takes for the operator's output level to drop from maximum to sustain level. The decay portion of the envelope is triggered immediately after attack.

##### Prototype
`byte setDecay(byte channel, byte operatorNum, byte decay)`

##### Arguments
* `channel` - Index of the channel to set decay rate [`0`, `8`]
* `operatorNum` - The operator for which to set the decay rate `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`
* `decay` - Decay rate [`0`, `15`] where 0 is slowest and 15 is quickest

##### Returns
`byte` - The OPL2 register that was changed [`0x60`, `0x75`]

##### OPL2 Reference
This function alters bits 3-0 of registers at base address `0x60`.

##### See also
[`getDecay`](#getdecay)[`setAttack`](#setattack), [`setSustain`](#setsustain), [`setRelease`](#setrelease)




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
[`getEnvelopeScaling`](#getenvelopescaling)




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

##### See also
[`getKeyOn`](#getkeyon)




## setMaintainSustain
Alters whether the operator's envelope should maintain sustain level. When enabled the operator will hold the output at sustain level until the release phase of the envelope is triggered by disabling [keyOn](#setkeyon) with `opl2.setKeyOn(ch, false);`. If disabled the release phase of the envelope will trigger immediately after the decay phase. Note that [keyOn](#setkeyon) must still be disabled before triggering the next note in this case.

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

##### See also
[`getMaintainSustain`](#getmaintainsustain), [`setSustain`](#setsustain)




## setMultiplier
Set the harmonic for the given operator in which it will product sound or modulation in relation to the channel's frequency.

##### Prototype
`byte setMultiplier(byte channel, byte operatorNum, byte multiplier)`

##### Arguments
* `channel` - Index of the channel to set the multiplier [`0`, `8`]
* `operatorNum` - The operator for which to set the multiplier `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`
* `multiplier` - The multiplier to set for the operator:

<table>
<tr><th>0x00</th><td>one octave below</td></tr>
<tr><th>0x01</th><td>at the voice's specified frequency</td></tr>
<tr><th>0x02</th><td>one octave above</td></tr>
<tr><th>0x03</th><td>an octave and a fifth above</td></tr>
<tr><th>0x04</th><td>two octaves above</td></tr>
<tr><th>0x05</th><td>two octaves and a major third above</td></tr>
<tr><th>0x06</th><td>two octaves and a fifth above</td></tr>
<tr><th>0x07</th><td>two octaves and a minor seventh above</td></tr>
<tr><th>0x08</th><td>three octaves above</td></tr>
<tr><th>0x09</th><td>three octaves and a major second above</td></tr>
<tr><th>0x0A</th><td>three octaves and a major third above</td></tr>
<tr><th>0x0B</th><td>three octaves and a major third above</td></tr>
<tr><th>0x0C</th><td>three octaves and a fifth above</td></tr>
<tr><th>0x0D</th><td>three octaves and a fifth above</td></tr>
<tr><th>0x0E</th><td>three octaves and a major seventh above</td></tr>
<tr><th>0x0F</th><td>three octaves and a major seventh above</td></tr>
</table>

##### Returns
`byte` - The OPL2 register that was changed [`0xB0`, `0xB8`]

##### OPL2 Reference

##### See also
[`getMultiplier`](#getmultiplier)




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

##### See also
[`getTremolo`](#gettremolo), [`setVibrato`](#setvibrato)




## setRegister
Directly set an OPL2 register to the given value.

##### Prototype
`byte setRegister(byte reg, byte value)`

##### Arguments
* `reg` - Index of the register to change [`0x01`, `0xF5`]
* `value` - The value to write into the register [`0x00`, `0xFF`]

##### Returns
`byte` - The OPL2 register that was changed [`0x01`, `0xF5`]

##### See also
[`getRegister`](#getregister)




## setRelease
Set the release rate of a certain operator. This defines the time it takes for the operator's output level to drop from sustain level to 0 when the channel is released by setting its [keyOn](#setkeyon) to `false`. If [maintainSustain](#setmaintainsustain) is `false` then the release portion of the envelope wil automatically trigger after the decay period. Note that [keyOn](#setkeyon) must still be disabled before triggering the next note.

##### Prototype
`byte setRelease(byte channel, byte operatorNum, byte release)`

##### Arguments
* `channel` - Index of the channel for which to change the release rate [`0`, `8`]
* `operatorNum` - The operator for which to change the release rate `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`
* `release` - Release rate of the operator [`0`, `15`] where 0 is slowest and `5 is fastest.

##### Returns
`byte` - The OPL2 register that was changed [`0x80`, `0x95`]

##### OPL2 Reference
This function alters bits 3-0 of registers at base address `0x80`

##### See also
[`getRelease`](#getrelease), [`setAttack`](#setattack), [`setDecay`](#setdecay), [`setSustain`](#setsustain), [`setKeyOn`](#setkeyon)



## setScalingLevel
Causes the output level of a channel operator to decrease as the frequency rises

##### Prototype
`byte setScalingLevel(byte channel, byte operatorNum, byte scaling)`

##### Arguments
* `channel` - Index of the channel to alter [`0`, `8`]
* `operatorNum` - The operator for which to set key scaling level.
* `scaling` - Amount of scaling to apply to the operator [`0`, `3`]

<table>
<tr><th>0</th><td>No scaling</td></tr>
<tr><th>1</th><td>1.5 dB / octave</td></tr>
<tr><th>2</th><td>3 dB / octave</td></tr>
<tr><th>3</th><td>6 dB / octave</td></tr>
</table>

##### Returns
`byte` - The OPL2 register that was changed [`0x40`, `0x55`]

##### OPL2 Reference
This function alters bits 6 and 7 of registers at base `0x40`.

##### See also
[`getScalingLevel`](#getscalinglevel), [`setVolume`](#setvolume)




## setSustain
Set the sustain level of a certain operator. This defines the output level of the operator when sustaining a note. The sustain portion of the envelope is triggered immediately after decay. In order to enable sustain on an operator [maintainSustain](#setMaintainSustain) must be `true`.

##### Prototype
`byte setSustain(byte channel, byte operatorNum, byte sustain)`

##### Arguments
* `channel` - Index of the channel for which to alter sustain [`0`, `8`]
* `operatorNum` - The operator for which to set sustain level `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`
* `sustain` - Sustain level of the operator [`0`, `15`] where 0 is loudest and 15 is softest.

<table>
<tr><th>Bit 3</th><td>24 dB</td></tr>
<tr><th>Bit 2</th><td>12 dB</td></tr>
<tr><th>Bit 1</th><td>6 dB</td></tr>
<tr><th>Bit 0</th><td>3 dB</td></tr>
</table>

##### Returns
`byte` - The OPL2 register that was changed [`0x80`, `0x95`]

##### OPL2 Reference
This function alters bits 7-4 of registers at base address `0x80`.

##### See also
[`getSustain`](#getsustain), [`setMaintainSustain`](#setmaintainsustain), [`setAttack`](#setattack), [`setDecay`](#setdecay), [`setRelease`](#setrelease)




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

##### See also
[`getVibrato`](#getvibrato), [`setTremolo`](#settremolo)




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

##### See also
[`getVolume`](#getvolume), [`setScalingLevel`](#setscalinglevel)




## setWaveForm
Select the waveform to use for a certain channel operator. To take effect waveform selection must be enabled with [`setWaveFormSelect`](#setwaveformselect) as well.

##### Prototype
`byte setWaveForm(byte channel, byte operatorNum, byte waveForm)`

##### Arguments
* `channel` - Index of the channel to change waveform [`0`, `8`]
* `operatorNum` - The operator for which to change the waveform `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`
* `waveForm` - The wavefor to set for the operator [`0`, `3`]

<table>
<tr><th>0</th><th>1</th><th>2</th><th>3</th></tr>
<tr><td>[[/images/waveform_0.png|height=48px]]</td><td>[[/images/waveform_1.png|height=48px]]</td><td>[[/images/waveform_2.png|height=48px]]</td><td>[[/images/waveform_3.png|height=48px]]</td></tr>
</table>

##### Returns
`byte` - The OPL2 register that was changed [`0xE0`, `0xF5`]

##### OPL2 Reference
If waveform selection is enabled by bit 5 of register `0x01` then the waveform set in the registers at base address `0xE0` will be used as output waveform of the operator. When waveform selection is disabled then all operators will use a sine wave as if setting the operator wave form to `0x00`.

##### See also
[`getWaveForm`](#getwaveform), [`setWaveFormSelect`](#setwaveformselect)




## setWaveFormSelect
Enable or disable waveform selection for each individual channel operator. If disabled then all operators will output a basic sine wave.

##### Prototype
`byte setWaveFormSelect(bool enable)`

##### Arguments
* `enable` - Boolean that enables or disables waveform selection.

##### Returns
`byte` - The OPL2 register that was changed `0x01`

##### OPL2 Reference
This function alters bit 5 of register `0x01` to enable or disable waveform selection for all operators.

##### See also
[`getWaveFormSelect`](#getwaveformselect), [`setWaveForm`](#setwaveform)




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