Nuke.YKT's OPL3 protocol can be used to send OPL2 or OPL3 data over a serial line. The protocol encodes the address and data byte pairs in 3 bytes and adds a marker in bit 7 of the first byte to detect the start of a transfer.

The structure of a transfer is as follows:

<table>
<tr><th>Bit</th><th>7</th><th>6</th><th>5</th><th>4</th><th>3</th><th>2</th><th>1</th><th>0</th></tr>
<tr><th>Byte 0</th><td>1</td><td>0</td><td>0</td><td>0</td><td>A9</td><td>A8</td><td>A7</td><td>A6</td></tr>
<tr><th>Byte 1</th><td>0</td><td>A5</td><td>A4</td><td>A3</td><td>A2</td><td>A1</td><td>A0</td><td>D7</td></tr>
<tr><th>Byte 2</th><td>0</td><td>D6</td><td>D5</td><td>D4</td><td>D3</td><td>D2</td><td>D1</td><td>D0</td></tr>
</table>

* A8 determines the bank of the OPL3 chip. For OPL2 this bit is always 0.
* A9 determines the synth unit of the OPL3 Duo. 0 addresses the left chip, 1 addresses the right chip. For OPL2 this byte is left as 0.

### Encoding
Some example code on how a transfer can be encoded:
``` c++
/**
 * Encode a data write such as used by the OPL2 Audio Board and OPL3 Duo.
 *
 * @param bank - The synth unit (bit 1) and OPL3 bank (bit 0). Set to 0 for OPL2 Audio Board.
 * @param address - The address to write to.
 * @param data - The data we want to write.
 */
void encodeNukeYKT(byte bank, byte address, byte data) {
	byte byte0 = 0x80 | ((bank & 0x03) << 2) | (address >> 6);
	byte byte1 = ((address & 0x3F) << 1) | (data >> 7);
	byte byte2 = data & 0x7F;
}
```

### Decoding
Following example can be used to decode the encoded bytes. Assume that we're already detected the marker bit in byte0.

``` c++
/**
 * Decode NukeYKT encoded bytes into bank, address and data bytes for the OPL2 Audio Board or OPL3 Duo.
 *
 * @param byte0 - First received byte with marker bit (7) set.
 * @param byte1 - Second received byte.
 * @param byte2 - Third received byte.
 */
void decodeNukeYKT(byte byte0, byte byte1, byte byte2) {
	byte bank = (byte0 & 0x0C) >> 2;
	byte address = ((byte0 & 0x03) << 6) | ((byte1 & 0x7E) >> 1);
	byte data = ((byte1 & 0x01) << 7) | (byte2 & 0x7F);
}
```