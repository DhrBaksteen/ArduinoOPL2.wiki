The OPL2 Audio Board can be used together with a lot of development platforms. Below you will find how to connect the OPL2 board to your platform of choice.

<table>
<tr><th>Board type</th><th>A0</th><th>Data</th><th>Latch</th><th>Shift</th><th>Reset</th></th>
<tr><td>Arduino</td><td>9</td><td>11 or ICSP4</td><td>10</td><td>13 or ICSP3</td><td>8</td></tr>
<tr><td>Arduino Mega</td><td>9</td><td>51</td><td>10</td><td>52</td><td>8</td></tr>
<tr><td>Teensy 2.0</td><td>9 (C6)</td><td>2 (B2)</td><td>10 (C7)</td><td>1 (B1)</td><td>8 (D3)</td></tr>
<tr><td>Teensy++ 2.0</td><td>9 (C6)</td><td>22 (B2)</td><td>10 (C0)</td><td>21 (B1)</td><td>8 (E0)</td></tr>
<tr><td>Teensy LC, 3.0 and later</td><td>9</td><td>11</td><td>10</td><td>13</td><td>8</td></tr>
<tr><td>Node mcu</td><td colspan="5"></td></tr>
<tr><td>Raspberry Pi / Orange Pi<sup>*</sup></td><td>16</td><td>19</td><td>12</td><td>23</td><td>18</td></tr>
</table>

<sup>*</sup>_On Raspberry Pi and Orange Pi the 5v and GND pins are located at pin 2 and 6 respectively of the GPIO header. You can also run `./connecting` to get the pinout specifically for your Pi. By default SPI is disabled on most PIs. You can enable it in config by running `sudo raspi-config` and enabling SPI in the 'Interfacing Options' menu._
