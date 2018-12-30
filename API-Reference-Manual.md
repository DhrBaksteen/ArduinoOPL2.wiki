This section describes all API functions that the OPL2 library has to offer and their effects on the YM3812 if applicable.

## playNote
Plays a note on a particular channel. This function combines the [`setKeyOn`](#setkeyon), [`setBlock`](#setblock) and [`setFNumber`](#setfnumber) functions into a single convenient function to play a note. It disables output on the given channel, sets the block number (octave) and frequency of the note and enables channel output to trigger playing the note. 

##### Prototype
`void playNote(byte channel, byte octave, byte note)`

##### Arguments
* `channel` - The channel to play the note on [`0`, `8`]
* `octave` - The octave of the note [`0`, `7`]
* `note` - The note number [`0`, `11`] or `NOTE_C`, `NOTE_CS` throught `NOTE_B`



## getRegister
Get the current value of one of the OPL2 registers.

##### Prototype
`byte getRegister(byte reg)`

##### Arguments
* `reg` - The register to query [`0x00`, `0xFF`]

##### Returns
`byte` - The current value of the requested OPL2 register. 

##### See also
[`setRegister`](#setRegister)




## getAttack
Get the attch rate of the given channel and operator. The higher the value the faster the attack.

##### Prototype
`byte getAttack(byte channel, byte operatorNum)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]
* `operatorNum` - The operator for which to set attack rate `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`

##### Returns
`byte` - The attack rate of the operator [`0`, `15`]

##### See also
[`setAttack`](#setAttack), [`getDecay`](#getDecay), [`getSustain`](#getSustain), [`getRelease`](#getRelease)



## getBlock
Get the current frequency block for the given channel. This is sometimes interpreted as the current octave. The frequency block determines the frequency range of the F-numbers.

##### Prototype
`byte getBlock(byte channel)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]

##### Returns
`byte` - The current frequency block of the channel [`0`, `7`]

<table>
<tr><th>Block</th><th>F-num=1</th><th>F-num=1023</th><th>F-num interval</th>
<tr><th>0</th><td>0.047 Hz</td><td>48.503 Hz</td><td>0.048 Hz</td></tr>
<tr><th>1</th><td>0.094 Hz</td><td>97.006 Hz</td><td>0.095 Hz</td></tr>
<tr><th>2</th><td>0.189 Hz</td><td>194.013 Hz</td><td>0.190 Hz</td></tr>
<tr><th>3</th><td>0.379 Hz</td><td>388.026 Hz</td><td>0.379 Hz</td></tr>
<tr><th>4</th><td>0.758 Hz</td><td>776.053 Hz</td><td>0.759 Hz</td></tr>
<tr><th>5</th><td>1.517 Hz</td><td>1552.107 Hz</td><td>1.517 Hz</td></tr>
<tr><th>6</th><td>3.034 Hz</td><td>3104.215 Hz</td><td>3.034 Hz</td></tr>
<tr><th>7</th><td>6.068 Hz</td><td>6208.431 Hz</td><td>6.069 Hz</td></tr>
</table>

##### See also
[`setBlock`](#setBlock), [`getFrequencyBlock`](#getFrequencyBlock), [`getFNumber`](#getFNumber), [`getFrequency`](#getFrequency), [`getFrequencyStep`](#getFrequencyStep)



## getDecay
Get the decay rate of the given channel and operator. The higher the value the faster the decay to sustain level.

##### Prototype
`byte getDecay(byte channel, byte operatorNum)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]
* `operatorNum` - The operator for which to set attack rate `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`

##### Returns
`byte` - The decay rate of the operator [`0`, `15`]

##### See also
[`setDecay`](#setDecay), [`setAttack`](#setAttack), [`getSustain`](#getSustain), [`getRelease`](#getRelease)



## getDeepTremolo
Returns whether deep tremolo is enabled. This is a chip-wide setting that applies to all operators. When disabled tremolo depth is 1.0 dB, when deep tremolo is enabled its depth will be 4.8 dB.

##### Prototype
`bool getDeepTremolo()`

##### Returns
`bool` - If `true` then deep tremolo applies for all operators

##### See also
[`setDeepTremolo`](#setDeepTremolo), [`getTremolo`](#getTremolo), [`getDeepVibrato`](#getDeepVibrato)




## getDeepVibrato
Returns whether deep vibrato is enabled. This is a chip-wide setting that applies to all operators. When disabled vibrato will be 7/100 semi-tones, when enabled it will be doubled to 14/100 semi-tones.

##### Prototype
`bool getDeepVibrato()`

##### Returns
`bool` - When `true` then deep vibrato is enabled for all operators

##### See also
[`setDeepVibrato`](#setDeepVibrato), [`getVibrato`](#getVibrato), [`getDeepTremolo`](#getDeepTremolo)




## getDrums
Returns a value that indicates what drums are active. In order to play drum sounds the OPL2 must be set into percussive mode first using [`setPercussive`](#setPercussive).

##### Prototype
`byte getDrums()`

##### Returns
<table>
	<tr><th>Bit</th><th>Bit mask</th><th>Value</th><th>Drum sound</th></tr>
	<tr><th>0</th><td>`DRUM_HI_HAT`</td><td>`0x01`</td><td>Hi hat</td></tr>
	<tr><th>1</th><td>`DRUM_CYMBAL`</td><td>`0x02`</td><td>Cymbal</td></tr>
	<tr><th>2</th><td>`DRUM_TOM`</td><td>`0x04`</td><td>Tom tom</td></tr>
	<tr><th>3</th><td>`DRUM_SNARE`</td><td>`0x08`</td><td>Snare drum</td></tr>
	<tr><th>4</th><td>`DRUM_BASS`</td><td>`0x10`</td><td>Bass drum</td></tr>
</table>

##### See also
[`setDrums`](#setDrums), [`getPercussive`](#getPercussive)




## getEnvelopeScaling
Returns wheter envelope scaling is enabled. When enabled the duration of the envelope will be shorter as the frequency of the operator increases.

##### Prototype
`bool getEnvelopeScaling(byte channel, byte operatorNum)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]
* `frequency` - The desired frequency for which we want to know the block number

##### Returns
`bool` - If `true` then envelope scaling is enabled

##### See also
[`setEnvelopeScaling`](#setEnvelopeScaling)




## getFeedback
Get the feedback modulation factor for the given channel. When set to a value greater than 0 ten operator 1 will send part of its otput back into itself.

##### Prototype
`byte getFeedback(byte channel)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]

##### Returns
`byte` - Feedback modulation factor of the given channel

<table>
	<tr><th>Value</th><th>Factor</th></tr>
	<tr><th>0</th><td>0</td></tr>
	<tr><th>1</th><td>π/16</td></tr>
	<tr><th>2</th><td>π/8</td></tr>
	<tr><th>3</th><td>π/4</td></tr>
	<tr><th>4</th><td>π/2</td></tr>
	<tr><th>5</th><td>π</td></tr>
	<tr><th>6</th><td>2π</td></tr>
	<tr><th>7</th><td>4π</td></tr>
</table>

##### See also
[`setFeedback`](#setFeedback)




## getFNumber
Get the frequency number for the given channel.

##### Prototype
`short getFNumber(byte channel)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]

##### Returns
`short` - The frequenct number [`0`, `1023`]

##### See also
[`setFNumber`](#setFNumber), [`getFrequency`](#getFrequency), [`getBlock`](#getBlock), [`getFrequencyBlock`](#getFrequencyBlock)




## getFrequency
Get the frequency of the given channel based on the current block and F-number.

##### Prototype
`float getFrequency(byte channel)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]

##### Returns
`float` - The frequency of the given channel

##### See also
[`setFrequency`](#setFrequency), [`getFNumber`](#getFNumber), [`getBlock`](#getBlock), [`getFrequencyBlock`](#getFrequencyBlock), [`getFrequencyStep`](#getFrequencyStep)




## getFrequencyBlock
Get the block number that is appropriate for the given frequency. This block number can then be set using [`setBlock`](#setBlock).

##### Prototype
`byte getFrequencyBlock(float frequency)`

##### Arguments
* `frequency` - The desired frequency for which we want to know the block number

##### Returns
`byte` - The block number to use for the given frequency [`0`, `7`]

##### See also
[`setBlock`](#setBlock), [`setFNumber`](#setFNumber), [`setFrequency`](#setFrequency), [`getFrequencyStep`](#getFrequencyStep)




## getFrequencyFNumber
Get the F-number to play a given frequency on a channel. The F-number that is returned depends on the current frequency block of the given channel that was set prior using [`setBlock`](#setBlock). The F-number that is returned can be played using [`setFNumber`](#setFNumber).

##### Prototype
`short getFrequencyFNumber(byte channel, float frequency)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]
* `frequency` - The desired frequency for which we want to know the block number

##### Returns
`short` - The F-number of the given frequency [`0`, `1023`]

##### See also
[`setFNumber`](#setFNumber), [`getFNumber`](#getFNumber), [`getBlock`](#getBlock), [`getFrequencyBlock`](#getFrequencyBlock), [`getFrequencyStep`](#getFrequencyStep)




## getFrequencyStep
Get the difference in frequency (Hz) between two F-numbers on the given channel. This depends on the current frequency block of the given channel that was set prior using [`setBlock`](#setBlock).

##### Prototype
`float getFrequencyStep(byte channel)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]

##### Returns
`float` - The difference in frequency between F-number step

##### See also
[`getFrequencyFNumber`](#getFrequencyFNumber), [`getFrequencyBlock`](#getFrequencyBlock), [`getFrequency`](#getFrequency), [`getFNumber`](#getFNumber), [`getBlock`](#getBlock)




## getKeyOn
Returns whether the channel is currently generating a sound.

##### Prototype
`bool getKeyOn(byte channel)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]

##### Returns
`bool` - If `true` then the given channel is generating sound, if `false` then the channel is in the release portion of its envelope or silent

##### See also
[`setKeyOn`](#setKeyOn)




## getMaintainSustain
Returns whether sustain is enabled on the given channel and operator. If sustain is enabled then [`setSustain`](#setSustain) can be used to define a sustain level of an operator and the operator will remain at sustain level until the key is set to off with [`setKeyOn (false)`](#setKeyOn). If disabled the the operator will immediatel jump to the release portion of the envelope after release.

##### Prototype
`bool getMaintainSustain(byte channel, byte operatorNum)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]
* `operatorNum` - The operator for which to set attack rate `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`

##### Returns
`bool` - If `true` then sustain is enabled on the operator

##### See also
[`setMaintainSustain`](#setMaintainSustain), [`setSustain`](#setSustain), [`setKeyOn`](#setKeyOn)




## getMultiplier
Get the frequency multiplication factor of the given channel and operator.

##### Prototype
`byte getMultiplier(byte channel, byte operatorNum)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]
* `operatorNum` - The operator for which to set attack rate `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`

##### Returns
`byte` - The F-number multiplication factor (a value of `0` gives a 0.5 multiplication)

##### See also
[`setMultiplier`](#setMultiplier), [`setFNumber`](#setFNumber)




## getNoteFNumber
Get the appropriate F-number fot the given note. This function assumes that block numbers are interpreted as octave.

##### Prototype
`short getNoteFNumber(byte note)`

##### Arguments
* `note` - The not index [`0`, `11`] where `0` is a C, `1` is a C# and `11` is a B.

##### Returns
`short` - The F-number of the note [`0`, `1023`]

##### See also
[`getFrequencyFNumber`](#getFrequencyFNumber), [`playNote`](#playNote)




## getPercussion
Returns whether percussion mode is currently enabled or not. When enabled [`setDrums`](#setDrums) can be used to play various drum sounds, but the number of available channels will drop from 9 to 6 as the OPL2 requires 6 operators to produce the drum sounds.

##### Prototype
`bool getPercussion()`

##### Returns
`bool` - When `true` then the OPL2 is in percussive mode, if `false` then the OPL2 is in melodic mode

##### See also
[`setPercussion`](#setPercussion), [`setDrums`](#setDrums)




## getRegisterOffset
Returns the register offset to be added to the base address for the given chanel and operator.

##### Prototype
`byte getRegisterOffset(byte channel, byte operatorNum)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]
* `operatorNum` - The operator for which to set attack rate `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`

##### Returns
`byte` - The offset to the operators register [`0x00`, `0x15`]

##### See also
[`setRegister`](#setRegister)




## getRelease
Get the release rate of the given channel and operator. The higher the value the quicker the release.

##### Prototype
`byte getRelease(byte channel, byte operatorNum)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]
* `operatorNum` - The operator for which to set attack rate `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`

##### Returns
`byte` - The release rate of the operator

##### See also:
[`setRelease`](#setRelease), [`setAttack`](#setAttack), [`getDecay`](#getDecay), [`getSustain`](#getSustain)




## getScalingLevel
Get the key scale level of the given channel and operator. This determines the attenuation of the output level as the frequency of an operator increases.

##### Prototype
`byte getScalingLevel(byte channel, byte operatorNum)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]
* `operatorNum` - The operator for which to set attack rate `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`

##### Returns
`byte` - Key scaling level of the given operator [`0`, `3`]

<table>
	<tr><th>Value</th><th>Attenuation</th></tr>
	<tr><th>0</th><td>0</td></tr>
	<tr><th>1</th><td>3.0 dB / Block</td></tr>
	<tr><th>2</th><td>1.5 dB / Block</td></tr>
	<tr><th>3</th><td>6.0 dB / Block</td></tr>
</table>

##### See also
[`setScalingLevel`](#setScalingLevel)




## getSustain
Get the sustain level of the given channel and operator. The lower the sustain value the louder the sound. Note that in order for the OPL2 to apply a sustain the sustain bit of the operator must be set using [`setMaintainSustain`](#setMaintainSustain).

##### Prototype
`byte getSustain(byte channel, byte operatorNum)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]
* `operatorNum` - The operator for which to set attack rate `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`

##### Returns
`byte` - The sustain level of the operator

##### See also
[`setSustain`](#setSustain), [`getMaintainSustain`](#getMaintainSustain), [`setAttack`](#setAttack), [`getDecay`](#getDecay), [`getRelease`](#getRelease)




## getSynthMode
Returns whether the given channel is using additive synth of frequency modulation.

##### prototype
`bool getSynthMode(byte channel)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]

##### Returns
`bool` - When `true` the channel is in additive synth mode, if `false` it is in frequency modulation mode

##### See also
[`setSynthMode`](#setSynthMode)




## getTremolo
Returns whether tremolo is enabled on the given channel and operator.

##### Prototype
`bool getTremolo(byte channel, byte operatorNum)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]
* `operatorNum` - The operator for which to set attack rate `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`

##### Returns
`bool` - If `true` then tremolo is enabled

##### See also
[`setTremolo`](#setTremolo), [`getDeepTremolo`](#getDeepTremolo), [`getVibrato`](#getVibrato)




## getVibrato
Returns whether vibrato is enabled on the given channel and operator.

##### Prototype
`bool getVibrato(byte channel, byte operatorNum)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]
* `operatorNum` - The operator for which to set attack rate `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`

##### Returns
`bool` - If `true` then vibrato is enabled

##### See also
[`setVibrato`](#setVibrato), [`getDeepVibrato`](#getDeepVibrato), [`getTremolo`](#getTremolo)




## getVolume
Get the volume of the given channel and operator. For the volume; the lower the value, the greater the volume.

##### Prototype
`byte getVolume(byte channel, byte operatorNum)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]
* `operatorNum` - The operator for which to set attack rate `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`

##### Returns
`byte` - The volume of the given operator [`0`, `63`]. The lower the value, the louder the volume.

##### See also
[`setVolume`](#setVolume)




## getWaveForm
Return the currently selected waveform for the given channel and operator. Note that the waveform select bit must be enabled on the OPL2 using [`setWaveFormSelect`](#setWaveFormSelect) to allow for different waveforms per operator.

##### Prototype
`byte getWaveForm(byte channel, byte operatorNum)`

##### Arguments
* `channel` - Index of the channel for which to set attack rate [`0`, `8`]
* `operatorNum` - The operator for which to set attack rate `OPERATOR1` / `MODULATOR` or `OPERATOR2` / `CARRIER`

##### Returns
`byte` - The currently selected wave form for the operator

<table>
<tr><th>0</th><th>1</th><th>2</th><th>3</th></tr>
<tr><td>[[/images/waveform_0.png|height=48px]]</td><td>[[/images/waveform_1.png|height=48px]]</td><td>[[/images/waveform_2.png|height=48px]]</td><td>[[/images/waveform_3.png|height=48px]]</td></tr>
</table>

##### See also
[`setWaveForm`](#setWaveForm), [`getWaveFormSelect`](#getWaveFormSelect)



## getWaveFormSelect
Returns whether waveform selection is enabled on the OPL2. If `true` then [`setWaveForm`](#setWaveForm) can be used to select different waveforms per operator. If `false` then all operators will use a sinewave.

##### Prototype
`bool getWaveFormSelect()`

##### Returns
`bool` - Is waveform selection currently enabled?

##### See also
[`setWaveFormSelect`](#setWaveFormSelect), [`getWaveForm`](#getWaveForm)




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
